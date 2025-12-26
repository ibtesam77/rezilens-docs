# Middleware Documentation Template

This document serves as a template for documenting each middleware in the backend system.  
Each middleware may contain multiple submodules or actions (e.g., JWT under Authentication, RBAC under Authorization, etc.).

---

# [Middleware Name]

## Overview
Brief description of what this middleware does and why it is important.

## Purpose
- Why this middleware exists.
- The problem it solves.
- When it should be used.

## Features
- Feature 1
- Feature 2
- Feature 3

## Submodules / Methods
List and describe submodules or methods within this middleware.

### Example: Authentication Middleware
- **JWT Handling**
    - Action: Token generation
    - Action: Token validation
    - Action: Token refresh
- **Session Support**
    - Action: Cookie-based login
    - Action: Logout flow

### Example: Authorization Middleware
- **Role-Based Access Control (RBAC)**
    - Action: Role validation
    - Action: Permission checks
    - Action: Resource access mapping

### Example: Security Middleware
- **XSS Protection**
- **SQL Injection Filtering**
- **File Upload Validation**
- **Rate Limiting**

## Usage
### Registration
How to register/enable this middleware.

```php
$app->pipe(\App\Middleware\[MiddlewareName]::class);
```

### Configuration
Explain any environment variables, settings, or parameters.

```php
return [
    'middleware' => [
        'auth' => [
            'token_lifetime' => 3600,
            'issuer' => 'my-app',
        ],
    ],
];
```

## Request Flow
Explain where this middleware sits in the lifecycle.

```mermaid
graph LR
    A[Incoming Request] --> B[[Middleware: Logger]]
    B --> C[[Middleware: Authentication]]
    C --> D[[Middleware: Authorization]]
    D --> E[[Middleware: Security]]
    E --> F[Request Handler]
```

## Examples
Provide real-world request/response examples.

### Example Request
```http
GET /api/protected-resource
Authorization: Bearer <token>
```

### Example Response
```json
{
  "status": "ok",
  "user": {
    "id": 123,
    "role": "admin"
  }
}
```

## Error Handling
Describe common error cases.

| Condition        | Response Code | Message       |
|------------------|---------------|---------------|
| Missing token    | 401           | Unauthorized  |
| Invalid role     | 403           | Forbidden     |
| Rate limit hit   | 429           | Too Many Requests |

## Best Practices
- Keep it stateless whenever possible.
- Place before/after other middlewares as needed.
- Avoid logging sensitive data.

## Related Middleware
- [Authentication](./01-authentication.md)
- [Authorization](./02-authorization.md)
- [Security](./03-security.md)
- [Logger](./04-logger.md)

---

# Appendix

## Action Documentation Template
Each submodule action can be documented with this mini-structure:

### [Action Name]
- **Description:** Short explanation of what it does.
- **Input:** Required parameters.
- **Output:** What it returns or modifies.
- **Example:**

```php
// Example PHP usage for [Action Name]
$service->doSomething($input);
```
