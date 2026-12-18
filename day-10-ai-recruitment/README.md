# Day 10: AI Recruitment Pipeline (main workflow + 3 sub-workflows)

Part of my **30-day n8n workflow series**.

A candidate applies through a short form and uploads a PDF resume. AI reads the resume against the job description, gives it a score out of 100 and lists the matched and missing skills. Every candidate lands in one Google Sheet and HR gets a Telegram summary. Strong candidates get an interview invite straight away and book their own slot. They only ever see times when the interviewer's Google Calendar is free, and the booking creates a Google Calendar event with a Meet link. When the interview ends, the panel gets a Telegram message with a short feedback form: Hire, Next round or Reject. Next round sends the candidate a booking link for the next interview, for as many rounds as you need. Hire or Reject makes AI write a warm offer or a respectful rejection. A candidate who applies twice for the same job is caught before the AI runs. Candidates who don't pass screening also get a kind reply, so nobody is left waiting.

This is a bigger build than earlier days: **four connected workflows** that work as one hiring system.

---

## The problem it solves

One job post brings in hundreds of resumes. HR reads each one by hand, chases candidates on email to fix a time, waits days for panel feedback, and good candidates accept another offer while they wait. Many applicants never hear back at all.

This pipeline fixes that:

- Every resume is read and scored against the actual job description within a minute.
- All candidates sit in one ranked sheet with a clear stage, so nothing is lost in an inbox.
- Duplicate applications are caught, so the same person is never scored or emailed twice.
- Shortlisted candidates book their own interview, and only free slots on the interviewer's calendar are shown. No email back-and-forth and no double bookings.
- Multiple interview rounds (technical, manager, HR) run on the same flow.
- The panel gives feedback from their phone the moment the interview ends.
- Every applicant gets a reply: an offer, or a polite and specific rejection.

---

## How it works

```
Application form -> Duplicate check -> AI resume score -> Ranked sheet -> Interview invite -> Free-slot booking on Google Calendar -> Telegram feedback (Hire / Next round / Reject) -> AI offer or rejection email
```

### Workflow 1 (main): Resume Intake & AI Screening

| Node | What it does |
|---|---|
| Job Application Form (n8n Form) | Public form: full name, email, phone, position (dropdown) and resume (PDF). |
| Extract Resume Text | Pulls the text out of the PDF (first 5 pages). |
| Applicant and Settings (Set) | **The node you edit:** invite threshold (75), reject threshold (50), HR Telegram chat ID, booking form URL, company name. Also cleans up the form fields. |
| Check Duplicate Application (Google Sheets) | Looks in the **Candidates** tab for the same email (any capitals) and the same Job ID. |
| Already Applied? (IF) | Yes: the candidate gets a short "we already have your application" email, HR gets a one-line Telegram note, and the run stops. No AI cost and no second row. No: carry on. |
| Get Job Description (Google Sheets) | Reads the job title, description, must-have skills and minimum experience from the **Jobs** tab. |
| AI Resume Screening (Information Extractor + OpenAI) | Scores the fit from 0 to 100 with a fixed rubric and returns matched skills, missing skills, years of experience, a two-line summary and the candidate's key strength. It is told to ignore name, gender, age, religion, caste, marital status, photo and location. |
| Candidate Record (Set) | Builds the sheet row with a Candidate ID such as `CAND-261218213005` and the stage. |
| Save to Candidates Sheet (Google Sheets) | Adds the candidate to the **Candidates** tab. Values are saved as plain text, so a phone number like +91 98xxx is not read as a formula. |
| Telegram Summary to HR | Name, score, experience, matched and missing skills, summary and next step. |
| Route by Score (Switch) | 75 or more: invite. Below 50: polite rejection. 50 to 74: stays as "Hold for HR review". |
| Send Interview Invite (Gmail) | Invite email with a personal booking link (`/form/interview-booking?candidate_id=...`). |
| Send AI Rejection Email (Execute Sub-workflow) | Calls workflow 4 with decision = Reject, stage = Screening. |

### Workflow 2 (sub): Interview Booking (free slots only)

| Node | What it does |
|---|---|
| Interview Booking Form (n8n Form, page 1) | The candidate picks a date. The Candidate ID comes in hidden from the invite link. |
| Booking Details and Settings (Set) | **The node you edit:** slot times, interview length (45 minutes), minimum notice (2 hours), **round_calendars** (which interviewer's calendar to use for round 1, 2, 3), booking form URL, HR Telegram chat ID, company name. |
| Find Candidate (Google Sheets) + Candidate and Round (Set) | Looks up the candidate and the round they are on, and picks that round's interviewer calendar. |
| Get Interviewer's Events (Google Calendar) | Reads every event on the interviewer's calendar for that day. |
| Find Free Slots (Code) | Drops any slot that overlaps an event or is too soon. |
| Pick a Free Slot (n8n Form, page 2) | Shows only the free slots in a dropdown. If the day is fully booked, the candidate sees a "pick another date" link instead. |
| Double-check Slot Is Free (Google Calendar) | Checks once more just before booking, in case someone else took it a moment ago. |
| Create Interview with Meet Link (Google Calendar) | Creates "Interview Round N: name - role" on the interviewer's calendar, invites the candidate and attaches a Google Meet link. |
| Mark Interview Scheduled (Google Sheets) | Stage, round, interview time and Meet link go into the sheet. |
| Send Interview Confirmation (Gmail) | Round, date, time and Meet link to the candidate. |
| Start Panel Feedback (Execute Sub-workflow) | Starts workflow 3 in the background, so the candidate sees the confirmation page straight away. |
| Booked Page (Form ending) | "Your interview is booked" with the date and time. |

### Workflow 3 (sub): Panel Feedback & Next Round

| Node | What it does |
|---|---|
| Interview Booked (Execute Workflow Trigger) | Receives the candidate, the round and the interview end time from workflow 2. |
| Wait Until Interview Ends (Wait) | Sleeps until the interview is over. |
| Ask Panel for Feedback (Telegram, send and wait) | The panel gets a Telegram message with a **Give feedback** button that opens a short form: rating 1 to 5, **Hire / Next round / Reject**, comments. |
| Panel Feedback + Save Panel Feedback | Saves the answers. Comments from every round are kept together, such as "Round 1 (4 - Strong, Next round): ..." then "Round 2 (...)". |
| Next Round? (IF) | Next round: the Round number goes up by one and the candidate gets an email with a link to book the next interview (which uses that round's interviewer calendar). Hire or Reject: calls workflow 4. |

### Workflow 4 (sub): AI Offer or Rejection Email

| Node | What it does |
|---|---|
| Decision Request (Execute Workflow Trigger) | Receives the candidate, the decision and the stage reached. |
| Company Settings (Set) | Company name, signature and the next steps to promise in an offer. |
| AI Writes Decision Email (Information Extractor + OpenAI) | Offer: congratulates, names what impressed the team, explains next steps, never mentions salary. Rejection: thanks them, says no kindly, names one genuine strength, never mentions scores or missing skills, invites them to apply again. |
| Send Decision Email (Gmail) | Sends it from your Gmail. |
| Update Candidate Decision (Google Sheets) | Decision, final stage and the time the email was sent. |

### Candidate stages in the sheet

| Stage | Meaning |
|---|---|
| Invited | Scored 75 or more, invite with booking link sent |
| Hold for HR review | Scored 50 to 74, HR decides |
| Not shortlisted / Rejected | Scored below 50, polite rejection sent |
| Round N interview scheduled | Slot booked, calendar event with Meet link created |
| Round N feedback: Hire / Next round / Reject | Panel submitted the Telegram form |
| Invited to Round N | Next round chosen, booking link sent |
| Offer sent / Rejected | Final AI email sent |

---

## Google Sheet setup

Create one spreadsheet called **Recruitment Pipeline** with two tabs.

**Jobs** (one row per open role):

| Job ID | Title | Description | Must-have skills | Min experience | Status |
|---|---|---|---|---|---|
| JOB-101 | Data Analyst | ... | SQL, Power BI, Excel | 2 | Open |

**Candidates** (header row only, the workflows fill it):

`Candidate ID | Applied At | Name | Email | Phone | Job ID | Job Title | Score | Matched skills | Missing skills | Experience yrs | AI summary | Key strength | Stage | Interview time | Meet link | Panel rating | Recommendation | Panel comments | Decision | Decision email sent | Round`

Sort the Candidates tab by Score to get your ranked shortlist. The **Round** column starts at 1 and goes up each time the panel chooses Next round.

---

## Setup

1. Import the four JSON files into n8n in this order: `workflow-4-decision-email.json`, `workflow-3-panel-feedback.json`, `workflow-2-interview-booking.json`, `workflow-1-intake-screening.json`.
2. Open each **Execute Sub-workflow** node and pick the workflow it should call (IDs change on import): workflow 1 calls 4, workflow 2 calls 3, workflow 3 calls 4.
3. Create these credentials and select them on the nodes:
   - Gmail OAuth2
   - Google Sheets OAuth2
   - Google Calendar OAuth2
   - OpenAI API key
   - Telegram bot token (from @BotFather)
4. In every Google Sheets node, select your **Recruitment Pipeline** spreadsheet (search for `YOUR_GOOGLE_SHEET_ID` to find them).
5. Edit the settings nodes: **Applicant and Settings** (workflow 1), **Booking Details and Settings** (workflow 2) and **Company Settings** (workflow 4). Put in your Telegram chat ID, company name, the production URL of the booking form, and the interviewer calendar for each round in `round_calendars`, for example `{"1": "tech.lead@yourcompany.com", "2": "manager@yourcompany.com", "3": "hr@yourcompany.com"}`. Your Google Calendar credential must be able to see those calendars (share them with the account).
6. Edit the **Position** dropdown in the application form so it matches the Job IDs in your Jobs tab.
7. Publish (activate) all four workflows. Share the production URL of the **Job Application Form** on your careers page or job post.

Your n8n must be reachable over public HTTPS, because candidates open the forms and the panel opens the Telegram feedback form.

---

## Ideas to extend it

- Pull applications from a careers inbox with a Gmail Trigger instead of a form.
- Let the candidate reschedule from the confirmation email.
- Send a WhatsApp reminder to the candidate an hour before the interview.
- Weekly hiring report on Telegram: applicants, shortlisted, offers, time to hire.

---

## Where else this pattern works

- **Corporate HR teams:** campus hiring, internal job postings, contract staffing.
- **Small business owners:** hiring shop staff, drivers and sales executives without an HR team.
- **Education platforms and institutes:** faculty hiring, trainer onboarding, student admissions with interviews.
- **Recruitment agencies:** screening for many clients from one pipeline.
- Any approval process that has a score, a meeting and a final decision.

---

**Tools:** n8n, OpenAI, Google Sheets, Google Calendar, Gmail, Telegram Bot.
