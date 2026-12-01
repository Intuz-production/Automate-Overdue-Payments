# Send tiered overdue invoice reminders with Xero, Gmail, Slack, and Google Sheets

Automate tiered overdue invoice reminders by pulling unpaid invoices from Xero, sending Gmail and Slack notifications based on overdue days, and logging reminders in Google Sheets to prevent duplicates.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/20015-send-tiered-overdue-invoice-reminders-with-xero-gmail-slack-and-google-sheets/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Send tiered overdue invoice reminders with Xero, Gmail, Slack, and Google Sheets workflow in the n8n editor](workflow-canvas.png)

## Quick overview

This workflow runs daily to pull unpaid invoices from Xero, calculates how overdue they are, sends tiered Gmail reminders and Slack alerts, and logs each invoice-tier reminder in Google Sheets to prevent duplicate follow-ups.

## How it works

1. Runs every day at 08:00 using a scheduled trigger.
2. Loads reminder thresholds (7/14/30 days) and then fetches unpaid invoices from Xero for the selected organisation.
3. Calculates each invoice’s days overdue, assigns it to a 7-, 14-, or 30-day tier, and prepares key fields like contact email, amount due, and a unique `invoiceId_tier` identifier.
4. Checks a Google Sheets log to see whether that `invoiceId_tier` reminder has already been sent and skips any that are already recorded.
5. For 7-day overdue invoices, sends a friendly reminder email to the customer via Gmail.
6. For 14-day overdue invoices, sends a firmer Gmail reminder and posts an internal Slack alert about the overdue invoice.
7. For 30-day overdue invoices, posts a Slack escalation message that includes a call task, then writes the processed `invoiceId_tier` entries back to Google Sheets.

## Setup

1. Add Xero OAuth credentials and set the correct Organisation/Tenant ID in the Xero node.
2. Add Gmail OAuth credentials and ensure your Xero contacts have an email address populated so reminders have a valid recipient.
3. Add Google Sheets OAuth credentials and point both Google Sheets nodes to a spreadsheet tab that includes an `invoiceId_tier` column for deduplication.
4. Add Slack credentials, set the target channel IDs in both Slack nodes, and invite the Slack app/bot to those channels.
5. Review and adjust the tier day thresholds and message text (email and Slack) to match your collections process before activating the workflow.

## Requirements

- ## Quick troubleshooting
- 403 AuthenticationUnsuccessful on Xero → usually Return All on, or wrong/expired org auth.
- Empty Calculate output → invoices not ≥ tier1 days overdue, or date parse issue (workflow already handles /Date(...)/ + DueDateString).
- Slack shows {{ $... }} text → message field missing leading =.
- No email → contactEmail null (Xero contact has no email).

## FAQ

**What does this workflow do?**  
It pulls unpaid invoices from Xero daily, calculates overdue tiers, sends tiered Gmail reminders and Slack alerts, and logs reminders in Google Sheets to avoid duplicates.

**How are reminders tiered in this workflow?**  
Invoices are categorized into 7-, 14-, or 30-day overdue tiers, with different email and Slack notifications sent for each tier.

**What integrations are required to set up this workflow?**  
You need OAuth credentials for Xero, Gmail, Google Sheets, and Slack, and must configure organization IDs, spreadsheet tabs, and Slack channels accordingly.

## Related n8n templates from Intuz

- [Approve Slack expense receipts and post invoices to Xero with Textract and OpenAI](https://github.com/Intuz-production/Automate-Expense-Approvals)
- [Create and approve Xero invoices from Pipedrive Closed Won deals with Slack](https://github.com/Intuz-production/Automate-Xero-Invoicing)
- [Answer finance questions from Xero via WhatsApp, Telegram, Slack, and OpenAI](https://github.com/Intuz-production/Xero-Automation)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
