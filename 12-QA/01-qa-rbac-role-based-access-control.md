#  🔐 Role-Based Access Control Architecture Overview


## 📊 System Overview

| Metric | Count | Description |
|--------|-------|-------------|
| **Total User Roles** | 12 | Number of distinct user roles |
| **Total Permissions Types** | 15 | Number of distinct permission types |
| **Role-Permission Mappings** | 180+ | Unique role-permission mappings |



---

## 🏗️ RBAC Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  👥 Users  →  👤 Roles  →  🔑 Permissions  →  📦 Resources    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘

Each User is assigned to Roles → Each Role has Permissions → 
Permissions control access to Resources
```


---

## 🔺 Organizational Role Hierarchy

```
                    ╔═══════════════════════════════════╗
                    ║     System Admin                  ║
                    ║     (Full Access)                 ║
                    ╚═══════════════════════════════════╝
                                 ▲
                                 │
                ╔═══════════════════════════════════════════╗
                ║  Company Admin & Managers                 ║
                ║  (Manager-Level Access)                   ║
                ╚═══════════════════════════════════════════╝
                                 ▲
                                 │
          ╔═══════════════════════════════════════════════════════╗
          ║    Officers & Specialists                            ║
          ║    (Operational Access)                              ║
          ╚═══════════════════════════════════════════════════════╝
                                 ▲
                                 │
                      ╔═══════════════════════╗
                      ║  System Member        ║
                      ║  (Limited Access)     ║
                      ╚═══════════════════════╝
```

⚠️ **Data Source:** NOT from actual DiGRC platform - This is a visualization/structure created for clarity

---

## 👥 12 User Roles

| Role | Level | Responsibility |
|------|-------|-----------------|
| **System Admin** | Executive | Full system administrator with all permissions |
| **Company Admin** | Executive | Company-level administrator |
| **Governance Manager** | Manager | Manages governance policies and compliance |
| **Assessment Manager** | Manager | Manages assessments and evaluations |
| **Compliance Manager** | Manager | Manages compliance activities |
| **Risk Manager** | Manager | Manages risk strategies and frameworks |
| **Audit Manager** | Manager | Manages audit activities |
| **Assessment Officer** | Officer | Executes assessment tasks |
| **Compliance Officer** | Officer | Executes compliance tasks |
| **Risk Officer** | Officer | Executes risk management tasks |
| **Auditor** | Officer | Performs audit tasks |
| **System Member** | User | Basic system user with limited access |



---

## 🔑 15 Permission Types

### CRUD Operations
- **Create (C)** - Can create new records
- **Read/View (R)** - Can view/read records
- **Update/Edit (U)** - Can modify existing records
- **Delete (D)** - Can delete records

### Data Operations
- **Export (E)** - Can export data
- **Import (I)** - Can import data
- **Archive (AR)** - Can archive records

### Workflow
- **Approve (A)** - Can approve actions/requests
- **Review (RV)** - Can review actions/requests
- **Submit (S)** - Can submit for approval

### Administrative
- **Manage Users (MU)** - Can manage user accounts
- **Manage Roles (MR)** - Can manage roles and permissions

### Reporting
- **View Reports (VR)** - Can view generated reports
- **Generate Reports (GR)** - Can generate new reports

### Content
- **Publish (P)** - Can publish content



---

## 📦 System Resources

### Core Modules
- **Frameworks Module** - GRC compliance frameworks management
- **Governance Module** - Governance and organizational structure
- **Risk Module** - Risk management and analysis

### Key Features
- **Marketplace** - Browse compliance frameworks and controls
- **Risk Register** - Risk register management
- **Asset Inventory** - Asset management and inventory
- **Audit Reports** - Audit reporting and analysis
- **Compliance Dashboard** - Compliance status dashboard
- **Policy Management** - Organization policies and procedures



---

## ⚙️ How RBAC Works

### Step-by-Step Process

#### **1️⃣ User Assignment**
A user is assigned one or multiple roles based on their job function and responsibilities within the organization.

#### **2️⃣ Role Definition**
Each role is configured with specific permissions and resource access levels. Roles act as a collection of permissions that define what users can do.

#### **3️⃣ Permission Enforcement**
When a user attempts an action, the system checks all roles assigned to that user to determine if they have the required permission (Create, Read, Update, Delete, etc.).

#### **4️⃣ Resource Access**
Users can only access resources that their assigned roles allow. Resources are protected and checked against the user's permissions.

#### **5️⃣ Audit & Logging**
All access attempts (successful and failed) are logged for security and compliance purposes, creating an audit trail.

⚠️ **Data Source:** Process flow - conceptual framework (NOT specific to DiGRC)

---

## 📋 Role Responsibility Matrix

### Administrative Roles (Full Control)
```
System Admin
├─ All Permissions (C, R, U, D, E, I, A, RV, S, MU, MR, etc.)
├─ All Resources
└─ System Configuration & Management

Company Admin
├─ Most Permissions (except system-wide configuration)
├─ Company-level resources
└─ User and role management within company
```

### Manager Roles (Strategic Control)
```
Governance Manager
├─ Framework management and compliance
├─ Policy creation and updates
├─ Role and responsibility assignment
└─ Strategic planning

Assessment Manager
├─ Assessment planning and execution
├─ Risk assessments
├─ Control evaluations
└─ Assessment reporting

Compliance Manager
├─ Compliance program management
├─ Regulatory tracking
├─ Compliance reporting
└─ Policy distribution

Risk Manager
├─ Risk strategy definition
├─ Risk appetite setting
├─ Risk register management
└─ KRI monitoring

Audit Manager
├─ Audit planning and scheduling
├─ Audit execution oversight
├─ Audit report generation
└─ Audit trail review
```

### Officer Roles (Operational Execution)
```
Assessment Officer
├─ Read/Create assessment records
├─ Evidence collection
├─ Task execution
└─ Limited reporting

Compliance Officer
├─ Read/Create compliance records
├─ Policy acknowledgment tracking
├─ Compliance task execution
└─ Evidence submission

Risk Officer
├─ Read/Create risk records
├─ Risk tracking
├─ Treatment monitoring
└─ KRI data entry

Auditor
├─ Read audit records
├─ Evidence review
├─ Audit observations
└─ Audit report review
```

### User Role (Limited Access)
```
System Member
├─ Read-only access to assigned resources
├─ View personal tasks
├─ Submit assigned work
└─ Basic system navigation
```


---

## 🔐 Security Principles

### 1. **Principle of Least Privilege**
Users are granted only the minimum permissions necessary to perform their job functions.

### 2. **Separation of Duties**
Critical functions are divided among different roles to prevent conflicts of interest and fraud.

### 3. **Role-Based Access Control**
Access is controlled through roles, making management scalable and maintainable.

### 4. **Audit Trail**
All access and modifications are logged for compliance and security auditing.

### 5. **Regular Review**
Roles and permissions should be reviewed regularly to ensure they remain appropriate.

⚠️ **Data Source:** Best practices framework (NOT specific to DiGRC)

---

## 📊 Access Matrix Summary

### Resource Access by Role Type

| Resource | System Admin | Managers | Officers | Members |
|----------|-------------|----------|----------|---------|
| Frameworks Module | CRUD | CRUD | R | R |
| Governance Module | CRUD | CRUD | R | R |
| Risk Module | CRUD | CRUD | R/U | R |
| Risk Register | CRUD | CRUD | CRUD | R |
| Asset Inventory | CRUD | CRUD | R | R |
| Audit Reports | CRUD | CRUD | R | R |
| Compliance Dashboard | CRUD | CRUD | R | R |
| Policy Management | CRUD | CRUD | R | R |

**Legend:**
- **CRUD** = Create, Read, Update, Delete (Full Access)
- **R** = Read Only
- **U** = Read & Update
- **R/U** = Read or Update (depending on specific role)


**Document Status:**  Version  
**Last Updated:** November 2025  