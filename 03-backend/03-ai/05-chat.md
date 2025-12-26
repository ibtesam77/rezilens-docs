# Chat System with Memory & Retriever — Design Doc

This component defines the **chat system** that supports both **retriever-augmented responses** (knowledge-base integrated) and **non-retriever responses** (direct LLM responses under a LibId). It is designed to be extensible across different LLM providers.

---

## 📚 Library Definition & Multi-Provider Support

The chat system is designed with a provider abstraction. By using the `Provider` struct and `LLMProviderType`, the system can integrate **any LLM in production** (e.g., Gemini, OpenAI/ChatGPT, Anthropic, Cohere, or custom on-premise models). Admins configure providers per `ChatTopic` or request.

* **Provider abstraction** ensures pluggability.
* **Temperature, API key, model name** are configurable per provider.
* **LibId** allows personalization across providers without rewriting logic.

---

## 🔄 Chat Flow Types

1. **Retriever-based chat**

   * Query is enriched with knowledge-base context from Qdrant collections.
   * Uses `TopicRetriever` config (`collection`, `topK`, tags).
   * System prompt + retriever intro/supplement + user message → LLM.

2. **Non-retriever (LibId-only)**

   * Directly uses `ChatTopic.SysPrompt` + user input.
   * Useful for character-like experts or role-based personas.

---

## 🧠 Memory Mechanism

* **MemoryEnable** → persistent conversation stored in MongoDB (or Redis for performance).
* **MemoryDisable** → stateless interactions.
* Memory includes:

  * Last N messages.
  * Summary context for long sessions.

---

## 👥 Roles & Personalization

* **Admin defines roles** via `ChatTopic`.
* Each role acts like an expert domain with:

  * Title, description, `LibId`.
  * System prompt (`SysPrompt`).
  * Optional retriever for KB grounding.
* Multiple roles can exist; users choose which expert to query.

---

## 📡 Streaming Responses

* Responses are sent as streams (WebSocket-SocketIO).
* Allows clients to display tokens progressively.
* Supports cancellation (user stops stream).

---

## 📦 Data Models

* **ChatMessageInput** — user’s input, provider, libId, memory flag.
* **Provider** — abstraction for LLM config.
* **ChatTopic** — domain definition, retriever, system prompt.
* **TopicRetriever** — defines KB collections, tags, top-k retrieval.
* **ChatTopicList** — lightweight topic listing for UI.

---

## 🛠 Example Flow

**Retriever-enabled conversation:**

1. User sends `ChatMessageInput` with `MemoryEnable` and `LibId`.
2. System looks up `ChatTopic` by `LibId`.
3. Retriever fetches top-k embeddings from Qdrant.
4. System prompt + retriever context + chat memory + new message → provider.
5. Provider sends streaming response.

**Non-retriever conversation:**

1. User sends `ChatMessageInput` with `MemoryDisable`.
2. System uses only system prompt + user input.
3. Provider responds directly.

---


## 📝 Pseudocode Handler (Go)

```go
func HandleChatMessage(input ChatMessageInput) (<-chan string, error) {
    topic := db.FindChatTopicByLibId(input.LibId)

    var context string
    if topic.Retriever != nil {
        retrieved := qdrant.Search(topic.Retriever.Collection, input.Message, topic.Retriever.TopK)
        context = topic.Retriever.Intro + format(retrieved)
    }

    prompt := topic.SysPrompt + context + input.Message

    if input.Memory == MemoryEnable {
        memoryContext := db.LoadSessionMemory(input.LibId)
        prompt = memoryContext + prompt
    }

    stream := llmProviders.CallStream(input.Provider, prompt)

    if input.Memory == MemoryEnable {
        db.AppendSessionMemory(input.LibId, input.Message, stream)
    }

    return stream, nil
}
```

---

✅ With this design, **any LLM provider** (Gemini, ChatGPT, etc.) can be plugged in, while preserving features like retriever grounding, memory, roles, and streaming output.
