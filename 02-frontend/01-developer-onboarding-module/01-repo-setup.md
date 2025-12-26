# Project Setup Guide: Creating a New Panel from Template

## Overview

This platform uses a modular architecture where **digrc-new-app-template** serves as the base framework. When creating a new project (e.g., `digrc-<project-name>-panel`), you use the GitHub template to create your repository and customize it with the modules you need.

### Key Structure

```
src/
├── modules/
│   ├── app/        (modules will be cloned here)
│   └── user/       (basic module - always included)
├── [other core files]
```

---

## Step-by-Step Setup Process

### Step 1: Create Your Project Repository from Template

- Navigate to the **digrc-new-app-template** repository on GitHub:
  ```
  https://github.com/DigitalGRC/digrc-new-app-template
  ```

- Click the **"Use this template"** button at the top of the repository

- Choose **"Create a new repository"**

- Enter your project name (e.g., `digrc-<project-name>-panel`)

- Select the appropriate visibility (Private/Public)

- Click **"Create repository from template"**

- After creation, set up the branch structure as detailed in `01-getting-started/03-environment-setup.md`:
    - `main` (default branch)
    - `staging` (from main)
    - `dev` (from staging)
    - `draft` (from staging)

### Step 2: Clone Your New Repository

- Clone your newly created repository:

```bash
git clone <your-repository-url>
cd <your-repository>
```

### Step 3: Set Up Development Environment

- Install dependencies:

```bash
npm install
```

- **Create `.env` file for local development:**

The environment variables for local development are maintained in the centralized configuration repository: [`rezilens-config-service`](https://github.com/DigitalGRC/rezilens-config-service)

1. Navigate to the configuration file:
   ```
   https://github.com/DigitalGRC/rezilens-config-service/blob/main/digrc/local/envfiles/local-config.env
   ```

2. Locate the `shared-config` section in the local.config.env file

3. Create `.env` in the project root with the values from `https://github.com/DigitalGRC/rezilens-config-service/blob/main/digrc/local/envfiles/local-config.env`

**Example `.env` configuration:**

```env
# Local Development Environment Configuration
# These values come from: https://github.com/DigitalGRC/rezilens-config-service/blob/main/digrc/local/envfiles/local-config.env
# IMPORTANT: The cookie domain MUST be set to localhost for authentication to work

VITE_COOKIE_DOMAIN=localhost
VITE_BASE_URL=<value-from-shared-config>
VITE_SOCKET_URL=<value-from-shared-config>
VITE_CHAT_URL=<value-from-shared-config>
VITE_ASSET_URL=<value-from-shared-config>
VITE_ADMIN_PANEL_URL=<value-from-shared-config>
VITE_USER_PANEL_URL=<value-from-shared-config>
```

**Note:** Replace `<value-from-shared-config>` with actual values from the configuration repository. Always verify these values against the latest `local-config.env`.

- Run the development server to verify setup:

```bash
npm run dev
```

- Verify the setup is working correctly with the dev server

### Step 4: Prepare for Module Management

- Create `.gitignore` file in `src/modules/app/` to exclude cloned modules:

```bash
cat > src/modules/app/.gitignore << 'EOF'
# Ignore all directories (cloned modules)
*/

# Keep this .gitignore file
!.gitignore
EOF
```

- Commit the .gitignore files:

```bash
git add .
git commit -m "Add .gitignore files to exclude modules"
git push origin draft
```

### Step 5: Add Required Modules

- Navigate to `src/modules/app/` folder:

```bash
cd src/modules/app
```

#### For New Modules

Create a new module repository, then clone it directly:

```bash
git clone <repository-url>
```

#### For Existing Modules

Add modules using git submodule (refer to `02-frontend/01-developer-onboarding-module/02-developer-setup-guide-vue.md` for detailed instructions):

```bash
git submodule add git@github.com:DigitalGRC/[MODULE-REPO-NAME].git src/modules/app/[module-path]
```

- Initialize and update submodules:

```bash
git submodule init
git submodule update
```

### Step 6: Develop Your Project

- Create new modules as needed in the `modules/app/` folder

- Customize menus, configurations, and features specific to your project

- Develop your project-specific functionality

- **Always follow the dev guidance instructions** as detailed in the developer documentation

---

## Important Notes

### Environment Configuration
- **Use `.env` for local development** - This is the only environment file needed locally
- **Always get the latest configuration** from the `rezilens-config-service` repository
- **CRITICAL:** Set `VITE_COOKIE_DOMAIN=localhost` for authentication to work on your local machine
- **Never commit `.env`** - It's already in `.gitignore`

### Development Workflow
- **Always follow the branch workflow:** draft → dev → staging → main
- **Always consult the developer documentation** in `01-getting-started/03-environment-setup.md` and `02-frontend/01-developer-onboarding-module/02-developer-setup-guide-vue.md`
- **Use GitHub template feature** to create new projects from digrc-new-app-template
- **Use git submodules** for all module management

### Available Commands
```bash
npm run dev       # Start development server
npm run build     # Build for production
npm run preview   # Preview production build
npm install       # Install dependencies
```
---
