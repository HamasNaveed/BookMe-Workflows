# BookMe - Booking Agent

Retell custom tool: books a meeting in GHL during the call.

## What it does
- Webhook (`POST /webhook/booking-agent`) is called by the Retell agent with name, email, time and notes.
- Checks the Google Calendar for the slot.
- Finds the GHL contact (by email or phone) and books the appointment in the GHL calendar.
- Saves the meeting link and booking time on the contact and responds to the agent.

## Setup
1. Import `workflow.json` into n8n.
2. Create a **Google Calendar OAuth2** credential and select it on **Get availability in a calendar**. Pick your calendar.
3. Create a **Header/Bearer Auth** credential with your GHL Private Integration token and select it on every GHL HTTP node.
4. Replace `YOUR_GHL_PRIVATE_INTEGRATION_TOKEN` in the `Authorization` header of **Updates Meeting Link and booking Time** with your GHL token.
5. In the **Book appointment** body, replace `YOUR_GHL_CALENDAR_ID`, `YOUR_GHL_LOCATION_ID` and `YOUR_GHL_USER_ID`. Replace the `YOUR_GHL_CF_*_ID` custom field IDs in **Updates Meeting Link and booking Time**.
6. Activate the workflow and copy the production webhook URL.
7. In Retell, add it as a custom function (e.g. `book_appointment`) on the BookMe agent.

Placeholders (`YOUR_...`) are listed in the red **SETUP placeholders** sticky note inside the workflow. See the [main README](../README.md) for where to find each value.
