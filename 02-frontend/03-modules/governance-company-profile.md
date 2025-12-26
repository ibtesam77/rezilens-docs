### Company Profile Module Documentation (Governance-Company-Profile-Module)

- Module path: `src/modules/app/governance/modules/company-profile`
- Parent module: `src/modules/app/governance`
- Base route: `/governance/company-profile`
- Menu id: `governance-company-profile`

## Directory

```text
src/modules/app/governance/modules/company-profile
├─ index.vue
└─ views
   ├─ company-info
   │  ├─ components
   │  │  ├─ CompanyCommercial.vue
   │  │  ├─ CompanyConfirmation.vue
   │  │  ├─ CompanyOperation.vue
   │  │  ├─ CompanyProfile.vue
   │  │  └─ UpdateCompanyModal.vue
   │  ├─ constants
   │  │  └─ industry.js
   │  └─ index.vue
   ├─ methodology
   │  ├─ components
   │  │  └─ AddMethodologyModal.vue
   │  └─ index.vue
   ├─ regulatory-compliance
   │  ├─ components
   │  │  └─ AddRegulatoryModal.vue
   │  └─ index.vue
   ├─ stakeholders
   │  ├─ components
   │  │  └─ AddStakeholderModal.vue
   │  └─ index.vue
   └─ technology
      ├─ components
      │  └─ AddTechnologyModal.vue
      └─ index.vue
```

## Purpose and Scope

Centralizes organization master data and related registries:

- Company information and context
- Stakeholders
- Regulatory compliance catalog
- Methodologies
- Technology inventory

Provides list views and creation/edit modals powered by:

- `API.governanceList({ type })`
- `API.memberList()` (Technology owners)
- `API.companyProfileUpdate(payload)` (Update Company wizard)

## Routes

- Base container renders nested views:
```5:7:src/modules/app/governance/modules/company-profile/index.vue
<template>
  <RouterView/>
</template>
```

- Governance registration with children and auth guards:
```13:49:src/modules/app/governance/router/routes.js
{
  path: "company-profile",
  name: "governance-company-profile",
  component: () => import("@/modules/app/governance/modules/company-profile/index.vue"),
  redirect: `${adminRoot}/governance/company-profile/company-info`,
  meta: { loginRequired: true, roles: [UserPermissions.MENU_SUB_GOVERNANCE_COMPANY_PROFILE] },
  children: [
    { path: "company-info", name: "governance-company-info", component: () => import("@/modules/app/governance/modules/company-profile/views/company-info/index.vue"), meta: { loginRequired: true, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_INFO] } },
    { path: "stakeholders", name: "governance-stakeholders", component: () => import("@/modules/app/governance/modules/company-profile/views/stakeholders/index.vue"), meta: { loginRequired: true, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_STAKEHOLDERS] } },
    { path: "regulations", name: "governance-regulations", component: () => import("@/modules/app/governance/modules/company-profile/views/regulatory-compliance/index.vue"), meta: { loginRequired: true, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_REGULATIONS] } },
    { path: "methodology", name: "governance-methodology", component: () => import("@/modules/app/governance/modules/company-profile/views/methodology/index.vue"), meta: { loginRequired: true, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_METHODOLOGY] } },
    { path: "technology", name: "governance-technology", component: () => import("@/modules/app/governance/modules/company-profile/views/technology/index.vue"), meta: { loginRequired: true, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_TECHNOLOGY] } },
  ]
}
```

## Menu Integration and Permissions

- Menu entries and roles:
```83:130:src/constants/menu.js
{
  id: "governance-company-profile",
  label: "menu.company-profile",
  to: `${adminRoot}/governance/company-profile`,
  roles: [UserPermissions.MENU_SUB_GOVERNANCE_COMPANY_PROFILE],
  subs: [
    { label: "menu.company-info", to: `${adminRoot}/governance/company-profile/company-info`, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_INFO] },
    { label: "menu.stakeholders", to: `${adminRoot}/governance/company-profile/stakeholders`, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_STAKEHOLDERS] },
    { label: "menu.regulations", to: `${adminRoot}/governance/company-profile/regulations`, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_REGULATIONS] },
    { label: "menu.methodology", to: `${adminRoot}/governance/company-profile/methodology`, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_METHODOLOGY] },
    { label: "menu.technology", to: `${adminRoot}/governance/company-profile/technology`, roles: [UserPermissions.MENU_CHILD_GOVERNANCE_COMPANY_TECHNOLOGY] },
  ]
}
```

- Required permissions:
  - `MENU_SUB_GOVERNANCE_COMPANY_PROFILE`
  - `MENU_CHILD_GOVERNANCE_COMPANY_INFO`
  - `MENU_CHILD_GOVERNANCE_COMPANY_STAKEHOLDERS`
  - `MENU_CHILD_GOVERNANCE_COMPANY_REGULATIONS`
  - `MENU_CHILD_GOVERNANCE_COMPANY_METHODOLOGY`
  - `MENU_CHILD_GOVERNANCE_COMPANY_TECHNOLOGY`

## Sections and Data Flow

### Company Info

- View: `views/company-info/index.vue`
- Data: `useUserStore().selectedCompany`
- Panels: Basic Info, Contact Info, Location Info, Contact Persons, Business Operations
- Lists: `useLists().contextFields`, `industryList`, `companySizeList`, `regionList`, `dataResidencyOptions`

Key fields from `selectedCompany.setting.general`:

- `company_profile.company_name | legal_entity_name | website | industry | company_size | billing_type`
- `company_profile.headquarters_country | headquarters_city | headquarters_address_line | regions[]`
- `data_residency`
- `company_contacts.{privacy_contact,primary_contact,security_contact}`
- `context[slug]` (rendered in Business Operations grid)

### Stakeholders

- View: `views/stakeholders/index.vue`
- Read: `API.governanceList({ type: 'stakeholders' })`
- Modal: `components/AddStakeholderModal.vue`
- Emits `update` to refresh via `execute()`

### Regulatory Compliance

- View: `views/regulatory-compliance/index.vue`
- Read: `API.governanceList({ type: 'regulatory_compliance' })`
- Modal: `components/AddRegulatoryModal.vue`

### Methodology

- View: `views/methodology/index.vue`
- Read: `API.governanceList({ type: 'methodology' })`
- Modal: `components/AddMethodologyModal.vue`
- Shows criticality, owner, used_for, provider, location, version

### Technology

- View: `views/technology/index.vue`
- Read: `API.governanceList({ type: 'technology' })`
- Options: `API.memberList()` (owners), `useGeneralStore().priorityList`
- Modal: `components/AddTechnologyModal.vue`
- Local options: `usedList` (Identity/Protect/Detect/Respond/Recover), `typeList` (Cloud/On-Prem)

## Update Company Modal (Wizard)

- Component path: `views/company-info/components/UpdateCompanyModal.vue`
- Type: multi-step wizard inside `Modal` with a stepper and controlled navigation

Steps and forms (ids used by submit button via `:form` binding):

1. Profile → `CompanyProfile.vue` (form id: `update_company_profile_form`)
2. Commercial → `CompanyCommercial.vue` (form id: `update_company_commercial_form`)
3. Operation → `CompanyOperation.vue` (form id: `update_company_operation_form`)
4. Confirmation → `CompanyConfirmation.vue` (form id: `update_company_confirmation_form`)

Internal state and events:

- `step: 1..4`
- `requestParams: object` accumulates merged data from all steps
- `update(partial)` merges data and advances step
- `handlePrev()` moves back one step; stepper allows jumping back but not forward
- `submit(payload)` augments with `company_id`, calls `API.companyProfileUpdate(payload)`, then closes and emits `update` for parent refresh (`userStore.init()`)

Validation and inputs:

- Forms use `vee-validate` with `useValidation()` helpers
- `CompanyProfile.vue` schema keys: `companyName, legalEntityName, industry, companySize, regions, headquartersCountry, headquartersCity, website`
- Static lists: `industryList`, `companySizeList`, `regionList`, `dataResidencyOptions`

UX notes:

- Primary button text toggles Next/Update on final step
- Cancel on step 1 closes modal; on later steps, Prev goes back
- Loading states managed via `@loading` from step components

Extending the wizard (add a step):

- Add a new entry to `formId` array and corresponding component import
- Render with a `v-show` block and add a label to the stepper
- Ensure the child emits `update(payload)` and optionally `loading`

## API Contracts

- Read lists: `API.governanceList({ type })` where `type ∈ { 'stakeholders', 'regulatory_compliance', 'methodology', 'technology' }`
  - Returns `{ data, isFetching, execute }`; list typically at `data.value?.data`

- Members list (Technology owners): `API.memberList()`
  - Members at `data.value?.data.list`

- Update company: `API.companyProfileUpdate(payload)`
  - Expected payload (aggregated):
    - `user_id` (from company)
    - `primaryFrameworks` (from company)
    - `package: { id, title, packageExpiry }`
    - Profile, Commercial, Operation fields merged from the step forms
    - `company_id` added at submit

## i18n

- All labels use `$t('...')`. When adding fields/steps:
  - Add keys to `src/locales/en.json` (and other locales)
  - Common keys used: `title.company-information`, `title.basicInfo`, `title.contactInfo`, `title.locationInfo`, `title.contactPersons`, `title.business-operations`, `button.update`, `button.next`, `button.prev`, `button.cancel`

## Development Guidelines

- Keep route `meta.roles` aligned with `src/constants/menu.js` and `src/utils/auth.roles.js`
- Use `BaseCard`, `BaseTable`, `BaseButton`, `Modal`, `VSelect`, and input components consistently
- Validate forms with `vee-validate` and `useValidation()`; prefer object/slug validations already defined
- After successful updates, trigger `userStore.init()` to refresh `selectedCompany`

### Adding a new section under Company Profile

1. Create `views/<section>/index.vue` (+ `components/` if needed)
2. Add a child route in `src/modules/app/governance/router/routes.js`
3. Add a menu item in `src/constants/menu.js` with role
4. Implement list + modal using the patterns above; if backed by `API.governanceList`, provide new `type`

## Navigation Summary

- `/governance/company-profile/company-info`
- `/governance/company-profile/stakeholders`
- `/governance/company-profile/regulations`
- `/governance/company-profile/methodology`
- `/governance/company-profile/technology`

## Per-Step Models (Wizard)

These are the models each wizard step manages/emits. Combine to form the final payload at confirmation.

### Step 1: Profile (`CompanyProfile.vue`)

- v-model: `requestParams`
```json
{
  "companyName": "",
  "legalEntityName": "",
  "industry": { "id": number, "title": string },
  "companySize": { "slug": string, "title": string },
  "regions": [ { "slug": string, "title": string } ],
  "dataResidency": { "slug": string, "title": string },
  "headquartersCountry": "",
  "headquartersCity": "",
  "headquartersAddressLine": "",
  "website": "https://"
}
```
- Validation: `nameValidation`, `generalTextValidation`, `generalObjectValidation`, `generalSlugObjectValidation`, `generalSlugListValidation`, `websiteValidation` (from `useValidation()`).
- Emits: `update(requestParams)`.

### Step 2: Commercial (`CompanyCommercial.vue`)

- v-model: `requestParams`
```json
{
  "officialEmail": "",
  "phone": "",
  "billingType": { "slug": string, "title": string },
  "vatTaxNo": "",
  "contacts": {
    "primary_contact": { "name": "", "email": "" },
    "security_contact": { "name": "", "email": "" },
    "privacy_contact": { "name": "", "email": "" }
  }
}
```
- Validation: `emailValidation`, `phone`, `generalSlugObjectValidation`, `generalTextValidation`.
- Emits: `update(requestParams)`.

### Step 3: Operations (`CompanyOperation.vue`)

- v-model: `requestParams` (mapped to `context` at emit)
```json
{
  "services_provided": "",
  "data_info_processed": "",
  "headquarters": "",
  "operational_facilities": "",
  "data_centres": "",
  "outsourced_operations": "",
  "external_data": "",
  "cloud_services_providers": "",
  "countries_data": "",
  "cyber_insurance_policy": ""
}
```
- Fields rendered dynamically from `useLists().contextFields` via `field.slug`.
- Emits: `update({ context: requestParams })`.

### Step 4: Confirmation (`CompanyConfirmation.vue`)

- Input props: `data` (the merged object from prior steps plus initial values from `UpdateCompanyModal`).
- Builds final payload:
```json
{
  "title": data.companyName,
  "industry_id": data.industry?.id,
  "user_id": data.user_id,
  "context": data.context,
  "general": {
    "company_profile": {
      "company_name": data.companyName,
      "legal_entity_name": data.legalEntityName,
      "industry": data.industry,
      "company_size": data.companySize,
      "regions": data.regions,
      "headquarters_country": data.headquartersCountry,
      "headquarters_city": data.headquartersCity,
      "headquarters_address_line": data.headquartersAddressLine,
      "website": data.website,
      "official_email": data.officialEmail,
      "phone": data.phone,
      "billing_type": data.billingType,
      "vat_tax_no": data.vatTaxNo
    },
    "company_contacts": data.contacts,
    "data_residency": data.dataResidency,
    "primary_frameworks": data.primaryFrameworks
  }
}
```
- Emits: `update(finalPayload)` which is sent by the modal via `API.companyProfileUpdate`.

## Other Sections' Modals (Add/Update Pattern)

The remaining Company Profile sections follow a consistent modal pattern for add/update:

- Stakeholders: `views/stakeholders/components/AddStakeholderModal.vue`
- Regulatory Compliance: `views/regulatory-compliance/components/AddRegulatoryModal.vue`
- Methodology: `views/methodology/components/AddMethodologyModal.vue`
- Technology: `views/technology/components/AddTechnologyModal.vue`

Usage pattern from section list views (index.vue):

- Open modal to add: set selected item to `null/undefined` and call `showModalById(...)`.
- Open modal to edit: set selected item shallow copy, then open.
- On modal close/update: emit `@update` to trigger `execute()` on the list composable to refresh.

Recommended modal interface:

- Props: `id` (string), optional entity prop (e.g., `stakeholder`, `regulatory`, `methodology`, `technology`), plus supporting lists as needed.
- Emits: `update` (after successful create/update), `close` (optional for cleanup).
- Behavior:
  - If entity prop present → edit mode; otherwise → create mode.
  - On submit, call respective API endpoint then emit `update`.
  - Consumer handles refresh via `execute()` and clears selection.

---

## Contributing

When contributing to this module:

1. Follow Vue 3 Composition API patterns
2. Maintain reactive state consistency
3. Update translation files for new UI elements
4. Write comprehensive validation logic
5. Ensure accessibility compliance (labels, contrast, keyboard nav)
6. Cover edge cases (empty states, loading, errors)
7. Update this documentation for new features

---

Last Updated: September 24, 2025  
Module Version: 1.0.0  
Maintained By: Javad Karimi



