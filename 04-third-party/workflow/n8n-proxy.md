# **Workflow Gate Proxy**

A lightweight reverse-proxy built with **GoFiber**, configured entirely through a single `routes.json` file.
Each route defines:

* a public access path
* its upstream target
* headers that must be injected
* an authentication method (`jwt-rsa` or `static`)
* key/value rules used for authentication and header forwarding

This allows multiple access paths to point to the **same upstream service** while applying different authentication methods.

---

## **Config File: `routes.json` Example**

```json
{
    "routes": [
        {
            "path": "v1",
            "upstream": "http://localhost:7856",
            "headers": {
                "Authorization": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAa",
                "internal": "nano-x-api"
            },
            "auth": {
                "method": "jwt-rsa",
                "key": "Authorization",
                "value": "-----BEGIN PUBLIC KEY-----\nMIIBIj\n-----END PUBLIC KEY-----"
            }
        },
        {
            "path": "draft-v1",
            "upstream": "http://localhost:7856",
            "headers": {
                "Authorization": "N8N-TOKEN-AAAAAAAAAAA-BBB"
            },
            "auth": {
                "method": "static",
                "key": "X-DIGRC-API",
                "value": "MY_SECRET_TOKEN_10010"
            }
        }
    ]
}
```

---

## **Config File: `routes.json`- in our use case**
```json
{
    "routes": [
        {
            "path": "diflow",
            "upstream": "http://digrc_n8n_webhook:5678",
            "headers": {
                   "X-N8N-API-KEY": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0YjgzMzc0Yi1iMWNhLTQ2ZGYtOTY5ZC0xNmZmZDQ1ODQ1ZGMiLCJpc3MiOiJuOG4iLCJhdWQiOiJwdWJsaWMtYXBpIiwiaWF0IjoxNzY0MTAxMjk3fQ.RJn2tc94xHiZebHjD1sHnTDCqxCl470V0EMXLId4ZR8"

            },
            "auth": {
                "method": "jwt-rsa",
                "key":"Authorization",
                "value": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA5flxpe4A4VErmfrc+uzN\nG89SsNP9KPPPofLDxorGx8QSycAOMx7mY+s0CBqmgoQkssP+tUyCLQLe613E4Khc\nwmlqsMsGVKJ42FsnLBrHIA3Qu32jOsjCd/VbftllUehlFDWIMHiMuz5F+de2larI\nR+zV68ZtAJtCtRQbEVpHII6KSn8ny/7QruhBbnI1VkpGY27kT6RklodMESYzjb8y\nT3VXe/CQddOKneQaQ0uFWO0RZuuWRUZt5XhRLCWwEZ34R4WJdjXwLB6jWNihWFFQ\nb83P+eN+2g3V2Ofr4XqKtopCWnB3/CIHLnb+iYlXB+sDCxiRYFcrpWWHlcUZ+ggM\nEQIDAQAB\n-----END PUBLIC KEY-----"
            }
        }
    ]
}
```

---
## **Route Structure Explanation**

### `path`

The public-facing route prefix.
Example:

```
http://SERVER:PORT/v1/...
http://SERVER:PORT/draft-v1/...
```

### `upstream`

The backend service to forward requests to.
Both routes in this config point to:

```
http://localhost:7856
```

### `headers`

Static headers injected into **every** forwarded upstream request.
Example:

```json
"headers": {
    "Authorization": "N8N-TOKEN-AAAAAAAAAAA-BBB"
}
```

### `auth`

Each route can declare its own authentication method.

---

## **Supported Auth Methods**

### 🔐 1. `jwt-rsa`

Used when the client must provide a valid JWT token.

```json
"auth": {
    "method": "jwt-rsa",
    "key": "Authorization",
    "value": "-----BEGIN PUBLIC KEY-----..."
}
```

How it works:

* Proxy reads the JWT from incoming request header defined in `key`
  (Example: `Authorization` header)
* Proxy validates token signature using the RSA public key provided in `value`
* If valid: request is forwarded with injected headers
* If invalid: `401 Unauthorized`

---

### 🔐 2. `static`

Used when the client must provide a **specific static token**.

```json
"auth": {
    "method": "static",
    "key": "X-DIGRC-API",
    "value": "MY_SECRET_TOKEN_10010"
}
```

How it works:

* Incoming request must contain a header named `X-DIGRC-API`
* Its value **must match** `"MY_SECRET_TOKEN_10010"`
* If valid → forward to upstream with injected headers
* If invalid → reject with `403 Forbidden`

This is ideal for:

* internal microservices
* N8N automation
* cron jobs
* systems that don't handle JWT

---

## **Routing Logic**

When your upstream exposes:

```
http://localhost:7856/workflows/query
```

Route **v1** exposes it as:

```
http://SERVER:PORT/v1/workflows/query
```

Route **draft-v1** exposes it as:

```
http://SERVER:PORT/draft-v1/workflows/query
```

Both reach the same upstream but enforce different access methods.

---

## **Running the Proxy**

1. Place your config file in the project root:

```
routes.json
```

2. Start the proxy server:

```bash
go run main.go
```

3. Call routes:

```
http://SERVER:PORT/v1/...
http://SERVER:PORT/draft-v1/...
```

---

## **Debug Output**

Each request logs:

* Incoming route
* Auth method used
* Headers injected
* Final upstream URL

Example:

```
[ROUTE] draft-v1 -> /workflows/query
[AUTH] static (key=X-DIGRC-API)
[UPSTREAM] http://localhost:7856/workflows/query
[HEADERS] Authorization=N8N-TOKEN-AAAAAAAAAAA-BBB
```

