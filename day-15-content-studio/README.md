# Day 15: Content Repurposing Studio (n8n)

Day 15 of my 30-day n8n workflow series. Give it one video (a file or a link), one blog link or plain text. It prepares **a LinkedIn post, a reel script, a carousel and a newsletter**, lets you review them on one page, and publishes each one at its scheduled time after you approve it.

```
One video, blog or text -> AI brief -> four drafts -> automatic checks -> you review and approve -> scheduled publishing
```

![Review page](review-page.png)

## The problem

A good video or blog takes hours to make and is often posted only once. Rewriting it for LinkedIn, reels, carousels and email is slow, so it rarely happens. Copying it into a chat tool helps, but you still have to check facts, keep track of versions and remember to post.

## Workflows

| # | File | Starts with | What it does |
|---|------|-------------|--------------|
| 0 | `00-setup-run-once.json` | Run by hand, once | Creates the "Content Studio" sheet with the tabs Sources, Content and Subscribers |
| 1 | `01-one-source-to-four-drafts.json` | Form `/form/content-studio-new` (n8n login needed) | Reads the source, writes the four drafts, checks them, plans the dates and sends the review link |
| 2 | `02-review-edit-and-schedule.json` | Private review link | Shows the drafts. You can edit, approve, skip or ask the AI for a rewrite |
| 3 | `03-scheduled-publisher.json` | Every 10 minutes, and the unsubscribe link | Publishes the next approved piece that is due |
| 4 | `04-error-alert.json` | When workflow 1, 2 or 3 fails | Sends a Telegram message with the step and the reason |

## How each part works

**1. Source.** A video or audio file up to 25 MB is transcribed. A blog link is opened and cleaned. Text is used as it is. A video link works like this:

| Video link | Works? |
|------------|--------|
| Google Drive or Dropbox | Yes, when it is shared with "Anyone with the link" and is up to 25 MB |
| Direct link to a file, such as `https://example.com/talk.mp4` | Yes, up to 25 MB |
| YouTube | Optional. Needs a Google Gemini key, see below. Public videos only |
| Instagram, Facebook, TikTok, Vimeo, LinkedIn, X, Loom, OneDrive | No. The form asks for the file or the transcript instead |

**2. Writing.** The first AI step makes a brief: key message, main points and facts. The second writes all four pieces from the brief and the source.

**3. Checks in plain code.** The AI does not mark its own work. Code checks the length, hashtags and slide limits, and looks for numbers, quotes and links that are not in the source. An AI editor gets one chance to fix a problem. Anything left is shown as a warning on the review page.

**4. Review.** Each piece has its own text boxes, date and time. You can also write a note such as "shorter, start with the customer story" and get a new version.

**5. Publishing.**

| Piece | What happens at the scheduled time |
|-------|------------------------------------|
| LinkedIn post | Sent to your Telegram, ready to copy. Automatic posting is optional, see below |
| Reel script | Sent to your Telegram with scene timings and the caption |
| Carousel | Made into a branded PDF and sent to your Telegram, ready to upload as a LinkedIn document |
| Newsletter | Emailed through Gmail to every Active subscriber, once each, with a personal unsubscribe link |

By default the pieces go out on separate weekdays: LinkedIn 9:30 AM, reel 6:00 PM, carousel 9:30 AM, newsletter 10:00 AM (India time). You can change the times in Settings, or for one piece on the review page.

## Setup

1. Import `00-setup-run-once.json`, select your Google Sheets credential, run it once and copy the ID of the new spreadsheet.
2. Import files 01 to 04. Select your credentials: OpenAI, Google Sheets, Gmail and Telegram.
3. Replace `YOUR_CONTENT_STUDIO_SHEET_ID` in every Google Sheets node.
4. Fill in the settings nodes: **Settings** (workflow 1), **Studio Settings** (workflow 2) and **Publisher Settings** (workflow 3). They hold the brand name, your n8n URL and the Telegram chat ID. Also set the chat ID in **Telegram Alert** (workflow 4).
5. Publish workflow 4, then select it as the error workflow in the settings of workflows 1, 2 and 3.
6. Publish workflows 1, 2 and 3.
7. Add subscribers to the Subscribers tab: Email, Name and Status `Active`. Add only people who agreed to get your emails. Leave Token and Last Sent empty.

### Optional: read YouTube links

1. Create an API key in [Google AI Studio](https://aistudio.google.com/apikey).
2. In n8n, create a **Google Gemini** credential with that key.
3. In workflow 1, open **Read YouTube Video**, select the credential, switch the node on and publish the workflow.

Gemini writes detailed notes of what is said, and the drafts are made from those notes. I have not tested this step yet. Use videos that you own or have permission to reuse.

### Optional: post on LinkedIn automatically

1. Create a LinkedIn credential in n8n.
2. In workflow 3, open **Post on LinkedIn (optional)**, select the credential and your profile, and switch the node on.
3. In **Publisher Settings**, set `auto_post_linkedin` to `true`.

I have not tested this part with a real LinkedIn account. It covers the text post only. The carousel PDF still needs a manual upload.

## Edge cases handled

- **Source:** video link that is not shared, folder or channel link instead of one video, a Google Drive download limit, wrong file type, file too large, no clear speech, page that does not open, private or internal links, fewer than 120 words.
- **Review:** page opened in two tabs, time in the past, empty text, wrong link, piece already published.
- **Publishing:** a piece is marked Publishing before it is sent, so it is not sent twice. One piece goes out per run.
- **Newsletter:** duplicate rows get one email, an unsubscribed address stays out even if it has another Active row, and no Active subscribers is reported as a failure.
- **Google Sheets limits:** steps wait and try again when Google reports too many requests.

## Good to know

- The number check finds numbers that are not in the source. It cannot tell when a correct number is used for the wrong thing, so please read each piece before you approve it.
- The new content form asks for your n8n login, because each use costs OpenAI credits. To let someone without an n8n account use it, change Authentication in the **New Content Form** node to Basic Auth and create a username and password for them.
- Anyone who has a review link can edit and approve those four pieces. Keep it private.
- One newsletter goes to at most 300 people (`max_emails`). Gmail also has its own daily sending limit.
- If a run stops midway, the piece stays on Publishing and you get an alert. Check whether it went out before you set it back to Scheduled.

## Tested

See `test-report.md` for every case, the problems found and what was not tested.

## Other uses for the same pattern

- Teachers: one class recording into notes, a quiz and a parent update
- HR teams: one policy into an email, a short FAQ and a poster text
- Businesses: one customer story into a case study, a post and a sales email
- Event teams: one talk into a summary, short clips and a thank-you email
