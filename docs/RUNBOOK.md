# Emart App (Microservices) — Runbook

This runbook explains how to build and run the stack using Docker Compose.

## Prerequisites

- Docker Engine installed
- Docker Compose installed (`docker compose` or `docker-compose`)
- Git (optional)

## Project Layout

- `client/`     → Dockerfile for Angular UI (served via NGINX)
- `nodeapi/`    → Dockerfile for Node.js API
- `javaapi/`    → Dockerfile for Java Books API
- `nginx/`      → API Gateway NGINX configuration
- `docker-compose.yml` → orchestrates the entire stack

## Build images

From the repository root:

```bash
docker compose build
# or:
docker-compose build
```

## Start the stack

```bash
docker compose up
# or detached:
docker compose up -d
```

## Verify running containers

```bash
docker ps
docker compose ps
```

## Access

- API Gateway: `http://<HOST>/`
- Optional direct UI access: `http://<HOST>:4200/`

## Logs & Troubleshooting

```bash
docker compose logs -f
docker logs nginx
docker logs api
docker logs webapi
```

Common issues:
- **DB not ready in time**: Java service may start before MySQL is ready — `restart: always` helps.
- **Wrong DB names/passwords**: verify the environment variables in `docker-compose.yml`.
- **Routing mismatch**: ensure container names match NGINX upstreams (`client`, `api`, `webapi`).

## Stop & clean up

```bash
docker compose down
# remove volumes too (deletes DB data):
docker compose down -v
```
