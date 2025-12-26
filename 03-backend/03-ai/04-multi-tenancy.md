# Multi‑Tenancy, Token Use, and Collection Strategy

> Scope: This doc explains how to implement and operate **multi‑tenant isolation**, **token-based auth**, and **collection-per-tenant / collection-per-intent** strategies for your Golang service using MongoDB (metadata) and Qdrant (vector store). It uses the data models you shared (`QdCollection`, `QdrantResourcePool`, `CollectionInfo`, etc.).

---

## 1) Tenancy Model & Isolation Levels

### 1.1 Tenancy primitives

* **Tenant**: An external/customer identifier stored on every top‑level entity: `QdCollection.TenantID`, `CollectionInfo.TenantID`.
* **Resource**: A Qdrant host\:port pair, selected from `QdrantResourcePool`.
* **Collection**: A logical vector space in Qdrant that belongs to exactly one tenant or intent and is described by `QdCollection`/`CollectionInfo`.

### 1.2 Isolation Dimensions

1. **Control-plane isolation** (Mongo):

   * Every query to Mongo **must** filter by `tenantId`.
   * Create compound indexes like `(tenantId, title)` and `(tenantId, created_at)`.
2. **Data-plane isolation** (Qdrant):

   * Prefer **one Qdrant collection per tenant** (baseline), optionally **per intent** when workloads differ (see §4).
   * Enforce tenant boundaries with **collection naming** and **payload filters**.
3. **Compute isolation**:

   * Allocate Qdrant nodes from `QdrantResourcePool` based on capacity and policy (see §6).

### 1.3 Collection naming convention

collection names defined by admin and for bypass this step its work based on this pattern "company_<COMPANYID>"

Examples:

* `company_2`
* `global-knowledge-base` directly create by admin -

> Store the canonical name in Mongo (`CollectionInfo.Title`) and never derive it dynamically in hot paths.

---

## 2) Authentication & Token Use

### 2.1 Token types

* **Admin token**: Grants access to resource‑pool and system endpoints (create Qdrant resources, view allocation status). Mark requests with `role=admin` claim.
* **Tenant token**: Grants access to tenant‑scoped endpoints (create/search collections, ingest data). Contains `tenantId`.

### 2.2 JWT structure

**Required claims**

* `sub` (subject): user or service id
* `tenantId`: required for non-admin paths
* `role`: `admin` or `tenant`
* `iat`, `exp`: issued-at and expiry
* (optional) `scopes`: e.g., `collections:write`, `search:read`

**Signing**

* Prefer asymmetric (RS256/ES256). Keep public Env Variable; and Private Key kept Only Auth Service - its related To Core System.
* Accept clock skew up to 60s. Enforce max token TTL (e.g., 1h).

### 2.3 Middleware outline (Go)

```go
// Pseudocode
func Authz(next http.Handler) http.Handler {
  return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    t := parseAndVerifyJWT(r.Header.Get("Authorization"))
    ctx := context.WithValue(r.Context(), CtxTenantID, t.TenantID)
    ctx = context.WithValue(ctx, CtxRole, t.Role)
    // Admin-only routes
    if strings.HasPrefix(r.URL.Path, "/admin/") && t.Role != "admin" {
      http.Error(w, "forbidden", http.StatusForbidden); return
    }
    // Tenant-required routes
    if strings.HasPrefix(r.URL.Path, "/tenant/") && t.TenantID == "" {
      http.Error(w, "tenantId required", http.StatusUnauthorized); return
    }
    next.ServeHTTP(w, r.WithContext(ctx))
  })
}
```

### 2.4 Tenant scoping guardrails

* On **every** Mongo query: add `tenantId = ctx.TenantID`.
* On **every** Qdrant call: use **the tenant’s collection name**; never accept a raw collection name from client input.
* Emit audit logs: `requestId, tenantId, actor(sub), route, action, collectionName`.

---

## 3) API Design (Tenant‑facing)

### 3.1 Create collection

**Request** (`CollectionCreateRequest`)

```json
{
  "tenantId": "acme",
  "title": "support",
  "model": "text-embedding-3-large",
  "provider": "openai",
  "api_key": "sk-…",
  "use_own_key": true
}
```

**Behavior**

1. Validate `tenantId` matches token’s `tenantId` (unless admin creating on behalf of tenant).
2. Resolve `embed_size` for `model` (table in §5.2) and set `EmbeddingConfig`.
3. Pick a Qdrant node from `QdrantResourcePool` (policy in §6).
4. Create Qdrant collection with vectors = `embed_size` and recommended params (HNSW/Quantization; see §5.3).
5. Persist `CollectionInfo` in Mongo.

**Response** (`CollectionResponse`)

```json
{
  "id": "64fa…",
  "tenantId": "acme",
  "title": "support",
  "model": "text-embedding-3-large",
  "provider": "openai",
  "embed_size": 3072,
  "created_at": 1724947200,
  "resource": {"host": "qd-1.internal", "port": 6333},
  "embedding_config": 
}
```

### 3.2 Search

**Request** (`SearchOptions`)

```json
{
  "limit": 10,
  "score_threshold": 0.2,
  "payload_filter": {"doc_type":"faq"},
  "with_payload": true,
  "with_vectors": false
}
```

**Notes**

* Server derives collection from `tenantId` + `title` and enforces payload filter augmentation like `{tenantId: <ctx.tenantId>}` if you share collections (see §4.2).

### 3.3 Ingest/upsert

* Require `payload.tenantId` server‑side injection.
* Validate payload size, dedupe on `external_id`.

---

## 4) Collection Strategy: Per‑Tenant vs Per‑Intent

### 4.1 Per‑Tenant (one collection per tenant)

**Pros**

* Strong isolation & simple routing.
* Clear SLOs and capacity accounting per tenant.
* Easy to migrate/retire tenants.
  **Cons**
* Many small collections may hurt recall/latency if each stays tiny.
* Repeated index overhead.

**Use when**: tenants are medium/large, workloads are uniform, compliance demands clear isolation.

### 4.2 Per‑Intent (one collection per tenant per intent)

**Pros**

* Better retrieval quality when intents have distinct vocabularies (e.g., `support`, `sales`, `legal`).
* Enables different **models/embeddings** per intent; tune `EmbedSize`, metric, quantization individually.
  **Cons**
* More collections to manage; migration and rebalancing are heavier.

**Use when**: intents are semantically distinct or have dissimilar latency/quality targets.

### 4.3 Shared collection (multiple tenants) — *Not recommended* unless necessary

* If used, **must** enforce tenant filters via payload + server‑side filter injection:

  * Store `payload.tenantId` with each point.
  * On search, always apply `must: {"key":"tenantId","match":{"value":ctx.TenantID}}`.
* Accept reduced isolation and noisy neighbors; add per‑tenant rate limits.

---

## 5) Embeddings, Providers, and Models

### 5.1 Provider selection

* `provider` in `CollectionInfo` allows switching between OpenAI, Gemini, local, etc.
* `use_own_key` (true): use the caller’s `api_key` stored **encrypted** per collection.
* `use_own_key` (false): bill via platform key; track usage in metering table by `tenantId` and `collectionId`.

### 5.2 Embed size registry (examples)

| Provider | Model                  | Embed Size | Metric |
| -------- | ---------------------- | ---------: | ------ |
| openai   | text-embedding-3-large |       3072 | cosine |
| openai   | text-embedding-3-small |       1536 | cosine |
| google   | text-embedding-004     |        768 | cosine |
| local    | nomic-embed-text       |        768 | cosine |

> Keep this as a **code map** and migrate via feature flags when models change.

### 5.3 Qdrant collection params (recommended defaults)

* `vectors.size = embed_size`, `vectors.distance = "Cosine"`.
* HNSW: `m=32`, `ef_construct=256`.
* Quantization: enable scalar or product quantization for large collections; test recall impact.
* Payload indexes: create keyword/number indexes for common filters (e.g., `doc_type`, `lang`).

---

## 6) Resource Pooling & Allocation

### 6.1 Pool structure

`QdrantResourcePool` tracks:

* `AllocationCount` (collections on the node)
* `Status` (`active`/`inactive`)
* `CreatedAt`/`UpdatedAt`

### 6.2 Allocation policy

1. Filter `active` nodes.
2. Compute **load score** per node (e.g., `AllocationCount`, CPU, RAM if available via sidecar).
3. Pick the node with the **lowest score** (tie‑break by recency).
4. Increment `AllocationCount` **transactionally** in Mongo (retry on conflict).

### 6.3 Rebalancing

* Background job scans for skew (e.g., p95 `AllocationCount` / p50 > 1.5) and proposes moves.
* Migrate by creating target collection, streaming points, then cutover and delete source.



---

## 8) Request/Response Examples

### 8.1 Create resource (admin)

**Request** (`ResourceCreateRequest`)

```json
{"host":"qd-1.internal","port":6333,"status":"active"}
```

**Response** (`ResourceResponse`)

```json
{"id":"65ab…","host":"qd-1.internal","port":6333,"allocation_count":12,
 "status":"active","created_at":1724947200,"updated_at":1724947200}
```

### 8.2 Resource status (admin)

**Response** (`ResourceStatusResponse`)

```json
{
  "total_resources": 3,
  "active_resources": 3,
  "inactive_resources": 0,
  "resources": [ {"id":"…","host":"qd-1.internal","port":6333,"allocation_count":12,"status":"active","created_at":…} ],
  "allocation_stats": {"p50": 10, "p95": 18}
}
```

---

## 9) Operational Playbooks

### 9.1 Onboard a tenant

1. Verify contract/limits → create tenant token.
2. `POST /tenant/collections` with model/provider.
3. Issue usage budgets (search QPS, monthly tokens).






### Appendix A — Minimal Mongo Indexes

```sql
// QdCollection / CollectionInfo
{ tenantId: 1, title: 1 }, unique
{ tenantId: 1, created_at: -1 }
{ resource.host: 1, resource.port: 1 }

// QdrantResourcePool
{ status: 1 }
{ allocation_count: 1 }
```

### Appendix B — Server‑side filter injection (shared collection scenario)

```jsonc
// Final filter = clientFilter AND { tenantId: <ctx.tenantId> }
{
  "must": [
    {"key": "tenantId", "match": {"value": "acme"}},
    // … client filters converted here …
  ]
}
```

