
# Day 2: Daily Motivational Quote on Telegram

Part of my **30-day n8n workflow series**, building one automation workflow every day.

## What it does
Every morning at **7:05 AM**, this workflow fetches a random motivational quote and sends it to Telegram automatically.

![Workflow screenshot](screenshot.png)

## Flow
```
Schedule Trigger  →  HTTP Request  →  Edit Fields  →  Telegram
```

## Nodes used
| # | Node | What it does |
|---|------|--------------|
| 1 | **Schedule Trigger** | Starts the workflow every day at 7:05 AM (Asia/Kolkata) |
| 2 | **HTTP Request** | Gets a random quote from the free [ZenQuotes API](https://zenquotes.io/) |
| 3 | **Edit Fields (Set)** | Keeps only the quote and author, renaming `q` → `quote` and `a` → `author` |
| 4 | **Telegram** | Sends the quote and author to my chat |

## Sample message
```
Good morning Sarala! Here is your quote for today:

"If you don't like something change it; if you can't change it,
change the way you think about it."
– Mary Engelbreit

Quotes provided by ZenQuotes.io
```

## How to use this workflow
1. Download `workflow.json` from this folder.
2. In n8n, click **⋯ → Import from File** and select the file.
3. Open the **Telegram** node and add your own Telegram bot credential.
4. Replace `YOUR_CHAT_ID` with your Telegram chat ID.
5. Save and **Publish** the workflow.

## What I learned
- The **Edit Fields (Set)** node is used to choose and rename fields
- Turning off **Include Other Input Fields** removes data you don't need
- Field names in expressions must match **exactly**: my first test sent an empty message because I used `{{ $json.quote }}` while the field was still called `q`
- Checking each node's **INPUT and OUTPUT** panels is the fastest way to debug
- **Duplicating** a workflow saves time by reusing nodes and credentials

## Business use
Businesses can use the same pattern to send daily tips, offers or updates to customers automatically.

## Credits
Quotes provided by [ZenQuotes.io](https://zenquotes.io/)

---
**Previous:** [Day 1: Daily Weather Alert](../day-01-weather-alert) · **Next:** Day 3: Form Responses to Google Sheet *(coming soon)*

*Built by Sarala Gunasekaran · [n8n](https://n8n.io) · 30-Day Automation Series*
