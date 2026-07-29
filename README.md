# Invoice-Automation-Workflow-n8n-
An automated invoice delivery workflow built with n8n that retrieves unpaid invoices from Google Sheets, finds the corresponding PDF invoice in Google Drive, emails it to the customer, and updates the invoice status automatically.

Features
⏰ Runs automatically on a schedule.
📄 Reads invoice records from Google Sheets.
✅ Filters unpaid invoices with valid invoice numbers.
🔄 Processes invoices one by one using a loop.
📁 Searches and downloads the matching invoice PDF from Google Drive.
📧 Sends the invoice as an email attachment via Gmail.
📝 Updates the invoice status and sent timestamp in Google Sheets.
⏳ Includes a wait step between iterations to help manage API requests.

Workflow
Schedule Trigger
        │
        ▼
Google Sheets
(Get Invoice Records)
        │
        ▼
Filter Unpaid Invoices
        │
        ▼
Loop Over Items
        │
        ▼
Search Invoice PDF (Google Drive)
        │
        ▼
Download PDF
        │
        ▼
Send Email (Gmail)
        │
        ▼
Update Google Sheets
(Status & Sent Time)
        │
        ▼
Wait

APIs Used
- Google Sheets API
- Google Drive API
- Gmail API

Technologies
n8n
Google OAuth 2.0
Google Sheets
Google Drive
Gmail

Use Cases
- Automated invoice delivery
- Accounts receivable automation
- Small business invoicing
- Payment reminder workflows
- Document management and email automation
- 
How It Works
- The workflow starts on a scheduled trigger.
- It retrieves invoice records from Google Sheets.
- Only unpaid invoices with a valid invoice number are processed.
- For each invoice, the workflow searches Google Drive for the matching PDF.
- The PDF is downloaded and attached to an email.
- The email is sent to the customer using Gmail.
- The corresponding Google Sheets row is updated with the latest status and sent timestamp before continuing to the next invoice.
