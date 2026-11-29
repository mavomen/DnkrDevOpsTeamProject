# Troubleshooting Guide

Common issues encountered during this project and how to fix or investigate them.

## Docker Build and Startup Problems

### Issue: Docker Compose fails with `KeyError: 'ContainerConfig'`
**Cause:** An existing container created by a different Docker Compose version
conflicts with recreation. The old container's image config is incompatible.
**Fix:** Run `docker-compose down -v` to remove containers and volumes, then
`docker-compose up -d` again. The `-v` flag removes anonymous volumes to avoid
stale database state.

### Issue: Backend container accepts connections but doesn't respond
**Cause:** The Flask app was using a module-level database connection that went
stale after container restart, or gunicorn `gthread` workers were stuck.
**Fix:** Refactor `app.py` to create a new database connection per request with
`autocommit = True`. Switch gunicorn from `gthread` (`--threads`) to `sync`
workers (`--workers 2 --timeout 30`).

### Issue: Backend healthcheck fails with missing `/healthz` endpoint
**Cause:** The compose file defined a healthcheck hitting `/healthz`, but the
Flask app didn't implement that route.
**Fix:** Add a `/healthz` route to `app.py` that runs `SELECT 1` against the
database and returns 200/503 accordingly. Or remove the healthcheck and use
`condition: service_started` instead of `service_healthy`.

### Issue: Visit counter doesn't increment
**Cause:** Database writes weren't committed (`autocommit` was False and no
`conn.commit()` was called).
**Fix:** Set `conn.autocommit = True` on the psycopg2 connection so
`UPDATE visits SET counter = counter + 1` persists immediately.

---

## Ansible, SSH, Inventory, and Permission Problems

### Issue: `ansible -m ping` fails with SSH connection refused
**Cause:** The QEMU VM isn't running, or port 2222 isn't forwarded, or
`StrictHostKeyChecking` is blocking the connection.
**Fix:** Verify QEMU is running with `hostfwd=tcp::2222-:22`. Add
`-o StrictHostKeyChecking=no` to SSH options or set
`ansible_ssh_common_args: '-o StrictHostKeyChecking=no'` in inventory.

### Issue: `ansible-playbook` can't find source files with `copy` module
**Cause:** The `copy` module resolves `src` paths relative to the playbook
directory, not the project root.
**Fix:** Use absolute paths in `app_vars.yml` (e.g.,
`/full/path/to/03_project_clone/multi-service-docker-app/`).

### Issue: `docker-compose up` fails with `Permission denied`
**Cause:** The deploy user isn't in the `docker` group, or Docker socket
permissions restrict access.
**Fix:** Run `sudo usermod -aG docker mava` and either log out/in or use
`newgrp docker`. In Ansible, use `become_user: "{{ deploy_user }}"` for compose
commands.

### Issue: `ansible_ssh_private_key_file` path is wrong
**Cause:** The private key path in inventory doesn't match the actual key
location on the control machine.
**Fix:** Update inventory with the correct absolute path to the Ed25519 private
key, or use `ssh-agent` to load the key.

### Issue: Host key verification fails after VM restart
**Cause:** The VM was recreated with a new SSH host key, but the old key is in
`known_hosts`.
**Fix:** Run `ssh-keygen -R [localhost]:2222` to remove the old entry, then
reconnect.

---

## Nginx Problems

### Issue: `502 Bad Gateway` from Nginx
**Cause:** The backend container isn't listening on port 5000, or Nginx is
proxying to the wrong port/host, or the backend hasn't started yet.
**Fix:** Verify `docker-compose ps` shows backend `Up`. Check
`docker-compose logs backend` for errors. Ensure `proxy_pass` points to
`http://localhost:8080` (reverse_proxy container port). Use
`condition: service_started` instead of `service_healthy` if healthchecks are
flaky.

### Issue: Wrong upstream/port settings
**Cause:** `proxy_pass` points to port 5000 (backend directly) instead of
8080 (reverse_proxy), or the compose port mapping is wrong.
**Fix:** The reverse_proxy publishes port 8080 on the host. Nginx should proxy
to `http://localhost:8080`. Verify with `sudo ss -tlnp | grep :8080`.

### Issue: Nginx config test fails (`nginx -t` error)
**Cause:** Syntax error in the site config, or referencing a nonexistent SSL
certificate/key path.
**Fix:** Run `sudo nginx -t` to see the exact error. Verify certificate and key
files exist at `/etc/nginx/ssl/` with correct paths in the config.

### Issue: Nginx isn't listening on port 80 or 443
**Cause:** The default site is still enabled and conflicting, or Nginx wasn't
reloaded after config changes.
**Fix:** Remove `/etc/nginx/sites-enabled/default`, then
`sudo systemctl reload nginx`. Verify with `sudo ss -tlnp | grep -E ':80 |:443 '`.

---

## Certificate and SSL Problems

### Issue: Browser shows "Your connection is not private"
**Cause:** The certificate is self-signed and not issued by a trusted CA.
**Fix:** This is expected for development. Use `curl -k` to bypass validation
for testing. In production, replace with a CA-signed certificate (e.g.,
Let's Encrypt).

### Issue: `curl` fails with SSL certificate verification error
**Cause:** `curl` verifies certificates by default and rejects self-signed ones.
**Fix:** Use `curl -k` (insecure) to skip certificate validation for testing.

### Issue: Private key has wrong permissions
**Cause:** OpenSSL refuses to use a private key that's readable by others.
**Fix:** Run `sudo chmod 600 /etc/nginx/ssl/myapp.local.key`.

### Issue: Certificate expired
**Cause:** Self-signed cert was generated with `-days 365` and has passed.
**Fix:** Regenerate: `openssl req -x509 -nodes -days 365 -newkey rsa:2048 ...`.

### Issue: HTTP doesn't redirect to HTTPS
**Cause:** The HTTP server block is missing `return 301 https://...` or Nginx
wasn't reloaded after config change.
**Fix:** Add the redirect block and run `sudo systemctl reload nginx`.

---

## General Investigation Commands

```bash
# Check container status
sudo docker-compose ps

# Check container logs
sudo docker-compose logs --tail=50 <service>

# Check Nginx status
sudo systemctl status nginx
sudo nginx -t

# Check listening ports
sudo ss -tlnp

# Check SSH connection
ssh -p 2222 mava@localhost

# Check UFW firewall
sudo ufw status

# Test application endpoint
curl -k -s https://myapp.local:8443/api/

# Test health endpoint
curl -k -s https://myapp.local:8443/api/healthz
```
