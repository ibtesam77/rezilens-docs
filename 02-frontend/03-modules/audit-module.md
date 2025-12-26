## Audit Module — User Manual

### Document Information
- Author: Javad Karimi
- Module: Audit Module
- Date: 2025-09-30
- Version: 1.0
 

### Overview
The Audit Module provides a comprehensive platform for managing audit programs and projects across frameworks. It offers planning, template management, execution, monitoring, and approval workflows for audit tasks. The module includes dashboard analytics, plan/program management, execution with Kanban boards, and review/approval processes to ensure audit coverage and operational assurance.

### Who can use this
- Users with access to the Audit menu.
- Additional permissions may be required to create programs/plans, manage templates, execute audits, or approve findings.
- Role-based access controls determine visibility and actions available to each user.

### Sections
- **Dashboard**: Analytics and reporting with charts showing audit status, completion rates, timelines, and findings.
- **Planning & Scheduling**: Create and manage audit programs/plans with objectives, timelines, and resources.
- **Template**: Manage audit templates, forms, and checklists.
- **Execution**: Task execution board with Kanban workflow for audit activities and checklists.
- **Review & Closeout**: Approval workflow for completed audit tasks and activities.

### Navigation Menu
The audit module is accessible through the main navigation menu:

- **Audit** (Main Menu)
  - **Audit Center** (Sub Menu)
    - **Dashboard** - Analytics and reporting
    - **Template** - Templates, forms, and checklists
    - **Planning & Scheduling** - Program/plan management
    - **Execution** - Audit execution board
    - **Review & Closeout** - Approval workflow

### Dashboard
The dashboard provides comprehensive analytics and reporting capabilities with visual charts and metrics.

- **Top Boxes**: Key performance indicators and summary statistics.
- **Priority Chart**: Distribution of audit tasks by priority level.
- **Answer Chart**: Response patterns and completion status.
- **Remediation Chart**: Issues and corrective actions tracking.
- **Completion Chart**: Progress tracking across audit activities.
- **State Chart**: Current status distribution of all audit tasks.
- **Gantt Timeline**: Visual timeline showing task schedules and dependencies.
- **Task Stacked Chart**: Auditor workload and task distribution.
- **Audit Chart**: Audit-specific overview where available.

- **Filters**
  - Plan/Program: Filter dashboard data by specific audit plans or programs.

### Template
Create and manage audit templates and forms used during execution.

- **Template Management**
  - Create new templates and forms
  - Manage template checklists
  - View teams and assignments

### Planning & Scheduling
Create and manage audit programs/plans with detailed objectives, timelines, and resource allocation.

- **Program/Plan Management**
  - Create new audit programs and plans with objectives and timelines.
  - View existing plans with framework, manager, and frequency details.
  - Set start and end dates for audit activities.
  - Define objectives and scope.

- **Plan Actions**
  - **View**: Review plan details including framework, manager, frequency, and objectives.
  - **Execute**: Navigate to execution phase for active audit work.
  - **Edit**: Modify plan parameters and objectives.
  - **Archive**: Move completed plans to historical records.

- **Plan Information**
  - Title: Descriptive name for the audit plan.
  - Framework: Associated framework.
  - Manager: Responsible person for plan execution.
  - Frequency: How often the audit occurs.
  - Start/End Dates: Timeline for audit activities.
  - Objective: Clear goals and success criteria.

### Execution
Active audit work execution with Kanban board interface for task management.

- **Kanban Board States**
  - **To Be Completed**: Tasks that haven't been started or answered.
  - **Yes**: Tasks completed successfully (100%).
  - **Partially**: Tasks partially completed (50%).
  - **No**: Tasks not completed or failed (0%).

- **Filters**
  - Title: Search tasks by name or description.
  - Framework: Filter by framework.
  - Domain: Narrow down to specific framework domains.
  - Plan: Focus on tasks from specific audit plans.

- **Task Actions**
  - **View Details**: Open task to see full information, evidences, and history.
  - **Update Progress**: Modify task status and completion percentage.
  - **Add Evidence**: Upload supporting documents and references.
  - **Comment**: Add notes and activity logs.
  - **Move Between States**: Drag tasks between Kanban columns where allowed.

### Review & Closeout
Approval workflow for completed audit tasks and final review processes.

- **Approval States**
  - **Submitted**: Tasks completed and submitted for review.
  - **Under Review**: Tasks currently being reviewed by approvers.
  - **Approved**: Tasks that have passed final approval.

- **Review Actions**
  - **Review Details**: Examine task completion and supporting evidence.
  - **Approve**: Accept completed tasks and mark as approved.
  - **Request Changes**: Send tasks back for additional work or clarification.
  - **Reject**: Reject tasks that don't meet standards.

- **Filters**
  - Title: Search tasks by name or description.
  - Framework: Filter by framework.
  - Domain: Narrow down to specific framework domains.
  - Plan: Focus on tasks from specific plans.
  - Type: Filter by task type (audit, compliance, etc.).
  - Priority: Filter by task priority level.
  - State: Filter by current task status.

### States and Workflow
- **To Be Completed**: Tasks not yet started or answered.
- **Yes (100%)**: Fully complete with evidence.
- **Partially (50%)**: Tasks with partial completion or incomplete evidence.
- **No (0%)**: Tasks requiring remediation.
- **Submitted**: Tasks completed and awaiting review.
- **Under Review**: Tasks being evaluated by approvers.
- **Approved**: Tasks that have passed final approval.

**Notes:**
- State transitions are controlled by user permissions and workflow rules.
- Some transitions may be restricted to maintain data integrity.
- Approval workflows may require specific reviewer roles.

### Creating an Audit Plan
1. Navigate to Planning & Scheduling section.
2. Click "Add Program/Plan" button.
3. Fill in plan details:
   - Title and description
   - Associated framework
   - Manager assignment
   - Frequency and timeline
   - Objectives and success criteria
4. Save the plan; it becomes available for execution.

### Executing Audit Tasks
1. Navigate to Execution section.
2. Use filters to focus on relevant tasks.
3. Click on task cards to view details.
4. Update task progress and add evidence.
5. Move tasks between states as work progresses.
6. Submit completed tasks for review.

### Reviewing and Approving
1. Navigate to Review & Closeout section.
2. Review submitted tasks and evidence.
3. Approve tasks or request changes.
4. Track approval status and completion rates.

### Best Practices
- **Planning**: Set clear objectives and realistic timelines.
- **Execution**: Regularly update task progress and maintain supporting evidence.
- **Review**: Thoroughly examine evidence before approval.
- **Documentation**: Keep detailed records of audit activities and decisions.
- **Communication**: Use comments and activity logs to maintain transparency.

### Troubleshooting
- **Can't see tasks**: Check framework/domain filters and user permissions.
- **Drag-and-drop not working**: Verify state transition permissions and workflow rules.
- **Missing evidence**: Ensure files are properly uploaded and visible in task details.
- **Approval issues**: Confirm user has appropriate reviewer permissions.

### Data and Access
Your view respects your permissions and active frameworks. Historical records remain accessible based on your role and the audit plan's lifecycle stage.

### Technical Reference (for Developers)

#### Directory Structure
``` 
src/modules/app/audit/
├── index.vue                           # Main audit module wrapper
├── router/
│   └── routes.js                       # Route definitions for audit modules
└── modules/
    ├── audit-center/
    │   ├── index.vue                   # Audit center wrapper with child routes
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
    │       ├── template/
    │       │   ├── index.vue          # Template management (forms, checklists)
    │       │   └── components/
    │       │       ├── AddFormModal.vue
    │       │       ├── AuditFormComponent.vue
    │       │       ├── AuditTemplateComponent.vue
    │       │       ├── ViewForm.vue
    │       │       ├── ViewTeamModal.vue
    │       │       └── ViewTemplate.vue
    │       ├── planning-scheduling/
    │       │   ├── index.vue          # Program/plan management interface
    │       │   └── components/
    │       │       ├── AddProgramModal.vue
    │       │       └── AddProjectModal.vue
    │       ├── execution/
    │       │   ├── index.vue          # Audit execution Kanban board
    │       │   └── components/
    │       │       └── FilterSection.vue
    │       └── review-closeout/
    │           ├── index.vue          # Review and approval Kanban board
    │           └── components/
    │               └── FilterSection.vue
    └── smart-audit/
        ├── index.vue                  # Smart audit module (optional)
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
  - `API.auditReportDashboard(planIds)`: Dashboard analytics data.
  - `API.auditPlanList({})`: Audit plans listing.
  - `API.auditPlanAdd({})`: Add audit plan.
  - `API.auditTemplateList({})`: List audit templates.
  - `API.auditFormList({})`: List audit forms.
  - `API.auditCheckList({})`: List checklist items.
  - `API.auditItemList({})`: List audit items.
  - `API.auditReportCalendar({})`: Calendar data.
  - `API.auditReportDetail({})`: Detailed report data.
  - `API.taskBoard(filters)`: Task board data for execution and approval.

Typical filters payload shape (task board):
```json
{
  "title": "",
  "framework_id": "" | number | number[],
  "domain_id": "" | number | number[],
  "item_category_id": "" | number | number[],
  "item_type": "audit",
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
const {data: dashboardData, isFetching, onFetchResponse} = API.auditReportDashboard(planIdList);

const boxesData = ref(null);
const auditData = ref(null);

onFetchResponse(() => {
  const data = dashboardData.value?.data;
  if (data) {
    boxesData.value = data.box;
    auditData.value = data;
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
const viewFormModalId = "view_form_modal";
const addProgramModalId = "add_program_modal";

function addNewProgram(){
  selectedPlan.value = undefined;
  openAddProgramModal();
}

function openViewFormModal(item){
  selectedPlan.value = {...item};
  showModalById(viewFormModalId);
}
```

#### Menu Structure (from `src/constants/menu.js`)
```javascript
{
  id: "audit",
  label: "menu.audit",
  to: `${adminRoot}/audit`,
  roles: [UserPermissions.MENU_MAIN_AUDIT],
  subs: [
    {
      id: "audit-center",
      label: "menu.audit-center",
      to: `${adminRoot}/audit/audit-center`,
      roles: [UserPermissions.MENU_SUB_AUDIT_CENTER],
      subs: [
        { id: "audit-dashboard", label: "menu.dashboard", to: `${adminRoot}/audit/audit-center/dashboard`, roles: [UserPermissions.MENU_CHILD_AUDIT_CENTER_DASHBOARD] },
        { id: "audit-template", label: "menu.template", to: `${adminRoot}/audit/audit-center/template`, roles: [UserPermissions.MENU_CHILD_AUDIT_CENTER_TEMPLATE] },
        { id: "audit-planning-scheduling", label: "menu.planning-scheduling", to: `${adminRoot}/audit/audit-center/planning-scheduling`, roles: [UserPermissions.MENU_CHILD_AUDIT_CENTER_PLANNING] },
        { id: "audit-execution", label: "menu.execution", to: `${adminRoot}/audit/audit-center/execution`, roles: [UserPermissions.MENU_CHILD_AUDIT_CENTER_EXECUTION] },
        { id: "audit-review-closeout", label: "menu.review-closeout", to: `${adminRoot}/audit/audit-center/review-closeout`, roles: [UserPermissions.MENU_CHILD_AUDIT_CENTER_REVIEW] },
      ]
    },
    // Smart audit is commented out in the current menu
  ]
}
```

### API Examples

#### API.auditReportDashboard(planIds)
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

#### API.auditPlanList({})
Response example (shape):
```json
{
  "data": [
    {
      "id": 101,
      "title": "Q4 Internal Audit",
      "information": {
        "framework_title": "ISO 27001",
        "manager_name": "John Smith",
        "time_frequency": "Quarterly",
        "time_start": "2024-10-01",
        "time_end": "2024-12-31",
        "objective": "Perform internal audit against ISO 27001 controls"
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
  "item_type": "audit",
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
        "title": "Access Control Review",
        "answer_int": 100,
        "item_type": "audit",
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
1. User navigates to audit-center module sections.
2. Dashboard loads analytics data via `API.auditReportDashboard()`.
3. Planning section manages plans via `API.auditPlanList()`.
4. Template section lists templates and forms via `API.auditTemplateList()` and `API.auditFormList()`.
5. Execution/Approval sections use `API.taskBoard()` with appropriate filters.
6. Task interactions trigger state updates and board refreshes.
7. All sections respect user permissions and active framework context.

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
- **AnswerChart**: Displays response patterns.
- **RemediationChart**: Tracks issues and corrective actions.
- **CompletionChart**: Shows progress across audit activities.
- **StateChart**: Current status distribution of tasks.
- **GanttTimelineChart**: Visual timeline with task schedules.
- **TaskStackedChart**: Auditor workload and task distribution.
- **AuditChart**: Audit-specific KPIs where implemented.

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

- Audit services
  - auditReportDashboard: POST `audit/report/dashboard`
  - auditPlanList: POST `audit/plan/list`
  - auditPlanAdd: POST `audit/plan/add`
  - auditReportDetail: POST `audit/report/detail`
  - auditReportCalendar: POST `audit/report/calendar`
  - auditItemList: POST `audit/item/list`
  - auditFormList: POST `audit/form/list`
  - auditTemplateList: POST `audit/template/list`
  - auditTemplateCheckList: POST `audit/template/checklist`

- Task services (shared with task module)
  - taskBoard: POST `task/board`
  - taskUpdate: POST `task/update`
  - taskStatus: POST `task/status`

### Implementation Notes
- **Reactive API**: Uses `onFetchResponse` for reactive data handling in dashboard.
- **Debounced Updates**: Implements `useDebounceFn` for search and filter operations.
- **State Persistence**: Maintains filter state across navigation and page refreshes.
- **Modal Management**: Centralized modal handling with consistent patterns.
- **Permission Checks**: Role-based access controls throughout the module.
- **Responsive Design**: Mobile-friendly layouts with responsive grid systems.

### Navigation and Permissions
- Router meta enforces roles from `@/utils/auth.roles.js`:
  - `MENU_MAIN_AUDIT`, `MENU_SUB_AUDIT_CENTER`, `MENU_CHILD_AUDIT_CENTER_DASHBOARD`, `MENU_CHILD_AUDIT_CENTER_TEMPLATE`, `MENU_CHILD_AUDIT_CENTER_PLANNING`, `MENU_CHILD_AUDIT_CENTER_EXECUTION`, `MENU_CHILD_AUDIT_CENTER_REVIEW`.
- Base path via `adminRoot` from `@/constants/config.js`.
- Role-based visibility controls for different audit activities.

### i18n Keys (examples)
- `audit.title`, `audit.framework`, `audit.manager`, `audit.frequency`.
- `audit.priority`, `audit.answer`, `audit.remediation`, `audit.completion`, `audit.state`.
- `tasks.to-be-completed`, `tasks.yes`, `tasks.partially`, `tasks.no`.
- `menu.audit`, `menu.audit-center`, `menu.audit-dashboard`, `menu.template`.

 
