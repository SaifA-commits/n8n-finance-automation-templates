# Email a weekly 13-week cash flow forecast with Google Sheets and Gmail

[Official n8n template](https://n8n.io/workflows/23623) · Google Sheets · Gmail · No AI or paid add-ons needed

A 13-week cash flow forecast is the standard tool finance teams use to spot a cash crunch before it happens. This n8n workflow builds one automatically every Monday from a simple Google Sheet, then emails you the result.

![Example email report](images/email-report.png)

## What it does

- Reads your latest bank balance and expected cash items (receipts, payroll, rent, bills, tax) from Google Sheets.
- Repeats recurring items (weekly, every 2 weeks, monthly or quarterly) and counts past-due items in week 1.
- Calculates opening balance, cash in, cash out and closing balance for each of the next 13 weeks (Monday to Sunday).
- Flags every week that drops below your minimum cash level.
- Updates a **Forecast** tab in the sheet. Rows W01 to W13 are overwritten on each run, so there are no duplicates.
- Emails an HTML report with a shortfall alert, the weekly table, the largest upcoming items and any rows it couldn't read.

## Who it's for

Founders, finance managers, bookkeepers and fractional CFOs who track cash in a spreadsheet and want an early warning.

## What you need

- An n8n instance (n8n Cloud or self-hosted)
- A Google account for Google Sheets and Gmail

## Files

| File | Description |
|---|---|
| `13-week-cash-flow-forecast.json` | The workflow. Import it into n8n. |
| `cash-flow-forecast-starter-sheet.xlsx` | Starter Google Sheet with the 3 tabs and sample data |
| `example-email-report.html` | The email produced from the sample data. Open it in a browser. |

## Setup (about 15 minutes)

1. **Create the sheet.** In Google Sheets, choose **File → Import → Upload**, pick `cash-flow-forecast-starter-sheet.xlsx` and select **Replace spreadsheet**. Or build your own sheet with these tabs and headers in row 1:

   | Tab | Columns |
   |---|---|
   | Bank Balance | Date, Balance |
   | Cash Items | Type (Inflow or Outflow), Category, Description, Amount, Expected Date, Repeat (blank, Weekly, Biweekly, Monthly or Quarterly) |
   | Forecast | Week, Week Start, Week End, Opening Balance, Cash In, Cash Out, Net Cash Flow, Closing Balance, Below Minimum, Updated At |

2. **Import the workflow.** In n8n, create a new workflow, choose **⋯ → Import from File** and select the `.json` file.
3. **Enter your settings.** Open **Set forecast settings** and enter your sheet URL, the report email address, your minimum cash balance, currency code and company name.
4. **Connect your accounts.** Add a Google Sheets credential to the three Google Sheets nodes and a Gmail credential to **Email forecast report**.
5. **Test it.** Click **Execute workflow**, check the Forecast tab and your inbox, then activate the workflow.

**Tips:** enter dates as YYYY-MM-DD and amounts as plain numbers. Delete rows once the cash has moved, because your bank balance already includes them.

## Customization

- Change the day and time in **Every Monday at 7am**.
- Send the report to Slack or Microsoft Teams instead of Gmail.
- Add a category breakdown or a best-case/worst-case scenario.

## Limitations

- One currency per forecast.
- The forecast is only as good as the expected items in the sheet.

## Security

The workflow file contains no credentials or personal data. Your Google accounts are connected inside your own n8n instance after import. Don't share a copy you exported from your n8n, because it can include your sheet ID and email address. See [SECURITY.md](../../SECURITY.md).

## License

MIT. See [LICENSE](../../LICENSE).

---

Built by **Saif Al Junaidi** · [n8n creator profile](https://n8n.io/creators/saifa/)
