
## Core Naming Principles

**General Rules:**

- Use lowercase with hyphens (kebab-case) for most names
- Keep names descriptive but concise (2-4 words ideal)
- Avoid abbreviations unless widely recognized
- Include context prefixes to show ownership/category
- Use consistent ordering: `scope-type-descriptor-environment`

---

## 1. Repository Naming

### Application Repositories

```
Format: {product}-{component}-{type}

General Examples:
- digrc-api-service
- digrc-web-frontend
- digrc-admin-portal-api
- digrc-analytics-dashboard-web

Our curent repositories
- digrc-user-panel   
- digrc-admin-panel   
- digrc-partner-panel 
- digrc-tprm-panel
- digrc-esg-panel
- digrc-api-service (Core API service)
- digrc-ai-service  (AI processing service)
```

### Application Modules Repositories
```
Format:
- digrc-user-<module-name> (Any GRC module)
- digrc-tprm-<module-name> (Any TPRM module)
- digrc-api-<module> (Any API module - Laminas/single)
- digrc-ai-<module>  (Any AI module)

Example of curent repositories
- digrc-user-risk-register (GRC risk module)
- digrc-tprm-dashboard (TPRM dashboard module)
- digrc-admin-control (Admin module)
- digrc-api-risk  (API module for Risk)
- digrc-api-audit (API module for Audit)
- digrc-api-esg   (API module for ESG)
- digrc-api-tprm  (API module for TPRM)
- digrc-api-asset (API module for Asset management)
```

#### Summery and example of repositories names
```
[Frontend Panels]
digrc-user-panel    (grc panel)
digrc-admin-panel   (admin panel)
digrc-partner-panel (partner panel)
digrc-user-tprm     (tprm panel)
digrc-user-esg      (esg panel)

[Frontend Module Template]
digrc-user-<module-name>  (any grc module)
digrc-tprm-<module-name>  (any tprm module)
 
[Frontend Module Example]
digrc-user-risk-register  (any grc module)
digrc-tprm-dashboard      (any tprm module)
digrc-admin-control       (any admin module)
 
[Backed Serviced]
digrc-api-service (service core)
digrc-ai-service (ai core)
 
[Backed Module Template]
digrc-api-<module>
digrc-ai-<module>

[Backed Module Example]
digrc-api-risk (any api module - laminas or single)
digrc-api-audit (any api module - laminas or single)
digrc-api-esg (any api module - laminas or single)
digrc-api-tprm (any api module - laminas or single)
digrc-api-asset (any api module - laminas or single like asset)
```

### Infrastructure Repositories

```
Format: {product}-{purpose}

Examples:
- digrc-infra
- digrc-devops
```

### Shared Libraries/Packages

```
Format: {company-prefix}-lib-{purpose}-{language}

Examples:
- rezilens-lib-auth-nodejs
- rezilens-lib-utils-go
- rezilens-shared-components-react
```

### Customer-Specific Repositories

```
Format: {company-prefix}-{customer-code}-{product}-{component}

Examples:
- rezilens-adc-digrc-api-service
```

### Internal Tools & Scripts

```
Format: {company-prefix}-tools-{purpose}

Examples:
- rezilens-tools-migration-scripts
```

---

## 2. Kubernetes Resource Naming

### Namespaces

```
Format: {product}-{environment} OR {customer-code}-{product}-{environment}

Standard Deployments:
- digrc-production
- digrc-staging
- digrc-development
- consulting-portal-production

Customer-Specific:
- adc-digrc-production
- adc-digrc-staging
```

### Services (Kubernetes Service Objects)

```
Format: {component}-service

Examples:
- api-service
- web-service
- worker-service
- database-service
- cache-service
```

### Deployments/StatefulSets

```
Format: {component}-deployment

Examples:
- api-deployment
- web-deployment
- postgres-statefulset
- redis-statefulset
```

### ConfigMaps & Secrets

```
Format: {component}-{type}-{purpose}

Examples:
- api-config-app
- api-secret-database
- web-config-env
- shared-secret-auth
```

### Ingress Resources

```
Format: {product}-{component}-ingress

Examples:
- digrc-web-ingress
- digrc-api-ingress
```

---

## 3. Environment Naming

### Standard Environments

```
- draft (dft)
- development (dev)
- staging (stg)
- production (prod)
```

### Customer Environments

```
Format: {customer-code}-{standard-environment}

Examples:
- adc-production
- adc-staging
```

### Environment Variables Convention

```
Format: {SCOPE}_{COMPONENT}_{PURPOSE}

Examples:
- APP_DATABASE_URL
- APP_REDIS_HOST
- AUTH_JWT_SECRET
- GRC_API_PORT
- FEATURE_FLAG_NEW_UI
```

---

## 4. Service/Microservice Naming

### Service Names (Internal)

```
Format: {product}-{function}-service

Examples:
- digrc-auth-service
- digrc-compliance-service
- digrc-reporting-service
- digrc-notification-service

```

### API Endpoints Pattern

```
Format: /api/v{version}/{resource}

Examples:
- /api/v1/compliance-items
- /api/v1/risk-assessments
- /api/v2/reports
- /api/v1/customers
```

---

## 5. Database Naming

### Database Names

```
Format: {product}_{environment}

Examples:
- digrc_production
- digrc_staging
- consulting_production

Customer-specific:
- digrc_adc_production

```

### Table Names

```
Format: {domain}_{entity} (snake_case)

Examples:
- compliance_controls
- risk_assessments
- audit_logs
- user_permissions
- customer_configurations
```

### Collection Names (if NoSQL)

```
Format: {domain}.{entity} (dot notation) or {domain}_{entity}

Examples:
- compliance.controls
- risk.assessments
- audit.logs
```

---

## 6. Customer Project Naming

### Customer Codes

```
Format: 3-6 letter codes (lowercase)

Examples:
- adc
- fabrik (Fabrikam)

```

### Customer Project Identifiers

```
Format: {customer-code}-{project-type}-{project}-{sequence}

Examples:
- adc-impl-digrc (Implementation)
```

### Customer Configuration Repos

```
Format: customer-{customer-code}-{product}-config

Examples:
- customer-contoso-grc-config
- customer-fabrik-grc-config
- customer-nwind-multi-config (if multiple products)
```

---

## 7. Scripts & Automation

### Script File Names

```
Format: {action}-{target}.{extension}

Examples:
- deploy-production.sh
- backup-database.sh
- migrate-schema.sql
- seed-test-data.py
- sync-customer-config.sh
- rollback-deployment.sh
```

### Automation Job Names

```
Format: {frequency}-{action}-{target}

Examples:
- daily-backup-production
- weekly-report-generation
- hourly-health-check
- nightly-data-sync
```

---

## 8. Docker Images

### Image Names

```
Format: {registry}/{company}/{product}-{component}:{tag}

Examples:
- gcr.io/rezilens/digrc-api:v1.2.3

Customer-specific:
- gcr.io/rezilens/digrc-api:contoso-v1.2.3-custom
```

### Tag Convention

```
- v{major}.{minor}.{patch} (semantic versioning)
- {environment}-{git-sha} (environment builds)
- latest (latest stable)
- {customer-code}-v{version} (customer-specific)

Examples:
- v1.2.3
- staging-a3f2c1b
- adc-v1.2.3-custom
```

---

## 9. Helm Charts

### Chart Names

```
Format: {product}-{component}

Examples:
- digrc-application
- digrc-database

```

### Release Names

```
Format: {product}-{environment} OR {customer-code}-{product}-{environment}

Examples:
- digrc-production
- digrc-staging
- adc-digrc-production
```

---

## 10. Documentation

### Document File Names

```
Format: {category}-{topic}.md

Examples:
- arch-system-overview.md
- deploy-kubernetes-setup.md
- dev-getting-started.md
- api-authentication.md
- customer-onboarding-guide.md
```

---

## 11. Monitoring & Logging

### Log Stream Names

```
Format: {product}/{environment}/{component}

Examples:
- grc/production/api
- grc/staging/worker
- consulting/production/portal
```

### Metric Names

```
Format: {product}.{component}.{metric_type}.{specific_metric}

Examples:
- digrc.api.http.request_count
- digrc.api.http.response_time

```

### Alert Names

```
Format: {severity}-{component}-{condition}

Examples:
- critical-api-high-error-rate
- warning-database-slow-queries
- info-deployment-completed
```

---

## 12. S3/Object Storage Buckets

```
Format: {company}-{product}-{purpose}-{environment}

Examples:
- rezilens-grc-backups-production

```

## 13. Workflow naming convention


```
[Trigger] - [Action] - [Target/System]
```

## Examples

- `webhook-create-assetrisk`
- `schedule-sync-..`
- `email-process -...`
- `formSubmit-send-slacknotification`
- `cron-backup-databasedaily`