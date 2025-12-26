
# 🤖 DigRC AI Core

`digrc-ai-core` is a backend service written in **Go** that powers AI-driven communication and data handling features for the **DigitalGRC** ecosystem.

It integrates with multiple services — **NATS**, **Redis**, **Qdrant**, **MongoDB**, and **MinIO** — to handle chat messaging, vector storage, and data persistence.

---

## 🧱 Features

- 🧠 AI Core for LLM and vector processing  
- 💬 Chat messaging via **Socket.IO** and **NATS**  
- 🧩 Vector database with **Qdrant**  
- 🧰 Caching and session management using **Redis**  
- 🗄️ Persistent storage with **MongoDB**  
- ☁️ Object storage using **MinIO**  
- 🔧 Admin API for registering and managing vector resources  
- 📡 Ready-to-import API definitions for **Insomnia**

---

## 🚀 Local Development Setup

### 1. Clone the Repository

```bash
git clone git@github.com:DigitalGRC/digrc-ai-core.git
cd digrc-ai-core
````

---

### 2. Install Go Dependencies

Make sure you have **Go 1.22+** installed.

```bash
go mod tidy
```

---

### 3. Environment Configuration

Create a file named `.env.development` in the project root with the following content:

```bash
MONGODB_HOST=localhost
MONGODB_PORT=27018
AI_CORE_MONGO_DB_NAME=pai
MONGODB_URL=mongodb://${MONGODB_HOST}:${MONGODB_PORT}/${AI_CORE_MONGO_DB_NAME}?readPreference=primary&appname=MongoDB%20Compass&directConnection=true&ssl=false

AI_CORE_PORT=0.0.0.0:9010
GEMINI_API_KEY=AIzaSyBiFsQZFPjEE5EzyadtfiRufWDXd-kDo-Q
GeminiBaseUrl="https://va-core.digrc.com/gem"  
AI_CORE_PRIVATE_ACCESS_TOKEN=<ANY_THINGS_NOT_USE_FOR_LOCAL>

NATS_PRIVATE_KEY=<NATS_NKEY_SEED>
NATS_PUBLIC_KEY=<NATS_PUB_KEY>
NATS_HOST=localhost
NATS_PORT=4222
NATS_URL=nats://${NATS_HOST}:${NATS_PORT}

REDIS_HOST=localhost
REDIS_PORT=6060
REDIS_URL=${REDIS_HOST}:${REDIS_PORT}

MINIO_HOST=storage.digrc.com
MINIO_PORT=443
MINIO_ACCESS_KEY=NRnWq0X1QVVdQesi12Ai
MINIO_SECRET_KEY=<MINIO_SECRET>
MINIO_URL=${MINIO_HOST}:${MINIO_PORT}
MINIO_USE_SSL=true
```

> ⚠️ **Never commit environment files** containing API keys or private tokens to Git.
>
> `GeminiBaseUrl` is use for countries does not access to googles services.
---

### 4. Start Dependencies with Docker 🐳

The following services are required for local development:

* **MongoDB** – for data persistence
* **Redis** – for caching
* **NATS** – for event streaming
* **Qdrant** – for vector database operations

You can run them all using Docker:

```bash
# MongoDB
docker run -d \
  --name mongo \
  -p 27018:27017 \
  mongo:latest

# Redis
docker run -d \
  --name redis \
  -p 6060:6379 \
  redis:latest

# NATS
docker run -d \
  --name nats \
  -p 4222:4222 \
  nats:latest

# Qdrant
docker run -d \
  --name qdrant \
  -p 6333:6333 \
  qdrant/qdrant:latest
```

Verify all services are running:

```bash
docker ps
```

> 💡 You can optionally create a `docker-compose.yml` to run all services at once.

---

### 5. Run the Application

Start the service locally using:

```bash
ENV=development go run app.go
```

It will start on:

```
http://localhost:9010
```

---

## 💻 Running & Debugging in VS Code

This project includes a VSCode debug configuration.

Example `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch Package",
      "type": "go",
      "request": "launch",
      "mode": "debug",
      "program": "app.go",
      "env": {
        "ENV": "development"
      }
    }
  ]
}
```

### Run in VS Code

1. Open the project in VS Code
2. Open the **Run and Debug** panel (`Ctrl+Shift+D` / `Cmd+Shift+D`)
3. Select **Launch Package**
4. Press **▶ Run**

---

## 🧩 Qdrant Resource Registration (Required Once)

The AI Core service manages vector databases as resources.
After all dependencies are running, you must **register Qdrant** through the admin API before vector-based operations work.

### Endpoint

```
POST http://localhost:9010/admin/resources
```

### Example Body

```json
{
  "host": "localhost",
  "port": 6333,
  "status": "active"
}
```

> ✅ Only **admin users** can perform this operation.
> Once registered, Qdrant becomes the active vector storage resource used by the service for sharding and vector operations.

---

## 💬 Messaging & Chat Architecture

* **Socket.IO** – streams chat messages to connected users
* **NATS** – acts as the message bus between services
* **message-hub** – listens to NATS messages and forwards them to clients via Socket.IO

### Local Note

During local development, you can skip Socket.IO entirely and directly observe messages on **NATS**.

---

## ☁️ MinIO Integration

MinIO is used for file storage.
By default, local environments connect to a **remote MinIO instance** (`storage.digrc.com`).

If you prefer to run MinIO locally:

```bash
docker run -d \
  --name minio \
  -p 9000:9000 \
  -p 9001:9001 \
  -e "MINIO_ROOT_USER=admin" \
  -e "MINIO_ROOT_PASSWORD=password" \
  quay.io/minio/minio server /data --console-address ":9001"
```

Then update your `.env.development` file to use the local instance.

---

## 🧪 API Testing with Insomnia

API definitions are available in the project’s root folder:

```
/insomnia-api
```

This folder contains the **Insomnia workspace export** for all available endpoints.

### How to Use:

1. Open **Insomnia**
2. Click **Import → From File**
3. Select the JSON/YAML file from the `/insomnia-api` folder
4. You can now test and explore all available APIs (including admin and chat endpoints)

> 🧠 The Insomnia collection includes environment variables for base URLs and authentication tokens — update them as needed for local or remote testing.

---

## ⚙️ Common Commands

| Command                         | Description                      |
| ------------------------------- | -------------------------------- |
| `go mod tidy`                   | Install and sync Go dependencies |
| `ENV=development go run app.go` | Run the app locally              |
| `docker ps`                     | View running containers          |
| `docker logs <container>`       | Show logs for a service          |

---

## 🧠 Notes

* Ensure **MongoDB**, **Redis**, **NATS**, and **Qdrant** containers are running before starting the app.
* **Register Qdrant** using the `/admin/resources` API before using vector features.
* The **message-hub** service is optional for local runs.
* Keep `.env.development` files out of Git for security.
* Use the **Insomnia collection** for consistent testing and validation of APIs.

---




Sure! Here’s a **minimal NATS server configuration** using **NKeys** for authentication in very basic mode, plus the command to run it with Docker.

---

### 1. Create `nats-server.conf`

```conf
# nats-server.conf

listen: 0.0.0.0:4222

authorization {
  users = [
    {
      nkey: "<NATS_SEED>"
      permissions = {
        publish = ">"
        subscribe = ">"
      }
    }
  ]
}
```

---

### 2. Run NATS server with Docker mounting the config file

Assuming your `nats-server.conf` is in the current directory:

```bash
docker run -d --name nats -p 4222:4222 -v $(pwd)/nats-server.conf:/etc/nats/nats-server.conf nats:latest -c /etc/nats/nats-server.conf
```

---

### Explanation:

* `listen` binds to all interfaces on port 4222
* The `authorization` block enables user authentication via a single NKey
* The user can publish and subscribe to all subjects (`>` wildcard)



## 📄 License

This project is maintained by **DigitalGRC**.
All rights reserved © 2025.

