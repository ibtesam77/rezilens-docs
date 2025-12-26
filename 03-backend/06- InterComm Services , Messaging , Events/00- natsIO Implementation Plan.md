# **NATS Adoption — Internal Messaging Architecture & Implementation Plan**

This document describes how NATS will be adopted as the internal messaging backbone across all microservices. REST + JWT user-facing APIs remain unchanged. NATS is used **only for internal service-to-service communication**, request/reply workflows, long-running workflows, event distribution, and JetStream durable streams.

---

## **1. Goals & Principles**

### **1.1 What stays the same**

* REST endpoints remain the main user-facing API surface.
* JWT auth remains the mechanism for external client access.
* The Notification Service continues bridging NATS subjects → Socket.IO for real-time frontend updates.

### **1.2 What changes**

* All **internal** communication between microservices will go through NATS.
* Services will communicate via:

  * **Pub/Sub** for events
  * **Request/Reply** for synchronous calls
  * **JetStream** for durable streaming (long processes, retries, workflows)

### **1.3 Authentication**

* All services use **NKey authentication** for NATS.
* Keys are generated & provided via existing infrastructure (already implemented).
* Services must load their NKey seed from environment variables or secret storage.

---

# **2. Architecture Overview**

## **2.1 How it Works (HERE)**

### **Internal request flow**

```
Client → (REST API + JWT) → Service A
Service A → (NATS Request) → Service B → (NATS Reply) → Service A
Service A → return HTTP response to Client
```

### **Event flow**

```
Service A performs operation  
→ Publishes event: digrc.broadcast.<subject>  
→ Other services subscribe and react  
→ Notification svc re-broadcasts via Socket.IO to frontend
```

### **Long-running jobs**

```
Service publishes job into JetStream durable stream  
→ Worker service consumes  
→ Worker sends progress updates via NATS  
→ Notification service pushes progress to UI
```

### **Why NATS?**

* Ultra-fast, low-latency internal communication
* Built-in request/response pattern
* Lightweight pub/sub
* JetStream provides durable streams + replay + backpressure
* NKey authentication matches current deployments

---

# **3. Naming Conventions**

To ensure consistency & discoverability across services:

## **3.1 Service Subject Namespace**

For internal request/response calls:

```
digrc.svc.<service>.<action>
```

### **Examples**

| Service | Action | Subject                  |
| ------- | ------ | ------------------------ |
| user    | get    | digrc.svc.user.get       |
| order   | create | digrc.svc.order.create   |
| payment | refund | digrc.svc.payment.refund |

### Patterns

* `<service>` = lowercase service name
* `<action>` = verb describing the operation (similar to REST semantics)

---

## **3.2 Publish/Subscribe Events**

For broadcasting events:

```
digrc.broadcast.<subject>
```

### **Examples**

| Subject                        | Meaning                  |
| ------------------------------ | ------------------------ |
| digrc.broadcast.user.created   | When new user is created |
| digrc.broadcast.order.paid     | When an order is paid    |
| digrc.broadcast.file.processed | Long job finished        |

---

# **4. Implementation Plan**

## **Step 1 — Add NATS client to each microservice**

* Use official clients (Go, PHP, NodeJS, etc.)
* Configure NKey auth
* Configure reconnect/timeout defaults

## **Step 2 — Register service listeners**

Each service should:

* Expose RPC-style handlers for NATS subjects (digrc.svc.…)
* Subscribe to events it needs (digrc.broadcast.…)

## **Step 3 — Introduce JetStream where needed**

* Long-running processes
* Background queues
* Workflows that require at-least-once execution

## **Step 4 — Integrate Notification Service**

* Subscribe to relevant broadcast subjects
* Emit Socket.IO events to frontend clients

## **Step 5 — Roll out service-by-service**

* Migrate one microservice at a time
* Introduce NATS-based requests before removing point-to-point connections
* Use graceful fallbacks until all services adopt NATS

---

# **5. Example Connections & Usage (HERE)**

Below are examples for both **PHP** and **Golang** using:

* NKey auth
* Request/Reply
* Pub/Sub

---

## **5.1 Golang Example**

### **Connect with NKey**

```go
package main

import (
    "fmt"
    "os"
    "github.com/nats-io/nats.go"
)

func main() {
    seed := os.Getenv("NATS_NKEY_SEED")

    nc, err := nats.Connect(
        "nats://your-nats:4222",
        nats.Nkey(seed),
    )
    if err != nil {
        panic(err)
    }
    defer nc.Close()

    fmt.Println("Connected to NATS via NKey auth")
}
```

### **Request/Reply**

```go
// Service B: Listener
nc.Subscribe("digrc.svc.user.get", func(msg *nats.Msg) {
    // Example response
    msg.Respond([]byte(`{"id":1,"name":"John"}`))
})

// Service A: Request
resp, _ := nc.Request("digrc.svc.user.get", []byte(`{"id":1}`), nats.DefaultTimeout)
fmt.Println("response:", string(resp.Data))
```

### **Pub/Sub**

```go
// Subscriber
nc.Subscribe("digrc.broadcast.user.created", func(m *nats.Msg) {
    fmt.Println("event:", string(m.Data))
})

// Publisher
nc.Publish("digrc.broadcast.user.created", []byte(`{"id":1}`))
```

---

## **5.2 PHP Example**

### **Connect with NKey**

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Nats\Connection;
use Nats\Configuration;

$seed = getenv("NATS_NKEY_SEED");

$config = new Configuration();
$config->setHost("your-nats")
       ->setPort(4222)
       ->setUsername(null)
       ->setPassword(null)
       ->setNKeySeed($seed);

$nc = new Connection($config);
$nc->connect();

echo "Connected via NKey\n";
```

### **Request/Reply**

```php
// Listener (Service B)
$nc->subscribe("digrc.svc.user.get", function($msg) use ($nc) {
    $nc->publish($msg->getReply(), json_encode(["id" => 1, "name" => "John"]));
});

// Request (Service A)
$inbox = uniqid("_INBOX.");
$nc->subscribe($inbox, function($msg) {
    echo "Response: ", $msg->getBody(), "\n";
});

$nc->publishRequest("digrc.svc.user.get", $inbox, json_encode(["id" => 1]));
$nc->wait(1);
```

### **Pub/Sub**

```php
// Subscriber
$nc->subscribe("digrc.broadcast.user.created", function($msg) {
    echo "event: ", $msg->getBody(), "\n";
});

// Publisher
$nc->publish("digrc.broadcast.user.created", json_encode(["id" => 1]));
```

---

### **1. Pub/Sub**

**Use for:** Event notifications, broadcasting changes

* **Example:** Risk created → notify multiple services (notifications, analytics, audit)
* **Key:** All subscribers get the message
* **No response needed**

### **2. Request/Reply**

**Use for:** Getting data back, API-like calls

* **Example:** "Get risk details" → wait for response
* **Key:** Requester waits for answer (like HTTP)
* **Need immediate response**

### **3. Queue Groups**

**Use for:** Job processing, only ONE should handle

* **Example:** Email queue → multiple workers, but only one sends each email
* **Key:** NATS distributes to one subscriber
* **Horizontal scaling**

### **4. JetStream**

**Use for:** Critical messages that can't be lost

* **Example:** Compliance events, audit logs
* **Key:** Messages stored, can replay, guaranteed delivery
* **Durability and retries**

## **Decision Tree:**

1. **Need response?** → Request/Reply
2. **Everyone needs it?** → Pub/Sub
3. **Only one should process?** → Queue Groups
4. **Can't lose it?** → JetStream

**Error Handling:**

- **Validation errors** → Don't retry, move to DLQ immediately
- **Network errors** → Retry with backoff
- **Database errors** → Retry, alert if persistent
- **Unknown errors** → Limited retries, then DLQ

**DLQ Usage:**

- After 3-5 failed attempts
- For non-retryable errors immediately
- Keep for 30 days minimum
- Monitor and alert on growth

# **6. Service Implementation Requirements Checklist**

Each service must:

* [ ] Load NKey seed for authentication
* [ ] Register NATS connection
* [ ] Expose RPC listeners on subjects using **digrc.svc.`<svc>`.`<action>`**
* [ ] Publish business events using **digrc.broadcast.`<subject>`**
* [ ] Handle reconnection gracefully
* [ ] Support JSON payloads consistently
