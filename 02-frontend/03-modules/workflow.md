# Workflow Automation Submodule Documentation

## Overview

The **automation** submodule of the workflow system enables users to visually create, edit, and manage automated business workflows using a node-based interface. It is tightly integrated with n8n and supports a wide range of workflow nodes, triggers, and actions.

---

## Directory Structure

```
automation/
├── index.vue                  # Entry point for automation workflows
├── views/
│   ├── list/
│   │   ├── components/
│   │   │   ├── AddWorkflowModal.vue
│   │   │   ├── TopBoxes.vue
│   │   │   ├── WorkflowHistory.vue
│   │   │   └── WorkflowList.vue
│   │   └── index.vue
│   └── get/
│       ├── components/
│       │   ├── drawers/
│       │   │   ├── InputDrawer.vue
│       │   │   └── OutputDrawer.vue
│       │   ├── edges/
│       │   │   ├── CustomEdge.vue
│       │   │   └── CustomMarker.vue
│       │   ├── handlers/
│       │   │   ├── DefaultSourceHandler.vue
│       │   │   ├── DefaultTargetHandler.vue
│       │   │   ├── IfSourceHandler.vue
│       │   │   └── SwitchSourceHandler.vue
│       │   ├── modals/
│       │   │   ├── CodeModal.vue
│       │   │   ├── DefaultModal.vue
│       │   │   ├── HttpRequestModal.vue
│       │   │   ├── IfModal.vue
│       │   │   ├── JiraModal.vue
│       │   │   ├── ManualTriggerModal.vue
│       │   │   ├── NoOpModal.vue
│       │   │   ├── ScheduleTriggerModal.vue
│       │   │   ├── SetDataModal.vue
│       │   │   ├── SplitOutModal.vue
│       │   │   ├── StartModal.vue
│       │   │   ├── StickyNoteModal.vue
│       │   │   ├── SwitchModal.vue
│       │   │   └── WebhookModal.vue
│       │   ├── nodes/
│       │   │   ├── AiAgentNode.vue
│       │   │   ├── CodeNode.vue
│       │   │   ├── DefaultNode.vue
│       │   │   ├── HttpRequestNode.vue
│       │   │   ├── IfNode.vue
│       │   │   ├── JiraNode.vue
│       │   │   ├── ManualTriggerNode.vue
│       │   │   ├── NoOpNode.vue
│       │   │   ├── PostgresNode.vue
│       │   │   ├── ScheduleTriggerNode.vue
│       │   │   ├── SetDataNode.vue
│       │   │   ├── SettingTab.vue
│       │   │   ├── SplitOutNode.vue
│       │   │   ├── StartNode.vue
│       │   │   ├── StickyNoteNode.vue
│       │   │   ├── SwitchNode.vue
│       │   │   ├── WebhookNode.vue
│       │   │   └── _WebhookNode.vue
│       │   ├── ConnectionHandler.vue
│       │   ├── EditableLabel.vue
│       │   ├── ModalHandler.vue
│       │   ├── NodeHandler.vue
│       │   └── WorkflowVueFlow.vue
│       └── index.vue
```

---

## Main Components

- **WorkflowList.vue**: Displays a list of automation workflows.
- **AddWorkflowModal.vue**: Modal for creating new workflows.
- **WorkflowHistory.vue**: Shows execution history for workflows.
- **WorkflowVueFlow.vue**: Main visual workflow builder (drag-and-drop node editor).
- **Node Components**: Each node type (e.g., `StartNode.vue`, `SetDataNode.vue`, `HttpRequestNode.vue`, `IfNode.vue`, etc.) represents a step in the workflow.
- **Modal Components**: For configuring node details (e.g., `CodeModal.vue`, `HttpRequestModal.vue`, `IfModal.vue`, etc.).
- **Edge Components**: `CustomEdge.vue`, `CustomMarker.vue` for visual connections between nodes.
- **Handler Components**: For managing node/edge interactions and logic.
- **Drawer Components**: For input/output configuration.

---

## API Endpoints Used

All automation workflow operations are powered by n8n and use the following API endpoints (see `src/services/API.js`):

- `GET /n8n-api/api/v1/workflows` — List workflows
- `GET /n8n-api/api/v1/executions` — Workflow execution history
- `GET /n8n-api/api/v1/workflows/:id` — Workflow details
- `PUT /n8n-api/api/v1/workflows/:id` — Update workflow
- `POST /n8n-api/api/v1/workflows/:id/activate` — Activate workflow
- `POST /n8n-api/api/v1/workflows/:id/deactivate` — Deactivate workflow
- `POST /n8n-api/api/v1/workflows` — Create workflow
- `DELETE /n8n-api/api/v1/workflows/:id` — Delete workflow

All requests are authenticated using a static token from `.env` and proxied through the Vite dev server.

---

## Features

- Visual workflow builder with drag-and-drop node editing
- Support for a wide range of node types (triggers, actions, logic, integrations)
- Custom modals for node configuration
- Custom edges and handlers for advanced workflow logic
- Full integration with n8n for execution, activation, and management

---

## Extending Automation Workflows

- Add new node types by creating new components in `nodes/` and registering them in the builder.
- Add new modals for node configuration in `modals/`.
- Extend edge/handler logic for custom workflow behaviors.

---

## Component Details

This section provides a detailed breakdown of each component within the `automation` submodule.

### List View Components (`list/components/`)

- **`AddWorkflowModal.vue`**: A modal dialog that provides a form for creating a new automation workflow.
- **`TopBoxes.vue`**: Displays key metrics and summary statistics at the top of the workflow list, such as total workflows, active workflows, and execution counts.
- **`WorkflowHistory.vue`**: A component that fetches and displays a log of past workflow executions, including their status (success, failure) and timestamps.
- **`WorkflowList.vue`**: The main component for displaying all created automation workflows in a table or list format, with options to edit, delete, or view details.

### Workflow Builder Components (`get/components/`)

- **`WorkflowVueFlow.vue`**: The core canvas for the workflow editor, using `@vue-flow/core` to render the graph of nodes and edges. It orchestrates all visual aspects of the builder.
- **`ConnectionHandler.vue`**: Manages the logic for creating, validating, and handling connections (edges) between nodes.
- **`EditableLabel.vue`**: A simple UI component for text labels that can be edited in-place, used for renaming nodes or other elements.
- **`ModalHandler.vue`**: A manager component that dynamically renders the correct configuration modal based on the type of node that is selected.
- **`NodeHandler.vue`**: Manages all user interactions with nodes, including dragging, selection, deletion, and triggering configuration modals.

#### Drawers (`get/components/drawers/`)

- **`InputDrawer.vue`**: A side panel or drawer for configuring the input data and parameters for a selected node.
- **`OutputDrawer.vue`**: A side panel for viewing the output data generated by a node after execution.

#### Edges (`get/components/edges/`)

- **`CustomEdge.vue`**: A custom Vue component that defines the visual appearance and behavior of the connection lines between nodes.
- **`CustomMarker.vue`**: Defines the custom arrowhead or endpoint marker for the edges to indicate data flow direction.

#### Handlers (`get/components/handlers/`)

- **`DefaultSourceHandler.vue` / `DefaultTargetHandler.vue`**: Manage the source and target connection points (handles) for standard nodes.
- **`IfSourceHandler.vue`**: Manages the specific source connection logic for "If" nodes, providing separate handles for `true` and `false` output paths.
- **`SwitchSourceHandler.vue`**: Manages the source connection logic for "Switch" nodes, allowing for multiple output paths based on different conditions.

#### Modals (`get/components/modals/`)

This directory contains modals for configuring every type of workflow node:
- **`StartModal.vue`**: Configures the "Start" node, the entry point of every workflow.
- **`ManualTriggerModal.vue` / `ScheduleTriggerModal.vue` / `WebhookModal.vue`**: Configure trigger nodes for manual execution, scheduled runs (cron), or external webhooks.
- **`SetDataModal.vue`**: Configures the "Set" node, used for defining or modifying data variables within the workflow.
- **`IfModal.vue` / `SwitchModal.vue`**: Configure conditional logic for "If" and "Switch" nodes.
- **`HttpRequestModal.vue`**: Configures the "HTTP Request" node, including URL, method, headers, and body.
- **`CodeModal.vue`**: Provides a code editor for writing custom JavaScript for the "Code" node.
- **`JiraModal.vue`**: Configures Jira integration for actions like creating or updating issues.
- **`StickyNoteModal.vue`**: A simple text editor for the "Sticky Note" node, used for adding comments to the workflow.
- **`DefaultModal.vue`**: A fallback modal for nodes that do not have a specific configuration UI.
- **Other Modals**: `NoOpModal`, `SplitOutModal`, etc., provide configuration for their respective nodes.

#### Nodes (`get/components/nodes/`)

These components define the visual representation of each node in the workflow builder:
- **Trigger Nodes**: `StartNode.vue`, `ManualTriggerNode.vue`, `ScheduleTriggerNode.vue`, `WebhookNode.vue`.
- **Action/Logic Nodes**: `SetDataNode.vue`, `HttpRequestNode.vue`, `CodeNode.vue`, `IfNode.vue`, `SwitchNode.vue`, `AiAgentNode.vue`, `JiraNode.vue`, `PostgresNode.vue`.
- **Utility Nodes**: `StickyNoteNode.vue`, `NoOpNode.vue` (No Operation).
- **`DefaultNode.vue`**: A fallback component for rendering any node type that doesn't have a custom component.
- **`SettingTab.vue`**: A component likely used within a node's configuration modal to provide a tabbed interface for settings.

---

## Node Component Details

Below are detailed descriptions for each node component found in `get/components/nodes/`.

### AiAgentNode.vue
- Purpose: Integrates with AI agent functionality (chat, summarization, or decision-making). Exposes inputs for prompts, model selection, and output mapping.
- Key Props/Slots: `node` (node model), `onConfigure` (open modal), `onExecutePreview` (preview output)
- Modal/Settings: Uses a modal (likely `CodeModal.vue` or a dedicated AI modal) to configure prompts, credentials, and model params.
- Example use: Send aggregated data to AI for summarization and route results to downstream nodes.

### CodeNode.vue
- Purpose: Execute custom JavaScript logic within the workflow. Allows users to write small scripts that transform input data.
- Key Features: Inline code editor (from `CodeModal.vue`), preview execution, error handling, and result mapping.
- Best Practices: Keep scripts idempotent and avoid long-running operations.

### DefaultNode.vue
- Purpose: Fallback visual component when no custom node exists for a node type.
- Behavior: Renders generic title, icon, and basic controls (edit, delete).

### HttpRequestNode.vue
- Purpose: Perform HTTP requests (GET/POST/PUT/DELETE) to external APIs.
- Key Config: URL, method, headers, body, auth settings — configured via `HttpRequestModal.vue`.
- Notes: Support for templated fields (handlebars), mapping of response to `output`.

### IfNode.vue
- Purpose: Conditional branching node. Evaluates an expression and routes flow to `true` or `false` outputs.
- Config: Expression editor (in `IfModal.vue`), test harness for expression evaluation, and path labeling.
- Integration: Works with edges that include a `condition` and `sourceHandle` values.

### JiraNode.vue
- Purpose: Integrate with Jira — create/update issues, query, or transition workflows.
- Config: Jira server, credentials, project, issue type, fields mapping (configured via `JiraModal.vue`).

### ManualTriggerNode.vue
- Purpose: Trigger workflows manually via UI. Useful for testing or human-in-the-loop flows.
- Config: Optional payload template and permissions.

### NoOpNode.vue
- Purpose: Utility node that performs no operation. Useful for grouping, comments, or placeholders.
- Behavior: Passes input to output unmodified.

### PostgresNode.vue
- Purpose: Interact with Postgres databases — queries, inserts, and updates.
- Config: Connection settings, SQL query or ORM-like options, parameter mapping.
- Security Note: Avoid storing raw DB credentials in node config; prefer referencing secure store or environment variables.

### ScheduleTriggerNode.vue
- Purpose: Cron-like scheduled trigger to run workflows at defined intervals.
- Config: CRON expression, timezone, and optional start/end dates.

### SetDataNode.vue
- Purpose: Set or mutate data within the workflow (key/value assignment, JSON path changes).
- Key Features: Visual editor for mapping input paths to output keys, quick expressions.

### SettingTab.vue
- Purpose: Reusable settings UI for nodes, provides tabbed configuration sections (General, Advanced, Auth, Mappings).
- Reuse: Used by many modals to present consistent configuration UX.

### SplitOutNode.vue
- Purpose: Split a single input into multiple outputs (e.g., iterate over array items and route each item separately).
- Behavior: Generates multiple downstream items; edges and downstream nodes must support array handling.

### StartNode.vue
- Purpose: Entry point of workflows — often invisible in execution but necessary for visual flow.
- Behavior: Accepts no input, has output handle(s), and is the origin for triggers.

### StickyNoteNode.vue
- Purpose: Visual annotation for workflow designers, holds descriptive text.
- Behavior: Not executed; purely UI helper.

### SwitchNode.vue
- Purpose: Multi-case conditional branching (like a switch/case). Routes to different outputs based on evaluated value.
- Config: Cases list, default case, expression or path to evaluate.
- Integration: Works with edges having `condition.case` in their `data`.

### WebhookNode.vue
- Purpose: Expose an HTTP endpoint to trigger the workflow. Configured with path, methods, auth, and optional payload templates.
- Notes: Security and CORS should be managed at the proxy or n8n level.
 
---

## Handler Components Details

Below are detailed descriptions for handler components in `get/components/handlers/`.

### ConnectionHandler.vue
- Purpose: Core connection validation and lifecycle management. Intercepts attempts to connect two nodes and validates handle types, node compatibility, and avoids cycles.
- Key Behaviors:
  - Validates `source` and `target` node types and handle compatibility.
  - Normalizes `sourceHandle`/`targetHandle` naming conventions (e.g., `if-out-true`, `case-2`).
  - Attaches `data.condition` or default metadata on new edges when required.
  - Emits events for UI feedback (show invalid connection toast, animate node, etc.).
- Integration: Used by `WorkflowVueFlow.vue` to gate new edge creation.

### DefaultSourceHandler.vue / DefaultTargetHandler.vue
- Purpose: Provide standard source/target handle behaviors for most node types.
- Key Behaviors:
  - Provide drag/drop handles with consistent naming.
  - Attach default metadata to edges created from these handles.
  - Offer UI affordances (tooltips, small badges) indicating handle purpose.

### IfSourceHandler.vue
- Purpose: Specialized source handler for `If` nodes that provides separate handles for `true` and `false` outputs.
- Key Behaviors:
  - Exposes two handles: `if-out-true`, `if-out-false` (naming is used by `ConnectionHandler` and edge objects).
  - When an edge is created from these handles, the handler may add a `condition.type` hint to edge `data` to indicate the intended branch.
  - Works with `IfModal.vue` to validate the expression and test sample values during configuration.

### SwitchSourceHandler.vue
- Purpose: Specialized source handler for `Switch` nodes to support multiple case handles.
- Key Behaviors:
  - Dynamically render case handles (e.g., `case-0`, `case-1`, ... `default`) based on node configuration.
  - On new connections, annotate edge `data.condition.case` with the case index/value.
  - Coordinate with `SwitchModal.vue` for case configuration and default path handling.

---

## Modal Components Details

This section documents the configuration modals under `get/components/modals/`.

### StartModal.vue
- Purpose: Configure the start node and its behavior in the visual editor.
- Fields: Name/label, description, initial metadata.

### ManualTriggerModal.vue
- Purpose: Configure manual trigger options.
- Fields: Payload template, user permissions, quick-run options.

### ScheduleTriggerModal.vue
- Purpose: Configure cron-based schedules.
- Fields: CRON expression, timezone selector, start/end dates, backfill options.

### WebhookModal.vue
- Purpose: Configure webhook endpoints used by `WebhookNode.vue`.
- Fields: Path, allowed methods, auth options, sample payloads. Includes instructions about proxying and security.

### SetDataModal.vue
- Purpose: Configure `SetDataNode.vue`. Map input paths to output keys or set static values.
- UI: Path picker, expression input, preview output mapping.

### IfModal.vue
- Purpose: Configure conditional expressions used by `IfNode.vue`.
- Fields: Expression editor, test harness with sample input, human-readable summary.
- Validation: Validates syntax and attempts to evaluate the expression against sample payloads.

### SwitchModal.vue
- Purpose: Configure multiple case values for `SwitchNode.vue`.
- Fields: List of cases (value + label), default case, evaluation path

### HttpRequestModal.vue
- Purpose: Configure HTTP requests for `HttpRequestNode.vue`.
- Fields: URL, method, headers, body, authentication (e.g., bearer, basic), templating support.
- Features: Save and reuse common request templates, test call button with sample output preview.

### CodeModal.vue
- Purpose: Edit JavaScript for `CodeNode.vue`.
- Features: Embedded code editor with syntax highlighting, run/test button, console output, error highlighting.
- Safety: The editor runs in a sandboxed preview environment (UI-level) and warns about long-running code.

### JiraModal.vue
- Purpose: Configure Jira integrations.
- Fields: Jira host, authentication method, project, issue type, field mappings, test connection.

### StickyNoteModal.vue
- Purpose: Provide a multi-line text editor for `StickyNoteNode.vue` content.
- Fields: Title, body, formatting options.

### DefaultModal.vue
- Purpose: Generic fallback modal for nodes that don't require special UIs.
- Fields: Generic JSON editor or key/value pairs.

### NoOpModal.vue, SplitOutModal.vue, SetDataModal.vue
- Purpose: Modals for their respective nodes — simple configuration for NoOp, SplitOut behavior or SetData mappings.

### Additional Modals
- **`CodeModal.vue`** - JavaScript code editor
- **`HttpRequestModal.vue`** - HTTP request configuration
- **`IfModal.vue`** - If expression config and testing
- **`JiraModal.vue`** - Jira integration settings
- **`ScheduleTriggerModal.vue`** - Scheduling settings
- **`StartModal.vue`** - Start node basic settings
- **`WebhookModal.vue`** - Webhook endpoint configuration

---
