# Day 6: Rent Finder Bot on Telegram

Part of my **30-day n8n workflow series**.

Send a message like `/rent 2BHK under 25000 <your area>` to your own Telegram bot. This n8n workflow searches **MagicBricks, 99acres, NoBroker and Housing.com** at once, keeps only the rentals posted in the **last 7 days** that match your areas, BHK and budget, and sends them back to you in Telegram, grouped by area, with a link to each listing.

---

## The problem it solves

Looking for a rented house means opening four property sites, setting the same filters on each one, and scrolling through old listings that were rented out weeks ago. Good houses go fast, so the people who see new listings first get them.

This workflow does the searching for you:

- One Telegram message searches four sites at once.
- Only listings posted in the last 7 days are shown, newest first.
- Results are filtered by your areas, BHK and rent range.
- The same listing appearing twice is shown only once.
- Results come grouped by area, with rent, BHK, furnishing, posted date and the site name.

---

## How it works

```
Telegram message -> Read areas, BHK and budget -> "Searching..." reply -> Search MagicBricks, 99acres, NoBroker, Housing.com -> Keep last 7 days that match -> Results grouped by area in Telegram
```

### What to send

| Message | What it searches |
|---|---|
| `/rent Area 1, Area 2, Area 3` | Any rental in those areas of the default city |
| `/rent 2BHK under 25000 Area 1, Area 2` | 2 BHK, rent up to Rs 25,000 |
| `/rent 1BHK 12k-18k Area 1, Area 2` | 1 BHK, rent between Rs 12,000 and Rs 18,000 |
| `/rent Hyderabad: Area 1, Area 2 2BHK under 30k` | Another city (Chennai, Bangalore, Hyderabad...): write the city name and a colon first |

The default city is Chennai. Up to 6 areas per message. If no area is given, the bot replies with these examples.

### Example reply

```
Recent rentals (last 7 days)
Area 1, Area 2 (Chennai) | 2 BHK | up to Rs 25,000
Checked: MagicBricks 18 · 99acres 12 · NoBroker 20 · Housing.com 64

Area 1 (4 found)
1. 2 BHK Flat for Rent in Area 1
   Rs 22,000/month · 2 BHK · Semi-Furnished
   Posted 13 Dec, 6:40 PM · NoBroker
   https://www.nobroker.in/...
```

### Why Apify?

These property sites do not offer a public search API. [Apify](https://apify.com) runs ready-made tools ("actors") that read the public listings and return clean data. No login is used. This workflow uses:

- `parsebird/magicbricks-scraper` (MagicBricks)
- `thirdwatch/acres99-scraper` (99acres)
- `parsebird/nobroker-scraper` (NoBroker)
- `themineworks/housing-com-scraper` (Housing.com)

Each is called with Apify's `run-sync-get-dataset-items` endpoint, so n8n gets the listings back in a single HTTP request.

### Node by node

| Node | What it does |
|---|---|
| Telegram Message (Telegram Trigger) | Starts the workflow whenever someone messages the bot. |
| Parse Request (Code) | Reads the message and pulls out the city, areas, BHK and rent range. Understands `25000`, `25k`, `under 25k`, `12k-18k`, `Rs 20,000 to 30,000`. Default city is set here. |
| Areas Given? (IF) | If at least one area was found, it searches. If not, it sends the usage examples. |
| Send Usage Hint (Telegram) | Replies with example messages. |
| Send Searching Notice (Telegram) | Tells the user what it is searching for and that it takes 3-8 minutes. |
| MagicBricks / 99acres / NoBroker / Housing.com Search (HTTP Request) | Runs each Apify actor with the city, areas, BHK and budget (up to 30 results per site; Housing.com returns up to 100 city-wide results that are filtered by area later). If one site fails, the others still run. |
| Keep Recent & Format (Code) | Keeps listings in your areas posted in the last 7 days, applies BHK and rent filters, removes repeats, sorts newest first, groups by area (6 per area) and builds the message. Long results are split into several messages. |
| Send Results (Telegram) | Sends the results with HTML formatting and link previews turned off. |

---

## Prerequisites

- An n8n instance (self-hosted or n8n Cloud). Telegram triggers need a public HTTPS URL, which n8n Cloud and most hosted setups already have.
- A **Telegram bot**. Open Telegram, message [@BotFather](https://t.me/BotFather), send `/newbot` and copy the token.
- An **Apify** account and API token ([apify.com](https://apify.com), Settings, then API & Integrations). The free plan includes $5 of usage every month. Each search runs four actors with residential proxies, so check each actor's current price on its Apify page. You can disable any site node to save credit.

---

## Setup

1. **Import the workflow.** In n8n, go to Workflows, then Import from File, and choose `workflow.json` from this repo.
2. **Connect Telegram.** Open the Telegram Message node, create a Telegram credential with your bot token, and select the same credential in Send Searching Notice, Send Usage Hint and Send Results.
3. **Connect Apify.** Open MagicBricks Search, create a **Header Auth** credential with Name `Authorization` and Value `Bearer <your Apify token>`, and use the same credential in the other three search nodes.
4. **Set your city.** In Parse Request, change `DEFAULT_CITY = 'Chennai'` to your city.
5. **Activate the workflow.** A Telegram bot can only send messages to one active workflow, so use a bot that no other active workflow is listening to.
6. **Test it.** Send `/rent 2BHK under 25000 <your area>` to your bot. You get a "Searching..." reply right away and the results a few minutes later.

---

## Customization ideas

- **Change the time window:** Set `DAYS` in Keep Recent & Format to 3 for only the freshest listings, or 14 for more results.
- **More results per area:** Change `PER_AREA` in Keep Recent & Format.
- **Daily alerts:** Add a Schedule Trigger with your saved areas so the bot messages you every morning without being asked.
- **Save to a sheet:** Add a Google Sheets node to keep a shortlist and mark houses as Called, Visited or Rejected.
- **Buy instead of rent:** Change `searchMode` / `listingType` from `rent` to `buy` in the search nodes.
- **Share with a group:** Add the bot to a family or flatmates Telegram group so everyone sees the same results.

---

## Notes

- The Apify actors read public listings only and are maintained by third-party developers, so one can occasionally fail or change its output. The reply shows how many listings each site returned, or "failed".
- A search takes 3-8 minutes because four sites are searched one after another.
- Posted dates come from each site. A listing without a posted date is skipped.
- Use scraped data responsibly and for your own house search.

---

Follow the series on LinkedIn for a new n8n workflow every day for 30 days.
