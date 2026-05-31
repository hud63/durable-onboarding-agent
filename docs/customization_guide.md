# Customization & White-Labeling Guide

This guide shows you exactly where to edit the codebase to brand, customize, and configure the ADK Onboarding agent and its dashboard for your company or target client.

---

## 1. Customizing the Generated Artifact Templates (HTML/CSS)
The artifacts (welcome packet, signed packet, day one schedule, and delivery receipt) are defined as HTML templates inside [live_onboarding.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/live_onboarding.py).

*   **Welcome Packet & Acknowledgements**: 
    - **Where to edit**: `_packet_html` function in [live_onboarding.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/live_onboarding.py#L101)
    - **What to customize**: 
      - Change the CSS variable values in the `:root` block to match your company's brand palette (e.g. `--accent`, `--canvas`, `--panel`).
      - Replace `Platform Systems` and `New Hire Onboarding Packet` text with your company's name and headers.
      - Edit the `<ul>` list of employee acknowledgements (e.g., NDA terms, security policy consent).
*   **Day One Schedule Itinerary**:
    - **Where to edit**: `_schedule_html` function in [live_onboarding.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/live_onboarding.py#L287)
    - **What to customize**: 
      - Update the CSS styles and colors.
      - Modify the step names and descriptions (e.g., "Meet the Manager" -> "Meet the Director", "ADK workflow walkthrough" -> "Internal Architecture sync").
*   **Hardware Delivery Receipt**:
    - **Where to edit**: `_hardware_receipt_html` function in [live_onboarding.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/live_onboarding.py#L384)
    - **What to customize**: 
      - Adjust receipt formatting, logo headers, and delivery success descriptions.

---

## 2. Setting Default Employee Profile Details
When you start a fresh onboarding case in the dashboard, the default mock employee details are loaded from the backend.

- **Where to edit**: `_employee()` function in [live_onboarding.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/live_onboarding.py#L47-L58)
- **Code to update**:
  ```python
  def _employee() -> dict[str, str]:
      return {
          "name": "Your Target Employee Name",
          "email": "employee@yourcompany.com",
          "start_date": "2026-06-01",
          "role": "Software Engineer",
          "team": "Engineering Systems",
          "manager": "Engineering Manager",
          "corporate_email": "employee@yourcompany.com",
          "tracking_id": "HW-55443",
          "photo_url": "/live-onboarding/your-custom-avatar.jpg", # Place in frontend/public/
      }
  ```

---

## 3. Modifying Provisioning Domains & Tool Outputs
The email addresses and Slack handles generated for the new hire are defined in the tool executions.

- **Corporate Email Domain**:
  - **Where to edit**: `provision_software_accounts` function in [tools.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/tools.py#L49-L74)
  - **Code to update**:
    Change `email = f"{username}@example.com"` (around line 59) to your corporate domain, e.g., `email = f"{username}@yourcompany.com"`.
- **Day One Calendar Times & Inboxes**:
  - **Where to edit**: `send_day_one_schedule` function in [tools.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/tools.py#L108-L133)
  - **Code to update**:
    Change the list under `itinerary` (around lines 126-132) to match your company's actual schedule structure.

---

## 4. Updating Agent Persona & Instructions
To change how the agent interacts, formats responses, and handles edge cases, edit the system instructions.

*   **Coordinator System Prompt**:
    - **Where to edit**: `instruction` variable in [agent.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/agent.py#L51-L66)
    - **What to customize**: 
      - Rewrite the HR coordinator's guidelines to match your company policies.
      - Add directives on tone (e.g., friendly, professional, casual).
*   **IT Provisioning Agent System Prompt**:
    - **Where to edit**: `it_agent` instructions in [agent.py](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/app/agent.py#L74-L83)
    - **What to customize**: 
      - Adjust account creation priorities (e.g., adding GitHub, Jira, or AWS access directives).

---

## 5. Customizing the Frontend React Cockpit UI
The React frontend dashboard has hardcoded titles, subtitles, and employee names that should be updated to match the company branding.

*   **Branding & Title Customization**:
    - **Where to edit**: [App.tsx](file:///c:/Users/77/Downloads/General/n8n_helper/adk_agent/frontend/live-onboarding/src/App.tsx)
    - **What to customize**:
      - Change the dashboard title `"Live Onboarding Desk"` (line 335) to `"[Company] Onboarding Desk"`.
      - Adjust description text `"Long-running ADK agents that can pause and resume"` (line 336).
      - Edit button texts, header labels, and metrics configurations.
*   **Rebuilding Frontend Static Assets**:
    After making changes in the React frontend folder, compile them so the FastAPI backend can serve them:
    1. Navigate to the frontend directory:
       ```bash
       cd frontend/live-onboarding
       ```
    2. Install packages and build:
       ```bash
       npm install
       npm run build
       ```
    The build script automatically places the compiled files in `app/static/live-onboarding`, which is the static route served by the Python server.
