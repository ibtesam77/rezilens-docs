# Company Module Documentation

## Overview
The **Company module** exists in two primary contexts within the platform:

1. **Admin Panel → Company & Package → Company → List**  
   - Focus: Centralized **company management** (CRUD, settings, contacts, frameworks, subscriptions).  
   - Supports package assignments and subscription tracking.  

2. **GRC Panel → Governance → Company Profile → Company Info**  
   - Focus: Company **profile management** (UI/UX driven form, profile updates, payload restructuring).  
   - Aligns with new governance model for company data.  

---

## Admin Panel: Company Management

### Directory
```
admin/company-package/company/list
```

### Features
- List all companies with extended profile & contact details.
- Manage company **frameworks**, **residency**, and **settings.general** structure.
- Assign or update a **Package** to a company:
  - Tracks subscription expiry.
  - Logs subscription history.
- Supports CRUD operations:
  - **Create** new company
  - **Update** company profile/settings
  - **Delete** company (with rollback capability)
  - **Read** company details

### API / Data Model
Company model update:
```json
{
  "id": 101,
  "title": "Example Company",
  "setting": {
    "general": {
      "profile": { ... },
      "contacts": [ ... ],
      "residency": "FI",
      "primary_frameworks": ["ISO27001", "GDPR"]
    }
  },
  "package_id": 12,
  "package_title": "Premium",
  "package_expired": "2026-01-01"
}
```

### Navigation (Router)
```javascript
/company-package/company/list
/company-package/company/member-list/:companyId/:companyName
```

---

## GRC Panel: Company Profile (Governance)

### Directory
```
grc/governance/company-profile/company-info
```

### Features
- Redesigned **UI/UX panel** for company information.
- Company info form includes:
  - Company name, legal entity, industry
  - Contacts
  - Frameworks
  - Profile data
- Submits data in **new payload format**.

### Payload Structure
```javascript
const payload = {
  user_id: props.company.user_id,
  primaryFrameworks: props.company.setting.general.primary_frameworks,
  package: {
    id: props.company.package_id,
    title: props.company.package_title,
    packageExpiry: props.company.package_expired,
  },
  title: props.data?.companyName,
  industry_id: props.data?.industry?.id ?? null,
  user_id: props.data?.user_id,
  context: { ... },
  general: { ... }
}
```

### Expected Behavior
- On **form submission**, payload matches new format.
- Data is stored/retrieved correctly.
- UI shows updated design and layout.

---

## Key Differences Between Panels

| Feature                     | Admin (Company Management)                  | GRC (Company Profile)                       |
|------------------------------|---------------------------------------------|---------------------------------------------|
| **Purpose**                 | CRUD + subscription/package management      | Profile management & payload restructuring  |
| **Focus**                   | Company + Package linkage                   | Company info UI/UX panel                    |
| **Directory**               | `company-package/company/list`              | `governance/company-profile/company-info`   |
| **Payload**                 | Extended `setting.general` JSON model       | Transformed payload for governance needs    |
| **User-visible changes**    | New section in Company & Package             | New UI/UX layout in profile panel           |

---

## Testing

### Admin Panel
1. Navigate: **Company & Package → Company → List**  
2. Verify company list shows profile, contacts, residency, frameworks.  
3. Assign package, check subscriptions and history.  
4. Confirm CRUD works with updated models.  

### GRC Panel
1. Navigate: **Governance → Company Profile → Company Info**  
2. Verify updated UI layout for form.  
3. Submit company details, ensure payload matches new structure.  
4. Validate correct storage and retrieval.  

---

## References
- Jira: **GD-1343** (Admin) & **GD-1415** (GRC)  
- Branches:  
  - `feature/GD-1343-online-sales`  
  - `feature/GD-1415-update-company-package`  
- Author: **Javad Karimi**  
- Date: 2025-08-31  
