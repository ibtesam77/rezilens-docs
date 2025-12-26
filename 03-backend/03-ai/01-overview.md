# AI Platform Overview

## Introduction
This AI platform provides a modular set of services for **Governance, Risk, and Compliance (GRC)** operations, task automation, document processing, and conversational AI. Each service can operate **independently** or be orchestrated in a **workflow** using the platform's workflow manager tools. Services are designed to be multi-tenant aware and scalable for enterprise use.

All services are hosted under the subdomain:
```
pai.digrc.com
```

The development/draft environment is available on the `hive` server (Hetzner Cloud).

---

## Core Services

| Service Name         | Description                                                                                     | Usage Mode                                        |
|---------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| **AI-Core**          | Core AI engine providing embeddings, vector storage, and processing                              | Workflow node or standalone use                  |
| **Capture Documents**| Upload, process, chunk, and store documents in Qdrant or PostgreSQL                               | Workflow node or direct call                     |
| **ChatBot**          | Conversational AI with memory, roles, retriever-augmented or direct LLM responses                | Socket-based, standalone use                     |
| **AI Help on Tasks** | Provides guidance and recommendations for task execution based on document or context input      | Multi-node workflow                               |
| **AI Compliance**    | Updates compliance control data by analyzing uploaded documents                                  | Multi-node workflow                               |
| **AI Audit**         | Supports auditing tasks using uploaded documents                                                 | Multi-node workflow                               |
| **AI Maturity**      | Evaluates and updates maturity levels of controls or processes                                   | Multi-node workflow                               |
| **AI Governance**    | Provides organizational insights, charting roles & responsibilities                               | Workflow or direct API call                       |
| **AI Risk**          | Risk analysis using asset, document, and task data                                              | Workflow integration                               |
| **Policy Center**    | Creates controls and framework data for GRC automation                                          | Workflow integration                               |

---

## Key Features

1. **Multi-Tenancy & Isolation**
    - Tenant-aware operations with dedicated or shared collections.
    - Strong isolation at the **control-plane** (MongoDB), **data-plane** (Qdrant), and **compute** levels.

2. **Token Usage & Embeddings**
    - Tracks embedding model tokens per tenant.
    - Supports billing, metering, and quotas.

3. **Search & CRUD**
    - Full-featured search with filters, vector-based retrieval, and payload handling.
    - Supports create, update, and deletion of collections and documents.

4. **Workflow Integration**
    - Services can be chained as workflow nodes.
    - Each node communicates with other services to fetch, process, or enrich data.

5. **Document & Vision Processing**
    - Process PDFs, images, and other documents.
    - Structured outputs via JSON schemas or plain text extraction.

6. **Chat & Memory**
    - Role-based conversational AI.
    - Retriever-augmented or direct LLM responses.
    - Persistent memory per session or stateless operation.

7. **Admin & Resource Management**
    - Manage collections, tenants, and resource pools (e.g., Qdrant nodes).
    - Dynamic allocation and rebalancing for scaling.

---

## Integration with External Tools

The platform can connect to external services to enrich data or support GRC operations, including:

- **Cloud AI Providers**: OpenAI, Gemini, Anthropic, Cohere
- **Vector Databases**: Qdrant
- **Document Storage**: PostgreSQL, S3, Google Cloud Storage
- **Workflow Orchestration**: Airflow, Temporal, n8n
- **Visualization & Dashboards**: Grafana, Kibana
- **Identity & Access**: OAuth2 providers, LDAP, SSO

---

## Usage Modes

1. **Standalone Tool**
    - Each service can be invoked independently via API for ad-hoc use.

2. **Workflow Node**
    - Services can be orchestrated as nodes in a workflow.
    - Data flows from one node to another, enabling complex GRC automation pipelines.

---

## Summary

This platform is designed to provide a **centralized AI foundation** for GRC and task automation while remaining flexible and extensible. Its modular architecture, multi-tenant capabilities, and workflow integration make it suitable for enterprise environments where automation, risk management, and compliance tracking are critical.
