# Package Module Documentation

## Overview
The **Package module** manages subscription offerings, package attributes, and history tracking.  
It is integrated in the **Admin Panel** under *Company & Package → Package*, and indirectly linked with the **GRC Panel** through assigned company packages.

---

## Admin Panel: Package Management

### Directory
```
admin/company-package/package/list
```

### Features
- List all available packages with extended attributes.
- Manage package attributes such as:
  - **user_limit**
  - **storage**
  - **support**
  - **real_compliance**
  - **promo_offer**
  - **ai_addon**
  - **description**
- Assign or update packages for companies.
- Track subscriptions and expiration dates.
- View history of package changes (audit log).

### API / Data Model
Package model update:
```json
{
  "id": 12,
  "title": "Premium",
  "user_limit": 100,
  "storage": "1TB",
  "support": "24/7",
  "real_compliance": true,
  "promo_offer": "Q4-2025",
  "ai_addon": true,
  "description": "Premium package with AI features",
  "created_at": "2025-08-31",
  "updated_at": "2025-09-01"
}
```

### Navigation (Router)
```javascript
/company-package/package/list
/company-package/package/subscriptions
/company-package/package/history
```

---

## GRC Panel: Company Profile (Package Usage)

### Directory
```
grc/governance/company-profile/company-info
```

### Features
- Companies in GRC panel are linked to assigned **packages**.
- Package info appears as part of the company payload.
- Exposed package data includes:
  - ID
  - Title
  - Expiration date

### Payload Structure (excerpt)
```javascript
const payload = {
  package: {
    id: props.company.package_id,
    title: props.company.package_title,
    packageExpiry: props.company.package_expired,
  }
}
```

---

## Key Differences Between Panels

| Feature                     | Admin (Package Management)                   | GRC (Company Profile)                   |
|------------------------------|---------------------------------------------|-----------------------------------------|
| **Purpose**                 | CRUD, subscriptions, history of packages    | Display assigned package in profile     |
| **Focus**                   | Standalone package entity                   | Company payload integration             |
| **Directory**               | `company-package/package/list`              | `governance/company-profile/company-info` |
| **Attributes**              | Extended attributes (limits, storage, etc.) | Limited (id, title, expiry)             |
| **User-visible changes**    | New menu with list, subscriptions, history  | Shown in company info panel             |

---

## Testing

### Admin Panel
1. Navigate: **Company & Package → Package → List**  
2. Verify package list shows extended attributes.  
3. Create/update package, confirm attributes persist.  
4. Assign package to company, verify subscriptions.  
5. Check history log reflects changes.  

### GRC Panel
1. Navigate: **Governance → Company Profile → Company Info**  
2. Verify package section shows ID, title, and expiry.  
3. Update assigned package from Admin panel, confirm reflected in GRC panel.  

---

## References
- Jira: **GD-1343** (Admin) & **GD-1415** (GRC)  
- Branches:  
  - `feature/GD-1343-online-sales`  
  - `feature/GD-1415-update-company-package`  
- Author: **Javad Karimi**  
- Date: 2025-09-01  
