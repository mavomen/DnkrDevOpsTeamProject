# Team Contribution Report

## Final Task Split

| Stage | Lead | Review | Status |
|-------|------|--------|--------|
| 1 — Server ready | Mava | Amir | Complete |
| 2 — Ansible server prep | Mava | Amir | Complete |
| 3 — Choose web app | Amir | Mava | Complete |
| 4 — Containerize | Amir | Mava | Complete |
| 5 — Deploy to server | Mava | Amir | Complete |
| 6 — Nginx reverse proxy | Mava | Amir | Complete |
| 7 — HTTPS with SSL | Mava | Amir | Complete |
| 8 — Ansible automation | Mava | Amir | Complete |
| 9 — Documentation | Both | Both | In progress |
| 10 — Final review/submission | Both | Both | In progress |

---

## Mava's Contributions

### Stages 1-2: Server Setup and Ansible Preparation (solo lead)

- **Stage 1:** Provisioned an Ubuntu 22.04 Server VM using QEMU/KVM (2 GB RAM, 20 GB disk)
  with user-mode networking (hostfwd: 2222→22). Configured SSH key-based access for user
  `mava`. Recorded server info (IP, username, CPU/RAM/disk) and connection test output
  in `01_environment/server_info.md` and `server_connection.txt`. No secrets committed.
- **Stage 2:** Installed Ansible on the control machine. Created `02_ansible_setup/inventory`
  and `server_setup.yml` playbook that installs packages (curl, wget, git, vim, htop,
  ufw, docker.io, docker-compose, nginx), configures UFW (ports 22/80/443), installs and
  starts Docker and Nginx, and adds `mava` to the docker group. Verified with
  `ansible -m ping`, `ansible -m setup`, and full playbook run (ok=26, changed=6,
  failed=0). Evidence in `ping_test.txt`, `facts.txt`, `playbook_output.txt`,
  `verification.txt`.

### Stage 5: Application Deployment (solo lead)

- Restarted QEMU VM with hostfwd ports 2222, 8080, 8443.
- Rsync'd application code, `docker-compose.yml`, and `.env.example` to the server.
- Created `.env` with a strong `POSTGRES_PASSWORD` (not committed).
- Installed Docker and Docker Compose on the server.
- Built images and started the stack with `docker-compose up -d`. All 4 services
  (db, backend, frontend, reverse_proxy) healthy.
- Verified frontend (HTTP 200) and API (visit counter increments 1→2→3) from both
  server and control machine via port 8080.
- Evidence: `05_deployment/deploy_log.txt`, `container_status.txt`,
  `container_logs.txt`, `test_results.txt`.

### Stage 6: Nginx Reverse Proxy (solo lead)

- Installed Nginx on the server.
- Created site config for `myapp.local` listening on port 80, proxying to
  `http://localhost:8080` with forwarding headers (Host, X-Real-IP,
  X-Forwarded-For, X-Forwarded-Proto, etc.).
- Disabled default site, enabled custom site, ran `nginx -t`, reloaded Nginx.
- Added `127.0.0.1 myapp.local` to local `/etc/hosts`.
- Verified HTTP 200 via Nginx from control machine at `myapp.local:8081`.
- Evidence: `06_nginx/nginx_config.txt`, `nginx_explanation.md`,
  `hosts_file.txt`, `test_results.txt`.

### Stage 7: HTTPS with Self-Signed Certificate (solo lead)

- Generated self-signed certificate (CN=myapp.local, SAN=DNS:myapp.local, 365 days)
  at `/etc/nginx/ssl/myapp.local.crt` and `.key` with permissions 644/600.
- Updated Nginx config: HTTP→HTTPS 301 redirect, HTTPS on 443 with TLSv1.2/1.3,
  same proxy_pass and headers.
- Verified HTTP 301 redirect, HTTPS 200, visit counter via HTTPS, TLSv1.3.
- Evidence: `07_ssl/certificate_info.txt`, `nginx_ssl_config.txt`, `test_results.txt`.

### Stage 8: Ansible Automation (solo lead)

- Created `08_ansible_automation/site.yml` importing `deploy_app.yml` and
  `deploy_nginx.yml`.
- `deploy_app.yml`: Installs Docker/Compose, starts Docker service, adds user to
  docker group, copies app files and compose file, creates `.env` (no_log), builds
  images, stops existing services (`down -v`), starts services, waits for health,
  checks container status.
- `deploy_nginx.yml`: Installs Nginx, creates SSL dir, generates self-signed cert,
  deploys Nginx config from Jinja2 template, enables site, disables default,
  validates and reloads Nginx via handler.
- `templates/nginx.conf.j2`: Jinja2 template for Nginx config with variables for
  hostname, cert paths, app port.
- Full playbook run: 26 tasks, 0 failures, idempotent on second run.
- Evidence: `08_ansible_automation/playbook_output.txt`, `verification.txt`.

### Stage 9: Documentation

- **9.1 README.md:** Rewrote root README with project overview, prerequisites,
  install/configure instructions, run/deploy steps, project structure, config/env
  vars documentation (no secrets), links to guides, self-signed certificate note.
- **9.3 Deployment guide (`09_documentation/deployment_guide.md`):** Step-by-step
  deployment guide covering all 8 stages with commands, verification, and port
  forwarding summary.
- **9.4 Troubleshooting guide (`09_documentation/troubleshooting.md`):** Covered
  Docker build/startup problems, Ansible/SSH/inventory/permission problems,
  Nginx 502 Bad Gateway, certificate problems; cause + fix for each.

### Stage 10: Delivery

- **10.2 Project summary (`10_delivery/project_summary.md`):** Drafted summary of
  what was built, how pieces fit together, main problems, solutions, lessons
  learned, future improvements.
- **10.3 Final structure (`10_delivery/final_structure.txt`):** Generated file
  listing and verified all required evidence files exist.
- **10.4 Contribution report:** This section (Mava's contributions).

### Attribution Note

Stage 1 is recorded as Mava's solo work per the responsibility split in TASKS.md.
All Stage 1 evidence files reflect Mava's solo provisioning work.

---

## Amir's Contributions

*(To be completed by Amir)*

- Stages 3-4: Choose web app and containerize
- Stage 9.2: Architecture notes
- Stage 10.1: Git history
- Stage 10.2: Project summary review

---

## Challenges Faced and How We Handled Them

- **QEMU not installed:** Installed via `pacman` on Arch Linux host.
- **Slow network for Ubuntu image:** Used `aria2c` with 16 connections.
- **Empty cloned app directory:** Re-cloned the repository and removed nested `.git`.
- **Docker Compose v1 incompatibilities:** Removed `name:` field, added `down -v`.
- **Backend timeouts:** Switched gunicorn to sync workers, per-request DB connections.
- **Missing `/healthz` endpoint:** Added to `app.py`.

## Changes from Original Plan

- Used cloud image instead of live-server ISO (faster, no interactive installer).
- Used `rsync` instead of `scp` for file transfer (permission preservation).
- Used `docker-compose` standalone (1.29.2) instead of `docker compose` plugin
  (not available on Ubuntu 22.04 default repos).
- Used `down -v` before `up` to resolve container recreation conflicts.
