# GCP Deployment Checklist: ADK Onboarding Agent

This checklist guides you through deploying the ADK New Hire Onboarding agent to **Vertex AI Agent Engine** (Agent Runtime) using your own Google Cloud Platform (GCP) account.

---

## Phase 1: Local Prerequisites & Tooling
- [ ] **Python Installation**: Ensure Python `3.11` or `3.12` is installed on your local machine.
- [ ] **Google Cloud CLI (gcloud)**: Download and install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/install).
- [ ] **Install Agents CLI**: Open your terminal (PowerShell, Command Prompt, or Bash) and install the CLI globally:
  ```bash
  uv tool install google-agents-cli
  ```
  *(If you do not use `uv`, you can install it via pip: `pip install google-agents-cli`)*

---

## Phase 2: GCP Project & Billing Setup
- [ ] **Create GCP Project**: Create a new project in the [Google Cloud Console](https://console.cloud.google.com/).
- [ ] **Link Billing Account**: Go to the [Billing Console](https://console.cloud.google.com/billing) and link an active billing account to your project. This is mandatory for Vertex AI API usage.
- [ ] **Enable Required APIs**: Run the following commands to enable the required service APIs for Vertex AI and Cloud Logging:
  ```bash
  gcloud services enable aiplatform.googleapis.com logging.googleapis.com
  ```

---

## Phase 3: CLI Authentication
Configure your local environment to interact with your GCP project:
- [ ] **Authenticate User Session**:
  ```bash
  gcloud auth login
  ```
- [ ] **Authenticate Application Default Credentials (ADC)**:
  ```bash
  gcloud auth application-default login
  ```
- [ ] **Set Default Project ID**:
  ```bash
  gcloud config set project YOUR_GCP_PROJECT_ID
  ```
- [ ] **Set ADC Quota Project**:
  ```bash
  gcloud auth application-default set-quota-project YOUR_GCP_PROJECT_ID
  ```

---

## Phase 4: Production Database Configuration (Cloud SQL PostgreSQL)
To scale this agent for production and preserve session states across container restarts and week-long delays, we swap out SQLite for a managed PostgreSQL instance.

- [ ] **Step 4.1: Enable the Cloud SQL Admin API**
  Enable the API required to provision and manage databases:
  ```bash
  gcloud services enable sqladmin.googleapis.com
  ```

- [ ] **Step 4.2: Provision a Cloud SQL PostgreSQL Instance**
  1. Open the [Cloud SQL Instances page](https://console.cloud.google.com/sql/instances) in the GCP Console.
  2. Click **Create Instance** and select **PostgreSQL**.
  3. Set the following configurations:
     - **Instance ID**: `onboarding-sessions-db`
     - **Password**: Generate or enter a secure password for the default `postgres` user. Store it securely.
     - **Database Version**: Select `PostgreSQL 15` (or `16`).
     - **Cloud SQL Edition**: Choose **Enterprise** (standard/cost-efficient, ideal for staging/onboarding) and select **Sandbox** presets (1 vCPU, 0.614 GB RAM or 3.75 GB RAM) to minimize idle billing.
     - **Connections**:
       - *Recommended (Secure)*: Enable **Private IP** and select your default VPC network. (Requires setting up Private Service Access if not already done).
       - *Simplest (Public)*: Enable **Public IP**. We will secure this by requiring connections to go through the **Cloud SQL Auth Proxy** or using **IAM Database Authentication**, meaning no IP whitelist is needed.
  4. Click **Create Instance** (provisioning takes 5–10 minutes).

- [ ] **Step 4.3: Create Database & Dedicated DB User**
  1. Once the instance status is green, go to the **Databases** tab on the left.
  2. Click **Create Database**. Name it `onboarding_sessions` and click **Create**.
  3. Go to the **Users** tab on the left.
  4. Click **Add User Account**. Choose **Built-in authentication**, set the username to `onboarding_user`, and enter a strong password. Click **Add**.

- [ ] **Step 4.4: Configure IAM Permissions for Agent Access**
  The agent deployed on Gemini Agent Runtime runs under a default or dedicated Google Cloud Service Account (e.g. `onboarding-agent-sa@YOUR_PROJECT_ID.iam.gserviceaccount.com`).
  1. Go to [IAM & Admin](https://console.cloud.google.com/iam-admin/iam).
  2. Click **Grant Access** (or edit the existing service account entry).
  3. In **New principals**, enter your agent's Service Account email.
  4. In **Role**, search for and select **Cloud SQL Client** (`roles/cloudsql.client`).
  5. Click **Save**.

- [ ] **Step 4.5: Update Database Connection Logic in fast_api_app.py**
  Modify [fast_api_app.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/fast_api_app.py) to read credentials dynamically from environment variables. Replace the static `session_service_uri` block (around lines 52-54):
  ```python
  # Old code:
  # session_service_uri = "sqlite+aiosqlite:///sessions.db"

  # New production-ready dynamic configuration:
  db_user = os.environ.get("DB_USER")
  db_pass = os.environ.get("DB_PASS")
  db_host = os.environ.get("DB_HOST", "localhost")
  db_port = os.environ.get("DB_PORT", "5432")
  db_name = os.environ.get("DB_NAME", "onboarding_sessions")

  if db_user and db_pass:
      # Production PostgreSQL connection string (asyncpg driver required)
      session_service_uri = f"postgresql+asyncpg://{db_user}:{db_pass}@{db_host}:{db_port}/{db_name}"
  else:
      # Local SQLite fallback
      session_service_uri = "sqlite+aiosqlite:///sessions.db"
  ```

- [ ] **Step 4.6: Secure Database Credentials with Secret Manager (Recommended)**
  Instead of defining database passwords in plaintext env variables, store them in Google Cloud Secret Manager.
  1. Enable the Secret Manager API:
     ```bash
     gcloud services enable secretmanager.googleapis.com
     ```
  2. Create a secret named `db_password`:
     ```bash
     echo -n "YOUR_DB_USER_PASSWORD" | gcloud secrets create db_password --data-file=-
     ```
  3. Grant the agent's Service Account access to read the secret:
     ```bash
     gcloud secrets add-iam-policy-binding db_password \
       --member="serviceAccount:onboarding-agent-sa@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
       --role="roles/secretmanager.secretAccessor"
     ```
  4. In your code, load the password at runtime from Secret Manager if running in production.

---

## Phase 5: Cloud Infrastructure & Agent Deployment
Use the Google Agents CLI (`agents-cli`) to provision logging systems and compile and deploy your code.

- [ ] **Step 5.1: Initialize & Provision Observability Infrastructure**
  Run `agents-cli infra single-project` from the root of your `adk_agent` directory. This command automatically:
  - Generates Terraform configurations under `infra/` to provision your resources.
  - Provisions a Google Cloud Storage (GCS) telemetry bucket for audit logs.
  - Creates a Google BigQuery dataset for advanced agent metric analytics.
  - Creates a dedicated IAM Service Account with narrow permissions (Vertex AI, Cloud Logging, and Storage access).
  ```bash
  agents-cli infra single-project
  ```
  *Note down the Service Account email output by this command (e.g., `onboarding-agent-sa@...`).*

- [ ] **Step 5.2: Configure Telemetry Environment Variables**
  The command creates a GCS bucket for logs. Ensure your deployment configuration sets `LOGS_BUCKET_NAME` to the name of the created bucket so that the agent runtime uses the `GcsArtifactService`.

- [ ] **Step 5.3: Run the Agent Engine Deployment**
  With credentials set and infrastructure provisioned, trigger the build and deploy pipeline:
  ```bash
  agents-cli deploy
  ```
  During deployment, the CLI:
  1. Gathers files from `app/` and dependencies in `pyproject.toml`.
  2. Compiles your React frontend (if any changes were built to static assets) and packages the app.
  3. Submits a build job to Cloud Build, which containerizes the app and pushes it to Artifact Registry.
  4. Deploys the service to **Vertex AI Agent Engine (Agent Runtime)**.
  5. Registers the orchestration schema in Vertex AI.
  6. Outputs the **API Gateway / Agent Endpoint URL** (e.g., `https://agent-gateway-xyz.run.app`).

---

## Phase 6: Webhooks & External Integration
To wake up your agent programmatically when new hires complete tasks (e.g., signing a contract), you must connect your third-party systems to the FastAPI webhook endpoints.

- [ ] **Step 6.1: Document Signing Webhook Setup (e.g., DocuSign / HelloSign)**
  1. Log into your DocuSign Developer Console.
  2. Go to **Connect** (DocuSign's webhook system).
  3. Click **Add Configuration** -> **Custom**.
  4. Set the **URL to Publish** to:
     `https://YOUR_DEPLOYED_GATEWAY_URL/webhooks/document_signed`
  5. Under **Trigger Events**, select **Envelope Signed/Completed**.
  6. Save and activate the webhook.

- [ ] **Step 6.2: Laptop Delivery Webhook Setup (e.g., FedEx / UPS Developer Portal)**
  1. Access your carrier's webhook configuration console.
  2. Add a new tracking webhook configuration.
  3. Set the endpoint URL to:
     `https://YOUR_DEPLOYED_GATEWAY_URL/webhooks/hardware_delivered`
  4. Select **Status Update: Delivered** as the event trigger.

- [ ] **Step 6.3: Testing Webhooks Locally via Cloud SQL Auth Proxy**
  To test your webhook endpoints on your local machine before pushing code live, route local traffic to the cloud SQL database.
  1. Download the [Cloud SQL Auth Proxy](https://cloud.google.com/sql/docs/postgres/sql-proxy#install) for your OS.
  2. Run the proxy in a background terminal to map port `5432` to your Cloud SQL instance:
     ```powershell
     ./cloud-sql-proxy YOUR_PROJECT_ID:YOUR_REGION:onboarding-sessions-db
     ```
  3. Start your local FastAPI server in another terminal:
     ```bash
     $env:DB_USER="onboarding_user"
     $env:DB_PASS="YOUR_DB_PASSWORD"
     $env:DB_HOST="127.0.0.1"
     $env:DB_PORT="5432"
     $env:DB_NAME="onboarding_sessions"
     uvicorn app.fast_api_app:app --reload
     ```
  4. Use a tool like **ngrok** to expose port 8000 to the internet:
     ```bash
     ngrok http 8000
     ```
  5. Trigger test payload webhooks from DocuSign or carrier tools pointing to your ngrok URL (`https://YOUR_SUBDOMAIN.ngrok-free.app/webhooks/document_signed`) and watch the local server log transition state.

---

## Phase 7: Post-Deployment Verification & Observability
- [ ] **Step 7.1: Verify the Live Agent Endpoint**
  Test basic system health by querying the API gateway's OpenAPI docs:
  - Visit: `https://YOUR_DEPLOYED_GATEWAY_URL/docs`
  - Ensure the endpoints `/webhooks/document_signed`, `/webhooks/hardware_delivered`, and `/live-onboarding/cases` are visible and active.

- [ ] **Step 7.2: Monitor Ambient Logs in Cloud Logging**
  1. Open the [GCP Cloud Logging Console](https://console.cloud.google.com/logs/query).
  2. Filter logs for your deployed agent container:
     ```query
     resource.type="cloud_run_revision"
     resource.labels.service_name="onboarding-agent"
     ```
  3. Verify that webhook invocations log the structured JSON payload:
     `{"event": "runner_event", "session_id": "...", "severity": "INFO"}`

- [ ] **Step 7.3: Track Pauses & Latencies in Cloud Trace**
  1. Open the [GCP Cloud Trace Console](https://console.cloud.google.com/traces/list).
  2. Analyze the timeline traces. Ensure you see spans for:
     - `setup_telemetry`
     - `runner.run_async`
     - Tool executions like `send_welcome_packet` or `provision_software_accounts`
  3. Observe latency metrics to ensure the system is cold-starting and resuming efficiently.
