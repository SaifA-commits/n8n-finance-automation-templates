# Security

## What these templates contain

- **No credentials.** The workflow JSON files contain no API keys, tokens, passwords, OAuth secrets or credential IDs. In n8n you connect your own Google Sheets and Gmail accounts after importing. Those credentials are stored encrypted in your n8n instance, never in the workflow file.
- **No personal data.** Values you need to change are placeholders, such as `YOUR_SPREADSHEET_ID` and `YOUR_EMAIL_ADDRESS`.
- **Synthetic sample data.** The starter spreadsheets and example reports use made-up companies and amounts.
- **No pinned execution data.** The templates carry no saved run results.

## Data flow

The templates run entirely inside your own n8n instance (n8n Cloud or self-hosted). They read from and write to your own Google Sheet and send email from your own Gmail account. No data is sent to the template author or any third party, apart from public, keyless services a template documents, such as European Central Bank exchange rates.

## Before you share a modified workflow

A workflow you **export from your own n8n** can contain:

- credential names and IDs
- Google Sheet IDs and URLs
- email addresses, chat IDs and webhook URLs
- pinned execution data from real runs

Remove all of these before you publish a workflow, open a pull request or attach one to an issue. Replace them with placeholders. The `.gitignore` in this repository ignores `private/`, `exports/`, `*-export.json` and `*.local.json`, so you can keep personal copies in those places without committing them by accident.

## Reporting a security issue

If you find a security problem, such as sensitive data in a file or a workflow that exposes data it shouldn't, **please don't open a public issue.**

- Use GitHub's private reporting instead: **Security** tab → **Report a vulnerability**.
- If that isn't available, contact me through my [n8n creator profile](https://n8n.io/creators/saifa/).

I'll acknowledge reports as soon as I can and fix confirmed issues promptly.
