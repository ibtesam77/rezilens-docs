# DIGRC Internal Event Messaging Service

This document outlines the design for an event-driven messaging microservice that facilitates asynchronous communication between microservices in DIGRC application. The service will handle message creation, delivery, and persistence with <100ms latency for thousands of users, supporting AI processing workflows, frontend/backend integration, and month-long retention. The architecture is cloud-agnostic, Node.js-based, startup-optimized, and includes end-to-end encryption.

1. **Message Broker**: RabbitMQ (reliable, mature, cloud-agnostic, straightforward operations)
2. **Runtime**: Node.js with Express + Socket.IO (team expertise, real-time support, rich ecosystem)

---

### Service Goals

The Internal Event Messaging Service acts as the central nervous system of DIGRC for inter-service communication, enabling:

- Asynchronous message passing between microservices (AI processor, REST API, frontend handlers)
- Guaranteed delivery with persistence and replay capabilities
- Real-time event streaming to connected clients
- Message history retrieval with 30-day retention
- End-to-end encryption for sensitive payloads

### Scope & Boundaries

**In Scope**:

- Message queue management (publish/subscribe, point-to-point)
- Message persistence and retrieval APIs
- WebSocket gateway for frontend real-time updates
- Encryption/decryption layer for message payloads
- Dead letter queue handling and retry logic
- Basic message routing and filtering

**Out of Scope**:

- Business logic processing (delegated to consuming services)
- User authentication/authorization (handled by API gateway)
- Complex event processing/transformation (kept in domain services)



---

## 2. Tooling Comparison

### 2.1 Message Broker

|Tool|Maturity|Integration|Ops Cost|Ramp-Up|Security|Scaling|Pros|Cons|Recommendation|
|---|---|---|---|---|---|---|---|---|---|
|**RabbitMQ**|Mature (15+ yrs)|Excellent (AMQP)|Low|Easy|TLS, RBAC|Vertical + clustering|Battle-tested, plugins, management UI|Single-threaded per queue|✅ **RECOMMENDED** - Proven reliability, easy ops|
|**Apache Kafka**|Mature (12+ yrs)|Good|Medium-High|Steep|SASL, ACLs|Horizontal|High throughput, log retention|Complex setup, over-engineered for this scale|❌ Overkill for startup|
|**Redis Streams**|Moderate (5 yrs)|Excellent|Very Low|Easy|TLS, ACLs|Vertical|Simple, already used for caching|Limited durability guarantees|⚠️ Good for MVP, upgrade later|
|**NATS**|Moderate (10 yrs)|Good|Very Low|Easy|TLS, JWT|Horizontal|Lightweight, cloud-native|Smaller ecosystem|⚠️ Alternative to RabbitMQ|
|**AWS SQS/SNS**|Mature|Excellent|Low|Easy|IAM|Managed|Fully managed, no ops|Vendor lock-in|❌ Not cloud-agnostic|

**Rationale**: RabbitMQ offers the best balance of reliability, operational simplicity, and cloud portability. The management UI accelerates debugging, and plugins support dead-letter queues and message TTL out-of-the-box.

---

### 2.2 Primary Datastore (Message Persistence)

|Tool|Maturity|Integration|Ops Cost|Ramp-Up|Security|Scaling|Pros|Cons|Recommendation|
|---|---|---|---|---|---|---|---|---|---|
|**PostgreSQL**|Mature (25+ yrs)|Excellent|Low|Easy|Encryption at rest, SSL|Vertical + read replicas|ACID, JSONB, mature tooling|Slower for high write throughput|✅ **RECOMMENDED** - Reliable, queryable history|
|**MongoDB**|Mature (15+ yrs)|Excellent|Medium|Easy|TLS, field-level encryption|Horizontal|Flexible schema, fast writes|Eventual consistency pitfalls|⚠️ Good alternative|
|**Cassandra**|Mature (15+ yrs)|Good|High|Steep|TLS, auth|Horizontal|Massive scale, write-optimized|Complex, overkill for this scale|❌ Over-engineered|
|**SQLite**|Mature (20+ yrs)|Good|Very Low|Easy|File encryption|None|Zero ops, embedded|Single server only|❌ Not production-ready|

**Rationale**: PostgreSQL provides strong consistency, powerful querying for message history, and manageable operations. JSONB columns allow flexible message metadata storage.

---

### 2.3 Cache Layer (Hot Data)

|Tool|Maturity|Integration|Ops Cost|Ramp-Up|Security|Scaling|Pros|Cons|Recommendation|
|---|---|---|---|---|---|---|---|---|---|
|**Redis**|Mature (15+ yrs)|Excellent|Low|Easy|TLS, ACLs|Vertical + clustering|Blazing fast, rich data structures|In-memory only (persistence optional)|✅ **RECOMMENDED** - Standard choice|
|**Memcached**|Mature (20+ yrs)|Excellent|Very Low|Easy|SASL|Horizontal|Simple, fast|Limited data structures|⚠️ Too simplistic|
|**Hazelcast**|Moderate (10+ yrs)|Good|Medium|Moderate|TLS, RBAC|Horizontal|Distributed computing features|Heavier weight|❌ Overkill|

**Rationale**: Redis is the industry standard for caching, supports pub/sub (backup for WebSocket broadcasting), and handles rate limiting/deduplication efficiently.

---

### 2.4 Real-Time Communication

|Tool|Maturity|Integration|Ops Cost|Ramp-Up|Security|Scaling|Pros|Cons|Recommendation|
|---|---|---|---|---|---|---|---|---|---|
|**Socket.IO**|Mature (13+ yrs)|Excellent (Node.js)|Low|Easy|WSS, auth hooks|Horizontal (sticky sessions)|Fallbacks (polling), rooms/namespaces|Slightly higher overhead|✅ **RECOMMENDED** - Node.js native, robust|
|**WS (native)**|Mature (10+ yrs)|Excellent|Very Low|Easy|WSS|Horizontal|Lightweight, fast|Manual fallback handling|⚠️ More DIY work|
|**GraphQL Subscriptions**|Moderate (7 yrs)|Good|Medium|Moderate|WSS, auth|Horizontal|Unified API|Added complexity|❌ Unnecessary abstraction|
|**Server-Sent Events**|Mature (10+ yrs)|Good|Very Low|Easy|HTTPS|Horizontal|Simple, uni-directional|One-way only, no binary|❌ Limited for bidirectional needs|

**Rationale**: Socket.IO provides the most pragmatic solution with automatic reconnection, fallback transports, and easy integration with Express. Built-in room support simplifies multi-user broadcasting.

---

### 2.5 Encryption Library

|Tool|Maturity|Integration|Ops Cost|Ramp-Up|Security|Pros|Cons|Recommendation|
|---|---|---|---|---|---|---|---|---|
|**Node crypto (native)**|Mature|Excellent|None|Easy|AES-256-GCM|Built-in, no dependencies|Manual key management|✅ **RECOMMENDED** - Standard library|
|**libsodium (sodium-native)**|Mature (10+ yrs)|Excellent|None|Easy|XChaCha20-Poly1305|Modern, audited|Native bindings|⚠️ Good alternative|
|**forge**|Moderate (10+ yrs)|Good|None|Easy|RSA, AES|Pure JS, no native deps|Slower than native|❌ Performance penalty|

**Rationale**: Node's native `crypto` module provides battle-tested AES-256-GCM with excellent performance. For E2E encryption, combine with envelope encryption pattern (data keys encrypted by master key).

---



## 3. Recommended Architecture & Diagrams

### 3.1 Component Diagram

```mermaid
graph TB
    subgraph "External Clients"
        FE[Frontend App<br/>React/Vue]
        API[REST API Service]
        AI[AI Processing Service]
        ADMIN[Admin Panel]
    end
    
    subgraph "Messaging Microservice"
        direction TB
        GW[API Gateway<br/>Express + Socket.IO<br/>Port 3000]
        
        subgraph "Core Services"
            MSG[Message Handler<br/>Message CRUD]
            PUB[Publisher<br/>Queue Writer]
            SUB[Subscriber<br/>Queue Reader]
            ENC[Encryption Service<br/>AES-256-GCM]
        end
        
        GW --> MSG
        GW --> PUB
        MSG --> ENC
        PUB --> ENC
        SUB --> ENC
    end
    
    subgraph "Infrastructure"
        RMQ[(RabbitMQ<br/>Message Broker)]
        PG[(PostgreSQL<br/>Message Store)]
        REDIS[(Redis<br/>Cache + Pub/Sub)]
        VAULT[HashiCorp Vault<br/>Secrets]
    end
    
    subgraph "Observability"
        PROM[Prometheus]
        GRAF[Grafana]
        JAEGER[Jaeger Tracing]
    end
    
    FE -->|WSS| GW
    API -->|HTTP/AMQP| GW
    AI -->|AMQP| PUB
    ADMIN -->|HTTP| GW
    
    PUB --> RMQ
    SUB --> RMQ
    RMQ -->|Consume| AI
    RMQ -->|Consume| API
    
    MSG --> PG
    MSG --> REDIS
    SUB --> PG
    
    GW --> VAULT
    ENC --> VAULT
    
    GW -.->|Metrics| PROM
    PROM --> GRAF
    GW -.->|Traces| JAEGER
```

---

### 3.2 Sequence Diagram - Message Flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant GW as API Gateway
    participant ENC as Encryption
    participant PUB as Publisher
    participant RMQ as RabbitMQ
    participant AI as AI Service
    participant PG as PostgreSQL
    participant REDIS as Redis
    
    FE->>+GW: POST /messages<br/>{to: "ai", payload}
    GW->>GW: Validate JWT
    GW->>+ENC: Encrypt payload
    ENC->>ENC: Generate data key
    ENC->>Vault: Encrypt data key<br/>(envelope encryption)
    ENC-->>-GW: {encrypted, keyId}
    
    GW->>+PUB: Publish message
    PUB->>RMQ: Publish to ai.processing
    PUB->>PG: INSERT message<br/>(status: queued)
    PUB->>REDIS: SET msg:id (TTL 5min)
    PUB-->>-GW: {messageId, status}
    GW-->>-FE: 202 Accepted<br/>{messageId}
    
    RMQ->>+AI: Deliver message
    AI->>AI: Process AI task
    AI->>RMQ: Publish result to<br/>results.ai
    AI-->>-RMQ: ACK
    
    RMQ->>+SUB: Deliver result
    SUB->>+ENC: Decrypt result
    ENC->>Vault: Decrypt data key
    ENC->>ENC: Decrypt payload
    ENC-->>-SUB: plaintext
    
    SUB->>PG: UPDATE message<br/>(status: completed)
    SUB->>REDIS: DEL msg:id
    SUB->>GW: Notify via Socket.IO
    GW->>FE: Emit "message:complete"<br/>{messageId, result}
    SUB-->>-RMQ: ACK
```

---

### 3.3 Deployment Diagram

```mermaid
graph TB
    subgraph "Kubernetes Cluster - Production"
        subgraph "Namespace: messaging-prod"
            subgraph "Ingress"
                LB[Load Balancer<br/>TLS Termination]
                NGINX[NGINX Ingress<br/>Rate Limiting]
            end
            
            subgraph "Application Pods"
                GW1[Gateway Pod 1<br/>2 CPU, 4GB RAM]
                GW2[Gateway Pod 2<br/>2 CPU, 4GB RAM]
                GW3[Gateway Pod 3<br/>2 CPU, 4GB RAM]
                HPA[Horizontal Pod Autoscaler<br/>Min: 2, Max: 10<br/>Target CPU: 70%]
            end
            
            subgraph "Worker Pods"
                SUB1[Subscriber Pod 1<br/>1 CPU, 2GB RAM]
                SUB2[Subscriber Pod 2<br/>1 CPU, 2GB RAM]
            end
            
            subgraph "Stateful Services"
                RMQ_STS[RabbitMQ StatefulSet<br/>3 replicas<br/>PVC: 50GB each]
                REDIS_STS[Redis StatefulSet<br/>1 master + 2 replicas<br/>PVC: 20GB]
            end
        end
        
        subgraph "Namespace: data-prod"
            PG_STS[PostgreSQL StatefulSet<br/>1 primary + 2 read replicas<br/>PVC: 100GB]
        end
        
        subgraph "Namespace: observability"
            PROM_DEP[Prometheus<br/>Deployment<br/>PVC: 50GB]
            GRAF_DEP[Grafana<br/>Deployment]
        end
        
        subgraph "Namespace: security"
            VAULT_STS[Vault StatefulSet<br/>3 replicas<br/>PVC: 10GB]
        end
    end
    
    subgraph "External Storage"
        S3[Object Storage<br/>S3/GCS/Azure Blob<br/>Backups]
    end
    
    subgraph "Multi-Region Failover (Optional)"
        DR[DR Cluster<br/>Standby Region<br/>Async Replication]
    end
    
    LB --> NGINX
    NGINX --> GW1
    NGINX --> GW2
    NGINX --> GW3
    HPA -.->|Scales| GW1
    
    GW1 --> RMQ_STS
    GW2 --> RMQ_STS
    GW3 --> RMQ_STS
    
    GW1 --> REDIS_STS
    GW1 --> PG_STS
    
    SUB1 --> RMQ_STS
    SUB2 --> RMQ_STS
    SUB1 --> PG_STS
    
    PG_STS -.->|Backup| S3
    RMQ_STS -.->|Backup| S3
    
    PG_STS -.->|Replicate| DR
    
    GW1 -.->|Metrics| PROM_DEP
    PROM_DEP --> GRAF_DEP
```

---

### 3.4 Data Flow Diagram

```mermaid
graph LR
    subgraph "Data Sources"
        APP[Application Services<br/>API, AI, Admin]
    end
    
    subgraph "Hot Path (<100ms)"
        REDIS_HOT[Redis Cache<br/>Recent messages<br/>TTL: 5 min]
        SOCK[Socket.IO Broadcast<br/>In-memory<br/>Connected clients]
    end
    
    subgraph "Message Queue"
        RMQ_IN[RabbitMQ Queues<br/>ai.processing<br/>api.events<br/>admin.commands]
        RMQ_DLQ[Dead Letter Queue<br/>Retention: 7 days]
    end
    
    subgraph "Warm Storage (Hours)"
        PG_HOT[PostgreSQL Hot Data<br/>messages table<br/>Indexed on created_at<br/>Retention: 30 days]
    end
    
    subgraph "Cold Storage (Archive)"
        S3_ARCHIVE[Object Storage<br/>Parquet files<br/>Partitioned by month<br/>Retention: 2 years]
    end
    
    subgraph "Data Lifecycle"
        CRON[Cron Job<br/>Daily at 2 AM UTC]
    end
    
    APP -->|1. Publish| RMQ_IN
    RMQ_IN -->|2. Consume| APP
    RMQ_IN -.->|Failed msgs| RMQ_DLQ
    
    APP -->|3. Persist| PG_HOT
    APP -->|4. Cache| REDIS_HOT
    APP -->|5. Broadcast| SOCK
    
    CRON -->|Archive msg > 30d| PG_HOT
    PG_HOT -->|Export| S3_ARCHIVE
    CRON -->|Purge| PG_HOT
    
    REDIS_HOT -.->|Eviction after 5min| X1[ ]
    RMQ_DLQ -.->|Purge after 7d| X2[ ]
    
    style X1 fill:none,stroke:none
    style X2 fill:none,stroke:none
```

---

