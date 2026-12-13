# Day 5: Daily Job Search to Google Sheets

Part of my **30-day n8n workflow series**.

Every morning at 9:00 AM, this n8n workflow searches **LinkedIn** and **Naukri** directly for new jobs matching the roles you choose. Each new job goes into a Google Sheet with a clickable apply link, so you open one sheet with your coffee and start applying.

---

## The problem it solves

Job searching means opening the same five portals every day, typing the same titles, scrolling past jobs you already saw, and hoping you didn't miss the one posted yesterday. Early applicants get noticed first, but checking every site daily takes time most people don't have.

This workflow does the daily checking for you:

- You list the roles and locations you want in a Google Sheet.
- Every morning it searches LinkedIn and Naukri for each role.
- It keeps only fresh jobs: LinkedIn jobs from the last 24 hours and Naukri jobs from the last 3 days.
- It drops off-topic jobs and jobs in the wrong city.
- It never adds the same job twice, and a job found on both portals becomes one row.
- Every job gets an "Apply on LinkedIn" or "Apply on Naukri" link that opens the job page.

---

## How it works

```
Every day 9 AM IST
   -> Read job titles and locations (Settings tab)
   -> Keep active searches
   -> Search LinkedIn (Apify)  +  Search Naukri (Apify)      [LinkedIn last 24 hours, Naukri last 3 days, top 10 each]
   -> Put both lists in the same format and combine them
   -> Keep relevant jobs in the right city, merge repeats
   -> Skip jobs already added on earlier days
   -> Add new jobs to the Jobs tab with a clickable apply link
```

### Why Apify?

LinkedIn and Naukri do not offer a public job search API. [Apify](https://apify.com) runs ready-made tools ("actors") that read the public job listings on each portal and return clean data. No login is used, so your own LinkedIn and Naukri accounts are never involved. This workflow uses:

- [LinkedIn Jobs Scraper](https://apify.com/curious_coder/linkedin-jobs-scraper) (`curious_coder/linkedin-jobs-scraper`), filter "Past 24 hours"
- [Naukri Jobs Scraper](https://apify.com/valig/naukri-jobs-scraper) (`valig/naukri-jobs-scraper`), freshness 3 days

Both are called with Apify's `run-sync-get-dataset-items` endpoint, so n8n gets the jobs back in a single HTTP request.

### Node by node

| Node | What it does |
|---|---|
| Every Day 9 AM IST (Schedule Trigger) | Starts the workflow every morning at 9:00 AM. The workflow time zone is Asia/Kolkata. |
| Read Job Titles (Google Sheets) | Reads the **Settings** tab: one row per search with `Job Title`, `Location` and `Active`. |
| Keep Active Searches (Filter) | Skips empty rows and rows where `Active` is `No`, so you can pause a search without deleting it. |
| Search LinkedIn Jobs (HTTP Request, Apify) | Runs the LinkedIn actor for each search: keywords, location, `datePosted: past24Hours`, 10 jobs max. For `Remote`, it searches "<title> remote" across India. |
| Search Naukri Jobs (HTTP Request, Apify) | Runs the Naukri actor for each search: keywords, city, `jobAge: 3`, sorted by relevance, 10 jobs max (Naukri ignores the city when sorting by date or using a 1-day window). For `Remote`, it uses Naukri's remote work-mode filter. |
| Format LinkedIn Jobs / Format Naukri Jobs (Set) | Turns each portal's results into the same fields: portal, searched for, title, company, location, posted, apply link. |
| Combine Both Portals (Merge) | Puts the LinkedIn and Naukri jobs into one list. |
| Keep Relevant Jobs + Build Rows (Code) | Keeps a job only if its title shares a key word with your search (for example "AI" or "automation") and it is in your city or remote. A job found on both portals becomes one row, with the second portal in "Also Listed On". |
| Skip Jobs Already Added (Remove Duplicates) | Remembers every job it has added (by title and company) across runs, so the sheet never gets the same job twice. |
| Add Jobs to Sheet (Google Sheets) | Appends each new job to the **Jobs** tab. The apply link is written as a clickable `Apply on <portal>` link. |

### Sheet columns

| Column | Example |
|---|---|
| Date Found | 13-Dec-2026 |
| Searched For | AI Automation Specialist - Chennai |
| Job Title | Generative AI Engineer |
| Company | Scoutit |
| Location | Chennai, Tamil Nadu, India |
| Posted | 16 hours ago |
| Source Portal | LinkedIn |
| Apply Link | Apply on LinkedIn (clickable) |
| Also Listed On | Naukri (when the same job is on both) |
| Status | Not applied (update it yourself: Applied, Interview, Rejected...) |

---

## Prerequisites

- An n8n instance (self-hosted or n8n Cloud).
- An **Apify** account and API token ([apify.com](https://apify.com), Settings, then API & Integrations). The free plan includes $5 of usage every month. Both actors charge per result (about $1 per 1,000 LinkedIn jobs and $0.40 per 1,000 Naukri jobs at the time of writing), so 6 searches a day with 10 results each costs roughly $2-3 a month. Check current prices on each actor's page.
- A **Google Sheets OAuth2** credential in n8n.

---

## Setup

1. **Create the Google Sheet.** Make a new Google Sheet named `Daily Job Search` with two tabs:
   - **Settings**, row 1: `Job Title | Location | Active`
   - **Jobs**, row 1: `Date Found | Searched For | Job Title | Company | Location | Posted | Source Portal | Apply Link | Also Listed On | Status`

   If you upload an Excel template, open it and choose File, then Save as Google Sheets. n8n can only write to a native Google Sheet.
2. **Add your searches.** In Settings, add one row per role and location, for example:

   | Job Title | Location | Active |
   |---|---|---|
   | Data Analyst | Chennai | Yes |
   | Data Analyst | Remote | Yes |
   | Business Analyst | Bangalore | No |

   Use `Remote` as the location for remote jobs.
3. **Import the workflow.** In n8n, go to Workflows, then Import from File, and choose `workflow.json` from this repo.
4. **Connect Apify.** Open Search LinkedIn Jobs, create a **Header Auth** credential with Name `Authorization` and Value `Bearer <your Apify token>`, and use the same credential in Search Naukri Jobs.
5. **Connect Google Sheets.** Open both Google Sheets nodes, select your Google Sheets credential, and pick your `Daily Job Search` sheet from the list.
6. **Test it.** Click Execute Workflow. It takes 1-2 minutes, then new jobs from the last 24 hours appear in the Jobs tab.
7. **Activate the workflow.** It now runs every day at 9:00 AM.

---

## Customization ideas

- **More portals:** Apify has actors for Indeed, Foundit, Glassdoor and others. Copy a search node and a format node, point them to the new actor, and connect them to the Merge node (add an input).
- **Different time or country:** Change the Schedule Trigger time and the workflow time zone, and set your country's city names in Settings.
- **Get it on your phone:** Add a Telegram, Slack or Gmail node at the end to send you a morning summary with the new job count and links.
- **AI match score:** Add an AI step that compares each job to your resume and writes a match score and a one-line reason.
- **Wider window:** Change `past24Hours` to `pastWeek` (LinkedIn) and `jobAge` to `7` (Naukri) if you only run it a few times a week.
- **Track your applications:** Use the Status column with a dropdown (Applied, Interview, Offer, Rejected) and a filter view.
- **Team or institute use:** Placement cells and training institutes can run one sheet per batch or course, with roles that match what their students learned.

---

## Notes

- The actors read public job listings only. No LinkedIn or Naukri login is used. They are maintained by third-party developers on Apify, so one can occasionally fail. If a portal returns an error, the other portal's jobs are still added.
- The relevance filter is simple on purpose: a job is kept if its title shares a key word with your search title. If you see too many unrelated jobs, make your titles more specific. If you miss jobs, add a broader title as another row.
- Rare or very new titles (for example "n8n Automation Engineer") may return few results. Add a broader title next to it, such as "Automation Engineer".
- If you delete a job row from the sheet, it will not be added again, because the workflow remembers jobs it has already seen.
- Use scraped data responsibly and only for your own job search.

---

Follow the series on LinkedIn for a new n8n workflow every day for 30 days.
