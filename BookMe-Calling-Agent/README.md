# BookMe - Calling Agent

Calls new GoHighLevel (GHL) leads with a Retell voice agent and keeps the GHL opportunity, tags and Google Sheet up to date.

## What it does
- Webhook (`POST /webhook/ghl-lead`) receives a lead from a GHL workflow (name, email, phone, query, contact_id).
- Logs the lead to the Google Sheet.
- Uses an n8n Data Table (`BookMe`, column `IsCallFree`) so only one call runs at a time. If the line is busy it waits 2 minutes and checks again.
- Moves the GHL opportunity to **Calling**, places the Retell call and polls until it ends.
- Moves the opportunity to **Called**, updates the sheet and adds the next retry tag (up to the max retries).

## Setup
1. Import `workflow.json` into n8n.
2. Create a **Google Sheets OAuth2** credential and select it on every Google Sheets node.
3. Create a **Header/Bearer Auth** credential with your GHL Private Integration token and select it on every GHL (`leadconnectorhq.com`) HTTP node.
4. Replace `YOUR_RETELL_API_KEY` in the `Authorization` header of **Call**, **Call Retell** and **Check Ongoing calls** with your Retell API key, and `YOUR_GHL_PRIVATE_INTEGRATION_TOKEN` in **Oppurtinity** and **Updates Notes and Summary** with your GHL token.
5. Create an n8n Data Table `BookMe` with a boolean column `IsCallFree` (one row, set to `true`), then select it on all Data Table nodes.
6. In **Edit Fields**, replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_GHL_LOCATION_ID` and `YOUR_GHL_PIPELINE_ID`. Replace `YOUR_GHL_STAGE_ID_CALLING` and `YOUR_GHL_STAGE_ID_CALLED` in the **UPDATE Oppurtunity** nodes (also listed in the sticky note).
7. In **Call**, replace `YOUR_RETELL_FROM_NUMBER` and `YOUR_RETELL_AGENT_ID`.
8. Activate the workflow and point the GHL workflow webhook to `/webhook/ghl-lead`.

Call results are handled by **BookMe - Call Details**.

Placeholders (`YOUR_...`) are listed in the red **SETUP placeholders** sticky note inside the workflow. See the [main README](../README.md) for where to find each value.
