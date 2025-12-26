## Maturity Module — User Manual

Author: Javad Karimi  |  Date: 2025-09-30  |  Version: 1.0

### Overview
The Maturity Module helps you measure, manage, and improve organizational maturity against selected frameworks. It provides an overview with benchmarks and KPIs, and an assessment workspace to run domain/control-level evaluations, assign responsibilities, and track progress to completion.

### Who can use this
- Users with access to the Maturity section.
- Additional permissions may be required to initiate assessments or finalize results.
- Role-based access controls determine visibility and available actions.

### Sections
- **Overview**: High-level KPIs, charts, and benchmark comparisons across frameworks and domains.
- **Assessment**: Operational workspace to initiate projects, assess domains/controls, assign team members, and track completion.

### Navigation Menu
The maturity module is accessible through the main navigation menu:

- **Assessment** (Main Menu)
  - **Maturity** (Sub Menu)
    - **Overview** - KPI cards, progress, benchmark and score charts
    - **Assessment** - Create and manage maturity assessment projects

### Overview
Provides KPIs and charts summarizing overall maturity posture and trend.

- **Top Boxes**: Key maturity KPIs (overall score, assessed domains, open items, implemented plans).
- **Maturity Charts**: Radar and bar charts summarizing posture.
- **Domain Score**: Domain-level scores and strongest domains.
- **Benchmark**: Compare posture against selected benchmarks.
- **Progress**: Track assessment progress over time.

### Assessment
Plan and execute maturity assessments for frameworks and domains.

- **Initiation**
  - Create new maturity project/plan
  - Select framework/model and scope
  - Assign project manager and team

- **Domain/Control Assessment**
  - Filter by domain and view related controls/items
  - Record answers/scores and evidence
  - Re-assign items as needed

- **Dashboard**
  - Project dashboard with KPIs and progress

- **Completion**
  - Finalize project when complete
  - Generate results for reporting

### Best Practices
- Define clear scope and stakeholders before initiation.
- Maintain evidence and rationale for each score.
- Review anomalies and low-scoring domains periodically.

### Troubleshooting
- **Missing domains/controls**: Verify active framework selection and project setup.
- **Cannot finalize**: Ensure all mandatory items are assessed and approvals are in place.

### Data and Access
Views and actions respect user roles and the active framework context. Historical projects remain accessible according to permissions.

### Technical Reference (for Developers)

#### Directory Structure
```
src/modules/app/assessment/maturity/
├── index.vue                           # Maturity module wrapper
├── components/
│   ├── benchmark/
│   │   └── BenchmarkChart.vue
│   ├── compliance/
│   │   └── ComplianceAnalysis.vue
│   ├── control/
│   │   └── Control.vue
│   ├── maturity/
│   │   ├── MaturityBarChart.vue
│   │   ├── MaturityPosture.vue
│   │   └── MaturityRadarChart.vue
│   ├── overview/
│   │   ├── DomainScoreChart.vue
│   │   ├── OverviewSection.vue
│   │   ├── ProgressSection.vue
│   │   ├── ScoreChartBar.vue
│   │   └── StrongestChartBar.vue
│   ├── priorities/
│   │   ├── DomainDetailModal.vue
│   │   └── DomainsKanban.vue
│   ├── remediation/
│   │   └── RemediationStatus.vue
│   ├── ResultText.vue
│   └── TopBoxes.vue
└── views/
    ├── overview/
    │   ├── components/
    │   │   └── TopBoxes.vue
    │   └── index.vue
    └── assessment/
        ├── components/
        │   ├── assignment/
        │   │   ├── index.vue
        │   │   └── ReAssignModal.vue
        │   ├── dashboard/
        │   │   └── index.vue
        │   ├── domain/
        │   │   ├── FilterSection.vue
        │   │   └── index.vue
        │   ├── InitiationFrameworkModal.vue
        │   └── NewMaturityModal.vue
        └── index.vue
```

#### Data Models and Interfaces (conceptual)
```typescript
// Maturity overview KPI box
export interface MaturityKpiBox {
  key: string;            // e.g., "overall_score", "assessed_domains"
  value: number | string; // numeric or text value
}

// Domain score summary
export interface DomainScore {
  id: number;
  title: string;
  score: number;          // 0..100
}

// Maturity project (assessment plan)
export interface MaturityProject {
  id: number;
  framework_id: number;
  title: string;
  manager_name?: string;
  time_frequency?: string;
  time_start?: string;    // ISO date
  time_end?: string;      // ISO date
  objective?: string;
}

// Task/Item for assessment
export interface MaturityItem {
  id: number;
  domain_id: number;
  control_id?: number;
  title: string;
  answer_int: number | null;  // 0 | 50 | 100 | null
  assignees: Array<{id: number; name: string}>;
  due_date?: string;
  priority?: 'low' | 'medium' | 'high';
}
```

#### Routes (from `src/modules/app/assessment/router/routes.js`)
```javascript
{
  id: "maturity",
  label: "menu.maturity",
  to: `${adminRoot}/assessment/maturity`,
  roles: [UserPermissions.MENU_SUB_ASSESSMENT_MATURITY],
  subs: [
    { label: "menu.overview", to: `${adminRoot}/assessment/maturity/overview`, roles: [UserPermissions.MENU_CHILD_ASSESSMENT_MATURITY_OVERVIEW] },
    { label: "menu.assessment", to: `${adminRoot}/assessment/maturity/assessment`, roles: [UserPermissions.MENU_CHILD_ASSESSMENT_MATURITY_ASSESSMENT] },
  ]
}
```

#### Services / APIs (from `@/services/API.js`)
- `API.maturityOverviewDashboard(payload)`
- `API.maturityReportDashboard(payload)`
- `API.maturityProject(payload)`
- `API.maturityProjectBoard(payload)`
- `API.maturityProjectDomain()`
- `API.maturityProjectModel(payload)`
- `API.maturityProjectSetup(payload)`
- `API.maturityAddNew(payload)`
- `API.maturityFinalize()`
- `API.maturityCompletedFrameworks()`

Typical payloads:
```json
{
  "framework_id": [12],
  "domain_id": [304],
  "page": 1,
  "limit": 1000
}
```

Example requests and responses:

- Overview dashboard
```json
// Request: POST maturity/overview/dashboard
{
  "framework_id": [12]
}

// Response (shape)
{
  "data": {
    "box": [
      {"key": "overall_score", "value": 68},
      {"key": "assessed_domains", "value": 14},
      {"key": "open_items", "value": 23}
    ],
    "domain_score": [
      {"id": 301, "title": "Access Control", "score": 72},
      {"id": 302, "title": "Asset Management", "score": 63}
    ],
    "chart": {
      "radar": {"domains": [/* ... */]},
      "bar": {"domains": [/* ... */]}
    }
  }
}
```

- Project add
```json
// Request: POST maturity/plan/add
{
  "framework_id": 12,
  "title": "FY25 ISO 27001 Maturity",
  "manager_id": 7,
  "time_start": "2025-01-01",
  "time_end": "2025-03-31",
  "objective": "Baseline maturity and identify improvements"
}

// Response (shape)
{
  "data": {"id": 101, "status": "created"}
}
```

- Project board
```json
// Request: POST maturity/project/board
{
  "framework_id": 12,
  "domain_id": [301, 302],
  "page": 1,
  "limit": 1000
}

// Response (shape)
{
  "data": {
    "items": [
      {
        "id": 201,
        "title": "Access Control Policy",
        "answer_int": 50,
        "domain_id": 301,
        "assignees": [{"id": 7, "name": "Alex"}],
        "due_date": "2025-02-15",
        "priority": "high"
      }
    ]
  }
}
```

Sample cURL:
```bash
curl -X POST "$BASE_URL/maturity/overview/dashboard" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"framework_id": [12]}'

curl -X POST "$BASE_URL/maturity/plan/add" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "framework_id": 12,
    "title": "FY25 ISO 27001 Maturity",
    "manager_id": 7
  }'
```

#### Code Samples

- Overview dashboard fetch (excerpt from `views/overview/index.vue`):
```javascript
import API from "@/services/API.js";
import {ref} from "vue";

const filters = ref({ framework_id: [] });
const {data: overview, isFetching, onFetchResponse} = API.maturityOverviewDashboard(filters.value);

onFetchResponse(() => {
  // handle overview.value?.data
});
```

- Assessment project initialization (excerpt from `views/assessment/index.vue`):
```javascript
import API from "@/services/API.js";
import {shallowRef} from "vue";

const newProject = shallowRef(null);
async function createProject(payload){
  await API.maturityAddNew(payload);
}
```

- Domain list and scoring (excerpt from `views/assessment/components/domain/index.vue`):
```javascript
import API from "@/services/API.js";
import {ref, computed, shallowRef} from "vue";

const filters = ref({ framework_id: [], domain_id: [] });
const pagination = ref({ page: 1, limit: 1000 });
const errorMsg = ref("");

const { data: board, isFetching, onFetchResponse, onFetchError } =
  API.maturityProjectBoard({
    ...filters.value,
    page: pagination.value.page,
    limit: pagination.value.limit,
  });

onFetchResponse(() => { /* map board.value?.data.items to UI */ });
onFetchError((err) => { errorMsg.value = err?.message || "Failed to load"; });

async function saveAnswer(item, value){
  // example: persist via a dedicated endpoint if available
  // await API.maturityItemUpdate({ id: item.id, answer_int: value })
  item.answer_int = value;
}
```

#### State Management and Patterns
- Prefer `ref`/`shallowRef` for objects mutated by modals.
- Use `useDebounceFn` from `vueuse` for filter inputs.
- Centralize filter state so navigating between overview and assessment preserves context.
- Wrap API calls with error handling and show toasts on failures.

### Navigation and Permissions
- Enforced via `meta.roles` in router using `@/utils/auth.roles.js`:
  - `MENU_SUB_ASSESSMENT_MATURITY`, `MENU_CHILD_ASSESSMENT_MATURITY_OVERVIEW`, `MENU_CHILD_ASSESSMENT_MATURITY_ASSESSMENT`.
- Base path via `adminRoot` from `@/constants/config.js`.

### i18n Keys (examples)
- `maturity.title`, `maturity.overall`, `maturity.domain`, `maturity.score`.
- `menu.maturity`, `menu.overview`, `menu.assessment`.

### API URIs
- Base URL: from `baseUrl` in `@/constants/config.js`.
- Maturity services
  - maturity/overview/dashboard
  - maturity/report/dashboard
  - maturity/overview/project
  - maturity/project/board
  - maturity/project/domain
  - maturity/project/model
  - maturity/project/setup
  - maturity/plan/add
  - maturity/project/approved
  - maturity/plan/implemented

### Implementation Notes
- Use `onFetchResponse` for reactive updates.
- Debounce user inputs in filters.
- Persist selected framework and filters across navigation.
 - Apply lazy loading for large domain/control lists; prefer `limit` 1000 with pagination controls.
 - Keep charts resilient to missing data keys; default to 0 values.

### Document Information
- Author: Javad Karimi
- Module: Maturity Module
- Date: 2025-09-30
- Version: 1.0


