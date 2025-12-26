📌 Preface

When we create an AI agent or an AI-powered application across different use cases, there are two fundamental challenges we must address:

Long-Term Memory

Agents and apps often need to remember knowledge across multiple interactions.

This requirement is solved through tenant-based collections in our vector database.

Each customer, intention, or domain can have its own dedicated collection to store and retrieve contextual knowledge efficiently.

Structured Decision-Making in Workflows

AI must not only generate text but also provide structured outputs that workflows can reliably consume.

This is enabled by structured responses from LLMs, which follow a defined JSON Schema.

To ensure consistency, we use prompt templates and a prompt manager so responses remain predictable and machine-actionable.

Together, these two capabilities — long memory and structured responses — form the foundation of our backend service AI-Core.
From there, AI-Core adds other powerful features like multi-LLM support, libraries for domain-specific assistants, and seamless integration into workflow engines such as n8n.



🧩 AI-Core Service — Overview & Example Scenarios

ai-core is our central AI orchestration service.
It sits between applications (like n8n workflows, DIgrc components, or other services) and AI providers (Gemini, OpenAI, etc.).

It abstracts away the complexity of:

Managing vector databases 

Generating structured responses (JSON schema + prompt templates)

Handling multi-LLM support (Gemini, OpenAI, Anthropic, etc.) - Currently we works on Just Gemini 

Providing chat assistants with memory and libraries

Integrating seamlessly with stateless APIs so any workflow engine (e.g., n8n) can use it




🔹 Scenario: Automated CVE Checking for IT Assets

In addition to software assets, our Asset Manager can track network and IT assets like Cisco routers, switches, databases, etc.
For some customers, we want to offer a feature where all assets with specific tags (e.g., “critical”, “network”, “cisco”) are automatically checked against known CVEs on a schedule (weekly, monthly, etc.).

1. Customer Setup

Inside the DIgrc application, the customer submits a form declaring which assets should be monitored for CVEs.

Example:

Tag: cisco

Frequency: weekly

This configuration is saved and passed to the workflow engine (n8n).


2. Workflow Execution

The workflow periodically runs (weekly, based on customer’s schedule) and calls AI-Core to check the assets against known CVEs.

Step A – Asset Data in Vector Collection

All customer assets are stored in a tenant-specific collection inside Qdrant



### Two Behaviors to Solve the CVE Matching

When checking CVEs, we have **two possible strategies** to implement the feature:

1. **Vector DB Strategy (Collection-Based)**

   * We ingest all CVEs (with descriptions) into a **dedicated collection**.
   * Then, for each IT asset, we query this collection to **find semantic matches** between asset descriptions and CVEs.
   * This works well when we want **fast lookups** and a **centralized CVE knowledge base**.

2. **LLM Strategy (On-Demand Analysis)**

   * Instead of relying on collections, we directly call the **LLM per asset**.
   * The LLM takes the asset description and the CVE to analyze → then produces a **structured response** (severity, remediation, justification).
   * This requires a **Prompt Template** and a **JSON Schema** to guarantee a clean, machine-actionable result.

---

### Example: Structured Response with JSON Schema

Using the **structured API**, we can enforce the format for CVE classification.

```json
POST {{baseUrl}}/gemini/structured
{
  "title": "list of cves related to software tech",
  "schema": {
    "$schema": "http://json-schema.org/draft-07/schema#",
    "title": "CVE MongoDB Classification",
    "type": "object",
    "properties": {
      "cve_id": {
        "type": "string",
        "description": "The CVE identifier (e.g., CVE-2023-12345)."
      },
      "is_mongodb_related": {
        "type": "boolean",
        "description": "True if the CVE affects MongoDB, false otherwise."
      },
      "related_products": {
        "type": "array",
        "items": { "type": "string" },
        "description": "List of affected products or components if related to MongoDB (e.g., MongoDB Server, MongoDB Atlas, drivers)."
      },
      "severity": {
        "type": "string",
        "enum": ["LOW", "MEDIUM", "HIGH", "CRITICAL", "UNKNOWN"],
        "description": "The severity level of the CVE if available."
      },
      "justification": {
        "type": "string",
        "description": "A short explanation of why the CVE is or is not related to MongoDB."
      },
      "references": {
        "type": "array",
        "items": { "type": "string", "format": "uri" },
        "description": "Official references or links confirming the relationship (e.g., NVD, MongoDB advisories)."
      }
    },
    "required": ["cve_id", "is_mongodb_related", "justification"]
  },
  "prompt": "You are a security analyst. Classify the following CVE and return a structured JSON response based on the schema provided. \n Determine if the CVE is related to {VENDOR}. \nIf yes, specify the affected {VENDOR} products/components, severity, and supporting references.\nIf no, explain why it is unrelated.\nReturn only valid JSON that conforms to the schema.\nCVE to analyze: CVE-2023-XXXX",
  "replace": {
    "VENDOR": "mongodb"
  },
  "model": "gemini-2.0-flash"
}
```

✅ This guarantees that the workflow always gets a **clean JSON output** with the fields we need (CVE ID, severity, remediation details, references).

---

👉 Now your scenario shows that `ai-core` can support **both a memory-based approach (via collections)** and an **on-demand structured analysis approach (via LLM + schema)** — depending on the customer’s needs and performance trade-offs.

---

Perfect 👌 — let’s extend the **CVE scenario** by adding the remediation logic that depends on **customer setup + severity classification**.
This will show how the workflow not only **detects CVEs** but also **acts on them** in a structured and auditable way.

Here’s the updated continuation after the JSON Schema part:

---

### Step C – Remediation Based on Customer Setup

Once CVEs are classified (via **collection matching** or **structured LLM response**), the workflow applies **customer-defined rules** to decide what actions to take.

* Each customer can **configure policies**:

  * Which severity levels require action
  * Whether to **auto-remediate**, **raise a ticket**, or **just notify**
  * What reporting level (internal log only, compliance export, regulator notification)

Example customer policy setup:

```json
{
  "customerId": "cust_001",
  "cve_policy": {
    "CRITICAL": "auto_remediate",
    "HIGH": "open_ticket",
    "MEDIUM": "notify",
    "LOW": "log_only"
  }
}
```

---

### Example Workflow Decision

* Asset: Cisco Router 2900
* CVE Found: `CVE-2023-20109`
* Severity: **CRITICAL**

Workflow result (auto-remediation action + logging):

```json
{
  "assetId": "asset_cisco_router_2900",
  "cveId": "CVE-2023-20109",
  "severity": "CRITICAL",
  "status": "auto_remediation_triggered",
  "remediation": {
    "action": "Upgrade IOS to 15.4(3)M8",
    "owner": "network_team",
    "ticketId": "JIRA-4567"
  },
  "log": {
    "timestamp": "2025-10-02T12:00:00Z",
    "executedBy": "ai-core",
    "policyApplied": "CRITICAL = auto_remediate"
  }
}
```

---

### Benefits of Policy-Driven Remediation

* **Customer-Centric** → Each organization defines its own risk tolerance and automation strategy.
* **Consistency** → Severity mapping is **always enforced the same way** (no manual guesswork).
* **Auditability** → All remediation actions are **captured and logged** for compliance reporting.
* **Integration** → Remediation can trigger external systems (e.g., Jira, ServiceNow, Slack, Teams).

---

👉 This way, `ai-core` is not just *finding vulnerabilities* — it is **driving automated risk management** by linking **CVE severity → customer rules → remediation actions → logged reports**.

---



# 🔹 Scenario 2: Compliance Coverage & Interrelation with ISO Controllers

In this scenario, every **organizational activity** (operations, positive actions, identified risks, issues, mitigation methods) is continuously logged into `ai-core` and stored in a **tenant-specific vector collection**.
This creates a **long memory** of everything the organization does.

---

## 1. Feeding Activities into Vector DB

Whenever an action happens in the system, it is **documented and vectorized** into the customer’s collection:

```json
POST {{baseUrl}}/vector/customer_1_activities
{
  "uniqId": "activity_12345",
  "text": "Incident response team patched Apache Log4j vulnerability within 24 hours. Risk mitigated by upgrade to version 2.17.0",
  "metadata": {
    "type": "mitigation",
    "risk_level": "high",
    "date": "2025-09-20"
  }
}
```

Over time, this forms a **semantic memory** of how the customer manages risks and mitigations.

---

## 2. Compliance & ISO Controllers

We want to **compare** organizational activities against **compliance frameworks** (e.g., ISO 27001 controls).

For example:

* ISO 27001 Control: *“The organization must implement an incident response plan and patch management process.”*
* Stored activity: *“Incident response team patched Apache Log4j vulnerability within 24 hours.”*

By querying the vector DB, `ai-core` can establish a **semantic interrelation** between:

* Controls → Activities → Risks → Mitigations

This enables us to **calculate compliance coverage** (what % of ISO controls are satisfied).

---

## 3. Feed Mechanism for Compliance Comparison

We maintain a **dedicated collection of ISO controls**:

```json
POST {{baseUrl}}/vector/iso_controls
{
  "uniqId": "iso_ctrl_12.6.1",
  "text": "The organization must establish a formal incident response capability and apply timely security patches."
}
```

When checking compliance:

* Query activities collection (customer’s long memory) against the ISO controls.
* Identify **coverage gaps** (controls without matching activities).
* Provide **structured output**: coverage score, matched activities, missing areas.

Example structured response:

note: json model that we expect it in response must be defined as json Schema Format in api request Body


```json
{
  "controlId": "iso_ctrl_12.6.1",
  "covered": true,
  "evidence": [
    {
      "activityId": "activity_12345",
      "summary": "Incident response team patched Apache Log4j vulnerability within 24 hours."
    }
  ],
  "gap": null,
  "coverage_score": 0.95
}
```

---

## 4. Accessible via Chat Library

Since all data (activities + ISO controls) lives in vector collections, we can expose it through a **Chat Library**.

* Create a **Compliance Assistant Library**:

```json
POST {{baseUrl}}/chat/library
{
  "title": "Compliance Coverage Assistant",
  "libId": "compliance_lib",
  "sysPrompt": "You are a compliance assistant specialized in ISO and GRC. Your role is to explain how organizational activities relate to compliance controls, highlight gaps, and suggest improvements.",
  "retriever": {
    "vector_collection": "customer_1_activities",
    "top-k": 5,
    "tags": { "cat": "compliance" }
  }
}
```

* Users (auditors, risk managers) can **chat naturally**:

  * “Which ISO controls are we fully covered under?”
  * “Show me gaps in incident response compliance.”
  * “List all activities mapped to ISO 27001 section 12.6.1.”

This turns compliance validation into an **interactive exploration process**, not just a static report.

---

## 5. Triggering Risk Detection

This **long memory** of activities isn’t only for coverage reporting.
It can also be the **starting point for triggers**, e.g.:

* If recurring incidents around the same risk are logged → flag a **potential systemic risk**.
* If a compliance control consistently shows weak evidence → trigger an **audit preparation workflow**.
* If mitigation methods appear outdated → raise a **remediation alert**.

---

## 6. Why This Matters

* **Holistic View** → activities, risks, and compliance controls are **connected semantically**.
* **Continuous Compliance** → organizations don’t just run one-time audits; compliance is **checked live against operations**.
* **Chat-First Access** → anyone can query compliance evidence via chat, with natural language.
* **Proactive Risk Detection** → long memory can trigger workflows before an issue escalates.

---

---

# 🔹 Next Scenarios: Controller Mapping & Proactive Incident Detection


1. **Controller Mapping Across Frameworks**

   * Map a controller from **one ISO/compliance framework** to another (e.g., ISO 27001 → NIST CSF → CIS Controls).
   * Allows organizations to **cross-reference controls** and assess coverage **across multiple frameworks**.
   * This is useful for multi-framework audits, harmonizing policies, or reporting to regulators.

2. **Proactive Incident Detection via Prompt Pipelines**

   * Expert-defined **prompts/pipelines** are periodically triggered to **search the organization’s vector memory** for patterns or situations that indicate a potential incident.
   * These prompts act like **automated analysts** looking for risk signals across all activities.
   * Prompts can be **stacked** — i.e., a series of conditions checked sequentially to detect complex situations.

---

