# DIGRC Workflow Service

A self-contained n8n automation service with PostgreSQL database, deployable as a service.

## Repository Structure

```
n8n-service/
├── docker-compose.yml
├── Dockerfile.n8n
├── .env.example
├── .gitignore
├── README.md
├── workflows/
│   ├── README.md
│   └── *.json                    # Your n8n workflow files
├── database/
│   ├── init/
│   │   └── 01-init.sql          # Database initialization scripts
│   └── backups/                 # Database backup location
├── config/
│   ├── n8n/
│   │   └── settings.json        # n8n configuration
│   └── nginx/
│       └── nginx.conf           # Optional: reverse proxy config
├── scripts/
│   ├── deploy.sh
│   ├── backup.sh
│   ├── restore.sh
│   └── import-workflows.sh
└── kubernetes/                   # If using K8s
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    └── secrets.yaml
```

## Quick Start

### 1. Clone and Setup

```bash
git clone <your-repo>
cd digrc-workflow-service
cp .env.example .env
# Edit .env with your configurations
```

### 2. Environment Variables (.env)

```env
# n8n Configuration
N8N_HOST=n8n.yourdomain.com
N8N_PORT=5678
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.yourdomain.com/

# Database
POSTGRES_USER=n8n_user
POSTGRES_PASSWORD=change_this_password
POSTGRES_DB=n8n_db
DB_TYPE=postgresdb
DB_POSTGRES_HOST=postgres
DB_POSTGRES_PORT=5432

# Security
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=change_this_password
N8N_ENCRYPTION_KEY=your_random_encryption_key_here

# Optional: SMTP for notifications
N8N_EMAIL_MODE=smtp
N8N_SMTP_HOST=smtp.gmail.com
N8N_SMTP_PORT=587
N8N_SMTP_USER=your-email@gmail.com
N8N_SMTP_PASS=your-app-password
```

### 3. Docker Compose Deployment

```bash
# Start the service
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the service
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

### 4. Access n8n

Navigate to `http://localhost:5678` (or your configured domain)

## File Templates

### docker-compose.yml

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: n8n-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/init:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - n8n-network

  n8n:
    build:
      context: .
      dockerfile: Dockerfile.n8n
    container_name: n8n-service
    restart: unless-stopped
    ports:
      - "${N8N_PORT:-5678}:5678"
    environment:
      - DB_TYPE=${DB_TYPE}
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=${POSTGRES_DB}
      - DB_POSTGRESDB_USER=${POSTGRES_USER}
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
      - N8N_HOST=${N8N_HOST}
      - N8N_PORT=${N8N_PORT}
      - N8N_PROTOCOL=${N8N_PROTOCOL}
      - WEBHOOK_URL=${WEBHOOK_URL}
      - N8N_BASIC_AUTH_ACTIVE=${N8N_BASIC_AUTH_ACTIVE}
      - N8N_BASIC_AUTH_USER=${N8N_BASIC_AUTH_USER}
      - N8N_BASIC_AUTH_PASSWORD=${N8N_BASIC_AUTH_PASSWORD}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - EXECUTIONS_DATA_PRUNE=true
      - EXECUTIONS_DATA_MAX_AGE=336
    volumes:
      - n8n_data:/home/node/.n8n
      - ./workflows:/workflows
      - ./config/n8n:/config
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - n8n-network
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:5678/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  postgres_data:
    driver: local
  n8n_data:
    driver: local

networks:
  n8n-network:
    driver: bridge
```

### Dockerfile.n8n

```dockerfile
FROM n8nio/n8n:latest

USER root

# Install additional tools if needed
RUN apk add --no-cache \
    postgresql-client \
    curl \
    bash

# Copy custom scripts
COPY scripts/import-workflows.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/import-workflows.sh

USER node

WORKDIR /home/node

# Optional: Pre-install additional n8n nodes
# RUN npm install -g n8n-nodes-custom-package

EXPOSE 5678

CMD ["n8n"]
```

### scripts/import-workflows.sh

```bash
#!/bin/bash

# Import all workflow JSON files from /workflows directory
WORKFLOWS_DIR="/workflows"
N8N_API="http://localhost:5678/api/v1"

if [ -d "$WORKFLOWS_DIR" ]; then
    for workflow in "$WORKFLOWS_DIR"/*.json; do
        if [ -f "$workflow" ]; then
            echo "Importing workflow: $workflow"
            curl -X POST "$N8N_API/workflows" \
                -H "Content-Type: application/json" \
                -u "${N8N_BASIC_AUTH_USER}:${N8N_BASIC_AUTH_PASSWORD}" \
                -d @"$workflow"
        fi
    done
fi
```

### scripts/backup.sh

```bash
#!/bin/bash

BACKUP_DIR="./database/backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/n8n_backup_$TIMESTAMP.sql"

mkdir -p "$BACKUP_DIR"

docker-compose exec -T postgres pg_dump \
    -U ${POSTGRES_USER} \
    ${POSTGRES_DB} > "$BACKUP_FILE"

echo "Backup created: $BACKUP_FILE"

# Keep only last 7 backups
ls -t "$BACKUP_DIR"/n8n_backup_*.sql | tail -n +8 | xargs -r rm
```

### .gitignore

```
# Environment variables
.env
.env.local

# Database backups
database/backups/*.sql

# Docker volumes
postgres_data/
n8n_data/

# Logs
*.log
logs/

# OS files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
```

## Kubernetes Deployment (Optional)

### kubernetes/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: n8n
  template:
    metadata:
      labels:
        app: n8n
    spec:
      containers:
      - name: n8n
        image: your-registry/n8n-service:latest
        ports:
        - containerPort: 5678
        env:
        - name: DB_TYPE
          value: "postgresdb"
        - name: DB_POSTGRESDB_HOST
          value: "postgres-service"
        envFrom:
        - secretRef:
            name: n8n-secrets
        - configMapRef:
            name: n8n-config
        volumeMounts:
        - name: n8n-data
          mountPath: /home/node/.n8n
      volumes:
      - name: n8n-data
        persistentVolumeClaim:
          claimName: n8n-pvc
```

## Integration with Main Application

### Option 1: Docker Compose Integration

Add to your main `docker-compose.yml`:

```yaml
services:
  # ... your existing services ...
  
  n8n-service:
    extends:
      file: ./n8n-service/docker-compose.yml
      service: n8n
    networks:
      - your-main-network
      - n8n-network
```

### Option 2: Standalone Service

Deploy separately and connect via:
- Webhooks
- REST API calls
- Message queue (RabbitMQ, Kafka)

### API Integration Example

```javascript
// Call n8n webhook from your application
const triggerWorkflow = async (data) => {
  const response = await fetch('https://n8n.yourdomain.com/webhook/your-workflow-id', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(data)
  });
  return response.json();
};
```

## Workflow Management

### Export Workflows

```bash
# From n8n UI: Settings → Export
# Or via CLI inside container:
docker-compose exec n8n n8n export:workflow --all --output=/workflows
```

### Import Workflows

```bash
# Place JSON files in ./workflows/
# They will be available for import via UI
# Or run the import script:
docker-compose exec n8n /usr/local/bin/import-workflows.sh
```

## Monitoring & Maintenance

### Health Checks

```bash
# Check service status
curl http://localhost:5678/healthz

# View logs
docker-compose logs -f n8n

# Database health
docker-compose exec postgres pg_isready
```

### Database Backup Schedule

Add to crontab:
```cron
0 2 * * * cd /path/to/n8n-service && ./scripts/backup.sh
```

## Security Considerations

1. **Change default passwords** in `.env`
2. **Use HTTPS** in production (configure reverse proxy)
3. **Restrict network access** using firewall rules
4. **Regular backups** of database and workflows
5. **Keep n8n updated** regularly
6. **Use secrets management** for sensitive data in production

## Troubleshooting

### Database connection issues
```bash
docker-compose logs postgres
docker-compose exec postgres psql -U n8n_user -d n8n_db -c "\dt"
```

### Reset n8n
```bash
docker-compose down -v
docker-compose up -d
```

### View n8n logs
```bash
docker-compose exec n8n tail -f /home/node/.n8n/logs/n8n.log
```

## License

[Your License]

## Support

[Your support information]
```