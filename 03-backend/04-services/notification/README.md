
---

# Notification & Messaging Service

This service provides a unified way for backend systems to send **notifications** and **messages** from the server to clients. It acts as a message hub that supports **chat systems, chatbots, and general server-to-client communication**.

Messages are serialized as JSON and published via **NATS.io** to specified topics (subjects). Clients subscribe to these topics and receive messages in real-time.

---

## Overview

* **Transport Layer:** [NATS.io](https://nats.io/)
* **Authentication:** JWT header (used to identify `userId` or `companyId`)
* **Message Format:** JSON serialized object (`IPCMessage`)
* **Subjects / Topics:** e.g. `backend.notif.message`, `grc.messagehub.chat_stream`

---

## Example Subject

```go
const (
	ChatChunkContent = "grc.messagehub.chat_stream."
    		ChatChunkContent = "grc.messagehub.chat_stream.eos"

)
```

---

## Message Schema

```go
type IPCMessage struct {
	MessageId primitive.ObjectID `json:"messageId" bson:"messageId"`
	SenderId  string             `json:"senderId" bson:"senderId,omitempty"`
	UserId    any                `json:"userId" bson:"userId,omitempty"`
	SessionId string             `json:"sessionId" bson:"sessionId"`
	Type      string             `json:"type" bson:"type"`
	Text      string             `json:"text" bson:"text"`
	Media     []map[string]any   `json:"media" bson:"media"`
	Content   string             `json:"content" bson:"content"`
	CreatedAt int64              `json:"created_at" bson:"created_at"`
	UpdatedAt int64              `json:"updated_at" bson:"updated_at"`
	SeenAt    int64              `json:"seen_at" bson:"seen_at"`
}
```

---

## Field Descriptions

| Field        | Type               | Description                                                           |
| ------------ | ------------------ | --------------------------------------------------------------------- |
| `messageId`  | `ObjectID`         | Unique identifier for the message.                                    |
| `senderId`   | `string`           | ID of the sender (user, system, or bot).                              |
| `userId`     | `any`              | Target user ID or company ID (resolved from JWT).                     |
| `sessionId`  | `string`           | Client session ID for routing and acknowledgement.                    |
| `type`       | `string`           | Message type (e.g., `chat`, `notif`, `system`, `media`).              |
| `text`       | `string`           | Human-readable text body of the message.                              |
| `media`      | `[]map[string]any` | Optional media payload (e.g., images, files, structured attachments). |
| `content`    | `string`           | Structured content (e.g., JSON string for chatbot rich messages).     |
| `created_at` | `int64` (epoch)    | Timestamp of message creation.                                        |
| `updated_at` | `int64` (epoch)    | Timestamp of last message update.                                     |
| `seen_at`    | `int64` (epoch)    | Timestamp when the user saw the message.                              |

---

## Example JSON Payload

```json
{
  "messageId": "64f3a9c21b4e88d2f9f99c41",
  "senderId": "bot_001",
  "userId": "user_123",
  "sessionId": "session_456",
  "type": "chat",
  "text": "Hello! How can I help you today?",
  "media": [],
  "content": "",
  "created_at": 1693589123,
  "updated_at": 1693589123,
  "seen_at": 0
}
```

---

## Publishing a Message (Go Example)

```go
msg := IPCMessage{
	MessageId: primitive.NewObjectID(),
	SenderId:  "bot_001",
	UserId:    "user_123",
	SessionId: "session_456",
	Type:      "chat",
	Text:      "Hello! How can I help you today?",
	CreatedAt: time.Now().Unix(),
	UpdatedAt: time.Now().Unix(),
}

data, _ := json.Marshal(msg)
nc.Publish(ChatChunkContent, data)
```

---

## Subscribing to Messages (Client Example)

```go
nc.Subscribe(ChatChunkContent, func(m *nats.Msg) {
	var msg IPCMessage
	if err := json.Unmarshal(m.Data, &msg); err != nil {
		log.Println("Error decoding message:", err)
		return
	}
	log.Printf("Received message: %+v\n", msg)
})
```

---

## Sequence Diagrams

### 1. User Login & JWT Authentication

```mermaid
sequenceDiagram
    participant User
    participant WebApp
    participant AuthService
    participant Backend
    User->>WebApp: Login with credentials
    WebApp->>AuthService: Send login request
    AuthService-->>WebApp: Return JWT (contains userId/companyId)
    WebApp->>Backend: Connect with JWT in headers
    Backend->>NATS: Subscribes user session to topics
```

---

### 2. Server Sending a Notification

```mermaid
sequenceDiagram
    participant BackendService
    participant NATS
    participant Client
    BackendService->>NATS: Publish IPCMessage to subject
    NATS-->>Client: Deliver message
    Client->>Client: Deserialize JSON → Display notification
```

---

### 3. Chatbot Message Flow

```mermaid
sequenceDiagram
    participant User
    participant WebApp
    participant Chatbot
    participant NATS
    User->>WebApp: Send chat message
    WebApp->>NATS: Publish message to chat subject
    NATS-->>Chatbot: Deliver user message
    Chatbot->>NATS: Respond with IPCMessage
    NATS-->>WebApp: Deliver chatbot response
    WebApp->>User: Show chat reply
```

---

## Use Cases

* **Chat System** → Messages exchanged between users or chatbots.
* **Notifications** → Real-time system alerts or updates.
* **Server Events** → Any backend service can publish events to a user or company.

---

## Notes

* Ensure **JWT validation** for identifying target users/companies.
* **Media field** should follow a consistent schema (e.g., `{ "url": "...", "type": "image" }`).
* Use **epoch timestamps** (seconds) for consistency across services.

---
