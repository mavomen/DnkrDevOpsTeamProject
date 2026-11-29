# Deployment Guide

This guide walks through deploying the multi-service Docker application to the Ubuntu 22.04 server,
from server provisioning through running the stack. Steps are in the order they should be followed.

## Prerequisites

- QEMU/KVM with an Ubuntu 22.04 Server VM (2 GB RAM, 20 GB disk)
- Ansible installed on the control machine
- SSH access to the VM (port 2222 forwarded)
- `rsync` for file transfer
- `curl` for testing

---

## Step 1: Provision the server (Stage 1)

1. Create a 20 GB qcow2 disk image:
   ```
   qemu-img create -f qcow2 ubuntu-22.04.qcow2 20G
   ```
2. Download the Ubuntu 22.04 cloud image.
3. Create cloud-init `meta-data` and `user-data` to auto-create the `mava` user
   and inject your SSH public key.
4. Boot the VM with user-mode networking:
   ```
   qemu-system-x86_64 -machine pc,accel=kvm -smp 2 -m 2G \
     -drive file=ubuntu-22.04.qcow2,format=qcow2 \
     -drive file=cloud-init.iso,format=raw,media=cdrom \
     -netdev user,id=net0,hostfwd=tcp::2222-:22 \
     -device virtio-net-pci,netdev=net0 -nographic
   ```
5. Verify SSH access:
   ```
   ssh -p 2222 mava@localhost
   ```

**Verification:** `ssh -p 2222 mava@localhost` succeeds without a password.

**Evidence:** `01_environment/server_info.md`, `01_environment/server_connection.txt`

---

## Step 2: Prepare the server with Ansible (Stage 2)

1. Install Ansible on the control machine.
2. Create `02_ansible_setup/inventory` targeting the VM:
   ```yaml
   all:
     hosts:
       mava-server:
         ansible_host: 127.0.0.1
         ansible_port: 2222
         ansible_user: mava
         ansible_ssh_private_key_file: /path/to/id_ed25519
         ansible_python_interpreter: /usr/bin/python3
   ```
3. Run `ansible -m ping` to verify connectivity.
4. Run `ansible-playbook 02_ansible_setup/server_setup.yml` to:
   - Update apt and install packages (curl, wget, git, vim, htop, ufw, docker.io, docker-compose, nginx)
   - Configure UFW (allow 22, 80, 443; enable with deny policy)
   - Install and start Docker, add `mava` to the docker group
   - Install and start Nginx

**Verification:** All containers/services active; UFW allows 22/tcp, 80/tcp, 443/tcp.

**Evidence:** `02_ansible_setup/ping_test.txt`, `facts.txt`, `server_setup.yml`, `playbook_output.txt`, `verification.txt`

---

## Step 3: Transfer application files to the server (Stage 5)

1. Create the deployment directory on the server:
   ```
   ssh -p 2222 mava@localhost 'mkdir -p ~/deploy/multi-service-docker-app'
   ```
2. Rsync application code:
   ```
   rsync -av -e 'ssh -p 2222 -i /path/to/id_ed25519' \
     03_project_clone/multi-service-docker-app/ \
     mava@localhost:~/deploy/multi-service-docker-app/
   ```
3. Rsync `docker-compose.yml` and `.env.example`.
4. Create `.env` on the server with a strong `POSTGRES_PASSWORD` (do not commit to git).
5. Verify file ownership and permissions.

**Verification:** Files present in `~/deploy/multi-service-docker-app/` on the server.

**Evidence:** `05_deployment/deploy_log.txt`, `container_status.txt`, `container_logs.txt`

---

## Step 4: Build and start the application (Stage 5)

1. SSH to the server and enter the deployment directory:
   ```
   ssh -p 2222 mava@localhost
   cd ~/deploy/multi-service-docker-app
   ```
2. Build Docker images:
   ```
   sudo docker-compose build
   ```
3. Start services in detached mode:
   ```
   sudo docker-compose up -d
   ```
4. Check container status:
   ```
   sudo docker-compose ps
   ```
5. Read logs if needed:
   ```
   sudo docker-compose logs --tail=50
   ```

**Verification:** All 4 services (db, backend, frontend, reverse_proxy) are Up/healthy.

**Evidence:** `05_deployment/container_status.txt`, `container_logs.txt`

---

## Step 5: Test the application (Stage 5)

From the server:
```
curl http://localhost:8080/          # Frontend: HTTP 200
curl http://localhost:8080/api/      # API: JSON with visit counter
```

From the control machine (via QEMU hostfwd port 8080):
```
curl http://localhost:8080/          # Frontend: HTTP 200
curl http://localhost:8080/api/      # API: JSON with visit counter
```

Visit counter increments with each API request (1, 2, 3, ...).

**Evidence:** `05_deployment/test_results.txt`

---

## Step 6: Set up Nginx reverse proxy (Stage 6)

1. Copy the Nginx config to the server:
   ```
   sudo cp nginx_config.txt /etc/nginx/sites-available/myapp
   ```
2. Enable the site:
   ```
   sudo ln -sf /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/myapp
   sudo rm -f /etc/nginx/sites-enabled/default
   ```
3. Test and reload Nginx:
   ```
   sudo nginx -t
   sudo systemctl reload nginx
   ```
4. Add hostname to local `/etc/hosts`:
   ```
   echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts
   ```

**Verification:**
- `curl http://myapp.local:8081/` returns HTTP 200 via Nginx
- `curl http://myapp.local:8081/api/` returns JSON via Nginx

**Evidence:** `06_nginx/nginx_config.txt`, `hosts_file.txt`, `test_results.txt`

---

## Step 7: Add HTTPS with self-signed certificate (Stage 7)

1. Create SSL directory and generate certificate:
   ```
   sudo mkdir -p /etc/nginx/ssl
   sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout /etc/nginx/ssl/myapp.local.key \
     -out /etc/nginx/ssl/myapp.local.crt \
     -subj "/CN=myapp.local" -addext "subjectAltName=DNS:myapp.local"
   sudo chmod 600 /etc/nginx/ssl/myapp.local.key
   sudo chmod 644 /etc/nginx/ssl/myapp.local.crt
   ```
2. Update Nginx config to listen on 443 with SSL and redirect HTTP to HTTPS.
3. Reload Nginx:
   ```
   sudo nginx -t
   sudo systemctl reload nginx
   ```

**Verification:**
- `curl http://myapp.local:8081/` returns HTTP 301 redirect to HTTPS
- `curl -k https://myapp.local:8443/` returns HTTP 200
- `curl -k https://myapp.local:8443/api/` returns JSON via HTTPS

**Evidence:** `07_ssl/certificate_info.txt`, `nginx_ssl_config.txt`, `test_results.txt`

---

## Step 8: Automate deployment with Ansible (Stage 8)

1. Review `08_ansible_automation/site.yml` (imports `deploy_app.yml` then `deploy_nginx.yml`).
2. Run the full playbook:
   ```
   ansible-playbook -i 02_ansible_setup/inventory 08_ansible_automation/site.yml \
     --extra-vars "db_password=STRONG_PASSWORD"
   ```
3. Verify the playbook completed successfully (ok=26, failed=0).
4. Run again to confirm idempotency (all tasks `ok`, changed=0).

**Verification:** Application responds over HTTPS; containers healthy; playbook idempotent.

**Evidence:** `08_ansible_automation/playbook_output.txt`, `verification.txt`

---

## Port Forwarding Summary (QEMU user-mode networking)

| Host port | Guest port | Service |
|-----------|------------|---------|
| 2222      | 22         | SSH     |
| 8080      | 8080       | Application (direct) |
| 8081      | 80         | Nginx HTTP |
| 8443      | 443        | Nginx HTTPS |
