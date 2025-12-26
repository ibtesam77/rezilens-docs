# Repositories Diagram and Lists

This document contains ready-to-copy **Markdown** with **Mermaid** diagrams that describe the platform repositories. All diagram boxes use a unified blue theme (`#d0e6fa`) for visual consistency.

---

## Frontend Modules, Diagram and Repositories

**Short description:** The frontend is centered on a single **Core-Panel** that links to four major functional areas — **Governance**, **Risk**, **Compliance**, and **Operations**. Each area groups related UI modules and micro-frontend repos.

Primary Owner: Amir
Secondary Owner: Javad

### Diagram

```mermaid
flowchart TD
  %% Unified blue theme for all nodes
  classDef box fill:#d0e6fa,stroke:#333,stroke-width:2px;

  Core_Panel["Core-Panel"]
  class Core_Panel box

  subgraph Governance["Governance"]
    Governance_Policy_Document_Module["Governance-Policy-Document-Module"]
    Governance_Company_Structure_Module["Governance-Company-Structure-Module"]
    Governance_Assets_Management_Module["Governance-Assets-Management-Module"]
    Governance_Company_Profile_Module["Governance-Company-Profile-Module"]
    Governance_Strategy_Planning_Module["Governance-Strategy-Planning-Module"]
    Governance_Training_Learning_Module["Governance-Training-Learning-Module"]
    Frameworks_Module["Frameworks-Module"]
  end
  class Governance_Policy_Document_Module,Governance_Company_Structure_Module,Governance_Assets_Management_Module,Governance_Company_Profile_Module,Governance_Strategy_Planning_Module,Governance_Training_Learning_Module,Frameworks_Module box

  subgraph Risk["Risk"]
    Risk_Register_Module["Risk-Register-Module"]
    Risk_Analysis_Module["Risk-Analysis-Module"]
    Risk_Monitoring_Module["Risk-Monitoring-Module"]
    Risk_Profile_Module["Risk-Profile-Module"]
    Risk_Treatment_Module["Risk-Treatment-Module"]
    Risk_Governance_Module["Risk-Governance-Module"]
  end
  class Risk_Register_Module,Risk_Analysis_Module,Risk_Monitoring_Module,Risk_Profile_Module,Risk_Treatment_Module,Risk_Governance_Module box

  subgraph Compliance["Compliance"]
    Compliance_Center_Module["Compliance-Center-Module"]
    Audit_Center_Module["Audit-Center-Module"]
    Assessment_Module["Assessment-Module"]
    Audit_Smart_Module["Audit-Smart-Module"]
    Compliance_Smart_Module["Compliance-Smart-Module"]
  end
  class Compliance_Center_Module,Audit_Center_Module,Assessment_Module,Audit_Smart_Module,Compliance_Smart_Module box

  subgraph Operations["Operations"]
    Task_Module["Task-Module"]
    Issue_Module["Issue-Module"]
    Report_BI_Module["Report-BI-Module"]
    Home_Module["Home-Module"]
    Configuration_Module["Configuration-Module"]
  end
  class Task_Module,Issue_Module,Report_BI_Module,Home_Module,Configuration_Module box

  Core_Panel --> Governance
  Core_Panel --> Risk
  Core_Panel --> Compliance
  Core_Panel --> Operations
```

### Repositories

| Module Category             | Module Name         | Path                                                 | New Repo Name                           | Repository URL                                                                                  |
| --------------------------- | ------------------- | ---------------------------------------------------- |-----------------------------------------| ----------------------------------------------------------------------------------------------- |
| **Core Modules**            | Assessment          | src/modules/app/assessment                           | digrc-user-assessment                   | [Assessment Module](https://github.com/DigitalGRC/Assessment-Module)                            |
|                             | Frameworks          | src/modules/app/frameworks                           | digrc-user-frameworks                   | [Frameworks Module](https://github.com/DigitalGRC/Frameworks-Module)                            |
|                             | Home                | src/modules/app/home                                 | digrc-user-home                         | [Home Module](https://github.com/DigitalGRC/Home-Module)                                        |
|                             | Task Management     | src/modules/app/task                                 | digrc-user-task                         | [Task Module](https://github.com/DigitalGRC/Task-Module)                                        |
|                             | Issue Tracking      | src/modules/app/issue                                | digrc-user-issue                        | [Issue Module](https://github.com/DigitalGRC/Issue-Module)                                      |
|                             | Report & BI         | src/modules/app/report-bi                            | digrc-user-report                       | [Report-BI Module](https://github.com/DigitalGRC/Report-Bi-Module)                              |
|                             | Configuration       | src/modules/app/configuration                        | digrc-user-configuration                | [Configuration Module](https://github.com/DigitalGRC/Configuration-Module)                      |
| **Governance Modules**      | Company Profile     | src/modules/app/governance/modules/company-profile   | digrc-user-governance-company-profile   | [Company Profile Module](https://github.com/DigitalGRC/Governance-Company-Profile-Module)       |
|                             | Company Structure   | src/modules/app/governance/modules/company-structure | digrc-user-governance-company-structure | [Company Structure Module](https://github.com/DigitalGRC/Governance-Company-Structure-Module)   |
|                             | Strategy Planning   | src/modules/app/governance/modules/strategy-planning | digrc-user-governance-strategy-planning | [Strategy Planning Module](https://github.com/DigitalGRC/Governance-Strategy-Planning-Module)   |
|                             | Policy & Documents  | src/modules/app/governance/modules/policy-document   | digrc-user-governance-policy-document   | [Policy & Documents Module](https://github.com/DigitalGRC/Governance-Policy-Document-Module)    |
|                             | Assets Management   | src/modules/app/governance/modules/assets-management | digrc-user-governance-assets-management | [Assets Management Module](https://github.com/DigitalGRC/Governance-Assets-Management-Module)   |
|                             | Training & Learning | src/modules/app/governance/modules/training-learning | digrc-user-governance-training-learning | [Training & Learning Module](https://github.com/DigitalGRC/Governance-Training-Learning-Module) |
| **Risk Management Modules** | Risk Governance     | src/modules/app/risk/modules/governance              | digrc-user-risk-governance              | [Risk Governance Module](https://github.com/DigitalGRC/Risk-Governance-Module)                  |
|                             | Risk Register       | src/modules/app/risk/modules/register                | digrc-user-risk-register                | [Risk Register Module](https://github.com/DigitalGRC/Risk-Register-Module)                      |
|                             | Risk Analysis       | src/modules/app/risk/modules/analysis                | digrc-user-risk-analysis                | [Risk Analysis Module](https://github.com/DigitalGRC/Risk-Analysis-Module)                      |
|                             | Risk Treatment      | src/modules/app/risk/modules/treatment               | digrc-user-risk-treatment               | [Risk Treatment Module](https://github.com/DigitalGRC/Risk-Treatment-Module)                    |
|                             | Risk Monitoring     | src/modules/app/risk/modules/risk-monitoring         | digrc-user-risk-monitoring              | [Risk Monitoring Module](https://github.com/DigitalGRC/Risk-Monitoring-Module)                  |
|                             | Risk Profile        | src/modules/app/risk/modules/profile                 | digrc-user-risk-profile                 | [Risk Profile Module](https://github.com/DigitalGRC/Risk-Profile-Module)                        |
| **Audit Modules**           | Audit Center        | src/modules/app/audit/modules/audit-center           | digrc-user-audit-center                 | [Audit Center Module](https://github.com/DigitalGRC/Audit-Center-Module)                        |
|                             | Smart Audit         | src/modules/app/audit/modules/smart-audit            | digrc-user-audit-smart                  | [Smart Audit Module](https://github.com/DigitalGRC/Audit-Smart-Module)                          |
| **Compliance Modules**      | Compliance Center   | src/modules/app/compliance/modules/compliance-center | digrc-user-compliance-center            | [Compliance Center Module](https://github.com/DigitalGRC/Compliance-Center-Module)              |
|                             | Smart Compliance    | src/modules/app/compliance/modules/smart-compliance  | digrc-user-compliance-smart             | [Smart Compliance Module](https://github.com/DigitalGRC/Compliance-Smart-Module)                |

---

## Backend Modules, Diagram and Repositories

**Short description:** The backend contains modular services for core ops, AI processing, service orchestration, integration flows (N8N), real-time messaging, asset management, and a message broker (NATS).

### Diagram

```mermaid
flowchart TD
  classDef box fill:#d0e6fa,stroke:#333,stroke-width:2px;

  Core["Backend Modules"]
  class Core box

  Sub1["Core<br>Operational core modules"]
  Sub2["AI-Core<br>AI processing modules"]
  Sub3["Service<br>Service layer modules"]
  Sub4["DiFlow<br>Data integration flows (N8N)"]
  Sub5["Message-Hub<br>WebSocket messaging service"]
  Sub6["Asset-Management<br>Asset tracking modules"]
  Sub7["Message Broker<br>powered by NATS.io"]

  class Sub1,Sub2,Sub3,Sub4,Sub5,Sub6,Sub7 box

  Core --> Sub1
  Core --> Sub2
  Core --> Sub3
  Sub3 --> Sub4
  Sub3 --> Sub5
  Sub3 --> Sub6
  Sub3 --> Sub7
```

---

## Core Modules, Diagram and Repositories
Primary Owner: Hussain
Secondary Owner: Amir

**Short description:** The Laminas/Mezzio framework provides the foundation. The `Nexus` area groups GRC modules, operational/reporting modules, and ESG/TPRM modules — forming the backbone of multi-domain features.

### Diagram

```mermaid
flowchart TD
  classDef box fill:#d0e6fa,stroke:#333,stroke-width:2px;

  subgraph LaminasMezzioBox1["Laminas/Mezzio"]
    Core_Mod["Core"]
    User["User"]
    Nexus["Nexus"]
    Media["Media"]
    Notification["Notification"]
    Logger["Logger"]
  end
  class Core_Mod,User,Nexus,Media,Notification,Logger box

  subgraph NexusBox1["GRC Modules"]
    Compliance["Compliance"]
    Improvement["Improvement"]
    Governance["Governance"]
    Audit["Audit"]
    Risk["Risk"]
    Maturity["Maturity"]
  end
  class Compliance,Improvement,Governance,Audit,Risk,Maturity box

  subgraph NexusBox2["Operational & Reports"]
    Task["Task"]
    Issue["Issue"]
    Ai["AI"]
    Automation["Automation"]
    Report["Report"]
    Partner["Partner"]
  end
  class Task,Issue,Ai,Automation,Report,Partner box

  subgraph NexusBox3["ESG & TPRM"]
    Esg["ESG"]
    Tprm["TPRM"]
  end
  class Esg,Tprm box

  Nexus --> Compliance
  Nexus --> Task
  Nexus --> Esg
```

### Repositories
| Module Category           | Module Name  | Path                | New Repo Name              | Repository URL |
| ------------------------- | ------------ |---------------------|----------------------------| -------------- |
| **Laminas/Mezzio Core**   | Core         | module/Core         | core (Open Source)         | TBD            |
|                           | User         | module/User         | user (Open Source)         | TBD            |
|                           | Media        | module/Media        | media (Open Source)        | TBD            |
|                           | Notification | module/Notification | notification (Open Source) | TBD            |
|                           | Logger       | module/Lgger        | logger (Open Source)       | TBD            |
|                           | Nexus        | module/Nexus        | digrc-api-nexus            | TBD            |
| **GRC Modules**           | Compliance   | module/Compliance   | digrc-api-compliance       | TBD            |
|                           | Improvement  | module/Improvement  | digrc-api-improvement      | TBD            |
|                           | Governance   | module/Governance   | digrc-api-governance       | TBD            |
|                           | Audit        | module/Audit        | digrc-api-audit            | TBD            |
|                           | Risk         | module/Risk         | digrc-api-risk             | TBD            |
|                           | Maturity     | module/Maturity     | digrc-api-maturity         | TBD            |
| **Operational & Reports** | Task         | module/Task         | digrc-api-task             | TBD            |
|                           | Issue        | module/Issue        | digrc-api-issue            | TBD            |
|                           | AI           | module/Ai           | digrc-api-aI               | TBD            |
|                           | Automation   | module/Automation   | digrc-api-automation       | TBD            |
|                           | Report       | module/Report       | digrc-api-report           | TBD            |
|                           | Partner      | module/Partner      | digrc-api-partner          | TBD            |
| **ESG & TPRM**            | ESG          | module/Esg          | digrc-api-esg              | TBD            |
|                           | TPRM         | module/Tprm         | digrc-api-tprm             | TBD            |

---

## AI Modules, Diagram and Repositories
Primary Owner: Mehdi
Secondary Owner: Amir

**Short description:** The AI layer supports large language models, chat-based interaction, chunking/vector storage for retrieval, and integrates with the message hub for communication.

### Diagram

```mermaid
flowchart TD
  classDef box fill:#d0e6fa,stroke:#333,stroke-width:2px;

  subgraph AI_CORE["AI CORE"]
    LLM_Core["LLM Core"]
    ChatBot["ChatBot"]
    Chunk_Vector["Chunk & Vector Data"]
    MsgHub["Message Hub"]
  end

  class LLM_Core,ChatBot,Chunk_Vector,MsgHub box

    AI_CORE --> LLM_Core
    AI_CORE --> ChatBot
    AI_CORE --> Chunk_Vector
    AI_CORE --> MsgHub
```

### Repositories

---

## TPRM Modules, Diagram and Repositories

**Short description:** The TPRM platform sits at the center of third-party risk management, integrating core modules (Issue, Risk, Assessment), their corresponding frontend modules, AI components, and workflow automation via DIFLOW.

## Diagram

```mermaid
flowchart TD
    %% Central TPRM in green
    TPRM["TPRM Platform"]
    style TPRM fill:#a3d9a5,stroke:#333,stroke-width:2px

    %% Core modules in blue
    CoreIssue["Core Issue Module"]
    CoreRisk["Core Risk Module"]
    CoreAssessment["Core Assessment Module"]
    style CoreIssue fill:#7fbfff,stroke:#333,stroke-width:2px
    style CoreRisk fill:#7fbfff,stroke:#333,stroke-width:2px
    style CoreAssessment fill:#7fbfff,stroke:#333,stroke-width:2px

    %% Frontend modules in purple
    FrontIssue["Frontend Issue Module"]
    FrontRisk["Frontend Risk Module"]
    FrontAssessment["Frontend Assessment Module"]
    style FrontIssue fill:#d1b3ff,stroke:#333,stroke-width:2px
    style FrontRisk fill:#d1b3ff,stroke:#333,stroke-width:2px
    style FrontAssessment fill:#d1b3ff,stroke:#333,stroke-width:2px

    %% AI modules in red above
    LLM["LLM Core"]
    ChatBot["ChatBot"]
    style LLM fill:#ff9999,stroke:#333,stroke-width:2px
    style ChatBot fill:#ff9999,stroke:#333,stroke-width:2px

    %% DIFLOW in yellow above
    DIFLOW["DIFLOW"]
    style DIFLOW fill:#fff176,stroke:#333,stroke-width:2px

    %% Layout connections
    %% Core modules under TPRM
    TPRM --> CoreIssue
    TPRM --> CoreRisk
    TPRM --> CoreAssessment
    TPRM --> DIFLOW

    %% Frontend under core modules
    CoreIssue --> FrontIssue
    CoreRisk --> FrontRisk
    CoreAssessment --> FrontAssessment

    %% AI modules connected to DIFLOW
    DIFLOW --> LLM
    DIFLOW --> ChatBot

    %% AI modules connected to core modules
    DIFLOW --> CoreIssue
    DIFLOW --> CoreRisk
    DIFLOW --> CoreAssessment
```

### Repositories

---

## Summary

* **Frontend:** Core-Panel → Governance, Risk, Compliance, Operations (user-facing modules).
* **Backend:** Core services for AI, integration flows, messaging, asset management, and service orchestration.
* ***Core:*** Laminas/Mezzio foundation with Nexus organizing GRC, Operational & Reports, and ESG/TPRM domains.
* ***AI Core:*** Dedicated modules for LLM core, chatbot, vector storage, and messaging hub integration.
* ***TPRM:*** Centralized third-party risk management platform integrating frontend, backend, AI modules, Issue, Risk, Assessment, and DIFLOW orchestration.

