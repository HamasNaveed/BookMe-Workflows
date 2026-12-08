# BookMe - Availability Checking

Retell custom tool: checks whether a requested meeting time is free.

## What it does
- Webhook (`POST /webhook/check_aval`) is called by the Retell agent with the requested start/end time.
- Gets free slots from the GHL calendar and checks the Google Calendar.
- Responds to the agent with available / not available.

## Setup
1. Import `workflow.json` into n8n.
2. Create a **Google Calendar OAuth2** credential and select it on **Get availability in a calendar**. Pick your calendar.
3. Create a **Header/Bearer Auth** credential with your GHL Private Integration token and select it on **Get free slots**.
4. In **Code: Generate URL**, replace `YOUR_GHL_CALENDAR_ID` with your GHL calendar ID.
5. Activate the workflow and copy the production webhook URL.
6. In Retell, add it as a custom function (e.g. `check_availability`) on the BookMe agent.

Placeholders (`YOUR_...`) are listed in the red **SETUP placeholders** sticky note inside the workflow. See the [main README](../README.md) for where to find each value.
