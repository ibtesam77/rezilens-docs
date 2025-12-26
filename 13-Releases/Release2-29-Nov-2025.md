# Release Document - 29 Nov 2025

**Release Date:** 29 Nov 2025
**Release Manager:** Sharoz Akbar
**Release Type:** Major 

---

## Executive Summary

Brief overview of this release, including key features, improvements, and business impact.

---

## Release Information

### Version Details

- **Current Version:** [e.g., v2.3.0]
- **Previous Version:** [e.g., v2.2.1]
- **Branch/Tag:** [e.g., release/v1]

### Release Timeline

- **Code Freeze:** 26 Nov 2025
- **QA Sign-off:**  28 Nov 2025
- **Dev Deployment:** 29 Nov 2025
- **Production Deployment:** 


---

## Features & Changes
### New Features

1. **Workflow Service-New**
    - Description: Domain service now reactive to framework filter in assessments, with improved state management and empty state components
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1569
    - Components: digrc-workflow-service (new), digrc-Postgres,
    - Owner: Mahdi
    - Database Change: 
    - Config Change:
      * CONTAINER_NAME=digrc_n8n
      * DB_POSTGRESDB_DATABASE=digrc_db
      * DB_POSTGRESDB_HOST=digrc_postgres
      * DB_POSTGRESDB_PASSWORD=digrc_password
      * DB_POSTGRESDB_PORT=5432
      * DB_POSTGRESDB_USER=digrc_user
      * DB_TYPE=postgresdb
      * EXECUTIONS_DATA_MAX_AGE=168
      * EXECUTIONS_DATA_PRUNE=true
      * EXECUTIONS_MODE=regular
      * GENERIC_TIMEZONE=Asia/Dubai
      * N8N_BASIC_AUTH_ACTIVE=true
      * N8N_BASIC_AUTH_PASSWORD=digrc_password
      * N8N_BASIC_AUTH_USER=digrc_user
      * N8N_DIAGNOSTICS_ENABLED=true
      * N8N_ENCRYPTION_KEY=key
      * N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true
      * N8N_HOST=localhost
      * N8N_LOG_LEVEL=info
      * N8N_LOG_OUTPUT=console
      * N8N_METRICS=true
      * N8N_PORT=5678
      * N8N_PROTOCOL=http
      * N8N_RUNNERS_ENABLED=true
      * TIMEZONE=Asia/Dubai
      * TZ=Asia/Dubai
      * WEBHOOK_URL=http://localhost:5678/
      * MYSQL_DB_NAME=digrc_db
      * MYSQL_DB_PASSWORD=digrc_password
      * POSTGRES_CONTAINER=digrc_postgres
      * PGADMIN_CONTAINER=digrc_pgadmin
      * PGADMIN_PORT=5050
      * PGADMIN_DEFAULT_EMAIL=hossein@digrc.com
      * PGADMIN_DEFAULT_PASSWORD=digrc_password
    - Impact: High
    - Sample docker compose:
```yaml
services:
  digrc_n8n_webhook:
    image: registry-devops.digrc.com/rezilens/grc-platform/digrc-workflow:webhook-draft-latest
    container_name: digrc_n8n_webhook
    restart: always
    env_file:
      - .env
    entrypoint: ["/bin/sh", "-c"]
    command: "n8n start"
    ports:
      - "${N8N_PORT:-5678}:5678"
    networks:
      - digrc-network

  digrc_n8n_worker:
    image: registry-devops.digrc.com/rezilens/grc-platform/digrc-workflow:worker-draft-latest
    container_name: digrc_n8n_worker
    restart: always
    env_file:
      - .env
    entrypoint: ["/bin/sh", "-c"]
    command: "n8n worker"
    networks:
      - digrc-network

networks:
  digrc-network:
    external: true

```


### Enhancements

1. **Framework & Assessment Reactive Domain Filtering**
    - Description: Domain service now reactive to framework filter in assessments, with improved state management and empty state components
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1569
    - Components: digrc-user-panel (Assessment Module)
    - Owner: Amir
    - Config Change: NA
    - Document updated: NA

2. **Password Security Enhancement**
    - Description: Updated password validation requirements from 8 to 12 characters minimum with improved pattern validation
    - Ticket: GRCPRD-1604
    - Components: digrc-user-panel, digrc-admin-panel
    - Impact: High
    - Owner: Javad
    - Config Change: NA
    - Document updated: NA

3. **Improved LocalStorage Safety**
    - Description: Enhanced localStorage handling with error protection for better browser compatibility
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1681
    - Components:  digrc-user-panel ,  digrc-admin-panel (Core)
    - Impact: Medium
    - Owner: Amir
    - Config Change: NA
    - Document updated: NA

4. **Reactive Menu System**
    - Description: Menu items now reactive with improved filtering based on permissions and context
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-810
    - Components:  digrc-user-panel (Core Navigation)
    - Impact: Medium
    - Owner: Amir
    - Config Change: NA
    - Document updated: NA

5. **Assessment Workflow Improvements**
    - Description: Domain reset after framework selection, filter state persistence in query parameters, improved empty states
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1574
    - Components:  digrc-user-panel (Assessment Module)
    - Impact: High
    - Owner: Amir
    - Config Change: NA
    - Document updated: NA

6. **Framework Module Improvements**
    - Description: Comprehensive improvements to framework management including:
      - Fixed navigation: Controls button now correctly navigates to controls page with proper filtering
      - Enhanced Framework List Table: Increased title column width for single-line display, added sorting functionality with correct default sort
      - Improved control associations: Added support for tasks, policies, risks, and issues for selected controls
      - Enhanced filtering: All filters verified and working correctly across the module with filter state persistence in query parameters
      - Overall UX improvements throughout the framework section
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1578
    - Components:  digrc-user-panel (Frameworks Module)
    - Impact: High
    - Owner: Amir
    - Config Change: NA
    - Document updated: NA

7. **Governance Module Refactoring & Org-Chart Integration**
    - Description: Major refactoring of governance pages with new visualization capabilities:
      - Refactored Asset tree for improved performance and user experience
      - Refactored Company Structure pages with enhanced layout and functionality
      - Added new overview page in Strategy Planning module
      - Integrated new Org-Chart visualization component for organizational hierarchy display
      - Improved navigation and data visualization across governance workflows
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1479
    - Components:  digrc-user-panel (Governance Module - Assets Management, Company Structure, Strategy Planning)
    - Impact: High
    - Owner: Amir
    - Config Change: NA
    - Document updated: NA

8. **Add new config for Risk Ai Help workflow**
    - Description: New config key added for Risk AI Core workflow and we should add a config in .env file and apply in after setup workflow for all environments
    - Ticket: -
    - Components: digrc-api-service
    - Owner: Husein
    - Config Change: 
      * WORKFLOW_WEBHOOK_RISK_HELP : (value will become from workflow)
    - Document updated: NA


9. Control Modal Tabs Optimization with Caching and Permissions
      - Description: Optimized control information modal tabs to prevent duplicate API calls using KeepAlive caching, lazy loading, and permission-based tab filtering. Reduced
  initial API calls from 6 to 1, with dynamic component rendering and shouldLoad prop implementation across all tab components (Risk, Policy, Task, Issue, Improvement)
      - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1754
      - Components: digrc-user-panel (Frameworks Module - ViewControlInformationModal, RiskTab, PolicyTab, TaskTab, IssueTab, ImprovementTab)
      - Owner: Amir
      - Config Change: NA
      - Document updated: NA

  

### Bug Fixes

1. **Sidebar ProfileOptions Key Bug**
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1615
    - Severity: Low
    - Components:  digrc-user-panel , digrc-admin-panel (Sidebar)
    - Description: use key in ProfileOptions component
    - Owner: Amir

2. **Asset Import/Export PerPage Component Warnings**
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1455
    - Severity: Low
    - Components:  digrc-user-panel (Asset Management)
    - Description: Resolved component warnings in asset import/export functionality
    - Files: Asset Management module
    - Owner: Amir

3. **Assessment Menu Label**
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1567
    - Severity: Low
    - Components:  digrc-user-panel (Menu)
    - Description: Updated assessment menu labels for clarity
    - Owner: Amir

4. **Vue Prop Defaults for Object and Array Types**
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1678
    - Severity: Medium
    - Components:  digrc-user-panel -  digrc-admin-panel (Components)
    - Description: Fix Vue prop defaults for Object and Array reference types to use factory functions, preventing shared state issues across component instances
    - Owner: Amir - Javad

5. Fix AddRiskModal Subcategory Error (Null-Safety Check)
      - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1787
      - Severity: Low
      - Components: digrc-admin-panel (Risk Module - AddRiskModal)
      - Description: Resolved an issue in AddRiskModal where subcategory access caused errors when the selected category did not exist. Added proper null-safety checks to prevent undefined/null reference issues and ensure stable risk creation workflow.
      - Owner: Amir

2. Fix Incorrect Payload Passing in View Form & View Template Modals
      - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1785 / https://rezilens-gulf.atlassian.net/browse/GRCPRD-1786
      - Components: digrc-user-panel (Audit-center Module - ViewFormModal, ViewTemplateModal)
      - Description: Fixed incorrect payload structures previously passed to ViewFormModal and ViewTemplateModal in the Template page. Ensured correct form_id and template_id related data are delivered to both modals, resulting in accurate form rendering and stable template interactions. Additionally, corrected the service used by ViewTemplateModal (was using the wrong service before) and switched it to the proper service.
      - Owner: Amir


### Technical Debt

1. **[Technical Debt Item]**
    - Description: [Brief description]
    - Ticket: [TICKET-ID]

---
## Sign-off

### Approvals Required

- [ ] **Infra Lead:** 
- [ ] **Dev Lead:**
- [ ] **QA Lead:**
- [ ] **CTO:**

### Release Status

- [ ] **GO** - Ready for production
- [ ] **NO-GO** - Issues must be resolved
- [ ] **DEFERRED** - Postponed to [Date]

---

### Release Notes (User-Facing)

```
Version X.X.X - [Release Date]

New Features:
- Feature 1: Description
- Feature 2: Description

Improvements:
- Improvement 1: Description
- Improvement 2: Description

Bug Fixes:
- Fixed issue where X caused Y
- Resolved problem with Z

Known Issues:
- Issue 1: Description and workaround
```


---

**Document Version:** 1.0  
**Last Updated:** [YYYY-MM-DD]  
**Next Review:** [YYYY-MM-DD]
