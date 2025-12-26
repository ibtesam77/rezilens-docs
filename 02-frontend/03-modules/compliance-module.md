## Compliance Module — User Manual

### Document Information
- Author: Javad Karimi
- Module: Compliance Module
- Date: 2025-09-30
- Version: 1.0
 

### Overview
The Compliance Center Module provides a comprehensive platform for managing compliance activities across frameworks and programs. It offers planning, execution, monitoring, and approval workflows for compliance tasks. The module includes dashboard analytics, plan management, task execution with Kanban boards, and review/approval processes to ensure regulatory compliance and operational excellence.

### Who can use this
- Users with access to the Compliance menu.
- Additional permissions may be required to create plans, execute tasks, or approve compliance activities.
- Role-based access controls determine visibility and actions available to each user.

### Sections
- **Dashboard**: Analytics and reporting with charts showing compliance status, completion rates, and timelines.
- **Planning & Scheduling**: Create and manage compliance plans with objectives, timelines, and resource allocation.
- **Execution**: Task execution board with Kanban workflow for compliance activities.
- **Review & Closeout**: Approval workflow for completed compliance tasks and activities.

### Navigation Menu
The compliance module is accessible through the main navigation menu:

- **Compliance** (Main Menu)
  - **Compliance Center** (Sub Menu)
    - **Dashboard** - Analytics and reporting
    - **Planning & Scheduling** - Plan management
    - **Execution** - Task execution board
    - **Review & Closeout** - Approval workflow

### Dashboard
The dashboard provides comprehensive analytics and reporting capabilities with visual charts and metrics.

- **Top Boxes**: Key performance indicators and summary statistics.
- **Priority Chart**: Distribution of compliance tasks by priority level.
- **Answer Chart**: Response patterns and completion status.
- **Remediation Chart**: Issues and corrective actions tracking.
- **Completion Chart**: Progress tracking across compliance activities.
- **State Chart**: Current status distribution of all compliance tasks.
- **Gantt Timeline**: Visual timeline showing task schedules and dependencies.
- **Task Stacked Chart**: User workload and task distribution.

- **Filters**
  - Plan: Filter dashboard data by specific compliance plans.

### Planning & Scheduling
Create and manage compliance plans with detailed objectives, timelines, and resource allocation.

- **Plan Management**
  - Create new compliance plans with objectives and timelines.
  - View existing plans with framework, manager, and frequency details.
  - Set start and end dates for compliance activities.
  - Define compliance objectives and success criteria.

- **Plan Actions**
  - **View**: Review plan details including framework, manager, frequency, and objectives.
  - **Execute**: Navigate to execution phase for active compliance work.
  - **Edit**: Modify plan parameters and objectives.
  - **Archive**: Move completed plans to historical records.

- **Plan Information**
  - Title: Descriptive name for the compliance plan.
  - Framework: Associated compliance framework.
  - Manager: Responsible person for plan execution.
  - Frequency: How often the compliance activity occurs.
  - Start/End Dates: Timeline for compliance activities.
  - Objective: Clear goals and success criteria.

### Execution
Active compliance work execution with Kanban board interface for task management.

- **Kanban Board States**
  - **To Be Completed**: Tasks that haven't been started or answered.
  - **Yes**: Tasks completed successfully (100% compliance).
  - **Partially**: Tasks partially completed (50% compliance).
  - **No**: Tasks not completed or failed (0% compliance).

- **Filters**
  - Title: Search tasks by name or description.
  - Framework: Filter by compliance framework.
  - Domain: Narrow down to specific framework domains.
  - Plan: Focus on tasks from specific compliance plans.

- **Task Actions**
  - **View Details**: Open task to see full information, evidences, and history.
  - **Update Progress**: Modify task status and completion percentage.
  - **Add Evidence**: Upload supporting documents and references.
  - **Comment**: Add notes and activity logs.
  - **Move Between States**: Drag tasks between Kanban columns where allowed.

### Review & Closeout
Approval workflow for completed compliance tasks and final review processes.

- **Approval States**
  - **Submitted**: Tasks completed and submitted for review.
  - **Under Review**: Tasks currently being reviewed by approvers.
  - **Approved**: Tasks that have passed final approval.

- **Review Actions**
  - **Review Details**: Examine task completion and supporting evidence.
  - **Approve**: Accept completed tasks and mark as approved.
  - **Request Changes**: Send tasks back for additional work or clarification.
  - **Reject**: Reject tasks that don't meet compliance standards.

- **Filters**
  - Title: Search tasks by name or description.
  - Framework: Filter by compliance framework.
  - Domain: Narrow down to specific framework domains.
  - Plan: Focus on tasks from specific compliance plans.
  - Type: Filter by task type (compliance, audit, etc.).
  - Priority: Filter by task priority level.
  - State: Filter by current task status.

### States and Workflow
- **To Be Completed**: Tasks not yet started or answered.
- **Yes (100%)**: Fully compliant tasks with complete evidence.
- **Partially (50%)**: Tasks with partial compliance or incomplete evidence.
- **No (0%)**: Non-compliant tasks requiring remediation.
- **Submitted**: Tasks completed and awaiting review.
- **Under Review**: Tasks being evaluated by approvers.
- **Approved**: Tasks that have passed final approval.

**Notes:**
- State transitions are controlled by user permissions and workflow rules.
- Some transitions may be restricted to maintain data integrity.
- Approval workflows may require specific reviewer roles.

### Creating a Compliance Plan
1. Navigate to Planning & Scheduling section.
2. Click "Add Plan" button.
3. Fill in plan details:
   - Title and description
   - Associated framework
   - Manager assignment
   - Frequency and timeline
   - Objectives and success criteria
4. Save the plan; it becomes available for execution.

### Executing Compliance Tasks
1. Navigate to Execution section.
2. Use filters to focus on relevant tasks.
3. Click on task cards to view details.
4. Update task progress and add evidence.
5. Move tasks between states as work progresses.
6. Submit completed tasks for review.

### Reviewing and Approving
1. Navigate to Review & Closeout section.
2. Review submitted tasks and evidence.
3. Approve compliant tasks or request changes.
4. Track approval status and completion rates.

### Best Practices
- **Planning**: Set clear objectives and realistic timelines for compliance activities.
- **Execution**: Regularly update task progress and maintain supporting evidence.
- **Review**: Thoroughly examine evidence before approval.
- **Documentation**: Keep detailed records of compliance activities and decisions.
- **Communication**: Use comments and activity logs to maintain transparency.

### Troubleshooting
- **Can't see tasks**: Check framework/domain filters and user permissions.
- **Drag-and-drop not working**: Verify state transition permissions and workflow rules.
- **Missing evidence**: Ensure files are properly uploaded and visible in task details.
- **Approval issues**: Confirm user has appropriate reviewer permissions.

### Data and Access
Your view respects your permissions and active frameworks. Historical records remain accessible based on your role and the compliance plan's lifecycle stage.

### Technical Reference (for Developers)

#### Directory Structure
```
src/modules/app/compliance/
├── index.vue                           # Main compliance module wrapper
├── router/
│   └── routes.js                       # Route definitions for compliance modules
└── modules/
    ├── compliance-center/
    │   ├── index.vue                   # Compliance center wrapper with child routes
    │   └── views/
    │       ├── dashboard/
    │       │   ├── index.vue          # Analytics dashboard with charts
    │       │   └── components/         # Chart components
    │       │       ├── AnswerChart.vue
    │       │       ├── CompletionChart.vue
    │       │       ├── FilterSection.vue
    │       │       ├── GanttTimelineChart.vue
    │       │       ├── PriorityChart.vue
    │       │       ├── RemediationChart.vue
    │       │       ├── StateChart.vue
    │       │       ├── TaskStackedChart.vue
    │       │       └── TopBoxes.vue
    │       ├── planning-scheduling/
    │       │   ├── index.vue          # Plan management interface
    │       │   └── components/        # Plan management components
    │       │       ├── AddPlanModal.vue
    │       │       └── ViewPlan.vue
    │       ├── execution/
    │       │   ├── index.vue          # Task execution Kanban board
    │       │   └── components/
    │       │       └── FilterSection.vue
    │       └── approval/
    │           ├── index.vue          # Review and approval Kanban board
    │           └── components/
    │               └── FilterSection.vue
    └── smart-compliance/
        ├── index.vue                  # Smart compliance module
        └── components/
            └── AddAutomationModal.vue
```

#### Shared/Global Components Used
- `@/components/kanban/KanbanBoard.vue`: Drag-and-drop board for task management.
- `@/components/shared/TaskDetailModal.vue`: Task details, evidences, and history modal.
- `@/components/charts/*`: Various chart components for dashboard analytics.
- `@/components/ui/BaseTable.vue`: Data table for plan listing.
- `@/components/ui/BaseCard.vue`: Container components for dashboard sections.

#### Stores and Composables
- `@/stores/user.js`: `useUserStore()`; provides `frameworkListLight` for filters.
- `@/stores/general.js`: `useGeneralStore()`; used for general data and configurations.
- `@/composables/scroll-to-top.js`: Smooth scroll helper for navigation.
- `vueuse/core`: `useDebounceFn` for debouncing API calls and search inputs.

#### Services / APIs
- `@/services/API.js`: Central API gateway
  - `API.complianceReportDashboard(filters)`: Dashboard analytics data.
  - `API.compliancePlanList({})`: Compliance plans listing.
  - `API.taskBoard(filters)`: Task board data for execution and approval.
  - `API.lightDomainList({})`: Domain listing for filters.
  - `API.governanceList({})`: Project and governance data.

Typical filters payload shape:
```json
{
  "title": "",
  "framework_id": "" | number | number[],
  "domain_id": "" | number | number[],
  "item_category_id": "" | number | number[],
  "item_type": "compliance",
  "section": "task-progress" | "task-approve",
  "page": 1,
  "limit": 10000
}
```

#### Code Samples

- Dashboard data fetch with reactive API (excerpt from `dashboard/index.vue`):
```javascript
import API from "@/services/API.js";
import {ref, computed} from "vue";

const planIdList = ref([]);
const {data: dashboardData, isFetching, onFetchResponse} = API.complianceReportDashboard(planIdList);

const boxesData = ref(null);
const complianceData = ref(null);

onFetchResponse(() => {
  const data = dashboardData.value?.data;
  if (data) {
    boxesData.value = data.box;
    complianceData.value = data;
  }
});
```

- Execution Kanban board with state management (excerpt from `execution/index.vue`):
```javascript
const statuses = computed(()=>[
  {
    title: $t('tasks.to-be-completed'),
    headerStatus: 'to-be-completed',
    condition: (task) => task.answer_int === null,
    group: {name: 'done', pull: false, put: false},
  },
  {
    title: $t('tasks.yes'),
    headerStatus: 'in-progress',
    condition: (task) => task.answer_int === 100,
    group: {name: 'done', pull: false, put: false},
    headerStyle: "green"
  },
  {
    title: $t('tasks.partially'),
    headerStatus: 'done',
    condition: (task) => task.answer_int === 50,
    group: {name: 'done', pull: false, put: false},
    headerStyle: "yellow",
  },
  {
    title: $t('tasks.no'),
    headerStatus: 'approved',
    condition: (task) => task.answer_int === 0,
    group: {name: 'approved', pull: false, put: false},
    headerStyle: "red",
  },
]);
```

- Plan management with modal handling (excerpt from `planning-scheduling/index.vue`):
```javascript
const selectedPlan = shallowRef(null);
const viewPlanModalId = "view_plan_modal";
const addPlanModalId = "add_plan_modal";

function addNewPlan(){
  selectedPlan.value = undefined;
  openAddPlanModal();
}

function openViewPlanModal(item){
  selectedPlan.value = {...item};
  showModalById(viewPlanModalId);
}
```

#### Menu Structure (from `src/constants/menu.js`)
```javascript
{
  id: "compliance",
  label: "menu.compliance",
  to: `${adminRoot}/compliance`,
  roles: [UserPermissions.MENU_MAIN_COMPLIANCE],
  subs: [
    {
      id: "compliance-center",
      label: "menu.compliance-center",
      to: `${adminRoot}/compliance/compliance-center`,
      roles: [UserPermissions.MENU_SUB_COMPLIANCE_CENTER],
      subs: [
        {
          id: "compliance-dashboard",
          label: "menu.dashboard",
          to: `${adminRoot}/compliance/compliance-center/dashboard`,
          roles: [UserPermissions.MENU_CHILD_COMPLIANCE_CENTER_DASHBOARD],
        },
        {
          id: "compliance-planning-scheduling",
          label: "menu.planning-scheduling",
          to: `${adminRoot}/compliance/compliance-center/planning-scheduling`,
          roles: [UserPermissions.MENU_CHILD_COMPLIANCE_CENTER_PLANNING],
        },
        {
          id: "compliance-center-execution",
          label: "menu.execution",
          to: `${adminRoot}/compliance/compliance-center/execution`,
          roles: [UserPermissions.MENU_CHILD_COMPLIANCE_CENTER_EXECUTION],
        },
        {
          id: "compliance-review-closeout",
          label: "menu.review-closeout",
          to: `${adminRoot}/compliance/compliance-center/review-closeout`,
          roles: [UserPermissions.MENU_CHILD_COMPLIANCE_CENTER_REVIEW],
        },
      ]
    },
    // Smart compliance is commented out in the current menu
  ]
}
```

### API Examples

#### API.complianceReportDashboard(filters)
Request example:
```json
{
  "plan_id": [12, 13]
}
```

Response example (shape):
```json
{
  "data": {
    "box": [
      {"key": "total_tasks", "value": 45},
      {"key": "completed", "value": 32},
      {"key": "pending", "value": 13}
    ],
    "task": {
      "priority": {"high": 15, "medium": 20, "low": 10},
      "answer": {"yes": 25, "no": 5, "partial": 7},
      "remediation": {"open": 8, "closed": 12},
      "completion": {"complete": 32, "incomplete": 13},
      "state": {"active": 28, "completed": 17}
    },
    "chart": {
      "task_overview": [...],
      "task_timeline": [...]
    }
  }
}
```

#### API.compliancePlanList({})
Response example (shape):
```json
{
  "data": [
    {
      "id": 101,
      "title": "Q4 Compliance Review",
      "information": {
        "framework_title": "ISO 27001",
        "manager_name": "John Smith",
        "time_frequency": "Quarterly",
        "time_start": "2024-10-01",
        "time_end": "2024-12-31",
        "objective": "Ensure compliance with ISO 27001 requirements"
      }
    }
  ]
}
```

#### API.taskBoard(filters)
Request example:
```json
{
  "title": "security",
  "framework_id": [12],
  "domain_id": [304],
  "item_category_id": [101],
  "item_type": "compliance",
  "section": "task-progress",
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
        "id": 201,
        "title": "Security Policy Review",
        "answer_int": 100,
        "item_type": "compliance",
        "framework_id": 12,
        "domain_id": 304,
        "item_category_id": 101,
        "assignees": [{"id": 7, "name": "Alex"}],
        "due_date": "2024-12-15",
        "priority": "high"
      }
    ]
  }
}
```

### Data Flow Overview
1. User navigates to compliance-center module sections.
2. Dashboard loads analytics data via `API.complianceReportDashboard()`.
3. Planning section manages plans via `API.compliancePlanList()`.
4. Execution/Approval sections use `API.taskBoard()` with appropriate filters.
5. Task interactions trigger state updates and board refreshes.
6. All sections respect user permissions and active framework context.

### Developer Notes
- **Error Handling**: Wrap API calls with try/catch blocks and surface errors via toast notifications.
- **Performance**: Use debounced API calls for search and filtering operations.
- **State Management**: Maintain consistent state across Kanban boards and modals.
- **Permissions**: Implement proper role-based access controls for all actions.
- **Testing**: Unit test state transitions, API payload construction, and component interactions.
- **Accessibility**: Ensure keyboard navigation and screen reader compatibility.

### Chart Components (for Developers)

#### Dashboard Charts
- **PriorityChart**: Shows task distribution by priority levels.
- **AnswerChart**: Displays compliance response patterns.
- **RemediationChart**: Tracks issues and corrective actions.
- **CompletionChart**: Shows progress across compliance activities.
- **StateChart**: Current status distribution of tasks.
- **GanttTimelineChart**: Visual timeline with task schedules.
- **TaskStackedChart**: User workload and task distribution.

#### Chart Data Structure
```javascript
// Example chart data structure
const chartData = {
  priority: {"high": 15, "medium": 20, "low": 10},
  answer: {"yes": 25, "no": 5, "partial": 7},
  completion: {"complete": 32, "incomplete": 13}
};
```

### API URIs (per service)
- Base URL: resolved from `baseUrl` in `@/constants/config.js`.

- Compliance services
  - complianceReportDashboard: POST `compliance/report/dashboard`
  - compliancePlanList: POST `compliance/plan/list`
  - compliancePlanAdd: POST `compliance/plan/add`
  - compliancePlanUpdate: POST `compliance/plan/update`

- Task services (shared with task module)
  - taskBoard: POST `task/board`
  - taskUpdate: POST `task/update`
  - taskStatus: POST `task/status`

- Related lookup services
  - lightDomainList: POST `assessment/domain/list-light`
  - governanceList: POST `governance/list`

Sample cURL (compliance dashboard):
```bash
curl -X POST "$BASE_URL/compliance/report/dashboard" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "plan_id": [12, 13]
  }'
```

Sample cURL (compliance plan list):
```bash
curl -X POST "$BASE_URL/compliance/plan/list" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{}'
```

### Implementation Notes
- **Reactive API**: Uses `onFetchResponse` for reactive data handling in dashboard.
- **Debounced Updates**: Implements `useDebounceFn` for search and filter operations.
- **State Persistence**: Maintains filter state across navigation and page refreshes.
- **Modal Management**: Centralized modal handling with consistent patterns.
- **Permission Checks**: Role-based access controls throughout the module.
- **Responsive Design**: Mobile-friendly layouts with responsive grid systems.

### Navigation and Permissions
- Router meta enforces roles from `@/utils/auth.roles.js`:
  - `MENU_MAIN_COMPLIANCE`, `MENU_SUB_COMPLIANCE_CENTER`, `MENU_CHILD_COMPLIANCE_CENTER_DASHBOARD`, `MENU_CHILD_COMPLIANCE_CENTER_PLANNING`, `MENU_CHILD_COMPLIANCE_CENTER_EXECUTION`, `MENU_CHILD_COMPLIANCE_CENTER_REVIEW`.
- Base path via `adminRoot` from `@/constants/config.js`.
- Role-based visibility controls for different compliance activities.

### i18n Keys (examples)
- `compliance.title`, `compliance.framework`, `compliance.manager`, `compliance.frequency`.
- `compliance.priority`, `compliance.answer`, `compliance.remediation`, `compliance.completion`, `compliance.state`.
- `tasks.to-be-completed`, `tasks.yes`, `tasks.partially`, `tasks.no`.
- `menu.compliance`, `menu.compliance-center`, `menu.compliance-dashboard`.

 
