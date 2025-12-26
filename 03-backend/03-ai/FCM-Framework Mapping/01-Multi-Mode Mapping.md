## ⚙️ Enhanced Design: Multi-Mode Framework Control Mapping System (FCM-AI)

### 🎯 **Objective**

Enable a single backend service that can:

* Perform **control mapping** between frameworks under **different contexts** (known mappings, local/organization mappings, or AI reasoning).
* Dynamically choose mapping **mode**:

  * **Mode 1:** Relational (known frameworks)
  * **Mode 2:** Vector-based (local frameworks)
  * **Mode 3:** LLM reasoning (global ISO coverage / fallback)
* Allow user (via panel/UI) to define **comparison scope and mode**.

---

## 🧩 **Modes Overview**

| Mode                             | Description                                                                       | Used When                                                | Data Source                         |
| -------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------- | ----------------------------------- |
| **Mode 1: Relational Mapping**   | Static, pre-defined mappings between two known frameworks.                        | Both frameworks are known (e.g., ISO ↔ NIST, ISO ↔ CIS). | Relational Database                 |
| **Mode 2: Vector Mapping**       | Semantic search using embeddings between local org controls and target framework. | One side is local or custom.                             | Vector Database                     |
| **Mode 3: LLM Coverage Mapping** | AI reasoning when similarity results weak or missing.                             | Used as fallback or explicitly selected by user.         | LLM API (e.g., GPT-4, Claude, etc.) |

---

## 🧠 **Decision Logic Summary**

```
User selects frameworks + mode
        ↓
IF mode = relational:
       → Fetch mapping from RDB
ELIF mode = vector:
       → Perform embedding + similarity search in vector DB
       → If no match found → fallback to LLM (if enabled)
ELIF mode = LLM:
       → Directly query LLM for mapping analysis
```

---

## 🧱 **System Architecture**

### **Core Services**

| Service                     | Description                                                                                         |
| --------------------------- | --------------------------------------------------------------------------------------------------- |
| **1. Mapping Orchestrator** | Entry point that routes the request based on mode selection.                                        |
| **2. Relational Mapper**    | Queries relational DB for known mappings between standard frameworks.                               |
| **3. Vector Mapper**        | Performs similarity search using embeddings and vector DB.                                          |
| **4. LLM Coverage Mapper**  | Performs deep reasoning and comparison via LLM API.                                                 |
| **5. Storage Layer**        | Houses relational data, vector data, and results history.                                           |
| **6. Admin/Operator Panel** | UI for selecting frameworks, choosing mapping mode, running bulk operations, and reviewing results. |

---

## 🧩 **Data Sources**

| Source                         | Description                                                                   | Format                    |
| ------------------------------ | ----------------------------------------------------------------------------- | ------------------------- |
| **Relational DB**              | Known framework-to-framework mappings (e.g., ISO ↔ NIST).                     | SQL tables                |
| **Vector DB**                  | Embeddings of organization-specific controls (e.g., UAE ISR, local policies). | Pinecone / Qdrant / FAISS |
| **Global Standard Repository** | Text and metadata for ISO, CIS, NIST frameworks.                              | JSON / SQL                |
| **LLM Engine**                 | AI layer for coverage reasoning and gap explanation.                          | API endpoint              |

---

## 🧰 **Data Flow (End-to-End)**

```
     ┌───────────────────────────┐
     │ User Panel (Mapping UI)   │
     │ • Select Framework A      │
     │ • Select Framework B      │
     │ • Choose Mode (RDB / Vector / LLM) │
     └─────────────┬─────────────┘
                   │
                   ▼
       ┌───────────────────────────────┐
       │ Mapping Orchestrator Service  │
       └─────────────┬─────────────────┘
         ┌───────────┼────────────┬──────────┐
         ▼            ▼            ▼          ▼
┌────────────┐ ┌────────────┐ ┌────────────┐ ┌──────────────┐
│Relational  │ │Vector      │ │LLM         │ │Audit / Log   │
│Mapper      │ │Mapper      │ │Mapper      │ │Service       │
└────┬───────┘ └────┬───────┘ └────┬───────┘ └──────┬───────┘
     │               │              │                │
     ▼               ▼              ▼                ▼
[SQL DB]       [Vector DB]     [LLM Engine]     [Result Storage]
```

---

## 🧩 **Relational Mapping Mode (Mode 1)**

**Use Case:** Mapping between **two standard frameworks** (e.g., ISO 27001 ↔ CIS).
No AI computation needed — use static relational dataset.

**Table Example: `framework_mappings`**

| source_framework | source_control | target_framework | target_control | confidence | rationale                            |
| ---------------- | -------------- | ---------------- | -------------- | ---------- | ------------------------------------ |
| ISO27001         | A.5.1.1        | CIS              | 1.1            | 0.95       | Both define security policy control. |

**Flow:**

1. API receives request → mode = “relational”.
2. Service queries RDB for all matching pairs.
3. Return list of mappings with metadata.

---

## 🧩 **Vector Mapping Mode (Mode 2)**

**Use Case:** Mapping between **local controls** (vectored) and **global frameworks**.

**Flow:**

1. Generate embedding for input control(s).
2. Perform semantic search in **vector DB**.
3. Return matches above threshold.
4. If similarity < threshold → optional LLM fallback.

**Example Output:**

```json
{
  "mode": "vector",
  "matches": [
    {
      "target_id": "ISO27001_A.5.1.1",
      "similarity": 0.83,
      "rationale": "Both define approved security policies."
    }
  ]
}
```

---

## 🧩 **LLM Coverage Mode (Mode 3)**

**Use Case:** Conceptual coverage analysis between arbitrary standards or missing-mapping detection.

**Flow:**

1. LLM receives both control texts.
2. Model reasons whether coverage is:

   * **Full**, **Partial**, or **None**.
3. Returns structured JSON response.

**Example Output:**

```json
{
  "mode": "llm",
  "coverage": "Partial",
  "confidence": 0.82,
  "rationale": "The target control discusses policy review but not enforcement."
}
```

---

## 🧩 **User Panel Flow (Bulk Operation)**

### UI Steps

1. User logs into **Mapping Panel**.
2. Selects **Framework A** and **Framework B**.
3. Chooses **Mode**:

   * 🧩 *Relational*
   * 🧭 *Vector (local DB)*
   * 🤖 *LLM Coverage*
4. Selects **Controls (bulk or single)**.
5. Clicks **Run Mapping** → backend processes per mode.
6. Results displayed with:

   * Mapped controls
   * Confidence scores
   * Rationale
   * Mapping type label (`RDB / VECTOR / LLM`)
7. Optionally export to CSV / JSON.

---

## 🧠 **Mapping Orchestrator Pseudocode**

```python
def run_mapping(request):
    mode = request.mode
    source = request.source_framework
    target = request.target_framework
    controls = request.controls

    if mode == "relational":
        return relational_mapper(source, target, controls)
    elif mode == "vector":
        results = vector_mapper(source, target, controls)
        if not results or all(r['similarity'] < 0.75 for r in results):
            if request.enable_fallback:
                return llm_mapper(source, target, controls)
        return results
    elif mode == "llm":
        return llm_mapper(source, target, controls)
```

---

## 🧱 **Data Storage Overview**

| Database       | Purpose                                     | Example Technology       |
| -------------- | ------------------------------------------- | ------------------------ |
| **PostgreSQL** | Known mappings (relational mode) + metadata | PostgreSQL               |
| **Vector DB**  | Embeddings for org and standard controls    | Pinecone / Weaviate      |
| **Audit DB**   | Mapping results and user sessions           | MongoDB / Postgres JSONB |

---

## 🔐 **Governance & Traceability**

Every mapping operation (regardless of mode) should log:

* User ID
* Frameworks involved
* Mode used
* Mapping results (JSON)
* Timestamp
* LLM version (if used)

This ensures **auditability**, **explainability**, and **compliance traceability** — critical in GRC environments.


