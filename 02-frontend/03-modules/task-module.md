## Task Module — User Manual

### Overview
The Task Module helps teams plan, execute, and approve work across frameworks and programs. It offers Kanban views, filtering, evidence collection, and approval workflows. You can manage your own tasks, review tasks that need your approval, visualize progress on a dashboard, archive completed items, and import/export in bulk.

### Who can use this
- Users with access to the Tasks menu.
- Additional permissions may be required to approve tasks or access dashboards.

### Sections
- My Tasks: Personal Kanban board for tasks you own or are assigned.
- My Approval: Approval board for tasks awaiting your review.
- Dashboard: Charts and timelines for status tracking.
- Archive: View historical and completed tasks.
- Import/Export: Bulk operations for tasks.

### My Tasks
The Kanban board groups tasks by state: To Do, In Progress, Done, Approved. Drag-and-drop is supported where allowed.

- Filters
  - Title: Search by task name.
  - Framework: Narrow tasks to selected frameworks.
  - Domain: Filter by domain within a framework.
  - Type: Maturity, Improvement, Asset, Risk, Compliance, Audit, Issue, Custom.
  - Status: To Do, In Progress, Done, Under Review, Rejected, Approved.
  - Pagination: Large lists are capped; boards fetch up to high limits to keep the view responsive.

- Actions
  - View details: Open a task to see description, fields, linked items, and history.
  - Add task: Create a new task (Custom type) when enabled by your role.
  - Move task: Drag between columns where policy allows. Some transitions are restricted.
  - Attach evidences: Upload or link files and references.
  - Comment and activity: Review changes and notes in history.

### My Approval
See tasks submitted for your review. Columns reflect the approval stages: Submitted, Under Review, Approved.

- Filters
  - Same as My Tasks, with focus on items pending your action.

- Actions
  - Open a task to review details and evidences.
  - Change state to Under Review or Approved.
  - Request changes or reject if standards aren’t met.

### Dashboard
Visualize workload and throughput using charts such as stacks by status and timeline (Gantt-style) to understand deadlines and bottlenecks.

### Archive
Browse or search completed tasks for auditability and knowledge sharing.

### Import/Export
Perform bulk updates safely. Export current tasks, adjust offline, and import back, following the provided templates.

### States and Workflow
- To Do / Re-assign: Planned but not started; may have been returned for reassignment.
- In Progress / Answer / Reject: Work is underway; may be awaiting user answers or rework after review.
- Done / Under Review: Work completed by assignee; pending reviewer action.
- Approved: Fully accepted; appears in Archive and reports.

Notes:
- Some transitions are blocked (e.g., moving Approved back to In Progress) to protect integrity.
- Approvals may be restricted to designated reviewers.

### Creating a Task
1. Click Add Task (if available).
2. Choose item category/type (e.g., Custom or linked to module).
3. Set title, description, framework/domain (if applicable), priority, due date.
4. Assign owners and watchers.
5. Save; the task appears on the Kanban board.

### Working on a Task
- Update fields and progress as you work.
- Add evidences to support completion.
- Move to Done when ready for review.

### Reviewing and Approving
- Open tasks in Submitted/Under Review.
- Validate evidences and completeness.
- Approve to finalize, or send back with comments.

### Best Practices
- Keep titles concise and descriptive.
- Use frameworks/domains to categorize work meaningfully.
- Upload evidences early to speed up reviews.
- Use filters to focus on high-priority items and deadlines.

### Troubleshooting
- I can’t see my tasks: Check framework/domain filters and your permissions.
- Drag-and-drop not working: The transition may be restricted for that state.
- Missing evidences: Ensure files uploaded successfully and are visible in the task.

### Data and Access
Your view respects your permissions and active frameworks. Historical records remain accessible in Archive based on your role.

### Technical Reference (for Developers)

#### Directory Structure
- `src/modules/app/task/`
  - `index.vue`: Module wrapper routed at `adminRoot/task`.
  - `router/routes.js`: Defines child routes: `my-task`, `my-approval`, `dashboard`, `archive`, `import-export`.
  - `views/`
    - `my-tasks/index.vue`: Main Kanban for assignees; imports `FilterSection`, `TaskDetailModal`, `AddTaskModal`, `KanbanBoard`.
    - `my-tasks/components/FilterSection.vue`: Filters UI (framework, domain, state, type, priority, title).
    - `approval/index.vue`: Kanban for approvers; similar filters; states focused on `done`, `under-review`, `approve`.
    - `approval/components/FilterSection.vue`: Approval-specific filter component.
    - `dashboard/index.vue`: Aggregations; uses `TaskChart`, `GanttTimelineChart`, `TaskStackedChart`.
    - `dashboard/components/*`: Chart components and timeline.
    - `archive/index.vue`: Archived tasks listing.
    - `import-export/index.vue`: Bulk operations.

#### Shared/Global Components Used
- `@/components/kanban/KanbanBoard.vue`: Drag-and-drop board; columns built from computed `statuses`.
- `@/components/shared/TaskDetailModal.vue`: Task details, evidences, history modal.
- `@/components/shared/AddTaskModal.vue`: Create task dialog (custom tasks).

#### Stores and Composables
- `@/stores/user.js`: `useUserStore()`; provides `frameworkListLight` for filters.
- `@/stores/general.js`: `useGeneralStore()`; used for `priorityList` and general data preloading.
- `@/composables/scroll-to-top.js`: Smooth scroll helper.
- `vueuse/core`: `useDebounceFn` to debounce board reloads and search inputs.

#### Services / APIs
- `@/services/API.js`: central gateway
  - `API.taskBoard(filters)`: Fetches tasks for Kanban; accepts filter payload including `section:'task-approve'` for approval view.
  - `API.lightDomainList({ page, limit })`: Light domain listing for filters.
  - `API.governanceList({ type:'project', view:'light' })`: Project list for associations.
  - `API.taskDashboard({})`: Dashboard data: charts, calendar, overview boxes, users.
  - `API.evidenceList({ view:'light' })`: Evidence lookup for approvals.

Typical filters payload shape:
```json
{
  "title": "",
  "framework_id": "" | number | number[],
  "domain_id": "" | number | number[],
  "state": "" | string | string[],
  "item_type": "" | string | string[],
  "priority": "" | string | string[],
  "page": 1,
  "limit": 10000,
  "section": "task-approve" // only for approval board
}
```

#### Code Samples

- Kanban board data fetch with debounced refresh (excerpt from `my-tasks/index.vue`):
```javascript
import API from "@/services/API.js";
import {computed, ref, shallowRef} from "vue";
import {useDebounceFn} from "@vueuse/core";

const filterItems = ref({ title: '', framework_id: '', domain_id: '', state: '', item_type: '' });
const filters = computed(() => ({ ...filterItems.value, page: 1, limit: 10000 }));
const {data: tasks, isFetching: tasksLoading, execute: tasksBoard} = API.taskBoard(filters);
const taskList = computed(() => tasks?.value?.data?.tasks || []);

const isLoading = shallowRef(false);
const debouncedTaskBoard = useDebounceFn(async () => {
  await tasksBoard();
  isLoading.value = false;
}, 1000);
```

- Status columns and drag rules (excerpt from `my-tasks/index.vue`):
```javascript
const statuses = computed(()=>[
  { title: $t('tasks.todo'), headerStatus: 'todo',
    condition: task => ['todo','re-assign'].includes(task.state),
    group: {name: 'todo', pull: 'clone', put: false} },
  { title: $t('tasks.in-progress'), headerStatus: 'in-progress',
    condition: task => ['in-progress','answer','reject'].includes(task.state),
    group: {name: 'in-progress', pull: false, put: ['todo']} },
  { title: $t('tasks.done'), headerStatus: 'done',
    condition: task => ['done','under-review'].includes(task.state),
    group: {name: 'done', pull: false, put: false} },
  { title: $t('tasks.approved'), headerStatus: 'approved',
    condition: task => ['approve'].includes(task.state),
    group: {name: 'approved', pull: false, put: false} },
]);
```

- FilterSection contract (excerpt from `my-tasks/components/FilterSection.vue`):
```javascript
const emit = defineEmits([
  'searchTitle','searchFramework','searchDomain','searchStatus','searchType','updateDomainList','searchPriority','clearFilters'
]);

function handleSearch(key, items) {
  searchState.value[key].selected = items.length;
  emit(`search${key.charAt(0).toUpperCase() + key.slice(1)}`, items);
}
```

#### Menu Structure (from `src/constants/menu.js`)
- Parent: `menu.task` → `${adminRoot}/task` (roles: `MENU_MAIN_TASKS`)
  - `menu.dashboard` → `${adminRoot}/task/dashboard` (roles: `MENU_SUB_TASK_DASHBOARD`)
  - `menu.my-task` → `${adminRoot}/task/my-task` (roles: `MENU_SUB_TASK_MY_TASKS`)
  - `menu.my-approval` → `${adminRoot}/task/my-approval` (roles: `MENU_SUB_TASK_APPROVAL`)
  - `menu.archive` → `${adminRoot}/task/archive` (roles: `MENU_SUB_TASK_ARCHIVE`) [currently commented]
  - `menu.import-export` → `${adminRoot}/task/import-export` (roles: `MENU_SUB_TASK_IMPORT_EXPORT`) [currently commented]

### API Examples

#### API.taskBoard(filters)
Request example:
```json
{
  "title": "policy",
  "framework_id": [12],
  "domain_id": [],
  "state": ["todo","in-progress"],
  "item_type": ["compliance","audit"],
  "priority": ["high"],
  "page": 1,
  "limit": 10000
}
```
Response example (shape):
```json
{
  "data": {
    "tasks": [
      {
        "id": 101,
        "title": "Implement policy control",
        "state": "in-progress",
        "item_type": "compliance",
        "framework_id": 12,
        "domain_id": 304,
        "assignees": [{"id": 7, "name": "Alex"}],
        "due_date": "2025-10-15",
        "priority": "high"
      }
    ]
  }
}
```

#### API.taskDashboard({})
Response example (shape):
```json
{
  "data": {
    "task_chart": { "todo": 5, "in_progress": 8, "done": 3, "approved": 2 },
    "calendar": [
      {"user": {"id": 7, "name": "Alex"}, "items": [{"task_id": 101, "start": "2025-10-10", "end": "2025-10-15"}]}
    ],
    "overview": {
      "boxes": [{"key": "overdue", "value": 2}],
      "users": [{"user_id": 7, "done": 3, "in_progress": 4 }]
    }
  }
}
```

### Data Flow Overview
1. User interacts with `FilterSection` in `my-tasks/index.vue` or `approval/index.vue`.
2. Filter events mutate `filterItems` → recomputed `filters` object.
3. Debounced `tasksBoard()` fetches data via `API.taskBoard(filters)`.
4. Tasks map into columns using `statuses[].condition(task)`.
5. Clicking a card opens `TaskDetailModal` for detailed view and actions.
6. Dashboard pulls data via `API.taskDashboard`, feeding charts/timeline components.

### Developer Notes
- Error handling: Wrap API calls with try/catch when extending; surface errors via toast/snackbar where appropriate.
- Performance: Keep `limit` high for smooth DnD; consider virtualized lists or server-side pagination if tasks exceed thresholds.
- Extensibility: Add new states by extending `statuses` (title, headerStatus, condition, dnd group). Update i18n keys accordingly.
- Testing: Unit-test `statuses.condition` mappings; mock `API.taskBoard` to validate filter payload construction and debouncing behavior.
- Accessibility: Ensure keyboard navigation for Kanban cards and clearly labeled filters.

### Modals: Task Detail and Add Task (for Developers)

#### TaskDetailModal
- Location: `@/components/shared/TaskDetailModal.vue`
- Purpose: View and act on a task (fields, evidences, history, transitions).
- Typical usage (excerpt):
```javascript
import TaskDetailModal from "@/components/shared/TaskDetailModal.vue";

const taskDetailModalId = 'task_detail_modal';
const selectedTask = ref(null);

function showTaskDetail(item) {
  selectedTask.value = item;
  showModalById(taskDetailModalId);
}
```

- Expected props/events (conventional contract used across modules):
  - Props: `task` (object), possibly `readonly` (boolean) in approval contexts.
  - Emits: `updated` (when task fields change), `state-changed` (when transitions occur), `evidence-updated` (when evidences added/removed).
  - Implementation detail can vary; align with how parent passes selected task and listens for updates.

- Evidence handling inside modal:
  - Retrieves light evidence lists via `API.evidenceList({ view: 'light' })` for selection where applicable.
  - File uploads and links are typically handled by internal form elements; on success the modal should emit `evidence-updated` to refresh parent boards.

#### AddTaskModal
- Location: `@/components/shared/AddTaskModal.vue`
- Purpose: Create a new task (commonly `custom` type) with initial metadata.
- Typical usage (excerpt from `my-tasks/index.vue`):
```javascript
import AddTaskModal from "@/components/shared/AddTaskModal.vue";

const addTaskModalId = "add_task_modal";
let taskSource = ref(null);

function addNewTask() {
  taskSource.value = {
    item_category_type: 'custom',
    item_type: 'custom',
    item_id: 1,
    framework_id: 0,
  };
  showModalById(addTaskModalId);
}
```

- Expected props/events (conventional contract):
  - Props: `source` (object describing category/type and associations), optional `defaults` for pre-filled form fields.
  - Emits: `created` (with created task object), `cancel`.
  - Parent should listen to `created` to refresh the board (call `tasksBoard()` debounced) and optionally scroll to the new card.

### Evidence Handling API (overview)
- List evidences (light view):
```javascript
const { data: evidences } = API.evidenceList({ view: 'light' });
const evidenceList = computed(() => evidences?.value?.data?.list || []);
```
- Upload/link evidence: Implemented within `TaskDetailModal` using file inputs or selectors. On success, emit `evidence-updated` so parents can refresh if needed.
- Best practice: Validate file size/type on client, surface API errors clearly, and keep evidence metadata (name, type, link, uploader, timestamp).

### API URIs (per service)
- Base URL: resolved from `baseUrl` in `@/constants/config.js`.

- Task services
  - taskDashboard: POST `task/dashboard`
  - taskBoard: POST `task/board`
  - taskAdd: POST `task/assign`
  - taskStatus: POST `task/status`
  - taskUpdate: POST `task/update`

- Related lookup services
  - lightDomainList: POST `assessment/domain/list-light`
  - domainList: POST `assessment/domain/list`
  - frameworkList: POST `assessment/framework/list`

- Evidence services (used within detail modal)
  - evidenceList: POST `media/company/list`
  - getEvidence (download/stream): POST `media/company/stream`
  - addEvidence: POST `media/company/add-private`
  - addEvidenceRelation: POST `media/company/add-relation`
  - updateEvidence: POST `media/company/update`
  - deleteEvidence: POST `media/company/delete`

Sample cURL (task board):
```bash
curl -X POST "$BASE_URL/task/board" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "",
    "framework_id": [],
    "domain_id": [],
    "state": ["todo","in-progress"],
    "item_type": ["custom"],
    "page": 1,
    "limit": 10000
  }'
```

Sample cURL (update task status):
```bash
curl -X POST "$BASE_URL/task/status" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "task_id": 101,
    "state": "under-review"
  }'
```

Sample cURL (evidence list - light):
```bash
curl -X POST "$BASE_URL/media/company/list" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{ "view": "light" }'
```

#### State Mapping and Columns
- `my-tasks/index.vue` defines `statuses` with `condition(task)` and `group` configuration for DnD rules:
  - `todo`: states `['todo','re-assign']`, group `{ name:'todo', pull:'clone', put:false }`.
  - `in-progress`: states `['in-progress','answer','reject']`, `put:['todo']`.
  - `done`: states `['done','under-review']`, non-droppable.
  - `approved`: states `['approve']`, non-droppable.
- `approval/index.vue` maps to `done`, `under-review`, `approve` columns for reviewers.

#### i18n Keys (examples)
- `tasks.to-do`, `tasks.in-progress`, `tasks.done`, `tasks.under-review`, `tasks.rejected`, `tasks.approved`.
- `menu.maturity`, `menu.improvement`, `menu.asset`, `menu.risk`, `menu.compliance`, `menu.audit-hub`, `menu.issues`.

#### Navigation and Permissions
- Router meta enforces roles from `@/utils/auth.roles.js`:
  - `MENU_MAIN_TASKS`, `MENU_SUB_TASK_MY_TASKS`, `MENU_SUB_TASK_APPROVAL`, `MENU_SUB_TASK_DASHBOARD`, `MENU_SUB_TASK_ARCHIVE`, `MENU_SUB_TASK_IMPORT_EXPORT`.
  - Base path via `adminRoot` from `@/constants/config.js`.

#### Implementation Notes
- Board refresh is debounced (`useDebounceFn`) around API calls to reduce chatter.
- FilterSection emits granular events: `searchTitle`, `searchFramework`, `searchDomain`, `searchStatus`, `searchType`, `searchPriority`, `clearFilters`.
- Large `limit` values are used to prefetch enough tasks for smooth board interactions; adjust if performance requires pagination.


