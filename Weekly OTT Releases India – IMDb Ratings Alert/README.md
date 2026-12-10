# Weekly OTT Releases India – IMDb Ratings Alert

An n8n workflow that sends a weekly Telegram alert listing the new movies released on Indian OTT platforms, with their IMDb ratings, sorted best first.

![Workflow screenshot](screenshot.png)

## What it does
Every **Friday at 6:00 PM (IST)**, the workflow:
1. Finds movies released on OTT in India in the last 7 days
2. Identifies the streaming platform for each movie
3. Adds the IMDb rating and vote count from IMDb's official dataset
4. Sorts the list by rating and sends it to Telegram

**Platforms covered:** Netflix, Amazon Prime Video, JioHotstar, Zee5, SonyLIV, Sun NXT, Aha

## Sample message
```
New on OTT this week (India)
03 Dec – 10 Dec 2026

1. Bouma (Malayalam)
    Amazon Prime Video  |  On OTT from 10 Dec 2026
    IMDb 8.4/10 (1,280 votes)

2. Scene (Tamil)
    Netflix  |  On OTT from 04 Dec 2026
    IMDb 7.9/10 (9,295 votes)

3. Orijinal (Malayalam)
    Amazon Prime Video  |  On OTT from 03 Dec 2026
    IMDb 6.3/10 (1,175 votes)
```

## Flow
```
Schedule Trigger
  → TMDB: This Week's OTT Movies
  → Split Out
  → Loop Over Movies ──► TMDB Details → Prepare Movie ──┐
        ▲                                                │
        └────────────────────────────────────────────────┘
  → (when all movies are done)
  → Download IMDb Ratings → Unzip Ratings File → Add IMDb Ratings (Code)
  → Sort by IMDb Rating → Combine Movies → Send to Telegram
```

## Nodes used
| # | Node | Purpose |
|---|------|---------|
| 1 | **Schedule Trigger** | Runs every Friday at 6:00 PM |
| 2
