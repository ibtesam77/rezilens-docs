# DIGRC Workflow Service v2



## Architecture Overview

### High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Frontend (Vue.js)                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                  │
│  │ CSV Import   │  │ Data Export  │  │ Report Gen   │                  │
│  │   Module     │  │   Module     │  │   Module     │                  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                  │
└─────────┼──────────────────┼──────────────────┼──────────────────────────┘
          │                  │                  │
          │ HTTP/WebSocket   │                  │
          └──────────────────┴──────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      Backend API Service                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  • Workflow Orchestration                                      │    │
│  │  • Job Management                                              │    │
│  │  • Authentication & Authorization                              │    │
│  │  • Rate Limiting                                               │    │
│  └────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────┬───────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                                    │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                    Ingress Controller                           │   │
│  │              (NGINX / Traefik / Istio)                         │   │
│  └───────────────────────────┬────────────────────────────────────┘   │
│                              │                                          │
│  ┌───────────────────────────▼────────────────────────────────────┐   │
│  │              n8n Webhook Service (Stateless)                    │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                     │   │
│  │  │ Webhook  │  │ Webhook  │  │ Webhook  │  (Auto-scaled)      │   │
│  │  │  Pod 1   │  │  Pod 2   │  │  Pod N   │                     │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘                     │   │
│  └───────┼─────────────┼─────────────┼───────────────────────────┘   │
│          │             │             │                                 │
│          └─────────────┴─────────────┘                                 │
│                        │                                                │
│  ┌────────────────────▼────────────────────────────────────────────┐  │
│  │                   Redis Queue Layer                             │  │
│  │  ┌──────────────────────────────────────────────────────────┐  │  │
│  │  │  Queue: workflow-light   (small jobs, <1GB memory)       │  │  │
│  │  │  Queue: workflow-medium  (medium jobs, 1-4GB memory)     │  │  │
│  │  │  Queue: workflow-heavy   (large jobs, 4-8GB memory)      │  │  │
│  │  │  Queue: workflow-xlarge  (huge jobs, 8GB+ memory)        │  │  │
│  │  └──────────────────────────────────────────────────────────┘  │  │
│  └────────────────────┬────────────────────────────────────────────┘  │
│                       │                                                 │
│  ┌────────────────────▼────────────────────────────────────────────┐  │
│  │              Worker Pools (Multiple Deployments)                │  │
│  │                                                                  │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │  Light Workers (CPU: 250m, Mem: 512Mi)                  │  │  │
│  │  │  ┌────────┐ ┌────────┐ ┌────────┐                      │  │  │
│  │  │  │Worker 1│ │Worker 2│ │Worker N│  (3-20 replicas)     │  │  │
│  │  │  └────────┘ └────────┘ └────────┘                      │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  │                                                                  │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │  Medium Workers (CPU: 1000m, Mem: 2Gi)                  │  │  │
│  │  │  ┌────────┐ ┌────────┐ ┌────────┐                      │  │  │
│  │  │  │Worker 1│ │Worker 2│ │Worker N│  (2-15 replicas)     │  │  │
│  │  │  └────────┘ └────────┘ └────────┘                      │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  │                                                                  │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │  Heavy Workers (CPU: 2000m, Mem: 4Gi)                   │  │  │
│  │  │  ┌────────┐ ┌────────┐ ┌────────┐                      │  │  │
│  │  │  │Worker 1│ │Worker 2│ │Worker N│  (1-10 replicas)     │  │  │
│  │  │  └────────┘ └────────┘ └────────┘                      │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  │                                                                  │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │  XLarge Workers (CPU: 4000m, Mem: 8Gi)                  │  │  │
│  │  │  ┌────────┐ ┌────────┐                                 │  │  │
│  │  │  │Worker 1│ │Worker 2│  (1-5 replicas)                 │  │  │
│  │  │  └────────┘ └────────┘                                 │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                          │
└─────────────────────────────────────┬───────────────────────────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          │                           │                           │
          ▼                           ▼                           ▼
┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
│   PostgreSQL     │      │  Object Storage  │      │   Redis Cache    │
│  (Metadata DB)   │      │  (S3/MinIO)      │      │  & Queue         │
│                  │      │  • CSV Files     │      │                  │
│  • Workflow Defs │      │  • Exports       │      │  • Job Queues    │
│  • Execution Log │      │  • Reports       │      │  • Session Data  │
│  • User Data     │      │  • Temp Files    │      │                  │
└──────────────────┘      └──────────────────┘      └──────────────────┘
```

---

## Understanding n8n Queue Mode

### What is Queue Mode?

Queue mode is n8n's **distributed execution architecture** that separates:

1. **Webhook/Main Process**: Receives HTTP requests and adds jobs to queue
2. **Worker Processes**: Pull jobs from queue and execute workflows

### Why Queue Mode is Essential

**Without Queue Mode (Regular Mode):**

```
Request → n8n Pod → Execute Workflow → Return Response
                    (blocked until complete)
```

❌ Single point of failure ❌ Can't scale horizontally ❌ Long-running workflows block pod ❌ Memory exhaustion on large jobs

**With Queue Mode:**

```
Request → Webhook Pod → Add to Queue → Return Job ID
                            ↓
                      Worker Pool → Execute Workflow
                      (distributed, scalable)
```

✅ Horizontal scaling ✅ Job distribution across workers ✅ Fault tolerance (job retry) ✅ Resource isolation ✅ Priority queues

### Queue Mode Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Request Flow                                  │
└─────────────────────────────────────────────────────────────────┘

1. User triggers workflow from frontend
   │
   ▼
2. Request hits Backend API
   │
   ▼
3. Backend calls n8n webhook
   │
   ▼
4. n8n Webhook Pod receives request
   │
   ├─ Validates request
   ├─ Creates job record in PostgreSQL
   ├─ Adds job to Redis queue
   └─ Returns job ID immediately
   │
   ▼
5. Redis Queue holds job
   │
   ├─ Queue: workflow-light
   ├─ Queue: workflow-medium
   ├─ Queue: workflow-heavy
   └─ Queue: workflow-xlarge
   │
   ▼
6. Worker Pod pulls job from appropriate queue
   │
   ├─ Checks resource requirements
   ├─ Loads workflow definition
   ├─ Executes workflow steps
   ├─ Processes data (CSV, transformations, etc.)
   └─ Updates execution status
   │
   ▼
7. Worker completes job
   │
   ├─ Saves results to PostgreSQL
   ├─ Uploads files to Object Storage
   ├─ Removes job from queue
   └─ Notifies backend (webhook callback)
   │
   ▼
8. Backend notifies frontend
   │
   └─ WebSocket push or polling
```

---

## Infrastructure Setup

### Prerequisites

```bash
# Tools needed
- kubectl (v1.24+)
- helm (v3.10+)
- k9s (optional, for monitoring)
- docker
- git
```

### Step 1: Prepare Kubernetes Cluster

### Step 2: Install Dependencies

#### 2.1 Install Redis (Queue Backend)


#### 2.2 Install PostgreSQL (Metadata Store)


#### 2.3 Install MinIO (Object Storage)


---

## Multi-Workflow Strategy

### Workflow Classification

```
┌────────────────────────────────────────────────────────────────┐
│                    Workflow Categories                          │
└────────────────────────────────────────────────────────────────┘

Category      | Memory  | CPU    | Use Cases                | Queue
─────────────┼─────────┼────────┼──────────────────────────┼─────────────
LIGHT        | <512MB  | <500m  | • Simple validations     | workflow-light
             |         |        | • Email notifications    |
             |         |        | • Quick API calls        |
             |         |        | • Data validation        |
─────────────┼─────────┼────────┼──────────────────────────┼─────────────
MEDIUM       | 512MB-  | 500m-  | • CSV import (<10MB)     | workflow-medium
             | 2GB     | 1000m  | • Report generation      |
             |         |        | • Data transformations   |
             |         |        | • Multi-step workflows   |
─────────────┼─────────┼────────┼──────────────────────────┼─────────────
HEAVY        | 2GB-4GB | 1000m- | • CSV import (10-100MB)  | workflow-heavy
             |         | 2000m  | • Complex ETL            |
             |         |        | • Image processing       |
             |         |        | • Batch operations       |
─────────────┼─────────┼────────┼──────────────────────────┼─────────────
XLARGE       | 4GB-8GB | 2000m- | • CSV import (100MB+)    | workflow-xlarge
             |         | 4000m  | • Large exports          |
             |         |        | • Data aggregations      |
             |         |        | • ML preprocessing       |
─────────────┴─────────┴────────┴──────────────────────────┴─────────────
```

### Queue Strategy

```
┌─────────────────────────────────────────────────────────────────┐
│              Queue Distribution Strategy                         │
└─────────────────────────────────────────────────────────────────┘

Frontend Request
      │
      ▼
Backend API (Workflow Router)
      │
      ├─ Analyze request parameters:
      │  • File size
      │  • Row count
      │  • Operation type
      │  • User tier
      │
      ▼
Decision Logic:
      │
      ├─ if (fileSize < 10MB && rowCount < 50k)
      │    → workflow-light queue
      │
      ├─ else if (fileSize < 100MB && rowCount < 500k)
      │    → workflow-medium queue
      │
      ├─ else if (fileSize < 500MB && rowCount < 2M)
      │    → workflow-heavy queue
      │
      └─ else
           → workflow-xlarge queue
```

---

## Implementation Guide

### Phase 1: Deploy n8n Webhook Service

Create the webhook deployment that receives and queues jobs:

```yaml
# n8n-webhook-deployment.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: n8n-webhook-config
  namespace: n8n-workflows
data:
  N8N_PROTOCOL: "https"
  N8N_HOST: "n8n.yourdomain.com"
  WEBHOOK_URL: "https://n8n.yourdomain.com/"
  N8N_METRICS: "true"
  N8N_LOG_LEVEL: "info"
  N8N_PAYLOAD_SIZE_MAX: "256"
  EXECUTIONS_MODE: "queue"
  EXECUTIONS_PROCESS: "main"
  
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-webhook
  namespace: n8n-workflows
  labels:
    app: n8n
    component: webhook
spec:
  replicas: 2
  selector:
    matchLabels:
      app: n8n
      component: webhook
  template:
    metadata:
      labels:
        app: n8n
        component: webhook
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "5678"
        prometheus.io/path: "/metrics"
    spec:
      containers:
      - name: n8n
        image: n8nio/n8n:1.19.4  # Use specific version
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 5678
          name: http
          protocol: TCP
        
        envFrom:
        - configMapRef:
            name: n8n-webhook-config
        
        env:
        # Database Configuration
        - name: DB_TYPE
          value: "postgresdb"
        - name: DB_POSTGRESDB_HOST
          value: "postgresql"
        - name: DB_POSTGRESDB_PORT
          value: "5432"
        - name: DB_POSTGRESDB_DATABASE
          value: "n8n"
        - name: DB_POSTGRESDB_USER
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-user
        - name: DB_POSTGRESDB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-password
        - name: DB_POSTGRESDB_POOL_SIZE
          value: "10"
        
        # Redis Queue Configuration
        - name: QUEUE_BULL_REDIS_HOST
          value: "redis-master"
        - name: QUEUE_BULL_REDIS_PORT
          value: "6379"
        - name: QUEUE_BULL_REDIS_DB
          value: "0"
        - name: QUEUE_BULL_REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: redis-password
        
        # Encryption
        - name: N8N_ENCRYPTION_KEY
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: encryption-key
        
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        
        livenessProbe:
          httpGet:
            path: /healthz
            port: 5678
          initialDelaySeconds: 30
          periodSeconds: 15
          timeoutSeconds: 5
          failureThreshold: 3
        
        readinessProbe:
          httpGet:
            path: /healthz
            port: 5678
          initialDelaySeconds: 10
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3

---
apiVersion: v1
kind: Service
metadata:
  name: n8n-webhook
  namespace: n8n-workflows
  labels:
    app: n8n
    component: webhook
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 5678
    protocol: TCP
    name: http
  selector:
    app: n8n
    component: webhook

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: n8n-webhook-hpa
  namespace: n8n-workflows
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: n8n-webhook
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Pods
        value: 1
        periodSeconds: 120
```

**Deploy webhook service:**

```bash
# Apply configuration
kubectl apply -f n8n-webhook-deployment.yaml

# Verify deployment
kubectl get pods -l component=webhook
kubectl logs -l component=webhook --tail=50

# Test webhook endpoint
kubectl port-forward svc/n8n-webhook 5678:80
curl http://localhost:5678/healthz
```

---

### Phase 2: Deploy Worker Pools

Create separate worker deployments for different workload sizes:

#### 2.1 Light Workers

```yaml
# workers-light-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-worker-light
  namespace: n8n-workflows
  labels:
    app: n8n
    component: worker
    tier: light
spec:
  replicas: 5
  selector:
    matchLabels:
      app: n8n
      component: worker
      tier: light
  template:
    metadata:
      labels:
        app: n8n
        component: worker
        tier: light
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "5678"
    spec:
      containers:
      - name: n8n-worker
        image: n8nio/n8n:1.19.4
        
        env:
        # Worker Mode
        - name: EXECUTIONS_MODE
          value: "queue"
        - name: EXECUTIONS_PROCESS
          value: "worker"
        
        # Queue Selection - LIGHT ONLY
        - name: QUEUE_BULL_QUEUE_NAME
          value: "workflow-light"
        
        # Worker Concurrency
        - name: QUEUE_WORKER_CONCURRENCY
          value: "10"  # Handle 10 jobs concurrently
        
        # Timeouts
        - name: EXECUTIONS_TIMEOUT
          value: "300"  # 5 minutes
        - name: EXECUTIONS_TIMEOUT_MAX
          value: "600"  # 10 minutes max
        
        # Database
        - name: DB_TYPE
          value: "postgresdb"
        - name: DB_POSTGRESDB_HOST
          value: "postgresql"
        - name: DB_POSTGRESDB_DATABASE
          value: "n8n"
        - name: DB_POSTGRESDB_USER
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-user
        - name: DB_POSTGRESDB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-password
        
        # Redis
        - name: QUEUE_BULL_REDIS_HOST
          value: "redis-master"
        - name: QUEUE_BULL_REDIS_PORT
          value: "6379"
        - name: QUEUE_BULL_REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: redis-password
        
        # Memory
        - name: NODE_OPTIONS
          value: "--max-old-space-size=384"  # 384MB heap
        
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        
        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - "pgrep -f 'n8n worker' || exit 1"
          initialDelaySeconds: 30
          periodSeconds: 30
          timeoutSeconds: 5
          failureThreshold: 3

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: n8n-worker-light-hpa
  namespace: n8n-workflows
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: n8n-worker-light
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 75
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

#### 2.2 Medium Workers

```yaml
# workers-medium-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-worker-medium
  namespace: n8n-workflows
  labels:
    app: n8n
    component: worker
    tier: medium
spec:
  replicas: 3
  selector:
    matchLabels:
      app: n8n
      component: worker
      tier: medium
  template:
    metadata:
      labels:
        app: n8n
        component: worker
        tier: medium
    spec:
      containers:
      - name: n8n-worker
        image: n8nio/n8n:1.19.4
        
        env:
        - name: EXECUTIONS_MODE
          value: "queue"
        - name: EXECUTIONS_PROCESS
          value: "worker"
        
        # Queue Selection - MEDIUM ONLY
        - name: QUEUE_BULL_QUEUE_NAME
          value: "workflow-medium"
        
        - name: QUEUE_WORKER_CONCURRENCY
          value: "5"
        
        - name: EXECUTIONS_TIMEOUT
          value: "1800"  # 30 minutes
        - name: EXECUTIONS_TIMEOUT_MAX
          value: "3600"  # 1 hour
        
        # Database
        - name: DB_TYPE
          value: "postgresdb"
        - name: DB_POSTGRESDB_HOST
          value: "postgresql"
        - name: DB_POSTGRESDB_DATABASE
          value: "n8n"
        - name: DB_POSTGRESDB_USER
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-user
        - name: DB_POSTGRESDB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-password
        
        # Redis
        - name: QUEUE_BULL_REDIS_HOST
          value: "redis-master"
        - name: QUEUE_BULL_REDIS_PORT
          value: "6379"
        - name: QUEUE_BULL_REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: redis-password
        
        - name: NODE_OPTIONS
          value: "--max-old-space-size=1536"  # 1.5GB heap
        
        resources:
          requests:
            memory: "2Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
        
        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - "pgrep -f 'n8n worker' || exit 1"
          initialDelaySeconds: 30
          periodSeconds: 30

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: n8n-worker-medium-hpa
  namespace: n8n-workflows
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: n8n-worker-medium
  minReplicas: 2
  maxReplicas: 15
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 75
```

#### 2.3 Heavy Workers

```yaml
# workers-heavy-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-worker-heavy
  namespace: n8n-workflows
  labels:
    app: n8n
    component: worker
    tier: heavy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: n8n
      component: worker
      tier: heavy
  template:
    metadata:
      labels:
        app: n8n
        component: worker
        tier: heavy
    spec:
      containers:
      - name: n8n-worker
        image: n8nio/n8n:1.19.4
        
        env:
        - name: EXECUTIONS_MODE
          value: "queue"
        - name: EXECUTIONS_PROCESS
          value: "worker"
        
        # Queue Selection - HEAVY ONLY
        - name: QUEUE_BULL_QUEUE_NAME
          value: "workflow-heavy"
        
        - name: QUEUE_WORKER_CONCURRENCY
          value: "3"
        
        - name: EXECUTIONS_TIMEOUT
          value: "3600"  # 1 hour
        - name: EXECUTIONS_TIMEOUT_MAX
          value: "7200"  # 2 hours
        
        # Database
        - name: DB_TYPE
          value: "postgresdb"
        - name: DB_POSTGRESDB_HOST
          value: "postgresql"
        - name: DB_POSTGRESDB_DATABASE
          value: "n8n"
        - name: DB_POSTGRESDB_USER
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-user
        - name: DB_POSTGRESDB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-password
        
        # Redis
        - name: QUEUE_BULL_REDIS_HOST
          value: "redis-master"
        - name: QUEUE_BULL_REDIS_PORT
          value: "6379"
        - name: QUEUE_BULL_REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: redis-password
        
        - name: NODE_OPTIONS
          value: "--max-old-space-size=3072"  # 3GB heap
        
        resources:
          requests:
            memory: "4Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        
        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - "pgrep -f 'n8n worker' || exit 1"
          initialDelaySeconds: 30
          periodSeconds: 30

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: n8n-worker-heavy-hpa
  namespace: n8n-workflows
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: n8n-worker-heavy
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 75
```

#### 2.4 XLarge Workers

```yaml
# workers-xlarge-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-worker-xlarge
  namespace: n8n-workflows
  labels:
    app: n8n
    component: worker
    tier: xlarge
spec:
  replicas: 1
  selector:
    matchLabels:
      app: n8n
      component: worker
      tier: xlarge
  template:
    metadata:
      labels:
        app: n8n
        component: worker
        tier: xlarge
    spec:
      containers:
      - name: n8n-worker
        image: n8nio/n8n:1.19.4
        
        env:
        - name: EXECUTIONS_MODE
          value: "queue"
        - name: EXECUTIONS_PROCESS
          value: "worker"
        
        # Queue Selection - XLARGE ONLY
        - name: QUEUE_BULL_QUEUE_NAME
          value: "workflow-xlarge"
        
        - name: QUEUE_WORKER_CONCURRENCY
          value: "2"
        
        - name: EXECUTIONS_TIMEOUT
          value: "7200"  # 2 hours
        - name: EXECUTIONS_TIMEOUT_MAX
          value: "14400"  # 4 hours
        
        # Database
        - name: DB_TYPE
          value: "postgresdb"
        - name: DB_POSTGRESDB_HOST
          value: "postgresql"
        - name: DB_POSTGRESDB_DATABASE
          value: "n8n"
        - name: DB_POSTGRESDB_USER
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-user
        - name: DB_POSTGRESDB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: db-password
        
        # Redis
        - name: QUEUE_BULL_REDIS_HOST
          value: "redis-master"
        - name: QUEUE_BULL_REDIS_PORT
          value: "6379"
        - name: QUEUE_BULL_REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: n8n-secrets
              key: redis-password
        
        - name: NODE_OPTIONS
          value: "--max-old-space-size=6144"  # 6GB heap
        
        resources:
          requests:
            memory: "8Gi"
            cpu: "2000m"
          limits:
            memory: "8Gi"
            cpu: "4000m"
        
        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - "pgrep -f 'n8n worker' || exit 1"
          initialDelaySeconds: 30
          periodSeconds: 30

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: n8n-worker-xlarge-hpa
  namespace: n8n-workflows
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: n8n-worker-xlarge
  minReplicas: 1
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 75
```

**Deploy all workers:**

```bash
# Deploy all worker tiers
kubectl apply -f workers-light-deployment.yaml
kubectl apply -f workers-medium-deployment.yaml
kubectl apply -f workers-heavy-deployment.yaml
kubectl apply -f workers-xlarge-deployment.yaml

# Verify all workers
kubectl get pods -l component=worker
kubectl get hpa

# Check worker logs
kubectl logs -l tier=light --tail=20
kubectl logs -l tier=medium --tail=20
```

---

### Phase 3: Setup Ingress

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: n8n-ingress
  namespace: n8n-workflows
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "256m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
spec:
  tls:
  - hosts:
    - n8n.yourdomain.com
    secretName: n8n-tls
  rules:
  - host: n8n.yourdomain.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: n8n-webhook
            port:
              number: 80
```

```bash
kubectl apply -f ingress.yaml
```

---

## Frontend Integration

### Backend API Service

Create a backend service that routes workflows to appropriate queues:

```javascript
// backend/services/workflowService.js
const axios = require('axios');
const { v4: uuidv4 } = require('uuid');

class WorkflowService {
  constructor() {
    this.n8nWebhookUrl = process.env.N8N_WEBHOOK_URL;
    this.n8nApiKey = process.env.N8N_API_KEY;
  }

  /**
   * Determine which queue to use based on job requirements
   */
  determineQueue(jobParams) {
    const { fileSize, rowCount, operationType } = jobParams;

    // Convert to bytes if needed
    const fileSizeBytes = typeof fileSize === 'string' 
      ? this.parseFileSize(fileSize) 
      : fileSize;

    // Decision logic
    if (fileSizeBytes < 10 * 1024 * 1024 && rowCount < 50000) {
      return 'workflow-light';
    } else if (fileSizeBytes < 100 * 1024 * 1024 && rowCount < 500000) {
      return 'workflow-medium';
    } else if (fileSizeBytes < 500 * 1024 * 1024 && rowCount < 2000000) {
      return 'workflow-heavy';
    } else {
      return 'workflow-xlarge';
    }
  }

  /**
   * Trigger n8n workflow
   */
  async triggerWorkflow(workflowName, params) {
    const jobId = uuidv4();
    const queue = this.determineQueue(params);

    try {
      const response = await axios.post(
        `${this.n8nWebhookUrl}/webhook/${workflowName}`,
        {
          jobId,
          queue,  // Pass queue name to n8n
          ...params,
          callbackUrl: `${process.env.API_URL}/api/workflow-callback`,
          timestamp: Date.now()
        },
        {
          headers: {
            'X-N8N-API-KEY': this.n8nApiKey,
            'Content-Type': 'application/json'
          },
          timeout: 10000  // 10 second timeout for webhook
        }
      );

      return {
        jobId,
        queue,
        status: 'queued',
        executionId: response.data.executionId
      };
    } catch (error) {
      console.error('Failed to trigger workflow:', error);
      throw new Error('Workflow trigger failed');
    }
  }

  parseFileSize(sizeStr) {
    const units = { B: 1, KB: 1024, MB: 1024 ** 2, GB: 1024 ** 3 };
    const match = sizeStr.match(/^(\d+(?:\.\d+)?)\s*([A-Z]+)$/i);
    if (!match) return 0;
    return parseFloat(match[1]) * (units[match[2].toUpperCase()] || 1);
  }
}

module.exports = new WorkflowService();
```

### API Endpoints

```javascript
// backend/routes/workflowRoutes.js
const express = require('express');
const router = express.Router();
const workflowService = require('../services/workflowService');
const { uploadToS3 } = require('../services/storageService');
const db = require('../db');

/**
 * Import CSV Endpoint
 */
router.post('/import-csv', async (req, res) => {
  try {
    const { userId, tableName } = req.body;
    const file = req.files.csvFile;

    // Upload to S3/MinIO
    const fileUrl = await uploadToS3(file, `imports/${Date.now()}_${file.name}`);

    // Get file info
    const fileSize = file.size;
    const rowCount = await estimateRowCount(file);  // Helper function

    // Trigger workflow
    const job = await workflowService.triggerWorkflow('csv-import', {
      fileUrl,
      fileName: file.name,
      fileSize,
      rowCount,
      tableName,
      userId,
      operationType: 'import'
    });

    // Save job to database
    await db.query(
      'INSERT INTO workflow_jobs (job_id, user_id, workflow_name, queue, status, params) VALUES ($1, $2, $3, $4, $5, $6)',
      [job.jobId, userId, 'csv-import', job.queue, 'queued', JSON.stringify({ fileUrl, fileName })]
    );

    res.json({
      jobId: job.jobId,
      queue: job.queue,
      status: 'queued',
      message: `Job queued in ${job.queue} queue`
    });
  } catch (error) {
    console.error('Import failed:', error);
    res.status(500).json({ error: 'Import failed' });
  }
});

/**
 * Export CSV Endpoint
 */
router.post('/export-csv', async (req, res) => {
  try {
    const { userId, tableName, filters, columns } = req.body;

    // Estimate export size
    const rowCount = await db.query(
      `SELECT COUNT(*) FROM ${tableName} WHERE ${buildWhereClause(filters)}`
    );

    const estimatedSize = rowCount.rows[0].count * 200;  // Estimate 200 bytes per row

    // Trigger workflow
    const job = await workflowService.triggerWorkflow('csv-export', {
      tableName,
      filters,
      columns,
      userId,
      rowCount: rowCount.rows[0].count,
      fileSize: estimatedSize,
      operationType: 'export'
    });

    // Save job
    await db.query(
      'INSERT INTO workflow_jobs (job_id, user_id, workflow_name, queue, status, params) VALUES ($1, $2, $3, $4, $5, $6)',
      [job.jobId, userId, 'csv-export', job.queue, 'queued', JSON.stringify({ tableName, filters })]
    );

    res.json({
      jobId: job.jobId,
      queue: job.queue,
      status: 'queued'
    });
  } catch (error) {
    console.error('Export failed:', error);
    res.status(500).json({ error: 'Export failed' });
  }
});

/**
 * Workflow Callback (from n8n)
 */
router.post('/workflow-callback', async (req, res) => {
  try {
    const { jobId, status, result, error } = req.body;

    // Update database
    await db.query(
      'UPDATE workflow_jobs SET status = $1, result = $2, completed_at = NOW() WHERE job_id = $3',
      [status, JSON.stringify(result), jobId]
    );

    // Notify frontend via WebSocket
    io.to(jobId).emit('job-completed', {
      jobId,
      status,
      result
    });

    // Send email notification if needed
    if (status === 'completed') {
      // Send success email
    } else if (status === 'failed') {
      // Send error email
    }

    res.sendStatus(200);
  } catch (error) {
    console.error('Callback failed:', error);
    res.status(500).json({ error: 'Callback failed' });
  }
});

/**
 * Get Job Status
 */
router.get('/job-status/:jobId', async (req, res) => {
  try {
    const { jobId } = req.params;

    const result = await db.query(
      'SELECT * FROM workflow_jobs WHERE job_id = $1',
      [jobId]
    );

    if (result.rows.length === 0) {
      return res.status(404).json({ error: 'Job not found' });
    }

    res.json(result.rows[0]);
  } catch (error) {
    console.error('Status check failed:', error);
    res.status(500).json({ error: 'Status check failed' });
  }
});

module.exports = router;
```

### Vue.js Component

```vue
<!-- components/WorkflowManager.vue -->
<template>
  <div class="workflow-manager">
    <h2>CSV Import/Export</h2>

    <!-- Import Section -->
    <div class="import-section">
      <h3>Import CSV</h3>
      <input 
        type="file" 
        @change="handleFileSelect" 
        accept=".csv"
        ref="fileInput"
      />
      <button 
        @click="importCSV" 
        :disabled="!selectedFile || isProcessing"
      >
        Import
      </button>
    </div>

    <!-- Export Section -->
    <div class="export-section">
      <h3>Export CSV</h3>
      <button @click="exportCSV" :disabled="isProcessing">
        Export Data
      </button>
    </div>

    <!-- Job Status -->
    <div v-if="currentJob" class="job-status">
      <h3>Job Status</h3>
      <p>Job ID: {{ currentJob.jobId }}</p>
      <p>Queue: {{ currentJob.queue }}</p>
      <p>Status: {{ currentJob.status }}</p>
      
      <div class="progress-bar" v-if="currentJob.status === 'running'">
        <div 
          class="progress-fill" 
          :style="{ width: currentJob.progress + '%' }"
        ></div>
      </div>

      <div v-if="currentJob.status === 'completed' && currentJob.downloadUrl">
        <a :href="currentJob.downloadUrl" download>
          Download Result
        </a>
      </div>

      <div v-if="currentJob.status === 'failed'" class="error">
        Error: {{ currentJob.error }}
      </div>
    </div>

    <!-- Job History -->
    <div class="job-history">
      <h3>Recent Jobs</h3>
      <table>
        <thead>
          <tr>
            <th>Job ID</th>
            <th>Workflow</th>
            <th>Queue</th>
            <th>Status</th>
            <th>Created</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="job in jobHistory" :key="job.jobId">
            <td>{{ job.jobId.substr(0, 8) }}...</td>
            <td>{{ job.workflowName }}</td>
            <td>
              <span :class="'badge queue-' + job.queue">
                {{ job.queue }}
              </span>
            </td>
            <td>
              <span :class="'badge status-' + job.status">
                {{ job.status }}
              </span>
            </td>
            <td>{{ formatDate(job.createdAt) }}</td>
            <td>
              <button @click="viewJob(job.jobId)">View</button>
              <a 
                v-if="job.downloadUrl" 
                :href="job.downloadUrl" 
                download
              >
                Download
              </a>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  name: 'WorkflowManager',
  
  data() {
    return {
      selectedFile: null,
      currentJob: null,
      jobHistory: [],
      isProcessing: false
    };
  },

  mounted() {
    this.loadJobHistory();
    this.setupWebSocket();
  },

  methods: {
    handleFileSelect(event) {
      this.selectedFile = event.target.files[0];
    },

    async importCSV() {
      if (!this.selectedFile) return;

      this.isProcessing = true;

      const formData = new FormData();
      formData.append('csvFile', this.selectedFile);
      formData.append('userId', this.$store.state.user.id);
      formData.append('tableName', 'imported_data');

      try {
        const response = await this.$axios.post('/api/import-csv', formData);
        
        this.currentJob = response.data;
        this.jobHistory.unshift(response.data);

        // Listen for job completion
        this.$socket.on(`job-${response.data.jobId}`, this.handleJobUpdate);

        this.$toast.success(`Job queued in ${response.data.queue} queue`);
      } catch (error) {
        this.$toast.error('Import failed: ' + error.message);
      } finally {
        this.isProcessing = false;
        this.selectedFile = null;
        this.$refs.fileInput.value = '';
      }
    },

    async exportCSV() {
      this.isProcessing = true;

      try {
        const response = await this.$axios.post('/api/export-csv', {
          userId: this.$store.state.user.id,
          tableName: 'data_table',
          filters: {
            startDate: '2024-01-01',
            endDate: '2024-12-31'
          },
          columns: ['*']
        });

        this.currentJob = response.data;
        this.jobHistory.unshift(response.data);

        this.$socket.on(`job-${response.data.jobId}`, this.handleJobUpdate);

        this.$toast.success(`Export queued in ${response.data.queue} queue`);
      } catch (error) {
        this.$toast.error('Export failed: ' + error.message);
      } finally {
        this.isProcessing = false;
      }
    },

    handleJobUpdate(data) {
      if (this.currentJob && this.currentJob.jobId === data.jobId) {
        this.currentJob = { ...this.currentJob, ...data };
      }

      // Update in history
      const index = this.jobHistory.findIndex(j => j.jobId === data.jobId);
      if (index !== -1) {
        this.$set(this.jobHistory, index, { ...this.jobHistory[index], ...data });
      }

      if (data.status === 'completed') {
        this.$toast.success('Job completed successfully!');
      } else if (data.status === 'failed') {
        this.$toast.error('Job failed: ' + data.error);
      }
    },

    async loadJobHistory() {
      try {
        const response = await this.$axios.get('/api/job-history');
        this.jobHistory = response.data;
      } catch (error) {
        console.error('Failed to load job history:', error);
      }
    },

    async viewJob(jobId) {
      try {
        const response = await this.$axios.get(`/api/job-status/${jobId}`);
        this.currentJob = response.data;
      } catch (error) {
        this.$toast.error('Failed to load job details');
      }
    },

    setupWebSocket() {
      this.$socket.on('connect', () => {
        console.log('WebSocket connected');
      });
    },

    formatDate(dateString) {
      return new Date(dateString).toLocaleString();
    }
  },

  beforeDestroy() {
    if (this.currentJob) {
      this.$socket.off(`job-${this.currentJob.jobId}`);
    }
  }
};
</script>

<style scoped>
.workflow-manager {
  padding: 20px;
}

.import-section, .export-section {
  margin: 20px 0;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.job-status {
  margin: 20px 0;
  padding: 15px;
  background: #f5f5f5;
  border-radius: 4px;
}

.progress-bar {
  width: 100%;
  height: 20px;
  background: #e0e0e0;
  border-radius: 10px;
  overflow: hidden;
  margin: 10px 0;
}

.progress-fill {
  height: 100%;
  background: #4CAF50;
  transition: width 0.3s ease;
}

.job-history table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

.job-history th,
.job-history td {
  padding: 8px;
  text-align: left;
  border-bottom: 1px solid #ddd;
}

.badge {
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: bold;
}

.queue-workflow-light { background: #e3f2fd; color: #1976d2; }
.queue-workflow-medium { background: #fff3e0; color: #f57c00; }
.queue-workflow-heavy { background: #fce4ec; color: #c2185b; }
.queue-workflow-xlarge { background: #f3e5f5; color: #7b1fa2; }

.status-queued { background: #e0e0e0; color: #616161; }
.status-running { background: #fff9c4; color: #f57f17; }
.status-completed { background: #c8e6c9; color: #388e3c; }
.status-failed { background: #ffcdd2; color: #d32f2f; }

.error {
  color: #d32f2f;
  padding: 10px;
  background: #ffebee;
  border-radius: 4px;
  margin-top: 10px;
}

button {
  padding: 8px 16px;
  background: #2196F3;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-right: 8px;
}

button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

a {
  color: #2196F3;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}
</style>
```

---

## Monitoring & Scaling


### Configure ServiceMonitor for n8n

```yaml
# n8n-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: n8n-metrics
  namespace: n8n-workflows
spec:
  selector:
    matchLabels:
      app: n8n
  endpoints:
  - port: http
    path: /metrics
    interval: 30s
```

```bash
kubectl apply -f n8n-servicemonitor.yaml
```

### Key Metrics to Monitor

1. **Queue Depth**: Jobs waiting in each queue
2. **Worker Utilization**: CPU/Memory per worker tier
3. **Job Duration**: Average time per job type
4. **Success Rate**: Completed vs failed jobs
5. **Throughput**: Jobs processed per minute

---

## Advanced: KEDA for Queue-based Autoscaling

Install KEDA for more intelligent scaling based on queue depth:

```bash
# Install KEDA
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install keda kedacore/keda --namespace keda --create-namespace
```

### KEDA ScaledObject for Workers

```yaml
# keda-scaler-light.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: n8n-worker-light-scaler
  namespace: n8n-workflows
spec:
  scaleTargetRef:
    name: n8n-worker-light
  minReplicaCount: 3
  maxReplicaCount: 20
  pollingInterval: 15
  cooldownPeriod: 300
  
  triggers:
  - type: redis
    metadata:
      address: redis-master.n8n-workflows.svc.cluster.local:6379
      password: your-redis-password
      listName: bull:workflow-light:wait
      listLength: "5"
      activationListLength: "2"
      databaseIndex: "0"
```

```bash
kubectl apply -f keda-scaler-light.yaml
# Repeat for medium, heavy, xlarge workers
```

---

## Testing & Validation

### Test Workflow Routing

```bash
# Test light workflow
curl -X POST https://n8n.yourdomain.com/webhook/csv-import \
  -H "Content-Type: application/json" \
  -d '{
    "jobId": "test-light-001",
    "queue": "workflow-light",
    "fileUrl": "s3://bucket/small-file.csv",
    "fileSize": 5242880,
    "rowCount": 10000
  }'

# Test heavy workflow
curl -X POST https://n8n.yourdomain.com/webhook/csv-import \
  -H "Content-Type: application/json" \
  -d '{
    "jobId": "test-heavy-001",
    "queue": "workflow-heavy",
    "fileUrl": "s3://bucket/large-file.csv",
    "fileSize": 524288000,
    "rowCount": 1000000
  }'
```

### Monitor Queue Depths

```bash
# Connect to Redis
kubectl exec -it redis-master-0 -n n8n-workflows -- redis-cli -a your-redis-password

# Check queue lengths
LLEN bull:workflow-light:wait
LLEN bull:workflow-medium:wait
LLEN bull:workflow-heavy:wait
LLEN bull:workflow-xlarge:wait

# List jobs
LRANGE bull:workflow-light:wait 0 -1
```

### Load Testing

```bash
# Install k6 for load testing
brew install k6  # macOS
# or download from https://k6.io/

# Create load test script
cat > load-test.js << 'EOF'
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  stages: [
    { duration: '2m', target: 10 },  // Ramp up
    { duration: '5m', target: 50 },  // Sustained load
    { duration: '2m', target: 0 },   // Ramp down
  ],
};

export default function () {
  const payload = JSON.stringify({
    fileUrl: 's3://bucket/test-file.csv',
    fileSize: 10485760,
    rowCount: 50000,
    userId: 'test-user'
  });

  const params = {
    headers: {
      'Content-Type': 'application/json',
    },
  };

  let response = http.post('http://your-backend/api/import-csv', payload, params);
  
  check(response, {
    'status is 200': (r) => r.status === 200,
    'job queued': (r) => r.json('status') === 'queued',
  });

  sleep(1);
}
EOF

# Run load test
k6 run load-test.js
```

---

## Troubleshooting

### Common Issues

#### 1. Workers not picking up jobs

```bash
# Check worker logs
kubectl logs -l component=worker,tier=light --tail=100

# Verify Redis connection
kubectl exec -it redis-master-0 -- redis-cli -a your-redis-password ping

# Check queue names match
kubectl exec -it redis-master-0 -- redis-cli -a your-redis-password KEYS 'bull:*'
```

#### 2. High memory usage

```bash
# Check memory stats
kubectl top pods -l component=worker

# Increase memory limits if needed
kubectl edit deployment n8n-worker-heavy

# Or restart pods to free memory
kubectl rollout restart deployment/n8n-worker-heavy
```

#### 3. Jobs timing out

```bash
# Check execution timeout settings
kubectl get pods -l component=worker -o jsonpath='{.items[0].spec.containers[0].env[?(@.name=="EXECUTIONS_TIMEOUT")].value}'

# Increase timeout for specific tier
kubectl set env deployment/n8n-worker-heavy EXECUTIONS_TIMEOUT=7200
```

---

## Production Checklist

### Security

- [ ] Enable TLS/SSL for all services
- [ ] Use strong passwords for Redis, PostgreSQL
- [ ] Implement API authentication
- [ ] Set up network policies
- [ ] Enable pod security policies
- [ ] Use secrets for sensitive data

### High Availability

- [ ] Run multiple webhook replicas (min 2)
- [ ] Use Redis Sentinel or Cluster mode
- [ ] Enable PostgreSQL replication
- [ ] Set up pod disruption budgets
- [ ] Configure anti-affinity rules

### Monitoring

- [ ] Set up Prometheus metrics
- [ ] Create Grafana dashboards
- [ ] Configure alerting rules
- [ ] Enable logging aggregation
- [ ] Track SLOs and SLIs

### Backup & Recovery

- [ ] Automated PostgreSQL backups
- [ ] S3/MinIO replication
- [ ] Document recovery procedures
- [ ] Test restore procedures
- [ ] Version control workflow definitions

### Performance

- [ ] Tune worker concurrency
- [ ] Optimize database queries
- [ ] Enable Redis persistence
- [ ] Configure resource requests/limits
- [ ] Implement caching where applicable
