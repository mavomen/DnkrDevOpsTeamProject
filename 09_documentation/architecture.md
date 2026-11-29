# Architecture Notes

## Overview

The multi-service Docker application consists of four services that work together
to serve a simple web interface backed by a PostgreSQL database:

- **Nginx frontend** — Serves static HTML pages (visit counter UI)
- **Flask backend** — Python API that tracks page visits in the database
- **PostgreSQL database** — Stores persistent visit counter data
- **Nginx reverse proxy** — Routes traffic between frontend and backend

## Application Components

### Frontend (Nginx)
- Serves `index.html` — a static page with a visit counter display
- Uses the official `nginx:alpine` image
- JavaScript fetches visit count from `/api/` every 5 seconds

### Backend (Flask)
- Python Flask application (`backend/app.py`)
- Exposes two endpoints:
  - `GET /` — returns JSON with visit counter (reads from PostgreSQL)
  - `GET /api/` — same as `/`, used by the frontend
  - `GET /healthz` — health check endpoint (runs `SELECT 1` against DB)
- Uses `psycopg2` to connect to PostgreSQL
- Runs under `gunicorn` with sync workers on port 5000
- Runs as non-root user `appuser` inside the container

### Database (PostgreSQL)
- Official `postgres:15-alpine` image
- Database name, user, and password configured via environment variables
- Initialization SQL (`backend/init.sql`) mounted read-only to create the `visits` table
- Data persists in the named volume `db_data`
- Not exposed to the host (internal network only)

### Reverse Proxy (Nginx)
- Official `nginx:alpine` image
- Publishes port 8080 on the host
- Forwards `/` to the frontend and `/api/` to the backend
- Health checks the frontend and backend before starting

## Docker Networks and Volumes

### Networks
- `backend_net` — Internal network between `db` and `backend` only. The database is
  not reachable from the host or the reverse proxy.
- `proxy_net` — Connects `backend`, `frontend`, and `reverse_proxy`. Allows the
  reverse proxy to reach both the frontend and the backend.

### Volumes
- `db_data` — Named volume for PostgreSQL data persistence at `/var/lib/postgresql/data`

## Server Infrastructure

- **Hypervisor:** QEMU/KVM (local VM)
- **Guest OS:** Ubuntu 22.04 LTS (jammy), 2 vCPUs, 2 GB RAM, 20 GB disk
- **Networking:** QEMU user-mode networking with hostfwd port forwarding:
  - Host 2222 → Guest 22 (SSH)
  - Host 8080 → Guest 8080 (application direct)
  - Host 8081 → Guest 80 (Nginx HTTP)
  - Host 8443 → Guest 443 (Nginx HTTPS)
- **SSH:** Key-based authentication (Ed25519), user `mava`, passwordless sudo

## Nginx Reverse Proxy Configuration

The server runs Nginx on port 80 (HTTP) and 443 (HTTPS):

- **HTTP (port 80):** Redirects all traffic to HTTPS (301 Moved Permanently)
- **HTTPS (port 443):** Serves the application with a self-signed SSL certificate
  - Proxies `/` to `http://localhost:8080` (reverse_proxy container)
  - Proxies `/api/` to `http://localhost:8080/api/`
  - Forwards headers: `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`,
    `X-Forwarded-Host`, `X-Forwarded-Port`
  - TLS protocols: TLSv1.2, TLSv1.3

## Ansible Automation

The entire deployment is automated with Ansible playbooks in `08_ansible_automation/`:

- **`site.yml`** — Main playbook that imports `deploy_app.yml` then `deploy_nginx.yml`
- **`deploy_app.yml`** — Deploys the application:
  1. Installs Docker and Docker Compose
  2. Enables and starts the Docker service
  3. Adds the deploy user to the `docker` group
  4. Creates the deployment directory
  5. Copies application code, `docker-compose.yml`, and `.env.example`
  6. Creates `.env` from vault variables (no secrets in repo)
  7. Builds Docker images with `docker-compose build`
  8. Stops existing services with `docker-compose down -v`
  9. Starts services with `docker-compose up -d`
  10. Waits for the application to be ready via HTTP health check
  11. Checks container status with `docker-compose ps`
- **`deploy_nginx.yml`** — Configures Nginx and SSL:
  1. Installs Nginx
  2. Creates `/etc/nginx/ssl/` directory
  3. Generates a self-signed SSL certificate
  4. Deploys Nginx config from Jinja2 template
  5. Enables the site, disables the default site
  6. Validates config with `nginx -t`
  7. Reloads Nginx via handler
- **`templates/nginx.conf.j2`** — Jinja2 template for the Nginx site config
- **`app_vars.yml`** and **`nginx_vars.yml`** — Variable files (no plaintext secrets)

## Request Flow

```
Client (browser)
     │
     ▼
┌─────────────────┐
│   Nginx         │  Port 80 (HTTP) → 301 redirect to HTTPS
│   (Server)      │  Port 443 (HTTPS) → SSL termination
└────────┬────────┘
         │
         ▼ (proxy_pass http://localhost:8080)
┌─────────────────┐
│ reverse_proxy   │  Container port 80 → Host port 8080
│   (Nginx)       │  Routes /api/ to backend, / to frontend
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌───────┐ ┌─────────┐
│Frontend│ │ Backend │
│(Nginx) │ │(Flask)  │
│  :80   │ │   :5000 │
└───────┘ └────┬─────┘
               │
               ▼ (psycopg2)
         ┌───────────┐
         │ PostgreSQL│  Port 5432 (internal only)
         │   (db)    │
         └───────────┘
```
