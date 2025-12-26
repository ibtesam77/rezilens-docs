## Improvement Module — User Manual

Author: Javad Karimi  |  Date: 2025-09-30  |  Version: 1.0

### Overview
The Improvement Module provides a comprehensive platform for managing improvement initiatives and remediation tasks based on maturity assessment results. It offers strategic planning, task execution, and progress monitoring workflows for improvement activities. The module includes dashboard analytics, strategy planning with Kanban boards, and plan execution with task management to ensure continuous organizational improvement and operational excellence.

### Who can use this
- Users with access to the Improvement section.
- Additional permissions may be required to create improvement strategies, manage tasks, or approve completed work.
- Role-based access controls determine visibility and actions available to each user.

### Sections
- **Overview**: Analytics and reporting with charts showing improvement progress, task status, and domain analysis.
- **Strategy Planning**: Kanban-based planning interface for organizing improvement initiatives by priority.
- **Plan Execution**: Task management interface for executing improvement plans with status tracking.

### Navigation
Access the Improvement module through the main navigation menu under Assessment > Improvement.

### Overview Section

#### Purpose
The Overview section provides a high-level view of improvement progress, task distribution, and domain analysis.

#### Key Features
- **Progress Gauges**: Circular progress indicators showing total tasks and distribution by priority (Low, Medium, High, Critical)
- **Task Status Chart**: Visual representation of remediation progress
- **Task Priority Chart**: Distribution of tasks by priority levels
- **Maturity Analysis Chart**: Domain-level analysis of improvement areas
- **Domain Status Table**: Detailed view of current status and optimum levels for each domain

#### Usage
1. Use the filter section to select specific frameworks for analysis
2. Review the progress gauges to understand overall improvement status
3. Analyze charts to identify patterns in task distribution and progress
4. Examine the domain table for detailed status information

### Strategy Planning Section

#### Purpose
The Strategy Planning section provides a Kanban-based interface for organizing and prioritizing improvement initiatives.

#### Key Features
- **Priority-based Kanban Board**: Four columns organized by priority levels (Critical, High, Medium, Low)
- **Item Management**: Create, edit, and manage improvement strategy items
- **Filtering**: Filter by title, frameworks, and domains
- **Task Integration**: View associated tasks for each improvement item

#### Usage
1. Review items organized by priority in the Kanban board
2. Click on items to view details and manage tasks
3. Use filters to focus on specific frameworks or domains
4. Drag and drop items between priority columns (if enabled)

### Plan Execution Section

#### Purpose
The Plan Execution section provides task management capabilities for executing improvement plans.

#### Key Features
- **Task Kanban Board**: Four columns for task status (To Do, In Progress, Done, Approved)
- **Task Management**: Create, assign, and track improvement tasks
- **Status Tracking**: Monitor task progress through the workflow
- **Filtering**: Filter by title, frameworks, domains, priority, and state

#### Usage
1. Review tasks organized by status in the Kanban board
2. Click on tasks to view details and update information
3. Drag tasks between columns to update status
4. Use filters to focus on specific criteria
5. Assign tasks to team members and track progress

### Technical Reference (for Developers)

#### Directory Structure
```
src/modules/app/assessment/views/improvement/
├── components/
│   └── MaturityWarning.vue
├── index.vue
└── views/
    ├── overview/
    │   ├── components/
    │   │   ├── FilterSection.vue
    │   │   ├── MaturityAnalysisChart.vue
    │   │   ├── ProgressSection.vue
    │   │   ├── TaskPriority.vue
    │   │   └── TaskStatus.vue
    │   └── index.vue
    ├── plan-execution/
    │   ├── components/
    │   │   └── FilterSection.vue
    │   └── index.vue
    └── strategy-planning/
        ├── components/
        │   └── ItemDetailModal.vue
        └── index.vue
```

#### Data Models and Interfaces (conceptual)
```typescript
// Improvement dashboard data
export interface ImprovementDashboard {
  phaseStatus: {
    total: number;
    low: number;
    medium: number;
    high: number;
    critical: number;
  };
  remediationChart: any; // Chart data for remediation progress
  phaseChart: any;       // Chart data for phase distribution
  domains: DomainScore[];
}

// Improvement strategy item
export interface ImprovementStrategyItem {
  id: number;
  title: string;
  priority: 'critical' | 'high' | 'medium' | 'low';
  tasks?: ImprovementTask[];
  framework_id?: number;
  domain_id?: number;
}

// Improvement task
export interface ImprovementTask {
  id: number;
  title: string;
  state: 'todo' | 'in-progress' | 'done' | 'under-review' | 'approve' | 'reject';
  priority?: string;
  assignee_id?: number;
  due_date?: string;
  description?: string;
}

// Domain score for improvement analysis
export interface DomainScore {
  id: number;
  title: string;
  status: string;
  result?: {
    maturity: {
      '5': string; // Current maturity level
    };
  };
}
```

#### API Endpoints
```javascript
// Improvement dashboard data
improvementDashboard(frameworks) {
  const payload = { frameworks };
  return useMyFetch(baseUrl, "improvement/dashboard", {refetch: true}).json().post(payload)
}

// Improvement strategy items
improvementStrategy(filters) {
  const payload = { ...filters };
  return useMyFetch(baseUrl, "improvement/strategy", {refetch: true}).json().post(payload)
}

// Improvement tasks
improvementTask(payload = {}) {
  return useMyFetch(baseUrl, "improvement/task").json().post(payload)
}

// Improvement task list
improvementList(payload = {}) {
  return useMyFetch(baseUrl, "improvement/list", {immediate: false}).json().post(payload)
}

// Improvement board (Kanban)
improvementBoard(filters) {
  const payload = { ...filters };
  return useMyFetch(baseUrl, "improvement/board", {refetch: true}).json().post(payload)
}
```

#### Sample API Requests

**Improvement Dashboard Request:**
```json
{
  "frameworks": [1, 2, 3]
}
```

**Improvement Strategy Request:**
```json
{
  "title": "Security improvements",
  "framework_id": [1],
  "domain_id": [5, 10]
}
```

**Improvement Board Request:**
```json
{
  "title": "",
  "framework_id": [],
  "domain_id": [],
  "item_type": "improvement",
  "section": "task_list",
  "page": 1,
  "limit": 10000
}
```

#### Sample API Responses

**Improvement Dashboard Response:**
```json
{
  "data": {
    "phaseStatus": {
      "total": 150,
      "low": 45,
      "medium": 60,
      "high": 35,
      "critical": 10
    },
    "remediationChart": {
      "labels": ["Completed", "In Progress", "Pending"],
      "data": [80, 45, 25]
    },
    "phaseChart": {
      "labels": ["Critical", "High", "Medium", "Low"],
      "data": [10, 35, 60, 45]
    },
    "domains": [
      {
        "id": 1,
        "title": "Information Security",
        "status": "Level 3",
        "result": {
          "maturity": {
            "5": "Level 3"
          }
        }
      }
    ]
  }
}
```

**Improvement Strategy Response:**
```json
{
  "data": {
    "critical": [
      {
        "id": 1,
        "title": "Implement Multi-Factor Authentication",
        "priority": "critical",
        "tasks": [
          {
            "id": 101,
            "title": "Configure MFA for all users",
            "state": "in-progress"
          }
        ]
      }
    ],
    "high": [],
    "medium": [],
    "low": []
  }
}
```

#### Code Examples

**Overview Dashboard Component:**
```vue
<script setup>
import API from "@/services/API.js";
import {ref, shallowRef} from "vue";
import CircularProgressGauge from "@/components/charts/CircularProgressGauge.vue";

const frameworks = ref([])
const {
  data,
  error,
  isFetching,
  onFetchResponse,
  onFetchError
} = API.improvementDashboard(frameworks)

const dashboard = shallowRef()
const domainList = shallowRef([])
const isMaturityNotFinished = shallowRef(false)

onFetchResponse(() => {
  isMaturityNotFinished.value = false
  dashboard.value = data.value.data
  domainList.value = data.value.data?.domains || []
})

const searchFramework = (items) => {
  frameworks.value = items.map(fr => fr.framework_id)
}
</script>

<template>
  <div class="grid grid-cols-1 lg:grid-cols-5 gap-4">
    <CircularProgressGauge
      class="mx-auto"
      :currentValue="dashboard.phaseStatus?.total"
      :totalValue="dashboard.phaseStatus?.total"
      color="#009ca7"
      :thickness="10"
      :show-percentage="false"
      :show-deficit="false"
      :title="$t('maturity.task')"
    />
    <!-- Additional gauges for low, medium, high, critical -->
  </div>
</template>
```

**Strategy Planning Kanban:**
```vue
<script setup>
import API from "@/services/API.js";
import {computed, ref} from "vue";
import KanbanBoard from "@/components/kanban/KanbanBoard.vue";

const filterItems = ref({
  title: '',
  framework_id: [],
  domain_id: [],
})

const {data, execute, onFetchResponse, isFetching} = API.improvementStrategy(filterItems)
const list = ref([])

onFetchResponse(() => {
  const {critical, high, medium, low} = data.value.data
  list.value = [...critical, ...high, ...medium, ...low]
})

const statuses = computed(()=>[
  {
    title: `${$t("maturity.critical-priority")} - ${$t("maturity.phase-one")}`,
    headerStatus: 'critical',
    condition: (item) => ['critical'].includes(item.priority),
    group: {name: 'critical', pull: false, put: false}
  },
  // Additional statuses for high, medium, low
]);
</script>

<template>
  <KanbanBoard 
    :stages="statuses" 
    :items="list" 
    :loading="isFetching"
  >
    <template v-slot:kanban-item="{ element }">
      <BaseCard class="cursor-pointer mb-2 min-h-16 pt-2">
        <div class="text-sm">{{ element.id }} - {{ element.title }}</div>
        <div v-if="element?.tasks?.length > 0" class="flex justify-end text-primary gap-2">
          <!-- Task indicators -->
        </div>
      </BaseCard>
    </template>
  </KanbanBoard>
</template>
```

**Plan Execution Task Management:**
```vue
<script setup>
import API from "@/services/API.js";
import {computed, ref} from "vue";
import KanbanBoard from "@/components/kanban/KanbanBoard.vue";

const filterItems = ref({
  title: '',
  framework_id: [],
  domain_id: '',
  item_type: "improvement",
  section: "task_list",
  page: 1,
  limit: 10000
})

const {
  data: tasks,
  execute: tasksBoard,
  onFetchResponse
} = API.improvementBoard(filterItems)

const taskList = computed(() => tasks?.value?.data?.tasks || [])

const statuses = computed(()=>[
  {
    title: $t('tasks.todo'),
    headerStatus: 'todo',
    condition: (task) => ['todo', 're-assign'].includes(task.state),
    group: {name: 'todo', pull: 'clone', put: false},
  },
  // Additional statuses for in-progress, done, approved
]);

async function updateTask(payload) {
  const {data: updateResponse} = await API.taskUpdate(payload)
  if (updateResponse.value) {
    tasksBoard()
  }
}
</script>

<template>
  <KanbanBoard 
    :stages="statuses" 
    :items="taskList" 
    :loading="loading" 
    @node-click="nodeClick" 
    @update="updateItems"
  />
</template>
```

#### State Management Patterns

**Reactive Data Flow:**
```javascript
// Dashboard data with error handling
const {
  data,
  error,
  isFetching,
  onFetchResponse,
  onFetchError
} = API.improvementDashboard(frameworks)

// Handle maturity assessment completion requirement
onFetchError(() => {
  if (error.value?.maturity === 'not-approved') {
    isMaturityNotFinished.value = error.value
  }
})

// Update local state on successful response
onFetchResponse(() => {
  isMaturityNotFinished.value = false
  dashboard.value = data.value.data
  domainList.value = data.value.data?.domains || []
})
```

**Filter Management:**
```javascript
// Centralized filter state
const filterItems = ref({
  title: '',
  framework_id: [],
  domain_id: [],
})

// Filter update functions
function searchFramework(framework) {
  filterItems.value.framework_id = framework.map(f => f.framework_id)
}

function clearFilters() {
  filterItems.value.domain_id = []
  filterItems.value.framework_id = []
  filterItems.value.title = ''
}
```

#### Performance Considerations

**Lazy Loading:**
- Use `immediate: false` for non-critical API calls
- Implement skeleton loading states for better UX
- Debounce filter inputs to reduce API calls

**Memory Management:**
- Use `shallowRef` for large data objects
- Implement proper cleanup in `onUnmounted`
- Manage modal state efficiently

**Error Handling:**
- Handle maturity assessment completion requirements
- Provide fallback UI for error states
- Implement retry mechanisms for failed requests

### Navigation and Permissions
- Enforced via `meta.roles` in router using `@/utils/auth.roles.js`:
  - `MENU_SUB_ASSESSMENT_IMPROVEMENT`, `MENU_CHILD_ASSESSMENT_IMPROVEMENT_OVERVIEW`, `MENU_CHILD_ASSESSMENT_IMPROVEMENT_STRATEGY`, `MENU_CHILD_ASSESSMENT_IMPROVEMENT_EXECUTION`.
- Base path via `adminRoot` from `@/constants/config.js`.

### i18n Keys (examples)
- `improvement.title`, `improvement.overview`, `improvement.strategy`, `improvement.execution`.
- `menu.improvement`, `menu.overview`, `menu.strategy-planning`, `menu.plan-execution`.
- `maturity.task`, `maturity.low`, `maturity.medium`, `maturity.high`, `maturity.critical`.
- `tasks.todo`, `tasks.in-progress`, `tasks.done`, `tasks.approved`.

### API URIs
- Base URL: from `baseUrl` in `@/constants/config.js`.
- Improvement services:
  - improvement/dashboard
  - improvement/strategy
  - improvement/task
  - improvement/list
  - improvement/board

### Implementation Notes
- Use `onFetchResponse` for reactive updates.
- Debounce user inputs in filters.
- Persist selected framework and filters across navigation.
- Apply lazy loading for large task lists; prefer `limit` 10000 with pagination controls.
- Keep charts resilient to missing data keys; default to 0 values.
- Handle maturity assessment completion requirements before allowing improvement activities.
- Implement proper state management for Kanban board interactions.
- Use skeleton loading states for better user experience during data fetching.

### Document Information
- Author: Javad Karimi
- Module: Improvement Module
- Date: 2025-09-30
- Version: 1.0
