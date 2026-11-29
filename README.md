# n8n Finance Automation Templates

Ready-to-import [n8n](https://n8n.io) workflows for finance and reporting: cash flow forecasting, month-end close and more.

Every template here is:

- **Published in the official n8n template library** and reviewed by the n8n team
- **Tested end to end** with real Google Sheets and Gmail accounts
- **Documented on the canvas** with sticky notes, plus a README with setup steps
- **Free of credentials and personal data**: placeholders only (see [Security](#security))

Built by **Saif Al Junaidi** · [n8n creator profile](https://n8n.io/creators/saifa/)

## Templates

| Template | What it does | Apps | Get it |
|---|---|---|---|
| [13-week cash flow forecast](templates/13-week-cash-flow-forecast/) | Builds a 13-week cash forecast from Google Sheets every Monday and emails a low-cash alert | Google Sheets, Gmail | [Official n8n template](https://n8n.io/workflows/23623) · [JSON](templates/13-week-cash-flow-forecast/13-week-cash-flow-forecast.json) |
| Month-end FX revaluation | Revalues open foreign-currency invoices, bills and bank balances with ECB rates and drafts the journal entry | Google Sheets, Gmail | Coming soon |

## Quick start

1. Open the template in the [official n8n library](https://n8n.io/workflows/23623), or download the `.json` file from its folder.
2. In n8n, create a new workflow and choose **⋯ → Import from File**.
3. Follow the setup steps in the yellow sticky note on the canvas, or in the template's README.

Each template folder includes a starter Google Sheet (`.xlsx`) with synthetic sample data, so you can test it in a few minutes before using your own numbers.

## Repository structure

```
.
├── README.md                 This page
├── SECURITY.md               How credentials and data are handled, and how to report a problem
├── LICENSE                   MIT license
└── templates/
    └── 13-week-cash-flow-forecast/
        ├── README.md                               Setup guide and sheet structure
        ├── 13-week-cash-flow-forecast.json         The n8n workflow (same file as the official template)
        ├── cash-flow-forecast-starter-sheet.xlsx   Starter Google Sheet with sample data
        ├── example-email-report.html               Example of the email report
        └── images/email-report.png                 Screenshot used in the README
```

## Security

- The workflow files contain **no credentials, API keys or personal data**. Values you must change are placeholders such as `YOUR_SPREADSHEET_ID` and `YOUR_EMAIL_ADDRESS`.
- Your Google credentials stay in your own n8n instance's encrypted credential store and are never written into the workflow file.
- **Don't publish a workflow you exported from your own n8n.** Exports can include credential names, sheet IDs, email addresses and pinned data.

See [SECURITY.md](SECURITY.md) for details and for how to report a security issue privately.

## Need a custom version?

These templates are starting points. If you need one adapted to your accounting system, chart of accounts or reporting pack, get in touch through my [n8n creator profile](https://n8n.io/creators/saifa/).

## License

MIT: free to use and modify. See [LICENSE](LICENSE).
