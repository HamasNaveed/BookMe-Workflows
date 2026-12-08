# BookMe - Call Details

Receives Retell call webhooks and saves the result to the Google Sheet and the GHL contact.

## What it does
- Webhook (`POST /webhook/bookme-call-details`) receives Retell events.
- Adds or updates the lead in the Google Sheet (status, booking date/time, notes, summary).
- Updates notes and call summary on the GHL contact.
- If the customer asked for a call back, saves the call-back date/time on the contact and adds a tag.
- Has an **Update caller to be free** node for the `BookMe` Data Table. It is not connected, because the Calling Agent frees the line after each call. Connect it at the end only if you want Call Details to free the line instead.

## Setup
1. Import `workflow.json` into n8n.
2. Create a **Google Sheets OAuth2** credential and select it on **Update Call status etc**. Replace `YOUR_GOOGLE_SHEET_ID` in the sheet URL on that node. Replace the `YOUR_GHL_CF_*_ID` custom field IDs in **Updates Notes and Summary** and **Update Call_back date time**.
3. Create a **Header/Bearer Auth** credential with your GHL Private Integration token and select it on every GHL HTTP node.
4. Select the `BookMe` Data Table on **Update caller to be free**.
5. Activate the workflow and copy the production webhook URL.
6. In Retell, paste that URL as the BookMe agent's webhook URL.

Placeholders (`YOUR_...`) are listed in the red **SETUP placeholders** sticky note inside the workflow. See the [main README](../README.md) for where to find each value.
