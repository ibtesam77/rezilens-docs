# Authentication Middleware

## Overview
The **Authentication Middleware** is responsible for verifying the identity of users through **JSON Web Tokens (JWTs)**.  
It ensures that only valid, non-expired, and authorized tokens can access the system.  
This middleware runs **after** the `RequestPreparationMiddleware` and `SecurityMiddleware`, and **before** the `AuthorizationMiddleware`.

The validation flow includes:
- **Token Extraction** – Gets `Authorization` or `Authorization: Bearer` headers, including `refresh-token`.
- **Token Validation** – Verifies the structure, integrity, and signature of the token using the Firebase\JWT library.
- **Token Decoding** – Decrypts token payloads with `TokenService`.
- **User Verification** – Checks user existence, status, and lock state.
- **Context Preparation** – Loads user data from cache and marks them online.

This middleware ensures **only authenticated users** progress to the next pipeline stage.

---

## Purpose
The Authentication Middleware centralizes the process of authenticating users, providing a single, consistent mechanism to handle and validate tokens.

### Why this middleware exists
- To authenticate incoming requests based on JWT tokens.
- To prevent access from users with invalid, expired, or tampered tokens.
- To provide a standardized user identity context to downstream logic.

### The problem it solves
- Without a centralized authentication layer, token verification would be inconsistent or duplicated across services.
- It prevents unauthorized access due to token forgery or expired credentials.
- It reduces security risks by validating issuer, audience, and origin IP.

### When it should be used
- For all routes and endpoints requiring authentication.
- Before the Authorization Middleware to ensure user identity is confirmed before permissions are checked.

---

## Features

### Token Handling
- Extracts `Authorization` or `Authorization: Bearer` headers from each request.
- Accepts both `access` and `refresh` tokens.
- Ensures tokens are set and not empty before further processing.

### Token Decryption and Validation
- Decrypts JWT tokens using Firebase\JWT and `TokenService`.
- Validates:
    - **uid** is an integer.
    - **type** is either `access` or `refresh`.
    - **id** is a valid string.
    - **exp** is not expired.
    - **iat** is not skewed more than 60 seconds in the future.
    - **iss** and **aud** match configured values.
    - **ip** matches current client IP when `check_ip` is enabled and `type` is `access`.
- Returns standardized error codes for:
    - Invalid token structure
    - Expired token
    - Invalid issued time
    - Invalid issuer or audience
    - Invalid IP address
    - Token not found in cache

### User Context Loading
- Fetches user data from cache using `cacheService->getUser(uid)`.
- Validates that the user exists and is active.
- Verifies token keys against stored user keys:
    - `access_keys[id]` for `access` tokens
    - `refresh_keys[id]` for `refresh` tokens

### Security Checks
- Confirms user is **not locked** (handled in `SecurityMiddleware`).
- Confirms user account is **active** and not disabled.
- Confirms **multi-factor authentication** status is passed.
- Updates `updateUserOnline` state in cache.

---

## Token Validation Flow

```mermaid
graph TD
    A[JWT Token from Request Header] --> B[Check not empty]
    B --> C[JWT::decode using Firebase\JWT]
    C --> D{Valid structure? (uid, type, id)}
    D -- No --> Z1[Return error: invalid-token-structure]
    D -- Yes --> E{Expired? exp < time()}
    E -- Yes --> Z2[Return error: token-expired]
    E -- No --> F{Issued time in future? iat > now+60}
    F -- Yes --> Z3[Return error: invalid-issued-time]
    F -- No --> G{Valid iss & aud?}
    G -- No --> Z4[Return error: invalid-issuer-or-audience]
    G -- Yes --> H{Check IP (if enabled and access type)}
    H -- Invalid --> Z5[Return error: invalid-ip-address]
    H -- Valid --> I[Get user from cache by uid]
    I -- Not found --> Z6[Return error: user-not-found]
    I -- Found --> J{Is access token valid?}
    J -- Yes --> X[Return valid token payload]
    J -- No --> K{Is refresh token valid?}
    K -- Yes --> X[Return valid token payload]
    K -- No --> Z7[Return error: token-not-valid]
```

---

## Usage

```php
$app->pipe(\App\Middleware\SecurityMiddleware::class);
$app->pipe(\App\Middleware\AuthenticationMiddleware::class);
$app->pipe(\App\Middleware\AuthorizationMiddleware::class);
```

---

## Configuration

```php
return [
    'auth' => [
        'iss'        => 'my-app',
        'aud'        => 'my-audience',
        'check_ip'   => true,
        'allowed_ips' => [
            '192.168.1.1',
            '10.0.0.0/24',
        ],
        'algorithm'  => 'HS256',
        'secret_key' => 'your-secret-key',
    ]
];
```

---

## Example Request

```http
POST /api/profile
Authorization: Bearer <access_token>
Refresh-Token: <refresh_token>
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

| Condition                        | Response Code | Message                    |
|--------------------------------|--------------|-----------------------------|
| Token missing or empty          | 401          | Unauthorized                |
| Invalid token structure          | 401          | Invalid token structure     |
| Token expired                    | 401          | Token expired               |
| Invalid issued time              | 401          | Invalid issued time         |
| Invalid issuer or audience       | 401          | Invalid issuer or audience  |
| Invalid IP address               | 403          | Invalid IP address          |
| User not found                   | 404          | User not found               |
| Token not valid (no key match)   | 401          | Token not valid              |

---

## Best Practices
- Always place AuthenticationMiddleware **after** SecurityMiddleware and **before** AuthorizationMiddleware.
- Use **short-lived access tokens** and **longer-lived refresh tokens**.
- Regularly rotate secret keys used for signing tokens.
- Ensure **all tokens are cached and tracked per user** to allow forced logout and session revocation.
- Do not log raw tokens — only log token IDs or hashes for audit purposes.
- Combine with SecurityMiddleware to prevent attacks before token validation.
