# Local Installation Guide for a Test

## Overview

Before starting the installation, please review all documents in the `01-getting-started` folder. The instructions provided here are a continuation of those initial documents.

---
## Installation Method

The **API Service** project is a core component of the **DigitalGRC** platform's backend, developed using **PHP** and the **Laminas / Mezzio** framework. This service acts as a foundation for core operations, API management, and integration with other services across the platform.

The **Laminas / Mezzio** framework was chosen due to its strong adherence to coding standards, flexibility, and performance. It provides a well-structured, standards-compliant environment that enables scalable and maintainable code, while allowing developers to extend functionality without framework limitations.

The current project repository is available at: [https://github.com/DigitalGRC/digrc-api-service](https://github.com/DigitalGRC/digrc-api-service)

This repository serves as the base for development and testing. It is recommended to use this guide for setting up and testing the platform. Development-specific instructions and advanced configuration details will be provided in separate documentation. 

For more information about the Laminas framework, please visit:
* Official Website: [https://getlaminas.org/](https://getlaminas.org/)
* Documentation: [https://docs.laminas.dev/](https://docs.laminas.dev/)

---
## Backend Installation Guide

This section describes how to install and prepare the **DigitalGRC API Service** project using Docker and Docker Compose.

### 1. Setup .env configuration file

Obtain the environment configuration file from the DevOps team. This file contains essential variables for your local setup. Place the `.env` file in the root directory of the project and ensure it is correctly referenced when running Docker Compose.

### 2. Install Docker and Git

Install **Docker** and **Git** according to your operating system and hardware specifications. You can search online or use an AI assistant to find instructions for your specific environment.

---

### 3. Prerequisites

After installing Docker, you need to prepare the required software components using Docker Compose. If you are not familiar with Docker and Docker Compose, please complete a basic tutorial before proceeding.
Ensure you have the following ready before continuing:

* A valid `.env` file provided by the DevOps team. This file contains environment-specific variables required for building and running the services.
* Place the `.env` file in the root directory of your project so that Docker Compose can reference it correctly.
* Confirm that Docker and Docker Compose are installed and accessible from your terminal.

To build and start the containers using the `.env` file, use the appropriate Docker Compose commands. Similarly, when you need to stop and remove the containers, use the corresponding down command. These commands must include the --env-file option pointing to the location of your `.env` file. like this examples

```bash
docker compose --env-file <PATH-TO-ENV-FILE>/local.env build
docker compose --env-file <PATH-TO-ENV-FILE>/local.env up -d
docker compose --env-file <PATH-TO-ENV-FILE>/local.env down
```

---

### 4. Create Docker Network

Create a shared Docker network named `digrc-network` using the following command:

```bash
docker network create digrc-network
```

---

### 5. Install Redis

Use the following **docker-compose.yml** configuration to install Redis:

```yaml
services:
  digrc_redis:
    image: redis:latest
    container_name: digrc_redis
    restart: always
    command: ["redis-server", "--requirepass", "${REDIS_PASSWORD}"]
    env_file:
      - .env
    networks:
      - digrc-network

networks:
  digrc-network:
    external: true
```

📘 **Note:** Create a `redis` folder on your computer for data storage, and replace the path `/root/docker-data/redis` with your own local path.

For more details, visit the repository:
➡️ [https://github.com/DigitalGRC/digrc-devops](https://github.com/DigitalGRC/digrc-devops)

---

### 6. Install MySQL

Use the following Docker Compose configuration to install **MySQL**:

```yaml
services:
  digrc_mysql:
    image: mysql:latest
    container_name: digrc_mysql
    restart: always
    ports:
      - "3306:3306"
    env_file:
      - .env
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_USER=${MYSQL_USER}
    networks:
      - digrc-network

networks:
  digrc-network:
    external: true
```

📘 **Notes:**

* Set a secure password for the MySQL root user.
* Create a `mysql` folder on your system for data storage and update the volume path accordingly.

For more details, visit the repository:
➡️ [https://github.com/DigitalGRC/digrc-devops](https://github.com/DigitalGRC/digrc-devops)

---

### 7. Install phpMyAdmin (Optional but Recommended)

Use phpMyAdmin to access and manage your database via a web interface.

```yaml
services:
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    restart: always
    ports:
      - "8090:80"
    environment:
      PMA_HOST: digrc_mysql
      UPLOAD_LIMIT: 50M
    networks:
      - digrc-network

networks:
  digrc-network:
    external: true
```

Access phpMyAdmin at: [http://localhost:8090/](http://localhost:8090/)

Login using:

* **Username:** root
* **Password:** (your MySQL root password)

For more details, visit the repository:
➡️ [https://github.com/DigitalGRC/digrc-devops](https://github.com/DigitalGRC/digrc-devops)
---

### 8. Clone the API Service Project

Clone the repository from GitHub and select the appropriate branch according to the documentation:

```bash
git clone --branch draft https://github.com/DigitalGRC/digrc-api-service
cd digrc-api-service
```

Documentation reference:
➡️ [https://github.com/DigitalGRC/rezilens-engineering-documents/tree/main/01-getting-started](https://github.com/DigitalGRC/rezilens-engineering-documents/tree/main/01-getting-started)

---

### 9. Configure docker-compose.yml

Inside the cloned folder (`digrc-api-service`), you will find `Dockerfile` and `docker-compose.yml`. You do **not** need to modify the `Dockerfile` and `docker-compose.yml`.

📘 **Notes:**

* Before starting the service, edit the `.env` file in the project root to match your environment.
* Update the MySQL, Redis, S3, and AI configuration fields according to your setup, Update it in `.env` if needed.
* Make sure the `API_SERVICE_BASE_URL` matches the URL where the service will run, Update it in `.env` if needed.
* Ensure the `digrc-network` Docker network exists or create it if necessary using `docker network create digrc-network`.
* Create a new MySQL database named **grc_local** using phpMyAdmin. **If you change the database name in the `.env` file, create a database with the new name accordingly.**
* Import the initial data from the provided SQL files (folder `data/database/row-data.sql.zip`).

### 10. Start the Project

Run the following commands to build, start the service, and install dependencies:

```bash
docker compose --env-file <PATH-TO-ENV-FILE>/local.env up -d --build && docker compose run digrc_core composer install
```

This will start the container and install all required dependencies using **Composer**, using the specified environment configuration file.

---

### 11. Access the Platform

After a successful installation, access the platform at:

➡️ [http://localhost:8080/](http://localhost:8080/)

For API usage and endpoints reference, visit:
➡️ [https://github.com/DigitalGRC/rezilens-engineering-documents/tree/main/05-api-reference](https://github.com/DigitalGRC/rezilens-engineering-documents/tree/main/05-api-reference)

#### Default Login Credentials

After importing the initial database, a default user account is available for system access.

* **Username:** `demo@digrc.com`
* **Password:** `Demo@123!`

⚠️ **Security Recommendation:**
It is strongly recommended to change the default password immediately after your first login. You can do this using the **password update service** provided by the platform.

---

# DiGRC Frontend Local Setup Guide

A comprehensive guide to set up and run the DiGRC (Governance, Risk & Compliance) platform projects on your local machine.

## Projects Overview

This guide covers two DiGRC frontend applications:

### 1. **digrc-user-panel**
- **Repository:** `git@github.com:DigitalGRC/digrc-user-panel.git`
- **Architecture:** Modular with **24 Git submodules**
- **Purpose:** Main user-facing GRC application
- **Submodules:** Components, locales, and 22 feature modules
- **Key Difference:** Requires submodule initialization

### 2. **digrc-admin-panel**
- **Repository:** `git@github.com:DigitalGRC/digrc-admin-panel.git`
- **Architecture:** Monolithic (no submodules)
- **Purpose:** Administrative panel for GRC platform management
- **Key Difference:** Simpler setup without submodules

Both projects share:
- Same technology stack (Vue 3, Vite, Tailwind CSS, DaisyUI)
- Similar environment configuration requirements
- Same authentication and API integration patterns
- Identical development workflow

---

## Table of Contents
- [Prerequisites](#prerequisites)
- [System Requirements](#system-requirements)
- [Installation](#installation)
  - [Setup for digrc-user-panel (with submodules)](#setup-for-digrc-user-panel-with-submodules)
  - [Setup for digrc-admin-panel (no submodules)](#setup-for-digrc-admin-panel-no-submodules)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Development Workflow](#development-workflow)
- [Common Issues & Troubleshooting](#common-issues--troubleshooting)
- [Project Structure](#project-structure)
- [Useful Commands](#useful-commands)
- [Additional Resources](#additional-resources)

---

## Prerequisites

Before you begin, ensure you have the following installed on your machine:

### Required Software

1. **Node.js** (v18.x or higher recommended)
   - Download from: https://nodejs.org/
   - Verify installation:
     ```bash
     node --version
     npm --version
     ```

2. **Git**
   - Download from: https://git-scm.com/
   - Verify installation:
     ```bash
     git --version
     ```

3. **SSH Key Setup** (Required for digrc-user-panel submodules)
   - You need SSH access to the GitHub repositories
   - Configure your SSH keys: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
   - **Note:** digrc-admin-panel can work with HTTPS if SSH is not configured

4. **Code Editor** (Recommended)
   - [Visual Studio Code](https://code.visualstudio.com/)
   - **VSCode Extensions:**
     - [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (Vue Language Features)
     - Disable Vetur if installed (conflicts with Volar)
     - Tailwind CSS IntelliSense
     - ESLint
     - Prettier

---

## System Requirements

- **Operating System:** Windows, macOS, or Linux
- **RAM:** Minimum 4GB (8GB+ recommended)
- **Disk Space:** Minimum 500MB free space
- **Internet Connection:** Required for initial setup and API connectivity

---

## Installation

Choose the setup instructions based on which project you're working with:

### Setup for digrc-user-panel (with submodules)

#### 1. Clone the Repository

```bash
git clone git@github.com:DigitalGRC/digrc-user-panel.git
cd digrc-user-panel
```

#### 2. Initialize and Update Git Submodules

⚠️ **CRITICAL STEP:** This project uses Git submodules for modular architecture. You MUST initialize them before running the application.

```bash
# Initialize and clone all submodules
git submodule init
git submodule update

# Or use this one-liner to do both
git submodule update --init --recursive
```

**What are submodules?**
This project uses 24 Git submodules for different modules:
- Components library (`src/components`)
- Locales/translations (`src/locales`)
- Governance modules (company profile, structure, strategy, policy, assets, training)
- Risk modules (governance, register, analysis, treatment, monitoring, profile)
- Audit modules (audit center, smart audit)
- Compliance modules (compliance center, smart compliance)
- Other app modules (frameworks, home, assessment, task, issue, report-bi, configuration)

**Updating submodules later:**
```bash
# Pull latest changes for all submodules
git submodule update --remote --merge
```

#### 3. Install Dependencies

```bash
npm install
```

This will install all required packages. Installation may take 2-5 minutes depending on your internet speed.

---

### Setup for digrc-admin-panel (no submodules)

#### 1. Clone the Repository

```bash
git clone git@github.com:DigitalGRC/digrc-admin-panel.git
cd digrc-admin-panel
```

**Alternative with HTTPS:**
```bash
git clone https://github.com/DigitalGRC/digrc-admin-panel.git
cd digrc-admin-panel
```

#### 2. Install Dependencies

```bash
npm install
```

**That's it!** No submodule initialization required. The setup is much simpler since all code is contained in a single repository.

---

## Environment Configuration

### ⚠️ CRITICAL: Create `.env` for Local Development

**Why is this required?**
- Environment variables must be configured locally for the application to connect to backend services
- The cookie domain must be set to `localhost` for authentication to work on your local machine
- `.env` is the environment file used for local development
- **Both projects (digrc-user-panel and digrc-admin-panel) require this configuration**

### Quick Setup (Required for First Run)

#### Step 1: Get Environment Variables from Configuration Repository

The environment variables for local development are maintained in the centralized configuration repository:

**Configuration Repository:** [`rezilens-config-service`](https://github.com/DigitalGRC/rezilens-config-service)

**Configuration Path:**
```
https://github.com/DigitalGRC/rezilens-config-service/blob/main/digrc/local/envfiles/local-config.env
```

1. **Navigate to the configuration file** at the link above
2. **Locate the `shared-config` section** in the env file
3. **Copy the environment variables** you need for local development

#### Step 2: Create `.env` File

Create `.env` file in the project root:

```bash
# On Windows (Command Prompt)
type nul > .env

# On Windows (PowerShell)
New-Item .env

# On macOS/Linux
touch .env
```

#### Step 3: Add Configuration Variables

**Add the environment variables from `local-config.env` to your `.env` file:**

```env
# Local Development Environment Configuration
# These values come from: https://github.com/DigitalGRC/rezilens-config-service/blob/main/digrc/local/envfiles/local-config.env
# The cookie domain must be set to localhost for authentication to work

VITE_COOKIE_DOMAIN=localhost
VITE_BASE_URL=<value-from-shared-config>
VITE_SOCKET_URL=<value-from-shared-config>
VITE_CHAT_URL=<value-from-shared-config>
VITE_ASSET_URL=<value-from-shared-config>
VITE_ADMIN_PANEL_URL=<value-from-shared-config>
VITE_USER_PANEL_URL=<value-from-shared-config>
```

**IMPORTANT:**
- Replace `<value-from-shared-config>` with the actual values from the `local-config.env` file
- The key change is: `VITE_COOKIE_DOMAIN=localhost` (instead of `.digrc.com`)
- Keep all other values as specified in the configuration repository

#### Example `.env` Configuration

Based on typical development setup, your `.env` might look like:

```env
# Local Development Environment Configuration
VITE_COOKIE_DOMAIN=localhost
VITE_BASE_URL=https://app-core-draft.digrc.com/
VITE_SOCKET_URL=wss://rt-draft.digrc.com
VITE_CHAT_URL=https://pai-core-draft.digrc.com/
VITE_ASSET_URL=https://asset-core-draft.digrc.com/
VITE_ADMIN_PANEL_URL=https://app-admin-draft.digrc.com
VITE_USER_PANEL_URL=https://app-draft.digrc.com
```

**Note:** Always verify these values against the latest configuration in `rezilens-config-service` repository.

#### Step 4: Save and Verify

1. **Save the file**
2. **Verify the configuration** by checking that `VITE_COOKIE_DOMAIN=localhost`

Now you can run `npm run dev` and authentication will work correctly!

### Environment Variables Description

| Variable | Purpose |
|----------|---------|
| `VITE_COOKIE_DOMAIN` | Domain for authentication cookies (MUST be `localhost` for local dev) |
| `VITE_BASE_URL` | Main API endpoint for backend services |
| `VITE_SOCKET_URL` | WebSocket URL for real-time features |
| `VITE_CHAT_URL` | Chat service API endpoint |
| `VITE_ASSET_URL` | Asset management service endpoint |
| `VITE_ADMIN_PANEL_URL` | Admin panel URL |
| `VITE_USER_PANEL_URL` | User-facing application URL |



---

## Running the Application

### Development Server (Recommended)

```bash
npm run dev
```

**For digrc-user-panel:**
- Available at: **http://localhost:5173**

**For digrc-admin-panel:**
- Available at: **http://localhost:3030**

**What happens:**
- Uses `.env` configuration (with localhost cookie domain)
- Hot Module Replacement (HMR) enabled
- Vue DevTools available
- Instant updates on file changes

### Build for Production

```bash
npm run build
```

Build output will be in the `dist/` directory.

### Preview Production Build

After building, preview the production build locally:

```bash
npm run preview
```

The preview server will start at **http://localhost:4173**

---

## Development Workflow

### 1. Starting Development

```bash
# Start the dev server
npm run dev
```

The Vite dev server will:
- Hot Module Replacement (HMR) for instant updates
- Auto-refresh on file changes
- Source maps for debugging
- Vue DevTools integration

### 2. Working with Submodules (digrc-user-panel only)

When working on features in submodules:

```bash
# Navigate to a submodule
cd src/modules/app/governance/modules/company-profile

# Create a feature branch in the submodule
git checkout -b feature/my-feature

# Make changes and commit
git add .
git commit -m "feat: my feature"

# Push submodule changes
git push origin feature/my-feature

# Go back to main project
cd ../../../../../..

# Update the main project to reference new submodule commit
git add src/modules/app/governance/modules/company-profile
git commit -m "chore: update company-profile submodule"
```

### 3. Working with digrc-admin-panel (no submodules)

Standard Git workflow:

```bash
# Create a feature branch
git checkout -b feature/my-feature

# Make changes and commit
git add .
git commit -m "feat: my feature"

# Push changes
git push origin feature/my-feature
```

### 4. Pulling Latest Changes

**For digrc-user-panel:**
```bash
# Pull main project changes
git pull

# Update all submodules to latest commits referenced by main project
git submodule update --init --recursive

# Or pull latest from submodule remote branches
git submodule update --remote --merge
```

**For digrc-admin-panel:**
```bash
# Standard git pull
git pull
```

### 5. Making Changes

- **Components:** Located in `src/components/`
- **Views:** Organized by module in `src/modules/` or `src/views/`
- **Styles:** SCSS files or Tailwind classes
- **State:** Pinia stores in `src/stores/`
- **Routing:** Module-based routes in `src/modules/*/router/` or `src/router/`

### 6. Code Style

Both projects use:
- **Vue 3 Composition API** (preferred over Options API)
- **Tailwind CSS** for utility classes
- **SCSS** for component-specific styles
- **DaisyUI** components for UI elements

---

## Common Issues & Troubleshooting

### Issue 1: Cannot Login / Authentication Fails

**Error:** Login doesn't work, cookies not set, or authentication errors

**Solution:**
```bash
# Ensure you have .env with localhost cookie domain
# Verify the file exists
ls .env  # macOS/Linux
dir .env  # Windows

# Check the content includes:
# VITE_COOKIE_DOMAIN=localhost
```

If missing, create `.env` as described in [Environment Configuration](#environment-configuration).

**Applies to:** Both digrc-user-panel and digrc-admin-panel

---

### Issue 2: Missing Submodules (digrc-user-panel only)

**Error:** `Cannot find module` or empty directories in `src/modules/`, `src/components/`, `src/locales/`

**Solution:**
```bash
# Initialize and update submodules
git submodule update --init --recursive

# If still failing, try resetting submodules
git submodule deinit -f .
git submodule update --init --recursive
```

**Applies to:** digrc-user-panel only

---

### Issue 3: Submodule Permission Denied (digrc-user-panel only)

**Error:** `Permission denied (publickey)` when cloning submodules

**Solution:**
- Ensure you have SSH keys configured for GitHub
- Check access: `ssh -T git@github.com`
- Add your SSH key to GitHub: https://github.com/settings/keys

**Applies to:** digrc-user-panel only

---

### Issue 4: Port Already in Use

**Error:** `Port 5173 is already in use`

**Solution:**
- Kill the process using the port, or
- Vite will automatically try the next available port (5174, 5175, etc.)
- Useful when running both projects simultaneously

**Applies to:** Both projects

---

### Issue 5: Module Not Found Errors

**Error:** `Cannot find module '@/...'`

**Solution:**
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json  # macOS/Linux
# Or on Windows:
rmdir /s /q node_modules
del package-lock.json

npm install
```

**Applies to:** Both projects

---

### Issue 6: Vite Build Fails

**Error:** Build errors or out of memory

**Solution:**
```bash
# Increase Node.js memory limit
# On macOS/Linux:
export NODE_OPTIONS="--max-old-space-size=4096"
npm run build

# On Windows (Command Prompt):
set NODE_OPTIONS=--max-old-space-size=4096
npm run build

# On Windows (PowerShell):
$env:NODE_OPTIONS="--max-old-space-size=4096"
npm run build
```

**Applies to:** Both projects

---

### Issue 7: API Connection Issues

**Error:** Network errors or CORS issues

**Solution:**
- Verify `VITE_BASE_URL` in your `.env` file
- Check internet connectivity
- Ensure backend services are accessible
- Check browser console for detailed error messages

**Applies to:** Both projects

---

### Issue 8: Hot Reload Not Working

**Solution:**
- Restart the dev server
- Clear browser cache
- Check if files are being watched correctly

**Applies to:** Both projects

---

### Issue 9: Submodule Detached HEAD (digrc-user-panel only)

**Error:** Submodule in detached HEAD state

**Solution:**
```bash
# Navigate to submodule
cd src/modules/app/[module-name]

# Checkout the appropriate branch
git checkout draft  # or dev, main, etc.

# Pull latest changes
git pull

# Go back to main project
cd ../../../../..
```

**Applies to:** digrc-user-panel only

---

### Issue 10: Incorrect Environment Variables

**Error:** Application not connecting to the correct endpoints

**Solution:**
- Verify you're using the latest configuration from `rezilens-config-service` repository
- Check that `.env` has all required variables
- Ensure `VITE_COOKIE_DOMAIN=localhost` is set correctly
- Restart the dev server after changing environment variables

**Applies to:** Both projects

---

## Project Structure

### digrc-user-panel Structure (with submodules)

```
digrc-user-panel/
├── src/
│   ├── assets/           # Static assets (images, fonts)
│   ├── components/       # Reusable components (SUBMODULE)
│   │   ├── ui/          # Auto-registered UI components
│   │   ├── charts/      # ECharts visualizations
│   │   ├── form-builder/ # Dynamic form system
│   │   ├── kanban/      # Task management boards
│   │   └── shared/      # Cross-module components
│   ├── locales/         # Translations (SUBMODULE)
│   ├── modules/         # Feature modules (MULTIPLE SUBMODULES)
│   │   ├── app/
│   │   │   ├── assessment/              (SUBMODULE)
│   │   │   ├── home/                    (SUBMODULE)
│   │   │   ├── frameworks/              (SUBMODULE)
│   │   │   ├── task/                    (SUBMODULE)
│   │   │   ├── issue/                   (SUBMODULE)
│   │   │   ├── report-bi/               (SUBMODULE)
│   │   │   ├── configuration/           (SUBMODULE)
│   │   │   ├── governance/
│   │   │   │   └── modules/
│   │   │   │       ├── company-profile/ (SUBMODULE)
│   │   │   │       ├── company-structure/ (SUBMODULE)
│   │   │   │       ├── strategy-planning/ (SUBMODULE)
│   │   │   │       ├── policy-document/ (SUBMODULE)
│   │   │   │       ├── assets-management/ (SUBMODULE)
│   │   │   │       └── training-learning/ (SUBMODULE)
│   │   │   ├── risk/
│   │   │   │   └── modules/
│   │   │   │       ├── governance/      (SUBMODULE)
│   │   │   │       ├── register/        (SUBMODULE)
│   │   │   │       ├── analysis/        (SUBMODULE)
│   │   │   │       ├── treatment/       (SUBMODULE)
│   │   │   │       ├── risk-monitoring/ (SUBMODULE)
│   │   │   │       └── profile/         (SUBMODULE)
│   │   │   ├── compliance/
│   │   │   │   └── modules/
│   │   │   │       ├── compliance-center/ (SUBMODULE)
│   │   │   │       └── smart-compliance/ (SUBMODULE)
│   │   │   └── audit/
│   │   │       └── modules/
│   │   │           ├── audit-center/    (SUBMODULE)
│   │   │           └── smart-audit/     (SUBMODULE)
│   │   └── user/        # Authentication
│   ├── stores/          # Pinia state management
│   ├── services/        # API services
│   ├── utils/           # Utility functions
│   ├── constants/       # Configuration constants
│   ├── composables/     # Vue composables
│   ├── router/          # Main router configuration
│   └── main.js          # Application entry point
├── public/              # Public static files
├── .env                 # Local environment (CREATE THIS!)
├── .gitmodules          # Git submodules configuration
├── vite.config.js       # Vite configuration
├── tailwind.config.js   # Tailwind configuration
├── package.json         # Project dependencies
```

### digrc-admin-panel Structure (no submodules)

```
digrc-admin-panel/
├── src/
│   ├── assets/           # Static assets (images, fonts)
│   ├── components/       # Reusable components
│   ├── modules/         # Feature modules
│   │   ├── app/         # Admin-specific views
│   │   └── user/        # Authentication
│   ├── stores/          # Pinia state management
│   ├── services/        # API services
│   ├── utils/           # Utility functions
│   ├── router/          # Router configuration
│   └── main.js          # Application entry point
├── public/              # Public static files
├── .env                 # Local environment (CREATE THIS!)
├── vite.config.js       # Vite configuration
├── tailwind.config.js   # Tailwind configuration
└── package.json         # Project dependencies
```

### Key Differences

| Feature | digrc-user-panel | digrc-admin-panel |
|---------|-----------------|------------------|
| Submodules | 24 submodules | None |
| Structure | Highly modular | Monolithic |
| Setup Complexity | Requires submodule init | Simple clone + install |
| Development | Submodule-aware workflow | Standard Git workflow |

---

## Useful Commands

### Development
```bash
npm run dev              # Start dev server (uses .env)
```

### Build
```bash
npm run build            # Build for production
npm run preview          # Preview production build
```

### Installation
```bash
npm install              # Install/update dependencies
```

### Git Submodules (digrc-user-panel only)
```bash
# Initialize submodules (first time)
git submodule init
git submodule update

# Or combined
git submodule update --init --recursive

# Update submodules to latest
git submodule update --remote --merge

# Check submodule status
git submodule status

# Pull changes including submodules
git pull --recurse-submodules

# Clone repository with submodules
git clone --recursive <repository-url>
```

### Other Useful Git Commands
```bash
git status               # Check current branch and changes
git branch               # List all branches
git checkout <branch>    # Switch to branch
git pull origin <branch> # Pull latest changes
```

---

## Quick Start Checklist

### For digrc-user-panel (with submodules)

- [ ] Node.js v18+ installed
- [ ] Git installed
- [ ] SSH keys configured for GitHub
- [ ] Repository cloned
- [ ] **Git submodules initialized** (`git submodule update --init --recursive`)
- [ ] Dependencies installed (`npm install`)
- [ ] **Environment variables obtained from `rezilens-config-service` repository**
- [ ] **`.env` file created with `VITE_COOKIE_DOMAIN=localhost` and values from `local-config.env`**
- [ ] Dev server started (`npm run dev`)
- [ ] Application accessible at http://localhost:5173
- [ ] **Login/Authentication working**
- [ ] VSCode + Volar extension installed (recommended)

### For digrc-admin-panel (no submodules)

- [ ] Node.js v18+ installed
- [ ] Git installed
- [ ] Repository cloned
- [ ] Dependencies installed (`npm install`)
- [ ] **Environment variables obtained from `rezilens-config-service` repository**
- [ ] **`.env` file created with `VITE_COOKIE_DOMAIN=localhost` and values from `local-config.env`**
- [ ] Dev server started (`npm run dev`)
- [ ] Application accessible at http://localhost:5173
- [ ] **Login/Authentication working**
- [ ] VSCode + Volar extension installed (recommended)

---

## Running Both Projects Simultaneously

To run both digrc-user-panel and digrc-admin-panel at the same time:

1. **Open two terminal windows**
2. **Navigate to each project directory**
3. **Start dev servers in both:**

Terminal 1 (digrc-user-panel):
```bash
cd digrc-user-panel
npm run dev
# Runs on http://localhost:5173
```

Terminal 2 (digrc-admin-panel):
```bash
cd digrc-admin-panel
npm run dev
# Runs on http://localhost:5174 (or next available port)
```

Vite will automatically use the next available port if 5173 is already in use.

---

## Additional Resources

### Documentation

- **Vite:** https://vitejs.dev/
- **Vue 3:** https://vuejs.org/
- **Vue Router:** https://router.vuejs.org/
- **Pinia:** https://pinia.vuejs.org/
- **Tailwind CSS:** https://tailwindcss.com/
- **DaisyUI:** https://daisyui.com/
- **ECharts:** https://echarts.apache.org/
- **Git Submodules:** https://git-scm.com/book/en/v2/Git-Tools-Submodules

### Project-Specific Resources

- **README.md** - Basic project information
- **CLAUDE.md** - Claude Code instructions
- **package.json** - Complete list of dependencies
- **.gitmodules** (digrc-user-panel only) - Submodules configuration
- **rezilens-config-service** - Centralized configuration repository

### Getting Help

1. Check this guide for common issues
2. Check browser console for error messages
3. Review Vite/Vue documentation for framework-specific issues
4. Verify `.env` is properly configured with values from `local-config.env`
5. For digrc-user-panel: Ensure all submodules are initialized
6. Contact the development team

---

## Development Tips

1. **Always use `.env`** for local development to ensure authentication works
2. **Get the latest environment variables** from the `rezilens-config-service` repository
3. **For digrc-user-panel:** Initialize submodules before starting development
4. **Hot Module Replacement (HMR)** is enabled - changes reflect instantly
5. **Vue DevTools** browser extension is helpful for debugging
6. Use **Vue 3 Composition API** for new components
7. Follow **Tailwind CSS** utility-first approach for styling
8. Use **Pinia stores** for state management instead of component state when sharing data
9. Both projects support **RTL** (Arabic) and **LTR** (English) - test both directions
10. **For digrc-user-panel:** When updating submodules, remember to commit the reference in the main project
11. **Always verify configuration** against the latest `local-config.env` in `rezilens-config-service`
12. **For digrc-admin-panel:** Standard Git workflow - no submodule complexity

---

## Architecture Notes

### Submodule Architecture (digrc-user-panel)

The digrc-user-panel uses a **modular monorepo architecture** with Git submodules:

**Benefits:**
- Each module can be developed independently
- Code reusability across projects
- Independent versioning per module
- Smaller repository sizes
- Team can work on different modules without conflicts

**Working with Submodules:**
- Each submodule is a separate Git repository
- Changes in submodules must be committed in both the submodule and main project
- Always pull with `--recurse-submodules` to stay in sync

### Monolithic Architecture (digrc-admin-panel)

The digrc-admin-panel uses a **simpler monolithic architecture**:

**Benefits:**
- Faster setup and onboarding
- No submodule complexity
- Standard Git workflow
- Easier to understand for new developers

**When to Use Each:**
- **digrc-user-panel:** For complex, multi-team GRC features with modular development
- **digrc-admin-panel:** For administrative features with simpler requirements

### Centralized Configuration

Both projects use a centralized configuration management approach:

**Configuration Repository:** `rezilens-config-service`
- Maintains environment-specific configurations
- Ensures consistency across development environments
- Provides a single source of truth for configuration values

**Best Practices:**
- Always reference the latest configuration from `local-config.env`
- Never hardcode environment-specific values
- Keep local `.env` in sync with repository configuration

---

## Security Notes

- Never commit `.env` files (already in .gitignore)
- Do not expose API keys or sensitive credentials
- Use environment variables for all configuration
- Follow the principle of least privilege for API access
- Ensure SSH keys are properly secured (especially for digrc-user-panel submodules)
- Keep configuration values from `rezilens-config-service` private

---

## License

This project is licensed under the [YOUR LICENSE] - see the LICENSE file for details.

### Third-Party Software

These projects use open source dependencies. See THIRD-PARTY-LICENSES.md for complete details.

**IMPORTANT:** These projects use Apache 2.0 licensed dependencies. You must create a NOTICE file in your repository root with proper attributions.

---

## Support

For issues, questions, or contributions:

1. Check this local-setup-guide.md guide
2. Review project-specific documentation
3. Verify environment configuration from `rezilens-config-service`
4. Contact the development team

---

**Last Updated:** 2025-11-13
**Version:** 1.0.0

