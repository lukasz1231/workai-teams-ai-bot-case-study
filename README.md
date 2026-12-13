# Teams Task & Time Tracking Bot - Architecture Case Study

[![Demo Video](https://img.shields.io/badge/Video_Demo-YouTube-FF0000?style=for-the-badge&logo=youtube)](https://youtu.be/orO73-8EAoI)
![.NET 6](https://img.shields.io/badge/.NET-6.0-512BD4?style=for-the-badge&logo=dotnet)
![Azure](https://img.shields.io/badge/Cloud-Azure_&_Entra_ID-0078D4?style=for-the-badge&logo=microsoftazure)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-316192?style=for-the-badge&logo=postgresql)
![OpenAI](https://img.shields.io/badge/AI-Azure_AI_Foundry_(GPT--4o_mini)-412991?style=for-the-badge)

> **Note:** Proof-of-concept backend system developed during an internship at **Elastic Cloud Solutions Sp. z o.o. (Workai)**. This repository documents the system architecture, security model, and conversational flows. Proprietary source code remains private.

---

## 1. Overview

A backend application integrating **Microsoft Entra ID (Azure AD)**, **Microsoft Graph API**, and **Microsoft Teams** to automate task management and employee time tracking directly within team chat workflows.

### Core Capabilities
* **Directory Synchronization:** Automated user sync from Microsoft Entra ID into PostgreSQL via Azure Functions.
* **Microsoft 365 Integration:** Reading channel messages and synchronizing tasks with **Microsoft Planner** via Graph API.
* **Conversational Time Tracking:** Natural language intent parsing in MS Teams using **GPT-4o mini** and interactive **Adaptive Cards**.
* **Role-Based Reporting:** Work-hour summaries accessible via REST API and Teams chat, restricted by Azure RBAC roles.

---

## 2. System Architecture

```mermaid
flowchart TB
    Entra[Microsoft Entra ID] -->|OAuth 2.0 Client Credentials| Func[Azure Function<br/>CRON & Webhook Sync]
    Func --> DB[(PostgreSQL<br/>Users, Tasks, TimeEntries)]
    
    User([Employee in MS Teams]) <-->|Bot Framework & Adaptive Cards| API[Backend API<br/>.NET 6 + EF Core]
    API <--> DB
    API <-->|Intent & Parameter Extraction| AI[Azure AI Foundry<br/>GPT-4o mini]
    API <-->|Users, Messages & Planner| Graph[Microsoft Graph API]
```

---

## 3. Tech Stack

* **Backend:** .NET 6, C#, Entity Framework Core
* **Database:** PostgreSQL
* **Cloud & Identity:** Microsoft Entra ID (Azure AD), Azure Functions, Role-Based Access Control (RBAC)
* **Integrations:** Microsoft Graph API (Users, Teams Channels, Planner), Microsoft Bot Framework, Adaptive Cards
* **AI:** GPT-4o mini (Azure AI Foundry)
* **Local Development:** DevTunnels for webhook debugging

---

## 4. Key Components & Engineering Decisions

### 1. Identity & Directory Sync (Entra ID + Azure Functions)
* Authenticates against Microsoft Graph using **OAuth 2.0 Client Credentials flow**.
* Runs an **Azure Function** combining scheduled CRON triggers and webhook refreshes to keep the local PostgreSQL user directory synchronized with Entra ID.

### 2. Evolution of the Teams Bot (V1 vs. V2)
* **V1 (Initial Prototype):** Used Microsoft Graph API (`sendMessage`) to post replies in a dedicated `"BOT"` thread. Limited by lack of interactive UI controls and user-context impersonation constraints.
* **V2 (Final Architecture):** Migrated to **Microsoft Bot Framework**, enabling native bot messaging, multi-step conversations, and **Adaptive Cards** for disambiguating user actions (e.g., selecting which task to delete).

### 3. Hybrid Intent Processing (Regex + GPT-4o mini)
* **Fast-Path Smalltalk:** Common greetings and acknowledgments are handled locally via regular expressions to avoid unnecessary LLM latency and token costs.
* **Structured Extraction:** Complex commands (e.g., *"Zaloguj 2h do zadania #123"*) are routed to **GPT-4o mini** in Azure AI Foundry, returning structured JSON payloads with the classified action, task reference, and time duration.

### 4. Security Model (Azure RBAC)
* API endpoints and bot actions are protected using Azure **Role-Based Access Control (RBAC)**:
  * `timeTracker` - logging and stopping work-time entries.
  * `taskDeleter` - removing tasks from the system and Planner.
  * `admin` - full administrative access and cross-team reporting.

---

## 5. Demo & Example Interactions

Watch the working proof-of-concept in action: **[YouTube Demo](https://youtu.be/orO73-8EAoI)**

* `"Rozpoczynam pracę nad zadaniem [task]"` - starts an active time-tracking session in PostgreSQL.
* `"Zaloguj 2h do zadania [task]"` - logs a manual 2-hour entry backdated from the message timestamp.
* `"Usuń"` - triggers an interactive **Adaptive Card** prompting the user to select the target task before deletion.
