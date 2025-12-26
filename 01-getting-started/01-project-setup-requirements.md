# Project Setup Requirements & Guidelines

This document lists the required tools, dependencies, and recommended environment setup for running and developing this project.

---

## 1. Programming Languages & Runtimes
- **PHP** (>= 8.3)
- **GoLang** (>= 1.21)
- **Node.js** (>= 18.x, currently used but planned to be retired for backend)
- **Python** (>= 3.10, currently used but planned to be retired for backend)
- **Vue.js** (>= 3.x, used for panels and frontend applications)
- **Nuxt.js** (>= 3.x, used for website)

---

## 2. Frameworks & Libraries
- **PHP Frameworks**
    - Laminas
    - Mezzio
- **Frontend**
    - Nuxt.js
    - Vue.js
- **AI**
    - X
    - X

---

## 3. Databases & Storage
- **MySQL**
- **PostgreSQL**
- **MongoDB**
- **Qdrant** (Vector database for AI / embeddings)
- **ArangoDB** (Graph database for GRC and relationships)
- **Redis** (For a cache and some messages)

---

## 4. Third-party Tools & Services
- **Docker** (>= 24.x)
- **Docker Compose**
- **Git** (>= 2.40)
- **Nginx**
- **MinIO** (object storage, S3 compatible)
- **phpMyAdmin**
- **NATS.io** (messaging system)
- **N8N** (workflow automation)

---

## 5. System Requirements

### Operating System
- Linux (Ubuntu recommended)

### Hardware (Server Requirements)
- **Minimum:** 8 GB RAM, 4-core CPU, 80 GB disk
- **Suggested:** 16 GB RAM, 8-core CPU, 160 GB disk
- **Best:** 32 GB RAM, 16-core CPU, 320–500 GB disk
- **AI workloads:** require higher resources (GPU recommended if using AI models locally)

---

## 6. Configuration & Environment
- `.env` file with project-specific variables
- Service-specific configuration inside `docker-compose.yml`
- Additional configuration handled through **Google Config Management**

**Important:** Do not commit secrets or credentials into the repository. Use environment variables or a secret manager.

---

## 7. Optional Development Tools
- **API Testing**
    - Postman
    - Insomnia
- **IDEs / Editors**
    - PhpStorm
    - WebStorm
    - VS Code
- **Language-specific tools**
    - Go toolchain (linting, testing, build)
    - Python tools (virtualenv, pipenv, etc.)
- **Other**
    - Terminal with SSH access
    - Docker Desktop (for local development, if on Windows/macOS)

---
