# Workday Jobs Scraper

This Workday jobs scraper extracts open positions from any Workday career site on `myworkdayjobs.com`. Paste one or more career site URLs, optionally add a search keyword, and the Actor pages through the whole job list of each site, 20 jobs per request, up to the cap you set.

It is built for recruiters, sales teams, job boards and labor-market researchers who follow large employers with Workday careers pages. Each job comes back as one record with title, location, posted date, requisition ID, link and a `scrapedAt` timestamp. Turn on job details to also get the full description, time type, remote type, country, start date and apply status. No login or API key is needed.

**Where it runs:** [https://apify.com/graphphd/workday-jobs-scraper](https://apify.com/graphphd/workday-jobs-scraper) on the Apify platform. **Price:** $1 per 1,000 jobs, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/workday-jobs-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/workday-jobs-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "careerSiteUrls": [
    "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
  ],
  "titleKeywords": [
    "engineer"
  ],
  "postedWithinDays": 14,
  "includeDescription": false,
  "maxJobsPerSite": 100,
  "maxResults": 100
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `careerSiteUrls` (required) | list | prefilled: `["https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerS` | Any myworkdayjobs.com career site, e.g. https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite |
| `searchText` | string |  | Optional keyword filter applied by Workday (title, skills, location). |
| `titleKeywords` | list |  | Keep only jobs whose title contains one of these, e.g. engineer, data (case-insensitive). |
| `titleExclude` | list |  | Drop jobs whose title contains any of these, e.g. Senior, Intern, Director. |
| `locationKeywords` | list |  | Keep only jobs whose location text contains one of these, e.g. Remote, United States, London, Germany (case-insensitive). |
| `remoteOnly` | boolean | `false` | Keep only jobs whose title or location mentions remote. |
| `postedWithinDays` | integer | `0` | Keep only jobs posted in the last N days, read from Workday's 'Posted N Days Ago' label. |
| `onlyNew` | boolean | `false` | Remember the jobs you already received and save only the ones not seen before. |
| `stateName` | string |  | Optional. Separate onlyNew memories for different schedules or filter sets, e.g. nvidia-remote. |
| `includeDescription` | boolean | `false` | One extra request per job: full description, time type, remote type, req ID, start date. |
| `maxJobsPerSite` | integer | `5000` | Cap per Workday career site. |
| `maxResults` | integer | `10000` | You pay per job saved. |
| `requestDelaySecs` | integer | `1` | Workday rate-limits aggressive clients. Raise if you see 429 errors. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Only new rows on every run

Switch on `onlyNew` and give the watch a `stateName`. The Actor remembers what it already delivered under that name and the next run saves only rows it has not seen before, so a daily schedule produces a clean stream of new jobs without duplicates. Skipped rows are not charged. The second example input does exactly that:

```json
{
  "careerSiteUrls": [
    "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
  ],
  "titleKeywords": [
    "engineer"
  ],
  "postedWithinDays": 14,
  "includeDescription": false,
  "maxJobsPerSite": 100,
  "maxResults": 100,
  "onlyNew": true,
  "stateName": "nvidia-watch"
}
```

To start over, run with a new `stateName`.

## Output

One row per job. Fields in the sample: `bulletFields`, `company`, `externalPath`, `id`, `location`, `postedAt`, `postedAtApproximate`, `postedDaysAgo`, `postedOnText`, `scrapedAt`, `site`, `title`, `url`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the public job-list API behind every Workday career site. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
