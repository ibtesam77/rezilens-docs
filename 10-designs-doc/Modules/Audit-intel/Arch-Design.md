# Architecture — Audit Intelligence (Phase 1)

## 1) Big Picture (3 Logical Layers)

1. **Ingestion Layer**
   - Pull data/evidence from **ERP, HRMS, AD/Entra, ITSM (ServiceNow/Jira), SIEM (Splunk/QRadar)**.
   - Normalize and lightly mask PII.
   - Write to a unified **Evidence Store** and a **Metadata DB**.

2. **Intelligence Layer**
   - **Rules Engine** for SoD, change approvals, SLA rules.
   - **Anomaly Engine** (light ML): privilege misuse, config drift, suspicious patterns.
   - **Audit Knowledge Graph** to link risks ↔ controls ↔ assets ↔ findings ↔ evidence.

3. **Workflow & Reporting Layer**
   - **Findings & CAPA**: create, assign, track with SLAs.
   - **Workpapers**: compile evidence + notes; export.
   - **Dashboards/Reports**: live posture, trends, executive summaries.


## 2) Minimal Components (Keep It Lean)

- **Gateway/API**: Single API (REST/GraphQL) for all app calls.
- **Ingestion Service**: Connectors + normalization + PII masking.
- **Intelligence Service**: Rules + Anomaly detection (batch/stream).
- **Audit Service**: Findings, CAPA, Workpapers, Exports.
- **UI App**: Auditor Workbench + Dashboards.

**Shared**
- **DB**: PostgreSQL (metadata, findings, CAPA, workpapers index).
- **Search**: OpenSearch (free text + filters).
- **Graph**: Neo4j (knowledge graph) — optional, can be added later.
- **Blob Store**: S3/MinIO (evidence files).
- **Queue/Bus**: Kafka (or skip initially; use DB/cron if very small).

> Start **without Kafka** if scale is small; add it when you need streaming.


## 3) Simple Data Flow (Happy Path)

1. **Ingest** from AD/ERP/ITSM/SIEM → normalize + mask → save **evidence** (S3) & **metadata** (Postgres).
2. **Analyze**: Rules fire (SoD, unauthorized changes); anomaly job flags outliers.
3. **Create Finding** with linked evidence → **CAPA** auto-created with SLA.
4. **Workpapers** auto-compiled (evidence links + notes + timestamps).
5. **Dashboards/Reports** update in near real time.


## 4) Minimal Deployment (Kubernetes or VM)

- **Pods/Services**
  - `api` (Gateway + Backend API)
  - `ingestion`
  - `intelligence`
  - `audit-app` (findings/CAPA/workpapers APIs)
  - `ui` (SPA)
- **Stores**
  - `postgres` (RDS/Aurora/CloudSQL or self-managed)
  - `opensearch` (optional in v1, can start with Postgres text search)
  - `neo4j` (optional; add when graph use-cases grow)
  - `minio`/`s3` (evidence blobs)

> **Regions & Data Residency:** pin storage to **UAE/KSA** per tenant.


## 5) Lightweight Security

- **AuthN:** OIDC/SSO + MFA.
- **AuthZ:** RBAC (Auditor, CAE, CISO, Read-only) + a few ABAC rules (tenant, sensitivity).
- **Encryption:** TLS in transit; KMS/CMK at rest for DB and S3.
- **PII:** mask at ingest; store minimal personal data in metadata only.
- **Audit Logs:** API access + evidence actions (download/hash/attach).


## 6) Simple APIs (Examples)

- `GET /audits/plan` — returns a prioritized list (risk-based).
- `POST /evidence` — register evidence file + hash + metadata.
- `POST /findings` — create finding (severity, control, evidence refs).
- `POST /capas` — open CAPA with SLA; `PATCH /capas/{id}` to update/close.
- `GET /dashboards/itgc` — posture & trends.

---

## 7) Out-of-the-Box Rules (Phase 1)

- **SoD-001:** Initiator ≠ Approver for change requests.
- **AC-002:** Privilege changes require linked approved ticket.
- **CFG-003:** Firewall/baseline drift without approved CR → flag.
- **SLA-004:** Incident breached SLA → trigger micro-audit.


## 8) Data Model (Simple)

**Postgres tables**
- `audits` (id, type, status, owner_id, started_at, ended_at)
- `entities` (id, type: IT_SYSTEM|PROCESS|SERVICE, criticality)
- `controls` (id, framework, control_id, owner_id)
- `findings` (id, entity_id, control_id, severity, status, created_at)
- `capas` (id, finding_id, owner_id, sla_days, due_at, status)
- `evidence` (id, source, blob_uri, hash_sha256, size, timestamp)
- `workpapers` (id, audit_id, title, version, prepared_by, reviewed_by, status)

**Blob Store**
- `/tenant/audit/<audit-id>/evidence/<evidence-id>`

> Add Neo4j later to enrich with **Risk/Asset/Control** relationships.


## 9) NFRs (Right-Sized)

- **Dashboards:** p95 < **3s**
- **Alert latency:** < **10s** from ingest to finding
- **Evidence integrity:** 100% SHA-256 hash present
- **Uptime:** 99.9% core API
- **Retention:** Evidence ≥ **7 years**


## 10) What to Defer

- Heavy microservices (split later if load grows).
- Full streaming (Kafka) — start with batch/cron.
- Full graph from day one — begin relational, add graph for advanced queries.
- Complex MLOps — begin with rules + small anomaly models.


## 11) Mermaid Diagram (High-Level)

```mermaid
flowchart LR
  subgraph Ingestion
    A[Connectors: ERP/HRMS/AD/ITSM/SIEM]
    B[Ingestion Service\nNormalize + Mask]
  end

  subgraph Stores
    S3[(Evidence Store S3/MinIO)]
    PG[(Postgres\nMetadata)]
    OS[(OpenSearch)]
  end

  subgraph Intelligence
    R[Rules Engine]
    M[Anomaly Engine]
  end

  subgraph App
    F[Findings & CAPA]
    W[Workpapers]
    D[Dashboards]
    UI[Auditor UI]
  end

  A --> B --> PG
  B --> S3
  PG --> R --> F
  PG --> M --> F
  F --> W
  PG --> D
  F --> D
  UI --> D
  UI --> F
  UI --> W
