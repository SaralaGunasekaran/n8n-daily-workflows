# Day 1: Daily Weather Alert on Telegram

Part of my **30-day n8n workflow series**, building one automation workflow every day.

## What it does
Every morning at **7:00 AM**, this workflow fetches the day's weather forecast for Chennai and sends it to Telegram automatically.

![Workflow screenshot](screenshot.png)

## Flow
```
Schedule Trigger  →  HTTP Request  →  Telegram
```

## Nodes used
| # | Node | What it does |
|---|------|--------------|
| 1 | **Schedule Trigger** | Starts the workflow every day at 7:00 AM (Asia/Kolkata) |
| 2 | **HTTP Request** | Gets the forecast from the free [Open-Meteo API](https://open-meteo.com/) (no API key needed) |
| 3 | **Telegram** | Sends the current temperature, max/min temperature and rain chance to my chat |

## Sample message
```
Good morning Sarala! Today's Chennai weather:

Now: 29.2°C
Max: 29.8°C
Min: 24.6°C
Rain chance: 0%

Have a great day!
```

## How to use this workflow
1. Download `workflow.json` from this folder.
2. In n8n, click **⋯ → Import from File** and select the file.
3. Open the **Telegram** node and add your own Telegram bot credential.
4. Replace `YOUR_CHAT_ID` with your Telegram chat ID.
5. In the **HTTP Request** node, change `latitude` and `longitude` in the URL to your city.
6. Check that the workflow timezone is correct (**⋯ → Settings → Timezone**).
7. Save and **Publish** the workflow.

## What I learned
- Every workflow starts with a **trigger**
- Calling any API with the **HTTP Request** node (GET + query parameters)
- Reading JSON arrays with `[0]`
- Using expressions like `{{ $json.daily.temperature_2m_max[0] }}`
- Why the workflow **timezone** matters for scheduled workflows

## Business use
The same pattern (**trigger → fetch data → send notification**) can be used for daily sales summaries, stock alerts or appointment reminders.

---
**Next:** [Day 2: Daily Motivational Quote](../day-02-motivational-quote)

*Built by Sarala Gunasekaran · [n8n](https://n8n.io) · 30-Day Automation Series*
