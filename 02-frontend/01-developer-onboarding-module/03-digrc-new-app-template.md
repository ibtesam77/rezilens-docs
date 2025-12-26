# Digrc new app template Developer Overview

## Table of Contents
- [Introduction](#introduction)
- [Development Setup](#development-setup)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Module Architecture](#module-architecture)
- [Component System](#component-system)
- [State Management](#state-management)
- [Routing & Navigation](#routing--navigation)
- [Styling & Theming](#styling--theming)
- [Services & API](#services--api)
- [Internationalization](#internationalization)
- [Development Workflow](#development-workflow)
- [Key Conventions](#key-conventions)

## Introduction

Digrc new app template is a comprehensive Governance, Risk & Compliance (GRC) platform built with Vue 3 and modern web technologies. This document provides new developers with a complete understanding of the codebase structure, architecture patterns, and development workflow.

## Development Setup

### Prerequisites
- Node.js (v18.x or higher recommended)
- npm package manager
- Git with SSH access configured

### Quick Start Commands
```bash
# Install dependencies
npm install

# Development server
npm run dev

# Production build
npm run build

# Preview production build
npm run preview
```

### Environment Configuration

The environment variables for local development are maintained in the centralized configuration repository: [`rezilens-config-service`](https://github.com/DigitalGRC/rezilens-config-service)

#### Setting Up Local Environment

1. **Navigate to the configuration file:**
   ```
   https://github.com/DigitalGRC/rezilens-config-service/blob/main/digrc/local/envfiles/local-config.env
   ```

2. **Locate the `shared-config` section** in the local-config.env file

3. **Create `.env` in the project root** with values from `https://github.com/DigitalGRC/rezilens-config-service/blob/main/digrc/local/envfiles/local-config.env`

#### Example `.env` Configuration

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

#### Important Notes
- **CRITICAL**: Set `VITE_COOKIE_DOMAIN=localhost` for authentication to work on your local machine
- Replace `<value-from-shared-config>` with actual values from the configuration repository
- Always verify these values against the latest `local-config.env`
- **Never commit `.env`** to version control (it's already in `.gitignore`)
- `.env` is the **only** environment file needed for local development

**For detailed setup instructions, see [SETUP.md](SETUP.md) or [FRONTEND-DEVELOPER-SETUP.md](FRONTEND-DEVELOPER-SETUP.md).**

## Technology Stack

### Core Frontend Technologies
- **Framework**: Vue 3 with Composition API
- **Build Tool**: Vite 6.2.0
- **Type Checking**: TypeScript (partial)
- **State Management**: Pinia
- **Router**: Vue Router 4 with nested routes

### UI & Styling
- **CSS Framework**: Tailwind CSS + SCSS
- **Component Library**: DaisyUI
- **Charts**: ECharts for data visualization
- **Icons**: Custom icon system
- **Responsive Design**: Mobile-first approach

### Form & Validation
- **Form Handling**: Vee-validate
- **Validation**: Yup schema validation
- **File Upload**: Custom BaseFileUpload component
- **Dynamic Forms**: Custom form-builder system

### Additional Libraries
- **HTTP Client**: Custom fetch wrapper (useMyFetch) powered by VueUse
- **Internationalization**: Vue I18n (English, Arabic)
- **PDF Generation**: pdfmake
- **Real-time Communication**: Socket.io client
- **Drag & Drop**: vuedraggable
- **Date Handling**: standard date pickers

## Project Structure

```
src/
├── assets/                  # Static assets
│   ├── css/                # Global styles and SCSS files
│   ├── images/             # Application images
│   └── logos/              # Brand logos
├── components/             # Reusable components
│   ├── ui/                 # Auto-registered base UI components
│   ├── charts/             # ECharts visualization components
│   ├── form-builder/       # Dynamic form system
│   ├── kanban/             # Kanban board components
│   ├── ai/                 # AI Assistant components
│   ├── chat/               # Chat system components
│   └── shared/             # Cross-module shared components
├── composables/            # Global Vue composables for reusable logic
├── constants/              # Global application constants and configuration
├── containers/             # Layout container components
├── layouts/                # Page layout templates
├── locales/                # i18n translation files
├── modules/
│   ├── app/                # Application modules
│   │   ├── account/        # Local: User account (not a submodule)
│   │   ├── home/           # Submodule: Home module
│   │   ├── governance/     # Container with governance submodules
│   │   ├── audit/          # Container with audit submodules
│   │   ├── risk/           # Container with risk submodules
│   │   ├── compliance/     # Container with compliance submodules
│   │   └── [other modules] # Additional feature modules
│   └── user/               # Authentication and user management
├── plugins/                # Vue plugins and global configurations
├── router/                 # Global router configuration and guards
├── services/               # Global API services and external integrations
├── stores/                 # Global Pinia store definitions (system-wide stores)
├── types/                  # TypeScript type definitions
└── utils/                  # Global utility functions and helpers
```

## Module Architecture

### Standard Module Structure
Each module follows this standardized structure:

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

### Store Organization Strategy
- **Global Stores** (`src/stores/`): System-wide state (user, general, locale, menu)
- **Module Stores** (`module-name/stores/`): Module-specific state management

#### When to Use Global vs Module Stores:
- **Global Stores**: User authentication, app settings, navigation, cross-module shared state
- **Module Stores**: Feature-specific data, local component state, module business logic

### Module-Based Architecture
The application follows a domain-driven design with modules under `src/modules/`. Each module is self-contained and includes:
- **router/routes.js**: Module-specific routing definitions
- **views/**: Page components with nested routing support
- **components/**: Module-specific reusable components organized by type
- **stores/**: Module-specific Pinia stores for local state management
- **composables/**: Module-specific logic and reusable functions
- **constants/**: Module-level configuration and constants
- **utils/**: Module-specific utility functions
- **index.vue**: Main entry point for the module

### Component Hierarchy
```
App.vue
├── Layouts (AppLayout, UserLayout, HomeLayout)
│   ├── Containers (TheHeader, SideBar, TheFooter)
│   └── Module Views
│       ├── Page Components
│       └── Feature Components
│           ├── Forms
│           ├── Modals
│           └── Tables
```

## Component System

### Auto-Registered UI Components
Located in `src/components/ui/`, these components are automatically registered globally via `src/plugins/gloabl-components.js`:

#### Base Components
- **BaseButton**: Standardized button component
- **BaseCard**: Card layout wrapper
- **BaseTable**: Data table with pagination
- **BasePagination**: Pagination controls
- **BaseMenu**: Dropdown menu component
- **BaseTooltip**: Tooltip functionality
- **BaseFileUpload**: File upload with progress

#### Form Components
- **TextInput**: Text input with validation
- **TextareaInput**: Textarea with validation
- **VSelect**: Custom select dropdown
- **SearchInput**: Search input with debouncing
- **Datepicker**: Date picker component

#### UI Components
- **Modal**: Modal dialog system
- **DropDown**: Generic dropdown component
- **NoData**: Empty state component
- **SpinnerLoading**: Loading indicator
- **Breadcrumb**: Navigation breadcrumbs
- **PerPage**: Items per page selector

### Specialized Component Libraries

#### Charts (`src/components/charts/`)
- **PieChart, BarChart, LineChart**: Standard chart types
- **RadarChart**: Multi-dimensional data visualization
- **GanttChart**: Project timeline visualization
- **HeatmapChart**: Data density visualization
- **CircularProgressGauge**: Progress indicators
- **LocationMap**: Geographic data visualization

#### Form Builder (`src/components/form-builder/`)
Dynamic form system with drag-and-drop capabilities:
- **DynamicFormRenderer**: Renders forms from JSON schemas
- **Element Components**: Input, Select, Checkbox, Radio, Upload, etc.
- **Layout Components**: Headings, Dividers, Submit buttons

#### Kanban System (`src/components/kanban/`)
- **KanbanBoard**: Main kanban container
- **KanbanColumn**: Individual kanban columns with drag-and-drop

## State Management

### Global Pinia Stores (`src/stores/`)
- **user.js**: User authentication, profile, and company/framework switching
- **general.js**: Application-wide settings and preferences
- **locale.js**: Internationalization state
- **menu.js**: Navigation menu state

### Module-Specific Stores
Each module can have its own stores in `module-name/stores/` for:
- Feature-specific data management
- Local component state
- Module business logic
- API data caching

### State Patterns
```javascript
// Example global store structure
export const useUserStore = defineStore('user', () => {
    const currentUser = ref(getCurrentUser())
    const processing = ref(false)

    const login = async (credentials) => {
        // Store actions
    }

    return { currentUser, processing, login }
})

// Example module store structure
export const useRiskStore = defineStore('risk', () => {
    const risks = ref([])
    const currentRisk = ref(null)

    const fetchRisks = async () => {
        // Module-specific logic
    }

    return { risks, currentRisk, fetchRisks }
})
```

## Routing & Navigation

### Route Structure
- **Nested Routes**: Organized by feature modules
- **Auth Guards**: Role-based access control using `src/utils/auth.guard.js`
- **Dynamic Routes**: Support for multi-tenancy and framework switching
- **Route Meta**: Handles permissions and layout requirements

### Module Route Integration
```javascript
// Module route configuration example
// modules/governance/router/routes.js
export default [
    {
        path: '/governance',
        name: 'governance',
        component: () => import('../index.vue'),
        children: [
            {
                path: 'company-profile',
                name: 'governance.company-profile',
                component: () => import('../views/CompanyProfile.vue'),
                meta: { permission: 'GOVERNANCE_VIEW' }
            }
        ]
    }
]
```

## Styling & Theming

### CSS Architecture
- **Global Styles**: `src/assets/css/main.scss`
- **Tailwind CSS**: Utility-first CSS framework
- **DaisyUI**: Pre-built component themes
- **SCSS**: Component-specific styling

### Theme System
```javascript
// Tailwind configuration with DaisyUI themes
daisyui: {
    themes: [
        {
            light: {
                primary: "#009ca7",
                secondary: "#00d5d3",
                accent: "#c9cbce"
            }
        },
        { dim: { /* Dark theme */ } }
    ]
}
```

### RTL/LTR Support
- **Direction Classes**: `.direction-rtl`, `.direction-ltr`
- **Font Classes**: `.font-rtl` (Vazirmatn), `.font-ltr` (Titillium Web)
- **Language-Aware Layouts**: Automatic direction switching

## Services & API

### API Layer
- **Main Service**: `src/services/API.js` (global API definitions)
- **Custom Fetch**: `src/composables/my-fetch.js` (powered by VueUse)
- **Token Management**: Automatic JWT refresh and error handling
- **Multi-Service Architecture**: Support for multiple backend endpoints

### Service Patterns
```javascript
// Global API service structure
export default {
    login(payload) {
        return useMyFetch(baseUrl, "user/authentication/login").json().post(payload)
    },
    signOut(payload) {
        return useMyFetch(baseUrl, "user/authentication/logout").json().post(payload)
    },
}
```

## Internationalization

### Language Support
- **Languages**: English (en), Arabic (ar)
- **Files**: `src/locales/[lang].json`
- **Dynamic Loading**: Language switching without page refresh
- **Fallback**: English as fallback language

### Usage Patterns
```javascript
// In components
const { t: $t } = useI18n()
$t('general.help') // Translates to appropriate language
```

## Development Workflow

### Code Organization Principles
1. **Feature-First**: Group related code by business domain
2. **Component Isolation**: Keep components focused and reusable
3. **Store Locality**: Use module stores for feature-specific state, global stores for system state
4. **Composable Logic**: Extract reusable logic into appropriate composables
5. **Type Safety**: Use TypeScript where beneficial

### File Naming Conventions
- **Components**: PascalCase (e.g., `UserProfile.vue`)
- **Composables**: camelCase with `use` prefix (e.g., `useAuth.js`)
- **Stores**: camelCase (e.g., `userStore.js`)
- **Utilities**: camelCase (e.g., `formatDate.js`)

### Development Patterns

#### Composition API Usage
```javascript
// Preferred pattern for new components
<script setup>
import { ref, computed, onMounted } from 'vue'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()
const loading = ref(false)

const computedValue = computed(() => {
    return userStore.currentUser?.name || 'Guest'
})

onMounted(async () => {
    await loadData()
})
</script>
```

#### Component Communication
```javascript
// Props and Emits
const props = defineProps({
    modelValue: String,
    disabled: Boolean
})

const emit = defineEmits(['update:modelValue', 'change'])
```

## Key Conventions

### Module Development Guidelines
1. **Self-Contained Modules**: Each module should be independent and reusable
2. **Consistent Structure**: Follow the standard module structure for all new modules
3. **Store Strategy**: Use module stores for local state, global stores for shared state
4. **Component Organization**: Group components by type (forms, modals, tables)
5. **Route Naming**: Use dot notation for nested routes (e.g., `governance.company-profile`)

### Security Considerations
- **JWT Tokens**: Stored securely with automatic refresh
- **CSRF Protection**: Implemented in API layer
- **Permission-Based Access**: Role-based route guards
- **Input Validation**: Client and server-side validation

### Performance Optimizations
- **Lazy Loading**: Routes and components loaded on demand
- **Virtual Scrolling**: For large data lists
- **Image Optimization**: Lazy loading and compression
- **Code Splitting**: Automatic via Vite

### Accessibility
- **Semantic HTML**: Proper use of HTML elements
- **ARIA Labels**: Screen reader support
- **Keyboard Navigation**: Full keyboard accessibility
- **Color Contrast**: WCAG compliant color schemes

## Working with the Codebase

### Adding New Features
1. **Create Module Structure**: Follow the standard module template
2. **Module Stores**: Add stores in `module/stores/` if needed
3. **Define Routes**: Add to module router and integrate with main router
4. **Update Permissions**: Add role-based access if needed
5. **Add Translations**: Include i18n keys for all text
6. **Test Integration**: Verify with existing systems

### Adding New Modules
```bash
# Create new module structure
mkdir -p src/modules/app/new-module/{components/{forms,modals,tables},composables,constants,router,stores,utils,views}

# Create entry point
touch src/modules/app/new-module/index.vue

# Create route file
touch src/modules/app/new-module/router/routes.js
```

### Common Tasks
- **New Component**: Create in appropriate module/components/ or components/ui for global
- **New Route**: Add to module router and update navigation
- **New API Endpoint**: Add to services/API.js for global or module utils for local
- **New Store**: Create in module/stores/ for local state or stores/ for global
- **Styling Changes**: Use Tailwind utilities, SCSS for complex styles

### Store Decision Matrix
| State Type | Location | Example |
|------------|----------|---------|
| User authentication | `src/stores/user.js` | Login state, user profile |
| Navigation menu | `src/stores/menu.js` | Menu items, active states |
| Module-specific data | `module/stores/` | Risk data, assessment results |
| Component local state | Component `ref/reactive` | Input values, modal visibility |

## Environment Best Practices

### Local Development
- **Always use `.env`**: This is the only environment file needed for local development
- **Get latest configuration**: Always reference the latest values from `rezilens-config-service` repository
- **Critical setting**: Ensure `VITE_COOKIE_DOMAIN=localhost` is set for authentication to work
- **Never commit `.env`**: It's already in `.gitignore` for security

### Configuration Management
- **Centralized config**: All environment configurations are maintained in the `rezilens-config-service` repository
- **Single source of truth**: Always verify configuration values against `local-config.env`
- **Environment consistency**: This approach ensures consistency across all developer environments


---

This overview provides the foundation for understanding and contributing to the digrc new app template codebase. For specific implementation details, refer to the existing code examples and follow established patterns.
