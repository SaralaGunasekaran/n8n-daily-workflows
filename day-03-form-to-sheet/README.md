# Day 3: Form Responses to Google Sheet

Part of my **30-day n8n workflow series**, building one automation workflow every day.

## What it does
A **Course Enquiry Form** built with n8n. Every time someone submits it, their details are saved as a new row in Google Sheets automatically.

![Workflow screenshot](screenshot.png)

## Flow
```
n8n Form Trigger  →  Google Sheets (Append Row)
```

## Nodes used
| # | Node | What it does |
|---|------|--------------|
| 1 | **n8n Form Trigger** | Creates a hosted form (Name, Email, Phone, Course, Message) and starts the workflow on each submission |
| 2 | **Google Sheets** | Appends each response as a new row in the sheet |

## Google Sheet setup
Create a sheet with these headers in **row 1**:

| Submitted At | Name | Email | Phone | Course | Message |
|---|---|---|---|---|---|

## How to use this workflow
1. Download `workflow.json` from this folder.
2. In n8n, click **⋯ → Import from File** and select the file.
3. Create your Google Sheet with the headers above.
4. Open the **Google Sheets** node → add your Google credential → replace `YOUR_GOOGLE_SHEET_URL` with your sheet's URL.
5. Save and **Publish**, then share the form's **Production URL**.

## Google OAuth setup (the tricky part)
1. Google Cloud Console → configure the **OAuth consent screen** (External) and add yourself as a **test user**.
2. Enable **Google Sheets API** and **Google Drive API**.
3. Create an **OAuth client ID** of type **Web application** (not Desktop).
4. Add n8n's **OAuth Redirect URL** under *Authorized redirect URIs*.
5. Paste the Client ID and Secret into n8n → **Sign in with Google** → tick all permissions.

## Errors I fixed
| Error | Cause | Fix |
|---|---|---|
| `redirect_uri_mismatch` | Used a **Desktop** client | Created a **Web application** client and added the redirect URL |
| `403 – The caller does not have permission` | Drive API not enabled / list blocked | Enabled **Google Drive API** and selected the document **By URL** |
| `No columns found` | Headers not read | Made sure headers are in **row 1** of the correct tab |

## What I learned
- The **n8n Form Trigger** builds a form without Google Forms
- **Test URL vs Production URL** for forms and webhooks
- How to set up **Google OAuth** for n8n step by step
- Reading error messages carefully leads to the fix

## Business use
Enquiry forms, event registrations, feedback collection and lead capture.

---
**Previous:** [Day 2: Daily Motivational Quote](../day-02-motivational-quote) · **Next:** Day 4: Welcome Email for New Sheet Rows *(coming soon)*

*Built by Sarala Gunasekaran · [n8n](https://n8n.io) · 30-Day Automation Series*
