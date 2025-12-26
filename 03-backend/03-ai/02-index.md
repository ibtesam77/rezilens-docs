### Ai-Core 

All platform services are hosted under the subdomain:

   `pai.digrc.com` 

draft/dev version located at `hive` Server on Hetzner Cloud


## 📂 Repository Documentation Structure
Each folder/file in the repo is tied to a specific feature. Documentation is organized under these top-level headings:

### 1. Multi-Tenancy & Multi LLM-Model Features
- Design and implementation of tenant isolation.
- Managing collections per tenant or per intent.
- Multi-model embeddings and providers.

### 2. Token Usage Features (Embedding Tokens)
- Refers to **embedding model token counts** (not JWT auth).
- Tracks usage of tokens when generating embeddings per collection/tenant.
- Supports billing, metering, and quota enforcement.
- Example: OpenAI `text-embedding-3-large` → ~3,072 dimensions, cost tied to tokens processed.

### 3. Insomnia API (Exported Index)
- `api-insomnia/` folder contains exported Insomnia collection.
- Serves as living API reference.
insomnia app is availble through link https://insomnia.rest/download

### 4. Search & CRUD Services
- Collection creation, update, delete.
- Search with filters, payload handling.
- Data ingestion and validation.

### 5. Admin & User API
- Admin endpoints: resource pool management, system stats.
- User endpoints: collection and search operations.
- Role-based access for system and tenant operations.

### 6. Vector DB Resource Manager (Scale & Shard)
- Qdrant resource pool management.
- Allocation, scaling, sharding strategies.
- Rebalancing policies.

### 7. Chat Services
- **Chat Topic Domains**: definition, intent mapping, performance guidelines.
- **Retriever vs Non-retriever** chat flows.
- **Memory Mechanism**: conversation memory persistence & scoping.
- **Prompt Definition**: how prompts are structured, contextualized, and applied per topic.

### 8. AI Query
- **Text Response**: handling unstructured outputs.
- **Prompt Definition**: request structuring, templating, and dynamic injection.
- **Structured Response**: JSON schemas, tables, or domain-specific objects.

### 9. AI Vision
- **Explain Services**: interpretability and description of visual outputs.
- **Structural Response**: structured extraction from vision models.

