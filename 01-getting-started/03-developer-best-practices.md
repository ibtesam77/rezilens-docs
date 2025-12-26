# Developer Best Practices & Guidelines

This document provides a comprehensive summary of development rules, conventions, and best practices for working on the platform. It aims to improve consistency, maintainability, and security.

---

## 1. Backend Development

### 1.1. API Standards

* All backend services must expose **RESTful APIs only** (no server-rendered views).
* Every request **must include a valid authentication token**.
* All **POST requests must have a JSON request body**.
* APIs must follow **consistent RESTful naming** and return standardized JSON responses.
* Requests and responses must use **UTF-8 encoding**.
* All APIs should support **HTTP/2 or HTTP/3**.
* **SSL/TLS encryption is mandatory**.
* Include **rate limiting** and **pagination** for large datasets.

### 1.2. JSON Response Format

* **Success (list with pagination):**

```json
{
  "result": true,
  "data": {
    "list": [],
    "paginator": {
      "count": 0,
      "limit": 0,
      "page": 0
    }
  },
  "error": []
}
```

* **Success (single object):**

```json
{
  "result": true,
  "data": {"id": 1, "name": "Example"},
  "error": []
}
```

* **Error:**

```json
{
  "result": false,
  "data": [],
  "error": [{"message": "Invalid authentication token", "key": "auth-invalid"}]
}
```

### 1.3. Security Rules

* Validate all requests for **SQL Injection**, **XSS**, and **CSRF**.
* Malicious or invalid requests must **return standardized error responses**.
* Use **prepared statements / ORM-safe queries**.
* Apply **input validation, sanitization, and encoding** consistently.
* Follow security best practices in `docs/03-backend/guides/security.md`.
* Enable **audit logging** for critical actions.

### 1.4. Coding Standards

* Follow **framework-specific coding standards**:

    * PHP → **PSR-12**
    * Go → **golint / govet**
* Ensure code is **clean, maintainable, and documented**.
* Write **unit and integration tests**.
* Use **structured logging**.
* Prioritize **readability, scalability, and modularity**.
* Generate **UUID v7** for slugs/keys if not provided.

### 1.5. Documentation in Code

* Use **docblocks** for classes, methods, and functions.
* Add **inline comments** for complex business logic.
* Document API usage inside controllers/handlers.
* Keep documentation **concise and clear**.

### 1.6. Naming Conventions

* **Files & Folders:** `camelCase`, singular (e.g., `userService/`).
* **Database Tables:** `snake_case` (e.g., `user_profile`).
* **Variables & Functions:** `camelCase`.
* **Constants:** `UPPER_SNAKE_CASE`.
* **API Endpoints:** Plural for collections (e.g., `/users`), singular with ID for single resources (`/user/123`).

---

## 2. Frontend Development

* Panels built with **Vue.js 3** and **Nuxt.js**.
* Components must be **modular and reusable**.
* Backend communication through **documented APIs**.
* Include **token-based authentication** in headers.
* Follow **Vue Style Guide** for naming, structure, and component design.
* Ensure **responsive design and accessibility standards**.
* Write **unit and E2E tests** for critical components.

---

## 3. General Rules

* Follow **repository conventions** (`docs/00-overview/conventions.md`).
* Use **Docker** for local development.
* Never commit secrets → use `.env` or a secret manager.
* Follow the **Pull Request process** (`docs/01-getting-started/templates/pull-request.md`).
* Always update documentation for new modules or changes.
* Maintain **consistent commit messages and branching strategy**.

---

## 4. Coding Basics

* Keep functions **short and single-purpose**.
* Validate all **incoming data**.
* Handle errors gracefully with **standardized JSON responses**.
* Write **loosely coupled, scalable code**.
* Use **version control discipline**: meaningful commits, clear messages.
* Apply **code reviews and pair programming** for quality assurance.

---

## 5. Developer Checklist & Workflow

* [ ] Use **token authentication** for all requests.
* [ ] POST request bodies = **JSON only**.
* [ ] Validate inputs for **SQLi/XSS/CSRF**.
* [ ] APIs follow **RESTful + consistent JSON format**.
* [ ] Requests over **HTTP/2 or HTTP/3 + SSL**.
* [ ] Follow **framework coding standards**.
* [ ] Generate **UUID v7** for slug/key if not provided.
* [ ] Document code with **docblocks + inline notes**.
* [ ] Use **consistent naming conventions**.
* [ ] Update documentation regularly.
* [ ] Implement **unit, integration, and E2E tests**.
* [ ] Ensure **responsive and accessible frontend components**.
* [ ] Maintain **version control best practices**.
* [ ] Conduct **peer code reviews** before merging.
* [ ] Run **automated linting and security checks** prior to commits.
* [ ] Follow **CI/CD pipeline requirements** for deployments.
* [ ] Monitor **performance metrics and logging** in production.
* [ ] Follow **issue tracking and task management workflow** to ensure proper task closure.
