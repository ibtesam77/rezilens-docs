# Creating a New Microservice with PHP Mezzio Framework

## Overview

This document describes how to create a new **microservice environment**
using the [Mezzio framework](https://docs.mezzio.dev/).\
Each microservice is isolated and built as a separate environment, while
sharing some **core dependencies** that are required in every service.

**Required core modules (external libraries via Composer):** - `core`
(base functionality) - `authentication` (user and service
authentication)

Optionally, other modules (such as `nexus`) can be included depending on
the service requirements.\
New functionality should be developed as **Mezzio modules** following
the [Mezzio module
template](https://docs.mezzio.dev/mezzio/v3/getting-started/quick-start/).

This guide covers:
1. Setting up a new microservice project
2. Adding core modules and creating a new module
3. Setting up Docker for local development
4. Deployment note (with a pointer to GitHub workflow setup in a
   separate document)

------------------------------------------------------------------------

## Step 1: Create a New Microservice Project

Follow the Mezzio Quick Start documentation to bootstrap a new project:
[Mezzio Quick Start](https://docs.mezzio.dev/mezzio/v3/getting-started/quick-start/)

```
composer create-project mezzio/mezzio <service-name>
cd <service-name>
```

Replace `<service-name>` with the name of your new microservice.

------------------------------------------------------------------------

## Step 2: Add Required Core Modules

The base microservice must always include:

-   **Core Module**
-   **Authentication Module**

These are distributed as external Composer packages. Add them to your
project: (Change it when composer package ready)

``` 
composer require your-vendor/core
composer require your-vendor/authentication
```

(Replace `your-vendor` with your actual composer namespace/vendor.)

------------------------------------------------------------------------

## Step 3: Create a New Module

To create a new module, use the Mezzio module structure. Full details
are available in the Mezzio documentation:
[How to Create a Module](https://docs.mezzio.dev/mezzio/v3/getting-started/quick-start/)

For example:

``` 
php vendor/bin/mezzio module:create MyModule
```

This will scaffold a new module (`MyModule`) following the Mezzio conventions.For more advanced configurations, please refer to the official
[Mezzio documentation](https://docs.mezzio.dev/).

------------------------------------------------------------------------

## Step 4: Docker Setup

Each microservice should run in its own container. Below is a simple
example layout:

**Dockerfile (placeholder, fill with your own base image and config):**

``` dockerfile
# -----------------------------
# Placeholder for Dockerfile
# Add PHP base image, extensions, composer install, etc.
# -----------------------------
```

**docker-compose.yml (example skeleton):**

``` yaml
# -----------------------------
# Placeholder for Docker Compose
# -----------------------------
```

Run the environment:

```
docker-compose up --build
```

------------------------------------------------------------------------

## Step 5: Deployment Note

Deployment can be automated using a **GitHub Actions workflow**.This should be documented separately in a dedicated **deployment
workflow document**.
The workflow should handle:
- Building Docker images
- Pushing to a registry
- Deploying to your environment (server, cloud, or Kubernetes)

------------------------------------------------------------------------

## Reference: Mezzio Documentation

The following table provides a reference index to the most relevant
Mezzio docs:


| Section              | Link                                                             |
|----------------------|------------------------------------------------------------------|
| Mezzio Documentation | <https://docs.mezzio.dev/>                                       |
| Laminas Components   | <https://docs.laminas.dev/components/>                           |
| Quick Start          | <https://docs.mezzio.dev/mezzio/v3/getting-started/quick-start/> |
| Middleware           | <https://docs.mezzio.dev/mezzio/v3/features/middleware/>         |
| Routing              | <https://docs.mezzio.dev/mezzio/v3/features/router/>             |
| Dependency Injection | <https://docs.mezzio.dev/mezzio/v3/features/container/>          |
| Error Handling       | <https://docs.mezzio.dev/mezzio/v3/features/error-handling/>     |



## Summary

By following this guide you can:
- Create a new microservice project using Mezzio
- Include **core** and **authentication** modules as external
  dependencies
- Add new features by creating Mezzio modules
- Run the service in a Dockerized environment
- Prepare for deployment via GitHub Actions (to be documented separately)
