# Security Middleware Documentation

## Overview

The **Security Middleware** is responsible for inspecting every incoming request to ensure safety and compliance with our security policies.
Each request is processed step by step, and multiple checks are applied before it reaches the application logic.

The validation flow includes:

* **Request Format** – Ensures the request follows expected structure and standards.
* **XSS Protection** – Detects and prevents cross-site scripting attempts.
* **SQL Injection Filtering** – Blocks malicious SQL payloads in parameters or body data.
* **User Data Validation** – Validates user-supplied data against secure patterns.
* **Input Size Limit** – Prevents oversized request bodies and payloads.
* **Request Rate Limit** – Restricts the number of requests per client within a given time frame.
* **Input Validation** – Applies schema validation and sanitization.
* **CSRF Protection** – Ensures requests contain valid anti-CSRF tokens to prevent cross-site request forgery.
* **IP Validation** – Checks client IP addresses against allowed and blocked lists.
* **Signature Verification** – Ensures data integrity with cryptographic signatures.

This middleware acts as the **first line of defense** in the backend pipeline, reducing attack surfaces and enforcing secure request handling practices.

## Purpose

The Security Middleware exists to provide a centralized, consistent layer of protection across all backend services.
It ensures that malicious or malformed requests are intercepted before reaching business logic, thereby safeguarding sensitive data and system stability.

### Why this middleware exists

* To enforce a uniform security policy across all requests.
* To reduce duplicated security checks in individual handlers.
* To protect the application from common web vulnerabilities (XSS, SQL injection, CSRF, etc.).
* To verify request origin via **IP** and **URL**.
* To maintain **signature** validation on all relevant data.

### The problem it solves

* Without centralized security checks, vulnerabilities can appear in different parts of the system.
* Developers may implement inconsistent or incomplete security measures.
* Attack vectors such as injection, cross-site scripting, or abuse of input size/rate limits can lead to data leaks, denial of service, or unauthorized access.
* Requests from unauthorized IPs or URLs are blocked early.
* Data tampering is detected via signature verification.

### When it should be used

* In every HTTP request lifecycle, before business logic is executed.
* As a **default middleware** applied globally, ensuring all incoming traffic is verified.
* Particularly important for endpoints handling sensitive data, authentication, or financial/transactional operations.
* For services requiring **IP, URL, and signature validation**.

## Features

The **Security Middleware** is part of the wider **Security Service**, which is divided into four main sections: **Request**, **Response**, **Action**, and **Account**.
Each section provides specialized protections that together create a layered security model, including **IP, URL, and signature enforcement**.

### Request Security

Covers all checks applied to **incoming HTTP requests** before reaching application logic.

* **Csrf** – Validates anti-CSRF tokens to prevent cross-site request forgery attacks.
* **Injection** – Detects SQL injection attempts by scanning request items against known malicious patterns.
* **InputSizeLimit** – Restricts maximum request body size to prevent abuse or denial of service.
* **InputValidation** – Validates every request field based on its type (integer, double, string, array, other).
* **Ip** – Evaluates client IP and ensures it matches expected patterns or rules.
* **Url** – Checks request URL against allowed or restricted endpoints.
* **Method** – Validates request method (GET, POST, etc.) against allowed methods.
* **RequestLimit** – Enforces request rate limiting to avoid abuse.
* **UserData** – Collects client metadata such as geo-location, device info, and client headers.
* **Xss** – Detects and filters cross-site scripting (XSS) payloads in request data.
* **Signature** – Verifies cryptographic signatures on request payloads to ensure data integrity.

### Response Security

Applies protections and adjustments to **outgoing responses** before being sent to the client.

* **Compress** – Applies Gzip compression to reduce response size.
* **Escape** – Escapes JSON response data to prevent injection vulnerabilities.
* **Headers** – Adds strong security headers (CSP, HSTS, X-Frame-Options, Referrer-Policy, CORS, etc.).
* **Signature** – Optionally signs response payloads to ensure integrity for clients.

### Security Actions

Handles **specialized actions** for data integrity and escaping mechanisms.

* **EscaperAction** – Provides centralized escaping utilities to sanitize sensitive outputs.
* **Signature** – Uses cryptographic signatures to sign database rows and verify integrity.
* **Ip/Url Verification** – Allows dynamic checking of client IP and request URL in critical actions.

### Account Security

Protects **user accounts** from brute force and abuse scenarios.

* **AccountLocked** – Locks user accounts after exceeding security thresholds.
* **AccountLoginAttempts** – Tracks and enforces limits on failed login attempts.
* **Signature** – Ensures account data changes are validated with cryptographic signatures.

## Usage

### Registration

In a Mezzio (PSR-15) application, the Security Middleware should be registered globally so that every incoming request is checked before reaching domain logic.

You can register it in your application pipeline:

```php
$app->pipe(\App\Middleware\SecurityMiddleware::class);
```

This ensures that:

* **All requests** pass through the Security Middleware.
* Security checks (XSS, SQL injection, CSRF, IP, URL, Signature, etc.) are enforced **before** request handlers or other feature middlewares.
* Responses are also processed by the middleware before being returned to the client.

> 💡 **Tip:** Place the Security Middleware early in the pipeline, but after logging middleware, so that both malicious and valid requests are logged.

### Configuration

The Security Middleware is fully configurable through the `security` configuration array.
Each submodule can be enabled, disabled, and fine-tuned according to system requirements, including **IP, URL, and signature options**.

#### General

* **signature**: Paths to keys, allowed tables, and signature fields.
* **url**: Allowed and blocked URLs.

#### Request

* **ip**: IP whitelist/blacklist.
* **url**: URL whitelist/blacklist.
* **method**: Allowed HTTP methods.
* **xss**: Enable/disable XSS checks.
* **injection**: Enable/disable SQL injection checks.
* **inputValidation**: Type-based input validation.
* **inputSizeLimit**: Max request body size.
* **requestLimit**: Rate limiting.
* **userData**: Collect client metadata (geo, device, headers).
* **csrf**: Enable CSRF token validation.
* **signature**: Enable request signature validation.

#### Response

* **header**: Enable security headers.
* **escape**: Enable response escaping.
* **compress**: Enable Gzip compression.
* **signature**: Enable response signature signing.

#### Account

* **account**: Failed login attempts and TTL.
* **signature**: Validate account-related signature fields.

```php
return [
'security'     => [
        // General
        'signature'       => [
            'public_key'       => $basePath . '/data/keys/signature_public_key.pem',
            'private_key'      => $basePath . '/data/keys/signature_private_key.pem',
            'allowed_tables'   => ['user_account', 'role_account', 'permission_role'],
            'signature_fields' => [
                'user_account'    => ['id', 'name', 'identity', 'email', 'mobile', 'credential', 'status', 'multi_factor_status', 'multi_factor_secret'],
                'role_account'    => ['id', 'user_id', 'role', 'section'],
                'permission_role' => ['id', 'key', 'resource', 'section', 'module', 'role'],
            ],
        ],
        'url'            => [
            'is_active' => true,
            'whitelist' => [
                '/api/profile',
                '/api/data',
            ],
            'blacklist' => [
                '/admin',
            ],
        ],
        // Request
        'ip'             => [
            'is_active' => true,
            'whitelist' => [
                '172.18.0.1',
                '192.168.1.1',
                '10.0.0.0/24', // Range
            ],
            'blacklist' => [
                'unknown',
                '203.0.113.5',
                '198.51.100.0/24', // Range
            ],
        ],
        'method'         => [
            'is_active'    => true,
            'allow_method' => ['POST', 'GET'],
        ],
        'xss'            => [
            'is_active'        => true,
            'ignore_whitelist' => true,
            'pattern_type'     => 'standard' // basic, standard, critical
        ],
        'injection'      => [
            'is_active'        => true,
            'ignore_whitelist' => true,
            'pattern_type'     => 'standard'
        ],
        'inputValidation'=> [
            'is_active'        => true,
            'ignore_whitelist' => true,
        ],
        'inputSizeLimit' => [
            'is_active'      => true,
            'max_input_size' => 1048576,
        ],
        'requestLimit'   => [
            'is_active'        => true,
            'ignore_whitelist' => true,
            'max_requests'     => 100,
            'rate_limit'       => 60,
        ],
        'userData'       => [
            'is_active'         => true,
            'ignore_whitelist'  => true,
            'geo_location_path' => $basePath . '/data/geoLite/GeoLite2-City.mmdb',
        ],
        'csrf'           => [
            'is_active'        => true,
            'ignore_whitelist' => true,
            'check_list' => []
        ],
        'signature'      => [
            'is_active' => true,
        ],
        // Response
        'header'         => [
            'is_active' => true,
        ],
        'escape'         => [
            'is_active' => true,
        ],
        'compress'       => [
            'is_active' => true,
        ],
        'signature'      => [
            'is_active' => true,
        ],
        // Account
        'account'        => [
            'attempts' => 5,
            'ttl'      => 3600,
        ],
    ],
];

```
