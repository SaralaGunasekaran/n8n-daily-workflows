# Day 9: Customer Complaint Auto-Triage with Calming Reply

Part of my **30-day n8n workflow series**.

A customer emails a complaint. Within a minute, this n8n workflow reads it with AI, decides how urgent it is and how upset the customer is, creates a ticket with an owner and a reply deadline, and sends the customer a calm, personal apology in the same email thread. Every ticket is logged in a Google Sheet. Urgent or angry complaints ping the manager on Telegram straight away, and any ticket that is still not resolved after its deadline sends an escalation reminder.

---

## The problem it solves

Complaints land in a shared inbox next to everything else. An angry customer can wait hours for a first reply, and silence makes them angrier. Nobody knows which complaints are urgent, who owns them, or which ones have been forgotten until the customer posts a bad review.

This workflow fixes that:

- Every complaint gets a personal, calming reply within a minute, with a ticket number and a time by which the customer will hear back.
- AI sorts each complaint by category, urgency and mood, so the right team gets it.
- The manager hears about urgent and angry customers immediately, not at the end of the day.
- Every complaint has one row in one tracker, with an owner and a deadline.
- Nothing is forgotten: overdue tickets raise their own reminder.

---

## How it works

```
Complaint email -> AI triage -> Ticket with owner and deadline -> AI calming reply to customer -> Logged in Google Sheet -> Telegram alert if urgent or angry -> Escalation if overdue
```

### Part 1: Real time (checks Gmail every minute)

| Node | What it does |
|---|---|
| New Complaint Email (Gmail Trigger) | Checks the support inbox every minute for **unread** emails sent to the support address. |
| Your Settings (Set) | **The node you edit:** company name, manager's Telegram chat ID, reply time for each urgency level, and which team owns each category. |
| Clean Up Email (Code) | Pulls out the customer's name, email, subject and message, and drops quoted older replies. |
| AI Triages Complaint (Information Extractor + OpenAI) | Returns: is it really a complaint, customer's first name, category, urgency, mood, a one-line summary, what the customer wants, and any order number. |
| Only Real Complaints (Filter) | Skips spam, newsletters and thank-you notes, so they are not replied to. |
| Create Ticket (Set) | Creates a ticket ID such as `CMP-261217-A7B8`, picks the owner team from the category, and sets the reply time from the urgency. |
| AI Writes Calming Reply (Basic LLM Chain + OpenAI) | Writes a 90 to 140 word reply that names the customer's exact problem, apologises without excuses, gives the ticket number, the team and the reply time. If the customer is angry, it acknowledges the frustration directly. It never promises refunds or compensation. |
| Send Calming Reply (Gmail) | Replies **in the same email thread**, so the customer sees it under their own message. |
| Build Tracker Row (Set) | Prepares the sheet row, including whether the reply was sent. |
| Log in Complaint Tracker (Google Sheets) | Adds the ticket to the **Tickets** tab with Status = Open. |
| Mark Email as Handled (Gmail) | Marks the email as read, so it is never processed twice. |
| Urgent or Angry? (IF) | High urgency **or** angry customer goes to the manager alert. |
| Alert Manager on Telegram (Telegram) | Sends the ticket summary to the manager's phone. |

### Part 2: Escalation check (every 30 minutes)

| Node | What it does |
|---|---|
| Every 30 Minutes (Schedule) | Runs the check. |
| Escalation Settings (Set) | Manager's Telegram chat ID for reminders. |
| Read Complaint Tracker (Google Sheets) | Reads every ticket. |
| Find Overdue Tickets (Code) | Finds tickets that are past their **Respond By** time, are not **Resolved**, and have not been escalated yet. |
| Send Escalation Reminder (Telegram) | Tells the manager which ticket is late, by how many hours, and who owns it. |
| Mark as Escalated (Google Sheets) | Fills in **Escalated At**, so each ticket is escalated only once. |

### Reply time by urgency (editable)

| Urgency | When AI picks it | Reply within |
|---|---|---|
| High | Money lost, business stopped, legal or social media threat, safety issue, repeat complaint | 4 hours |
| Medium | A clear problem that needs action soon | 24 hours |
| Low | Minor issue or feedback | 48 hours |

### Owner team by category (editable)

| Category | Team |
|---|---|
| Delivery | Logistics team |
| Billing, Refund | Accounts team |
| Product quality | Quality team |
| Service, Other | Customer success team |
| Technical | Tech support team |

### Example from my test

The customer wrote:

> I ordered 20 office chairs (order ORD-4512) on 2 December and was promised delivery by 10 December. It is now 17 December and nothing has arrived. I have called your helpline twice and nobody calls back. My new office opens on Monday... If the chairs are not delivered by Friday I want a full refund and I will be posting a review about this.

AI triage: Category **Delivery**, Urgency **High**, Mood **Angry**, wants "delivery or refund", order ref ORD-4512, owner Logistics team, reply within 4 hours.

The reply the customer got, a few seconds later:

```
Hi Priya,

I'm very sorry for the delay in delivering your order of 20 chairs and for the
frustration caused by the lack of updates and callbacks. We completely understand
how important it is for your office to be ready on time, and we sincerely
apologise for the inconvenience this has caused.

Your ticket number CMP-261217-A7B8 is now with our Logistics team, who are
actively looking into this. We have noted your request for either delivery or a refund, and you can expect to hear back
from us within the next 4 hours.

Thank you for your patience, and we are committed to resolving this as quickly
as possible.

Warm regards,
Sarven Consulting Solutions Customer Support
```

The manager's Telegram alert:

```
Urgent complaint: CMP-261217-A7B8

Customer: Priya Menon (priya.menon@example.com)
Category: Delivery
Urgency: High  |  Mood: Angry
Issue: Order of 20 chairs delayed past promised delivery date
Wants: delivery or refund
Order ref: ORD-4512
Assigned to: Logistics team
Respond by: 2026-12-17 12:53

Apology email sent: Yes
```

And if nobody marks it Resolved by 12:53:

```
ESCALATION: response time missed

Ticket: CMP-261217-A7B8
Customer: Priya Menon (priya.menon@example.com)
Issue: Order of 20 chairs delayed past promised delivery date
Urgency: High  |  Mood: Angry
Assigned to: Logistics team
Status: Open
Open for: 5 hours (1 h past the promised time)

Please follow up today and set Status to Resolved in the Complaint Tracker when done.
```

### Sheet columns (Tickets tab)

`Ticket ID | Received At | Customer Name | Customer Email | Subject | Category | Urgency | Sentiment | Summary | Customer Wants | Order Ref | Assigned To | Respond By | Status | Apology Sent | Escalated At | Message ID`

Status is a dropdown: **Open**, **In progress**, **Resolved**. The team changes it as they work. Anything not Resolved by **Respond By** gets escalated.

---

## Prerequisites

- An n8n instance (self-hosted or n8n Cloud).
- A **Gmail OAuth2** credential for the support inbox.
- An **OpenAI API key**. Two short calls per complaint with `gpt-4.1-mini` cost a fraction of a rupee.
- A **Google Sheets OAuth2** credential.
- A **Telegram bot** (free, made with @BotFather) and the manager's Telegram chat ID.

---

## Setup

### 1. Create the Google Sheet

Create a Google Sheet named `Complaint Tracker` with a tab named **Tickets** and the header row shown above. Optionally add a dropdown on the Status column with Open, In progress and Resolved.

### 2. Create the Telegram bot and find the chat ID

1. In Telegram, open **@BotFather**, send `/newbot` and follow the steps. Copy the token.
2. In n8n, create a **Telegram API** credential with that token.
3. The manager opens the new bot and presses **Start**. To get their chat ID, they can message **@userinfobot**.

### 3. Import and connect the workflow

1. In n8n, go to **Workflows, then Import from File**, and choose `workflow.json` from this folder.
2. Select your Gmail credential in **New Complaint Email**, **Send Calming Reply** and **Mark Email as Handled**.
3. Select your OpenAI credential in **Triage Model** and **Reply Writer Model**.
4. In **Log in Complaint Tracker**, **Read Complaint Tracker** and **Mark as Escalated**, select your Google Sheets credential and pick the `Complaint Tracker` sheet and the `Tickets` tab.
5. Select your Telegram credential in **Alert Manager on Telegram** and **Send Escalation Reminder**.
6. Open **New Complaint Email** and change the search to your support address, for example `to:support@yourcompany.com`.
7. Open **Your Settings** and **Escalation Settings** and fill in your company name, the manager's chat ID, reply times and teams.

### 4. Go live and test

1. Publish (activate) the workflow.
2. From another email account, send an annoyed email to your support address.
3. Within a minute you get a calm reply in the same thread, a new row in the sheet, and (if it was urgent or angry) a Telegram alert.

**Tip for a personal Gmail demo:** Gmail delivers `yourname+support@gmail.com` to your normal inbox. Point the trigger at that address and send complaints to it, so the workflow ignores the rest of your email.

---

## Customization ideas

- **Approve before sending for angry customers:** Put a Telegram Send and Wait step before the reply for Angry tickets, so the manager can read the AI draft and tap Approve first.
- **Look up the order:** Before the AI writes the reply, fetch the order status from your store (Shopify, WooCommerce or your own database) so the reply can say "your order is out for delivery today".
- **Website form or WhatsApp:** Swap the Gmail trigger for an n8n Form, a website webhook or WhatsApp, and keep the rest.
- **Helpdesk instead of a sheet:** Create the ticket in Freshdesk, Zoho Desk, Jira Service Management or HubSpot.
- **Route to team inboxes:** Email or Slack each team directly from the category.
- **Weekly report:** Add a schedule that counts tickets by category and mood and emails the trend to management.
- **Languages:** Tell the reply writer to answer in the customer's own language.

---

## Notes

- The reply is sent before the ticket is logged. If sending fails, the ticket is still logged with **Apology Sent = Failed**, so a person can reply by hand.
- Emails that AI decides are not complaints are left unread in the inbox for a person to check.
- The escalation check sends one reminder per ticket. Clear **Escalated At** to get another.
- Times use India Standard Time. Change the workflow timezone and `Asia/Kolkata` in the expressions for another region.
- The n8n attribution line is turned off in the email and Telegram messages.

---

Follow the series on LinkedIn for a new n8n workflow every day for 30 days.
