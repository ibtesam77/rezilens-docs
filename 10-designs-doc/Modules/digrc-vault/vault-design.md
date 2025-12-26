## Environment-First Vault Structure

### 1. **Revised Secrets Engine Hierarchy**

```
vault/
├── draft/                          # Draft/local development
│   ├── infra/
│   │   ├── aws/
│   │   │   ├── credentials
│   │   │   ├── vpc-config
│   │   │   └── eks-config
│   │   ├── kubernetes/
│   │   ├── terraform/
│   │   └── docker/
│   ├── services/
│   │   ├── digrc-api-service/
│   │   │   ├── config
│   │   │   ├── secrets
│   │   ├── n8n/
│   │   │   ├── credentials
│   │   │   ├── webhooks
│   │   │   └── config
│   │   └── notification-service/
│   ├── databases/
│   │   ├── postgresql/
│   │   ├── mongodb/
│   │   ├── redis/
│   └── external-services/
│       ├── stripe-test/
│       ├── sendgrid-test/
│       └── slack-webhooks/
│
├── dev/                            # Development environment
│   ├── infra/
│   │   ├── aws/
│   │   ├── kubernetes/
│   │   ├── terraform/
│   │   └── networking/
│   ├── services/
│   │   ├── api-gateway/
│   │   ├── user-service/
│   │   ├── payment-service/
│   │   ├── n8n/
│   │   └── notification-service/
│   ├── databases/
│   │   ├── postgresql/
│   │   ├── mongodb/
│   │   ├── redis/
│   │   └── elasticsearch/
│   └── external-services/
│       ├── stripe-test/
│       ├── sendgrid-test/
│       └── datadog/
│
├── staging/                        # Staging environment
│   ├── infra/
│   │   ├── aws/
│   │   ├── kubernetes/
│   │   ├── terraform/
│   │   └── cdn/
│   ├── services/
│   │   ├── api-gateway/
│   │   ├── user-service/
│   │   ├── payment-service/
│   │   ├── n8n/
│   │   └── notification-service/
│   ├── databases/
│   │   ├── postgresql/
│   │   ├── mongodb/
│   │   ├── redis/
│   │   └── elasticsearch/
│   └── external-services/
│       ├── stripe-test/
│       ├── sendgrid/
│       └── datadog/
│
└── prod/                           # Production environment
    ├── infra/
    │   ├── aws/
    │   ├── kubernetes/
    │   ├── terraform/
    │   ├── cdn/
    │   └── monitoring/
    ├── services/
    │   ├── api-gateway/
    │   ├── user-service/
    │   ├── payment-service/
    │   ├── n8n/
    │   └── notification-service/
    ├── databases/
    │   ├── postgresql/
    │   ├── mongodb/
    │   ├── redis/
    │   └── elasticsearch/
    └── external-services/
        ├── stripe-live/
        ├── sendgrid/
        ├── twilio/
        └── datadog/
```

### 2. **Updated Docker Compose Setup**

```yaml
# docker-compose.yml
version: '3.8'

services:
  vault:
    image: hashicorp/vault:latest
    container_name: vault
    restart: unless-stopped
    ports:
      - "8200:8200"
    environment:
      VAULT_ADDR: 'http://0.0.0.0:8200'
      VAULT_API_ADDR: 'http://0.0.0.0:8200'
    cap_add:
      - IPC_LOCK
    volumes:
      - ./vault-data:/vault/data
      - ./vault-config:/vault/config
      - ./vault-logs:/vault/logs
      - ./vault-policies:/vault/policies
    command: server -config=/vault/config/vault.hcl
    networks:
      - vault-network
    healthcheck:
      test: ["CMD", "vault", "status"]
      interval: 10s
      timeout: 5s
      retries: 3

  vault-ui:
    image: djenriquez/vault-ui:latest
    container_name: vault-ui
    restart: unless-stopped
    ports:
      - "8000:8000"
    environment:
      VAULT_URL_DEFAULT: http://vault:8200
      VAULT_AUTH_DEFAULT: TOKEN
      NODE_TLS_REJECT_UNAUTHORIZED: 0
    depends_on:
      - vault
    networks:
      - vault-network

networks:
  vault-network:
    driver: bridge

volumes:
  vault-data:
```

### 3. **Vault Configuration**

```hcl
# vault-config/vault.hcl
storage "file" {
  path = "/vault/data"
}

listener "tcp" {
  address       = "0.0.0.0:8200"
  tls_disable   = 1  # Enable TLS in production!
}

ui = true

api_addr = "http://0.0.0.0:8200"
cluster_addr = "https://0.0.0.0:8201"

default_lease_ttl = "168h"
max_lease_ttl = "720h"

log_level = "info"
```

### 4. **Comprehensive Initialization Script**

```bash
#!/bin/bash
# init-vault.sh

set -e

export VAULT_ADDR='http://localhost:8200'

echo "🔐 Starting Vault initialization..."

# Wait for Vault to be ready
echo "⏳ Waiting for Vault to start..."
until curl -s ${VAULT_ADDR}/v1/sys/health | grep -q "initialized"; do
  sleep 2
done

# Initialize Vault if not already initialized
if ! vault status &>/dev/null; then
  echo "🔧 Initializing Vault..."
  vault operator init -key-shares=5 -key-threshold=3 > vault-keys.txt
  echo "⚠️  IMPORTANT: Vault keys saved to vault-keys.txt - SECURE THIS FILE!"
  
  # Unseal vault
  UNSEAL_KEY_1=$(grep 'Unseal Key 1:' vault-keys.txt | awk '{print $NF}')
  UNSEAL_KEY_2=$(grep 'Unseal Key 2:' vault-keys.txt | awk '{print $NF}')
  UNSEAL_KEY_3=$(grep 'Unseal Key 3:' vault-keys.txt | awk '{print $NF}')
  
  vault operator unseal $UNSEAL_KEY_1
  vault operator unseal $UNSEAL_KEY_2
  vault operator unseal $UNSEAL_KEY_3
  
  export VAULT_TOKEN=$(grep 'Initial Root Token:' vault-keys.txt | awk '{print $NF}')
else
  echo "ℹ️  Vault already initialized"
  read -sp "Enter root token: " VAULT_TOKEN
  export VAULT_TOKEN
  echo
fi

vault login $VAULT_TOKEN

echo "✅ Logged in to Vault"

# Enable KV v2 secrets engines for each environment
echo "📁 Creating environment-based structure..."

for env in draft dev staging prod; do
  echo "  Setting up $env environment..."
  
  # Enable secrets engines
  vault secrets enable -path=${env} kv-v2 2>/dev/null || echo "    ${env} already enabled"
  
  # Create metadata for environment
  vault kv metadata put ${env}/ \
    max_versions=10 \
    cas_required=false
done

echo "✅ Environment secrets engines created"

# Create policies for each environment
echo "🔒 Creating access policies..."

# Draft environment - full access for all developers
cat > vault-policies/draft-policy.hcl <<EOF
# Draft environment - full access for developers
path "draft/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}
EOF

# Dev environment - full access for developers
cat > vault-policies/dev-policy.hcl <<EOF
# Dev environment - full access for developers
path "dev/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

# Can read draft to copy configs
path "draft/*" {
  capabilities = ["read", "list"]
}
EOF

# Staging environment - developers can read, DevOps can write
cat > vault-policies/staging-developer-policy.hcl <<EOF
# Staging environment - read-only for developers
path "staging/*" {
  capabilities = ["read", "list"]
}
EOF

cat > vault-policies/staging-devops-policy.hcl <<EOF
# Staging environment - full access for DevOps
path "staging/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "dev/*" {
  capabilities = ["read", "list"]
}
EOF

# Production environment - strict access
cat > vault-policies/prod-readonly-policy.hcl <<EOF
# Production environment - read-only access
path "prod/*" {
  capabilities = ["read", "list"]
}
EOF

cat > vault-policies/prod-admin-policy.hcl <<EOF
# Production environment - admin access
path "prod/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "staging/*" {
  capabilities = ["read", "list"]
}
EOF

# Service-specific policies
cat > vault-policies/service-policy.hcl <<EOF
# Services can read their own configs based on environment
path "{{identity.entity.metadata.environment}}/services/{{identity.entity.metadata.service_name}}/*" {
  capabilities = ["read", "list"]
}

path "{{identity.entity.metadata.environment}}/databases/*" {
  capabilities = ["read", "list"]
}

path "{{identity.entity.metadata.environment}}/external-services/*" {
  capabilities = ["read", "list"]
}
EOF

# Apply all policies
vault policy write draft vault-policies/draft-policy.hcl
vault policy write dev vault-policies/dev-policy.hcl
vault policy write staging-developer vault-policies/staging-developer-policy.hcl
vault policy write staging-devops vault-policies/staging-devops-policy.hcl
vault policy write prod-readonly vault-policies/prod-readonly-policy.hcl
vault policy write prod-admin vault-policies/prod-admin-policy.hcl
vault policy write service vault-policies/service-policy.hcl

echo "✅ Policies created"

# Enable authentication methods
echo "🔑 Enabling authentication methods..."
vault auth enable userpass 2>/dev/null || echo "  userpass already enabled"
vault auth enable approle 2>/dev/null || echo "  approle already enabled"

echo "✅ Auth methods enabled"

# Create example structure for each environment
echo "📝 Creating example secrets..."

# Draft environment examples
vault kv put draft/services/n8n/config \
  port="5678" \
  protocol="http" \
  host="localhost" \
  webhook_url="http://localhost:5678" \
  basic_auth_active="false"

vault kv put draft/services/n8n/database \
  type="sqlite" \
  path="/home/node/.n8n/database.sqlite"

vault kv put draft/infra/aws/credentials \
  access_key="localstack" \
  secret_key="localstack" \
  region="us-east-1" \
  endpoint="http://localhost:4566"

vault kv put draft/databases/postgresql/credentials \
  host="localhost" \
  port="5432" \
  username="postgres" \
  password="postgres" \
  database="draft_db"

# Dev environment examples
vault kv put dev/services/n8n/config \
  port="5678" \
  protocol="https" \
  host="n8n-dev.company.com" \
  webhook_url="https://n8n-dev.company.com" \
  basic_auth_active="true"

vault kv put dev/services/n8n/database \
  type="postgresdb" \
  host="postgres-dev.company.com" \
  port="5432" \
  database="n8n_dev"

vault kv put dev/infra/aws/credentials \
  access_key="AKIA_DEV_EXAMPLE" \
  secret_key="dev_secret_key_example" \
  region="us-east-1"

vault kv put dev/infra/kubernetes/config \
  cluster_name="dev-eks-cluster" \
  cluster_endpoint="https://dev-eks.company.com" \
  region="us-east-1"

vault kv put dev/databases/postgresql/credentials \
  host="postgres-dev.company.com" \
  port="5432" \
  username="app_user_dev" \
  password="dev_password_change_me" \
  database="app_dev" \
  ssl_mode="require"

vault kv put dev/external-services/stripe \
  publishable_key="pk_test_..." \
  secret_key="sk_test_..." \
  webhook_secret="whsec_test_..."

# Staging environment examples
vault kv put staging/services/n8n/config \
  port="5678" \
  protocol="https" \
  host="n8n-staging.company.com" \
  webhook_url="https://n8n-staging.company.com" \
  basic_auth_active="true" \
  encryption_key="staging_encryption_key"

vault kv put staging/infra/kubernetes/config \
  cluster_name="staging-eks-cluster" \
  cluster_endpoint="https://staging-eks.company.com" \
  region="us-east-1"

vault kv put staging/databases/postgresql/credentials \
  host="postgres-staging.company.com" \
  port="5432" \
  username="app_user_staging" \
  password="staging_password_change_me" \
  database="app_staging" \
  ssl_mode="require"

# Production environment examples (placeholder - update with real values)
vault kv put prod/services/n8n/config \
  port="5678" \
  protocol="https" \
  host="n8n.company.com" \
  webhook_url="https://n8n.company.com" \
  basic_auth_active="true" \
  encryption_key="CHANGE_THIS_PROD_ENCRYPTION_KEY"

vault kv put prod/infra/kubernetes/config \
  cluster_name="prod-eks-cluster" \
  cluster_endpoint="https://prod-eks.company.com" \
  region="us-east-1"

vault kv put prod/databases/postgresql/credentials \
  host="postgres-prod.company.com" \
  port="5432" \
  username="app_user_prod" \
  password="CHANGE_THIS_PROD_PASSWORD" \
  database="app_prod" \
  ssl_mode="require" \
  max_connections="100"

vault kv put prod/external-services/stripe \
  publishable_key="pk_live_CHANGE_THIS" \
  secret_key="sk_live_CHANGE_THIS" \
  webhook_secret="whsec_CHANGE_THIS"

echo "✅ Example secrets created"

# Create example users
echo "👥 Creating example users..."

# Developer user
vault write auth/userpass/users/developer \
  password="developer123" \
  policies="draft,dev,staging-developer"

# DevOps user
vault write auth/userpass/users/devops \
  password="devops123" \
  policies="draft,dev,staging-devops,prod-readonly"

# Admin user
vault write auth/userpass/users/admin \
  password="admin123" \
  policies="draft,dev,staging-devops,prod-admin"

echo "✅ Example users created"
echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "🎉 Vault initialization complete!"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo ""
echo "📋 Summary:"
echo "  • Vault Address: ${VAULT_ADDR}"
echo "  • Vault UI: http://localhost:8000"
echo "  • Root Token: ${VAULT_TOKEN}"
echo ""
echo "👥 Test Users Created:"
echo "  • developer / developer123 (draft, dev, staging read-only)"
echo "  • devops / devops123 (draft, dev, staging full, prod read-only)"
echo "  • admin / admin123 (all environments)"
echo ""
echo "🏗️  Environments Created:"
echo "  • draft/   - Local development, full access for all devs"
echo "  • dev/     - Development environment, full access for devs"
echo "  • staging/ - Staging environment, read-only for devs, full for devops"
echo "  • prod/    - Production environment, restricted access"
echo ""
echo "⚠️  IMPORTANT: Secure vault-keys.txt file immediately!"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
```

### 5. **Makefile for Management**

```makefile
# Makefile
.PHONY: setup start stop restart logs init clean backup restore help

# Configuration
VAULT_ADDR ?= http://localhost:8200
export VAULT_ADDR

help:
	@echo "Vault Management Commands:"
	@echo "  make setup     - Create directory structure"
	@echo "  make start     - Start Vault services"
	@echo "  make stop      - Stop Vault services"
	@echo "  make restart   - Restart Vault services"
	@echo "  make init      - Initialize Vault with environment structure"
	@echo "  make logs      - View Vault logs"
	@echo "  make backup    - Backup all secrets"
	@echo "  make restore   - Restore secrets from backup"
	@echo "  make clean     - Remove all data (DANGEROUS)"
	@echo ""
	@echo "Environment Management:"
	@echo "  make list-draft     - List all draft secrets"
	@echo "  make list-dev       - List all dev secrets"
	@echo "  make list-staging   - List all staging secrets"
	@echo "  make list-prod      - List all prod secrets"

setup:
	@echo "📁 Creating directory structure..."
	@mkdir -p vault-data vault-config vault-logs vault-policies
	@chmod -R 755 vault-data vault-config vault-logs vault-policies
	@echo "✅ Directory structure created"

start: setup
	@echo "🚀 Starting Vault..."
	@docker-compose up -d
	@echo "⏳ Waiting for Vault to be ready..."
	@sleep 5
	@echo "✅ Vault is running at $(VAULT_ADDR)"
	@echo "✅ Vault UI is running at http://localhost:8000"

stop:
	@echo "🛑 Stopping Vault..."
	@docker-compose down
	@echo "✅ Vault stopped"

restart: stop start

logs:
	@docker-compose logs -f vault

init:
	@echo "🔐 Initializing Vault with environment structure..."
	@chmod +x init-vault.sh
	@./init-vault.sh

# List secrets by environment
list-draft:
	@echo "📋 Draft environment secrets:"
	@vault kv list draft/ || true
	@echo "\n📦 Services:"
	@vault kv list draft/services/ || true
	@echo "\n🏗️  Infrastructure:"
	@vault kv list draft/infra/ || true
	@echo "\n🗄️  Databases:"
	@vault kv list draft/databases/ || true

list-dev:
	@echo "📋 Dev environment secrets:"
	@vault kv list dev/ || true
	@echo "\n📦 Services:"
	@vault kv list dev/services/ || true
	@echo "\n🏗️  Infrastructure:"
	@vault kv list dev/infra/ || true
	@echo "\n🗄️  Databases:"
	@vault kv list dev/databases/ || true

list-staging:
	@echo "📋 Staging environment secrets:"
	@vault kv list staging/ || true
	@echo "\n📦 Services:"
	@vault kv list staging/services/ || true
	@echo "\n🏗️  Infrastructure:"
	@vault kv list staging/infra/ || true
	@echo "\n🗄️  Databases:"
	@vault kv list staging/databases/ || true

list-prod:
	@echo "📋 Production environment secrets:"
	@vault kv list prod/ || true
	@echo "\n📦 Services:"
	@vault kv list prod/services/ || true
	@echo "\n🏗️  Infrastructure:"
	@vault kv list prod/infra/ || true
	@echo "\n🗄️  Databases:"
	@vault kv list prod/databases/ || true

backup:
	@echo "💾 Backing up Vault secrets..."
	@mkdir -p backups/$$(date +%Y%m%d_%H%M%S)
	@./backup-vault.sh backups/$$(date +%Y%m%d_%H%M%S)
	@echo "✅ Backup completed"

clean:
	@echo "⚠️  WARNING: This will delete ALL Vault data!"
	@read -p "Are you sure? Type 'yes' to confirm: " confirm; \
	if [ "$$confirm" = "yes" ]; then \
		docker-compose down -v; \
		rm -rf vault-data vault-logs vault-keys.txt; \
		echo "✅ All data removed"; \
	else \
		echo "❌ Cancelled"; \
	fi
```

### 6. **Backup Script**

```bash
#!/bin/bash
# backup-vault.sh

set -e

BACKUP_DIR=${1:-"backups/$(date +%Y%m%d_%H%M%S)"}
mkdir -p "$BACKUP_DIR"

export VAULT_ADDR='http://localhost:8200'

echo "💾 Starting Vault backup to $BACKUP_DIR..."

# Backup each environment
for env in draft dev staging prod; do
  echo "  Backing up $env environment..."
  
  # Create environment directory
  mkdir -p "$BACKUP_DIR/$env"
  
  # Backup services
  if vault kv list ${env}/services/ &>/dev/null; then
    for service in $(vault kv list -format=json ${env}/services/ | jq -r '.[]'); do
      service_name=${service%/}
      echo "    - services/$service_name"
      vault kv get -format=json ${env}/services/${service_name} > "$BACKUP_DIR/$env/services_${service_name}.json"
    done
  fi
  
  # Backup infrastructure
  if vault kv list ${env}/infra/ &>/dev/null; then
    for component in $(vault kv list -format=json ${env}/infra/ | jq -r '.[]'); then
      component_name=${component%/}
      echo "    - infra/$component_name"
      vault kv get -format=json ${env}/infra/${component_name} > "$BACKUP_DIR/$env/infra_${component_name}.json"
    done
  fi
  
  # Backup databases
  if vault kv list ${env}/databases/ &>/dev/null; then
    for db in $(vault kv list -format=json ${env}/databases/ | jq -r '.[]'); then
      db_name=${db%/}
      echo "    - databases/$db_name"
      vault kv get -format=json ${env}/databases/${db_name} > "$BACKUP_DIR/$env/databases_${db_name}.json"
    done
  fi
  
  # Backup external services
  if vault kv list ${env}/external-services/ &>/dev/null; then
    for ext in $(vault kv list -format=json ${env}/external-services/ | jq -r '.[]'); then
      ext_name=${ext%/}
      echo "    - external-services/$ext_name"
      vault kv get -format=json ${env}/external-services/${ext_name} > "$BACKUP_DIR/$env/external_${ext_name}.json"
    done
  fi
done

# Backup policies
echo "  Backing up policies..."
mkdir -p "$BACKUP_DIR/policies"
vault policy list -format=json | jq -r '.[]' | while read policy; do
  vault policy read "$policy" > "$BACKUP_DIR/policies/${policy}.hcl"
done

echo "✅ Backup completed: $BACKUP_DIR"
echo "📦 Backup size: $(du -sh $BACKUP_DIR | cut -f1)"
```

Make it executable:

```bash
chmod +x backup-vault.sh
```

---

## 📚 **UPDATED DEVELOPER PLAYBOOK**

### Environment-Based Configuration Management

---

#### **Quick Start**

```bash
# 1. Install Vault CLI
brew install vault  # macOS
# OR
apt-get install vault  # Linux

# 2. Set environment
export VAULT_ADDR='http://vault.company.com:8200'

# 3. Login
vault login -method=userpass username=your-username

# 4. Start adding configs!
```

---

### **Understanding the Structure**

**Path Format:**

```
{environment}/{category}/{service-or-component}/{config-type}
```

**Environments:**

- `draft/` - Your local machine, LocalStack, Docker Compose
- `dev/` - Shared development environment
- `staging/` - Pre-production testing
- `prod/` - Production (restricted access)

**Categories:**

- `services/` - Application services (APIs, workers, n8n, etc.)
- `infra/` - Infrastructure (AWS, K8s, Terraform, networking)
- `databases/` - Database credentials
- `external-services/` - Third-party integrations (Stripe, SendGrid, etc.)

---

### **Common Operations by Environment**

#### **Draft Environment (Local Development)**

```bash
# Add your local n8n config
vault kv put draft/services/n8n/config \
  port=5678 \
  host=localhost \
  protocol=http \
  webhook_url=http://localhost:5678 \
  basic_auth_active=false

# Add local database
vault kv put draft/databases/postgresql/credentials \
  host=localhost \
  port=5432 \
  username=postgres \
  password=postgres \
  database=myapp_draft

# Add LocalStack AWS credentials
vault kv put draft/infra/aws/credentials \
  access_key=localstack \
  secret_key=localstack \
  region=us-east-1 \
  endpoint=http://localhost:4566

# Read your config
vault kv get draft/services/n8n/config
vault kv get -field=port draft/services/n8n/config
```

#### **Dev Environment (Shared Development)**

```bash
# Add your service config
vault kv put dev/services/my-api/config \
  port=8080 \
  log_level=debug \
  cors_origins='http://localhost:3000' \
  rate_limit=100

# Add database credentials
vault kv put dev/services/my-api/database \
  host=postgres-dev.company.com \
  port=5432 \
  username=my_api_dev \
  password='DevPassword123!' \
  database=my_api_dev \
  ssl_mode=require

# Add API keys
vault kv put dev/services/my-api/secrets \
  jwt_secret='dev-jwt-secret-key' \
  api_key='dev_api_key_12345'

# Test external service (Stripe test mode)
vault kv put dev/external-services/stripe \
  publishable_key='pk_test_...' \
  secret_key='sk_test_...' \
  webhook_secret='whsec_test_...'
```

#### **Staging Environment**

```bash
# Most developers have read-only access to staging
# Read config to verify before promoting to production
vault kv get staging/services/my-api/config

# DevOps can write to staging
vault kv put staging/services/my-api/config \
  port=8080 \
  log_level=info \
  cors_origins='https://staging.company.com' \
  rate_limit=1000
```

#### **Production Environment**

```bash
# Most developers have read-only or no access to prod
# Only admins/DevOps can write

# Read production config (if you have permission)
vault kv get prod/services/my-api/config

# Admins add production secrets
vault kv put prod/external-services/stripe \
  publishable_key='pk_live_...' \
  secret_key='sk_live_...' \
  webhook_secret='whsec_...'
```

---

### **Adding Different Types of Configs**

#### **1. Service Application Config**

```bash
# Basic service configuration
vault kv put dev/services/user-api/config \
  service_name=user-api \
  port=3000 \
  environment=development \
  log_level=debug \
  enable_metrics=true \
  enable_tracing=false \
  cors_origins='http://localhost:3000,http://localhost:3001' \
  rate_limit_requests=100 \
  rate_limit_window=60
```

#### **2. Database Credentials**

```bash
# PostgreSQL
vault kv put dev/databases/postgresql/app-db \
  host=postgres-dev.company.com \
  port=5432 \
  username=app_user \
  password='Secure_Pass_123!' \
  database=app_dev \
  ssl_mode=require \
  max_connections=20 \
  connection_timeout=30

# MongoDB
vault kv put dev/databases/mongodb/app-db \
  connection_string='mongodb://user:pass@mongodb-dev:27017/app_dev' \
  database=app_dev \
  auth_source=admin

# Redis
vault kv put dev/databases/redis/cache \
  host=redis-dev.company.com \
  port=6379 \
  password='redis_password' \
  db=0 \
  max_retries=3
```

#### **3. Infrastructure Configs**

```bash
# AWS credentials
vault kv put dev/infra/aws/credentials \
  access_key='AKIA...' \
  secret_key='...' \
  region=us-east-1 \
  account_id='123456789012'

# Kubernetes config
vault kv put dev/infra/kubernetes/cluster \
  cluster_name=dev-eks-cluster \
  cluster_endpoint='https://ABC123.gr7.us-east-1.eks.amazonaws.com' \
  region=us-east-1 \
  namespace=development

# Terraform backend
vault kv put dev/infra/terraform/backend \
  bucket=company-terraform-state-dev \
  key=infrastructure/dev/terraform.tfstate \
  region=us-east-1 \
  dynamodb_table=terraform-locks-dev
```

#### **4. External Service Integrations**

```bash
# Stripe
vault kv put dev/external-services/stripe \
  publishable_key='pk_test_...' \
  secret_key='sk_test_...' \
  webhook_secret='whsec_...' \
  api_version='2023-10-16'

# SendGrid
vault kv put dev/external-services/sendgrid \
  api_key='SG.xxx' \
  from_email='noreply@company.com' \
  from_name='Company Name' \
  template_id_welcome='d-xxx'

# Slack
vault kv put dev/external-services/slack \
  webhook_url='https://hooks.slack.com/services/...' \
  bot_token='xoxb-...' \
  channel_alerts='#dev-alerts'

# Datadog
vault kv put dev/external-services/datadog \
  api_key='...' \
  app_key='...' \
  site='datadoghq.com' \
  service_name='my-api'
```

#### **5. n8n Workflows**

```bash
# n8n service config
vault kv put dev/services/n8n/config \
  port=5678 \
  protocol=https \
  host=n8n-dev.company.com \
  webhook_url=https://n8n-dev.company.com \
  webhook_tunnel_url=https://n8n-dev.company.com \
  basic_auth_active=true \
  basic_auth_user=admin \
  timezone='America/New_York' \
  executions_data_max_age=168

# n8n database
vault kv put dev/services/n8n/database \
  type=postgresdb \
  host=postgres-dev.company.com \
  port=5432 \
  database=n8n_dev \
  user=n8n_dev \
  password='n8n_dev_password' \
  schema=public

# n8n encryption and secrets
vault kv put dev/services/n8n/secrets \
  encryption_key='your-32-char-encryption-key' \
  basic_auth_password='admin_password'

# n8n external credentials
vault kv put dev/services/n8n/integrations \
  slack_oauth_token='xoxb-...' \
  github_access_token='ghp_...' \
  aws_access_key='AKIA...' \
  aws_secret_key='...'
```

---

### **Advanced Operations**

#### **Copy Config Between Environments**

```bash
# Copy from draft to dev
vault kv get -format=json draft/services/my-api/config | \
  jq '.data.data' | \
  vault kv put dev/services/my-api/config -

# Promote dev to staging (requires permissions)
vault kv get -format=json dev/services/my-api/config | \
  jq '.data.data' | \
  vault kv put staging/services/my-api/config -
```

#### **Bulk Operations with JSON**

```bash
# Create config.json
cat > config.json <<EOF
{
  "port": 8080,
  "host": "0.0.0.0",
  "log_level": "info",
  "database": {
    "host": "postgres.company.com",
    "port": 5432
  },
  "features": {
    "enable_caching": true,
    "enable_metrics": true
  }
}
EOF

# Upload JSON
vault kv put dev/services/my-api/config @config.json

# Download as JSON
vault kv get -format=json dev/services/my-api/config | jq '.data.data' > downloaded-config.json
```

#### **Update Specific Fields (Patch)**

```bash
# Only update specific fields without replacing everything
vault kv patch dev/services/my-api/config \
  log_level=debug \
  enable_metrics=false
```

#### **View Secret History**

```bash
# List all versions
vault kv metadata get dev/services/my-api/config

# Get specific version
vault kv get -version=2 dev/services/my-api/config

# Restore old version
vault kv rollback -version=2 dev/services/my-api/config
```

#### **Search for Secrets**

```bash
# List all services in dev
vault kv list dev/services/

# List all configs for a specific service
vault kv list dev/services/my-api/

# Find all database credentials in dev
vault kv list dev/databases/

# List everything in an environment
vault kv list dev/
```

---

### **Helper Scripts**

#### **Script 1: Quick Add Config**

```bash
#!/bin/bash
# add-config.sh

ENV=$1
CATEGORY=$2
NAME=$3
shift 3

if [ -z "$ENV" ] || [ -z "$CATEGORY" ] || [ -z "$NAME" ]; then
  echo "Usage: ./add-config.sh <env> <category> <name> key=value key2=value2 ..."
  echo "Example: ./add-config.sh dev services my-api port=8080 host=localhost"
  exit 1
fi

vault kv put ${ENV}/${CATEGORY}/${NAME}/config "$@"
```

Usage:

```bash
chmod +x add-config.sh
./add-config.sh dev services my-api port=8080 log_level=debug
```

#### **Script 2: Copy Between Environments**

```bash
#!/bin/bash
# copy-config.sh

SOURCE_ENV=$1
TARGET_ENV=$2
PATH_SUFFIX=$3

if [ -z "$SOURCE_ENV" ] || [ -z "$TARGET_ENV" ] || [ -z "$PATH_SUFFIX" ]; then
  echo "Usage: ./copy-config.sh <source-env> <target-env> <path>"
  echo "Example: ./copy-config.sh dev staging services/my-api/config"
  exit 1
fi

echo "Copying ${SOURCE_ENV}/${PATH_SUFFIX} -> ${TARGET_ENV}/${PATH_SUFFIX}"

vault kv get -format=json ${SOURCE_ENV}/${PATH_SUFFIX} | \
  jq '.data.data' | \
  vault kv put ${TARGET_ENV}/${PATH_SUFFIX} -

echo "✅ Copied successfully"
```

Usage:

```bash
chmod +x copy-config.sh
./copy-config.sh draft dev services/n8n/config
./copy-config.sh dev staging services/my-api/config
```

#### **Script 3: Environment Comparison**

```bash
#!/bin/bash
# compare-envs.sh

ENV1=$1
ENV2=$2
SERVICE_PATH=$3

if [ -z "$ENV1" ] || [ -z "$ENV2" ] || [ -z "$SERVICE_PATH" ]; then
  echo "Usage: ./compare-envs.sh <env1> <env2> <service-path>"
  echo "Example: ./compare-envs.sh dev staging services/my-api/config"
  exit 1
fi

echo "Comparing ${ENV1}/${SERVICE_PATH} vs ${ENV2}/${SERVICE_PATH}"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

diff -y --width=150 \
  <(vault kv get -format=json ${ENV1}/${SERVICE_PATH} | jq -S '.data.data') \
  <(vault kv get -format=json ${ENV2}/${SERVICE_PATH} | jq -S '.data.data')
```

Usage:

```bash
chmod +x compare-envs.sh
./compare-envs.sh dev staging services/my-api/config
```

---

### **Integration with Your Application**

#### **Environment Variables from Vault**

```bash
# Export Vault secrets as environment variables
export $(vault kv get -format=json dev/services/my-api/config | jq -r '.data.data | to_entries[] | "\(.key)=\(.value)"')

# Or create .env file
vault kv get -format=json dev/services/my-api/config | \
  jq -r '.data.data | to_entries[] | "\(.key)=\(.value)"' > .env
```

#### **Docker Compose Integration**

```yaml
# docker-compose.yml
services:
  my-api:
    image: my-api:latest
    env_file:
      - .env.vault
    command: sh -c "
      export $(vault kv get -format=json dev/services/my-api/config | jq -r '.data.data | to_entries[] | \"\(.key)=\(.value)\"') &&
      npm start
      "
```

#### **Terraform Integration**

```hcl
# Read from Vault
data "vault_kv_secret_v2" "aws_creds" {
  mount = "dev"
  name  = "infra/aws/credentials"
}

provider "aws" {
  access_key = data.vault_kv_secret_v2.aws_creds.data["access_key"]
  secret_key = data.vault_kv_secret_v2.aws_creds.data["secret_key"]
  region     = data.vault_kv_secret_v2.aws_creds.data["region"]
}
```

---

### **Best Practices**

✅ **DO:**

- Start in `draft/` for local testing
- Use descriptive names for services and configs
- Keep secrets in `secrets` or `credentials` sub-paths
- Document your configs with metadata
- Use versioning to track changes
- Copy configs between environments to maintain consistency
- Use `kv patch` for small updates instead of replacing everything

❌ **DON'T:**

- Put production secrets in dev/draft
- Share your Vault token
- Commit secrets to git
- Use generic names like "config" or "creds"
- Mix different services' configs in one path
- Delete secrets without backup

---

### **Quick Reference**

```bash
# Login
vault login -method=userpass username=yourname

# Add secret
vault kv put ENV/CATEGORY/NAME/TYPE key=value

# Read secret
vault kv get ENV/CATEGORY/NAME/TYPE

# Read specific field
vault kv get -field=key ENV/CATEGORY/NAME/TYPE

# Update specific fields
vault kv patch ENV/CATEGORY/NAME/TYPE key=newvalue

# List secrets
vault kv list ENV/CATEGORY/

# Delete secret
vault kv delete ENV/CATEGORY/NAME/TYPE

# View versions
vault kv metadata get ENV/CATEGORY/NAME/TYPE

# Get specific version
vault kv get -version=2 ENV/CATEGORY/NAME/TYPE
```

---

### **Getting Help**

```bash
# Vault help
vault --help
vault kv --help

# Check your permissions
vault token lookup

# Check your environment access
vault kv list draft/
vault kv list dev/
vault kv list staging/
vault kv list prod/
```

---

### **Troubleshooting**

**"Permission denied"**

```bash
# Check your policies
vault token lookup

# Request access from DevOps team
```

**"Path not found"**

```bash
# List available paths
vault kv list ENV/

# Verify environment name (draft, dev, staging, prod)
```

**"Connection refused"**

```bash
# Check Vault address
echo $VAULT_ADDR

# Test connection
curl $VAULT_ADDR/v1/sys/health
```

---

This environment-first structure makes it much clearer which configs belong to which environment, and developers can easily promote configs from `draft` → `dev` → `staging` → `prod` as they test and validate their changes!