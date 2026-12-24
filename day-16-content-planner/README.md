# Day 16: Trend to Content Planner (n8n)

Day 16 of my 30-day n8n workflow series. Every morning it **finds what is trending in your field, turns the best trends into post ideas, and fills your weekly content calendar**. You approve the ideas on one private page.

```
Trending news -> score out of 100 -> AI post ideas -> fact check -> you approve -> weekly content calendar
```

![Planner page](planner-page.png)

## The problem

Most small businesses do not fail at writing. They fail at deciding what to write. Someone has to check the news every day, judge what matters to customers, think of an angle and keep a calendar. When work gets busy, posting stops.

## Workflows

| # | File | Starts with | What it does |
|---|------|-------------|--------------|
| 0 | `00-setup-run-once.json` | Run by hand, once | Creates the "Content Planner" sheet and a private key for your page |
| 1 | `01-trends-to-post-ideas.json` | Every day at 7:30 AM, or a button on the page | Finds and scores trends, plans posts for the open slots, sends a Telegram message |
| 2 | `02-planner-page.json` | Your private planner link | Shows the calendar. You approve, edit, move or skip ideas |
| 3 | `03-error-alert.json` | When workflow 1 or 2 fails | Sends a Telegram message with the step and the reason |

## How each part works

**1. Trends.** It reads Google Trends, Google News, Bing News, Hacker News and Google search suggestions. All are free and need no API key. Headlines about the same story are joined. Press releases, share price news and "top 10" lists are removed.

**2. Score.** Plain code gives every story a score out of 100, so you can see why it was chosen.

| Points | What is measured |
|--------|------------------|
| 30 | How fresh the news is |
| 25 | How many sources report it |
| 20 | How well it fits your topics |
| 15 | Public interest: Google searches or Hacker News points |
| 10 | Whether there is a direct link to the article |

**3. Ideas.** The AI picks trends that suit your audience, opens the articles and plans one post for each open slot: title, first line, angle, points to cover, facts from the source, and a reminder to add your own example.

**4. Fact check.** A second AI step compares each idea with its source and removes claims the source does not support. Then plain code looks for numbers that are not in the source. If something is unclear, or an article could not be opened, the idea shows "Please check".

**5. Planner page.** Approve, edit, change the date or format, move to the idea bank, skip, or ask for another angle such as "make it for school owners". You can also add your own idea.

**6. Calendar.** Only open slots are filled. If the week is full, a few new ideas go to the idea bank. A story already used in the last 30 days is not suggested again.

## The Google Sheet

| Tab | What it holds |
|-----|---------------|
| Settings | Brand, audience, topics, what to avoid, country, days to plan ahead |
| Weekly Plan | Your posting days, times and formats |
| Calendar | Every idea with its date, status, score, source and facts |
| Trend Log | The top trends of each run with their scores |

You can change topics and posting days in the sheet, without opening n8n.

## Setup

1. Import `00-setup-run-once.json`, select your Google Sheets credential, run it once and copy the ID of the new spreadsheet.
2. Open the sheet. Fill in the Settings and Weekly Plan tabs. Keep the page key private.
3. Import files 01, 02 and 03. Select your credentials: Google Sheets, OpenAI and Telegram.
4. Fill in **Settings** (workflow 1) and **Page Settings** (workflow 2): sheet ID, your n8n URL and, in workflow 1, your Telegram chat ID. Set the chat ID in **Telegram Alert** (workflow 3) too.
5. Replace `YOUR_CONTENT_PLANNER_SHEET_ID` in the Google Sheets nodes of workflows 1 and 2.
6. In workflow 2, open **Start Workflow 1** and select workflow 1.
7. Publish workflow 3 and select it as the error workflow in the settings of workflows 1 and 2.
8. Publish workflows 1 and 2, then run workflow 1 once. The planner link arrives on Telegram.

**Optional:** paste the form link of the Day 15 Content Repurposing Studio in Settings. An approved idea then gets a button that opens the studio with the plan already filled in. Without it, the planner works on its own.

## Edge cases handled

- One source is down: the others are used, and the message says which one did not answer.
- The page is open in two tabs: an old tab cannot overwrite a newer change.
- Two ideas at the same time, a date in the past, or an empty title: nothing is saved and the page says why.
- The search button is pressed twice: the second search is stopped for five minutes.
- A wrong page link shows nothing private.

## Good to know

- The planner does not publish posts. It plans them, and you decide.
- The fact check reduces mistakes, it does not remove them. Read the source before you post.
- Some news sites do not allow their page to be opened. Those ideas use only the headline and are marked.
- Google search suggestions show what people type, not how many people search for it.
- Anyone with the planner link can edit the calendar. To change the link, change the page key in Settings.

## Tested

See `test-report.md` for every case, the problems found and what was not tested.

## Other uses for the same pattern

- Coaching institutes: exam news into student updates
- HR teams: labour law and hiring news into a weekly brief
- Shops: seasonal searches into offer ideas
- Consultants: industry news into client newsletters
