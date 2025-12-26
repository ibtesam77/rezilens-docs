
# 🧩 Assets Management API (NestJS)

A backend service built with **NestJS**, using **MongoDB** for data storage and **pnpm** as the package manager.

---

## 🚀 Getting Started (Local Setup)

### 1. Clone the repository

```bash
git clone git@github.com:DigitalGRC/assets-management.git
cd assets-management
````

---

### 2. Install dependencies

This project uses **pnpm** as its package manager.

If you don’t have it yet:

```bash
npm install -g pnpm
```

Then install dependencies:

```bash
pnpm install
```

---

### 3. Setup environment variables

Create a `.env` file in the project root and add the following content:

```bash
MONGODB_HOST=localhost
MONGODB_PORT=27018
ASSET_SERVICE_MONGO_DB_NAME=assets
MONGODB_URL=mongodb://${MONGODB_HOST}:${MONGODB_PORT}/${ASSET_SERVICE_MONGO_DB_NAME}?readPreference=primary&appname=MongoDB%20Compass&directConnection=true&ssl=false
ASSET_SERVICE_PRIVATE_ACCESS_KEY=aaa-bbb-ccc
ASSET_SERVICE_PORT=9000
```

---

### 4. Run MongoDB with Docker 🐳

If you don’t have a local MongoDB instance, you can spin one up easily using Docker:

```bash
docker run -d \
  --name assets-mongo \
  -p 27018:27017 \
  mongo:latest
```

> 🧠 Note: The container maps **MongoDB’s internal port 27017** to your **local port 27018** (as defined in `.env`).

You can verify it’s running:

```bash
docker ps
```

---

### 5. Run the Application

To start the app in development mode:

```bash
pnpm run start:dev
```

The API will start on:

```
http://localhost:9000
```

---

## 💻 Running in VS Code

This project includes a VSCode **launch configuration** for convenience.

Example `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node-terminal",
      "request": "launch",
      "name": "Launch Program",
      "command": "pnpm run start:dev",
      "env": {
        "ENV_NAME": "development"
      }
    }
  ]
}
```

You can start debugging by:

1. Opening VS Code’s **Run and Debug** panel (`Ctrl + Shift + D` or `Cmd + Shift + D`)
2. Selecting **"Launch Program"**
3. Clicking **▶ Run**

---

## 📬 API Testing with Postman

A ready-to-use **Postman collection** is available inside the project’s root folder:

```
/postman
```

### To import and test:

1. Open **Postman**
2. Click **Import**
3. Select the exported Postman collection JSON from the `/postman` folder
4. You can now test all API endpoints locally at:

   ```
   http://localhost:9000
   ```

---

## ⚙️ Common Commands

| Command               | Description                 |
| --------------------- | --------------------------- |
| `pnpm install`        | Install dependencies        |
| `pnpm run start:dev`  | Run app in watch (dev) mode |
| `pnpm run start:prod` | Run app in production mode  |
| `pnpm run lint`       | Lint code                   |
| `pnpm run test`       | Run tests                   |

---

## 🧠 Notes

* Make sure Docker is running if using MongoDB via container.
* Ensure the `.env` file matches your database and environment setup.
* If port `27018` is already in use, update both your `.env` and Docker run command to use a different port.

---

## 📄 License

This project is maintained by **DigitalGRC**.
All rights reserved © 2025.

