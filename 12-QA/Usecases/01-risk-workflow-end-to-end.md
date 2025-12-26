# GRC End-to-End Use Case Demo (Simplified)

## Automated Vendor Risk Assessment via Workflow

  


```

External Source

│

│ (Webhook)

▼

┌─────────────────┐

│ Workflow Service│ ◀─── Orchestrates everything

│ (n8n) │

└─────────────────┘

│

├─▶ Asset Service ──────────┐

│ (Store asset) │

│ │

├─▶ CVE ────────────────┤

│ (Risk Analysis) │

│ │

├─▶ API Service ─────────────┼─── All modules

│ (Risk, Compliance,) │

│ │

└─▶ Notification Service ────┘

(Alert Users)

│

▼

User Panel

(View Results)

```

  

---

  

## 📋 Automated Workflow Steps

  

### **Step 1: Workflow Triggered by External Source**

  

**Trigger Options:**

- webhook trigger for testing

  
  
  

### **Step 2: Workflow Processes and Creates Assets**

  

**Workflow Actions:**

- Create asset in Asset Service

  
  
  

### **Step 3: Workflow Triggers CVE**

  

- Searches vulnebrality and

- Returns structured risk

  

---

  

### **Step 4: Workflow Creates Risk Record via API Service**

  

**Workflow calls API Service to store risk:**

```http

POST http://api-service:8080/api/risk

Authorization: Bearer <workflow_service_token>

Content-Type: application/json

  

{

"title": "CloudProvider Inc - Automated Risk Assessment",

"category_id": 5,

"description": "Automated risk assessment triggered from vendor import",

"asset_uuid": "550e8400-e29b-41d4-a716-446655440000",

"asset_type": "vendor",

"severity": "high",

"source": "automated_workflow",

"ai_analysis": {

"risk_level": "high",

"identified_risks": [...],

"required_compliance": ["GDPR", "SOC 2"]

},

"status": "open"

}

```

  

**API Service Response:**

```json

{

"success": true,

"data": {

"risk_id": 789,

"status": "open",

"created_at": "2025-01-20T10:30:00Z"

}

}

```

  

---

  

### **Step 5: Workflow Creates Compliance Plan**

  

**Workflow automatically creates compliance verification plan:**

```http

POST http://api-service:8080/api/compliance/plan

Authorization: Bearer <workflow_service_token>

Content-Type: application/json

  

{

"title": "CloudProvider Inc - Automated Compliance Verification",

"description": "Auto-generated compliance plan based on AI risk assessment",

"framework": "GDPR, SOC 2",

"related_asset_uuid": "550e8400-e29b-41d4-a716-446655440000",

"related_risk_id": 789,

"start_date": "2025-01-20",

"target_completion_date": "2025-03-20",

"items": [

{

"title": "Verify SOC 2 Type II Certification",

"framework": "SOC 2",

"due_date": "2025-02-15",

"assignee_id": 103

},

{

"title": "Review GDPR Data Processing Agreement",

"framework": "GDPR",

"due_date": "2025-02-01",

"assignee_id": 102

}

]

}

```

  

---

  

### **Step 6: Workflow Creates Tasks and Sends Notifications**

  
  

**Workflow publishes notification event:**

- Publishes to NATS: `task.created`, `compliance.plan.created`, `risk.created`

- Notification Service sends alerts to assigned users

- Real-time notifications appear in User Panel

  

---

  

### **Step 8: Workflow Completion Summary**

  
  
  

## 📊 Single Workflow Configuration Example

  

**Workflow JSON Structure (simplified):**

```json

{

"name": "Vendor Import and Assessment",

"nodes": [

{

"type": "webhook",

"name": "Receive Vendor Data",

"parameters": {

"path": "vendor-import",

"httpMethod": "POST"

}

},

{

"type": "code",

"name": "Parse CSV/JSON",

"parameters": {

"jsCode": "// Parse incoming data..."

}

},

{

"type": "httpRequest",

"name": "Create Asset",

"parameters": {

"url": "http://asset-service:9000/api/assets",

"method": "POST"

}

},

{

"type": "httpRequest",

"name": "Trigger AI Assessment",

"parameters": {

"url": "https://workflow-service.digrc.com/webhook/ai-action",

"method": "POST"

}

},

{

"type": "httpRequest",

"name": "Create Risk",

"parameters": {

"url": "http://api-service:8080/api/risk",

"method": "POST"

}

},

{

"type": "httpRequest",

"name": "Create Compliance Plan",

"parameters": {

"url": "http://api-service:8080/api/compliance/plan",

"method": "POST"

}

},

{

"type": "httpRequest",

"name": "Create Tasks",

"parameters": {

"url": "http://api-service:8080/api/task",

"method": "POST"

}

},

{

"type": "nats",

"name": "Publish Events",

"parameters": {

"subject": "vendor.assessment.completed",

"message": "={{ $json }}"

}

}

]

}

```