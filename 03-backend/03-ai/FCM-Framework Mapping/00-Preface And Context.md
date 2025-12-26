## 📘 **Preface: Project Definition and Context**

### **Background**

In Governance, Risk, and Compliance (GRC) management, organizations must demonstrate how their internal security and risk controls align with globally recognized frameworks such as **ISO 27001**, **NIST CSF**, or **CIS Controls**.
However, real-world environments introduce significant complexity:

* Each organization often maintains its **own internal or regional standards** derived from global frameworks.
* Mapping and maintaining relationships between **local**, **regional**, and **international** controls is a **manual, time-consuming**, and **error-prone** process.
* Control frameworks evolve over time, requiring **continuous revalidation** of these mappings to maintain compliance integrity.

To address these challenges, this project — **Framework Control Mapping (FCM)** — aims to build a **backend AI-powered service** that automates and manages control alignment and mapping between multiple standards, with explainability and traceability.

---

### **Problem Statement**

Current mapping processes rely heavily on:

* Manually curated spreadsheets or relational tables for known frameworks (e.g., ISO ↔ NIST).
* Limited automation in mapping organization-specific (local) controls to these frameworks.
* Lack of intelligent fallback logic when a direct mapping does not exist.

This leads to inefficiencies in:

* Demonstrating framework coverage,
* Ensuring compliance consistency across jurisdictions,
* Maintaining audit-ready evidence of control relationships.

---

### **Objective**

The goal is to design and implement a **unified mapping service** that can:

1. Compare and align **controls** across various frameworks and organizational standards.
2. Determine **coverage and similarity** automatically.
3. Leverage **AI (LLM reasoning)** where structured or semantic mapping is not available.

---

### **Why Three Scenarios Were Defined**

During the design exploration, it became clear that not all mapping situations are identical.
Depending on the **data source**, **framework type**, and **mapping context**, different mechanisms are optimal:

| Scenario                    | Reason for Existence                                                                                                                                                                                    | When It’s Used                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **1. Relational Mapping**   | Many mappings between **known frameworks** (like ISO ↔ NIST or ISO ↔ CIS) are already standardized and stored in relational tables. For these, no AI or vector processing is needed.                    | Both frameworks are globally recognized and pre-mapped in a database.                                         |
| **2. Vector-Based Mapping** | Organizations often define **local or regional standards** not formally linked to global frameworks. These need **semantic comparison** using vector embeddings to find equivalent or similar controls. | When one side of the mapping involves a **local or internal framework**.                                      |
| **3. LLM Coverage Mapping** | In cases where no vector match is found or when deep conceptual coverage is needed, **AI , llm query** (via LLMs) can determine whether a control is fully or partially covered by another framework.   | As a fallback when no relational or vector mapping exists, or when the user explicitly requests AI reasoning. |

---

### **Outcome**

By defining and supporting these three scenarios, the Framework Control Mapping system will:

* Deliver **adaptive mapping intelligence** based on data context.
* Enable users to **choose mapping mode** (Relational / Vector / LLM) directly through an interactive panel.
* Provide **traceable, explainable, and repeatable** mappings suitable for regulated environments.
* Substantially reduce manual effort and increase accuracy in GRC alignment processes.
