# GCP Deployment & Customization Guide: Onboarding Agent Architecture

This guide serves as a comprehensive reference manual for understanding, deploying, customizing, and scaling the Google Agent Development Kit (ADK) onboarding coordinator. It describes the database schemas required to persist pauses/resumptions and lists design patterns to build new agents using this framework.

---

## 1. Database Schema & State-Machine Persistence
The agent leverages the ADK `DatabaseSessionService` to durably save the state of each run. When running locally, it defaults to SQLite (`sessions.db`); in production, it connects to Cloud SQL (PostgreSQL).

### Table Schema Overview
The SQLite database contains the following tables:

*   **`sessions`** (The Core State Table): Holds the complete history and variable mappings for active agents.
*   **`events`**: Tracks model execution events, prompt traces, and tool calls.
*   **`app_states`**: Holds global configurations across sessions.
*   **`user_states`**: Holds user-specific persistent variables.
*   **`adk_internal_metadata`**: Stores internal framework version mappings.

```mermaid
erDiagram
    sessions ||--o{ events : "has logs"
    sessions {
        varchar app_name PK
        varchar user_id PK
        varchar id PK
        text state "JSON containing messages, variables, and current_step"
        datetime create_time
        datetime update_time
    }
    events {
        varchar id PK
        varchar app_name PK
        varchar user_id PK
        varchar session_id PK
        varchar invocation_id
        datetime timestamp
        text event_data "JSON event logs"
    }
    app_states {
        varchar app_name PK
        text state
        datetime update_time
    }
    user_states {
        varchar app_name PK
        varchar user_id PK
        text state
        datetime update_time
    }
    adk_internal_metadata {
        varchar key PK
        varchar value
    }
```

### Table Column Details

#### `sessions`
*   **`app_name`** (VARCHAR(128)) `PRIMARY KEY`: Name of the ADK application (e.g., `app`).
*   **`user_id`** (VARCHAR(128)) `PRIMARY KEY`: Identifier for the employee or user (e.g., `employee`).
*   **`id`** (VARCHAR(128)) `PRIMARY KEY`: The unique Session ID (UUID).
*   **`state`** (TEXT): JSON payload storing variables like `current_step` (e.g. `WELCOME_SENT`), `new_hire_details`, `pending_signals` (e.g. `['document_signed']`), and the full list of chat messages.
*   **`create_time`** (DATETIME): Date and time the session was initialized.
*   **`update_time`** (DATETIME): Date and time the session was last modified.

#### `events`
*   **`id`** (VARCHAR(128)) `PRIMARY KEY`: Unique event ID.
*   **`app_name`** (VARCHAR(128)) `PRIMARY KEY`: Application identifier.
*   **`user_id`** (VARCHAR(128)) `PRIMARY KEY`: User identifier.
*   **`session_id`** (VARCHAR(128)) `PRIMARY KEY`: Target session UUID.
*   **`invocation_id`** (VARCHAR(256)): Tracing ID for model runs.
*   **`timestamp`** (DATETIME): Execution timestamp.
*   **`event_data`** (TEXT): JSON serialization of inputs, outputs, and tool call responses.

---

## 2. Using ADK as a "Golden Path" for New Agent Use Cases
The onboarding coordinator is a skeletal template for building any long-running, multi-step business workflow that requires **dormancy gates** (long pauses for human-in-the-loop approvals or external carrier signals). 

Here are architectural ideas on how you can leverage this framework for other industries and use cases:

### Idea A: The ADK + n8n Long-Running Orchestrator
*   **Concept**: Combine Python's AI/orchestration flexibility (ADK) with n8n's visual node integration ecosystem.
*   **How it Works**:
    1.  Write an ADK tool in `app/tools.py` that triggers an n8n webhook (`requests.post("https://n8n.yourcompany.com/webhook/...", json=payload)`).
    2.  Set the ADK agent's state to a dormant step, e.g. `WAITING_FOR_N8N_PROVISIONING`.
    3.  The n8n workflow executes complex API sequences (updating CRMs, databases, sending Slack approvals).
    4.  Once complete, the n8n workflow fires an HTTP POST back to the ADK resume endpoint, waking the agent.
*   **Why it's valuable**: Keeps Python code lightweight and delegates the visual API connections to n8n.

### Idea B: Customer RMA (Return Merchandise Authorization)
*   **Concept**: An agent that manages the return lifecycle of hardware purchases.
*   **State Machine Steps**:
    *   `START` $\longrightarrow$ Customer requests RMA. Agent generates a shipping label.
    *   `LABEL_SENT` (Dormant Gate) $\longrightarrow$ Wait for carrier scan webhook.
    *   `PACKAGE_RECEIVED` $\longrightarrow$ Wakes up, requests warehouse diagnostics check.
    *   `UNDER_INSPECTION` (Dormant Gate) $\longrightarrow$ Wait for form confirmation from a technician.
    *   `COMPLETED` $\longrightarrow$ Triggers refund or replacement shipment.

### Idea C: Lead Nurturing & Follow-Up Coordinator
*   **Concept**: A sales assistant that schedules follow-ups and keeps context across weeks of silence.
*   **State Machine Steps**:
    *   `START` $\longrightarrow$ Lead fills out form. Agent sends email.
    *   `INTRO_SENT` (Dormant Gate) $\longrightarrow$ Wait for lead reply or a 3-day timeout cron.
    *   `REPLIED` $\longrightarrow$ Wakes up, runs semantic searches to answer questions, and sends a booking link.
    *   `MEETING_BOOKED` (Dormant Gate) $\longrightarrow$ Pauses until calendar webhook fires.
    *   `COMPLETED` $\longrightarrow$ Automatically hands off lead to a human representative.

---

## 3. Reference Guides
*   For the deployment pipeline: [gcp_deployment_checklist.md](file:///c:/Users/77/Downloads/General/n8n_helper/gcp_deployment_checklist.md)
*   For customization, white-labeling, and branding: [customization_guide.md](file:///c:/Users/77/Downloads/General/n8n_helper/customization_guide.md)
