# Project Summary

## What We Built

A multi-service Docker application (Nginx frontend + Flask backend + PostgreSQL database)
deployed on an Ubuntu 22.04 server with full DevOps automation:

- **Provisioned** an Ubuntu 22.04 Server VM using QEMU/KVM with SSH access.
- **Prepared** the server with Ansible (packages, UFW firewall, Docker, Nginx).
- **Containerized** a web application (Nginx frontend, Flask backend, PostgreSQL database)
  using Docker and Docker Compose with multi-stage builds and a non-root user.
- **Deployed** the application manually via rsync and verified all services running.
- **Configured** Nginx as a reverse proxy with hostname `myapp.local`.
- **Secured** traffic with HTTPS using a self-signed SSL certificate (HTTP → HTTPS redirect).
- **Automated** the entire deployment with Ansible playbooks (`site.yml` importing
  `deploy_app.yml` and `deploy_nginx.yml`), achieving idempotent runs.

## How the Pieces Fit Together

```
Client → Nginx (port 80/443) → reverse_proxy container (port 8080) →
  → Frontend (static HTML) or Backend (Flask on port 5000) → PostgreSQL (port 5432)
```

- **Nginx reverse proxy** receives client requests on ports 80/443 and forwards
  them to the `reverse_proxy` container on port 8080.
- **reverse_proxy** routes `/api/` requests to the Flask backend and serves
  static files for the frontend.
- **Flask backend** handles API requests, tracks visit counters in PostgreSQL,
  and returns JSON responses.
- **PostgreSQL** stores persistent visit counter data with an init script
  (`init.sql`) that runs on first startup.
- **Ansible** automates the entire stack: installs Docker/Nginx, copies app
  files, builds images, starts containers, configures Nginx + SSL, and reloads
  services.

## Main Problems We Ran Into

1. **QEMU VM not installed** — Despite believing QEMU was available, it wasn't
   installed on the Arch Linux host. We installed it via `pacman`.
2. **Slow network for Ubuntu image download** — Both the 2 GB Server ISO and
   684 MB cloud image downloaded at ~180–260 KB/s. We used `aria2c` with
   16 connections to improve download speed.
3. **Empty cloned app directory** — The first clone attempt left
   `03_project_clone/multi-service-docker-app/` empty despite `project_structure.txt`
   listing files. We re-cloned the actual repository and removed the nested `.git`.
4. **Docker Compose 1.29.2 incompatibilities** — The `name:` field in
   `docker-compose.yml` isn't supported by Compose v1. We removed it.
5. **Container recreation failure (`KeyError: 'ContainerConfig'`)** — Docker
   Compose 1.29.2 failed recreating the `db` container from an existing one.
   Fixed by adding `docker-compose down -v` before `up`.
6. **Backend timeouts** — Gunicorn `gthread` workers and stale module-level DB
   connections caused timeouts. Fixed by switching to sync workers and
   per-request DB connections with `autocommit=True`.
7. **Missing `/healthz` endpoint** — The compose healthcheck expected a
   `/healthz` route that didn't exist. Added it to `app.py`.

## How We Solved Them

- Used `aria2c -x 16 -s 16` for faster downloads.
- Re-cloned the app repository properly and removed `.git`.
- Removed `name:` from `docker-compose.yml` for Compose v1 compatibility.
- Added `docker-compose down -v` before `docker-compose up -d` in the playbook.
- Refactored `app.py` to connect per-request with `autocommit=True` and added
  a `/healthz` endpoint.
- Switched gunicorn from `--threads 4` to `--workers 2 --timeout 30`.

## What We Learned

- QEMU user-mode networking with `hostfwd` is a simple way to expose VM services
  to the control machine without root or bridge setup.
- Docker Compose v1 (1.29.2) on Ubuntu 22.04 has limitations compared to v2;
  always test `docker-compose down -v` when recreating containers.
- Ansible `copy` module resolves `src` relative to the playbook directory, not
  the project root — use absolute paths in vars files.
- Self-signed certificates work for testing but cause browser warnings; use
  `curl -k` for testing and plan for Let's Encrypt in production.
- Idempotency is essential for Ansible playbooks — running twice should produce
  no changes.

## Possible Improvements (Future Work)

- Replace the self-signed certificate with a Let's Encrypt certificate for
  production use.
- Push `main` to `origin/main` (currently local-only per user preference).
- Add `.gitignore` to exclude `.env`, private keys, and generated files.
- Track the `03_project_clone/multi-service-docker-app` source files directly
  instead of as a gitlink/submodule (mode 160000).
- Add healthchecks back to the compose file once the backend `/healthz` endpoint
  is stable.
- Add CI/CD pipeline for automated testing and deployment.
- Add monitoring and logging (e.g., Prometheus, Grafana, ELK stack).
