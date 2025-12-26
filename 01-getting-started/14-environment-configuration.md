# Environment Configuration

This document describes all environment variables used in the DiGRC platform. It covers variables used in Docker Compose, application configuration, and default values.
> **Note:** Default values are taken from the Docker Compose environment variables with fallback values.

## DiGRC Api Service

All the configs for a `digrc-api-service`

| Key                                     | Default / Example             | Section           | Short Description                                                                                                                                                              |
|-----------------------------------------|-------------------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PLATFORM_TITLE`                        | `DiGRC Local Core`            | digrc-api-service | Platform title                                                                                                                                                                 |
| `PLATFORM_VERSION`                      | `local-100`                   | digrc-api-service | Platform version                                                                                                                                                               |
| `BRANCH_ENV`                            | `local`                       | digrc-api-service | Deployment environment branch                                                                                                                                                  |
| `BASE_URL`                              | `http://localhost:8080`       | digrc-api-service | Base URL for the API service                                                                                                                                                   |
| `INTL_LOCAL`                            | `en_US`                       | digrc-api-service | Default locale for platform                                                                                                                                                    |
| `INTL_CURRENCY`                         | `USD`                         | digrc-api-service | Default currency                                                                                                                                                               |
| `INTL_TIMEZONE`                         | `Asia/Dubai`                  | digrc-api-service | Default timezone                                                                                                                                                               |
| `INTL_DATE_LOCAL`                       | `en_US`                       | digrc-api-service | Locale for date formatting                                                                                                                                                     |
| `INTL_DATE_PATTERN`                     | `yyyy/MM/dd HH:mm:ss`         | digrc-api-service | Date format pattern                                                                                                                                                            |
| `MYSQL_DB_HOST`                         | `digrc_mysql`                 | digrc-api-service | MySQL host                                                                                                                                                                     |
| `MYSQL_DB_PORT`                         | `3306`                        | digrc-api-service | MySQL port                                                                                                                                                                     |
| `MYSQL_DB_USER`                         | `root`                        | digrc-api-service | MySQL username                                                                                                                                                                 |
| `MYSQL_DB_PASSWORD`                     | `-`                           | digrc-api-service | MySQL password                                                                                                                                                                 |
| `MYSQL_DB_NAME`                         | `grc_local`                   | digrc-api-service | MySQL database name                                                                                                                                                            |
| `REDIS_HOST`                            | `digrc_redis`                 | digrc-api-service | Redis host                                                                                                                                                                     |
| `REDIS_NAMESPACE`                       | `drc_local`                   | digrc-api-service | Redis namespace                                                                                                                                                                |
| `REDIS_PORT`                            | `6379`                        | digrc-api-service | Redis port                                                                                                                                                                     |
| `REDIS_PASSWORD`                        | `-`                           | digrc-api-service | Redis password                                                                                                                                                                 |
| `JWT_EXP_ACCESS`                        | `3600`                        | digrc-api-service | JWT access token expiry (seconds)                                                                                                                                              |
| `JWT_EXP_REFRESH`                       | `86400`                       | digrc-api-service | JWT refresh token expiry (seconds)                                                                                                                                             |
| `JWT_CHECK_AUD`                         | `0`                           | digrc-api-service | JWT audience check                                                                                                                                                             |
| `JWT_CHECK_IP`                          | `0`                           | digrc-api-service | JWT IP check                                                                                                                                                                   |
| `JWT_USE_ORIGIN`                        | `0`                           | digrc-api-service | JWT use origin                                                                                                                                                                 |
| `ACCOUNT_REGISTER_STATUS`               | `0`                           | digrc-api-service | Enable/disable registration                                                                                                                                                    |
| `ACCOUNT_LOGIN_SESSION_POLICY`          | `multi`                       | digrc-api-service | Login session policy                                                                                                                                                           |
| `ACCOUNT_LOGIN_CHECK_SIGNATURE`         | `0`                           | digrc-api-service | Check login signature                                                                                                                                                          |
| `ACCOUNT_MULTIFACTOR_STATUS`            | `0`                           | digrc-api-service | Multi-factor authentication status                                                                                                                                             |
| `ACCOUNT_OAUTH_LOGIN`                   | `0`                           | digrc-api-service | Enable OAuth login                                                                                                                                                             |
| `ACCOUNT_OAUTH_REGISTER`                | `0`                           | digrc-api-service | Enable OAuth registration                                                                                                                                                      |
| `ACCOUNT_OAUTH_MICROSOFT_STATUS`        | `0`                           | digrc-api-service | Microsoft OAuth login status                                                                                                                                                   |
| `ACCOUNT_OAUTH_MICROSOFT_CALLBACK`      | `''`                          | digrc-api-service | Microsoft OAuth callback URL                                                                                                                                                   |
| `ACCOUNT_OAUTH_MICROSOFT_CLIENT_ID`     | `''`                          | digrc-api-service | Microsoft OAuth client ID                                                                                                                                                      |
| `ACCOUNT_OAUTH_MICROSOFT_CLIENT_SECRET` | `''`                          | digrc-api-service | Microsoft OAuth client secret                                                                                                                                                  |
| `ACCOUNT_OAUTH_MICROSOFT_TENANT_ID`     | `''`                          | digrc-api-service | Microsoft OAuth tenant ID                                                                                                                                                      |
| `ACCOUNT_OAUTH_GOOGLE_STATUS`           | `0`                           | digrc-api-service | Google OAuth login status                                                                                                                                                      |
| `ACCOUNT_OAUTH_GOOGLE_CALLBACK`         | `''`                          | digrc-api-service | Google OAuth callback URL                                                                                                                                                      |
| `ACCOUNT_OAUTH_GOOGLE_CLIENT_ID`        | `''`                          | digrc-api-service | Google OAuth client ID                                                                                                                                                         |
| `ACCOUNT_OAUTH_GOOGLE_CLIENT_SECRET`    | `''`                          | digrc-api-service | Google OAuth client secret                                                                                                                                                     |
| `ACCOUNT_RECAPTCHA_PUBLIC_KEY`          | `''`                          | digrc-api-service | reCAPTCHA public key                                                                                                                                                           |
| `ACCOUNT_RECAPTCHA_SECRET_KEY`          | `''`                          | digrc-api-service | reCAPTCHA secret key                                                                                                                                                           |
| `NOTIFICATION_MAIL_DNS`                 | `''`                          | digrc-api-service | Mail DNS server                                                                                                                                                                |
| `NOTIFICATION_MAIL_FROM_ADDRESS`        | `noreply@digrc.com`           | digrc-api-service | Mail sender address                                                                                                                                                            |
| `NOTIFICATION_MAIL_FROM_NAME`           | `DiGRC`                       | digrc-api-service | Mail sender name                                                                                                                                                               |
| `EVIDENCE_ALLOWED_SIZE_MIN`             | `1kb`                         | digrc-api-service | Minimum allowed evidence file size                                                                                                                                             |
| `EVIDENCE_ALLOWED_SIZE_MAX`             | `16mb`                        | digrc-api-service | Maximum allowed evidence file size                                                                                                                                             |
| `S3_ENDPOINT`                           | `''`                          | digrc-api-service | S3 storage endpoint                                                                                                                                                            |
| `S3_KEY`                                | `''`                          | digrc-api-service | S3 access key                                                                                                                                                                  |
| `S3_SECRET`                             | `''`                          | digrc-api-service | S3 secret key                                                                                                                                                                  |
| `AI_CORE`                               | `''`                          | digrc-api-service | AI core URL endpoint: It is recommended to use the Docker container name along with its port. If using the actual URL is necessary, coordinate with the technical team         |
| `AI_TOKEN`                              | `''`                          | digrc-api-service | AI authentication token                                                                                                                                                        |
| `AI_LLM_QUERY`                          | `''`                          | digrc-api-service | AI LLM query engine endpoint: It is recommended to use the Docker container name along with its port. If using the actual URL is necessary, coordinate with the technical team |
| `LOGGER_STORAGE`                        | `mysql`                       | digrc-api-service | Logging storage type                                                                                                                                                           |
| `LOGGER_MONGODB_URL`                    | `mongodb://digrc_mongo:27017` | digrc-api-service | MongoDB URL for logs                                                                                                                                                           |
| `LOGGER_MONGODB_DATABASE`               | `grc_dev`                     | digrc-api-service | MongoDB database for logs                                                                                                                                                      |
| `LOGGER_MONGODB_COLLECTION`             | `log`                         | digrc-api-service | MongoDB collection for logs                                                                                                                                                    |
| `LOGGER_LIMITATION_CLEANUP`             | `true`                        | digrc-api-service | Auto-clean logs                                                                                                                                                                |
| `LOGGER_LIMITATION_MAXIMUM_RECORDE`     | `100000`                      | digrc-api-service | Max number of log records                                                                                                                                                      |
| `SECURITY_IP_WHITELIST`                 | `''`                          | digrc-api-service | Allowed IP addresses                                                                                                                                                           |
| `SECURITY_IP_BLACKLIST`                 | `''`                          | digrc-api-service | Blocked IP addresses                                                                                                                                                           |
| `SECURITY_IP_LOCAL_RANGES`              | `127.0.0.1, ::1`              | digrc-api-service | Local IP ranges                                                                                                                                                                |
| `SECURITY_IP_INTERNAL_RANGES`           | `10.*,192.168.*,172.16.* …`   | digrc-api-service | Internal network IP ranges                                                                                                                                                     |
| `SECURITY_URL_BLACKLIST`                | `''`                          | digrc-api-service | Blocked URLs                                                                                                                                                                   |
| `SECURITY_URL_INTERNAL_RANGES`          | `''`                          | digrc-api-service | Internal URL ranges                                                                                                                                                            |
| `SECURITY_ALLOWED_ORIGINS`              | `*`                           | digrc-api-service | Allowed CORS origins                                                                                                                                                           |
| `SECURITY_ALLOWED_HTTP_METHODS`         | `GET,POST`                    | digrc-api-service | Allowed HTTP methods                                                                                                                                                           |



---

## DiGRC AI Core

All the configs for a `digrc-ai-core`

| Key                | Default / Example                                                                                         | Section       | Short Description                   |
|--------------------|-----------------------------------------------------------------------------------------------------------|---------------| ----------------------------------- |
| `PORT`             | `0.0.0.0:9550`                                                                                            | digrc-ai-core | Service listening port              |
| `MONGO_DB_URI`     | `mongodb://mongo:27017/?readPreference=primary&appname=MongoDB%20Compass&directConnection=true&ssl=false` | digrc-ai-core | MongoDB connection URI              |
| `MONGO_DB_NAME`    | `pai`                                                                                                     | digrc-ai-core | Database name                       |
| `REDIS_URI`        | `redis:6379`                                                                                              | digrc-ai-core | Redis connection URI                |
| `NATS_ADDRESS`     | `nats://nats:4222`                                                                                        | digrc-ai-core | NATS messaging server address       |
| `NATS_PRIVATE_KEY` | `''`                                                                                                      | digrc-ai-core | Private key for NATS authentication |
| `NATS_PUBLIC_KEY`  | `''`                                                                                                      | digrc-ai-core | Public key for NATS authentication  |
| `IPC_AUTH`         | `''`                                                                                                      | digrc-ai-core | Inter-process communication token   |
| `GEMINI_API_KEY`   | `''`                                                                                                      | digrc-ai-core | API key for Gemini service          |
| `MINIO_ACCESS_KEY` | `''`                                                                                                      | digrc-ai-core | MinIO storage access key            |
| `MINIO_SECRET_KEY` | `''`                                                                                                      | digrc-ai-core | MinIO secret key                    |
| `MINIO_URL`        | `''`                                                                                                      | digrc-ai-core | MinIO storage URL                   |
| `MINIO_USE_SSL`    | `true`                                                                                                    | digrc-ai-core | Enable SSL for MinIO                |

---

## assets-management

All the configs for a `assets-management`

| Key          | Default / Example                                                                                           | Section | Short Description             |
|--------------|-------------------------------------------------------------------------------------------------------------| ------- | ----------------------------- |
| `ENV`        | `production`                                                                                                | assets  | Environment mode              |
| `MONGO_URI`  | `mongodb://mongo:27017/?readPreference=primary&appname=MongoDB%20Compass&directConnection=true&ssl=false`   | assets  | MongoDB connection URI        |
| `MONGO_DB`   | `assets`                                                                                                    | assets  | Database name                 |
| `ACCESS_KEY` | `''`                                                                                                        | assets  | Access key for authentication |
| `PORT`       | `9550`                                                                                                      | assets  | Service listening port        |

---

## message-hub

All the configs for a `message-hub`

| Key                | Default / Example                                                                                                     | Section     | Short Description                   |
|--------------------|-----------------------------------------------------------------------------------------------------------------------| ----------- | ----------------------------------- |
| `MONGO_ADDRESS`    | `mongodb://mongo:27017/messagehub?readPreference=primary&appname=MongoDB%20Compass&directConnection=true&ssl=false`   | message_hub | MongoDB connection URI              |
| `MONGODB_NAME`     | `messagehub`                                                                                                          | message_hub | Database name                       |
| `PORT`             | `0.0.0.0:9550`                                                                                                        | message_hub | Service listening port              |
| `REDIS_URI`        | `redis:6379`                                                                                                          | message_hub | Redis connection URI                |
| `NATS_ADDRESS`     | `nats://nats:4222`                                                                                                    | message_hub | NATS messaging server address       |
| `NATS_PRIVATE_KEY` | `''`                                                                                                                  | message_hub | Private key for NATS authentication |
| `NATS_PUBLIC_KEY`  | `''`                                                                                                                  | message_hub | Public key for NATS authentication  |

---

## DiGRC User Panel

All the configs for a `digrc-user-panel`

| Key                    | Default / Example                      | Section          | Short Description                   |
|------------------------|----------------------------------------|------------------| ----------------------------------- |
| `VITE_COOKIE_DOMAIN`   | `.digrc.com`                           | digrc-user-panel | Domain for cookies                  |
| `VITE_BASE_URL`        | `https://app-core-draft.digrc.com`     | digrc-user-panel | Base URL for the core app frontend  |
| `VITE_SOCKET_URL`      | `wss://rt-draft.digrc.com`             | digrc-user-panel | WebSocket URL for real-time updates |
| `VITE_CHAT_URL`        | `https://pai-core-draft.digrc.com`     | digrc-user-panel | URL for chat service frontend       |
| `VITE_ASSET_URL`       | `https://asset-core-draft.digrc.com`   | digrc-user-panel | URL for asset management frontend   |
| `VITE_ADMIN_PANEL_URL` | `https://app-admin-draft.digrc.com`    | digrc-user-panel | URL for admin panel frontend        |
| `VITE_USER_PANEL_URL`  | `https://app-draft.digrc.com`          | digrc-user-panel | URL for user panel frontend         |

---

## DiGRC Admin Panel

All the configs for a `digrc-admin-panel`

| Key                    | Default / Example                          | Section           | Short Description                            |
|------------------------|--------------------------------------------|-------------------|----------------------------------------------|
| `VITE_COOKIE_DOMAIN`   | `.digrc.com`                               | digrc-admin-panel | Domain for cookies                           |
| `VITE_BASE_URL`        | `https://app-core-draft.digrc.com`         | digrc-admin-panel | Base URL for the core app frontend           |
| `VITE_SOCKET_URL`      | `wss://rt-draft.digrc.com`                 | digrc-admin-panel | WebSocket URL for real-time updates          |
| `VITE_CHAT_URL`        | `https://pai-core-draft.digrc.com`         | digrc-admin-panel | URL for chat service frontend                |
| `VITE_AIT_URL`         | `https://app-core-draft.digrc.com`         | digrc-admin-panel | URL for AI tool frontend                     |
| `VITE_ASSET_URL`       | `https://asset-core-draft.digrc.com`       | digrc-admin-panel | URL for asset management frontend            |
| `VITE_ADMIN_PANEL_URL` | `https://app-admin-draft.digrc.com`        | digrc-admin-panel | URL for admin panel frontend                 |
| `VITE_USER_PANEL_URL`  | `https://app-draft.digrc.com`              | digrc-admin-panel | URL for user panel frontend                  |
| `N8N_BASE_URL`         | `http://localhost:5678`                    | digrc-admin-panel | Base URL for N8N workflow automation service |
| `N8N_API_KEY`          | `''`                                       | digrc-admin-panel | API key for N8N authentication               |

---