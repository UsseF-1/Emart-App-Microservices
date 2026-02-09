# Emart App — Microservices Containerization (Docker + Compose)

This repository packages the **containerization artifacts** demonstrated in the lecture:
- Dockerfiles for each microservice
- NGINX API Gateway configuration (routing rules)
- Docker Compose file to run the entire stack

> Note: This repo is intended as a **DevOps containerization example**. It does **not** include the full application
source code from the original public Emart App repository. You can point these Dockerfiles to the original codebase
by placing them in the matching directories, or by merging this kit into the application repo.

## Stack

- **client** (Angular → served by NGINX)
- **api** (Node.js)
- **webapi** (Java / Spring Boot style JAR)
- **nginx** (API Gateway)
- **emongo** (MongoDB)
- **emartdb** (MySQL)

## Quick Start

### 1) Build

```bash
docker compose build
```

### 2) Run

```bash
docker compose up -d
```

### 3) Open in browser

- `http://<HOST>/` (via NGINX API Gateway)

## Files You Should Review

- `client/Dockerfile` — multi-stage build, serves Angular dist via NGINX
- `nodeapi/Dockerfile` — installs dependencies and runs the Node service
- `javaapi/Dockerfile` — Maven build → run JAR
- `nginx/default.conf` — API Gateway routing rules
- `docker-compose.yml` — runs all services together

## AWS EC2 (Optional)

If you want to run this on an Ubuntu EC2 instance, use the user-data script:

- `scripts/ec2-user-data.sh`

Then clone your repo on the instance, and run:

```bash
docker compose build
docker compose up -d
```

## Documentation

- `docs/ARCHITECTURE.md` — high-level architecture and request flow
- `docs/RUNBOOK.md` — operations guide (build/run/logs/troubleshooting)

## License

This containerization kit is provided for educational purposes.
