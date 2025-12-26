# AG-UI ↔ MCP Backend Intercommunication & Responsibilities (Updated for Mixed Transport)

## 1. Purpose

This document describes the **backend-centric architecture, responsibilities, and inter-communication flow** between the following components:

* **Core-AI (MCP Client / Agent Runtime)**
* **Signal Handler**
* **Notification Service**
* **MCP Servers (Mock / Real Actions)**
* **Frontend (CopilotKit via AG-UI over Socket.IO)**

It now includes support for a **mixed transport model** where user requests are sent via REST, and agent streaming responses are delivered via Socket.IO.

---

## 2. High-Level Architecture

```
Frontend
 ├─ Sends REST POST → /agent/run
 └─ Subscribes Socket.IO → agui:event (streamed output)

Backend
 ├─ REST handler → queues / starts agent run
 ├─ Core-AI (MCP Client) → runs agent logic
 ├─ Signal Handler → emits AG-UI events
 └─ Notification Service → streams events to Socket.IO

MCP Servers
 └─ Respond to Core-AI tool calls (mock or real)
```

Key principles:

* MCP is **backend-only**
* Frontend never calls MCP directly
* AG-UI is the **only protocol exposed to the frontend**
* REST is used for submitting requests; Socket.IO is used for streaming responses

---

## 3. Component Responsibilities

### 3.1 Core-AI (MCP Client / Agent Runtime)

**Responsibilities:**

* Interpret user input from REST payloads
* Maintain agent state and execution flow
* Decide when to call MCP tools
* Act as the **MCP client**
* Produce **semantic signals** for AG-UI events

**Does NOT:**

* Emit events directly over transport
* Know frontend specifics

---

### 3.2 MCP Servers (Mock / Real Actions)

**Responsibilities:**

* Provide tool execution capabilities
* Validate inputs and return structured results

**Does NOT:**

* Emit AG-UI events
* Communicate directly with frontend

---

### 3.3 Signal Handler

**Responsibilities:**

* Receive agent signals from Core-AI
* Convert internal agent states into AG-UI events
* Maintain proper event ordering (tool_call → tool_result → message → done)
* Include session/run context for routing via Notification Service

**Does NOT:**

* Handle transport details

---

### 3.4 Notification Service

**Responsibilities:**

* Manage Socket.IO connections and rooms
* Deliver AG-UI events to frontend clients
* Maintain event order per session/run

**Does NOT:**

* Interpret AG-UI semantics
* Call MCP tools
* Modify agent logic

---

### 3.5 Frontend (CopilotKit)

**Responsibilities:**

* Send user requests via REST (`/agent/run`)
* Connect to Socket.IO and subscribe to `agui:event`
* Render messages, tool calls, progress, errors, and done events
* Send user responses to action requests if needed

**Does NOT:**

* Know MCP exists
* Execute tools
* Perform agent reasoning
* Know transport details beyond AG-UI events

---

## 4. Inter-Communication Flow (REST + Socket.IO)

### Step 1: User Sends REST Request

* Frontend emits POST `/agent/run` with session ID
* REST handler validates input and triggers agent run asynchronously
* Returns HTTP 202 Accepted immediately

### Step 2: Agent Execution Begins

* Core-AI starts agent logic
* Core-AI sends semantic signals to Signal Handler
* Signal Handler emits initial AG-UI events (e.g., `message`, `status: thinking`)

### Step 3: MCP Tool Invocation

* Core-AI calls MCP server (backend-only)
* Signal Handler emits `tool_call` event before the call
* MCP server responds
* Signal Handler emits `tool_result` event after the call

### Step 4: Streaming Events via Socket.IO

* Notification Service pushes AG-UI events to the correct session room over Socket.IO
* Frontend renders streamed events in real-time

### Step 5: Completion

* Core-AI finishes run
* Signal Handler emits `done` event
* Notification Service closes run stream

---

## 5. AG-UI Event Ownership

| Event       | Produced By            | Transported By                   |
| ----------- | ---------------------- | -------------------------------- |
| message     | Signal Handler         | Notification Service → Socket.IO |
| tool_call   | Signal Handler         | Notification Service → Socket.IO |
| tool_result | Signal Handler         | Notification Service → Socket.IO |
| error       | Signal Handler/Core-AI | Notification Service → Socket.IO |
| done        | Signal Handler         | Notification Service → Socket.IO |

---

## 6. Error Handling Strategy

* MCP errors → AG-UI `error` event
* Recoverable errors → continue emitting events
* Fatal errors → followed by `done`
* Frontend never retries MCP calls; backend is responsible for retries or failover

---

## 7. Key Architectural Rules

1. MCP traffic is never exposed externally
2. AG-UI is the only frontend contract
3. Signal Handler is the single AG-UI authority
4. Notification Service handles transport only (Socket.IO)
5. REST is only for submitting requests; streaming responses must use Socket.IO
6. Frontend is stateless regarding agent logic

---

## 8. Advantages of Mixed Transport Model

* Supports long-running agent executions without HTTP timeouts
* REST is stateless and simple for submission
* Socket.IO allows streaming incremental updates
* Frontend can reconnect to Socket.IO for real-time updates
* Easy to maintain separation between transport and semantics

---

## 9. Summary

This architecture supports **REST for input + Socket.IO for streaming AG-UI output**, ensuring:

* **Core-AI** handles agent logic and MCP tool calls
* **Signal Handler** translates agent state into AG-UI events
* **Notification Service** streams AG-UI events via Socket.IO
* **Frontend (CopilotKit)** consumes AG-UI events without knowing transport or MCP

AG-UI remains the canonical contract, and MCP stays fully backend-only.
