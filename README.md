# 👔 Durable Onboarding Agent

**A long-running AI agent that coordinates multi-day new-hire onboarding — and survives the days-long waits in between.** Built on the Google Agent Development Kit (ADK) with Gemini, it pauses on external events (a signature, a laptop delivery) and resumes from the exact step it left off, without re-prompting or replaying chat history.

---

## The problem this solves

An HR team of 6 supporting 300+ employees across three brands spent half their day context-switching between payroll, benefits, onboarding, and PTO portals. The deeper problem wasn't the lookups — it was that **every multi-day case** (an onboarding waiting on a signed packet, a benefits change paused inside an enrollment window) needed a human to *remember it existed* and chase it down when the external piece finally moved.

This project is the architecture that fixes that: each onboarding holds a **structured state record** rather than a transcript. When a signature or delivery confirmation comes back days — sometimes weeks — later, the agent resumes on its own. In the engagement this pattern came from, completion on paused, multi-day cases went from **~60% to near 100%**, and routine time-to-answer dropped from 12 minutes to under 90 seconds.

---

## What it does

- Guides a new hire through a strict, ordered onboarding state machine — no skipped checkpoints.
- **Sleeps durably** during "idle time" (waiting on signatures or hardware delivery) instead of holding a thread or polling.
- **Resumes via webhook callbacks** when the external event finally fires.
- **Delegates** specialized work (IT account provisioning) to a subagent rather than stuffing every tool into one prompt.
- Ships with a production-style **React + FastAPI live demo** so the pause/resume behavior is visible outside the raw ADK console.

---

## Architecture: designing for time

Three deliberate shifts move this from a stateless chatbot to a reliable background agent:

| Stateless chatbot pattern | Durable agent pattern (this repo) | Why it matters |
| :--- | :--- | :--- |
| Dumps raw chat history into a vector DB to "remember." | **Durable memory schema** — grounded enums serialized to SQLite / Cloud SQL. | Kills prompt-context pollution, token bloat, and reasoning drift over multi-week waits. |
| Active polling / blocked threads. | **Event-driven dormancy gates** — scale-to-zero wait state resumed by webhooks. | Conserves compute; the agent's paused state persists at rest until an external event wakes it. |
| Monolithic single agent. | **Multi-agent delegation** — HR coordinator hands IT setup to a specialized subagent. | Keeps prompts targeted and preserves the logical reasoning chain. |

```mermaid
stateDiagram-v2
    [*] --> START : Collect new-hire details
    START --> WELCOME_SENT : send_welcome_packet()
    note right of WELCOME_SENT
        ⏳ IDLE (days) — awaiting signature webhook
        Container scales down; state persisted.
    end note
    WELCOME_SENT --> DOCUMENTS_SIGNED : Webhook resume
    DOCUMENTS_SIGNED --> IT_PROVISIONED : provision_software_accounts()
    note right of IT_PROVISIONED
        ⏳ IDLE (days) — awaiting hardware delivery webhook
        Container scales down; state persisted.
    end note
    IT_PROVISIONED --> HARDWARE_DELIVERED : Webhook resume
    HARDWARE_DELIVERED --> COMPLETED : send_day_one_schedule()
    COMPLETED --> [*] : Onboarding complete
```

---

## Tech stack

| Layer | Tooling |
| :--- | :--- |
| Agent framework | **Google ADK** (`google-adk >= 1.15`) |
| Model | **Gemini Flash-Lite** |
| Serving | **FastAPI** + Uvicorn |
| State | Enum state machine → **SQLite / Cloud SQL** |
| Demo UI | **React + Vite** (served as static assets by FastAPI) |
| Deploy target | **Google Agent Runtime** (Agent Engines) |
| Observability | **OpenTelemetry** → Cloud Trace, Cloud Logging, BigQuery |
| Tooling | `uv`, `ruff`, `ty`, `pytest`, ADK golden evalsets |

---

## Project structure

```
durable-onboarding-agent/
├── app/
│   ├── agent.py              # Root agent: model config, system prompt, subagent delegation
│   ├── tools.py              # Onboarding tools (welcome packet, IT provisioning, hardware, day-one)
│   ├── state_schema.py       # OnboardingStep enum — the durable memory schema
│   ├── resume_handler.py     # Webhook callbacks that transition state (signature, delivery)
│   ├── live_onboarding.py    # Live-demo case state + artifact generation
│   ├── fast_api_app.py       # FastAPI server: agent endpoints + live demo
│   ├── agent_runtime_app.py  # Reasoning Engine wrapper for Agent Runtime deployment
│   ├── app_utils/            # telemetry.py (OTEL), typing.py
│   └── static/live-onboarding/   # Built React cockpit UI
├── tests/eval/               # ADK golden evalsets (state transitions, idle-time delays)
├── pyproject.toml
└── docs/                     # Deployment, customization, and tutorial guides
```

---

## Key engineering decisions

- **Enum state machine over chat-history memory.** The agent's "where am I" is a typed enum, not a JSON blob — so a case can sit dormant for weeks and resume without hallucinating its place.
- **Idle-time dormancy gates.** At `WELCOME_SENT` and `IT_PROVISIONED` the agent does nothing and consumes nothing; a webhook callback is what advances it.
- **Subagent delegation.** IT provisioning is its own agent; control returns to the coordinator when it finishes.
- **Honest demo behavior.** The UI never optimistically advances — clicking "Sign" or "Confirm delivery" waits for the real backend resume turn, proving the long-running pattern rather than faking it.

---

## Run it locally

```bash
# Authenticate to Google Cloud
gcloud auth application-default login
gcloud config set project <your-project-id>

# Install and serve
uv sync
uv run uvicorn app.fast_api_app:app --host 127.0.0.1 --port 8000
# open http://127.0.0.1:8000/live-onboarding/
```

Validate the state-machine transitions with the golden evalsets:

```bash
uv run adk eval ./app tests/eval/evalsets/onboarding_eval.json --config_file_path tests/eval/eval_config.json
```

---

> **Note:** This is a portfolio extract of a production pattern. No credentials are committed — authentication is via Google Cloud Application Default Credentials, injected at runtime.
