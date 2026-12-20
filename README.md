# AI-Powered Invoice Management & Processing System

**TCO – Taji Core Ops** | AI Automation | Cyber Security | Tech Support

An AI-powered financial operations automation project built with n8n to streamline supplier invoice processing, reduce manual data entry, and strengthen financial controls.

## Overview

This project demonstrates how businesses can combine AI document extraction with rule-based validation, financial record keeping, exception handling, and human oversight. It is designed for small businesses, accounting firms, procurement departments, and finance teams.

![n8n invoice management workflow](workflow.png)

## Business problem

Manual invoice processing can lead to inaccurate records, duplicate payments, delayed approvals, missed payment deadlines, and limited visibility into outstanding liabilities.

## Solution and workflow architecture

The system is designed around the following stages:

1. **Invoice collection:** Monitor a Google Drive folder, capture file metadata, download invoices, and check supported formats (PDF, JPG, JPEG, PNG, WEBP).
2. **AI extraction:** Use Google Gemini to extract structured invoice data, classify documents, and flag unreadable or missing information.
3. **Validation:** Check required fields, dates, currency, numeric amounts, and subtotal/tax/total consistency with rounding tolerance.
4. **Duplicate detection:** Compare normalized supplier identity and invoice number, using tax ID where available. Log duplicates without creating another payable record.
5. **Financial records:** Store invoice details and related line items in Google Sheets using linked record IDs.
6. **Human approval:** Route valid invoices for approval and suspicious or incomplete documents for manual review. Record decisions and comments.
7. **Notifications:** Use Gmail to communicate processing outcomes, duplicate warnings, approval requests, and exceptions.
8. **Payment monitoring:** The design includes a separate daily scheduled workflow for unpaid invoices, with reminders at 7 days, 3 days, the due date, and overdue status. Prevent repeated reminders at the same level.
9. **Error handling:** Log failures, support controlled retries, and enable safe reprocessing without duplicate financial records.

```mermaid
flowchart TD
 A[Google Drive Trigger] --> B[Download and check file]
 B --> C[Gemini AI extraction]
 C --> D[Validate invoice]
 D -->|Needs review| E[Manual review and notification]
 D -->|Valid| F[Duplicate check]
 F -->|Duplicate| G[Audit log and warning]
 F -->|Unique| H[Google Sheets records]
 H --> I[Human approval]
 I --> J[Record decision]
 K[Daily schedule] --> L[Check unpaid invoices]
 L --> M[Payment reminders]
```

## Technology stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Railway | n8n hosting |
| Google Drive | Invoice storage and collection |
| Google Gemini API | AI vision and structured extraction |
| Google Sheets | Financial records and audit logs |
| Gmail | Notifications and approval requests |
| JavaScript | Validation, normalization and transformation |
| HTTP Request | API integration |
| Telegram (optional) | Additional approval notification channel |

## Database design

| Worksheet | Purpose |
|---|---|
| Invoices | Invoice details, validation, approval and payment status |
| Invoice Line Items | Item descriptions, quantities, unit prices and totals |
| Suppliers | Supplier identity and contact details |
| Approval Logs | Approval decisions, approvers and comments |
| Audit Logs | Processing events, errors and duplicate attempts |
| Payment Tracking | Due dates, payment status and payment references |

Related records are linked using invoice record IDs.

## AI extraction and financial controls

The extraction design covers invoice number, supplier and tax ID, customer, invoice and due dates, currency, subtotal, tax, total, purchase order, payment terms, line items and extraction confidence. Missing or unreadable fields should be returned as null rather than invented.

- Validate AI-generated financial information before relying on it.
- Route suspicious or incomplete invoices to human review.
- Never automatically approve suspicious invoices or initiate payments.
- Store credentials securely and restrict access to invoice data.
- Maintain traceable audit and approval records.

## Setup

1. Deploy or access n8n on Railway.
2. Create an invoice folder in Google Drive and the six Google Sheets worksheets.
3. Configure Google Drive, Google Sheets, Gmail and Gemini API credentials in n8n.
4. Import your exported n8n workflow JSON into your instance.
5. Configure folder IDs, spreadsheet IDs, worksheet names, model settings and finance recipients.
6. Configure and test the approval mechanism and separate payment monitoring workflow where implemented.
7. Test with synthetic invoices before activating workflows.

Free-tier API access is subject to quotas and availability. Railway hosting may incur costs.

## Testing checklist

- [ ] Valid PDF and image invoices are processed correctly.
- [ ] Unsupported formats and unreadable documents are handled.
- [ ] Missing fields and inconsistent totals trigger review.
- [ ] Repeated invoices do not create additional payable records.
- [ ] Line items and audit records link to the correct invoice.
- [ ] Approval and rejection decisions are authenticated and recorded.
- [ ] Payment reminders are delivered without repeated alerts at the same level.
- [ ] API errors, rate limits and failed writes are handled safely.
- [ ] Concurrent uploads and retries do not create duplicate financial records.

## Expected business value

- Less repetitive administrative work and manual data entry.
- Improved accuracy and visibility of financial records.
- Reduced risk of duplicate invoice payments.
- Faster invoice review and approval.
- Better tracking of upcoming payment deadlines.
- Improved accountability through audit trails.

## Project status

Portfolio implementation based on a production-oriented design. The workflow screenshot shows the n8n implementation, but individual node configurations, separate scheduled workflows, approval mechanisms and end-to-end test results have not been independently verified. The architecture above describes the intended capabilities; production readiness is subject to successful testing and appropriate access, concurrency and financial controls. Google Sheets is used as a lightweight data store and is not a replacement for a transactional accounting system.

## About the project

I built this project as part of my AI automation learning journey to demonstrate how AI and workflow automation can solve practical business problems. My focus is on building reliable, useful systems that combine automation with human oversight.

**TCO – Taji Core Ops**  
AI Automation | Cyber Security | Tech Support  
*Efficient at the Core.*
