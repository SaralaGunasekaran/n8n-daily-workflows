# Day 8: Invoice to Accounts with Manager Approval

Part of my **30-day n8n workflow series**.

A vendor emails a PDF invoice. This n8n workflow reads it with AI, checks your invoice register for duplicates, and asks the manager to approve or reject it on Telegram. Every decision is logged in a Google Sheet, and approved invoices go straight to the accounts team by email with the PDF attached. Nobody has to retype an invoice, chase an approval by phone, or pay the same bill twice.

---

## The problem it solves

Invoices arrive in a shared inbox. Someone opens the PDF, types the numbers into a sheet, forwards it to the manager, waits for a reply, then forwards it again to accounts. Invoices get missed, approvals sit for days, and vendors who send the same invoice twice sometimes get paid twice.

This workflow fixes that:

- AI reads vendor, invoice number, dates, amount and GST from the PDF. No typing.
- A duplicate check runs before anyone is asked to approve, so a repeat invoice is blocked and the manager is told why.
- The manager approves or rejects from their phone in one tap.
- Every invoice, approved, rejected or blocked, has a row in one register.
- Accounts get only approved invoices, with the PDF and all the details in one email.

---

## How it works

```
Invoice PDF arrives in Gmail -> AI reads the invoice -> Duplicate check in Invoice Register -> Manager approves on Telegram -> Logged in Google Sheet -> PDF emailed to accounts
```

### Node by node

| Node | What it does |
|---|---|
| New Invoice Email (Gmail Trigger) | Checks Gmail every minute for **unread** emails with a PDF attachment that mention "invoice" or "bill". |
| Your Settings (Set) | **The only node you edit:** manager's Telegram chat ID, accounts team email and company name. |
| Keep PDF Invoices (Code) | Keeps only emails that really have a PDF and picks the PDF even when there are other attachments such as a logo. |
| One Invoice at a Time (Loop) | Handles each invoice separately, so two invoices arriving together each get their own approval. |
| Read PDF Text (Extract from File) | Pulls the text out of the PDF. |
| AI Reads Invoice (Information Extractor + OpenAI) | Returns vendor name, vendor email, invoice number, invoice date, due date, total amount, currency, tax amount and a one-line description. If only payment terms are given (for example Net 15), it works out the due date. |
| Read Invoice Register (Google Sheets) | Reads every invoice logged so far. |
| Check For Duplicate (Code) | Flags the invoice as a duplicate if any of these match an earlier row: the same email, the same vendor and invoice number, or the same vendor, amount and invoice date. Vendor names and invoice numbers are compared without spaces, dashes or capital letters, so "BOS-2041" and "bos 2041" count as the same. |
| Is It a Duplicate? (IF) | Duplicates go to the alert. New invoices go to the manager for approval. |
| Alert Manager: Duplicate Blocked (Telegram) | Tells the manager which invoice was blocked, why, and which earlier row it matches. |
| Ask Manager to Approve (Telegram, Send and Wait) | Sends the invoice summary with **Approve** and **Reject** buttons, then pauses the workflow until the manager answers (up to 48 hours). |
| Build Register Row (Set) | Prepares the sheet row with the status: Approved, Rejected or Duplicate - blocked. |
| Log in Invoice Register (Google Sheets) | Adds the row to the **Invoices** tab. |
| Approved? (IF) | Only approved invoices go on to accounts. |
| Attach Invoice PDF (Code) | Brings the original PDF back so it can be attached. |
| Send to Accounts Team (Gmail) | Emails accounts a table of the invoice details with the PDF attached. |
| Confirm to Manager (Telegram) | Confirms the invoice was logged and sent to accounts. |
| Mark Email as Handled (Gmail) | Marks the invoice email as read, so it is never processed twice. |

### Sheet columns (Invoices tab)

| Column | Example |
|---|---|
| Received At | 2026-12-16 09:11 |
| Vendor | Bright Office Supplies Pvt Ltd |
| Vendor Email | billing@brightoffice.example |
| Invoice Number | BOS-2041 |
| Invoice Date | 2026-12-14 |
| Due Date | 2026-12-29 |
| Amount | 51188.4 |
| Currency | INR |
| Tax Amount | 7808.4 |
| Description | Office chairs and stationery delivered |
| Status | Approved / Rejected / Duplicate - blocked |
| Decided At | 2026-12-16 09:20 |
| Duplicate Of | BOS-2041, logged 2026-12-16 09:11 as Approved |
| Email Subject | Invoice BOS-2041 from Bright Office Supplies |
| Message ID | Gmail message ID (used for the duplicate check) |

### The approval request on Telegram

```
New invoice needs your approval

Vendor: Bright Office Supplies Pvt Ltd
Invoice no: BOS-2041
Amount: INR 51,188.40
Invoice date: 2026-12-14
Due date: 2026-12-29
For: Office chairs and stationery delivered
From: billing@brightoffice.example

Duplicate check: passed

[ Approve ]  [ Reject ]
```

### The duplicate alert

```
Duplicate invoice blocked

Vendor: Bright Office Supplies Pvt Ltd
Invoice no: BOS-2041
Amount: INR 51,188.40
Reason: Same vendor and same invoice number
Already in register: BOS-2041, logged 2026-12-16 09:11 as Approved

It was not sent for approval or payment.
```

---

## Prerequisites

- An n8n instance (self-hosted or n8n Cloud). For the Telegram approval buttons, n8n must be reachable over the internet (n8n Cloud and most self-hosted setups already are).
- A **Gmail OAuth2** credential (the inbox where invoices arrive, also used to email accounts).
- A **Telegram bot** (free, made with @BotFather) and the manager's Telegram chat ID.
- An **OpenAI API key**. Each invoice costs a small fraction of a rupee with `gpt-4.1-mini`.
- A **Google Sheets OAuth2** credential.

---

## Setup

### 1. Create the Google Sheet

Create a Google Sheet named `Invoice Register` with a tab named **Invoices** and this header row:

`Received At | Vendor | Vendor Email | Invoice Number | Invoice Date | Due Date | Amount | Currency | Tax Amount | Description | Status | Decided At | Duplicate Of | Email Subject | Message ID`

### 2. Create the Telegram bot and find the chat ID

1. In Telegram, open **@BotFather**, send `/newbot` and follow the steps. Copy the token.
2. In n8n, create a **Telegram API** credential with that token.
3. The manager opens the new bot and presses **Start**. To get their chat ID, they can message **@userinfobot**, which replies with their ID.

### 3. Import and connect the workflow

1. In n8n, go to **Workflows, then Import from File**, and choose `workflow.json` from this folder.
2. Select your Gmail credential in **New Invoice Email**, **Send to Accounts Team** and **Mark Email as Handled**.
3. Select your OpenAI credential in **OpenAI Model**.
4. In **Read Invoice Register** and **Log in Invoice Register**, select your Google Sheets credential and pick the `Invoice Register` sheet and the `Invoices` tab.
5. Select your Telegram credential in the three Telegram nodes.
6. Open **Your Settings** and fill in:
   - `managerTelegramChatId`: the manager's chat ID
   - `accountsTeamEmail`: where approved invoices should go
   - `companyName`: used to sign the email to accounts

### 4. Go live and test

1. Publish (activate) the workflow.
2. Email yourself a PDF invoice with "Invoice" in the subject, and leave it unread.
3. Within a minute the manager gets the approval request on Telegram. Tap **Approve**.
4. Check the sheet for the new row and the accounts inbox for the email with the PDF.
5. Send the same invoice again. This time the manager gets the "Duplicate invoice blocked" alert instead.

---

## Customization ideas

- **Approval limits:** Add an IF before the approval so invoices under, say, INR 5,000 are approved automatically and only bigger ones go to the manager.
- **Two-level approval:** Add a second Send and Wait step for the finance head when the amount is above a limit.
- **Reason for rejection:** Change the response type to "Free text" so the manager can type why an invoice was rejected, and email that reason to the vendor.
- **Slack, Teams or email instead of Telegram:** n8n has the same Send and Wait approval for Slack, Microsoft Teams, Gmail and Outlook.
- **Accounting software:** Replace or add to the Google Sheet with Zoho Books, Tally (through an API connector), QuickBooks or Xero.
- **Payment reminders:** Add a daily schedule that checks the sheet for approved invoices due in the next three days and reminds accounts.
- **Scanned invoices:** If vendors send scanned images, swap **Read PDF Text** for an OCR step or OpenAI's vision model.

---

## Notes

- The Gmail search used is `has:attachment filename:pdf (invoice OR bill) -subject:"Approved for payment"` on unread emails. The last part stops the workflow from picking up its own email to accounts when accounts uses the same inbox. Change it in the trigger, for example to only watch a label such as `Invoices` or a shared accounts address.
- If the manager does not answer within 48 hours, the invoice is logged as Rejected and is not sent to accounts. Change the wait time in **Ask Manager to Approve**.
- The duplicate check skips rows marked "Duplicate - blocked", so a blocked copy never blocks the original.
- The n8n attribution line is turned off in the Telegram messages and the email.
- AI can misread a badly formatted invoice, which is why a person approves every payment and sees the details before tapping Approve.

---

Follow the series on LinkedIn for a new n8n workflow every day for 30 days.
