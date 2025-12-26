## Issue Module — User Manual

Author: Javad Karimi  |  Date: 2025-09-30  |  Version: 1.0

### Overview
The Issue Module provides a comprehensive platform for managing organizational issues from identification through resolution and follow-up. It offers issue tracking, task management, and workflow automation for issue resolution processes. The module includes issue universe management, resolution planning with task assignment, and follow-up tracking with Kanban boards to ensure effective issue management and organizational improvement.

### Who can use this
- Users with access to the Issue section.
- Additional permissions may be required to create issues, assign tasks, or close resolved issues.
- Role-based access controls determine visibility and actions available to each user.

### Sections
- **Issue Universe**: Central repository for all issues with filtering, search, and management capabilities.
- **Issue Resolution**: Task assignment and resolution planning for issues in progress.
- **Issue Follow-up**: Kanban-based tracking of planned, validated, and closed issues.

### Navigation
Access the Issue module through the main navigation menu under Issues.

### Issue Universe Section

#### Purpose
The Issue Universe section serves as the central repository for all organizational issues, providing comprehensive management and tracking capabilities.

#### Key Features
- **Issue Management**: Create, update, and manage issues with detailed information
- **Advanced Filtering**: Filter by title, source, priority, and state
- **Pagination**: Efficient handling of large issue lists with configurable page sizes
- **State Management**: Update issue states (reported → in-progress)
- **Search Capabilities**: Full-text search across issue titles and descriptions

#### Usage
1. Use the filter section to narrow down issues by specific criteria
2. Click "Add Issue" to create new issues
3. Use "Update" button to modify existing issue details
4. Use "Confirm" button to change issue state from "reported" to "in-progress"
5. Navigate through pages using pagination controls

### Issue Resolution Section

#### Purpose
The Issue Resolution section focuses on planning and executing resolution strategies for issues that are in progress.

#### Key Features
- **Task Assignment**: Create and assign tasks to team members for issue resolution
- **Resolution Planning**: Define resolution plans and target dates
- **Member Management**: Assign tasks to specific team members
- **State Progression**: Move issues from "in-progress" to "planned" state
- **Issue Details**: View comprehensive issue information in read-only mode

#### Usage
1. Review issues in "in-progress" state
2. Click "Add Task" to create resolution tasks for specific issues
3. Assign tasks to team members with due dates
4. View issue details using the "View" button
5. Update issue state to "planned" after task assignment

### Issue Follow-up Section

#### Purpose
The Issue Follow-up section provides Kanban-based tracking for issues in the final stages of resolution.

#### Key Features
- **Kanban Board**: Three-column workflow (Planned, Validated, Closed)
- **Drag and Drop**: Move issues between states by dragging cards
- **Issue Details**: Comprehensive issue information with project associations
- **State Validation**: Validate planned issues and close completed ones
- **Project Integration**: Associate issues with governance projects

#### Usage
1. Review issues organized by state in the Kanban board
2. Click on issue cards to view detailed information
3. Drag issues between columns to update their state
4. Use the issue detail modal to make updates and associations
5. Close issues when resolution is complete

### Relations with Other Modules

#### Task Module Integration
- **Shared Components**: Uses `TaskDetailModal` for task management
- **Task Creation**: Issues can generate tasks through the resolution process
- **Task Assignment**: Leverages member management from task module
- **State Synchronization**: Issue states coordinate with task completion status

#### Governance Module Integration
- **Project Association**: Issues can be linked to governance projects
- **Project List**: Uses `governanceList` API to fetch available projects
- **Project Context**: Issues inherit project context for better organization

#### User Management Integration
- **Member Assignment**: Uses `memberList` API for task assignment
- **User Store**: Leverages user store for member information
- **Role-based Access**: Integrates with user permissions and roles

#### General Store Integration
- **Priority Lists**: Uses general store for priority options
- **Configuration Data**: Accesses shared configuration and settings
- **Common Data**: Shares common data structures across modules

### Technical Reference (for Developers)

#### Directory Structure
```
src/modules/app/issue/
├── index.vue
├── router/
│   └── routes.js
└── views/
    ├── universe/
    │   ├── components/
    │   │   └── FilterSection.vue
    │   └── index.vue
    ├── resolution/
    │   ├── components/
    │   │   └── AddIssueTaskModal.vue
    │   └── index.vue
    └── followup/
        ├── components/
        │   └── IssueDetailModal.vue
        └── index.vue
```

#### Data Models and Interfaces (conceptual)
```typescript
// Issue data structure
export interface Issue {
  id: number;
  title: string;
  source: string;
  user_name: string;
  priority: 'low' | 'medium' | 'high' | 'critical';
  state: 'reported' | 'in-progress' | 'planned' | 'validated' | 'closed';
  time_create_view: string;
  information?: {
    resolution_plan?: string;
    resolution_date?: string;
  };
}

// Issue task assignment
export interface IssueTask {
  title: string;
  user_id: number;
  time_due: string;
}

// Issue filter criteria
export interface IssueFilters {
  limit: number;
  page: number;
  state: string[];
  item_type: string[];
  title: string;
  priority: string[];
  framework_id?: string;
  domain_id?: string;
}

// Issue pagination response
export interface IssueListResponse {
  data: {
    list: Issue[];
    paginator: {
      count: number;
      page: number;
      limit: number;
    };
  };
}
```

#### API Endpoints
```javascript
// Issue list with filtering
issueList(filter) {
  const payload = { ...filter };
  return useMyFetch(baseUrl, "issue/list", {refetch: true}).json().post(payload)
}

// Add new issue
issueAdd(payload) {
  return useMyFetch(baseUrl, "issue/add").json().post(payload)
}

// Update existing issue
issueUpdate(payload) {
  return useMyFetch(baseUrl, "issue/update").json().post(payload)
}

// Issue task board (Kanban)
issueTaskBoard(payload) {
  const formData = new FormData();
  Object.keys(payload).forEach(key => {
    formData.append(key, payload[key]);
  });
  return useMyFetch(baseUrl, "issue/task").post(formData).json()
}
```

#### Sample API Requests

**Issue List Request:**
```json
{
  "limit": 10,
  "page": 1,
  "state": ["reported"],
  "item_type": [],
  "title": "",
  "priority": []
}
```

**Issue Update Request:**
```json
{
  "id": 123,
  "state": "in-progress"
}
```

**Issue Task Assignment Request:**
```json
{
  "issue_id": 123,
  "task": [
    {
      "title": "Investigate root cause",
      "user_id": 45,
      "time_due": "2025-02-15"
    }
  ]
}
```

#### Sample API Responses

**Issue List Response:**
```json
{
  "data": {
    "list": [
      {
        "id": 123,
        "title": "Security vulnerability in login system",
        "source": "audit",
        "user_name": "John Doe",
        "priority": "high",
        "state": "reported",
        "time_create_view": "2025-01-15 10:30:00",
        "information": {
          "resolution_plan": "Implement multi-factor authentication",
          "resolution_date": "2025-02-28"
        }
      }
    ],
    "paginator": {
      "count": 25,
      "page": 1,
      "limit": 10
    }
  }
}
```

**Issue Update Response:**
```json
{
  "data": {
    "success": true,
    "message": "Issue updated successfully"
  }
}
```

#### Code Examples

**Issue Universe Component:**
```vue
<script setup>
import {computed, ref} from "vue";
import {useI18n} from "vue-i18n";
import API from "@/services/API.js";
import AddIssueModal from "@/components/shared/AddIssueModal.vue";

const {t: $t} = useI18n();
const filters = ref({
  limit: 10,
  page: 1,
  state: ['reported'],
  item_type: [],
  title: '',
  priority: [],
})

const {data: issues, isFetching, execute} = API.issueList(filters)
const issueList = computed(() => issues.value?.data?.list || [])
const totalCount = computed(() => issues.value?.data?.paginator.count || 0)

const updateIssueState = async (issue) => {
  const payload = {
    id: issue.id,
    state: "in-progress"
  }
  const {data} = await API.issueUpdate(payload)
  if (data.value) {
    execute()
    toast.success($t('general.action-completed-successfully'))
  }
}
</script>

<template>
  <div>
    <AddIssueModal @update-issue="updateIssue" :id="addIssueModalId" :issue="selectedIssue"/>
    <BaseCard>
      <BaseTable :data="issueList" :is-loading="isFetching" :headers="headers">
        <template #cell(priority)="{ data }">
          <span :class="{
            'text-success': data.item.priority === 'low',
            'text-primary': data.item.priority === 'medium',
            'text-warning': data.item.priority === 'high',
            'text-danger': data.item.priority === 'critical'
          }">
            {{ $t(`issues.${data.item.priority}`) }}
          </span>
        </template>
        <template #cell(action)="{ data }">
          <BaseButton @click="tryUpdateIssue(data.item)">{{ $t('button.update') }}</BaseButton>
          <BaseButton @click="updateIssueState(data.item)">{{ $t('button.confirm') }}</BaseButton>
        </template>
      </BaseTable>
    </BaseCard>
  </div>
</template>
```

**Issue Resolution Component:**
```vue
<script setup>
import {computed, ref} from "vue";
import API from "@/services/API.js";
import AddIssueTaskModal from "@/modules/app/issue/views/resolution/components/AddIssueTaskModal.vue";

const filters = ref({
  limit: 10,
  page: 1,
  state: ['in-progress'],
  item_type: [],
  title: '',
  priority: [],
})

const {data: issues, isFetching, execute} = API.issueList(filters)
const issueList = computed(() => issues.value?.data?.list || [])
const {data: members} = API.memberList()
const memberList = computed(() => members.value?.data?.list || [])

async function addTaskToIssue(item) {
  selectedIssue.value = item
  showModalById(addTaskModalId);
}

const updateIssueState = async () => {
  const payload = {
    id: selectedIssue.value.id,
    state: "planned"
  }
  const {data} = await API.issueUpdate(payload)
  if (data.value) {
    execute()
    toast.success($t('general.action-completed-successfully'))
  }
}
</script>

<template>
  <div>
    <AddIssueTaskModal @update="updateIssueState" :modal-id="addTaskModalId" :issue="selectedIssue"/>
    <BaseTable :data="issueList" :is-loading="isFetching" :headers="headers">
      <template #cell(action)="{ data }">
        <BaseButton @click="addTaskToIssue(data.item)">{{ $t('button.add-task') }}</BaseButton>
        <BaseButton @click="viewIssue(data.item)">{{ $t('button.view') }}</BaseButton>
      </template>
    </BaseTable>
  </div>
</template>
```

**Issue Follow-up Kanban:**
```vue
<script setup>
import {computed, ref} from "vue";
import API from "@/services/API.js";
import KanbanBoard from "@/components/kanban/KanbanBoard.vue";
import IssueDetailModal from "@/modules/app/issue/views/followup/components/IssueDetailModal.vue";

const filters = ref({
  title: '',
  priority: [],
  item_type: [],
  framework_id: '',
  domain_id: '',
  state: ['planned', 'validated', 'closed'],
  page: 1,
  limit: 10000
})

const {data: tasks, isFetching: tasksLoading, execute: tasksBoard} = API.issueList(filters)
const taskList = computed(() => tasks?.value?.data?.list || [])
const {data: projectLights} = API.governanceList({type: 'project', view: 'light'})
const projectList = computed(() => projectLights?.value?.data || [])

const statuses = computed(()=>[
  {
    title: $t('issues.planned'),
    headerStatus: 'planned',
    condition: (task) => ['planned'].includes(task.state),
    group: {name: 'planned', pull: 'clone', put: false},
  },
  {
    title: $t('issues.validated'),
    headerStatus: 'validated',
    condition: (task) => ['validated'].includes(task.state),
    group: {name: 'validated', pull: false, put: ['planned']}
  },
  {
    title: $t('issues.closed'),
    headerStatus: 'closed',
    condition: (task) => ['closed'].includes(task.state),
    group: {name: 'closed', pull: false, put: false}
  },
]);

async function updateIssue(payload) {
  const {data: updateResponse} = await API.issueUpdate(payload)
  if (updateResponse.value) {
    tasksBoard()
  }
}
</script>

<template>
  <section class="h-screen pb-24 flex flex-col overflow-hidden">
    <div class="flex-1 overflow-auto">
      <KanbanBoard 
        :stages="statuses" 
        :items="taskList" 
        :loading="loading" 
        @node-click="nodeClick" 
        @update="updateItems"
      />
    </div>
    <IssueDetailModal 
      :id="issueDetailModalId" 
      :project-list="projectList" 
      :issue="selectedIssue"
      @update-issue="updateIssue"
      :read-only="['closed'].includes(selectedIssue?.state || '')"
      :approve-able="['validated'].includes(selectedIssue?.state)"
      :completed="['closed'].includes(selectedIssue?.state)"
      @close="closeDetailModal"
    />
  </section>
</template>
```

#### State Management Patterns

**Reactive Data Flow:**
```javascript
// Issue list with filtering and pagination
const filters = ref({
  limit: 10,
  page: 1,
  state: ['reported'],
  item_type: [],
  title: '',
  priority: [],
})

const {data: issues, isFetching, execute} = API.issueList(filters)
const issueList = computed(() => issues.value?.data?.list || [])
const totalCount = computed(() => issues.value?.data?.paginator.count || 0)

// State update with API call
const updateIssueState = async (issue) => {
  const payload = {
    id: issue.id,
    state: "in-progress"
  }
  const {data} = await API.issueUpdate(payload)
  if (data.value) {
    execute() // Refresh the list
    toast.success($t('general.action-completed-successfully'))
  }
}
```

**Filter Management:**
```javascript
// Centralized filter state
const filters = ref({
  title: '',
  priority: [],
  item_type: [],
  state: ['reported'],
  page: 1,
  limit: 10
})

// Filter update functions
const searchTitle = (title) => {
  filters.value.title = title
}

const searchPriority = (priorities) => {
  filters.value.priority = priorities.map(priority => priority.key)
}

const clearFilters = () => {
  filters.value.item_type = []
  filters.value.title = ""
  filters.value.priority = []
}
```

**Modal State Management:**
```javascript
// Modal state handling
const selectedIssue = ref(null)
const addIssueModalId = "add_issue_modal"

function showModalById(modalId) {
  document.getElementById(modalId).showModal()
}

function addIssue() {
  selectedIssue.value = undefined
  showModalById(addIssueModalId)
}

function closeModal() {
  selectedIssue.value = {}
}
```

#### Performance Considerations

**Lazy Loading:**
- Use `immediate: false` for non-critical API calls
- Implement pagination for large issue lists
- Use `limit: 10000` for Kanban boards to load all relevant issues

**Memory Management:**
- Use `shallowRef` for large data objects
- Implement proper cleanup in `onUnmounted`
- Manage modal state efficiently

**Error Handling:**
- Handle API errors gracefully with toast notifications
- Provide fallback UI for error states
- Implement retry mechanisms for failed requests

### Navigation and Permissions
- Enforced via `meta.roles` in router using `@/utils/auth.roles.js`:
  - `MENU_MAIN_ISSUES`, `MENU_SUB_ISSUES_UNIVERSE`, `MENU_SUB_ISSUES_RESOLUTION`, `MENU_SUB_ISSUES_FOLLOWUP`.
- Base path via `adminRoot` from `@/constants/config.js`.

### i18n Keys (examples)
- `issues.title`, `issues.source`, `issues.user`, `issues.priority`, `issues.state`, `issues.created-at`.
- `issues.add-issue`, `issues.planned`, `issues.validated`, `issues.closed`.
- `issues.low`, `issues.medium`, `issues.high`, `issues.critical`.
- `button.update`, `button.confirm`, `button.add-task`, `button.view`.

### API URIs
- Base URL: from `baseUrl` in `@/constants/config.js`.
- Issue services:
  - issue/list
  - issue/add
  - issue/update
  - issue/task

### Implementation Notes
- Use `onFetchResponse` for reactive updates.
- Implement proper pagination for large issue lists.
- Handle state transitions carefully to maintain data integrity.
- Use FormData for file uploads in task assignments.
- Implement proper error handling with user-friendly messages.
- Use debounced search for better performance.
- Maintain consistent state management across all three sections.
- Implement proper cleanup for modal states and event listeners.

### Document Information
- Author: Javad Karimi
- Module: Issue Module
- Date: 2025-09-30
- Version: 1.0

