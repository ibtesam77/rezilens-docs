# Risk Management Module - Developer Manual

## Overview

### Purpose
The Risk Management module is designed to provide organizations with a **comprehensive and systematic approach to managing risks** in alignment with **ISO 31000 standards**. It enables organizations to **identify potential risks**, **assess their likelihood and impact**, and **implement effective treatment strategies** to mitigate adverse effects. By centralizing risk information in a single repository, the module ensures transparency, accountability, and ease of reporting across all levels of the organization.

The module also incorporates **advanced risk analysis tools**, including qualitative and quantitative assessments, AI-assisted scoring, and risk heatmaps, allowing decision-makers to gain **real-time insights into the organization’s risk landscape**. Governance features such as **risk appetite definitions, key risk indicators (KRIs), and risk committees** provide structured oversight and help align risk management efforts with organizational objectives.

Furthermore, the Risk Management module supports **automated workflows and task tracking**, ensuring that risk treatment plans are executed efficiently and monitored continuously. Historical data, audit trails, and reporting capabilities provide the organization with the ability to **review trends, demonstrate compliance, and improve resilience over time**. Overall, this module empowers organizations to **proactively manage uncertainties, reduce potential losses, and make informed strategic decisions**.

---

### Key Features
- **Risk Governance Framework**
    - Define and manage risk appetite, tolerance levels, and governance structures.
    - Establish and monitor Key Risk Indicators (KRIs).
    - Create and manage risk committees with assigned roles and responsibilities.

- **Risk Register & Repository**
    - Centralized risk universe for capturing potential risks from multiple sources.
    - Structured risk repository with categories (operational, financial, IT, compliance, etc.).
    - Import/export functionality via API or CSV for integration with other systems.

- **Risk Analysis**
    - Qualitative and quantitative analysis of risks (likelihood, impact, residual).
    - Threat and vulnerability mapping for scenario-based analysis.
    - AI-assisted scoring, risk heatmaps, and metadata collection.

- **Risk Treatment**
    - Support for ISO 31000 treatment strategies: accept, avoid, transfer, or mitigate.
    - Automated control recommendations based on industry best practices.
    - Task assignment and workflow automation with progress tracking.

- **Risk Monitoring & Tracking**
    - Kanban boards for task tracking and progress visualization.
    - Continuous monitoring of treatment effectiveness and residual risks.
    - Risk sign-off process with archiving for audit and compliance purposes.

- **Risk Profile & Reporting**
    - Customizable dashboards for real-time risk insights.
    - Heatmaps and analytical reports for management and auditors.
    - Historical archives and audit trails for transparency and compliance.



### Module Structure
```
Risk/
├── composer.json
├── config/
│   ├── module.config.php
│   └── module.permission.php
├── docs/
│   └── detail-example.json
├── LICENSE
├── README.md
└── src/
    ├── Factory/
    │   ├── Handler/
    │   │   ├── Admin/
    │   │   │   ├── AddHandlerFactory.php
    │   │   │   ├── ListHandlerFactory.php
    │   │   │   ├── StatusHandlerFactory.php
    │   │   │   └── UpdateHandlerFactory.php
    │   │   ├── Api/
    │   │   │   ├── AddHandlerFactory.php
    │   │   │   ├── Ai/
    │   │   │   │   └── SearchHandlerFactory.php
    │   │   │   ├── AnalysisHandlerFactory.php
    │   │   │   ├── AssignHandlerFactory.php
    │   │   │   ├── Category/
    │   │   │   │   ├── AddHandlerFactory.php
    │   │   │   │   ├── ListHandlerFactory.php
    │   │   │   │   ├── TreeHandlerFactory.php
    │   │   │   │   └── UpdateHandlerFactory.php
    │   │   │   ├── ExportHandlerFactory.php
    │   │   │   ├── ImportHandlerFactory.php
    │   │   │   ├── ListHandlerFactory.php
    │   │   │   ├── Pestle/
    │   │   │   │   └── ListHandlerFactory.php
    │   │   │   ├── ProfileHandlerFactory.php
    │   │   │   ├── ResponseHandlerFactory.php
    │   │   │   ├── StatusHandlerFactory.php
    │   │   │   ├── TaskHandlerFactory.php
    │   │   │   ├── TrackHandlerFactory.php
    │   │   │   └── UpdateHandlerFactory.php
    │   │   └── InstallerHandlerFactory.php
    │   ├── Middleware/
    │   │   ├── RiskAccessMiddlewareFactory.php
    │   │   ├── RiskAddMiddlewareFactory.php
    │   │   ├── RiskCategoryAccessMiddlewareFactory.php
    │   │   ├── RiskTaskMiddlewareFactory.php
    │   │   └── RiskUpdateMiddlewareFactory.php
    │   └── Service/
    │       └── RiskServiceFactory.php
    ├── Handler/
    │   ├── Admin/
    │   │   ├── AddHandler.php
    │   │   ├── ListHandler.php
    │   │   ├── StatusHandler.php
    │   │   └── UpdateHandler.php
    │   ├── Api/
    │   │   ├── AddHandler.php
    │   │   ├── Ai/
    │   │   │   └── SearchHandler.php
    │   │   ├── AnalysisHandler.php
    │   │   ├── AssignHandler.php
    │   │   ├── Category/
    │   │   │   ├── AddHandler.php
    │   │   │   ├── ListHandler.php
    │   │   │   ├── TreeHandler.php
    │   │   │   └── UpdateHandler.php
    │   │   ├── ExportHandler.php
    │   │   ├── ImportHandler.php
    │   │   ├── ListHandler.php
    │   │   ├── Pestle/
    │   │   │   └── ListHandler.php
    │   │   ├── ProfileHandler.php
    │   │   ├── ResponseHandler.php
    │   │   ├── StatusHandler.php
    │   │   ├── TaskHandler.php
    │   │   ├── TrackHandler.php
    │   │   └── UpdateHandler.php
    │   └── InstallerHandler.php
    ├── Middleware/
    │   ├── RiskAccessMiddleware.php
    │   ├── RiskAddMiddleware.php
    │   ├── RiskCategoryAccessMiddleware.php
    │   ├── RiskTaskMiddleware.php
    │   └── RiskUpdateMiddleware.php
    ├── Module.php
    └── Service/
        ├── RiskService.php
        └── ServiceInterface.php

```

---

## Architecture


### Data Flow

Laminas Module Structure:

1. **Middleware** – Handles request pre-processing, authentication, and authorization.
2. **Handler** – Main business logic layer.
3. **Service** – Encapsulates domain logic and orchestrates calls to repositories or external systems.
4. **Repository** – Manages data persistence with your database.

### Interaction Scenarios (Sample)

```
Client Request
     │
     ▼
Middleware → Handler → Service → Repository → Database
                     │
                     ▼
               External API / External Service (optional)
                     │
                     ▼
                n8n Workflow (optional)
```



### Interaction Scenarios - Architecture Flow (Advance)

```
Client Request
     │
     ▼
┌───────────────────┐
│     Middleware    │  ← Validates, authenticates, and authorizes requests
└───────────────────┘
     │
     ▼
┌───────────────────┐
│     Handler       │  ← Implements business logic and orchestrates service calls
└───────────────────┘
     │
     ▼
┌───────────────────┐
│     Service       │  ← Encapsulates domain logic, interacts with repositories or external systems
└───────────────────┘
     │
     ▼
┌───────────────────┐
│     Repository    │  ← Manages database operations (CRUD)
└───────────────────┘
     │
     ▼
┌───────────────────┐
│     Database      │  ← Stores persistent data
└───────────────────┘
     │
     ▼
┌───────────────────────────────────┐
│ External API / Service (Optional) │  ← Interacts with third-party services when required
└───────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│      n8n Workflow (Optional)    │  ← Handles asynchronous or automated processes
└─────────────────────────────────┘
```


**Notes:**
- Sometimes the **Service** calls external APIs directly.
- Some operations are handled asynchronously via **n8n workflow**.
- Middleware ensures requests are valid and authorized before reaching handlers.

---

## Database Schema

### Core Tables

#### `grc_nexus_risk`
```sql
CREATE TABLE IF NOT EXISTS `grc_nexus_risk`
(
    `id`            INT(10) UNSIGNED    NOT NULL AUTO_INCREMENT,
    `slug`          VARCHAR(255)                 DEFAULT NULL,
    `title`         VARCHAR(1000)       NOT NULL DEFAULT '',
    `status`        TINYINT(1) UNSIGNED NOT NULL DEFAULT '1',
    `framework_id`  INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `domain_id`     INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `control_id`    INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `parent_id`     INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `parent_slug`   VARCHAR(255)                 DEFAULT NULL,
    `display_order` INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `is_custom`     TINYINT(1) UNSIGNED NOT NULL DEFAULT '0',
    `user_id`       INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `owner_id`      INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `company_id`    INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `time_create`   INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `time_update`   INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `source`        VARCHAR(32)         NOT NULL DEFAULT '', # compliance / maturity / audit
    `state`         VARCHAR(32)         NOT NULL DEFAULT 'pre-register',
    `priority`      VARCHAR(32)         NOT NULL DEFAULT 'medium',
    `impact`        INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `likelihood`    INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `rank`          INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `level`         VARCHAR(32)         NOT NULL DEFAULT 'n-a',
    `information`   JSON,
    PRIMARY KEY (`id`),
    UNIQUE KEY `slug` (`slug`)
    );
```

#### `grc_nexus_category`
```sql
CREATE TABLE IF NOT EXISTS `grc_nexus_category`
(
    `id`            INT(10) UNSIGNED    NOT NULL AUTO_INCREMENT,
    `slug`          VARCHAR(255)                 DEFAULT NULL,
    `title`         VARCHAR(1000)       NOT NULL DEFAULT '',
    `source`        VARCHAR(32)         NOT NULL DEFAULT '', # risk / compliance / maturity / audit
    `status`        TINYINT(1) UNSIGNED NOT NULL DEFAULT '1',
    `framework_id`  INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `domain_id`     INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `parent_id`     INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `display_order` INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `is_custom`     TINYINT(1) UNSIGNED NOT NULL DEFAULT '0',
    `user_id`       INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `company_id`    INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `time_create`   INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `time_update`   INT(10) UNSIGNED    NOT NULL DEFAULT '0',
    `information`   JSON,
    PRIMARY KEY (`id`),
    UNIQUE KEY `slug` (`slug`)
    );
```
---

### API Reference

#### Base URL
`{{BASE_URL}}`

#### Authentication
All endpoints require a `token` header:
```
token: {{TOKEN}}
```

---

### 1. Risk Category

- **List Categories**
    - Method: POST
    - URL: `/risk/category/list`
    - Body: urlencoded `{ limit: 10000 }`

- **Add Category**
    - Method: POST
    - URL: `/risk/category/add`
    - Body (JSON):
  ```json
  {
    "title": "string",
    "description": "string",
    "parent_id": 0
  }
  ```

- **Update Category**
    - Method: POST
    - URL: `/risk/category/update`
    - Body (JSON):
  ```json
  {
    "id": 0,
    "title": "string",
    "description": "string"
  }
  ```

- **Category Tree**
    - Method: POST
    - URL: `/risk/category/tree`
    - Body: empty urlencoded

---

### 2. Risk PESTLE

- **List PESTLE**
    - Method: POST
    - URL: `/risk/pestle/list`
    - Body: empty urlencoded

---

### 3. AI Risk Search

- **Search AI**
    - Method: POST
    - URL: `/risk/ai/search`
    - Body (urlencoded):
        - `message` (string)
        - `limit` (integer)

---

### 4. Risk Management

- **Add Risk**
    - Method: POST
    - URL: `/risk/add`
    - Body (urlencoded):
        - `title`, `framework_id`, `domain_id`, `type`, `priority`

- **Assign Risk**
    - Method: POST
    - URL: `/risk/assign`
    - Body: empty urlencoded

- **Update Risk**
    - Method: POST
    - URL: `/risk/update`
    - Body: JSON with fields like `id`, `title`, `impact`, `likelihood`, `asset`, `threat`, `vulnerability`, etc.

- **Risk Status**
    - Method: POST
    - URL: `/risk/status`
    - Body (JSON): `{ "id": 0 }`

- **List Risks**
    - Method: POST
    - URL: `/risk/list`
    - Body (JSON): `{ "limit": 20, "page": 1 }`

- **Risk Analysis**
    - Method: POST
    - URL: `/risk/analysis`
    - Body (urlencoded): `{ "framework_id": 0 }`

- **Risk Response**
    - Method: POST
    - URL: `/risk/response`
    - Body (urlencoded): `{ "framework_id": 0 }`

- **Risk Profile**
    - Method: POST
    - URL: `/risk/profile`
    - Body (urlencoded): `{ "framework_id": 0 }`

- **Import Risks**
    - Method: POST
    - URL: `/risk/import`
    - Body: form-data `attach` (file)

- **Export Risks**
    - Method: POST
    - URL: `/risk/export`
    - Body: empty form-data

## State Management

### Redux Store Structure

Here's a sample structure for the Redux store used in the Risk Management module:

```javascript
const initialState = {
  risks: {
    list: [],           // Array of risk objects
    selectedRisk: null, // Currently selected risk
    loading: false,     // Loading state for API calls
    error: null         // Error messages
  },
  categories: {
    list: [],
    loading: false,
    error: null
  },
  pestle: {
    list: [],
    loading: false,
    error: null
  },
  aiSearch: {
    results: [],
    loading: false,
    error: null
  },
  profile: {
    data: {},
    loading: false,
    error: null
  }
};

export default initialState;
```

### Notes:

* Each slice corresponds to a domain entity (`risks`, `categories`, `pestle`, etc.).
* `loading` flags help manage UI state during asynchronous API calls.
* `error` fields capture any API or business logic errors.
* `selectedRisk` is used to store details of the currently viewed or edited risk.

---

### Common Issues

#### 1. Laminas MVC Deprecation
**Problem**: Certain Laminas MVC components are being deprecated.
**Solution**:
* Review Laminas documentation for updated practices.
* Refactor controllers and modules to follow Laminas Mezzio or middleware-based architecture.
* Update dependencies to latest supported versions.
* Ensure all routes and services are compatible with the new approach.

---

## Changelog

### [2.0.1] - 2025-08-24
#### Update
- Fix some bugs


### [1.0.0] - 2024-x-x
#### Added
- Initial release of the Risk Management module.
- Basic Create, Read, Update, Delete (CRUD) operations for risks and categories.
- Asset categorization features.
- Maintenance tracking for assets.

---

## Contributing

When contributing to this **PHP Laminas module** and its **REST API**:

1. Follow the established **Laminas MVC and module patterns**.
2. Write comprehensive **PHPUnit tests** for new features in the module.
3. Update this documentation, including API references and examples.
4. Ensure all **DTOs and API response structures** are properly defined.
5. Follow the **Pull Request template** requirements.
6. Consider **backward compatibility** for existing API endpoints.
7. Maintain proper **REST API conventions** (HTTP methods, status codes, request/response formats).
8. Use **middleware and services consistently** for handling authentication, validation, and business logic.
9. Validate all inputs and sanitize outputs for security.
10. Keep code consistent with **PSR standards** and Laminas coding guidelines.

---

**Last Updated**: August 2025  
**Module Version**: 2.0.0 — From the beginning of documentation, all modules start at version 2 and development continues based on this version  
**Maintained By**: Rezilens Development Team
