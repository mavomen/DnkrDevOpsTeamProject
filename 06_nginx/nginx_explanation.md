# Nginx Configuration Explanation

## Overview

Nginx is configured as a reverse proxy in front of the multi-service Docker application.
The application stack (frontend, backend, database, reverse_proxy) runs in Docker Compose
on the server, with the reverse_proxy container publishing port 8080 on the host.

## Configuration Details

### Server Block
- **Listen**: Port 80 (HTTP)
- **Server name**: `myapp.local`
- **Upstream**: `http://localhost:8080` (reverse_proxy container port 80, published as 8080)

### Location Blocks

#### `/`
Proxies all requests to the application through the reverse_proxy container.
Sets forwarding headers so the backend can identify the original client.

#### `/api/`
Explicitly proxies API requests to `/api/` on the upstream. Ensures the API path
is correctly forwarded without double-slashing.

### Forwarding Headers

| Header | Purpose |
|--------|---------|
| `Host` | Tells the backend which hostname the client requested |
| `X-Real-IP` | The client's direct IP address |
| `X-Forwarded-For` | Chain of IPs through proxies |
| `X-Forwarded-Proto` | Original protocol (http/https) used by the client |
| `X-Forwarded-Host` | Original host requested by the client |
| `X-Forwarded-Port` | Original port requested by the client |

### Error Handling

- `proxy_connect_timeout`, `proxy_send_timeout`, `proxy_read_timeout`: 60s each
- Custom 502 error page returned when the application is unavailable

## How a Request Flows

1. Client sends HTTP request to `http://myapp.local:8081/` (port 8081 forwarded to guest port 80 via QEMU)
2. Nginx on the server receives the request on port 80
3. Nginx matches `server_name myapp.local`
4. Nginx proxies to `http://localhost:8080` (reverse_proxy container)
5. Reverse proxy forwards to the backend (Flask on port 5000) or serves frontend static files
6. Response flows back through Nginx to the client

## Files

- `06_nginx/nginx_config.txt` — The Nginx site configuration
- `06_nginx/nginx_explanation.md` — This explanation file
- `06_nginx/hosts_file.txt` — The /etc/hosts entry for local hostname resolution
- `06_nginx/test_results.txt` — Test results from the reverse proxy
