# NATS.IO Signaling Mechanism – Evidence Vectorization Flow

## 1. Purpose

This document describes how **NATS.IO** is used in the project to handle **server-side signaling, notifications, and streaming updates** between backend services. It also serves as a foundation for generating an **AsyncAPI specification** later.

The main use case covered here is **file upload, processing, and vectorization** from **MinIO** into **Qdrant**, with progress and final results communicated asynchronously via NATS.

---

## 2. Services Overview

### 2.1 Digrc Side (Backend Service #1)

* Acts as the **entry point** for frontend users
* Handles file uploads from the frontend
* Uploads files/folders to **MinIO**
* Initiates AI processing via **REST API**
* Subscribes to **NATS progress/result events**
* Persists job status into `document / evidence` records

### 2.2 AI-Core-Service (Backend Service #2)

* Receives processing requests via **REST API**
* Manages long-running AI jobs
* Downloads files from **MinIO**
* Chunks and vectorizes content
* Stores vectors in **Qdrant**
* Publishes progress and final results via **NATS.IO**

---

## 3. High-Level Flow

1. User uploads a file/folder from the frontend
2. **Digrc Side** uploads the file/folder to **MinIO**
3. After successful upload, Digrc calls **AI-Core-Service** via REST API
4. **AI-Core-Service** immediately returns a `jobId`
5. Digrc saves the `jobId` with the related document/evidence
6. AI-Core-Service processes files asynchronously
7. AI-Core-Service publishes progress and final status via **NATS.IO**
8. Digrc consumes NATS events and updates document/evidence records

---

## 4. REST API Interaction (Job Creation)

### 4.1 Request (Digrc → AI-Core-Service)

**Endpoint**

```
POST /api/v1/vectorization/jobs
```

**Payload**

```json
{
  "bucket": "evidence-bucket",
  "path": "case-123/uploads/",
  "collection": "case-123-vectors",
  "metadata": {
    "documentId": "doc-789",
    "uploadedBy": "user-456"
  }
}
```

### 4.2 Immediate Response (AI-Core-Service → Digrc)

```json
{
  "jobId": "job-abc-123",
  "status": "accepted"
}
```

> The response **does not wait** for processing completion.

---

## 5. Internal AI-Core Processing Flow

1. Resolve bucket and path
2. List all files under the given folder (if folder)
3. Download each file from MinIO
4. Open and parse file content
5. Chunk content
6. Generate embeddings
7. Store embeddings in **Qdrant** under the specified collection
8. Track progress and errors

---

## 6. NATS.IO Signaling Design

### 6.1 Why NATS

* Low-latency async messaging
* Decouples long-running AI jobs from request lifecycle
* Supports fan-out and event-driven updates
* Suitable for progress streaming

---

## 7. NATS Subject Naming Convention

```
digrc.evidence.progress
```

**Pattern**

```
<domain>.<entity>.<event>
```

| Segment  | Description     |
| -------- | --------------- |
| digrc    | Owning domain   |
| evidence | Business entity |
| progress | Event type      |

---

## 8. Event Types

### 8.1 Progress Event

Published multiple times during processing.

**Subject**

```
digrc.evidence.progress
```

**Payload**

```json
{
  "jobId": "job-abc-123",
  "status": "processing",
  "processedFiles": 3,
  "totalFiles": 10,
  "currentFile": "report.pdf",
  "timestamp": "2025-01-01T10:15:30Z"
}
```

---

### 8.2 Completion Event (Success)

**Subject**

```
digrc.evidence.progress
```

**Payload**

```json
{
  "jobId": "job-abc-123",
  "status": "completed",
  "processedFiles": 10,
  "failedFiles": 0,
  "collection": "case-123-vectors",
  "timestamp": "2025-01-01T10:20:10Z"
}
```

---

### 8.3 Completion Event (Failure / Partial Failure)

```json
{
  "jobId": "job-abc-123",
  "status": "failed",
  "processedFiles": 7,
  "failedFiles": 3,
  "errors": [
    {
      "file": "scan.jpg",
      "reason": "unsupported format"
    }
  ],
  "timestamp": "2025-01-01T10:20:10Z"
}
```

---

## 9. Digrc Side – Event Consumption

* Subscribes to `digrc.evidence.progress`
* Matches events by `jobId`
* Updates `document / evidence` records with:

  * Current status
  * Progress metrics
  * Error details (if any)
* Exposes status to frontend via REST or WebSocket

---

## 10. Reliability & Guarantees

* **At-least-once delivery** (NATS default)
* Idempotent event handling based on `jobId`
* Safe to reprocess duplicate events
* Job state stored in persistent database

---

## 11. Security Considerations

* NATS access controlled via credentials / JWT
* Subjects scoped per domain
* No sensitive file content in events
* Only metadata and processing status published

---

## 12. AsyncAPI – Preparation Notes

This design maps cleanly to **AsyncAPI**:

* **Server**: NATS
* **Channel**: `digrc.evidence.progress`
* **Publishers**: AI-Core-Service
* **Subscribers**: Digrc Side
* **Messages**:

  * Progress
  * Completed
  * Failed

> Next step: generate an `asyncapi.yaml` from this document.

