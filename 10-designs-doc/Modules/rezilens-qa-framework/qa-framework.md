# RezilensQuality Assurance Framework

## Multi-Stage QA Strategy for our Applications

**Version:** 1.0  
**Last Updated:** October 2025  
**Document Owner:** Engineering Quality Team



This Quality Assurance Framework establishes a three-stage quality gate system ensuring code quality, security, and maintainability across our full-stack application ecosystem. The framework supports React/Vue frontends, PHP/Node.js backends, and AI services with extensible rule management.

### Key Objectives

- **Shift Left:** Catch issues early in the development cycle
- **Automation:** Minimize manual QA overhead
- **Consistency:** Apply uniform standards across all services
- **Extensibility:** Easy addition of custom rules
- **Visibility:** Centralized reporting and metrics

---

## Framework Overview

### Three-Stage Quality Gates

```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   Stage 1       │      │   Stage 2       │      │   Stage 3       │
│   LOCAL DEV     │─────>│   CI/CD BUILD   │─────>│   SONARQUBE     │
│                 │      │                 │      │                 │
│ - Pre-commit    │      │ - Docker build  │      │ - Deep analysis │
│ - IDE linting   │      │ - Unit tests    │      │ - Trends        │
│ - Git hooks     │      │ - Security scan │      │ - Quality gates │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

### Quality Dimensions

- **Code Quality:** Maintainability, complexity, duplication
- **Security:** Vulnerability detection, secure coding practices
- **Testing:** Coverage, test quality, edge cases
- **Performance:** Code efficiency, resource usage
- **Standards:** Coding conventions, best practices
- **Documentation:** Code comments, API documentation

---

## Stage 1: Local Development QA

### Overview

Stage 1 focuses on immediate feedback during development, catching issues before code is committed.

### 1.1 Components

#### A. IDE Integration

- **ESLint/TSLint** (Frontend)
- **PHP_CodeSniffer** (Backend)
- **Prettier** (Code formatting)
- **IDE plugins** for real-time feedback

#### B. Pre-commit Hooks

- **Tool:** Husky + lint-staged
- **Checks:** Linting, formatting, basic security


### 1.2 Setup Instructions

#### Prerequisites

```bash
# Install Node.js 18+ and npm
# Install PHP 8.2+
# Install Git 2.40+
```

#### Frontend Setup (React/Vue)

**Step 1: Install Dependencies**

```bash
cd frontend/
npm install --save-dev \
  eslint \
  @typescript-eslint/parser \
  @typescript-eslint/eslint-plugin \
  eslint-plugin-react \
  eslint-plugin-vue \
  prettier \
  husky \
  lint-staged \
  jest \
  @testing-library/react
```

**Step 2: Configure ESLint** Create `.eslintrc.js`:

```javascript
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:react/recommended', // or plugin:vue/vue3-recommended
    'prettier'
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaVersion: 2022,
    sourceType: 'module',
    ecmaFeatures: { jsx: true }
  },
  rules: {
    // Pull rules from central repository
    ...require('./qa-rules/frontend-rules.js')
  }
};
```

**Step 3: Configure Prettier** Create `.prettierrc`:

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2
}
```

**Step 4: Setup Git Hooks**

```bash
npx husky init
npx husky add .husky/pre-commit "npm run lint-staged"
```

Create `package.json` scripts:

```json
{
  "scripts": {
    "lint": "eslint src/**/*.{js,jsx,ts,tsx,vue}",
    "lint:fix": "eslint src/**/*.{js,jsx,ts,tsx,vue} --fix",
    "format": "prettier --write src/**/*.{js,jsx,ts,tsx,vue,css,scss}",
    "test": "jest --coverage",
    "test:watch": "jest --watch",
    "type-check": "tsc --noEmit"
  },
  "lint-staged": {
    "*.{js,jsx,ts,tsx,vue}": [
      "eslint --fix",
      "prettier --write",
      "jest --bail --findRelatedTests"
    ]
  }
}
```

#### Backend Setup (PHP)

**Step 1: Install Dependencies**

```bash
cd backend/
composer require --dev \
  squizlabs/php_codesniffer \
  phpstan/phpstan \
  phpunit/phpunit \
  vimeo/psalm \
  phpmd/phpmd
```

**Step 2: Configure PHP_CodeSniffer** Create `phpcs.xml`:

```xml
<?xml version="1.0"?>
<ruleset name="Company Standards">
    <description>PHP Quality Standards</description>
    
    <!-- Include external rules from central repository -->
    <rule ref="./qa-rules/php-rules.xml"/>
    
    <!-- Files to check -->
    <file>src</file>
    <file>tests</file>
    
    <!-- Exclude patterns -->
    <exclude-pattern>*/vendor/*</exclude-pattern>
    <exclude-pattern>*/cache/*</exclude-pattern>
    
    <!-- PSR-12 Coding Standard -->
    <rule ref="PSR12"/>
    
    <!-- Custom rules -->
    <rule ref="Generic.Metrics.CyclomaticComplexity">
        <properties>
            <property name="complexity" value="10"/>
        </properties>
    </rule>
</ruleset>
```

**Step 3: Configure PHPStan** Create `phpstan.neon`:

```neon
includes:
    - qa-rules/phpstan-rules.neon

parameters:
    level: 8
    paths:
        - src
        - tests
    excludePaths:
        - vendor
    checkMissingIterableValueType: true
    checkGenericClassInNonGenericObjectType: true
```

**Step 4: Setup Git Hooks** Create `.husky/pre-commit` (if not exists):

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Run frontend checks
cd frontend && npm run lint-staged

# Run backend checks
cd ../backend
vendor/bin/phpcs --standard=phpcs.xml src/
vendor/bin/phpstan analyse --no-progress
```

**Step 5: Add Composer Scripts** In `composer.json`:

```json
{
  "scripts": {
    "lint": "phpcs --standard=phpcs.xml src/",
    "lint:fix": "phpcbf --standard=phpcs.xml src/",
    "analyse": "phpstan analyse --no-progress",
    "test": "phpunit --coverage-text --coverage-html coverage",
    "quality": [
      "@lint",
      "@analyse",
      "@test"
    ]
  }
}
```

### 1.3 Rules Synchronization

#### Fetching Latest Rules

**Option A: Git Submodule**

```bash
# In your project root
git submodule add https://github.com/yourcompany/qa-rules.git qa-rules
git submodule update --init --recursive

# Update rules
git submodule update --remote qa-rules
```

**Option B: NPM/Composer Package**

```bash
# Frontend
npm install @yourcompany/qa-rules@latest --save-dev

# Backend
composer require yourcompany/qa-rules:^1.0 --dev
```

**Option C: Automated Script** Create `sync-qa-rules.sh`:

```bash
#!/bin/bash
set -e

RULES_REPO="https://github.com/yourcompany/qa-rules.git"
RULES_VERSION="${QA_RULES_VERSION:-main}"

echo "Syncing QA rules from $RULES_REPO (version: $RULES_VERSION)..."

# Remove old rules
rm -rf qa-rules

# Clone latest rules
git clone --depth 1 --branch $RULES_VERSION $RULES_REPO qa-rules

# Copy to appropriate locations
cp qa-rules/frontend/* frontend/.eslintrc.js
cp qa-rules/backend/* backend/phpcs.xml
cp qa-rules/sonar/* sonar-project.properties

echo "QA rules synced successfully!"
echo "Version: $(cat qa-rules/VERSION)"
```

Add to `package.json`:

```json
{
  "scripts": {
    "sync-rules": "bash sync-qa-rules.sh"
  }
}
```

### 1.4 Developer Workflow

```mermaid
graph TD
    A[Developer writes code] --> B[IDE shows linting errors]
    B --> C{Errors found?}
    C -->|Yes| D[Fix errors in IDE]
    C -->|No| E[Run npm test / composer test]
    D --> E
    E --> F{Tests pass?}
    F -->|No| G[Fix failing tests]
    F -->|Yes| H[Git commit]
    G --> E
    H --> I[Pre-commit hook runs]
    I --> J{Hook passes?}
    J -->|No| K[Fix issues]
    J -->|Yes| L[Git push]
    K --> H
```

### 1.5 Quick Reference Commands

```bash
# Frontend
npm run lint              # Check for issues
npm run lint:fix          # Auto-fix issues
npm run format            # Format code
npm run test              # Run tests with coverage
npm run type-check        # TypeScript type checking
npm run sync-rules        # Update QA rules

# Backend
composer run lint         # Check for issues
composer run lint:fix     # Auto-fix issues
composer run analyse      # Static analysis
composer run test         # Run tests with coverage
composer run quality      # Run all checks

# Both
git commit                # Triggers pre-commit hooks
```

---

## Stage 2: CI/CD Pipeline QA

### Overview

Stage 2 executes during the Docker image build process, ensuring only quality code reaches container images.

### 2.1 Pipeline Architecture

```yaml
# .github/workflows/qa-pipeline.yml or .gitlab-ci.yml
name: QA Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  QA_RULES_VERSION: v1.5.0

jobs:
  qa-checks:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Fetch QA rules
        run: |
          git clone --depth 1 --branch $QA_RULES_VERSION \
            https://github.com/yourcompany/qa-rules.git qa-rules
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.2'
          extensions: mbstring, xml, ctype, json
          coverage: xdebug
      
      - name: Install dependencies
        run: |
          cd frontend && npm ci
          cd ../backend && composer install --prefer-dist --no-progress
      
      - name: Run frontend QA
        run: |
          cd frontend
          npm run lint
          npm run type-check
          npm run test -- --coverage --ci
      
      - name: Run backend QA
        run: |
          cd backend
          composer run lint
          composer run analyse
          composer run test
      
      - name: Security scan - Frontend
        run: |
          cd frontend
          npm audit --production
          npx snyk test
      
      - name: Security scan - Backend
        run: |
          cd backend
          composer audit
          ./vendor/bin/security-checker security:check composer.lock
      
      - name: Upload coverage reports
        uses: codecov/codecov-action@v3
        with:
          files: ./frontend/coverage/lcov.info,./backend/coverage/clover.xml
      
      - name: SonarQube scan trigger
        run: |
          sonar-scanner \
            -Dsonar.projectKey=myapp \
            -Dsonar.sources=. \
            -Dsonar.host.url=${{ secrets.SONAR_HOST_URL }} \
            -Dsonar.login=${{ secrets.SONAR_TOKEN }}

  build-image:
    needs: qa-checks
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Build Docker image
        run: |
          docker build \
            --build-arg QA_RULES_VERSION=$QA_RULES_VERSION \
            -t myapp:${{ github.sha }} \
            -f Dockerfile.multistage .
      
      - name: Run container security scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Push image to registry
        run: |
          docker tag myapp:${{ github.sha }} registry.company.com/myapp:${{ github.sha }}
          docker push registry.company.com/myapp:${{ github.sha }}
```

### 2.2 Multi-stage Dockerfile with QA

```dockerfile
# Dockerfile.multistage
ARG QA_RULES_VERSION=main

# Stage 1: QA Rules Preparation
FROM alpine/git:latest AS qa-rules
ARG QA_RULES_VERSION
WORKDIR /rules
RUN git clone --depth 1 --branch ${QA_RULES_VERSION} \
    https://github.com/yourcompany/qa-rules.git .

# Stage 2: Frontend Build + QA
FROM node:18-alpine AS frontend-builder
WORKDIR /app/frontend

# Copy QA rules
COPY --from=qa-rules /rules/frontend ./qa-rules

# Copy package files
COPY frontend/package*.json ./
RUN npm ci --only=production

# Copy source code
COPY frontend/ .

# Run QA checks during build
RUN npm run lint && \
    npm run type-check && \
    npm run test -- --coverage --watchAll=false

# Build production bundle
RUN npm run build

# Stage 3: Backend Build + QA
FROM php:8.2-fpm-alpine AS backend-builder
WORKDIR /app/backend

# Install PHP extensions
RUN apk add --no-cache $PHPIZE_DEPS \
    && docker-php-ext-install pdo_mysql opcache

# Copy QA rules
COPY --from=qa-rules /rules/backend ./qa-rules

# Copy composer files
COPY backend/composer*.json ./
RUN composer install --no-dev --optimize-autoloader --prefer-dist

# Copy source code
COPY backend/ .

# Run QA checks during build
RUN composer run lint && \
    composer run analyse

# Stage 4: Production Image
FROM nginx:alpine AS production

# Copy built artifacts
COPY --from=frontend-builder /app/frontend/dist /usr/share/nginx/html
COPY --from=backend-builder /app/backend /var/www/html

# Copy nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 2.3 Quality Gate Criteria

Define quality gates in `qa-gates.yml`:

```yaml
quality_gates:
  frontend:
    code_coverage:
      minimum: 80
      blocker: true
    
    eslint_errors:
      maximum: 0
      blocker: true
    
    eslint_warnings:
      maximum: 10
      blocker: false
    
    typescript_errors:
      maximum: 0
      blocker: true
    
    security_vulnerabilities:
      critical: 0
      high: 0
      medium: 5
      blocker: true
  
  backend:
    code_coverage:
      minimum: 85
      blocker: true
    
    phpstan_errors:
      maximum: 0
      blocker: true
    
    phpcs_errors:
      maximum: 0
      blocker: true
    
    cyclomatic_complexity:
      maximum: 15
      blocker: true
    
    security_vulnerabilities:
      critical: 0
      high: 0
      medium: 3
      blocker: true
  
  docker:
    image_size:
      maximum_mb: 500
      blocker: false
    
    vulnerabilities:
      critical: 0
      high: 0
      blocker: true
```

### 2.4 Pipeline Failure Handling

```python
# scripts/evaluate-quality-gates.py
import yaml
import sys
import json

def evaluate_gates(results_file, gates_file):
    with open(results_file) as f:
        results = json.load(f)
    
    with open(gates_file) as f:
        gates = yaml.safe_load(f)
    
    failures = []
    warnings = []
    
    for component, metrics in results.items():
        gate_config = gates['quality_gates'].get(component, {})
        
        for metric, value in metrics.items():
            gate = gate_config.get(metric)
            if not gate:
                continue
            
            passed = check_metric(metric, value, gate)
            
            if not passed:
                msg = f"{component}.{metric}: {value} (threshold: {gate})"
                if gate.get('blocker'):
                    failures.append(msg)
                else:
                    warnings.append(msg)
    
    if failures:
        print("❌ Quality gate FAILED:")
        for f in failures:
            print(f"  - {f}")
        sys.exit(1)
    
    if warnings:
        print("⚠️  Quality gate PASSED with warnings:")
        for w in warnings:
            print(f"  - {w}")
    else:
        print("✅ Quality gate PASSED")
    
    sys.exit(0)

def check_metric(metric, value, gate):
    if 'minimum' in gate:
        return value >= gate['minimum']
    if 'maximum' in gate:
        return value <= gate['maximum']
    return True

if __name__ == '__main__':
    evaluate_gates('qa-results.json', 'qa-gates.yml')
```

---

## Stage 3: Centralized QA Analysis

### Overview

Stage 3 uses SonarQube as the central quality hub for deep analysis, trend tracking, and quality gate enforcement.

### 3.1 SonarQube Setup

#### Installation

**Docker Compose Setup:**

```yaml
# docker-compose.sonarqube.yml
version: '3.8'

services:
  sonarqube:
    image: sonarqube:10.3-community
    container_name: sonarqube
    depends_on:
      - postgres
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://postgres:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar_password
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
    ports:
      - "9000:9000"
  
  postgres:
    image: postgres:15-alpine
    container_name: sonarqube-postgres
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar_password
      POSTGRES_DB: sonar
    volumes:
      - postgresql_data:/var/lib/postgresql/data

volumes:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
  postgresql_data:
```

Start SonarQube:

```bash
docker-compose -f docker-compose.sonarqube.yml up -d
```

Access at: `http://localhost:9000` (default credentials: admin/admin)

### 3.2 Project Configuration

Create `sonar-project.properties` in project root:

```properties
# Project identification
sonar.projectKey=myapp
sonar.projectName=My Full Stack App
sonar.projectVersion=1.0

# Source code location
sonar.sources=frontend/src,backend/src
sonar.tests=frontend/src,backend/tests

# Exclusions
sonar.exclusions=**/node_modules/**,**/vendor/**,**/dist/**,**/build/**,**/*.test.js,**/*.spec.ts

# Coverage reports
sonar.javascript.lcov.reportPaths=frontend/coverage/lcov.info
sonar.php.coverage.reportPaths=backend/coverage/clover.xml

# Language-specific settings
sonar.sourceEncoding=UTF-8

# JavaScript/TypeScript
sonar.typescript.tsconfigPath=frontend/tsconfig.json

# PHP
sonar.php.version=8.2

# External rules (loaded from rules repository)
sonar.typescript.eslint.reportPaths=frontend/eslint-report.json
sonar.php.phpstan.reportPaths=backend/phpstan-report.json

# Quality gate
sonar.qualitygate.wait=true
```

### 3.3 Custom Quality Profile

#### Creating Custom Rules Profile

**Via Web UI:**

1. Navigate to Quality Profiles
2. Create new profile (JavaScript/TypeScript/PHP)
3. Extend from built-in profile
4. Add/modify rules based on your standards

**Via API:**

```bash
#!/bin/bash
# scripts/setup-sonar-profile.sh

SONAR_URL="http://localhost:9000"
SONAR_TOKEN="your-token-here"

# Create quality profile
curl -X POST "$SONAR_URL/api/qualityprofiles/create" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "language=js" \
  -d "name=Company JavaScript Standards"

# Activate rules
curl -X POST "$SONAR_URL/api/qualityprofiles/activate_rule" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "key=company-js-standards" \
  -d "rule=javascript:S1234"

# Set as default
curl -X POST "$SONAR_URL/api/qualityprofiles/set_default" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "language=js" \
  -d "qualityProfile=Company JavaScript Standards"
```

### 3.4 Rules Synchronization with SonarQube

Create `sync-rules-to-sonar.sh`:

```bash
#!/bin/bash
set -e

SONAR_URL="${SONAR_URL:-http://localhost:9000}"
SONAR_TOKEN="${SONAR_TOKEN}"
RULES_REPO="https://github.com/yourcompany/qa-rules.git"
RULES_VERSION="${QA_RULES_VERSION:-main}"

echo "Syncing rules to SonarQube..."

# Clone rules repository
git clone --depth 1 --branch $RULES_VERSION $RULES_REPO temp-rules

# Import custom rules
for profile in temp-rules/sonar/profiles/*.xml; do
  curl -X POST "$SONAR_URL/api/qualityprofiles/restore" \
    -H "Authorization: Bearer $SONAR_TOKEN" \
    -F "backup=@$profile"
done

# Import custom rule definitions
if [ -d "temp-rules/sonar/custom-rules" ]; then
  # Deploy custom plugin with rules
  cp temp-rules/sonar/custom-rules/*.jar \
    /opt/sonarqube/extensions/plugins/
fi

# Cleanup
rm -rf temp-rules

echo "Rules synced successfully!"
```

### 3.5 Quality Gates Configuration

**Create Quality Gate via API:**

```bash
#!/bin/bash
# scripts/setup-quality-gate.sh

SONAR_URL="http://localhost:9000"
SONAR_TOKEN="your-token-here"

# Create quality gate
GATE_ID=$(curl -X POST "$SONAR_URL/api/qualitygates/create" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "name=Company Quality Gate" | jq -r '.id')

# Add conditions
curl -X POST "$SONAR_URL/api/qualitygates/create_condition" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "gateId=$GATE_ID" \
  -d "metric=new_coverage" \
  -d "op=LT" \
  -d "error=80"

curl -X POST "$SONAR_URL/api/qualitygates/create_condition" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "gateId=$GATE_ID" \
  -d "metric=new_bugs" \
  -d "op=GT" \
  -d "error=0"

curl -X POST "$SONAR_URL/api/qualitygates/create_condition" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "gateId=$GATE_ID" \
  -d "metric=new_vulnerabilities" \
  -d "op=GT" \
  -d "error=0"

curl -X POST "$SONAR_URL/api/qualitygates/create_condition" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "gateId=$GATE_ID" \
  -d "metric=new_code_smells" \
  -d "op=GT" \
  -d "error=5"

curl -X POST "$SONAR_URL/api/qualitygates/create_condition" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "gateId=$GATE_ID" \
  -d "metric=new_duplicated_lines_density" \
  -d "op=GT" \
  -d "error=3"

# Set as default
curl -X POST "$SONAR_URL/api/qualitygates/set_as_default" \
  -H "Authorization: Bearer $SONAR_TOKEN" \
  -d "id=$GATE_ID"

echo "Quality gate configured successfully!"
```

### 3.6 Integration with CI/CD

Add to CI/CD pipeline:

```yaml
- name: Run SonarQube analysis
  run: |
    sonar-scanner \
      -Dsonar.projectKey=myapp \
      -Dsonar.sources=. \
      -Dsonar.host.url=${{ secrets.SONAR_HOST_URL }} \
      -Dsonar.login=${{ secrets.SONAR_TOKEN }} \
      -Dsonar.qualitygate.wait=true

- name: Check quality gate
  run: |
    QUALITY_GATE_STATUS=$(curl -s \
      "${{ secrets.SONAR_HOST_URL }}/api/qualitygates/project_status?projectKey=myapp" \
      -H "Authorization: Bearer ${{ secrets.SONAR_TOKEN }}" | \
      jq -r '.projectStatus.status')
    
    if [ "$QUALITY_GATE_STATUS" != "OK" ]; then
      echo "❌ Quality gate failed!"
      exit 1
    fi
    
    echo "✅ Quality gate passed!"
```

### 3.7 Metrics and Reporting

**Key Metrics Tracked:**

- Code coverage (overall and new code)
- Bugs (blocker, critical, major, minor)
- Vulnerabilities (by severity)
- Security hotspots
- Code smells
- Technical debt
- Duplications
- Cyclomatic complexity
- Cognitive complexity

**Accessing Reports:**

1. **Web Dashboard:** `http://sonarqube-url/dashboard?id=myapp`
2. **API:**
    
    ```bash
    curl "$SONAR_URL/api/measures/component?component=myapp&metricKeys=coverage,bugs,vulnerabilities" \  -H "Authorization: Bearer $SONAR_TOKEN"
    ```
    
3. **Webhooks:** Configure webhooks for Slack/Teams notifications

---

## Rules Repository Management

### Overview

Centralized rules repository ensures consistency and version control for all QA rules across projects.

### 4.1 Repository Structure

```
qa-rules/
├── VERSION
├── README.md
├── CHANGELOG.md
├── frontend/
│   ├── .eslintrc.base.js
│   ├── .eslintrc.react.js
│   ├── .eslintrc.vue.js
│   ├── .prettierrc.json
│   ├── tsconfig.rules.json
│   └── custom-rules/
│       ├── no-hardcoded-credentials.js
│       └── require-error-boundaries.js
├── backend/
│   ├── php/
│   │   ├── phpcs.xml
│   │   ├── phpstan.neon
│   │   ├── phpmd.xml
│   │   └── custom-rules/
│   │       ├── NoDirectDatabaseAccess.php
│   │       └── RequireDocBlocks.php
│   └── node/
│       └── .eslintrc.backend.js
├── sonar/
│   ├── sonar-project.properties
│   ├── profiles/
│   │   ├── javascript-profile.xml
│   │   ├── typescript-profile.xml
│   │   ├── php-profile.xml
│   │   └── python-profile.xml
│   └── custom-rules/
│       └── custom-plugin.jar
├── docker/
│   ├── hadolint.yaml
│   └── trivy-config.yaml
└── scripts/
    ├── validate-rules.sh
    ├── publish-rules.sh
    └── sync-to-projects.sh
```

### 4.2 Rules Versioning Strategy

**Semantic Versioning:**

- **MAJOR:** Breaking changes (e.g., new blocker rules)
- **MINOR:** New rules, non-breaking changes
- **PATCH:** Bug fixes, documentation updates

**VERSION File:**

```
1.5.0
```

**CHANGELOG.md:**

```markdown
# Changelog

## [1.5.0] - 2025-10-20
### Added
- Frontend: New rule for React hooks dependencies
- Backend: PHPStan level increased to 8
- SonarQube: Custom security hotspot rules

### Changed
- Frontend: Relaxed max line length from 80 to 100
- Backend: Updated complexity threshold from 10 to 12

### Fixed
- Frontend: Fixed false positives in unused imports rule
```

### 4.3 Rule Development Process

#### Adding a New Rule

**Step 1: Create Rule Definition**

Frontend (ESLint):

```javascript
// frontend/custom-rules/no-console-production.js
module.exports = {
  meta: {
    type: 'problem',
    docs: {
      description: 'Disallow console statements in production code',
      category: 'Best Practices',
      recommended: true
    },
    fixable: 'code',
    schema: []
  },
  create(context) {
    return {
      CallExpression(node) {
        if (node.callee.type === 'MemberExpression' &&
            node.callee.object.name === 'console') {
          context.report({
            node,
            message: 'Unexpected console statement in production code',
            fix(fixer) {
              return fixer.remove(node);
            }
          });
        }
      }
    };
  }
};
```

Backend (PHP_CodeSniffer):

```php
<?php
// backend/php/custom-rules/NoDirectDatabaseAccessSniff.php
namespace CompanyStandards\Sniffs\Database;

use PHP_CodeSniffer\Sniffs\Sniff;
use PHP_CodeSniffer\Files\File;

class NoDirectDatabaseAccessSniff implements Sniff
{
    public function register()
    {
        return [T_NEW];
    }

    public function process(File $phpcsFile, $stackPtr)
    {
        $tokens = $phpcsFile->getTokens();
        $className = $phpcsFile->findNext(T_STRING, $stackPtr);
        
        if ($tokens[$className]['content'] === 'PDO') {
            $error = 'Direct database access via PDO is not allowed. Use repository pattern.';
            $phpcsFile->addError($error, $stackPtr, 'DirectDatabaseAccess');
        }
    }
}
```

**Step 2: Document the Rule**

Create `docs/rules/no-direct-database-access.md`:

````markdown
# No Direct Database Access

**Type:** Error  
**Category:** Best Practices  
**Applies to:** PHP Backend

## Rule Description
Direct instantiation of PDO or mysqli objects is prohibited. Use the repository pattern via dependency injection.

## Bad Examples
```php
$pdo = new PDO('mysql:host=localhost', 'user', 'pass');
$result = $pdo->query('SELECT * FROM users');
````

## Good Examples

```php
class UserService {
    public function __construct(
        private UserRepository $userRepository
    ) {}
    
    public function getUsers() {
        return $this->userRepository->findAll();
    }
}
```

## Configuration

No configuration options.

## Related Rules

- use-repository-pattern
- no-sql-injection

````

**Step 3: Add Tests**

```javascript
// frontend/custom-rules/__tests__/no-console-production.test.js
const { RuleTester } = require('eslint');
const rule = require('../no-console-production');

const ruleTester = new RuleTester({
  parserOptions: { ecmaVersion: 2020 }
});

ruleTester.run('no-console-production', rule, {
  valid: [
    'const logger = new Logger();',
    'logger.info("message");'
  ],
  invalid: [
    {
      code: 'console.log("test");',
      errors: [{ message: 'Unexpected console statement in production code' }]
    }
  ]
});
````

**Step 4: Update Configuration**

Add to `.eslintrc.base.js`:

```javascript
module.exports = {
  plugins: ['@company/custom-rules'],
  rules: {
    '@company/no-console-production': 'error'
  }
};
```

**Step 5: Version and Publish**

```bash
# Update VERSION file
echo "1.6.0" > VERSION

# Update CHANGELOG.md
# Commit and tag
git add .
git commit -m "feat: add no-console-production rule"
git tag v1.6.0
git push origin main --tags

# Publish to npm (if using npm package)
npm version 1.6.0
npm publish
```

### 4.4 Rule Distribution

#### Method 1: Git Submodule (Recommended)

**Initial Setup:**

```bash
# In consumer project
git submodule add https://github.com/yourcompany/qa-rules.git qa-rules
git submodule update --init
```

**Update Rules:**

```bash
cd qa-rules
git pull origin main
cd ..
git add qa-rules
git commit -m "chore: update QA rules to v1.6.0"
```

**Automated Updates:**

```bash
# .github/workflows/update-qa-rules.yml
name: Update QA Rules

on:
  schedule:
    - cron: '0 0 * * MON'  # Weekly on Monday
  workflow_dispatch:

jobs:
  update-rules:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          submodules: true
      
      - name: Update submodule
        run: |
          git submodule update --remote qa-rules
          
      - name: Create Pull Request
        uses: peter-evans/create-pull-request@v5
        with:
          title: 'chore: update QA rules'
          body: 'Automated update of QA rules submodule'
          branch: update-qa-rules
```

#### Method 2: NPM Package

**Setup `package.json` in qa-rules repo:**

```json
{
  "name": "@yourcompany/qa-rules",
  "version": "1.6.0",
  "description": "Company-wide QA rules and standards",
  "main": "index.js",
  "files": [
    "frontend/",
    "backend/",
    "sonar/"
  ],
  "scripts": {
    "test": "jest",
    "validate": "bash scripts/validate-rules.sh"
  }
}
```

**In consumer projects:**

```bash
npm install @yourcompany/qa-rules@latest --save-dev
```

**Auto-update in CI:**

```yaml
- name: Update QA rules
  run: |
    npm update @yourcompany/qa-rules
    if [ -n "$(git status --porcelain package*.json)" ]; then
      git add package*.json
      git commit -m "chore: update QA rules"
    fi
```

#### Method 3: Composer Package (for PHP)

**Setup `composer.json` in qa-rules repo:**

```json
{
  "name": "yourcompany/qa-rules",
  "type": "library",
  "description": "Company-wide PHP QA rules",
  "require": {
    "php": ">=8.2"
  },
  "autoload": {
    "psr-4": {
      "CompanyStandards\\": "backend/php/custom-rules/"
    }
  }
}
```

**In PHP projects:**

```bash
composer require yourcompany/qa-rules:^1.6 --dev
```

### 4.5 Rule Validation and Testing

Create `scripts/validate-rules.sh`:

```bash
#!/bin/bash
set -e

echo "🔍 Validating QA rules..."

# Validate ESLint rules
echo "Validating ESLint rules..."
cd frontend
npm install
npm run validate-rules

# Validate PHP rules
echo "Validating PHP rules..."
cd ../backend/php
composer install
vendor/bin/phpcs --standard=phpcs.xml --runtime-set testVersion 8.2 -p

# Validate SonarQube profiles
echo "Validating SonarQube profiles..."
for profile in ../sonar/profiles/*.xml; do
  xmllint --noout --schema sonar-profile-schema.xsd "$profile"
done

echo "✅ All rules validated successfully!"
```

### 4.6 Finding and Using Rules

#### Developer Documentation Portal

Create a searchable documentation site:

```markdown
# rules-docs/index.md
# QA Rules Catalog

## Quick Links
- [Frontend Rules](frontend/README.md)
- [Backend PHP Rules](backend/php/README.md)
- [Backend Node.js Rules](backend/node/README.md)
- [Docker Rules](docker/README.md)
- [Security Rules](security/README.md)

## Rule Categories

### 🔒 Security (Blocker)
- [no-hardcoded-credentials](rules/no-hardcoded-credentials.md)
- [no-sql-injection](rules/no-sql-injection.md)
- [validate-user-input](rules/validate-user-input.md)

### 🐛 Bug Detection (Error)
- [no-unused-variables](rules/no-unused-variables.md)
- [handle-promise-rejection](rules/handle-promise-rejection.md)
- [null-pointer-check](rules/null-pointer-check.md)

### 💡 Best Practices (Warning)
- [use-repository-pattern](rules/use-repository-pattern.md)
- [prefer-async-await](rules/prefer-async-await.md)
- [component-max-length](rules/component-max-length.md)

## Search Rules
Use the search function (Ctrl+F) or browse by:
- **Language:** JavaScript, TypeScript, PHP, Python
- **Severity:** Blocker, Error, Warning, Info
- **Category:** Security, Performance, Maintainability
```

#### IDE Integration

**VS Code Extension:**

```json
// .vscode/settings.json
{
  "eslint.options": {
    "resolvePluginsRelativeTo": "./qa-rules"
  },
  "phpcs.standard": "./qa-rules/backend/php/phpcs.xml",
  "intelephense.diagnostics.enable": true
}
```

#### Command-Line Tool

```bash
#!/bin/bash
# scripts/qa-rules-cli.sh

command=$1

case $command in
  search)
    keyword=$2
    echo "Searching for rules matching: $keyword"
    grep -r "$keyword" qa-rules/docs/ --include="*.md"
    ;;
  
  list)
    category=$2
    echo "Rules in category: $category"
    find qa-rules/docs/rules -name "*.md" -exec grep -l "Category: $category" {} \;
    ;;
  
  info)
    rule=$2
    cat "qa-rules/docs/rules/$rule.md"
    ;;
  
  version)
    cat qa-rules/VERSION
    ;;
  
  update)
    git submodule update --remote qa-rules
    echo "Rules updated to version: $(cat qa-rules/VERSION)"
    ;;
  
  *)
    echo "Usage: qa-rules-cli.sh {search|list|info|version|update}"
    ;;
esac
```

---

## Technology-Specific Configurations

### 5.1 React Configuration

**Extended `.eslintrc.react.js`:**

```javascript
module.exports = {
  extends: [
    './qa-rules/frontend/.eslintrc.base.js',
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
    'plugin:jsx-a11y/recommended'
  ],
  settings: {
    react: {
      version: 'detect'
    }
  },
  rules: {
    'react/prop-types': 'error',
    'react/no-unused-state': 'error',
    'react-hooks/rules-of-hooks': 'error',
    'react-hooks/exhaustive-deps': 'warn',
    'jsx-a11y/alt-text': 'error',
    
    // Custom React rules
    '@company/require-error-boundaries': 'error',
    '@company/no-inline-styles': 'warn'
  }
};
```

### 5.2 Vue Configuration

**Extended `.eslintrc.vue.js`:**

```javascript
module.exports = {
  extends: [
    './qa-rules/frontend/.eslintrc.base.js',
    'plugin:vue/vue3-recommended'
  ],
  parserOptions: {
    parser: '@typescript-eslint/parser'
  },
  rules: {
    'vue/multi-word-component-names': 'error',
    'vue/no-unused-components': 'error',
    'vue/require-prop-types': 'error',
    'vue/require-default-prop': 'warn',
    'vue/component-api-style': ['error', ['script-setup']],
    
    // Custom Vue rules
    '@company/vue-composable-prefix': 'error'
  }
};
```

### 5.3 PHP Configuration

**Extended `phpcs.xml`:**

```xml
<?xml version="1.0"?>
<ruleset name="Company PHP Standards">
    <!-- Include base standards from rules repo -->
    <rule ref="./qa-rules/backend/php/phpcs.xml"/>
    
    <!-- Project-specific customizations -->
    <rule ref="Generic.Files.LineLength">
        <properties>
            <property name="lineLimit" value="120"/>
        </properties>
    </rule>
    
    <!-- Symfony-specific rules if using Symfony -->
    <rule ref="Symfony">
        <exclude name="Symfony.Commenting.ClassComment"/>
    </rule>
    
    <!-- Laravel-specific rules if using Laravel -->
    <rule ref="./vendor/laravel/pint/ruleset.xml"/>
</ruleset>
```

**Extended `phpstan.neon`:**

```neon
includes:
    - qa-rules/backend/php/phpstan.neon
    - vendor/phpstan/phpstan-doctrine/extension.neon
    - vendor/phpstan/phpstan-symfony/extension.neon

parameters:
    level: 8
    paths:
        - src
        - tests
    
    # Project-specific ignores
    ignoreErrors:
        - '#Call to an undefined method.*Repository::find#'
    
    # Custom rules
    customRulesetUsed: true
```

### 5.4 Node.js Backend Configuration

**`.eslintrc.backend.js`:**

```javascript
module.exports = {
  extends: [
    './qa-rules/backend/node/.eslintrc.backend.js'
  ],
  env: {
    node: true,
    es2022: true
  },
  rules: {
    'no-console': 'off',  // Allowed in backend
    'no-process-exit': 'error',
    '@company/require-error-handling': 'error',
    '@company/no-sync-operations': 'warn'
  }
};
```

### 5.5 AI Services Configuration

**For Python-based AI services:**

`pylintrc`:

```ini
[MASTER]
load-plugins=pylint_django,pylint_flask

[MESSAGES CONTROL]
disable=C0111,C0103

[FORMAT]
max-line-length=120
indent-string='    '

[DESIGN]
max-args=10
max-locals=20
max-returns=6
max-branches=15

[CUSTOM]
# Load custom AI-specific rules
extension-pkg-whitelist=numpy,pandas,tensorflow,torch
```

`mypy.ini`:

```ini
[mypy]
python_version = 3.11
warn_return_any = True
warn_unused_configs = True
disallow_untyped_defs = True

[mypy-numpy.*]
ignore_missing_imports = True

[mypy-pandas.*]
ignore_missing_imports = True
```

---

## Playbooks

### 6.1 Onboarding New Developers

**Day 1: Environment Setup**

```bash
#!/bin/bash
# scripts/developer-onboarding.sh

echo "🚀 Welcome to the team! Setting up your QA environment..."

# Clone project
git clone --recursive https://github.com/yourcompany/myapp.git
cd myapp

# Install dependencies
echo "📦 Installing dependencies..."
cd frontend && npm install && cd ..
cd backend && composer install && cd ..

# Setup pre-commit hooks
echo "🔧 Setting up Git hooks..."
cd frontend && npx husky install && cd ..

# Sync QA rules
echo "📋 Syncing QA rules..."
bash scripts/sync-qa-rules.sh

# Run initial QA check
echo "✅ Running initial QA check..."
npm run quality-check

echo "
✅ Setup complete!

Next steps:
1. Read the QA Framework docs: docs/QA-FRAMEWORK.md
2. Browse available rules: qa-rules/docs/
3. Configure your IDE: docs/IDE-SETUP.md
4. Run 'npm run lint' before committing
5. Check SonarQube dashboard: $SONAR_URL

Happy coding! 🎉
"
```

**IDE Setup Guide (`docs/IDE-SETUP.md`):**

````markdown
# IDE Setup for QA

## VS Code

### Required Extensions
- ESLint
- Prettier
- PHP Intelephense
- SonarLint

### Settings
Add to `.vscode/settings.json`:
```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "eslint.validate": ["javascript", "typescript", "vue"],
  "php.validate.executablePath": "/usr/bin/php",
  "intelephense.environment.phpVersion": "8.2"
}
````

## PhpStorm

1. Go to Settings → Languages & Frameworks → PHP → Quality Tools
2. Enable PHP_CodeSniffer, configure path: `vendor/bin/phpcs`
3. Enable PHPStan, configure path: `vendor/bin/phpstan`
4. Enable ESLint, use config: `.eslintrc.js`

````

### 6.2 Adding a New Microservice

**Checklist:**
```markdown
# New Microservice QA Setup Checklist

- [ ] Clone QA rules as submodule
  ```bash
  git submodule add https://github.com/yourcompany/qa-rules.git qa-rules
````

- [ ] Setup language-specific config
    
    - [ ] Frontend: Copy `.eslintrc.js`, `tsconfig.json`, `.prettierrc`
    - [ ] Backend: Copy `phpcs.xml`, `phpstan.neon`, `composer.json` scripts
- [ ] Configure pre-commit hooks
    
    ```bash
    npm install husky lint-staged --save-dev
    npx husky init
    ```
    
- [ ] Create `sonar-project.properties`
    
    ```properties
    sonar.projectKey=myapp-newservice
    sonar.projectName=New Service
    sonar.sources=src
    ```
    
- [ ] Add CI/CD pipeline
    
    - [ ] Copy `.github/workflows/qa-pipeline.yml`
    - [ ] Update project-specific paths
    - [ ] Add SonarQube secrets
- [ ] Add Dockerfile with QA stage
    
    - [ ] Copy `Dockerfile.multistage`
    - [ ] Add QA rules fetch stage
- [ ] Register in SonarQube
    
    ```bash
    bash scripts/register-sonar-project.sh newservice
    ```
    
- [ ] Document service-specific rules
    
    - [ ] Create `docs/QA-RULES.md`
    - [ ] List any exceptions or customizations
- [ ] Test full pipeline
    
    - [ ] Run local QA: `npm run quality-check`
    - [ ] Push to trigger CI/CD
    - [ ] Verify SonarQube analysis
- [ ] Update team documentation
    

````

### 6.3 Handling QA Failures

**Playbook for Build Failures:**

```markdown
# QA Failure Response Playbook

## Stage 1: Local Development Failures

### Pre-commit Hook Failure
1. **Review the error message**
   ```bash
   npm run lint -- --debug
````

2. **Auto-fix if possible**
    
    ```bash
    npm run lint:fix
    npm run format
    ```
    
3. **If auto-fix doesn't work:**
    
    - Check the specific rule documentation: `qa-rules/docs/rules/[rule-name].md`
    - Fix manually
    - If rule is incorrect, discuss with team
4. **Bypass (only if absolutely necessary)**
    
    ```bash
    # Add to specific line
    // eslint-disable-next-line rule-name
    
    # Or commit without hooks (NOT RECOMMENDED)
    git commit --no-verify
    ```
    

## Stage 2: CI/CD Pipeline Failures

### ESLint/PHPStan Failures

1. **Review CI logs** for specific failures
2. **Pull latest rules**
    
    ```bash
    git submodule update --remote qa-rulesnpm install
    ```
    
3. **Run locally**
    
    ```bash
    npm run lintcomposer run analyse
    ```
    
4. **Fix issues** and re-push

### Test Coverage Failures

1. **Check coverage report** in CI artifacts
2. **Identify untested code**
3. **Add tests**
    
    ```bash
    npm run test:coveragecomposer run test
    ```
    
4. **Verify coverage threshold met**

### Security Vulnerability Failures

1. **Review vulnerability details**
2. **Update dependencies**
    
    ```bash
    npm audit fixcomposer update --with-dependencies
    ```
    
3. **If no fix available:**
    - Evaluate risk
    - Document exception
    - Create ticket to address

## Stage 3: SonarQube Quality Gate Failures

### Quality Gate Failed

1. **Access SonarQube dashboard**
    
    - Go to: `$SONAR_URL/dashboard?id=myapp`
2. **Review failed conditions**
    
    - Coverage too low?
    - New bugs/vulnerabilities?
    - Code smells?
3. **Address issues**
    
    - Fix code quality issues
    - Add tests for coverage
    - Refactor complex code
4. **Request review** if disagreement with rule
    

### Requesting Rule Exception

1. **Document justification**
    
    - Why the rule doesn't apply
    - Risk assessment
    - Alternative mitigation
2. **Create exception request**
    
    ```markdown
    # Rule Exception Request
    
    **Rule:** no-console-production
    **Project:** myapp-frontend
    **Justification:** Debug logging for monitoring service
    **Alternative:** Using proper logging framework not feasible
    **Risk:** Low - only in non-production environments
    **Approver:** Tech Lead
    ```
    
3. **Submit for approval** via PR to qa-rules repo
    
4. **If approved, add to config**
    
    ```javascript
    // .eslintrc.js
    rules: {
      'no-console': ['error', { allow: ['warn', 'error'] }]
    }
    ```
    

````

### 6.4 Quarterly Rules Review

**Process:**

```markdown
# Quarterly QA Rules Review

**Frequency:** Every 3 months  
**Participants:** Tech leads, senior engineers, QA team  
**Duration:** 2 hours

## Agenda

### 1. Metrics Review (30 min)
- Review SonarQube trends
- Identify most common violations
- Analyze false positive rate
- Review exception requests

### 2. Rule Effectiveness (30 min)
- Which rules caught real issues?
- Which rules caused friction?
- Are severity levels appropriate?
- Any rules to deprecate?

### 3. New Rules Discussion (30 min)
- Review proposed new rules
- Discuss custom rules from teams
- Prioritize implementation
- Assign owners

### 4. Technology Updates (20 min)
- New framework versions
- New linting tools
- Security advisories
- Industry best practices

### 5. Action Items (10 min)
- Document decisions
- Create tickets for changes
- Schedule next review

## Post-Meeting

1. Update `qa-rules` repository
2. Increment version
3. Communicate changes to teams
4. Update documentation
5. Plan rollout timeline
````

### 6.5 Emergency Rule Disable

**When a rule causes blocking issues:**

```bash
#!/bin/bash
# scripts/emergency-disable-rule.sh

RULE_NAME=$1
REASON=$2

if [ -z "$RULE_NAME" ] || [ -z "$REASON" ]; then
  echo "Usage: emergency-disable-rule.sh <rule-name> <reason>"
  exit 1
fi

echo "⚠️  EMERGENCY: Disabling rule $RULE_NAME"
echo "Reason: $REASON"

# Create emergency branch
git checkout -b emergency/disable-$RULE_NAME

# Disable in ESLint
sed -i "s/'$RULE_NAME': 'error'/'$RULE_NAME': 'off'/g" qa-rules/frontend/.eslintrc.base.js

# Disable in PHP
sed -i "s/<rule ref=\"$RULE_NAME\"\/>/<rule ref=\"$RULE_NAME\"><severity>0<\/severity><\/rule>/g" qa-rules/backend/php/phpcs.xml

# Commit and push
git add .
git commit -m "emergency: disable $RULE_NAME - $REASON"
git push origin emergency/disable-$RULE_NAME

# Create incident report
cat > incident-reports/$(date +%Y%m%d)-$RULE_NAME.md << EOF
# Emergency Rule Disable

**Date:** $(date)
**Rule:** $RULE_NAME
**Reason:** $REASON
**Disabled by:** $(git config user.name)

## Impact
- [ ] Number of projects affected:
- [ ] Severity of blocking issues:

## Next Steps
- [ ] Root cause analysis
- [ ] Rule modification or removal
- [ ] Communication to teams
- [ ] Re-enable or replace rule

## Timeline
- Disabled: $(date)
- Analysis complete:
- Resolution:
EOF

echo "
✅ Rule disabled in emergency branch
📄 Incident report created
🔔 Notify team leads immediately
📋 Schedule post-mortem
"
```

---

## Continuous Improvement Process

### 7.1 Feedback Loop

```
┌─────────────────────────────────────────────────────────┐
│                    Feedback Loop                         │
└─────────────────────────────────────────────────────────┘
              │
              ▼
    ┌─────────────────┐
    │  Developers     │
    │  Use Rules      │
    └────────┬────────┘
              │
              ▼
    ┌─────────────────┐
    │  Report Issues  │────► GitHub Issues
    │  & Suggestions  │────► Slack #qa-feedback
    └────────┬────────┘
              │
              ▼
    ┌─────────────────┐
    │  QA Team        │
    │  Reviews        │
    └────────┬────────┘
              │
              ▼
    ┌─────────────────┐
    │  Prioritize &   │
    │  Implement      │
    └────────┬────────┘
              │
              ▼
    ┌─────────────────┐
    │  Version &      │
    │  Publish        │
    └────────┬────────┘
              │
              ▼
    ┌─────────────────┐
    │  Teams Adopt    │
    │  New Version    │
    └────────┬────────┘
              │
              └──────────────────┐
                                  │
                                  ▼
                           (Repeat)
```

### 7.2 Metrics Dashboard

**Key Metrics to Track:**

```markdown
# QA Metrics Dashboard

## Quality Trends
- **Code Coverage:** 85% (↑ 2% from last month)
- **Technical Debt:** 12 days (↓ 3 days)
- **Bug Density:** 0.5 per 1K LOC (↓ 0.1)
- **Duplication:** 2.3% (stable)

## Rule Effectiveness
- **Total Rules:** 156
- **Active Rules:** 142
- **Disabled Rules:** 14
- **False Positive Rate:** 3.2% (target: <5%)

## Developer Impact
- **Avg. Time to Fix:** 8 minutes
- **Pre-commit Success Rate:** 94%
- **CI/CD Success Rate:** 89%
- **SonarQube Pass Rate:** 91%

## Rule Violations (Top 5)
1. Missing test coverage (234 instances)
2. Complexity over threshold (89 instances)
3. Unused imports (67 instances)
4. Missing documentation (45 instances)
5. Security: Hardcoded credentials (12 instances)

## Exceptions
- **Active Exceptions:** 8
- **Pending Review:** 3
- **Avg. Exception Duration:** 14 days
```

### 7.3 Training Program

**Monthly QA Training Sessions:**

```markdown
# QA Training Calendar

## Month 1: Introduction to QA Framework
- Overview of 3-stage approach
- Setting up local environment
- Understanding rules documentation
- Q&A

## Month 2: Advanced Linting
- Custom rule creation
- Debugging linting issues
- Performance optimization
- Case studies

## Month 3: Security Best Practices
- OWASP Top 10
- Security-focused rules
- Vulnerability scanning
- Incident response

## Month 4: Testing Strategies
- Unit testing best practices
- Integration testing
- Test coverage analysis
- Mocking and fixtures

## Quarterly: Hands-on Workshop
- Pair programming with QA checks
- Real-world problem solving
- Contribution to rules repository
```

---

## Appendices

### Appendix A: Tool Versions

```yaml
# tool-versions.yml
frontend:
  node: 18.x
  npm: 9.x
  eslint: ^8.50.0
  typescript: ^5.2.0
  prettier: ^3.0.0
  jest: ^29.7.0

backend_php:
  php: 8.2
  composer: ^2.6
  phpcs: ^3.7
  phpstan: ^1.10
  phpunit: ^10.4

backend_node:
  node: 18.x
  express: ^4.18
  jest: ^29.7.0

sonarqube:
  server: 10.3-community
  scanner: ^5.0

docker:
  hadolint: ^2.12
  trivy: ^0.45

cicd:
  github_actions: latest
  gitlab_ci: latest
```

### Appendix B: Rule Categories

```markdown
# Complete Rule Categories

## Security (BLOCKER)
- SQL Injection Prevention
- XSS Prevention
- CSRF Protection
- Authentication & Authorization
- Cryptography Standards
- Secrets Management

## Reliability (CRITICAL)
- Null Pointer Checks
- Error Handling
- Resource Management
- Concurrency Safety
- Data Validation

## Maintainability (MAJOR)
- Code Complexity
- Code Duplication
- Naming Conventions
- Documentation Requirements
- Modularity

## Performance (MAJOR)
- Algorithmic Efficiency
- Database Query Optimization
- Caching Strategies
- Memory Management

## Compatibility (MINOR)
- Browser Support
- PHP Version Compatibility
- Deprecated API Usage
```

### Appendix C: Contact & Support

```markdown
# QA Framework Support

## Resources
- **Documentation:** https://docs.company.com/qa-framework
- **Rules Repository:** https://github.com/yourcompany/qa-rules
- **SonarQube:** https://sonar.company.com

## Support Channels
- **Slack:** #qa-support
- **Email:** qa-team@company.com
- **Office Hours:** Wednesdays 2-3 PM

## Escalation
1. Check documentation
2. Search existing issues
3. Ask in #qa-support
4. Create GitHub issue
5. Escalate to QA Team Lead

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- How to propose new rules
- How to report bugs
- How to submit pull requests
```

### Appendix D: Glossary

```markdown
# Glossary

**Blocker:** Severity level requiring immediate fix before merge  
**Code Smell:** Code that is technically correct but indicates deeper problems  
**Coverage:** Percentage of code executed by tests  
**Cyclomatic Complexity:** Measure of code complexity based on control flow  
**Duplication:** Repeated code blocks that should be refactored  
**ESLint:** JavaScript linting utility  
**False Positive:** Rule violation incorrectly flagged  
**Git Hook:** Script that runs automatically on Git events  
**Lint:** Process of running static code analysis  
**PHPStan:** PHP static analysis tool  
**Pre-commit:** Git hook that runs before commit  
**Quality Gate:** Set of conditions code must meet  
**SonarQube:** Platform for continuous code quality inspection  
**Technical Debt:** Cost of additional work due to quick solutions  
**Vulnerability:** Security weakness that could be exploited
```

---

## Document History

|Version|Date|Author|Changes|
|---|---|---|---|
|1.0|2025-10-22|QA Team|Initial release|

---

**End of Document**