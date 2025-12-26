## **AI Compliance Feature – Process Specification**

### **1. Overview**

**Feature Name:** AI Compliance

**Product:** DiGRC

**Purpose:**

Automate the compliance evaluation of planned tasks against existing evidence by leveraging AI vectorization and semantic similarity analysis.

**Contributors:**  

- Hussein AzizAbadi – Backend & Integration  
- Mehdi Shokohifar – AI , Backend Integration  
  
This feature enables DiGRC to:

* Automatically process uploaded evidence for vector embedding.
* Perform AI-driven compliance checks between planned control tasks and available evidence.
* Report compliance results and progress back to relevant system records.

---

### **2. Components**

| Component           | Description                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **DiGRC**           | Main GRC platform where evidence, tasks, and compliance plans are managed.                                               |
| **MinIO**           | Object storage system that stores uploaded evidence files.                                                               |
| **Database**        | Stores metadata for each company, uploaded evidence, and compliance task records.                                        |
| **AI-Core**         | Dedicated microservice responsible for AI operations such as vectorization, similarity search, and compliance reasoning. |
| **Vector Database** | Specialized database that stores vector representations of documents for semantic retrieval and comparison.              |

---

### **3. Process Phases**

#### **3.1 Preprocess Stage**

1. **Evidence Upload**

   * Users upload evidence files via the DiGRC “Evidence” panel.
   * Files are stored in **MinIO**.
   * Metadata is recorded in the **database**, including:

     * Company ID
     * File name
     * Upload timestamp
     * Storage target (MinIO path)

2. **Health Check**

   * The system verifies upload integrity (file availability, checksum, etc.).
   * If successful, the next step is triggered automatically.

3. **Vectorization Request**

   * DiGRC sends a **vectorization request** to **AI-Core**, including:

     * `company_id`
     * `file_name`
     * `minio_target`
     * `evidence_id`
   * AI-Core retrieves the file from MinIO, performs text extraction, and converts the content into vector embeddings.
   * The resulting vectors are stored in the **Vector Database** with relevant metadata.

  API :
  {{ _.baseUrl }}/admin/content/store

  ```json
{
	"collection":"company_200",
	"provider":{
		"provider":"gemini",
		"model":"gemini-embedding-001",
		"size":768
	},
	"name":"GRC-Docs", 
	"bucket":"evidences_company_200",
	"chunk":{
		"chunkSize":3500,
		"chunkOverlap":500
	},
	"meta":{
		"filename":"GRC-Docs,
		"company":200
		,.....
	}
	
}
```

4. **Status Reporting**

   * AI-Core sends progress updates and final status back to DiGRC:

     * **In Progress** → when vectorization starts
     * **Completed** → when successfully vectorized
     * **Failed** → if an error occurs during processing
   * DiGRC updates the corresponding **evidence record** accordingly.

---

#### **3.2 Planning Stage**

1. **Plan Definition**

   * Users define a **Compliance Plan** based on a selected **Framework Controller** (e.g., ISO 27001, COBIT, NIST CSF).
   * The plan generates a **bulk set of tasks**, each representing a compliance control or requirement.

2. **AI Compliance Trigger**

   * When the user initiates the **AI Compliance Process**, the system executes an automated compliance evaluation workflow for all tasks in the plan.

---

#### **3.3 Compliance Evaluation Process**

**Pipeline Logic:**

For each task in the compliance plan:

1. Retrieve task details (objective, description, related control).
2. Perform **similarity search** in the Vector Database to find related evidence vectors.

   * Limit to **top 3 chunks** per search.
3. If matches are found:

   * Evaluate **coverage and compliance** between the evidence content and the task requirements.
   * Use **LLM reasoning** guided by a predefined **JSON Schema** response format.
   * JSON Schema fields may include:

     * `task_id`
     * `matched_evidence`
     * `similarity_score`
     * `coverage_level`
     * `compliance_status`
     * `ai_reasoning_summary`
4. If no relevant evidence is found:

   * Return a zero-result response following the same JSON Schema, with `similarity_score = 0`.

---

#### **3.4 Result Reporting**

1. **Task Update**

   * The AI Compliance engine sends the compliance evaluation output back to DiGRC.
   * Each task’s record is updated to reflect:

     * Compliance result (e.g., `Compliant`, `Partially Compliant`, `Not Compliant`)
     * AI analysis summary
     * Linked evidence items

2. **Activity Log**

   * A call is made to **Add to Activity Record Service**, which logs:

     * Task ID
     * Operation timestamp
     * AI Compliance result
     * Associated evidence references

---

### **4. Data Flow Summary**

```
[User Upload] → [DiGRC Evidence Module] → [MinIO + Database Record]
      ↓
 [Health Check OK]
      ↓
 [AI-Core Vectorization Request]
      ↓
 [Vector Database Storage]
      ↓
 [Planning Stage: Bulk Tasks]
      ↓
 [AI Compliance Trigger]
      ↓
 [Task Loop + Similarity Search + LLM Reasoning]
      ↓
 [Task Update + Activity Record Logging]
```

---

### **5. Error Handling**

| Stage         | Possible Issue                      | Handling                                        |
| ------------- | ----------------------------------- | ----------------------------------------------- |
| Upload        | File corruption / missing metadata  | Flag as `Upload Failed`                         |
| Vectorization | AI-Core unavailable / parsing error | Retry 3 times, then mark `Vectorization Failed` |
| Compliance    | No evidence found                   | Return valid JSON with zero similarity          |
| Update        | Activity service timeout            | Queue update for retry                          |



---

## **7. Next Steps & Implementation Tasks**

Below are the pending actions and responsible owners required to complete the **AI Compliance** feature integration.

| **#** | **Task / Description**                           | **Owner**           | **Technical Details / Notes**                                                                                                                                                                                                                                                                                      | **Dependencies**                       | **Status**                |
| ----- | ------------------------------------------------ | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- | ------------------------- |
| **1** | **Signal for Vector Evidence**                   | *Hussein AzizAbadi* | Implement API call from DiGRC → AI-Core to initiate vectorization after successful evidence upload.<br>Includes metadata: `company_id`, `file_name`, `minio_target`, `evidence_id`.                                                                                                                                | Evidence Upload + Health Check         | 🔄 In Progress            |
| **2** | **Evidence Status Update Mechanism**             | *Hussein AzizAbadi* | Create callback or polling mechanism for AI-Core to update evidence vectorization status.<br>Support states: `InProgress`, `Completed`, `Failed`.                                                                                                                                                                  | Vectorization Service                  | ⏳ Pending                 |
| **3** | **Automation Trigger for AI Compliance Process** | *Mehdi*             | Develop a **job service** that:<br>• Triggers AI compliance for all planned tasks in a plan.<br>• Calls internal API to collect all tasks.<br>• Iterates through each task and performs similarity search in Vector DB.<br>• Sends results to LLM for compliance reasoning.<br>• Returns structured JSON response. | Planning Module, AI-Core Vector Search | ⏳ Pending                 |
| **4** | **Define LLM Response Schema**                   | *Mehdi, Hussein*    | JSON Schema fields:<br>`task_id`, `matched_evidence`, `similarity_score`, `coverage_level`, `compliance_status`, `ai_reasoning_summary`.<br>Must handle both result and zero-result cases.                                                                                                                         | AI-Core                                | ✅ Defined (Review needed) |
| **5** | **Update Task API (Internal)**                   | *Hussein AzizAbadi* | Implement **internal secured API** (Admin Authorized via Token) to update task records with AI compliance results.<br>Fields: `compliance_status`, `ai_reasoning_summary`, `evidence_links`, `timestamp`.                                                                                                          | Automation Job Service                 | ⏳ Pending                 |

---

### **Integration Notes**

* **Trigger Flow:**
  `DiGRC → AI-Core (Vector Request) → Vector DB → Automation Job → AI-Core (Similarity + Reasoning) → DiGRC Update → Activity Record`

* **Security:**
  Internal APIs (especially task updates) must require **admin tokens** and be limited to internal network calls.


