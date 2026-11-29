# Daneshkar DevOps Bootcamp — Team Project

A multi-service Docker application (Nginx frontend + Flask backend + PostgreSQL database)
deployed on an Ubuntu 22.04 server with Ansible automation, Nginx reverse proxy, and HTTPS.

## Overview

This project demonstrates a full DevOps pipeline:

- **Stage 1:** Provision an Ubuntu 22.04 Server VM and enable SSH access.
- **Stage 2:** Prepare the server with Ansible (packages, UFW firewall, Docker, Nginx).
- **Stage 3:** Choose and inspect a multi-service web application from GitHub.
- **Stage 4:** Containerize the application with Docker and Docker Compose.
- **Stage 5:** Deploy the application to the server manually (rsync).
- **Stage 6:** Put Nginx in front of the application as a reverse proxy.
- **Stage 7:** Add HTTPS with a self-signed SSL certificate.
- **Stage 8:** Automate deployment with Ansible playbooks.

The application stack consists of four services:

1. **PostgreSQL** — Database for storing visit counter data.
2. **Flask backend** — Python API that tracks page visits in the database.
3. **Nginx frontend** — Static HTML frontend served by Nginx.
4. **Nginx reverse proxy** — Routes traffic between frontend and backend.

## Prerequisites

- QEMU/KVM (local VM hypervisor)
- Ansible (control machine)
- Docker and Docker Compose (server)
- SSH client (control machine)
- `curl` (testing)

## Installation and Configuration

### Server provisioning (Stage 1)

1. Create a QEMU/KVM VM with Ubuntu 22.04 Server (2 GB RAM, 20 GB disk).
2. Configure user-mode networking with hostfwd: `tcp:2222 -> :22`.
3. Install `openssh-server` and create a deployment user (`mava`).
4. Add your SSH public key to `~/.ssh/authorized_keys` on the server.
5. Verify connection: `ssh -p 2222 mava@localhost`.

### Server preparation with Ansible (Stage 2)

1. Install Ansible on the control machine.
2. Create an inventory file (`02_ansible_setup/inventory`) targeting the VM.
3. Run `ansible-playbook 02_ansible_setup/server_setup.yml` to install packages,
   configure UFW (ports 22, 80, 443), install Docker and Nginx, and start services.

### Application deployment (Stage 5)

1. Copy application code, `docker-compose.yml`, and `.env.example` to the server via rsync.
2. Create a `.env` file with a strong `POSTGRES_PASSWORD` (not committed to git).
3. Run `docker-compose build` and `docker-compose up -d` on the server.

### Nginx reverse proxy (Stage 6)

1. Copy the Nginx site config to `/etc/nginx/sites-available/myapp`.
2. Symlink to `/etc/nginx/sites-enabled/myapp` and remove the default site.
3. Run `nginx -t` and `sudo systemctl reload nginx`.
4. Add `127.0.0.1 myapp.local` to your local `/etc/hosts`.

### HTTPS with self-signed certificate (Stage 7)

1. Generate a self-signed certificate: `openssl req -x509 ...`.
2. Place cert and key in `/etc/nginx/ssl/` with restrictive permissions (600/644).
3. Update Nginx config to listen on 443 with SSL and redirect HTTP to HTTPS.
4. Reload Nginx.

### Automated deployment (Stage 8)

1. Run `ansible-playbook 08_ansible_automation/site.yml` to deploy everything
   automatically (Docker, app, Nginx, SSL).
2. Provide `db_password` via `--extra-vars` at runtime (not stored in repo).

## Project Structure

```
.
├── 01_environment/           # Stage 1: Server info and connection evidence
├── 02_ansible_setup/         # Stage 2: Ansible server setup playbook
├── 03_project_clone/         # Stage 3: Cloned application source
├── 04_docker/                # Stage 4: Dockerfile and Compose files
├── 05_deployment/            # Stage 5: Manual deployment evidence
├── 06_nginx/                 # Stage 6: Nginx reverse proxy config
├── 07_ssl/                   # Stage 7: SSL certificate and config
├── 08_ansible_automation/    # Stage 8: Ansible automation playbooks
├── 09_documentation/         # Stage 9: Documentation
├── 10_delivery/              # Stage 10: Delivery files
├── TASKS.md                  # Assignment task checklist
└── README.md                 # This file
```

## Configuration and Environment Variables

### `.env` (server only, not committed)

| Variable       | Description           | Example             |
|----------------|-----------------------|---------------------|
| POSTGRES_DB    | Database name         | mydb                |
| POSTGRES_USER  | Database user         | appuser             |
| POSTGRES_PASSWORD | Database password   | *(not in repo)*     |
| APP_PORT       | Host port for app     | 8080                |

### Docker Compose environment

| Variable       | Service | Description           |
|----------------|---------|-----------------------|
| POSTGRES_DB    | db      | PostgreSQL database   |
| POSTGRES_USER  | db      | PostgreSQL user       |
| POSTGRES_PASSWORD | db   | PostgreSQL password   |
| DB_HOST        | backend | Database hostname     |
| DB_PORT        | backend | Database port         |
| DB_NAME        | backend | Database name         |
| DB_USER        | backend | Database user         |
| DB_PASSWORD    | backend | Database password     |
| APP_PORT       | reverse_proxy | Host port mapping |

**No secrets are stored in the repository.** The `.env` file and private SSH/SSL keys are never committed.

## Detailed Guides

- `09_documentation/architecture.md` — Architecture notes and request flow diagram
- `09_documentation/deployment_guide.md` — Step-by-step deployment guide
- `09_documentation/troubleshooting.md` — Troubleshooting common issues

## SSL Certificate

This lab uses a **self-signed certificate** for HTTPS. Browsers will display a warning
because the certificate is not issued by a trusted CA. Use `curl -k` to bypass
certificate validation for testing. In production, replace with a CA-signed certificate
(e.g., Let's Encrypt).

## Access

- Application frontend: `http://myapp.local:8081/` (or `https://myapp.local:8443/`)
- Application API: `http://myapp.local:8081/api/` (or `https://myapp.local:8443/api/`)
- Visit counter increments with each API request
