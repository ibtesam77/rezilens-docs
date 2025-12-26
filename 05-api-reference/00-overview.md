# API Reference Overview

This API reference provides detailed documentation for all services in the DiGRC platform. It includes multi-level OpenAPI specifications covering the following sections:

- **Core Services** – main business logic APIs in API, Admin and Installation sections
- **Asset Services** – asset management APIs
- **AI Services** – AI-related endpoints and integrations
- **Message Broker** – messaging and event-driven endpoints

A **Postman collection** is available for download in the repo to help you quickly test all APIs.

You can also view the full OpenAPI documentation locally using **Swagger UI** via Docker. The provided `docker-compose.yml` allows you to run a Swagger viewer and explore all OpenAPI documents in a convenient interactive interface.
```yaml
services:
  swagger-ui:
    image: swaggerapi/swagger-ui
    container_name: swagger-ui
    ports:
      - "8081:8080"
    volumes:
      - PATH_TO_THE_YAML_FILES/01-api:/api/core-api
      - PATH_TO_THE_YAML_FILES/02-admin:/api/core-admin
      - PATH_TO_THE_YAML_FILES/03-installer:/api/installer
    environment:
      SWAGGER_JSON: ""   # leave empty
      URLS: >-
        [
          # Core API
          { "url": "/api/core-api/01-user.yaml", "name": "Core - User" },
          { "url": "/api/core-api/02-company.yaml", "name": "Core - Company" },
          { "url": "/api/core-api/03-assessment.yaml", "name": "Core - Assessment" },
          { "url": "/api/core-api/04-media.yaml", "name": "Core - Media" },
          { "url": "/api/core-api/05-notification.yaml", "name": "Core - Notification" },
          { "url": "/api/core-api/06-governance.yaml", "name": "Core - Governance" },
          { "url": "/api/core-api/07-risk.yaml", "name": "Core - Risk" },
          { "url": "/api/core-api/08-compliance.yaml", "name": "Core - Compliance" },
          { "url": "/api/core-api/09-audit.yaml", "name": "Core - Audit" },
          { "url": "/api/core-api/10-maturity.yaml", "name": "Core - Maturity" },
          { "url": "/api/core-api/11-improvement.yaml", "name": "Core - Improvement" },
          { "url": "/api/core-api/12-task.yaml", "name": "Core - Task" },
          { "url": "/api/core-api/13-issue.yaml", "name": "Core - Issue" },
          { "url": "/api/core-api/14-automation.yaml", "name": "Core - Automation" },
          { "url": "/api/core-api/15-ai.yaml", "name": "Core - AI" },
          { "url": "/api/core-api/16-partner.yaml", "name": "Core - Partner" },
          { "url": "/api/core-api/17-esg.yaml", "name": "Core - ESG" },
          { "url": "/api/core-api/18-tprm.yaml", "name": "Core - TPRM" },

          # Core Admin
          { "url": "/api/core-admin/01-core.yaml", "name": "Admin - Core" },
          { "url": "/api/core-admin/02-user.yaml", "name": "Admin - User" },
          { "url": "/api/core-admin/03-company.yaml", "name": "Admin - Company" },
          { "url": "/api/core-admin/04-media.yaml", "name": "Admin - Media" },
          { "url": "/api/core-admin/05-logger.yaml", "name": "Admin - Logger" },
          { "url": "/api/core-admin/06-notification.yaml", "name": "Admin - Notification" },
          { "url": "/api/core-admin/07-assessment.yaml", "name": "Admin - Assessment" },
          { "url": "/api/core-admin/08-governance.yaml", "name": "Admin - Governance" },
          { "url": "/api/core-admin/09-risk.yaml", "name": "Admin - Risk" },
          { "url": "/api/core-admin/10-task.yaml", "name": "Admin - Task" },
          { "url": "/api/core-admin/11-issue.yaml", "name": "Admin - Issue" },
          { "url": "/api/core-admin/12-automation.yaml", "name": "Admin - Automation" },
          { "url": "/api/core-admin/13-ai.yaml", "name": "Admin - AI" },

          # Installer
          { "url": "/api/installer/installer.yaml", "name": "Installer" }
        ]

```
