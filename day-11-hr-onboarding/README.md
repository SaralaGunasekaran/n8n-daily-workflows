# Day 11: HR Employee Onboarding System (n8n)

Day 11 of my 30-day n8n workflow series. It is a full employee onboarding system built from **4 connected workflows, a one-time setup workflow and an error alert**. It runs on Google Sheets, Gmail, Google Calendar, Telegram and OpenAI.

HR fills in one form. After that the system runs the whole journey on its own, from the offer being accepted to the 90-day probation review.

```
HR form -> validate + duplicate check -> employee record -> dated checklist (HR, IT, Finance, Manager, Buddy, Employee)
-> AI welcome email + Day 1 invites -> document upload -> daily reminders and escalation -> Day 7/30/60/90 check-ins -> AI risk alert to HR
```

## The problem

In most small and mid-size companies, onboarding lives in someone's head or in a spreadsheet nobody updates:

- IT finds out about the new joiner on Day 1, so there is no laptop and no login.
- Documents are chased over WhatsApp, and nobody knows what is still missing.
- Managers forget the first-week plan and the Day 7 check-in.
- Unhappy new joiners leave in the first 90 days, and HR finds out at the exit interview.

## What the system does

| # | Workflow | Trigger | What it does |
|---|----------|---------|--------------|
| 0 | Setup (run once) | Manual | Creates the "Employee Onboarding" Google Sheet with 4 tabs, all the headers and a 19-step checklist template |
| 1 | New Hire Intake & Plan | Form `/form/new-hire` (HR only) | Checks the details, blocks duplicates, creates the employee ID, builds a dated task plan from the template, writes an AI welcome email, books the Day 1 orientation and the manager 1:1 (Google Meet), emails IT and the manager/buddy, sends a Telegram summary |
| 2 | Joining Documents | Form `/form/onboarding-documents?employee_id=...` (link in the welcome email) | New joiner uploads 5 documents. Checks the file type, the size (max 5 MB), that all 5 files are there and that the name matches, emails the files to HR as attachments, updates the sheet, marks the task done |
| 3 | Daily Tracker & Task Done | Every weekday 9 AM, plus form `/form/onboarding-task-done?task_id=...` | One reminder email per owner with one-click **Mark done** links, a note the evening before joining, document chasers, Day 7/30/60/90 check-in surveys, status changes (Pre-boarding -> Active -> Onboarding complete) and a Telegram digest for HR with overdue escalations |
| 4 | Check-in Survey & AI Risk Alert | Form `/form/onboarding-checkin?employee_id=...&milestone=Day%207` | Short pulse survey. AI reads the answers for sentiment and early-attrition risk. The final risk is the higher of the AI's view and fixed rules. HR gets the Telegram alert, never the manager |
| 5 | Error Alert | Error trigger | Telegram message to HR if any onboarding workflow fails |

### The checklist template (editable in the sheet)

| When | Owner | Task |
|------|-------|------|
| Day -7 | HR | Offer pack, policy handbook, joining instructions |
| Day -5 | Employee | Submit pre-boarding documents |
| Day -3 | HR / IT | Verify documents and start background check / Create work email, Slack, HRMS |
| Day -2 | IT / Finance / Manager | Laptop / Payroll and bank details / First-week plan and 30-60-90 goals |
| Day -1 | Manager | Announce the new joiner to the team |
| Day 0 | IT (by department) / Buddy / HR | Engineering, Sales or Marketing tool access / Welcome call and lunch / Orientation |
| Day 1 | HR | ID card, PF, ESI, insurance |
| Day 7 | Employee / Manager | POSH and infosec training / Week 1 check-in |
| Day 30, 60, 90 | Manager / HR / Manager | 30-day review / 60-day HR check-in / Probation review and confirmation |

Rules the planner follows:
- A task that falls on a weekend moves earlier if it is a before-joining task and later if it is an after-joining task.
- On short notice, past-due tasks are due today and marked "Short notice: due today".
- Department-specific tasks only go to that department.
- The laptop task is skipped when HR picks "Laptop: Not needed".

## Edge cases handled

- **Bad input**: invalid emails, a phone number with the wrong digit count, a manager who is also the buddy, a new hire listed as their own manager, a joining date in the past, more than 180 days ahead or on a weekend. All errors are shown together and nothing is saved.
- **Duplicates**: the same personal email cannot be onboarded twice, even with different case or extra spaces. HR gets a Telegram note.
- **Documents**: unknown link, repeat upload, file over 5 MB, wrong file type, missing files, name that does not match the offer, invalid emergency phone.
- **Tracker**: does not chase Withdrawn or completed employees. Sends each check-in survey only once (the "Check-ins sent" column), with a 4-day catch-up window if a weekday run is missed.
- **Mark done links**: unknown task, task already done. Marking "Verify documents" done also sets Docs status to Verified.
- **Check-ins**: unknown employee, invalid milestone, repeat answer for the same milestone. Harassment or safety mentions are always High risk and go to HR, not the manager.
- **Failures**: emails, calendar and Telegram steps continue on error so one outage does not stop onboarding. The Telegram summary says if the calendar invite failed, and any crash triggers the error alert.

## Setup

1. Import all 6 JSON files from `workflows/` into n8n.
2. Create credentials: Google Sheets OAuth2, Gmail OAuth2, Google Calendar OAuth2, OpenAI and Telegram Bot. Select them on each node.
3. Run **00 Setup (run once)**. Copy the new spreadsheet ID from its output.
4. Replace the placeholders in every workflow:
   - `YOUR_GOOGLE_SHEET_ID`: the spreadsheet ID
   - `YOUR_TELEGRAM_CHAT_ID`: your HR Telegram chat ID
   - `https://your-n8n.example.com`: your n8n base URL (used in form links)
   - `hr@yourcompany.com`, `it@yourcompany.com`, `finance@yourcompany.com`: your team inboxes (also the calendar in the two Calendar nodes)
5. Edit the **Settings** node in workflow 1: company name, work email domain, reporting, orientation and 1:1 times. Edit **Tracker Settings** in workflow 3: escalation days and reporting time.
6. Optional: in the sheet, add a Status dropdown (Pre-boarding, Active, Onboarding complete, Withdrawn) and freeze the header rows.
7. Set **05 Error Alert** as the error workflow in the settings of workflows 1 to 4, then publish all of them.
8. Share `/form/new-hire` with HR only. The other links are sent automatically.

To stop the tracker chasing someone (offer withdrawn), set their Status to **Withdrawn** in the Employees tab.

## Google Sheet structure

- **Employees**: one row per hire, with status, docs status, emergency contact, last check-in, sentiment, risk level and check-ins sent
- **Tasks**: one row per task, with owner email, due date, status, completed at and completion note
- **Checklist Template**: the editable master checklist (Task, Category, Owner role, Day offset, Department)
- **Check-ins**: every survey answer, with AI sentiment, risk, summary and suggested action

## Tested

25 test cases across all workflows, including bad input, duplicates, short notice, oversized files, repeat submissions, idempotent daily runs and negative feedback. See `test-report.md`.

## Ideas to extend

- Public holiday calendar for due dates
- Slack or Teams instead of Telegram
- E-sign for the offer letter, and HRMS or payroll API instead of email to Finance
- Offboarding workflow using the same task engine

## Other uses for the same pattern

Client onboarding for agencies, student admission onboarding for institutes, vendor onboarding for procurement, and franchise or new-store launch checklists.
