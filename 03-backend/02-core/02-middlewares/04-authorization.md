# Authorization Middleware

## Overview

The **Authorization Middleware** is responsible for validating that authenticated users have sufficient permissions to access requested resources.
It ensures that only users with the correct roles and privileges can perform actions within the system.
This middleware runs **after** the `RequestPreparationMiddleware`, `SecurityMiddleware`, and `AuthenticationMiddleware`.

The validation flow includes:

* **Request Section Identification** – Determines which section the request belongs to (`api`, `admin`, etc.).
* **Role Retrieval** – Fetches the user’s roles based on the identified section.
* **Page Key Generation** – Constructs a page key based on route parameters.
* **Permission Check** – Validates the user’s roles against the required permissions for the requested page using `permissionService`.

This middleware ensures **only authorized users** progress to the next stage of request handling.

---

## Purpose

The Authorization Middleware centralizes the process of permission checking, providing a consistent and reliable mechanism to ensure users can only access resources for which they have appropriate roles.

### Why this middleware exists

* To prevent unauthorized access to system resources.
* To ensure user roles are enforced consistently across all sections of the application.
* To simplify and centralize permission management for developers.

### The problem it solves

* Without a dedicated authorization layer, access control checks would need to be implemented individually in each handler, leading to potential inconsistencies.
* It reduces security risks by enforcing a uniform permission policy.

### When it should be used

* For all routes that require role-based or permission-based access control.
* After Authentication Middleware to ensure the user identity is verified before permissions are checked.

---

## Features

The Authorization Middleware provides the following key features:

### Section-based Role Validation

* Determines which section the request belongs to (e.g., `api`, `admin`).
* Fetches user roles specific to that section.

### Page Key Generation

* Constructs a unique page key from route parameters (`section`, `module`, `package`, `handler`).
* Ensures accurate mapping between requested resources and permission rules.

### Permission Checks

* Uses `permissionService` to verify that user roles are authorized for the requested page.
* Denies access immediately if permission is insufficient.
* Allows the request to proceed only if all checks pass.

### Centralized Access Control

* Enforces consistent permission checks across the entire application.
* Reduces duplication of access logic in individual handlers.
* Simplifies maintenance and auditing of user permissions.

---

## Usage

Register the Authorization Middleware after Authentication Middleware in your application pipeline:

```php
$app->pipe(\App\Middleware\AuthenticationMiddleware::class);
$app->pipe(\App\Middleware\AuthorizationMiddleware::class);
```

This ensures that:

* Only authenticated users reach the authorization stage.
* Permissions are checked before accessing any application resources.

---

## Configuration

The Authorization Middleware can be configured through a `permissions` array or service, defining roles, page keys, and allowed actions.

```php
return [
    'permissions' => [
        'check_permission_service' => \App\Service\PermissionService::class,
        'roles' => [
            'admin',
            'member',
            'companyadmin',
            // ... other roles
        ],
    ]
];
```

---

## Example Request

```http
POST /api/profile
Authorization: Bearer <access_token>
```

## Example Response

```json
  {
  "result": true,
  "data": {
    "id": 123,
    "role": "admin"
  },
  "error": []
}
```

---

## Error Handling

| Condition                | Response Code | Message            |
| ------------------------ | ------------- | ------------------ |
| User not authenticated   | 401           | Unauthorized       |
| Insufficient permissions | 403           | Forbidden          |
| Page key not found       | 404           | Resource not found |

---

## Role List

| #  | Name                     | Title              | Section |
| -- | ------------------------ | ------------------ | ------- |
| 1  | member                   | System Member      | api     |
| 2  | admin                    | System Admin       | admin   |
| 3  | companyadmin             | Company Admin      | api     |
| 4  | companygovernancemanager | Governance Manager | api     |
| 5  | companyassessmentmanager | Assessment Manager | api     |
| 6  | companyassessmentofficer | Assessment Officer | api     |
| 7  | companycompliancemanager | Compliance Manager | api     |
| 8  | companycomplianceofficer | Compliance Officer | api     |
| 9  | companyriskmanager       | Risk Manager       | api     |
| 10 | companyriskofficer       | Risk Officer       | api     |
| 11 | companyauditmanager      | Audit Manager      | api     |
| 12 | companyauditor           | Auditor            | api     |


## Best Practices

* Place **AuthorizationMiddleware** immediately after **AuthenticationMiddleware**.
* Keep permission rules and page keys **centralized** in a service or configuration.
* Regularly audit and update roles and permissions.
* Deny access by default and explicitly allow authorized roles.
* Log permission failures for monitoring and auditing purposes.