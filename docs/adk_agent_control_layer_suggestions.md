# Suggestions for Integrating Control Layer Patterns into the Google ADK Agent

This document evaluates the existing architecture of the **Google ADK Agent** (`adk_agent`) against the principles of a **Production Control Layer** as described in the reference article. It proposes concrete changes to enhance the reliability, safety, and operational visibility of the ADK agent.

---

## 1. Executive Summary
The `adk_agent` currently implements a sequential, state-machine-driven onboarding coordinator utilizing Google ADK (`Agent`, `Runner`, and `App` classes) running on `gemini-3.1-flash-lite`. 

While ADK natively handles session persistency and multi-agent coordination, it lacks a **defensive control boundary** around model invocations. Integrating the 8 control layer components from the reference article will transform the ADK Agent from a prototype into a hardened, production-grade service.

---

## 2. Component Comparison: ADK Agent vs. Control Layer

| Component | Current `adk_agent` Implementation | Suggested Control Layer Upgrade |
| :--- | :--- | :--- |
| **1. Input Guard** | None. User input from API or webhooks is fed directly to the `Runner` without validation. | Intercept incoming inputs at FastAPI and webhook handlers to run regex validation (empty strings, token length limits, and OWASP-based prompt injection patterns). |
| **2. Token Budget** | Implicit. Relies on the default Vertex AI context window limits; subject to silent truncation or token limit crashes. | Create a `TokenBudget` tracker using a tokenizer (e.g., Python `vertexai` token estimation tools or `tiktoken`) to prioritize prompt segments (system prompt > hard constraints > chat history > user input). |
| **3. Prompt Builder** | Static python string formatting in `agent.py` (variables interpolated on initialization or in-turn). | Structure prompting to separate system guidelines from dynamic "hard constraints" and inject retry-specific "mutation hints" when validation fails. |
| **4. Response Validator** | None. Output from Gemini is assumed to be correct and compliant (e.g., matching the step description). | Define Pydantic models for structured agent outcomes. Validate Gemini outputs for key presence, length, and format, automatically stripping markdown fences (e.g., ` ```json `) before parsing. |
| **5. Circuit Breaker** | Basic HTTP retries (`attempts=3` in `Gemini` model config). No cascading failure protections. | Wrap the `runner.run_async` calls in a stateful circuit breaker. If consecutive Vertex API queries fail, reject subsequent API requests immediately to free server thread pools. |
| **6. Retry Engine** | Blind retries of the exact same prompt at the model client layer. | Implement a tenacity-based retry handler that catches validation errors, generates a corrective prompt modification (mutation hint), and resubmits to Gemini. |
| **7. Fallback Router** | None. Unhandled API failures or parsing crashes propagate directly to FastAPI as 500 errors. | Register fallback handlers (e.g., serving cached state, or returning a safe human-override state packet) when the Retry Engine exhausts its attempts. |
| **8. Audit Logger** | Simple logging via Python `logging` and GCP Logging Client stringified payloads. | Set up structured append-only transaction logging (`JSONL`) mapping every invocation, attempt count, validator pass/fail, and latency percentile (P50, P90, P99). |

---

## 3. Proposed Code-Level Modifications

Below are the recommended changes to key files in the [adk_agent](./) directory.

### A. [app/agent.py](./app/agent.py) — Structuring the Control Boundary
Currently, the agents are declared directly using the `Agent` class. We can wrap or intercept the execution flow using a decorator or utility runner that wraps `root_agent` invocations:

```python
# Create schemas for structured validation of agent outputs where downstream logic parses them
from pydantic import BaseModel, Field

class OnboardingStepValidation(BaseModel):
    next_step: str = Field(description="The validated next OnboardingStep")
    action_taken: str = Field(description="Description of the action taken")
    tool_called: bool = Field(default=False)
```

1. **Explicit Constraints Block**: Separate prompt instructions in `instruction` into `SYSTEM_ROLE` and `CONSTRAINTS` headers, making it easier for the validator to verify.
2. **Mutation Hint Placeholder**: Add `{mutation_hint}` dynamically to instructions in both `root_agent` and `it_agent`.

#### Future State Integration Example:
```python
import json
import re
from pydantic import BaseModel, ValidationError
from google.adk.agents.callback_context import CallbackContext

# Define expected structured response schema
class OnboardingStepValidation(BaseModel):
    current_step: str
    action_taken: str
    validated: bool
    requires_human: bool = False

def run_response_validation_loop(callback_context: CallbackContext) -> None:
    """Validator + Retry Engine wrapped inside the agent's turn loop"""
    raw_response = callback_context.last_model_output
    
    # 1. Clean markdown JSON fencing (e.g., ```json ... ```)
    cleaned_response = re.sub(r"```json\s*|```", "", raw_response).strip()
    
    try:
        # 2. Schema check
        validated_data = OnboardingStepValidation.model_validate_json(cleaned_response)
        
        # 3. Route success / update state
        callback_context.state["validation_passed"] = True
        callback_context.state["current_step"] = validated_data.current_step
        callback_context.state["mutation_hint"] = "" # Clear prior hints
        
    except (ValidationError, json.JSONDecodeError) as e:
        # 4. Retry engine feedback: Inject corrective instructions (Mutation Hint)
        callback_context.state["validation_passed"] = False
        callback_context.state["mutation_hint"] = (
            f"SCHEMA VIOLATION: Your response was not valid JSON matching the schema. "
            f"Error details: {str(e)}. Output must start with {{ and end with }}."
        )
```

---

### B. [app/resume_handler.py](./app/resume_handler.py) — Hardening Webhooks
The webhook handlers in `OnboardingResumeHandler` are the entry points for external system events. Adding an **Input Guard** here blocks garbage signals before they spin up runner sessions.

```python
# Add pattern checks before calling runner
import re

INJECTION_PATTERNS = [
    r"(?i)ignore\s+all\s+previous",
    r"(?i)disregard\s+your\s+system",
    r"(?i)pretend\s+you\s+have\s+no"
]

def validate_webhook_payload(user_id: str, session_id: str) -> bool:
    # 1. Quick Guard Checks
    if not user_id or not session_id:
        return False
    # 2. Check lengths
    if len(user_id) > 100 or len(session_id) > 100:
        return False
    return True
```

#### Future State Integration Example:
```python
import re
from fastapi import HTTPException
from app.state_schema import OnboardingStep

# Security injection filters
INJECTION_REGEX = re.compile(
    r"(?i)(ignore\s+all\s+previous|disregard\s+your\s+system|pretend\s+you\s+have\s+no)",
    re.IGNORECASE
)

class OnboardingResumeHandler:
    async def receive_signed_documents_callback(self, user_id: str, session_id: str) -> None:
        # 1. INPUT GUARD: Fast Microsecond Validation
        if not user_id or not session_id:
            raise HTTPException(status_code=400, detail="Empty credentials blocked.")
            
        if len(user_id) > 100 or len(session_id) > 100:
            raise HTTPException(status_code=400, detail="Input budget overflow blocked.")

        if INJECTION_REGEX.search(user_id) or INJECTION_REGEX.search(session_id):
            self._log_structured("SECURITY_ALERT", "Prompt injection blocked", user_id=user_id)
            raise HTTPException(status_code=400, detail="Malicious input blocked.")

        # 2. PROCEED TO EXECUTION (Only if passed)
        self._log_structured("INFO", f"Input Guard passed. Resuming session {session_id}")
        
        async for event in self.runner.run_async(
            user_id=user_id,
            session_id=session_id,
            new_message="Resume onboarding: Contract signed.",
            state_delta={"current_step": OnboardingStep.DOCUMENTS_SIGNED}
        ):
            # Normal ADK Runner Loop...
            pass
```

---

### C. [app/fast_api_app.py](./app/fast_api_app.py) — Circuit Breaker & Fallback routing
FastAPI is vulnerable to connection starvation if Vertex AI is down. We should wrap `start_live_onboarding` and callbacks in a thread-safe Circuit Breaker.

```python
# Conceptual Circuit Breaker wrapper around webhook runner
from enum import Enum
import time
import threading

class CircuitState(Enum):
    CLOSED = 1
    OPEN = 2

class APICircuitBreaker:
    def __init__(self, threshold=5, recovery=30):
        self.state = CircuitState.CLOSED
        self.failures = 0
        self.last_failure_time = 0
        self.threshold = threshold
        self.recovery = recovery
        self._lock = threading.Lock()

    def check(self):
        with self._lock:
            if self.state == CircuitState.OPEN:
                if time.monotonic() - self.last_failure_time > self.recovery:
                    self.state = CircuitState.CLOSED
                    self.failures = 0
                else:
                    raise Exception("Circuit is OPEN: Vertex AI currently unavailable.")
```

#### Future State Integration Example:
```python
# Instantiate global breaker
circuit_breaker = APICircuitBreaker(threshold=5, recovery_seconds=30)

@app.post("/webhooks/document_signed")
async def trigger_document_signed_webhook(payload: WebhookPayload) -> dict[str, str]:
    # 1. CIRCUIT BREAKER: Check if open
    if circuit_breaker.is_open():
        # Fallback route: Return cached status from database instead of calling model
        cached_case = get_cached_case_status(payload.session_id)
        return {
            "status": "fallback",
            "message": "Vertex AI is unavailable. Served cached state.",
            "case": cached_case
        }

    try:
        # 2. RUN WORKFLOW
        await resume_handler.receive_signed_documents_callback(
            user_id=payload.user_id, session_id=payload.session_id
        )
        circuit_breaker.record_success()
        return {"status": "success", "message": "Agent resumed."}
        
    except Exception as e:
        # 3. RECORD FAILURE (e.g. timeouts, 503 from Google Vertex)
        if "Vertex" in str(e) or "Timeout" in str(e):
            circuit_breaker.record_failure()
            
        # Fallback router: Graceful degradation
        return {
            "status": "degraded",
            "message": "Execution failed. System state saved to database.",
            "error": str(e)
        }
```

---

## 4. Visualized Production Flow with Control Layer

```mermaid
graph TD
    A[User Input / Webhook] --> B[Input Guard]
    B -- Blocked --> C[Immediate Response / Reject]
    B -- Passed --> D[Token Budget Check]
    D -- Fits --> E[Circuit Breaker Check]
    D -- Truncated/Overflow --> C
    E -- Open --> F[Fallback Router]
    E -- Closed --> G[Prompt Builder + Mutation Hint]
    G --> H[Gemini Invocation]
    H -- Success --> I[Response Validator]
    H -- API Error --> J[Circuit Breaker Record Fail]
    J --> K[Retry Engine w/ Jitter]
    K --> G
    I -- Validated --> L[Update DB State & Return]
    I -- Invalid JSON/Fails Schema --> M[Generate Mutation Hint]
    M --> K
    F --> N[Serve Cached State / Safe Recovery]
```

---

## 5. Implementation Path

1. **Phase 1: Validation & Logging (Fastest Wins)**
   * Implement Pydantic schema validation inside `tools.py` outputs.
   * Write simple input verification utility in `app_utils`.
   
2. **Phase 2: Retry Engine & Circuit Breaker**
   * Wrap the `runner.run_async` loops inside a retry-with-feedback class.
   * Deploy the Process-bound Circuit Breaker in `fast_api_app.py`.
