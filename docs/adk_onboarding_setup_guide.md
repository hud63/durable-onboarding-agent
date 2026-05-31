# ADK New-Hire Onboarding Setup & GCP Deployment Guide

To run the New Hire Onboarding agent locally with its test UI, and to deploy it to your own Google Cloud Platform (GCP) project, here is exactly what you need to download and how to set it up.

**GitHub Repository URL:** [GoogleCloudPlatform/generative-ai: agents/adk/new-hire-onboarding](https://github.com/GoogleCloudPlatform/generative-ai/tree/main/agents/adk/new-hire-onboarding)

---

## 1. What to Download from GitHub

You only need the contents of the `agents/adk/new-hire-onboarding/` directory from the repository.

### Core Files
* **`app/agent.py`**: Defines the main `hr_onboarding_coordinator` agent, the `it_agent` sub-agent, and their prompts/callbacks.
* **`app/tools.py`**: Contains tool code (`send_welcome_packet`, `provision_software_accounts`, etc.).
* **`app/state_schema.py`**: Enforces the explicit state machine checkpoints (`START` -> `WELCOME_SENT` -> `DOCUMENTS_SIGNED` -> etc.).
* **`app/fast_api_app.py`**: Exposes webhook endpoints and sets up the FastAPI application with `web=True` to serve the playground UI.
* **`app/agent_runtime_app.py`**: Wraps the ADK app for native deployment into GCP's Vertex AI Agent Engine.
* **`pyproject.toml`** (or `requirements.txt`): Manages build dependencies.

---

## 2. How to See the Test UI (Playground)

The ADK framework has a built-in playground UI served directly from the FastAPI application. You do not need to download or write a separate frontend.

### Steps:
1. **Install Dependencies**:
   Navigate to the downloaded folder and install packages (using `pip` or `uv`):
   ```bash
   pip install google-adk fastapi uvicorn aiosqlite
   ```
2. **Start the FastAPI App**:
   Run the local FastAPI server using `uvicorn`:
   ```bash
   uvicorn app.fast_api_app:app --reload
   ```
3. **Open the Playground**:
   * Navigate to `http://localhost:8000/web` (or the specific port printed in the console) to open the interactive ADK playground.
   * Here you can run the agent, step through tool actions, and inspect state transitions.
   * For the API Swagger docs, navigate to `http://localhost:8000/docs`.

---

## 3. How to Deploy to Your Own GCP

To deploy the agent to GCP, it runs on **Vertex AI Agent Engine** (Agent Runtime).

### Steps:
1. **Install the Agents CLI**:
   ```bash
   uv tool install google-agents-cli
   ```
2. **Authenticate with GCP**:
   Ensure you have the Google Cloud SDK (`gcloud`) installed, then log in and set your project:
   ```bash
   gcloud auth login
   gcloud auth application-default login
   gcloud config set project YOUR_GCP_PROJECT_ID
   ```
3. **Configure Database for Production**:
   In `app/fast_api_app.py`, swap out the local SQLite URI for a production PostgreSQL/Cloud SQL connection string using `asyncpg`:
   ```python
   session_service_uri = "postgresql+asyncpg://<USER>:<PASS>@<HOST>/<DB>"
   ```
4. **Deploy**:
   Run the deployment command:
   ```bash
   agents-cli deploy
   ```
   This package-deploys your application, registers the runtime schema in Vertex AI, and provisions the API gateway endpoints in your GCP account.
