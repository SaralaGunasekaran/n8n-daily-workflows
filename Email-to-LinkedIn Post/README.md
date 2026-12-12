# Day 4: Email-to-LinkedIn Post Automation with AI and Human Approval

Part of my **30-day n8n workflow series**.

Send yourself one email that says what you want to post and when. This n8n workflow writes the LinkedIn post, creates a matching poster image, emails you a preview to approve, and publishes it to your LinkedIn profile at the time you asked for. Nothing goes live without your approval.

---

## The problem it solves

Posting on LinkedIn regularly matters for professionals, founders and educators, but every post takes time: thinking of the wording, designing an image, remembering to post at the right hour. Most people either skip posting or fully hand it to AI tools that publish without a human check.

This workflow keeps you in control while removing the busy work:

- You describe the post in plain language, from any device, by email.
- AI writes the post and the poster.
- You approve, ask for changes, or reject it from your inbox.
- It posts automatically at your chosen time and sends you the live link.

---

## How it works

```
Gmail trigger ("New LinkedIn Request")
   -> Mark email as read
   -> AI: understand the request (topic, time, notes)
   -> AI: write the LinkedIn post + image prompt
   -> AI: generate poster image
   -> Email: draft preview with poster attached
   -> Email: approval form (Approve / Modify / Reject)
        Approve -> wait until scheduled time -> post to LinkedIn -> email the live link
        Modify  -> send your changes back to the writer -> new draft -> approval again
        Reject  -> email a cancellation notice
```

### Node by node

**1. Understand the request**

| Node | What it does |
|---|---|
| New Post Request Email (Gmail Trigger) | Checks Gmail every minute for unread emails with the subject `New LinkedIn Request`. |
| Mark Request As Read | Marks the email as read so it is not picked up twice. |
| Understand Request (AI Agent + Parse Model + Request Format) | Reads the email body (English, Tamil or Tanglish) and extracts three fields: `topic`, `scheduledTime` (ISO 8601, IST, resolving words like "tomorrow evening"), and `notes` (tone, length, hashtags). If no time is given, it uses the current time. |
| Initial Context (Set) | Stores the topic, time, notes and the sender's email address for the rest of the workflow. |

**2. Create the draft**

| Node | What it does |
|---|---|
| Write LinkedIn Post (AI Agent + Writer Model + Post Format) | Acts as a LinkedIn ghostwriter: strong hook, short paragraphs, 1-3 takeaways, a closing question, 3-5 hashtags, under 1,300 characters. Also returns an `imagePrompt` for the poster. On a revision, it receives the previous draft and your requested changes. |
| Generate Poster (OpenAI Image) | Creates a 1024x1024 poster from the image prompt with `gpt-image-1-mini`. |
| Email Draft Preview (Gmail) | Emails you the post text, the scheduled time in IST, and the poster as an attachment. |

**3. Approval**

| Node | What it does |
|---|---|
| Ask For Approval (Gmail, Send and Wait) | Sends an email with a Respond button. The form has a Decision dropdown (Approve / Modify / Reject) and a Changes text box. The workflow pauses until you answer. |
| Route Decision (Switch) | Sends the run down one of three paths based on your answer. |
| Modify Context (Set) | On Modify, passes your changes and the previous draft back to Write LinkedIn Post, which creates a new draft and asks for approval again. |
| Email Rejected Notice (Gmail) | On Reject, confirms the post was cancelled. |

**4. Publish**

| Node | What it does |
|---|---|
| Wait Until Scheduled Time (Wait) | Pauses until the time you asked for. |
| Get My LinkedIn ID (HTTP Request) | Calls `https://api.linkedin.com/v2/userinfo` to get your LinkedIn member ID. |
| Attach Poster & Text (Set) | Combines the approved post text with the poster image. |
| Post to LinkedIn (LinkedIn) | Publishes the post with the image, visibility Public. |
| Email Posted Confirmation (Gmail) | Emails you the link to the live post. |

---

## Prerequisites

- An n8n instance (self-hosted or n8n Cloud). Self-hosted needs a public URL so the approval form link in the email works.
- **Gmail OAuth2** credential (trigger, preview, approval and notification emails).
- **OpenAI API** credential (text with `gpt-5-mini`, images with `gpt-image-1-mini`). Image generation is billed per image.
- **LinkedIn OAuth2** credential with permission to post on your behalf (`openid`, `profile`, `w_member_social`).

---

## Setup

1. **Import the workflow.** In n8n, go to Workflows, then Import from File, and choose the JSON file from this repo.
2. **Connect Gmail.** Open any Gmail node, create or select a Gmail OAuth2 credential, and apply it to all Gmail nodes (trigger, Mark Request As Read, Email Draft Preview, Ask For Approval, Email Rejected Notice, Email Posted Confirmation).
3. **Connect OpenAI.** Add your OpenAI API key to Parse Model, Writer Model and Generate Poster.
4. **Connect LinkedIn.** Create a LinkedIn OAuth2 credential (you need a LinkedIn developer app with the "Sign In with LinkedIn using OpenID Connect" and "Share on LinkedIn" products). Apply it to Get My LinkedIn ID and Post to LinkedIn.
5. **Check the time zone.** The workflow uses IST (Asia/Kolkata). If you are elsewhere, change the time zone in the Understand Request prompt and in Email Draft Preview.
6. **Activate the workflow.**
7. **Test it.** Email yourself with the subject `New LinkedIn Request` and a body like:

   > Tomorrow 10am post about how small teams can save 5 hours a week with automation. Keep it short.

   Within a minute you will get a preview email and an approval email. Click Respond and choose Approve, Modify or Reject.

---

## Customization ideas

- **Your voice:** Edit the Write LinkedIn Post system message with your tone, signature phrases or a few sample posts.
- **Brand colours:** Change the image prompt instructions to use your brand colours and style.
- **Different channel:** Swap the LinkedIn node for X, Facebook Pages, Instagram or a company page.
- **Different inbox:** Replace the Gmail trigger with Outlook, Telegram, Slack or a form.
- **Team approval:** Send the approval email to a manager or marketing lead instead of yourself.
- **Content log:** Add a Google Sheets node after posting to keep a record of every post and its link.
- **Text only:** Remove Generate Poster and post text without an image to reduce cost.

---

## Notes

- Only emails with the exact subject `New LinkedIn Request` from your connected Gmail are processed.
- The workflow waits for your approval with no time limit. A run that waits for the scheduled time also stays paused in n8n until then.
- Review AI-generated content before approving. You stay responsible for what is published.

---

Follow the series on LinkedIn for a new n8n workflow every day for 30 days.
