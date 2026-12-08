# BookMe Voice Agent: n8n Workflows

An AI voice agent that phones new leads from GoHighLevel (GHL), qualifies them, and books, checks or cancels meetings while the call is live.

Built with **n8n** (automation), **Retell AI** (voice agent), **GoHighLevel** (CRM, calendar, pipeline), **Google Calendar** and **Google Sheets** (call log).

> All credentials, IDs, phone numbers and links have been removed. Every value you need to fill in is named `YOUR_...`. Each workflow also has a red **SETUP placeholders** sticky note listing the values it needs.

---

## How it works

```
GHL workflow (new lead)
        │  POST /webhook/ghl-lead
        ▼
┌──────────────────────────┐     places call      ┌──────────────┐
│ 1. BookMe - Calling Agent│ ───────────────────▶ │  Retell AI   │ ◀──▶ Lead's phone
└──────────────────────────┘                      │ voice agent  │
        ▲  polls call status                      └──────┬───────┘
        │                                                │ during the call, the agent calls these tools:
        │                    ┌───────────────────────────┼──────────────────────────────┐
        │                    ▼                           ▼                              ▼
        │     2. Availability Checking        3. Booking Agent              4. Cancel Appointment
        │       POST /webhook/check_aval       POST /webhook/booking-agent    POST /webhook/cancel-appointment
        │                                                │
        │                                                │ call ends → Retell sends a webhook
        │                                                ▼
        └──────────────────────────────── 5. BookMe - Call Details
                                              POST /webhook/bookme-call-details
```

1. **Calling Agent**: a GHL workflow sends the new lead (name, email, phone, query, contact_id) to n8n. n8n logs it to the Google Sheet and checks the `BookMe` Data Table so that only one call runs at a time. If the line is busy, it waits 2 minutes and checks again. It then moves the GHL opportunity to **Calling**, starts the Retell call and polls until the call ends. Finally it moves the opportunity to **Called**, updates the sheet and adds a `retry 1`, `retry 2` or `retry 3` tag, so GHL can call again later.
2. **Availability Checking**: Retell custom tool. It checks the requested time against GHL free slots and Google Calendar, then tells the agent whether the slot is free.
3. **Booking Agent**: Retell custom tool. It finds the GHL contact by email or phone, books the appointment in the GHL calendar and saves the meeting link, date and time on the contact.
4. **Cancel Appointment**: Retell custom tool. It deletes the event in Google Calendar and the appointment in GHL.
5. **Call Details**: Retell's post-call webhook. It writes the status, summary, notes and booking time to the sheet and the GHL contact. If the lead asked for a call back, it saves the call-back time and adds a `follow-up` tag.

---

## Setup order

1. **Import** each `*/workflow.json` into n8n (*Workflows → Import from File*).
2. **Create credentials** in n8n and select them on every node that shows a credential warning:
   | Credential type | Used for |
   |---|---|
   | Google Calendar OAuth2 | Availability, Booking, Cancel |
   | Google Sheets OAuth2 | Calling Agent, Call Details |
   | Header Auth / Bearer Auth (GHL Private Integration token) | every `services.leadconnectorhq.com` HTTP node |
3. **Create the Data Table** in n8n: name it `BookMe`, add a boolean column `IsCallFree` and one row set to `true`. Select it on every Data Table node. Selecting it replaces `YOUR_DATA_TABLE_ID` and `YOUR_N8N_PROJECT_ID`.
4. **Create the Google Sheet** (first tab `Sheet1`) with these columns: `Name`, `Email`, `Phone Number`, `Phone Number Formatted`, `COUNTRY CODE`, `Problem`, `Call Status`, `Meeting Booking date/time`, `Notes ` (note the trailing space), `Summary`.
5. **Replace the placeholders** listed below.
6. **Activate** all 5 workflows and copy their production webhook URLs.
7. **In Retell**: add workflows 2, 3 and 4 as custom functions on the agent, and set workflow 5's URL as the agent webhook.
8. **In GHL**: create a workflow (trigger: new lead or opportunity) with a webhook action that POSTs to `/webhook/ghl-lead`.

---

## Placeholders: what goes where

| Placeholder | Where to find it | Used in |
|---|---|---|
| `YOUR_GHL_PRIVATE_INTEGRATION_TOKEN` | GHL → Settings → Private Integrations → create a token | Booking (*Updates Meeting Link and booking Time* header), Calling (*Oppurtinity*, *Updates Notes and Summary* headers) |
| `YOUR_GHL_LOCATION_ID` | GHL → Settings → Business Profile → Location ID (also in the URL: `/location/<id>/`) | All GHL contact lookups, *Edit Fields* (Calling) |
| `YOUR_GHL_CALENDAR_ID` | GHL → Calendars → open the calendar; the ID is in the URL or share link | *Code: Generate URL* (Availability), *Book appointment* |
| `YOUR_GHL_USER_ID` | GHL → Settings → My Staff → the user who should own the meetings | *Book appointment* (`assignedUserId`) |
| `YOUR_GHL_PIPELINE_ID` | GHL → Opportunities → Pipelines; or run the **Oppurtinity** helper node | *Edit Fields* (Calling) |
| `YOUR_GHL_STAGE_ID_WARM_LEAD` / `_CALLING` / `_CALLED` | Same as above (the **Oppurtinity** node returns stage IDs) | *UPDATE Oppurtunity to calling / called*, sticky note |
| `YOUR_GHL_CF_*_ID` (custom fields) | GHL → Settings → Custom Fields; or run the **Custom Fields Values** helper node. Create contact fields for meeting link, booking date, booking time, call summary, notes, problem and call-back date/time | Booking, Call Details, Calling |
| `YOUR_RETELL_API_KEY` | Retell dashboard → Settings → API Keys | *Call*, *Call Retell*, *Check Ongoing calls* headers |
| `YOUR_RETELL_AGENT_ID` | Retell → your agent → Agent ID (`agent_...`) | *Call* body (`override_agent_id`) |
| `YOUR_RETELL_FROM_NUMBER` | A phone number bought or imported in Retell, in E.164 format (`+1...`) | *Call* body (`from_number`) |
| `YOUR_GOOGLE_SHEET_ID` | The ID in your sheet URL: `docs.google.com/spreadsheets/d/<ID>/edit` | *Edit Fields* (Sheet Url), sheet nodes |
| `YOUR_GOOGLE_CALENDAR_ID` / `YOUR_GOOGLE_CALENDAR_NAME` | Pick your calendar from the list on the Google Calendar node; this fills both | Availability, Booking, Cancel |
| `YOUR_DATA_TABLE_ID` / `YOUR_N8N_PROJECT_ID` | Select the `BookMe` Data Table on the node; this fills both | Data Table nodes |
| `YOUR_TEST_PHONE_NUMBER` / `YOUR_TEST_GHL_CONTACT_ID` | Any test contact. Used only in unconnected helper nodes | Calling Agent helpers |

> **Timezone:** the code uses `America/Toronto` as the default. Search for it in *Code: Generate URL* (Availability) and *Code in JavaScript* (Call Details) and change it to your timezone.

---

## Retell agent: what it must send

- **Dynamic variables** (sent by the Calling Agent): `name`, `email`, `problem`, `current_date`, `phone_number`.
- **Custom function args** for Availability and Booking: `name`, `email`, `start_time`, `end_time` (ISO 8601), `timezone`, `notes`, `problem_summary`. For Cancel: `email`.
- **Post-call analysis fields** read by Call Details: `Meeting Booking date/time`, `Notes`, `call_back` (boolean), `call_back_Date_time`.

## Helper nodes (Calling Agent)

These nodes are not connected to the main flow. Run them by hand to look up IDs, or use them as tests: **Oppurtinity** (lists pipelines and stage IDs), **Custom Fields Values** (lists custom field IDs), **Get CalenderID**, **Book appointment**, **Book appointment in a calendar**, **Get Contact By Phone**, **Update tags1**, **Updates Notes and Summary**, **Check Ongoing calls**, **Update caller to be busy1**.

## Security

- Never commit real tokens. Prefer n8n credentials over hard-coded `Authorization` headers.
- Before you share an export, remove `pinData` and execution data. These can contain real lead details.
