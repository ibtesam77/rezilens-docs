# Architecture Diagram

This document combines the **high-level** and **detailed architecture views** of the GRC platform, showing all components, interactions, and technologies used.

---

## Overview

The GRC platform is built using a **modular and service-oriented architecture**, designed for scalability, maintainability, and security.

It consists of:

1. **Frontend Panels** – User interfaces tailored for different roles.
2. **Backend Modules** – Core modules, AI module, and supporting services.
3. **Third-Party Tools** – External databases, storage, messaging, and workflow automation.
4. **Infrastructure & Pipelines** – CI/CD, monitoring, logging, and backup.

---

## High-Level Architecture

```text
                  ┌────────────────────────────┐
                  │        Frontend Panels     │
                  │  ┌────────┐ ┌───────────┐  │
                  │  │ GRC    │ │ Admin     │  │
                  │  └────────┘ └───────────┘  │
                  │  ┌────────┐ ┌───────────┐  │
                  │  │Partner │ │ Other UI  │  │
                  │  └────────┘ └───────────┘  │
                  └─────────────┬──────────────┘
                                │
                                ▼
                  ┌─────────────────────────────┐
                  │       Backend Services      │
                  │ ┌─────────────┐  ┌────────┐ │ 
                  │ │ Core Modules│  │ AI     │ │
                  │ └─────────────┘  └────────┘ │
                  │ ┌─────────────┐  ┌────────┐ │
                  │ │ Asset       │  │ Notif  │ │
                  │ └─────────────┘  └────────┘ │
                  └─────────────┬───────────────┘
                                │
                                ▼
                  ┌─────────────────────────────┐
                  │       Third-Party Tools     │
                  │ Databases: MySQL, MongoDB,  │
                  │ PostgreSQL, ArangoDB        │
                  │ Storage: MinIO              │
                  │ Messaging: NATS.io          │
                  │ Workflow: n8n               │
                  │ Webserver: Nginx            │
                  └─────────────┬───────────────┘
                                │
                                ▼
                  ┌──────────────────────────────┐
                  │     Infrastructure & CI/CD   │
                  │ Pipelines, Monitoring, Logs  │
                  │ Scaling & Backup/Recovery    │
                  └──────────────────────────────┘
```

---

## Detailed Architecture

```text
                  ┌────────────────────────────────┐
                  │           Nginx                │
                  │  Reverse Proxy / Load Balancer │
                  └─────────────┬──────────────────┘
                                │
                                ▼
                  ┌───────────────────────────┐
                  │        Frontend Panels    │
                  │ ┌────────┐ ┌───────────┐  │
                  │ │ GRC    │ │ Admin     │  │
                  │ └────────┘ └───────────┘  │
                  │ ┌────────┐ ┌───────────┐  │
                  │ │Partner │ │ Other UI  │  │
                  │ └────────┘ └───────────┘  │
                  └─────────────┬─────────────┘
                                │
                                ▼
                  ┌──────────────────────────────────┐
                  │       Backend Services           │
                  │ ┌─────────────┐  ┌────────────┐  │
                  │ │ Core Modules│  │ AI         │  │
                  │ │ - Asset     │  │ - ML       │  │
                  │ │ - Risk      │  │ - NLP      │  │
                  │ │ - Audit     │  │ - Analytics│  │
                  │ └─────────────┘  └────────────┘  │
                  │ ┌─────────────┐  ┌──────────┐    │
                  │ │ Notification│  │ Logging  │    │
                  │ └─────────────┘  └──────────┘    │
                  └─────────────┬────────────────────┘
                                │
            ┌───────────────────┴───────────────────┐
            ▼                                       ▼
  ┌──────────────────────┐                 ┌─────────────────────┐
  │      Databases       │                 │     Message Bus     │
  │ - MySQL / PostgreSQL │                 │       NATS.io       │
  │ - MongoDB / ArangoDB │                 └─────────────────────┘
  │ - MinIO (object)     │                         ▲
  └──────────────────────┘                         │
            ▲                                      │
            │                                      │
            └───────────────┬──────────────────────┘
                            ▼
                  ┌────────────────────────────────┐
                  │      Workflow Automation       │
                  │            n8n                 │
                  │  Automates multi-service tasks │
                  └────────────────────────────────┘
```

---

## Component Details

### 1. Nginx

* Acts as the **entry point** for all HTTP/HTTPS requests.
* Performs **load balancing, SSL termination, and routing** to frontend panels or backend APIs.

### 2. Frontend Panels

* **GRC Panel:** Compliance dashboards, risk reporting.
* **Admin Panel:** User, role, and system management.
* **Partner Panel:** External partners access for reporting/audits.
* **Other UI:** Specialized internal panels.

### 3. Backend Services

* **Core Modules:**

    * **Asset:** Tracks and manages organizational assets.
    * **Risk:** Handles risk assessment, evaluation, and scoring.
    * **Audit:** Audit logs, compliance checks, and reporting.
* **AI Module:**

    * ML pipelines for predictions.
    * NLP for document analysis.
    * Analytics for trends and insights.
* **Supporting Services:**

    * **Notification:** Sends emails, push notifications, alerts.
    * **Logging:** Centralized logs for auditing and monitoring.

### 4. Databases

* **Relational:** MySQL, PostgreSQL for structured data.
* **NoSQL:** MongoDB, ArangoDB for flexible storage.
* **Object Storage:** MinIO for files, documents, and attachments.

### 5. Message Bus

* **NATS.io** enables asynchronous communication between backend services and workflow automation.

### 6. Workflow Automation

* **n8n** orchestrates tasks across backend modules and external services.
* Examples: Syncing assets, sending notifications, triggering audits.

### 7. Infrastructure & CI/CD

* **Pipelines:** Automated build, test, and deployment.
* **Monitoring & Logging:** Centralized operational monitoring.
* **Scaling & Backup:** Ensures availability and disaster recovery.

---

## Notes

* Backend services **communicate directly with databases** and **via NATS.io** for event-driven workflows.
* n8n can trigger tasks across multiple services using NATS.io messaging or direct API calls.
* Nginx ensures a single entry point for frontends and backend APIs.
* The high-level diagram provides a simplified view, while the detailed diagram shows service interactions, messaging, and automation.
