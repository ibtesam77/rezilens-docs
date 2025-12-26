
# MCP-Aware AI Core Architecture  
*(From Existing Agent System to MCP-Aware Platform)*

---

## 1. What We Already Have (Current State)

### 1.1 Existing System Overview

We already have a working **AI Agent system** that provides:

- A **chat service** for frontend clients
- An **agent abstraction** with prompts, tools, and provider selection
- **Tool calling** using LLM function-calling (Gemini)
- **Internal actions** executed via REST APIs
- Centralized orchestration inside a backend service

At runtime, this system behaves as both:
- A conversational assistant
- A tool execution controller

---

### 1.2 Current Architecture

```

Frontend
↓
ai-core (Agent + Chat Service)
├─ Agent configuration
│    ├─ system prompt
│    ├─ provider (Gemini)
│    └─ tool definitions
├─ LLM client
├─ REST-based tool execution
└─ Conversation state

```

The frontend interacts **only with `ai-core`**.  
All LLM interactions and tool executions are handled internally.

---

### 1.3 Agent and Tool Model (Current)

Each **Agent** is defined by:
- Identity
- System prompt
- Selected LLM provider
- A list of tools

Each **Tool** includes:
- Name and description
- JSON Schema for parameters
- Prompt rules for usage and results
- REST endpoint configuration

This allows the agent to:
- Expose tools to the LLM
- Execute internal actions
- Integrate tool results into conversation flow

---

### 1.4 Key Observation

Although MCP is not explicitly implemented, the current system already implements **most MCP behavior**:

- Tool schemas
- Tool discovery (static)
- Tool execution boundary
- LLM tool orchestration

Effectively, **MCP logic is embedded inside `ai-core`**.

---

## 2. Why Move Toward MCP Awareness

The current design works well, but has structural limitations:

- Tools are **agent-owned**, not reusable
- Tool execution is tightly coupled to chat logic
- Adding new LLM providers risks spreading provider-specific logic
- Internal actions are chat-only and cannot be reused elsewhere

To address this, we introduce **MCP awareness** while preserving the existing agent model.

---

## 3. Target Direction: MCP-Aware ai-core

### 3.1 Design Principle

> **`ai-core` remains the chat service and user-facing system,  
but becomes an explicit MCP client.**

In this model:
- `ai-core` orchestrates conversation
- MCP servers own and expose tools
- LLM providers are adapted via thin adapters

---

## 4. Defined Roles in the MCP-Aware Architecture

### 4.1 ai-core (Chat Service + MCP Client)

`ai-core` is the central runtime and plays **three roles**:

1. **Chat service for frontend**
2. **Agent orchestrator**
3. **MCP client**

Responsibilities of `ai-core`:
- Receive user messages from frontend
- Load agent configuration
- Select LLM provider
- Fetch available tools from MCP servers
- Adapt tools to the selected provider
- Execute tool calls via MCP
- Maintain conversation state

```

Frontend
↓
ai-core
├─ Agent orchestration
├─ MCP client
├─ Provider adapters
└─ LLM SDKs

```

---

### 4.2 MCP Servers (Internal Tool Providers)

MCP servers are introduced as **dedicated services for internal actions**.

Each MCP server:
- Defines tools (name, description, schema)
- Executes business logic
- Validates inputs
- Applies authorization and rate limits
- Is reusable beyond chat

Examples:
- Task & issue management
- Jira integration
- Search and similarity detection
- Other internal platform actions

```

ai-core (MCP client)
↓
MCP Server(s)
├─ list_tools
└─ call_tool

```

---

## 5. Provider Adapters (Tool Mapping Layer)

### 5.1 Why Adapters Are Required

Each LLM provider (Gemini, OpenAI, Claude, etc.) uses a **different tool schema and calling protocol**.

To avoid coupling MCP tools to a specific provider, `ai-core` introduces **provider adapters**.

---

### 5.2 Adapter Responsibilities

Adapters:
- Take MCP tool definitions as input
- Convert them into provider-specific tool schemas
- Do **not** contain business logic
- Do **not** decide when tools are used

Adapters are:
- Small
- Deterministic
- Written once per provider

---

### 5.3 Adapter Placement

Adapters live inside `ai-core`.

```

ai-core/
├─ adapters/
│    ├─ gemini/
│    ├─ openai/
│    └─ claude/

```

---

## 6. MCP-Aware Tool Flow

### Runtime Flow

1. Frontend sends a user message to `ai-core`
2. `ai-core` loads agent configuration
3. `ai-core` fetches tools from MCP servers
4. Provider adapter converts tools for the selected LLM
5. Tools are sent to the LLM with the user message
6. LLM requests a tool call
7. `ai-core` executes the tool via MCP client
8. Tool result is sent back to the LLM
9. Final response is returned to frontend

---

## 7. What Changes vs What Remains

### What Remains

- Agent concept
- Chat API for frontend
- Conversation handling
- LLM reasoning flow

### What Changes

- Tools move out of agent configs into MCP servers
- Tool execution becomes standardized via MCP
- Provider-specific logic is isolated in adapters
- `ai-core` becomes an explicit MCP client

---

## 8. Migration Strategy

The transition to MCP awareness is **incremental**:

1. Keep existing agents and prompts
2. Extract tool logic into MCP servers
3. Replace direct REST calls with MCP client calls
4. Introduce provider adapters
5. Gradually reduce inline tool definitions

No disruptive rewrite is required.

---

## 9. Final Summary

- The current system already implements MCP-like behavior
- MCP awareness formalizes boundaries and responsibilities
- `ai-core` remains the chat and orchestration layer
- MCP servers own internal actions
- Provider adapters ensure LLM independence

> **This evolution turns an effective agent system into a scalable, reusable, and provider-agnostic AI platform.**
```


