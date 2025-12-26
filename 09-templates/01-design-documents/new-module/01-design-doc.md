# [Module Name] - Architecture, Domain Model & System Design Document and Specification

## Document Information

|Field|Value|
|---|---|
|Document Version|1.0|
|Created Date|[Date]|
|Last Updated|[Date]|
|Author(s)|[Names]|
|Reviewers|[Names]|
|Status|Draft/Review/Approved|

---

## 1. System Architecture


```mermaid
C4Context
    title System Context Diagram - [Module Name]
    
    Person(user, "End User", "Uses the application")
    Person(admin, "Administrator", "Manages the system")
    
    System(app, "[Module Name]", "Core application system")
    
    System_Ext(auth, "Authentication Service", "Handles user authentication")
    System_Ext(payment, "Payment Gateway", "Processes payments")
    System_Ext(email, "Email Service", "Sends notifications")
    System_Ext(analytics, "Analytics Platform", "Collects usage data")
    
    Rel(user, app, "Uses", "HTTPS")
    Rel(admin, app, "Manages", "HTTPS")
    
    Rel(app, auth, "Authenticates users", "HTTPS/API")
    Rel(app, payment, "Processes payments", "HTTPS/API")
    Rel(app, email, "Sends emails", "HTTPS/API")
    Rel(app, analytics, "Sends events", "HTTPS/API")
```



## 2. Domain Model

### 2.1 Domain Overview

[High-level description of the business domain and its key concepts]

### 2.2 Bounded Context Map

```mermaid
graph TB
    subgraph "Core Domain"
        A[User Management Context]
        B[Product Context]
        C[Order Context]
    end
    
    subgraph "Supporting Domains"
        D[Payment Context]
        E[Notification Context]
        F[Analytics Context]
    end
    
    subgraph "Generic Subdomains"
        G[Authentication]
        H[Logging]
        I[File Storage]
    end
    
    A -.-> G
    B --> C
    C --> D
    C --> E
    B -.-> F
```

### 2.3 Domain Entities

#### 2.3.1 Core Entities

##### Entity: [EntityName]

```typescript
interface [EntityName] {
  id: EntityId;
  // Core attributes
  name: string;
  status: EntityStatus;
  
  // Value objects
  metadata: EntityMetadata;
  
  // Relationships
  relatedEntityId?: RelatedEntityId;
  
  // Audit fields
  createdAt: DateTime;
  updatedAt: DateTime;
  createdBy: UserId;
}

enum EntityStatus {
  ACTIVE = "active",
  INACTIVE = "inactive",
  PENDING = "pending"
}
```

**Business Rules:**

- Rule 1: [Description]
- Rule 2: [Description]
- Rule 3: [Description]

**Invariants:**

- [Entity must always satisfy condition X]
- [Entity cannot exist without property Y]

##### Value Objects

```typescript
interface EntityMetadata {
  tags: string[];
  category: CategoryType;
  priority: Priority;
}

interface Address {
  street: string;
  city: string;
  postalCode: string;
  country: CountryCode;
}
```

### 2.4 Domain Services

#### Service: [DomainServiceName]

```typescript
interface [DomainServiceName] {
  // Core business operations
  performBusinessOperation(
    entity: Entity,
    criteria: OperationCriteria
  ): Promise<OperationResult>;
  
  // Business rule validation
  validateBusinessRules(entity: Entity): ValidationResult;
  
  // Domain calculations
  calculateBusinessMetric(
    entities: Entity[]
  ): BusinessMetric;
}
```

### 2.5 Aggregates

#### Aggregate: [AggregateName]

```mermaid
classDiagram
    class AggregateRoot {
        +EntityId id
        +performAction()
        +validateInvariants()
        +getDomainEvents()
    }
    
    class ChildEntity1 {
        +EntityId id
        +property1: string
    }
    
    class ChildEntity2 {
        +EntityId id
        +property2: number
    }
    
    AggregateRoot "1" o-- "*" ChildEntity1 : has
    AggregateRoot "1" o-- "*" ChildEntity2 : has
```

**Aggregate Boundaries:**

- [Description of what belongs in this aggregate]
- [Consistency boundaries and transaction scope]

**Domain Events:**

- `[EventName]Created`
- `[EventName]Updated`
- `[EventName]StatusChanged`

### 2.6 Repositories

```typescript
interface [EntityName]Repository {
  // Basic CRUD
  save(entity: Entity): Promise<void>;
  findById(id: EntityId): Promise<Entity | null>;
  findAll(criteria?: SearchCriteria): Promise<Entity[]>;
  delete(id: EntityId): Promise<void>;
  
  // Domain-specific queries
  findByBusinessCriteria(
    criteria: BusinessCriteria
  ): Promise<Entity[]>;
  
  // Aggregate operations
  saveWithChildren(
    aggregate: AggregateRoot
  ): Promise<void>;
}
```

---



## 3. Data Architecture

### 3.1 Logical Data Model

```mermaid
erDiagram
    USER {
        uuid id PK
        string email UK
        string first_name
        string last_name
        string password_hash
        enum status
        timestamp created_at
        timestamp updated_at
    }
    
    PROFILE {
        uuid id PK
        uuid user_id FK
        string display_name
        text bio
        string avatar_url
        json metadata
        timestamp created_at
        timestamp updated_at
    }
    
    PRODUCT {
        uuid id PK
        string name
        text description
        decimal price
        string currency
        enum status
        json specifications
        timestamp created_at
        timestamp updated_at
        uuid created_by FK
    }
    
    ORDER {
        uuid id PK
        uuid user_id FK
        string order_number UK
        enum status
        decimal total_amount
        string currency
        timestamp order_date
        timestamp created_at
        timestamp updated_at
    }
    
    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        integer quantity
        decimal unit_price
        decimal total_price
        timestamp created_at
    }
    
    USER ||--|| PROFILE : has
    USER ||--o{ ORDER : places
    USER ||--o{ PRODUCT : creates
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : included_in
```

### 3.2 Physical Data Model

#### Table Specifications

##### users

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'suspended')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);
CREATE INDEX idx_users_created_at ON users(created_at);
```


**OpenAPI (Swagger) Contract for Core Endpoints**


```yaml
openapi: 3.1.0
info:
  title: TPRM Platform API
  version: v1
paths:
  /v1/vendors:
    post:
      summary: Create a new vendor
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/VendorCreateRequest'
      responses:
        '201':
          description: Vendor created successfully
          headers:
            Location:
              schema:
                type: string
                format: uri
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/VendorResponse'
    get:
      summary: List and search vendors
      parameters:
        - name: name
          in: query
          schema:
            type: string
        - name: riskLevel
          in: query
          schema:
            type: string
            enum: [LOW, MEDIUM, HIGH]
      responses:
        '200':
          description: A list of vendors matching the criteria
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/VendorSummary'
  /v1/vendors/{vendorId}:
    get:
      summary: Get detailed information about a specific vendor
      responses:
        '200':
          description: Detailed vendor information
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/VendorResponse'
        '404':
          $ref: '#/components/responses/NotFound'
  /v1/assessments/templates:
    post:
      summary: Create a new assessment template
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AssessmentTemplateCreate'
      responses:
        '201':
          description: Template created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AssessmentTemplateResponse'
components:
  schemas:
    VendorCreateRequest:
      type: object
      required: [name, legalEntityId]
      properties:
        name:
          type: string
        legalEntityId:
          type: string
        businessClassification:
          type: string
        riskProfile:
          $ref: '#/components/schemas/RiskProfileInput'
    VendorResponse:
      type: object
      allOf:
        - $ref: '#/components/schemas/VendorSummary'
        - properties:
            relationshipDetails:
              $ref: '#/components/schemas/RelationshipDetails'
            complianceStatus:
              $ref: '#/components/schemas/ComplianceStatus'
            lastAssessedAt:
              type: string
              format: date-time
    VendorSummary:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        status:
          type: string
          enum: [ONBOARDING, ACTIVE, TERMINATED]
    AssessmentTemplateCreate:
      type: object
      required: [name, frameworkId]
      properties:
        name:
          type: string
        frameworkId:
          type: string
        questions:
          type: array
          items:
            $ref: '#/components/schemas/QuestionDefinition'
    AssessmentTemplateResponse:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
        frameworkId:
          type: string
        createdAt:
          type: string
          format: date-time
  responses:
    NotFound:
      description: The specified resource was not found
```


**AsyncAPI Events for Asynchronous Workflows**


```yaml
asyncapi: '3.0.0'
info:
  title: TPRM Platform Events
  version: v1
channels:
  assessment.submitted:
    publish:
      summary: An assessment has been submitted by a vendor.
      message:
        payload:
          type: object
          required: [assessmentId, vendorId]
          properties:
            assessmentId:
              type: string
            vendorId:
              type: string
  evidence.ingested:
    publish:
      summary: New evidence has been uploaded for an assessment.
      message:
        payload:
          type: object
          required: [evidenceId, assessmentId, fileId, mimeType]
          properties:
            evidenceId:
              type: string
            assessmentId:
              type: string
            fileId:
              type: string
            mimeType:
              type: string
  risk.scored:
    publish:
      summary: A risk score has been calculated for an assessment.
      message:
        payload:
          type: object
          required: [assessmentId, riskScore]
          properties:
            assessmentId:
              type: string
            riskScore:
              type: number
              minimum: 0
              maximum: 100
```

**JSON Schemas for Data Structures**

The JSON Schemas define the structure of the data payloads used in the OpenAPI and AsyncAPI specifications. Here are schemas for a `Vendor`, an `AssessmentTemplate`, and a `RiskRegister`.

Vendor Schema (`#/components/schemas/Vendor`):
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["id", "name"],
  "properties": {
    "id": {"type": "string"},
    "name": {"type": "string"},
    "legalEntityId": {"type": "string"},
    "status": {"$ref": "#/components/schemas/VendorStatus"},
    "riskProfile": {"$ref": "#/components/schemas/RiskProfile"},
    "compliance": {"$ref": "#/components/schemas/ComplianceInformation"}
  },
  "components": {
    "schemas": {
      "VendorStatus": {"enum": ["ONBOARDING", "ACTIVE", "TERMINATED"]},
      "RiskProfile": {
        "type": "object",
        "properties": {
          "level": {"enum": ["LOW", "MEDIUM", "HIGH"]},
          "criteriaMet": {"type": "boolean"}
        }
      },
      "ComplianceInformation": {
        "type": "object",
        "properties": {
          "soc2": {"$ref": "#/components/schemas/FrameworkCompliance"},
          "dora": {"$ref": "#/components/schemas/FrameworkCompliance"}
        }
      },
      "FrameworkCompliance": {
        "type": "object",
        "properties": {
          "status": {"enum": ["PASSED", "FAILED", "PENDING"]},
          "reportUrl": {"type": "string", "format": "uri"},
          "expiryDate": {"type": "string", "format": "date"}
        }
      }
    }
  }
}
```

Assessment Template Schema (`#/components/schemas/AssessmentTemplate`):
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["id", "questions"],
  "properties": {
    "id": {"type": "string"},
    "name": {"type": "string"},
    "frameworkId": {"type": "string"},
    "questions": {
      "type": "array",
      "items": {"$ref": "#/components/schemas/Question"}
    }
  },
  "components": {
    "schemas": {
      "Question": {
        "type": "object",
        "required": ["questionText", "answerType"],
        "properties": {
          "questionText": {"type": "string"},
          "answerType": {"enum": ["TEXT", "BOOLEAN", "MULTIPLE_CHOICE"]},
          "options": {
            "type": "array",
            "items": {"type": "string"},
            "minItems": 2
          },
          "validationRegex": {"type": "string"}
        }
      }
    }
  }
}
```

**State Machines for Core Workflows**

State machines provide a clear, visual representation of the business logic for complex processes like the vendor lifecycle and assessment workflow. They are invaluable for communicating the intended behavior to all stakeholders and for generating automated tests.

**Vendor Lifecycle State Machine:**
```mermaid
stateDiagram-v2
    [*] --> Onboarding : Initiated via API
    Onboarding --> Active : VendorSubmittedEvidence and Compliant
    Onboarding --> Terminated : ManuallyTerminated
    Active --> ReassessmentNeeded : RiskScoreAboveThreshold
    Active --> Terminated : TerminationInitiated
    ReassessmentNeeded --> Onboarding : AssessmentSubmitted
    Terminated --> [*] : FinalizedAfterExitPeriod
```

**Assessment Workflow State Machine:**
```mermaid
stateDiagram-v2
    Created --> Assigned : AdminAssignsToVendor
    Assigned --> Submitted : VendorSubmitsAnswers
    Submitted --> InReview : AdminStartsReview
    InReview --> Closed : AdminClosesAssessment
    Closed --> Reopened : RiskRequiresAttention
    state Reopened {
        Closed --> Submitted : VendorProvidesAdditionalEvidence
    }
```


## 4. WBS


**Defining Epics**

Based on the system's functional decomposition, the project can be organized into the following six key epics. These epics encapsulate a body of related functionality and can be delivered incrementally.

| Epic | Description | Key Artifacts & Deliverables |
| :--- | :--- | :--- |
| **Vendor Directory** | Manage the entire lifecycle of a vendor, from initial intake and classification to offboarding and termination. | `Vendor` domain model, `/vendors` API endpoint, vendor lifecycle state machine, vendor onboarding checklist UI component. |
| **Assessment Engine** | Define, assign, and manage the execution of risk assessments against various frameworks (SOC 2, NIS2, DORA). | `AssessmentTemplate` and `Assessment` domain models, assessment creation/editing UI, dynamic questionnaire rendering logic. |
| **Evidence Automation** | Automate the collection, ingestion, and verification of evidence from vendors and through integrations. | Evidence submission UI, evidence storage mechanism (object store), integration with mock services for external data sources. |
| **Risk Register** | Continuously score vendor risk, track open issues, and provide a centralized dashboard for risk analysis. | `Risk` domain model, risk scoring algorithm, risk dashboard UI with charts and filters. |
| **Reporting & Compliance** | Generate audit-ready reports, track KPIs, and visualize the organization's third-party risk posture. | Pre-built compliance reports (SOC 2, DORA), custom report builder UI, integration with Grafana/OpenTelemetry for metrics. |
| **Platform Administration** | Provide administrative functions for super-users to manage the platform, including users, roles, and configurations. | User management UI, RBAC configuration, system settings dashboard. |

**Breaking Down Epics into Stories**

Each epic is further broken down into user stories using the INVEST acronym (Independent, Negotiable, Valuable, Estimable, Small, Testable). The Definition of Ready (DoR) and Definition of Done (DoD) are established to ensure clarity and quality.

Example Story: `As a Procurement Manager, I want to create a new vendor record so that I can begin the onboarding process.`

*   

## 5. Security Architecture

### 5.1 Security Model

```mermaid
graph TB
    subgraph "Security Layers"
        A[Network Security]
        B[Application Security]
        C[Data Security]
        D[Infrastructure Security]
    end
    
    subgraph "Authentication & Authorization"
        E[JWT Tokens]
        F[Role-Based Access Control]
        G[OAuth 2.0 / OIDC]
    end
    
    subgraph "Data Protection"
        H[Encryption at Rest]
        I[Encryption in Transit]
        J[Data Masking]
        K[Audit Logging]
    end
    
    A --> B
    B --> C
    C --> D
    
    B --> E
    B --> F
    B --> G
    
    C --> H
    C --> I
    C --> J
    C --> K
```

### 5.2 Security Controls

#### Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API Gateway
    participant Auth Service
    participant Core Service
    
    User->>Frontend: Login Request
    Frontend->>API Gateway: POST /auth/login
    API Gateway->>Auth Service: Validate Credentials
    Auth Service-->>API Gateway: JWT Token + Refresh Token
    API Gateway-->>Frontend: Authentication Response
    Frontend->>Frontend: Store Tokens
    
    Frontend->>API Gateway: API Request + JWT
    API Gateway->>API Gateway: Validate JWT
    API Gateway->>Core Service: Forward Request
    Core Service-->>API Gateway: Response
    API Gateway-->>Frontend: API Response
```

#### 5.3 Authorization Matrix

|Role|Users|Products|Orders|Admin|
|---|---|---|---|---|
|Guest|Read (public)|Read (public)|None|None|
|User|Read (own)|Read, Create|Read (own), Create|None|
|Moderator|Read (all)|Read, Update|Read (all)|Read|
|Admin|Full|Full|Full|Full|

---



## 6. Appendices

### 6.1 Glossary

|Term|Definition|
|---|---|
|**Aggregate**|A cluster of domain objects treated as a single unit|
|**Bounded Context**|Explicit boundary within which a domain model applies|
|**Domain Event**|Something that happened in the domain that domain experts care about|
|**Value Object**|Object that describes some characteristic or attribute but has no identity|

---

**Document Status**

- ☐ Technical Review
- ☐ Security Review
- ☐ Architecture Review
- ☐ Stakeholder Approval
- ☐ Final Approval

**Next Review Date**: [Date + 6 months]