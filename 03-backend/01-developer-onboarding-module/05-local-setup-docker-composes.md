
1. **`docker-compose-infra.yml`** – for all infrastructure services: MongoDB, Qdrant, Redis, NATS
2. **`docker-compose-services.yml`** – for the three Go services: `digrc-ai-core`, `message-hub` (grc-notification), and your NestJS `assets-management` (assuming you want that included too — if not, just let me know!)

---

### 1. `docker-compose-infra.yml`

```yaml
version: "3.8"

services:
  mongo:
    image: mongo:latest
    container_name: mongo
    ports:
      - "27018:27017"
    volumes:
      - mongo-data:/data/db
    restart: unless-stopped

  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    ports:
      - "6333:6333"
    restart: unless-stopped
    volumes:
      - qdrant-storage:/qdrant/storage

  redis:
    image: redis:latest
    container_name: redis
    ports:
      - "6060:6379"
    restart: unless-stopped

  nats:
    image: nats:latest
    container_name: draft_digrc_nats
    ports:
      - "4222:4222"
    volumes:
      - ./nats-server.conf:/etc/nats/nats-server.conf # Optional, if you have a config
    command: -c /etc/nats/nats-server.conf
    restart: unless-stopped

volumes:
  mongo-data:
  qdrant-storage:
```

> **Note:**
>
> * MongoDB is exposed on local port `27018` (matching your `.env`)
> * Redis on port `6060`
> * NATS on `4222`
> * Qdrant on `6333`
> * For NATS, you can add your `nats-server.conf` in the same directory or remove the volume and command line to run default config.

---

### 2. `docker-compose-services.yml`

```yaml
version: "3.8"

services:
  digrc-ai-core:
    build:
      context: ./digrc-ai-core
      dockerfile: Dockerfile
    container_name: digrc_ai_core
    env_file:
      - ./digrc-ai-core/.env.development
    ports:
      - "9010:9010"
    depends_on:
      - mongo
      - redis
      - draft_digrc_nats
      - qdrant
    networks:
      - digrc-net

  message-hub:
    build:
      context: ./message-hub
      dockerfile: Dockerfile
    container_name: message_hub
    env_file:
      - ./message-hub/.env.development
    ports:
      - "9550:9550"
    depends_on:
      - mongo
      - redis
      - draft_digrc_nats
    networks:
      - digrc-net

  assets-management:
    build:
      context: ./assets-management
      dockerfile: Dockerfile
    container_name: assets_management
    env_file:
      - ./assets-management/.env
    ports:
      - "9000:9000"
    depends_on:
      - mongo
    networks:
      - digrc-net

networks:
  digrc-net:
    driver: bridge
```

---

### A few notes:

* Each service expects a `Dockerfile` inside its folder (`digrc-ai-core/`, `message-hub/`, and `assets-management/` respectively).
* Environment files are loaded from their respective project folders (`.env.development` or `.env`).
* Services share a Docker network `digrc-net` for easy communication by container name (`mongo`, `redis`, `draft_digrc_nats`, etc.).
* `depends_on` ensures infra services start before your apps.

---

### Bonus: Example simple Dockerfile for a Go service (like `digrc-ai-core` or `message-hub`):

```dockerfile
# Dockerfile

FROM golang:1.22-alpine

WORKDIR /app

COPY go.mod .
COPY go.sum .
RUN go mod download

COPY . .

RUN go build -o app .

EXPOSE 9010  # adjust per service

CMD ["./app"]
```

