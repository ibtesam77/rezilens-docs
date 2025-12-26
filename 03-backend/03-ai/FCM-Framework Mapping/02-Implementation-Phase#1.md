
# Mapping Service API Documentation

## 1. Overview

This document describes the **Mapping Service API**, which allows automated mapping of controls or other organizational items against company-specific collections, frameworks, and evidences. The service performs the following:

1. Receives an array of controls or items, along with their **title** and **framework title**.
2. Generates a **summary of each item** to identify its subject matter.
3. Searches a company collection containing **evidences, ISO data, and other documents** using vector search to identify similarities.
4. Produces:

   * **Mappings**: Items from the collection that align with the control.
   * **Inference**: Related controls or items from other frameworks, suggested by AI.
   * **Mapping Report**: A report summarizing findings, optionally enhanced with AI queries (e.g., Gemini, GPT).

This service is particularly useful for **compliance verification, audit readiness, and cross-framework mapping**.

---

## 2. API Model

All requests and responses follow a structured model as illustrated below:

```json
{
  "_id": "<objectId>",
  "company_id": "<company_id>",
  "collection": "<company_collection>",
  "score": "<mapping_score>",
  "jobId": "<uuid>",
  "filter_search": { "docs": "<document_type>" },
  "title": "",
  "controls": [
    {
      "id": "<control_internal_id>",
      "item_id": "<control_framework_id>",
      "title": "<control_title>",
      "framework_title": "<framework_name>",
      "description": "",
      "type": "",
      "framework_id": "<framework_id>",
      "ai_result": {
        "doc_base": [
          {
            "summary": "<summary_of_matching_documents>",
            "mappings": [
              {
                "source_type": "vector_search",
                "similarity_score": "<0-1>",
                "evidence_text": "<text_from_evidence>",
                "document_id": "<optional>",
                "framework": "<framework_name>",
                "control_id": "<control_id>",
                "control_title": "<control_title>",
                "relationship": "<equivalent|partial overlap|related>",
                "confidence": "<0-1>"
              }
            ],
            "conclusion": "<overall_conclusion_from_document_mapping>"
          }
        ],
        "inference": [
          {
            "summary": "<AI-inferred summary>",
            "mappings": [
              {
                "source_type": "inferred",
                "framework": "<framework_name>",
                "control_id": "<control_id>",
                "control_title": "<control_title>",
                "relationship": "<related|equivalent>",
                "confidence": "<0-1>",
                "evidence_text": "<supporting_text>"
              }
            ],
            "conclusion": "<AI-inference_conclusion>"
          }
        ]
      },
      "evidences": {
        "findings": [
          {
            "vectorid": "<evidence_vector_id>",
            "text": "<evidence_text>",
            "score": "<similarity_score>",
            "metadata": { "<metadata_fields>" }
          }
        ]
      },
      "retry": "<retry_count>"
    }
  ],
  "created_at": "<timestamp>",
  "updated_at": "<timestamp>",
  "job_status": "<in_progress|completed|failed>",
  "progress": "<percent_complete>"
}
```

---

## 3. Workflow

### Step 1: Input Submission

* The API accepts an array of **controls/items** with:

  * `title`
  * `framework_title`
  * Optional description or type.
* Each item receives a **unique internal ID**.

### Step 2: Item Summarization

* The service generates a **short summary** to capture the essence of the control/item.
* Helps AI understand the subject before searching for evidence.

### Step 3: Evidence Search & Mapping

* Uses **vector search** against company collections containing evidences, ISO data, and other documents.
* Retrieves relevant documents and calculates **similarity scores**.
* Creates **mappings** with:

  * Evidence text
  * Confidence level
  * Relationship type (equivalent, partial overlap, related)

### Step 4: AI-based Inference

* AI (e.g., Gemini) infers related controls from other frameworks based on:

  * Text similarity
  * Subject alignment
  * Compliance rules
* Produces an **inference mapping** highlighting potential relationships not directly found in the collection.

### Step 5: Reporting

* Regardless of evidence findings, a **mapping report** is generated.
* Includes:

  * Document summaries
  * Mappings
  * AI inferences
  * Conclusions and recommendations

---

## 4. Example Control Mapping

**Control:** `A.8.34 - Protection of Information Systems During Audit Testing`
**Framework:** `ISO/IEC 27001:2022`

**Document Evidence Mapping:**

* Summary: Prevents disruption and unauthorized access during audits.
* Mapping example:

  * Source: `vector_search`
  * Evidence: Secure audit in lab environment, anonymized test data
  * Confidence: 0.9
  * Relationship: `equivalent`

**AI Inference Mapping:**

* NIST 800-53 AU-6 (`Audit Review, Analysis, and Reporting`) → Related
* CIS Controls 18.3 (`Audit Log Protection`) → Related
* SOC 2 CC6.1 (`Change Management`) → Related

**Conclusion:**
Both document evidence and AI inference collectively ensure audit protection measures align with ISO 27001 A.8.34 objectives.

---

## 5. Use Cases

* **Compliance Auditing**: Map company processes to ISO, SOC, NIST, and other frameworks.
* **Cross-Framework Analysis**: Identify equivalent or related controls across multiple standards.
* **Evidence-Based Reporting**: Automatically generate reports using company-specific evidences.
* **AI-Assisted Insights**: Highlight controls not directly documented but inferred from related standards.

---

This document can serve as both **reference documentation** for your API model and **a template for mapping reports** generated by the service.

