# Environment URL and Images

## Overview

This document provides an overview of all environment configurations (Draft, Develop, Staging, and Production) for the DiGRC platform. It includes URLs for frontend applications, backend services, AI Services, and messaging components. Each entry contains clickable links and Docker image identifiers for quick access and deployment reference.


DRAFT ENVIRONMENT (VPN Required)  
---------------------------------  
Admin Panel:        [https://admin-digrc.draft](https://admin-digrc.draft "https://admin-digrc.draft/")  
User Panel:         [https://front-digrc.draft](https://front-digrc.draft "https://front-digrc.draft/")  
Backend API:        [https://admin-digrc.draft/api](https://admin-digrc.draft/api "https://admin-digrc.draft/api")  
WebSocket/Notif:    wss://admin-digrc.draft/io  
Uploaded Assets:    [https://admin-digrc.draft/uploaded-assets](https://admin-digrc.draft/uploaded-assets "https://admin-digrc.draft/uploaded-assets")  
AI/Chat Service:    [https://admin-digrc.draft/chat](https://admin-digrc.draft/chat "https://admin-digrc.draft/chat")

Login Credentials:  
  Email:    hossein@digrc.com  
  Password: Anakin@113071!

DEVELOP ENVIRONMENT (VPN Required)  
-----------------------------------  
Admin Panel:        [https://admin-digrc.develop](https://admin-digrc.develop "https://admin-digrc.develop/")  
User Panel:         [https://front-digrc.develop](https://front-digrc.develop "https://front-digrc.develop/")  
Backend API:        [https://admin-digrc.develop/api](https://admin-digrc.develop/api "https://admin-digrc.develop/api")  
WebSocket/Notif:    wss://admin-digrc.develop/io  
Uploaded Assets:    [https://admin-digrc.develop/uploaded-assets](https://admin-digrc.develop/uploaded-assets "https://admin-digrc.develop/uploaded-assets")  
AI/Chat Service:    [https://admin-digrc.develop/chat](https://admin-digrc.develop/chat "https://admin-digrc.develop/chat")

Login Credentials:  
  Email:    hossein@digrc.com  
  Password: Anakin@113071!

DEMO/STAGING ENVIRONMENT (Public)  
----------------------------------  
Admin Panel:  [https://admin-staging.digrc.com](https://admin-staging.digrc.com "https://admin-staging.digrc.com/")  
User Panel:   [https://staging.digrc.com](https://staging.digrc.com "https://staging.digrc.com/")  
Backend API:  [https://api-service-staging.digrc.com](https://api-service-staging.digrc.com "https://api-service-staging.digrc.com/")

Login Credentials:  
  Email:    shahroz@rezilens.com  
  Password: wm!B&!t5B1T6

VPN SETUP (Required for Draft & Develop)  
=========================================

Windows & Mac Installation:  
---------------------------  
Run the following command in terminal (Mac) or Linux:

NEXUS_USER=vpn-user NEXUS_PASS=VpnClient2026! bash <(curl -u vpn-user:VpnClient2026! -sSL [https://registry-devops.digrc.com/repository/vpn-client/install.sh)](https://registry-devops.digrc.com/repository/vpn-client/install.sh\) "https://registry-devops.digrc.com/repository/vpn-client/install.sh)")

This will:  
- Download and install OpenVPN client  
- Configure VPN connection to access .draft and .develop domains  
- Set up DNS resolution for internal services

Notes:  
------  
- Draft and Develop environments require VPN connection  
- All environments support HTTPS  
- Backend API endpoints handle authentication, data operations, and business logic  
- WebSocket services available at /io path  
- Uploaded assets available at /uploaded-assets path  
- AI/Chat services available at /chat path

---

## Draft Environment

| Title                  | Section  | New URL                                                                            | Docker Image Name       |
| ---------------------- | -------- | ---------------------------------------------------------------------------------- | ----------------------- |
| GRC Panel              | Frontend | [https://draft.digrc.com](https://draft.digrc.com)                                 | digrc-user-panel-draft  |
| Admin Panel            | Frontend | [https://admin-draft.digrc.com](https://admin-draft.digrc.com)                     | digrc-user-admin-draft  |
| Main API Service       | Backend  | [https://api-service-draft.digrc.com](https://api-service-draft.digrc.com)         | digrc-api-service-draft |
| Main AI Service        | Backend  | [https://ai-service-draft.digrc.com](https://ai-service-draft.digrc.com)           | digrc-ai-service-draft  |
| Asset Service          | Backend  | [https://asset-service-draft.digrc.com](https://asset-service-draft.digrc.com)     | digrc-api-asset-draft   |
| AI Message-Hub Service | Backend  | [https://message-service-draft.digrc.com](https://message-service-draft.digrc.com) | digrc-ai-message-draft  |

---

## Develop Environment

| Title                  | Section  | New URL                                                                                | Docker Image Name                               |
|------------------------|----------|----------------------------------------------------------------------------------------|-------------------------------------------------|
| GRC Panel              | Frontend | [https://develop.digrc.com](https://develop.digrc.com)                                 | digrc-user-panel:v*.*.*-alpine3-x86_64-develop  |
| Admin Panel            | Frontend | [https://admin-develop.digrc.com](https://admin-develop.digrc.com)                     | digrc-user-admin:v*.*.*-alpine3-x86_64-develop  |
| Main API Service       | Backend  | [https://api-service-develop.digrc.com](https://api-service-develop.digrc.com)         | digrc-api-service:v*.*.*-alpine3-x86_64-develop |
| Main AI Service        | Backend  | [https://ai-service-develop.digrc.com](https://ai-service-develop.digrc.com)           | digrc-ai-service:v*.*.*-alpine3-x86_64-develop  |
| Asset Service          | Backend  | [https://asset-service-develop.digrc.com](https://asset-service-develop.digrc.com)     | digrc-api-asset:v*.*.*-alpine3-x86_64-develop   |
| AI Message-Hub Service | Backend  | [https://message-service-develop.digrc.com](https://message-service-develop.digrc.com) | digrc-ai-message:v*.*.*-alpine3-x86_64-develop  |
| phpMyAdmin             | Service  | [https://pma-develop.digrc.com](https://pma-develop.digrc.com)                         | -                                               |
| N8N                    | Service  | [https://diflow-develop.digrc.com](https://diflow-develop.digrc.com)                   | -                                               |

---

## Staging Environment

| Title                  | Section  | New URL                                                                                | Docker Image Name                               |
|------------------------|----------|----------------------------------------------------------------------------------------|-------------------------------------------------|
| GRC Panel              | Frontend | [https://staging.digrc.com](https://staging.digrc.com)                                 | digrc-user-panel:v*.*.*-alpine3-x86_64-staging  |
| Admin Panel            | Frontend | [https://admin-staging.digrc.com](https://admin-staging.digrc.com)                     | digrc-user-admin:v*.*.*-alpine3-x86_64-staging  |
| Main API Service       | Backend  | [https://api-service-staging.digrc.com](https://api-service-staging.digrc.com)         | digrc-api-service:v*.*.*-alpine3-x86_64-staging |
| Main AI Service        | Backend  | [https://ai-service-staging.digrc.com](https://ai-service-staging.digrc.com)           | digrc-ai-service:v*.*.*-alpine3-x86_64-staging  |
| Asset Service          | Backend  | [https://asset-service-staging.digrc.com](https://asset-service-staging.digrc.com)     | digrc-api-asset:v*.*.*-alpine3-x86_64-staging   |
| AI Message-Hub Service | Backend  | [https://message-service-staging.digrc.com](https://message-service-staging.digrc.com) | digrc-ai-message:v*.*.*-alpine3-x86_64-staging  |
| phpMyAdmin             | Service  | [https://pma-staging.digrc.com](https://pma-staging.digrc.com)                         | -                                               |
| N8N                    | Service  | [https://diflow-staging.digrc.com](https://diflow-staging.digrc.com)                   | -                                               |

---

## Production Environment

| Title                  | Section  | New URL                                                                  | Docker Image Name                              |
|------------------------|----------|--------------------------------------------------------------------------|------------------------------------------------|
| GRC Panel              | Frontend | [https://app.digrc.com](https://app.digrc.com)                           | digrc-user-panel:v*.*.*-alpine3-x86_64-main    |
| Admin Panel            | Frontend | [https://admin.digrc.com](https://admin.digrc.com)                       | digrc-user-admin:v*.*.*-alpine3-x86_64-main    |
| Main API Service       | Backend  | [https://api-service.digrc.com](https://api-service.digrc.com)           | digrc-api-service:v*.*.*-alpine3-x86_64-main   |
| Main AI Service        | Backend  | [https://ai-service.digrc.com](https://ai-service.digrc.com)             | digrc-ai-service:v*.*.*-alpine3-x86_64-main    |
| Asset Service          | Backend  | [https://asset-service.digrc.com](https://asset-service.digrc.com)       | digrc-api-asset:v*.*.*-alpine3-x86_64-main     |
| AI Message-Hub Service | Backend  | [https://message-service.digrc.com](https://message-service.digrc.com)   | digrc-ai-message:v*.*.*-alpine3-x86_64-main    |
| phpMyAdmin             | Service  | [https://pma.digrc.com](https://pma.digrc.com)                           | -                                              |
| N8N                    | Service  | [https://diflow.digrc.com](https://diflow.digrc.com)                     | -                                              |
