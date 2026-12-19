# Day 11 HR Onboarding: test report

Tested 19 Dec 2026 on a self-hosted n8n (timezone Asia/Kolkata). Test people are fictional and marked "(test)" in the sheet. Every test ran end to end with real Gmail, Calendar, Sheets, Telegram and OpenAI calls.

**Result: 25 of 25 passed, after one bug and two rule gaps were fixed during testing.**

## Workflow 1: New Hire Intake & Plan

| # | Case | Input | Expected | Result |
|---|------|-------|----------|--------|
| 1 | Invalid details | 1-letter name, bad email, 7-digit phone, manager = buddy, Saturday joining date | All 5 errors shown together, nothing saved | Pass |
| 2 | Happy path | Engineering hire joining Mon 4 Jan 2027 | Employee ID, 17 tasks (HR 5, IT 3, Finance 1, Manager 5, Buddy 1, Employee 2), AI welcome email, 2 Meet invites, IT and manager emails, sheet row, Telegram summary | Pass |
| 3 | Duplicate | Same email again in mixed case with a trailing space | Blocked, "already being onboarded" page, Telegram note | Pass |
| 4 | Short notice | Sales hire joining Tue 22 Dec (3 days) | Only Sales and All tasks (7). Past-due tasks due today and marked "Short notice" | Pass |
| 5 | Laptop not needed (live form) | Remote Finance hire, laptop "Not needed" | 15 tasks, laptop task skipped | Pass |

## Workflow 2: Joining Documents (live form posts)

| # | Case | Expected | Result |
|---|------|----------|--------|
| 6 | Unknown employee ID | "Link not recognised" | Pass |
| 7 | Valid upload, 5 files | Files emailed to HR as attachments, docs status "Submitted - to verify", documents task marked Done, Telegram, confirmation email | Pass |
| 8 | Same person uploads again | "Documents already received", nothing changed | Pass |
| 9 | 6 MB file, bad phone, name not matching the offer | All 3 errors shown, nothing sent | Pass |

## Workflow 3: Daily Tracker & Task Done

Seeded employees: one who joined 8 days ago, one joining the next business day with documents pending, one Withdrawn, plus overdue tasks.

| # | Case | Expected | Result |
|---|------|----------|--------|
| 10 | Owner reminders | One email per owner, overdue first, with Mark done links | Pass |
| 11 | Evening before joining | Day 1 checklist email with a red documents warning | Pass |
| 12 | Document chaser | Reminder to the short-notice joiner with documents pending | Pass |
| 13 | Day 7 check-in | Survey email to the person who joined 8 days ago | Pass |
| 14 | Status change | Pre-boarding changes to Active after the joining date | Pass |
| 15 | HR digest | Telegram list: joining soon, documents missing, tasks overdue 2+ days | Pass |
| 16 | Withdrawn hire | No emails and not in the digest | Pass |
| 17 | Run twice in a row | Second run sends no repeat check-in and makes no row changes | Pass (after fix 2) |
| 18 | Mark done: "Verify documents" | Task Done and Docs status Verified | Pass |
| 19 | Mark done: same link again | "Already marked done" | Pass |
| 20 | Mark done: unknown task | "Task not found" | Pass |
| 21 | Mark done: normal task with a note | Done, note saved | Pass |

## Workflow 4: Check-in Survey & AI Risk Alert

| # | Case | Expected | Result |
|---|------|----------|--------|
| 22 | Negative Day 7 (ratings 1-2, no tools, asks for HR call) | Risk High, sentiment Negative, URGENT Telegram to HR, "HR will contact you" page | Pass |
| 23 | Same milestone again | "Already submitted" | Pass |
| 24 | Invalid milestone (Day 999) | "Link not recognised" | Pass |
| 25 | Positive Day 30 | Risk Low, sentiment Positive, normal Telegram | Pass |

## Bugs found and fixed

1. **Check-in sent twice**: the new "Check-ins sent" column could not be added because the Employees tab was out of columns, so the daily run did not save its progress and a second run repeated the Day 7 survey. Fixed by expanding the grid first. Test 17 then passed. The setup workflow now creates this column from the start.
2. **Rules tightened during the build**: any Pre-boarding row now turns Active on or after the joining date, and the laptop task is skipped when HR picks "Not needed" (tests 5 and 14).

## Known limits

- Public holidays are not skipped when due dates are set (only weekends are).
- A short-notice joiner can get both the task reminder and the document chaser for the same documents on one day.
- The error alert workflow is wired up but was not triggered on purpose during testing.
