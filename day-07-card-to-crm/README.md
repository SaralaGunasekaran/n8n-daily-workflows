# Day 7: Business Card to CRM with Telegram and AI

Part of my **30-day n8n workflow series**.

Send a photo of a visiting card to your own Telegram bot. This n8n workflow reads the card with AI, saves the contact as a new row in a Google Sheet (your simple CRM), sends the person a short "great meeting you" email, and replies in Telegram with everything it saved. It takes seconds, right from your phone, while you are still at the event.

---

## The problem it solves

Business cards from events, meetings and expos end up in a pocket or a drawer. Typing them into a sheet is boring, so most are never entered and the follow-up never happens. The people you meet forget you within days.

This workflow fixes that:

- One photo is all it takes. No typing.
- Every contact is saved in one Google Sheet with a Status column you can track (New, Contacted, Meeting, Won).
- The contact gets a polite follow-up email the same minute, from your own Gmail.
- A caption like "Chennai Startup Meetup" is saved as where you met and used in the email.

---

## How it works

```
Photo of card sent to Telegram bot -> AI reads the card -> New row in Google Sheet CRM -> "Great meeting you" email -> Telegram reply with what was saved
```

### Node by node

| Node | What it does |
|---|---|
| Telegram Trigger | Starts the workflow when you send a message to your bot. |
| Is it a photo? (IF) | Photos go on. Any other message gets a short "how to use" reply. |
| Reply: Reading Card (Telegram) | Tells you the card is being read, so you know it is working. |
| Download Card Photo (Telegram) | Downloads the largest size of the photo you sent. |
| Read Card with AI (OpenAI, Analyze Image) | Reads the card with a vision model (`gpt-4.1-mini`) and returns name, designation, company, phone, email, website, address and other details as JSON. |
| Clean Card Details (Code) | Tidies the AI answer: removes extra spaces, checks the email is valid, picks the first name (skipping Dr., Mr., Ms.), adds the date and time in IST, and keeps your photo caption as a note. |
| Your Business Details (Set) | **The only node you edit:** your business name, your name, your phone (optional) and whether to send the follow-up email. |
| Is it a business card? (IF) | If the photo is not a card (or is unreadable), the bot asks for a clearer photo instead of saving junk. |
| Save Contact to CRM Sheet (Google Sheets) | Adds one row to the **Contacts** tab with Status `New`. |
| Send follow-up email? (IF) | Only sends when the card has a valid email and the email switch is on. |
| Nice-to-Meet-You Email (Gmail) | Sends a short personal email from your Gmail. |
| Reply: Saved to CRM (Telegram) | Sends you a summary of the saved contact and whether the email went out. |

### Sheet columns (Contacts tab)

| Column | Example |
|---|---|
| Saved At | 14-Dec-2026 10:30 AM |
| Name | Priya Kumar |
| Designation | Marketing Manager |
| Company | Bright Foods Pvt Ltd |
| Phone | +91 98765 43210 |
| Email | priya@brightfoods.in |
| Website | www.brightfoods.in |
| Address | 12 Anna Salai, Chennai 600002 |
| Met At / Notes | Chennai Startup Meetup (your photo caption) |
| Other Details | Second email, LinkedIn, GST number and so on |
| Follow-up Email | Sent 14-Dec-2026 10:30 AM / No email on card / Not sent |
| Status | New (update it yourself) |

### The reply you get in Telegram

```
Saved to your CRM

Name: Priya Kumar
Designation: Marketing Manager
Company: Bright Foods Pvt Ltd
Phone: +91 98765 43210
Email: priya@brightfoods.in
Website: www.brightfoods.in
Address: 12 Anna Salai, Chennai 600002
Met at: Chennai Startup Meetup

Follow-up email: sent to priya@brightfoods.in
```

### The email the contact receives

> **Subject:** Great meeting you, Priya
>
> Hi Priya,
>
> It was a pleasure meeting you at Chennai Startup Meetup, and thank you for sharing your card.
>
> I would be glad to stay in touch. If there is ever anything Sarven Consulting Solutions can help Bright Foods Pvt Ltd with, simply reply to this email.
>
> Best regards,
> Your Name
> Sarven Consulting Solutions

---

## Prerequisites

- An n8n instance (self-hosted or n8n Cloud).
- A **Telegram** account (to create a free bot).
- An **OpenAI API key** (each card costs a small fraction of a rupee with `gpt-4.1-mini`).
- A **Google Sheets OAuth2** credential and a **Gmail OAuth2** credential in n8n.

---

## Setup

### 1. Create the Telegram bot (2 minutes)

1. In Telegram, open **@BotFather** and send `/newbot`.
2. Give it a name (for example `Card to CRM`) and a username ending in `bot`.
3. Copy the token BotFather sends you.
4. In n8n, create a **Telegram API** credential and paste the token.

Note: a Telegram bot can only be connected to one active workflow with a Telegram Trigger. Use a new bot for this workflow.

### 2. Create the Google Sheet

Create a Google Sheet named `Business Card CRM` with a tab named **Contacts** and this header row:

`Saved At | Name | Designation | Company | Phone | Email | Website | Address | Met At / Notes | Other Details | Follow-up Email | Status`

### 3. Import and connect the workflow

1. In n8n, go to **Workflows, then Import from File**, and choose `workflow.json` from this folder.
2. Select your Telegram credential in the Telegram Trigger and in every Telegram reply node.
3. Open **Read Card with AI** and select your OpenAI credential.
4. Open **Save Contact to CRM Sheet**, select your Google Sheets credential, and pick the `Business Card CRM` sheet and the `Contacts` tab.
5. Open **Nice-to-Meet-You Email** and select your Gmail credential. The email is sent from this Gmail address, so replies come straight to you.
6. Open **Your Business Details** and fill in:
   - `businessName`: your business name
   - `yourName`: your name, used to sign the email
   - `yourPhone`: optional, added under your name in the email
   - `sendFollowUpEmail`: `true` to send the email, `false` to only save contacts

### 4. Go live and test

1. Publish (activate) the workflow.
2. Open your bot in Telegram and send a photo of a visiting card. Add a caption with the event name if you like.
3. Within a few seconds you get the "Saved to your CRM" reply, the row appears in the sheet, and the contact gets the email.

Tip: test the first time with your own card or a colleague's, so the first email goes to someone you know.

---

## Customization ideas

- **Keep the bot private:** In the Telegram Trigger, add your Telegram user ID under **Restrict to User IDs**, so only you can add contacts.
- **Review before sending:** Turn `sendFollowUpEmail` off and send follow-ups yourself, or add a Telegram "Send / Skip" button before the email.
- **Avoid duplicates:** Use **Append or Update** on the Email column instead of Append, so scanning the same card twice updates the row.
- **Use a real CRM:** Replace Google Sheets with HubSpot, Zoho CRM, Pipedrive or Airtable. n8n has nodes for all of them.
- **WhatsApp hello:** Add a WhatsApp template message to the phone number on the card.
- **Team version:** Add the bot to a Telegram group so the whole sales team can scan cards into one sheet, with the sender's name in a new column.
- **Other documents:** Change the AI prompt to read receipts, invoices, registration forms or enquiry slips.

---

## Notes

- Photos must be sent as a **photo**, not as a file. Clear, well-lit photos taken straight on work best.
- Phone numbers are saved as text, so `+91` and leading zeros are kept.
- If the card has no valid email, the contact is still saved and the bot tells you no email was sent.
- The n8n attribution line is turned off in the email and in the Telegram replies.
- Only send follow-up emails to people who gave you their card, and use their details only for that business relationship.

---

Follow the series on LinkedIn for a new n8n workflow every day for 30 days.
