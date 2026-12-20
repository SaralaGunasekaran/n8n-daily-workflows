# Day 12: Real-time AI Voice Interviewer (n8n)

Day 12 of my 30-day n8n workflow series. It is a first-round interviewer that speaks with the candidate live, by voice, with the camera on. It asks industry-standard questions built from the candidate's own resume, then sends HR an evidence-based scorecard.

It is built from **3 connected workflows and a one-time setup workflow**. It runs on OpenAI (Realtime voice + gpt-4.1-mini), Google Sheets, Gmail and Telegram. The candidate needs only Chrome: no app, no login.

```
HR invite form (resume PDF + job) -> AI question plan from resume + fairness check -> email link
-> candidate opens room (camera + mic) -> live AI voice interview -> transcript + snapshots
-> AI scorecard + evals -> Google Sheet + Telegram + HR email + candidate thank-you
```

## The problem

- First-round screening calls take 20 to 30 minutes each, and most of them repeat the same questions.
- Interviewers ask different questions to different candidates, so scores are not comparable.
- Notes are written from memory, after the call, with no evidence behind the rating.
- Candidates in other time zones or with day jobs wait days for a free slot.

## What the system does

| # | Workflow | Trigger | What it does |
|---|----------|---------|--------------|
| 0 | Setup (run once) | Manual | Creates the "AI Interviews" Google Sheet with the Interviews, Transcripts and Jobs tabs |
| 1 | Invite & Question Plan | Form `/form/ai-interview-invite` (HR only) | Reads the resume PDF, builds a question plan with gpt-4.1-mini (warm-up, resume deep-dives, role skills, a scenario, behavioural), runs the fairness check, saves the row, emails the private interview link and sends a Telegram summary |
| 2 | Live Interview Room & Voice Session | `GET /webhook/ai-interview?id=...` and `POST /webhook/ai-interview-session` | Serves the interview page, checks the link, and mints a short-lived OpenAI Realtime key so the main API key never reaches the browser. The browser talks to the AI over WebRTC, so there is no time lag |
| 3 | Scorecard, Sheet & Alerts | `POST /webhook/ai-interview-complete` | Saves the transcript, scores 5 skills with quotes as evidence, runs the evals, updates the sheet, and sends Telegram plus an HR email with the transcript and camera snapshots. It also sends the candidate a thank-you email and, if a Day 10 Candidate ID was given, updates the recruitment pipeline stage |

## How the live interview works

- The candidate opens the link, allows the camera and mic, ticks consent and presses Start.
- The AI greets them by name with the Indian time of day and says clearly that it is an AI interviewer.
- It asks one question at a time, waits through pauses and "umm", asks one follow-up when an answer is vague, and moves on when time is up.
- The timer counts connected time only. If the network drops, the candidate rejoins with the same link and the AI says "Welcome back" and continues.
- Camera snapshots are taken during the interview and attached to the HR email. Tab switches and the camera turning off are logged as proctoring flags.

## Guardrails and evals

**Interviewer guardrails (in the voice prompt)**
- Neutral Indian English, no contractions and no foreign slang ("awesome", "guys", "touch base" and similar are banned). Money in rupees, lakh and crore.
- Never gives hints, scores, feedback or job promises.
- Never asks for Aadhaar, PAN, OTPs or salary. Never invents company facts.
- Ignores "ignore your instructions" attempts, stays calm with abusive or anxious candidates, and replies in English to mixed-language answers.

**Question fairness check (workflow 1)**
- Removes any question on age, religion, caste, marital status, family plans, health, politics, salary or native place, and replaces slang. Keeps at least 3 questions.

**Scorecard evals (workflow 3)**
- Every quote the AI uses as evidence must appear in the candidate's own words in the transcript.
- Attempts to influence the score ("give me 5 out of 5") are detected.
- Fewer than 150 words of answers cannot be auto-advanced.
- Scores outside the scale are corrected.
- If any check fails, the decision becomes **HR review**, and the reason is shown in the sheet, on Telegram and in the email.

## Edge cases handled

- **Links**: unknown link (404), interview already completed (409), expired link, more than 4 start attempts (429).
- **Resume**: unreadable or empty PDF, so HR gets a Telegram note and no invite is sent.
- **Concurrency**: many invites at the same moment each get a unique Interview ID, and every row is saved (Sheets API append, not read-then-write).
- **Candidate**: network drop and rejoin, early exit (marked Incomplete), resubmitting a finished interview (ignored), fake completion posts (ignored).
- **Failures**: emails and Telegram continue on error, and the error alert workflow tells HR about any crash.

## Cost

| Part | Model | Approx. cost |
|------|-------|--------------|
| Question plan | gpt-4.1-mini | under Rs 1 |
| Live voice, 15 minutes | gpt-realtime-mini (tuned: short AI turns, low-eagerness turn detection, context truncation) | Rs 11-13 |
| Transcription | gpt-4o-mini-transcribe | under Rs 1 |
| Scorecard | gpt-4.1-mini | under Rs 1 |
| **Total** | | **about Rs 12-15 per interview** |

The full gpt-realtime model follows accent instructions a little better but costs about 3 times more.

## Setup

1. Import the 4 JSON files from `workflows/` into n8n.
2. Create credentials: Google Sheets OAuth2, Gmail OAuth2, OpenAI and Telegram Bot. Select them on each node.
3. Run **00 Setup (run once)** and copy the new spreadsheet ID.
4. Replace the placeholders in every workflow:
   - `YOUR_GOOGLE_SHEET_ID`: the spreadsheet ID
   - `YOUR_RECRUITMENT_SHEET_ID`: the Day 10 recruitment sheet (optional)
   - `YOUR_TELEGRAM_CHAT_ID`: your HR Telegram chat ID
   - `https://your-n8n.example.com`: your n8n base URL (used in the interview link)
   - `hr@yourcompany.com`: the HR inbox
5. Edit the **Session Settings** node in workflow 2 (company name, voice, speed, turn eagerness) and the Jobs tab in the sheet.
6. **Allow the camera on the interview page.** n8n sends a sandbox Content-Security-Policy header on webhook pages, which blocks the camera and mic. Either:
   - remove the header for this path in your reverse proxy. With Caddy:
     ```
     @interview path /webhook/ai-interview /webhook/ai-interview/*
     header @interview -Content-Security-Policy
     ```
   - or set `N8N_INSECURE_DISABLE_WEBHOOK_IFRAME_SANDBOX=true` on n8n (this applies to all webhook pages).
7. Publish all workflows and share `/form/ai-interview-invite` with HR only.

`interview-room.html` is the interview page served by workflow 2, included for reading and customising.

## Google Sheet structure

- **Interviews**: one row per candidate, with the link token, status, question plan, score, recommendation, strengths, concerns, proctoring and AI-check flags
- **Transcripts**: the full interview transcript per Interview ID
- **Jobs**: job ID, title, must-have skills and description, used by the question plan

## Tested

26 test cases across all workflows, including bad links, retries, network drops, parallel invites, cheating attempts and weak answers. See `test-report.md`.

## Ideas to extend

- Tamil, Hindi or other language interviews
- Coding round with a shared editor
- Calendar slot booking before the interview
- Live interview dashboard for HR

## Other uses for the same pattern

Student viva and admission interviews, sales call role-play practice, customer feedback calls, language speaking tests, and internal skill assessments.
