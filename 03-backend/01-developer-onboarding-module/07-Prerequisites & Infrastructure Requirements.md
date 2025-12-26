
# Prerequisites & Infrastructure Requirements

This section outlines the key infrastructure components and configurations required to run the project successfully. Each item listed below is explained in detail in its own section following this summary.

## Required Infrastructure Components

1. **MongoDB Replica Set Configuration (For Transaction Support)**  
   MongoDB must be deployed as a replica set to enable multi-document transactions and ensure data consistency.

2. **NATS Server Configuration (Basic NKeys Authentication)**  
   NATS messaging service must be configured with NKeys authentication for secure and authorized message exchange.

3. **Qdrant Resource Registration**  
   The vector database Qdrant must be registered as a resource via the admin service with proper authorization to enable sharding and resource management.


---

## 1. MongoDB Replica Set Configuration (For Transaction Support)

To enable multi-document transactions and ensure data consistency, MongoDB **must run as a replica set**, both in local development and production environments.

### Why use a Replica Set?

* Transactions require a MongoDB replica set to provide data replication and fault tolerance.
* Single standalone MongoDB instances **do not support transactions**.
* Replica sets enable high availability and data redundancy.

### Local Replica Set Setup Example

1. Run MongoDB with replica set enabled and a proper hostname:

```bash
docker run -d --name mongo-node1 --hostname mongo-node1 -p 27018:27017 mongo --replSet rs0
```

2. Initiate the replica set inside the container:

```bash
docker exec -it mongo-node1 mongo
```

Run in the Mongo shell:

```js
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo-node1:27017" }
  ]
})
```

3. Verify replica set status:

```js
rs.status()
```

You should see `"stateStr" : "PRIMARY"` indicating the node is active and ready.

### Notes:

* For production, deploy multiple MongoDB instances across hosts or containers with unique hostnames for full replication.
* Ensure your application's MongoDB connection string references the replica set name, e.g.,

```
mongodb://mongo-node1:27017/?replicaSet=rs0
```

---

## 2. NATS Server Configuration Considerations (Basic NKeys Authentication)

NATS messaging requires authentication for secure communication between services.

### Basic NKeys Authentication Setup

* Use **NKeys** for user authentication.
* Create or provide private and public keys for each client/user.
* Configure the NATS server to accept connections with these keys.

### Sample minimal NATS server config snippet:

```conf
listen: 0.0.0.0:4222

authorization {
  users = [
    {
      nkey: "YOUR_NKEY_PRIVATE_KEY"
      permissions = {
        publish = ">"
        subscribe = ">"
      }
    }
  ]
}
```

### Running NATS with Docker and config file

```bash
docker run -d --name nats -p 4222:4222 -v $(pwd)/nats-server.conf:/etc/nats/nats-server.conf nats:latest -c /etc/nats/nats-server.conf
```

### Notes:

* Replace `"YOUR_NKEY_PRIVATE_KEY"` with your actual private NKey.
* Permissions `"publish"` and `"subscribe"` set to `">"` allow full access; tighten as needed for security.
* Ensure clients have matching public keys configured for authentication.


## 3. Qdrant Resource Registration
[See Qdrant registration instructions](https://github.com/DigitalGRC/rezilens-engineering-documents/blob/main/03-backend/01-developer-onboarding-module/03-local-setup-ai-core.md#-qdrant-resource-registration-required-once)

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
