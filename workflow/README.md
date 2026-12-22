# Workflow export

`job-application-tracker.json` is the exported n8n workflow (14 nodes, including two sticky notes).

Private values were replaced before publishing:

- `YOUR_SHEET_ID`: your Google Sheet ID
- `YOUR_GMAIL_CREDENTIAL_ID`, `YOUR_SHEETS_CREDENTIAL_ID`, `YOUR_CREDENTIAL_ID`: n8n credential IDs
- `hr@example.com`: the HR recipient address

The workflow is exported as inactive. After importing, reconnect your credentials, select your sheet in the three Google Sheets nodes, and activate it.
