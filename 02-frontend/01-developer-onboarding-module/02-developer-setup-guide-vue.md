# FRONTEND Developer Setup Guide

> **Important:** Please read all related documentation before proceeding with this setup guide. Ensure you have reviewed the project architecture, coding standards, and prerequisites documentation to have a complete understanding of the system before beginning the setup process.

This guide explains how to set up a new project using the DiGRC New App Template repository and its modular submodule architecture.

## Overview

Our platform uses a modular architecture where:
- **DiGRC New App Template**: Contains the main framework, utilities, and base infrastructure
- **Submodules**: Individual feature modules, shared components, and locales that can be included/excluded based on project requirements
  - **Components Submodule**: Shared UI components, charts, form-builder, and other reusable components
  - **Locales Submodule**: Internationalization files for multi-language support

## Quick Start

### 1. Use the GitHub Template

```bash
# Use the DiGRC New App Template from GitHub
# Go to: https://github.com/DigitalGRC/digrc-new-app-template
# Click "Use this template" button
# Create your new repository from the template

# Clone your new repository
git clone git@github.com:YourUsername/your-project-name.git
cd your-project-name

# Install dependencies
npm install
```

### 2. Initialize Git Submodules (All Modules)

To include all available modules, components, and locales:

```bash
# Initialize and update all submodules (including components and locales)
git submodule init
git submodule update --recursive
```

**Note**: The components and locales submodules are **required** for the application to function properly. They should be initialized before starting development.

### 3. Selective Module Installation

If you only need specific modules, you can add them individually:

```bash
# Add a specific submodule
git submodule add git@github.com:DigitalGRC/[MODULE-REPO-NAME].git src/modules/app/[module-path]

# Initialize and update the specific submodule
git submodule init src/modules/app/[module-path]
git submodule update src/modules/app/[module-path]
```

## Available Modules

### Required Submodules

These submodules are **essential** and must be initialized for the application to work:

- **Components** (`src/components`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-components.git src/components
  ```
  Contains all shared UI components, charts, form-builder, kanban, and other reusable components.

- **Locales** (`src/locales`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-locales.git src/locales
  ```
  Contains internationalization files for English, Arabic, and other supported languages.

### Core Modules (Direct Submodules)
- **Assessment** (`src/modules/app/assessment`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-assessment.git src/modules/app/assessment
  ```

- **Frameworks** (`src/modules/app/frameworks`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-frameworks.git src/modules/app/frameworks
  ```

- **Home** (`src/modules/app/home`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-home.git src/modules/app/home
  ```

- **Task Management** (`src/modules/app/task`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-task.git src/modules/app/task
  ```

- **Issue Tracking** (`src/modules/app/issue`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-issue.git src/modules/app/issue
  ```

- **Report & BI** (`src/modules/app/report-bi`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-report-bi.git src/modules/app/report-bi
  ```

- **Configuration** (`src/modules/app/configuration`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-configuration.git src/modules/app/configuration
  ```

### Governance Modules
- **Company Profile** (`src/modules/app/governance/modules/company-profile`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-governance-company-profile.git src/modules/app/governance/modules/company-profile
  ```

- **Company Structure** (`src/modules/app/governance/modules/company-structure`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-governance-company-structure.git src/modules/app/governance/modules/company-structure
  ```

- **Strategy Planning** (`src/modules/app/governance/modules/strategy-planning`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-governance-strategy-planning.git src/modules/app/governance/modules/strategy-planning
  ```

- **Policy & Documents** (`src/modules/app/governance/modules/policy-document`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-governance-policy-document.git src/modules/app/governance/modules/policy-document
  ```

- **Assets Management** (`src/modules/app/governance/modules/assets-management`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-governance-assets-management.git src/modules/app/governance/modules/assets-management
  ```

- **Training & Learning** (`src/modules/app/governance/modules/training-learning`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-governance-training-learning.git src/modules/app/governance/modules/training-learning
  ```

### Risk Management Modules
- **Risk Governance** (`src/modules/app/risk/modules/governance`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-risk-governance.git src/modules/app/risk/modules/governance
  ```

- **Risk Register** (`src/modules/app/risk/modules/register`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-risk-register.git src/modules/app/risk/modules/register
  ```

- **Risk Analysis** (`src/modules/app/risk/modules/analysis`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-risk-analysis.git src/modules/app/risk/modules/analysis
  ```

- **Risk Treatment** (`src/modules/app/risk/modules/treatment`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-risk-treatment.git src/modules/app/risk/modules/treatment
  ```

- **Risk Monitoring** (`src/modules/app/risk/modules/risk-monitoring`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-risk-monitoring.git src/modules/app/risk/modules/risk-monitoring
  ```

- **Risk Profile** (`src/modules/app/risk/modules/profile`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-risk-profile.git src/modules/app/risk/modules/profile
  ```

### Audit Modules
- **Audit Center** (`src/modules/app/audit/modules/audit-center`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-audit-center.git src/modules/app/audit/modules/audit-center
  ```

- **Smart Audit** (`src/modules/app/audit/modules/smart-audit`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-audit-smart.git src/modules/app/audit/modules/smart-audit
  ```

### Compliance Modules
- **Compliance Center** (`src/modules/app/compliance/modules/compliance-center`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-compliance-center.git src/modules/app/compliance/modules/compliance-center
  ```

- **Smart Compliance** (`src/modules/app/compliance/modules/smart-compliance`)
  ```bash
  git submodule add git@github.com:DigitalGRC/digrc-user-compliance-smart.git src/modules/app/compliance/modules/smart-compliance
  ```

## Local Modules (Not Submodules)

The following modules are part of the DiGRC New App Template and are **not** separate submodules:
- `src/modules/app/account` - User account and profile management
- `src/modules/app/home` - Empty Home Page
- `src/modules/user` - User authentication and management

## Environment Setup

### 1. Ensure Required Submodules Are Initialized

```bash
# Verify components and locales submodules are present
git submodule status

# If not initialized, run:
git submodule init
git submodule update --recursive
```

### 2. Create `.env` for Local Development

The environment variables for local development are maintained in the centralized configuration repository: [`rezilens-config-service`](https://github.com/DigitalGRC/rezilens-config-service)

**Steps to configure:**

1. Navigate to the configuration file:
   ```
   https://github.com/DigitalGRC/rezilens-config-service/blob/main/digrc/local/envfiles/local-config.env
   ```

2. Locate the `shared-config` section in the local-config.env file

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

**Important Notes:**
- Replace `<value-from-shared-config>` with actual values from the configuration repository
- **CRITICAL:** Set `VITE_COOKIE_DOMAIN=localhost` for authentication to work on your local machine
- Always verify these values against the latest `local-config.env`
- Never commit `.env` to version control (it's already in `.gitignore`)

### 3. Verify Setup

Run the development server to verify everything is configured correctly:

```bash
npm run dev
```

The application should start at `http://localhost:5173` (or next available port).

## Development Workflow

### Starting Development
```bash
npm run dev
```

### Building for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

## Git Workflow & Branching Strategy

We follow a structured branching strategy for all development work:

### Branch Flow
```
feature/refactor branches → PR into draft → dev → staging → main
```

### Branch Types
- **feature/[feature-name]**: New features and enhancements
- **refactor/[refactor-name]**: Code refactoring and improvements
- **bugfix/[bug-name]**: Bug fixes
- **hotfix/[fix-name]**: Critical fixes for production

### Workflow Steps
1. **Create Feature Branch**: Branch from `draft` branch
   ```bash
   git checkout draft
   git pull origin draft
   git checkout -b feature/your-feature-name
   ```

2. **Development**: Make your changes and commit regularly

3. **Pull Request**: Create PR from your branch to `draft`
    - Provide clear description of changes
    - Include any necessary documentation updates
    - Ensure all tests pass

4. **Code Review**: Wait for approval from team leads

5. **Merge to Draft**: Once approved, merge into `draft` branch

6. **Progression**: Changes move through environments:
    - `draft` → `dev` (development environment)
    - `dev` → `staging` (staging environment)
    - `staging` → `main` (production environment)

## Backend Integration

### API and Database Requirements
For any backend-related work including:
- New API endpoints
- Database schema changes
- Server-side integrations
- Authentication/authorization updates

**Contact**: Hussein Azizabadi Farahani (Backend Lead)

### API Development Process
1. Discuss requirements with backend lead
2. Define API contracts and data models
3. Coordinate frontend/backend development
4. Test integration thoroughly before deployment

## Project Structure

```
src/
├── assets/              # Static assets (CSS, images, etc.)
├── components/          # [SUBMODULE] Global Vue components
│   ├── ui/             # Auto-registered UI components
│   ├── charts/         # Chart components
│   ├── form-builder/   # Dynamic form components
│   ├── kanban/         # Kanban board components
│   ├── shared/         # Cross-module shared components
│   └── ai/             # AI Assistant components
├── composables/        # Vue composition functions
├── constants/          # Application constants
├── containers/         # Application Containers
├── layouts/            # Application layouts
├── locales/            # [SUBMODULE] Internationalization files
├── modules/
│   ├── app/            # Application modules
│   │   ├── account/    # Local: User account (not a submodule)
│   │   ├── home/       # Submodule: Home module
│   │   ├── governance/ # Container with governance submodules
│   │   ├── audit/      # Container with audit submodules
│   │   ├── risk/       # Container with risk submodules
│   │   ├── compliance/ # Container with compliance submodules
│   └── user/           # Local: User management (not a submodule)
├── plugins/            # Vue plugins
├── router/             # Vue Router configuration
├── services/           # API services
├── stores/             # Pinia stores
└── utils/              # Utility functions
```

**Note**: Directories marked with `[SUBMODULE]` are separate Git repositories managed as submodules.

## Module Structure Standards

Each module (whether submodule or local) should follow this consistent structure:

### Standard Module Structure
```
module-name/
├── components/        # Module-specific components
│   ├── forms/        # Form components
│   ├── modals/       # Modal components
│   └── tables/       # Table/list components
├── composables/      # Module-specific composables/hooks
├── constants/        # Module constants and configurations
├── router/           # Module routing configuration
│   └── routes.js     # Route definitions
├── stores/           # Module-specific Pinia stores
├── utils/            # Module utility functions and helpers
├── views/            # Module views/pages
└── index.vue         # Module entry point component
```

### File Organization Guidelines

**Components Directory (`components/`):**
- Organize by functionality (forms, modals, tables, cards, etc.)
- Use PascalCase naming (e.g., `UserProfileModal.vue`)
- Keep components focused on single responsibility

**Composables Directory (`composables/`):**
- Vue 3 composition functions for reusable logic
- Use camelCase with "use" prefix (e.g., `useUserProfile.js`)
- Export reactive state and methods

**Constants Directory (`constants/`):**
- Module-specific constants, enums, and configurations
- Use UPPER_SNAKE_CASE for constants
- Group related constants in separate files

**Router Directory (`router/`):**
- Module route definitions in `routes.js`
- Follow nested routing patterns
- Include meta information for permissions and breadcrumbs

**Stores Directory (`stores/`):**
- Pinia stores for module state management
- Use camelCase naming (e.g., `userProfileStore.js`)
- Follow Pinia composition API pattern

**Utils Directory (`utils/`):**
- Pure utility functions specific to the module
- Helper functions for data transformation, validation, etc.
- Keep functions small and testable

**Views Directory (`views/`):**
- Main page components organized by feature
- Include route-level components only

### Module Requirements

**Required Files for Each Module:**
1. **`index.vue`** - Main module component/layout
2. **`router/routes.js`** - Module routing configuration

**Example `router/routes.js`:**
```javascript
export default [
  {
    path: '/module-name',
    component: () => import('../index.vue'),
    children: [
      {
        path: 'dashboard',
        name: 'module-dashboard',
        component: () => import('../views/dashboard/Dashboard.vue')
      }
    ]
  }
]
```

### Module Development Guidelines

1. **Consistency**: All modules must follow the same folder structure
2. **Isolation**: Modules should be self-contained with minimal external dependencies
3. **Routing**: Each module manages its own routes through `router/routes.js`
4. **State Management**: Use module-specific stores, avoid global state pollution
5. **Components**: Reuse DiGRC New App Template components when possible, create module-specific when needed
6. **Naming**: Follow Vue.js and project naming conventions consistently
7. **Documentation**: Document complex composables and utility functions

## Best Practices

1. **Required Submodules**: Always initialize `components` and `locales` submodules before starting development - the application cannot function without them

2. **Environment Configuration**:
   - Use `.env` for local development (the only environment file needed)
   - Always get the latest configuration from `rezilens-config-service` repository
   - **CRITICAL**: Set `VITE_COOKIE_DOMAIN=localhost` for authentication to work locally
   - Never commit `.env` to version control

3. **Submodule Updates**: When updating components or locales:
   ```bash
   cd src/components  # or src/locales
   git pull origin draft  # or appropriate branch
   cd ../..
   git add src/components  # or src/locales
   git commit -m "update components submodule"  # or locales
   ```

4. **Module Dependencies**: Ensure required parent modules exist before adding nested submodules (e.g., governance container for governance submodules)

5. **Branch Management**: Use consistent branch strategies across all submodules following the draft → dev → staging → main flow

6. **Version Control**: Always commit submodule reference updates to the main project after updating submodule content

7. **Testing**: Test the application after adding/removing modules to ensure routing and dependencies work correctly

8. **Documentation**: Update route configurations and module documentation when adding new submodules

9. **Code Review**: All changes must go through PR review process before merging

10. **Backend Coordination**: Always coordinate with backend lead for API/database changes

11. **Module Structure**: Follow the standard module structure for consistency across all modules

12. **Component Development**: When adding or modifying shared components, work in the `digrc-components` repository and update the submodule reference in your project

13. **Localization**: When adding or updating translations, work in the `digrc-locales` repository and update the submodule reference in your project

## Support

For issues specific to:
- **DiGRC New App Template**: Contact the core development team
- **Individual Modules**: Refer to the specific module's repository issues
- **Backend/API Issues**: Contact Hussein Azizabadi Farahani (Backend Lead)
- **Setup Questions**: Consult this guide or reach out to the development team

## Contributing

1. Use the GitHub template to create your new repository
2. Add your required submodules
3. Create feature branch from `draft`
4. Make your changes following coding standards and module structure guidelines
5. Submit pull request to `draft` branch with clear documentation
6. Wait for code review and approval
7. Follow the merge process through environments

---
