# BookMe - Cancel Appointment

Retell custom tool: cancels a booked meeting during the call.

## What it does
- Webhook (`POST /webhook/cancel-appointment`) is called by the Retell agent with the customer's email.
- Finds and deletes the matching event in Google Calendar.
- Finds the GHL contact (by email or phone) and deletes its appointment in GHL.
- Responds to the agent with the result.

## Setup
1. Import `workflow.json` into n8n.
2. Create a **Google Calendar OAuth2** credential and select it on **Get many events** and **Delete an event**. Pick your calendar.
3. Create a **Header/Bearer Auth** credential with your GHL Private Integration token and select it on every GHL HTTP node.
4. Activate the workflow and copy the production webhook URL.
5. In Retell, add it as a custom function (e.g. `cancel_appointment`) on the BookMe agent.

Placeholders (`YOUR_...`) are listed in the red **SETUP placeholders** sticky note inside the workflow. See the [main README](../README.md) for where to find each value.
