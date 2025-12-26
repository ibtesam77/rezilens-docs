
# 📬 Message Hub (grc-notification)

The **message-hub** service handles message listening and notification dispatching within the DigitalGRC ecosystem.  
It consumes messages from **NATS** and forwards notifications, managing persistence via **MongoDB** and caching with **Redis**.

---

## 🛠️ Environment Setup

Create a `.env.development` file in the root with:

```env
MONGODB_HOST=mongo
MONGODB_PORT=27017
NOTIF_SERVICE_MONGO_DB_NAME=messagehub
MONGODB_URL=mongodb://${MONGODB_HOST}:${MONGODB_PORT}/${NOTIF_SERVICE_MONGO_DB_NAME}?readPreference=primary&appname=MongoDB%20Compass&directConnection=true&ssl=false

NOTIF_SERVICE_PORT=0.0.0.0:9550

NATS_PRIVATE_KEY=<NATS_NKEY_SEED>
NATS_PUBLIC_KEY=<NATS_PUB_KEY>
NATS_HOST=draft_digrc_nats
NATS_PORT=4222
NATS_URL=nats://${NATS_HOST}:${NATS_PORT}

REDIS_HOST=redis
REDIS_PORT=6379
REDIS_URL=${REDIS_HOST}:${REDIS_PORT}
````

---

## 🧩 Dependencies

This service depends on the following services running locally (typically via Docker):

* **MongoDB** (for data persistence)
* **Redis** (for caching and pub/sub)
* **NATS** (for messaging)

You can start these services with Docker (example):

```bash
# MongoDB
docker run -d --name mongo -p 27017:27017 mongo:latest

# Redis
docker run -d --name redis -p 6379:6379 redis:latest

# NATS
docker run -d --name draft_digrc_nats -p 4222:4222 nats:latest
```

Make sure these containers are running before starting the service.

---

## 🚀 Running the Service Locally

Set your environment variable and start the app:

```bash
ENV=development go run app.go
```

The service listens on:

```
http://localhost:9550
```

---

## 💻 VS Code Debug Configuration

Use the following debug configuration in `.vscode/launch.json`:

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

Run and debug easily by selecting **Launch Package** in the VS Code debugger panel.

---

## ⚙️ Summary

| Service     | Host             | Port  |
| ----------- | ---------------- | ----- |
| MongoDB     | mongo            | 27017 |
| Redis       | redis            | 6379  |
| NATS        | draft_digrc_nats | 4222  |
| message-hub | localhost        | 9550  |

---

## 📄 Notes

* Ensure dependent containers are up and reachable via the hosts and ports specified in your `.env.development`.
* Adjust `NATS_HOST` and other hosts as needed for your local Docker network or environment.
* Use `docker ps` to verify running containers.

---

