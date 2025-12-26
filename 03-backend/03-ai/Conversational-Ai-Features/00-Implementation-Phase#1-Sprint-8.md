## 🧾 Phase #1 Implementation Report: Conversational Chat Interface (AI Features)

### 📘 Project Overview

**Product Name:** diGRC
**Primary Domain:** Governance, Risk, and Compliance (GRC)
**Objective:** Enhance user experience through an AI-powered conversational interface that allows users to interact with the system (e.g., add issues, add risks, and perform internal operations) via natural language.

This document summarizes the implementation of **Phase #1** of the Conversational Chat Interface, focusing on foundational architecture, agent definition, tool configuration, and integration with internal diGRC APIs.

---

### 🧩 1. Purpose and Scope

The purpose of this phase was to implement a **Conversational AI Layer** that:

* Enables users to perform GRC-related actions through chat (e.g., *“Add a new risk item”*).
* Provides an **Agent-based design**, allowing flexible role-based AI assistants.
* Integrates seamlessly with **diGRC’s backend APIs** through programmable tools.
* Establishes a scalable foundation for future AI-driven governance operations.

Scope of Phase #1 includes:

* Agent definition and management via admin panel.
* Tool schema design and linking tools with internal REST services.
* Backend implementation using **Gemini SDK (native Go)** and **LangChain-Go** for role and prompt standardization.
* Initial functional integration for key user operations.

---

### 🧠 2. System Overview

The Conversational Chat Interface acts as a **middleware layer** between the user and diGRC’s backend services, powered by **Gemini LLM** and structured through **LangChain-Go** for context and prompt management.

#### High-Level Flow

1. **User Interaction:**
   The user communicates through the chat interface (e.g., *“Create a new risk item”*).

2. **Agent Selection:**

   * The front-end fetches the list of available agents from the backend.
   * The user selects one of the agents to handle the current conversation.
   * Upon selection, the frontend sends an API request to initiate the session with the chosen agent.

3. **Agent Initialization (Backend Process):**
   When the API is called, the backend performs the following steps:

   * **Load Agent Definition:** Retrieve the agent record from storage, including all associated tools.
   * **Load Message History:** Retrieve previous user–assistant exchanges to maintain conversational context.
   * **Set Role Messages:** Structure the LLM conversation using system, user, and assistant roles.
   * **Apply System Prompt:** The agent’s `SysPrompt` is injected as the **first message** in the conversation, defining the agent’s personality, task focus, and behavior.
   * **Prepare Tools:** Register all defined tools for this agent session (using JSON Schema definitions and REST configurations).

4. **LLM Interaction:**

   * The Gemini model processes the user query.
   * If the model determines that a **Tool call** is required (based on intent or context), it triggers that tool invocation instead of returning plain text.
   * The backend executes the corresponding REST API (defined in the tool’s `InternalResource` configuration).

5. **Tool Invocation & Response Handling:**

   * After receiving the API response, the system formats the result using the **`ToolResultPrompt`** (a dedicated prompt template for result explanation).
   * The LLM generates the final, user-facing message combining reasoning and formatted output.

6. **User Response:**
   The chat interface displays the generated message back to the user, continuing the conversational flow.

---

### 🧩 3. Agent Model

Agents are configurable entities representing intelligent assistants (like digital operators) with specific roles and capabilities.

#### Agent Structure

```go
type Agent struct {
	ID          *primitive.ObjectID `json:"id,omitempty" bson:"_id,omitempty"`
	Title       string              `json:"title" bson:"title"`
	AgentId     string              `json:"agentId" bson:"agentId"`
	Description string              `json:"description" bson:"description"`
	Provider    Provider            `json:"provider" bson:"provider"`
	SysPrompt   string              `json:"sysPrompt" bson:"sysPrompt"`
	Tools       []Tool              `json:"tools" bson:"tools"`
	Status      int8                `json:"status" bson:"status"`
}
```

* **Title / AgentId:** Identifiers for human-friendly and system-level reference.
* **SysPrompt:** Defines the agent’s behavior, tone, and domain focus.
* **Tools:** Set of functional API integrations that the agent can use to perform backend operations.
* **Provider:** LLM provider (Gemini).
* **Status:** Indicates active or inactive state.

---

### 🛠️ 4. Tool Definition and Schema

Each **Tool** represents a callable function or API endpoint that allows the agent to execute a specific diGRC operation.

#### Tool Structure

```go
type Tool struct {
	Name             string              `json:"name" bson:"name"`
	Description      string              `json:"description" bson:"description"`
	Parameters       map[string]any      `json:"parameters" bson:"parameters"`
	Service          InternalResource    `json:"service" bson:"service"`
	ToolResultPrompt string              `json:"toolResultPrompt" bson:"toolResultPrompt"`
}
```

* **Name / Description:** Functional details for what the tool does.
* **Parameters:** JSON Schema-based configuration describing input data required.
* **Service:** The underlying REST API details (URL, Method, Headers, etc.).
* **ToolResultPrompt:** Used to format or explain the API response for the user.

#### Internal Resource Mapping

```go
type InternalResource struct {
	URL     string            `json:"url" bson:"url"`
	Body    string            `json:"body" bson:"body"`
	Method  string            `json:"method" bson:"method"`
	Headers map[string]string `json:"headers" bson:"headers"`
}
```

This enables **dynamic and programmable integration** between the conversational layer and diGRC’s internal REST APIs.

---

### ⚙️ 5. Agent Runtime & Execution Logic

Below is the runtime mechanism for executing an agent session:

| Step | Process                               | Description                                                                                                                       |
| ---- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Frontend Loads Agents**             | The front-end retrieves a list of active agents via API.                                                                          |
| 2    | **User Selects Agent**                | User chooses which agent to interact with.                                                                                        |
| 3    | **Backend Loads Agent Configuration** | The backend fetches the agent’s configuration, tools, and system prompt.                                                          |
| 4    | **Load History & Roles**              | Previous messages and user context are added to the chat session; roles are structured for the LLM.                               |
| 5    | **Inject System Prompt**              | Agent’s `SysPrompt` is added as the first message in the session.                                                                 |
| 6    | **LLM Request Processing**            | Gemini SDK (via LangChain-Go) receives the structured request.                                                                    |
| 7    | **Tool Detection**                    | If the LLM determines a tool call is required, the backend executes the respective REST API using the defined `InternalResource`. |
| 8    | **Response Generation**               | The API response is post-processed through `ToolResultPrompt`, and the final answer is generated.                                 |
| 9    | **Send Reply to User**                | The formatted response is returned to the frontend chat interface.                                                                |

> **Key Behavior:**
> During inference, the LLM output is analyzed to determine if it contains a **tool invocation** or a **textual response**. Tool calls are executed automatically by the backend, while plain text responses are sent directly to the user.

---

### 🧮 6. Technology Stack

| Component       | Technology / Framework         | Description                                                                |
| --------------- | ------------------------------ | -------------------------------------------------------------------------- |
| Backend         | **Golang**                     | Core service layer and runtime engine                                      |
| LLM Service     | **Gemini SDK (Native Go SDK)** | Main LLM provider for reasoning and language understanding                 |
| Middleware      | **LangChain-Go**               | Used for message role management and standardization of conversation flows |
| API Integration | **REST APIs (diGRC Internal)** | Backend connectivity for tool execution                                    |
| Admin Panel     | **diGRC Admin Console**        | Agent and tool configuration interface                                     |
| Database        | **MongoDB**                    | Persistence layer for agent and tool definitions                           |

---

### 🧪 7. Phase #1 Deliverables

| Deliverable                        | Status         | Description                                    |
| ---------------------------------- | -------------- | ---------------------------------------------- |
| Agent model implementation         | ✅ Completed    | Agent structure designed and implemented       |
| Tool schema and integration        | ✅ Completed    | Tool model with REST binding developed         |
| Gemini SDK integration (Native Go) | ✅ Completed    | LLM backend connected                          |
| LangChain-Go integration           | ✅ Completed    | Role-based messaging and standardization       |
| Admin panel module                 | ✅ Completed    | Configuration management for agents and tools  |
| Tool execution mechanism           | ✅ Completed    | Automatic tool invocation by model detection   |
| Chat interface MVP                 | 🚧 In progress | Frontend chat interaction connected to backend |

---

### 🚀 8. Next Steps (Phase #2 Targets)

* Refine **chat UI/UX** for multi-turn conversation management.
* Implement **context retention** and **multi-agent orchestration**.
* Add **role-based access control** and **session-level authorization**.
* Introduce **conversation analytics** and **LLM usage tracking**.
* Enhance **prompt optimization** for better accuracy and deterministic tool selection.

---

### 🧩 9. Summary

Phase #1 successfully established the **core AI interaction model** within diGRC.
With Agents, Tools, and backend connectivity operational, the system can now intelligently decide between **tool execution** and **direct LLM response generation**.
The integration of **Gemini (Native Go SDK)** and **LangChain-Go** provides a solid, extensible backbone for future conversational automation within the diGRC ecosystem.

