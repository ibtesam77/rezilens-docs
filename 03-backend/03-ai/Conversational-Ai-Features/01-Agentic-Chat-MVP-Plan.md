# 🧩 DIGRC Agentic Chat Assistant - MVP Plan 


## **Preface**

This document outlines the **MVP** plan for the **DIGRC Agentic Chat Assistant** — an initiative to extend the DIGRC conversational platform with intelligent, action-oriented capabilities through the introduction of **Agents** and **Tools**.

The MVP represents a collaborative effort between **frontend** and **backend** development to validate the technical feasibility, architectural flow, and user experience of interactive, multi-step conversational actions within the DIGRC ecosystem.

**Contributors:**

* **Amirhussein Heydari – Frontend Development**
  Responsible for extending the existing chat interface to support interactive message types (lists, forms, links), integrating real-time Socket.IO events, and ensuring a smooth, intuitive user experience for multi-step Agent interactions.

* **Mehdi Shokohifar – Backend Architecture & Planning**
  Responsible for system design, Agent and Tool framework implementation, mock service provisioning, and backend orchestration through Socket.IO event handling and conversation state management.

Together, this MVP aims to establish a strong foundation for future DIGRC Agentic capabilities — enabling users to move from static information retrieval toward dynamic, AI-guided operational execution.



### **1. Overview**

This MVP introduces a new concept called **Agent** within the DIGRC Chat Assistant ecosystem.
The goal is to evolve the chat interface from being purely knowledge-driven to also being **action-capable**, enabling users to perform real operations directly through conversation.

Agents serve as **action executors**, composed of multiple **Tools** that encapsulate specific tasks (e.g., adding a risk, finding an asset, assigning a control).
This allows DIGRC users to **interact conversationally** while performing structured operations with multi-step guidance from the system.

---

### **2. Core Concepts**

#### **2.1 Agents **

* Agents are operational entities designed to perform actions.
* Each Agent binds one or more **Tools**, which represent concrete system functions.
* Tools define:

  * Input parameters (mandatory and optional fields)
  * Output format (e.g., JSON or link response)
  * Validation rules
  * Execution logic (mocked for MVP)

**Example Agent:**

> **DIGRC Staff Agent**
> Tools:
>
> * `FindRiskTool`
> * `AddRiskTool`
> * `AddAssetTool`

---

### **3. Objectives of the MVP**

1. **Define and register Agents and their Tools.**
2. **Enable chat-based action execution** through multi-step guided conversations.
3. **Implement socket-based real-time communication** for interactive tool invocation and result streaming.
4. **Demonstrate end-to-end flow** — from intent recognition to final tool result confirmation.
5. **Use mock backend services** to simulate tool execution responses.

---

### **4. System Architecture (MVP View)**

#### **4.1 Components**

| Layer                     | Description                                                                                                                       |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend (Chat UI)**    | Chat interface for users; displays LLM responses, input requests, and tool results using dynamic UI blocks (lists, forms, links). |
| **Backend (Chat Engine)** | Orchestrates LLM logic, intent routing, Agent and Tool invocation, and message signaling.                                         |
| **Agent Layer**           | Defines Agents and their bound Tools; manages metadata and invocation logic.                                                      |
| **Tool Layer**            | Contains executable or mockable actions. For MVP, returns mocked responses via REST or internal handlers.                         |
| **Socket.IO Layer**       | Handles real-time messaging, streaming responses, and signaling events for the frontend.                                          |

---

### **5. MVP Flow**

#### **Example Flow: Add a New Risk**

1. **User Prompt:**

   > “Add a new risk for Cloud Infrastructure.”

2. **LLM Intent Resolution:**
   → Recognizes intent: `add_risk`
   → Routes to `DIGRC Staff Agent`
   → Selects `AddRiskTool`

3. **Agent Initiates Multi-Step Conversation:**

   * Requests required inputs sequentially (title, asset, owner, etc.).
   * Displays lists for similar risks (mocked data).
   * Waits for user selections.

4. **Frontend Interaction:**

   * Non-text UI components: list selections, dropdowns, confirm buttons.
   * All communication handled via Socket.IO events.

5. **Tool Execution:**

   * `AddRiskTool.execute()` is triggered with gathered parameters.
   * Returns mocked response: `{ "result": "success", "risk_link": "https://digrc.app/risk/123" }`

6. **Final Output:**
   Chat displays confirmation and result link:

   > ✅ Risk created successfully. [View Risk → link]

---

### **6. Backend Implementation Plan**

#### **Stage 1: Agent & Tool Framework**

* Create `Agent` model/class:

  ```python
  class Agent:
      def __init__(self, id, name, tools):
          self.id = id
          self.name = name
          self.tools = tools
  ```
* Create base `Tool` interface:

  ```python
  class Tool:
      name: str
      input_schema: dict
      output_schema: dict
      async def execute(self, payload): ...
  ```
* Register tools under `DIGRC Staff Agent`.

#### **Stage 2: Agent Registry**

* Implement registry to:

  * Store all Agents and tool mappings.
  * Allow lookup by intent or name.
  * Return metadata for frontend visualization.

#### **Stage 3: Tool Invocation & Mock Services**

* Create mock handlers (e.g., `mock_add_risk`, `mock_find_risk`).
* Each mock service returns structured data for display.

#### **Stage 4: Signal and Event Flow**

* Extend existing Socket.IO event system:

  * `prompt_user` — ask for next field.
  * `show_list` — send selectable items.
  * `execute_tool` — trigger tool execution.
  * `tool_result` — return mock response.

#### **Stage 5: Conversation Engine**

* Implement stateful dialog manager to:

  * Track collected inputs.
  * Identify missing fields.
  * Re-prompt as needed until complete.
  * Pass final payload to Tool executor.

---

### **7. Frontend Implementation Plan**

#### **Stage 1: UI Components**

* Extend chat renderer with message type detection:

  * `text` — standard response.
  * `list` — selectable cards.
  * `form` — inline data entry fields.
  * `link` — result summary.

#### **Stage 2: Real-Time Socket Events**

* Handle:

  * `prompt_user` → render inline input.
  * `show_list` → render selectable items.
  * `tool_result` → render result summary.

#### **Stage 3: Multi-Step Flow**

* Manage frontend state per session.
* Maintain a visual cascade of question/response pairs.
* Provide loading states while waiting for LLM or tool responses.

---

### **8. Mock Data and Tools (MVP)**

| Tool           | Mock Endpoint     | Example Output                                                            |
| -------------- | ----------------- | ------------------------------------------------------------------------- |
| `FindRiskTool` | `/mock/find_risk` | `[{"id":1,"title":"Cloud Outage Risk"}, {"id":2,"title":"SaaS Failure"}]` |
| `AddRiskTool`  | `/mock/add_risk`  | `{"status":"success","risk_link":"https://digrc.app/risk/123"}`           |
| `AddAssetTool` | `/mock/add_asset` | `{"status":"success","asset_id":45}`                                      |

---

### **9. MVP Success Criteria**

✅ Agents and Tools defined and registered.
✅ Multi-step conversation flow works via Socket.IO.
✅ Mock tool executions return correct structured results.
✅ Frontend displays non-text components (list, link, form).
✅ End-to-end simulated task (e.g. Add Risk) completes successfully.

---

