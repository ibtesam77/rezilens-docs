
## ⚙️ AI-Core Architecture & Technology Overview

### 🌐 Overview

All AI-related services and backend orchestration for diGRC’s Conversational Interface are centralized under the **AI-Core platform**, hosted on the following subdomain:

> **Production Endpoint:** `pai.digrc.com`
> **Development Environment:** Hive Server @ Hetzner Cloud

The AI-Core system is a **multi-tenant**, **multi-model**, and **vector-powered** AI service layer designed for scalability, modularity, and isolation between tenants and data contexts.

---

### 🧩 Core Architecture Summary

| Layer                         | Description                                                                         |
| ----------------------------- | ----------------------------------------------------------------------------------- |
| **AI-Core API**               | Primary gateway for all AI-related operations (chat, embedding, search, etc.).      |
| **LLM Service Layer**         | Abstraction for multiple LLM providers (e.g., Gemini, OpenAI, Anthropic).           |
| **Vector Database Layer**     | Qdrant-based distributed storage for embeddings, documents, and vector search.      |
| **Tenant & Resource Manager** | Manages tenant isolation, collection creation, and resource scaling.                |
| **Admin/User APIs**           | Separate API layers for system administrators and tenant users.                     |
| **Chat Service Layer**        | Handles agent-driven chat flows, context management, and retrieval-based responses. |
| **AI Vision & Query Modules** | Supports advanced multimodal tasks and structured output formatting.                |

---

### 🧱 1. Multi-Tenancy & Multi LLM-Model Features

* Each **tenant** has isolated data collections and embedding storage to guarantee data privacy and compliance.
* Collections can be organized:

  * **Per tenant** (standard isolation model)
  * **Per intent/domain** (e.g., risk, compliance, audit)
* Supports **multi-model embedding and inference**, allowing different tenants to use:

  * **Gemini models**
  * **OpenAI embeddings**
  * **Other providers** (extensible architecture)
* Tenant-level configuration allows:

  * Custom LLM provider selection.
  * Custom prompt templates.
  * Collection-specific metadata and configuration.

---

### 🧮 2. Token Usage Features (Embedding Tokens)

* Tracks embedding-related token consumption (separate from user authentication tokens).
* Each embedding or vectorization operation is logged for:

  * **Billing** and **quota management**
  * **Usage analytics** per tenant or per model
* Example embedding model:

  * `text-embedding-3-large` → 3,072 dimensions
* Token cost and limits can be enforced programmatically at the collection level.

---

### 🧰 3. Insomnia API (Exported Index)

* All REST API endpoints are documented and maintained as live references in **Insomnia** collections.
* Folder: `/api-insomnia/`
* Developers can import these collections into Insomnia App via:
  🔗 [https://insomnia.rest/download](https://insomnia.rest/download)
* API definitions include:

  * Chat services
  * Vector operations
  * Collection CRUD
  * Admin functions
  * System stats and tenant resource endpoints

---

### 🔍 4. Search & CRUD Services

Provides a unified interface for managing vector collections and performing semantic search operations.

* **Collection Management:** Create, update, and delete collections.
* **Search Operations:** Vector and hybrid search (filters + payload search).
* **Data Ingestion:** Raw document ingestion, validation, and embedding vectorization.
* **Result Handling:** Supports structured payloads and metadata-based retrieval.

---

### 👥 5. Admin & User API

The system distinguishes between **Admin APIs** and **User APIs** for security and operational control.

| API Type      | Access Level | Key Capabilities                                                |
| ------------- | ------------ | --------------------------------------------------------------- |
| **Admin API** | System-level | Manage resource pools, tenants, scaling, and system monitoring. |
| **User API**  | Tenant-level | Perform CRUD on collections, embeddings, and search queries.    |

All endpoints support **role-based access control (RBAC)** and **tenant isolation**, ensuring secure multi-tenant management.

---

### 🧠 6. Vector DB Resource Manager (Scale & Shard)

At the heart of the AI-Core lies a **Qdrant-powered vector database** optimized for scalability and high-throughput semantic search.

**Key Features:**

* **Multi-tenant collections:** Each tenant’s vectors are stored in isolated namespaces.
* **Automatic scaling:** Dynamic allocation of Qdrant instances and resource pools.
* **Sharding:** Distributes large collections across multiple shards for horizontal scalability.
* **Rebalancing Policies:** Auto-redistribution of shards when load thresholds are exceeded.
* **Monitoring Hooks:** System metrics and health checks integrated with the Admin API.

**Use Case Example:**
When new documents or compliance data are ingested, embeddings are generated and stored in tenant-specific Qdrant shards, ensuring performance and separation.

---

### 💬 7. Chat Services

Defines the structure and runtime of chat-based AI interactions across domains.

* **Chat Topic Domains:**
  Each domain (e.g., Risk, Compliance, Governance) has its own intents and response templates.
* **Intent Mapping:**
  Detects user intent and routes requests to the correct agent and tools.
* **Retriever vs Non-Retriever Flows:**

  * *Retriever flow* → Uses vector database to retrieve contextual data before answering.
  * *Non-retriever flow* → Directly generates response using the LLM.
* **Memory Mechanism:**
  Conversation history and state persisted per session and tenant.
* **Prompt Definition Framework:**

  * Supports base prompts, contextual prompts, and per-topic templates.
  * Enables composable and dynamic prompt building for complex interactions.

---

### 🧩 8. AI Query Engine

Handles both **unstructured** and **structured** AI outputs.

| Type                    | Description                                                                  |
| ----------------------- | ---------------------------------------------------------------------------- |
| **Text Response**       | Handles free-text generation, summarization, and conversational answers.     |
| **Prompt Definition**   | Manages templates, placeholders, and variable injection for prompt creation. |
| **Structured Response** | Supports JSON, tabular, and domain-specific structured outputs.              |

This layer ensures predictable and validated AI responses, critical for GRC workflows where outputs may drive automated system actions.

---

### 🧿 9. AI Vision Module

Adds **multimodal** capability to the platform.

* **Explain Services:** Provide descriptive and interpretive outputs from visual data.
* **Structural Extraction:** Convert visual inputs into structured entities (e.g., tables, key-value pairs).
* **Integration Points:** Can be used in audit, document classification, or visual compliance scenarios.

---

### 🏗️ 11. Technology Stack Summary

| Layer                    | Technology                      | Description                                               |
| ------------------------ | ------------------------------- | --------------------------------------------------------- |
| **Programming Language** | **Golang**                      | Core implementation for backend services                  |
| **LLM Provider**         | **Gemini SDK (Native Go)**      | Primary model for text generation and reasoning           |
| **LLM Framework**        | **LangChain-Go**                | For standardized prompting, roles, and tool orchestration |
| **Vector Database**      | **Qdrant**                      | Sharded, scalable vector search engine                    |
| **Storage**              | **MongoDB / Qdrant payloads**   | Stores configurations, prompts, and embeddings            |
| **Hosting**              | **Hetzner Cloud (Hive Server)** | Development / staging environment                         |
| **API Docs**             | **Insomnia Export Collection**  | Reference and testable endpoints                          |
| **Multi-Tenant Manager** | **Custom Golang Service**       | Handles isolation, resource quotas, and access control    |

---

### 🚀 Summary

The **AI-Core** platform under `pai.digrc.com` provides the backbone for all AI-driven services within diGRC — including chat agents, semantic search, and vectorized knowledge retrieval.
Its architecture emphasizes:

* **Scalability** (via Qdrant sharding and resource pools)
* **Security** (through tenant isolation and RBAC)
* **Flexibility** (multi-model and multi-LLM support)
* **Extensibility** (plug-in chat domains, tools, and vector sources)

Together, this foundation ensures that the conversational AI system in diGRC is **modular**, **future-proof**, and **enterprise-ready**.


