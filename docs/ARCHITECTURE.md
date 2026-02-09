# Emart App (Microservices) — Architecture Overview

This repository is a **containerization kit** for the *Emart App* microservices stack, based on the lecture you followed.
It focuses on **Dockerfiles**, **Docker Compose**, and **NGINX gateway routing** (not the application source code).

## Services

The stack contains **4 services** (microservices/components) and **2 databases**:

- **client**: Angular frontend built with Node and served by NGINX
- **api**: Node.js backend service (REST APIs)
- **webapi**: Java backend service (Books API)
- **nginx**: API Gateway routing requests to the correct service
- **emongo**: MongoDB database for Node API
- **emartdb**: MySQL database for Java Web API

## Request Flow

1. The user opens the application via the **API Gateway**:
   - `http://<HOST>/`

2. NGINX routes requests:
   - `/` → **client** (Angular UI)
   - `/api/` → **api** (Node.js service)
   - `/webapi/` → **webapi** (Java Books API)

## Why API Gateway?

- Single entry point for the whole application
- Centralized routing, headers, and security controls
- Decouples frontend from internal service addresses
