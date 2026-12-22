# School Hub: full setup guide

School Hub reads a school's website, its emails and its calendar, and turns them into a WhatsApp service for parents:

- **Daily brief** at 6 AM on school days (and a preview at 5 PM the evening before): weather at drop-off and pickup, what to wear, today's events, tomorrow's heads-up.
- **Week ahead** every Sunday at 5 PM: Monday to Friday weather, outfits and events.
- **Ask anything**: a parent asks "@SchoolBot when is Christmas holiday" and gets an answer built only from school sources, with the source named.
- **Urgent alerts**: school emails are triaged by an LLM; closures, delays, deadlines, forms and safety become a two-line WhatsApp.
- **Announcements**: an n8n form sends a message to every subscribed family, optionally filtered by grade.

It is eight n8n workflows, three n8n Data Tables and one MongoDB Atlas collection.

---

## 1. Architecture

```
                 KNOWLEDGE                              CONVERSATION                     PUSH
  ┌──────────────────────────────┐        ┌──────────────────────────────┐   ┌──────────────────────────┐
  │ 01 Web Scraper ─┐            │        │ WhatsApp ─► 06 Onboarding ─┐ │   │ 03 Daily Morning Brief   │
  │                 ├─► Atlas    │◄───────┤            (state machine) │ │   │ 04 Sunday Week Ahead     │
  │ 02 Email to RAG ┘  n8n.test  │ search │                  ▼         │ │   │ 08 Announcements         │
  │   (chunks + 1536-d vectors)  │        │            05 Q&A (RAG)    │ │   │   (form + email triage)  │
  └──────────────────────────────┘        └──────────────┬─────────────┘ │   └────────────┬─────────────┘
                                                         ▼               ▼                │
                                              ┌───────────────────────────────────────────┴──┐
                                              │ 07 Send to Subscribers — the ONLY sender     │
                                              │ targets, personalises, paces, logs           │
                                              └──────────────────────┬───────────────────────┘
                                                                     ▼
                                                     Evolution API ─► WhatsApp
```

| # | Workflow | Trigger | Nodes | Role |
|---|---|---|---|---|
| 01 | Web Scraper (Atlas RAG) | Manual + webhook (browser upload) | 30 | Crawl site + PDFs → chunks → vectors |
| 02 | Email to RAG (Atlas) | Gmail trigger, 10 min + manual backfill | 20 | Emails + PDF attachments/links → vectors |
| 03 | Daily Morning Brief | Cron `0 17 * * 0-4` and `0 6 * * 1-5` | 8 | Weather + outfit + events, per family |
| 04 | Sunday Week Ahead | Cron `0 17 * * 0` | 8 | Mon–Fri plan, per family |
| 05 | WhatsApp Q&A | Called by 06 | 7 | RAG answer from school sources |
| 06 | WhatsApp Onboarding | Webhook from Evolution API | 11 | Signup state machine, routing |
| 07 | Send to Subscribers | Called by 03/04/05/06/08 | 6 | Targeting, pacing, sending, logging |
| 08 | Announcements | Form + Gmail trigger, 15 min | 7 | Manual broadcasts and email alerts |

Timezone for the scheduled workflows: `America/New_York` (set in workflow settings). Change it to yours.

## 2. Prerequisites

| Service | Used for | Notes |
|---|---|---|
| n8n (self-hosted or cloud) | Everything | Needs Data Tables and the Form trigger (recent 1.x / 2.x). |
| Google Gemini API key | Embeddings (`gemini-embedding-001`), PDF reading and answers (`gemini-2.5-flash`) | n8n credential type "Google Gemini (PaLM) API". The free tier is enough for one school; see "What it costs". |
| MongoDB Atlas | Vector store | A cluster that supports Atlas Vector Search. n8n credential "MongoDB". |
| Gmail | Source of school emails | n8n Gmail OAuth2 credential on the account that receives school mail. |
| Evolution API | Sending/receiving WhatsApp | Self-hosted, one instance linked to a WhatsApp number. n8n "Header Auth" credential with the `apikey` header. |
| Open-Meteo | Weather | No key needed. Check its terms for your use. |
| School iCal feed | Calendar events | Most school CMSs publish one ("Subscribe to calendar"). |

**WhatsApp warning:** Evolution API drives a regular WhatsApp account, not the official Business API. Keep volume low, pace messages (07 does), and only message people who signed up. Read WhatsApp's terms before you run this for anyone outside your own family.

### What it costs

The setup in the video costs $0 in subscriptions and API bills (checked 2026-12-22; free tiers change, so look again before you start).

| Part | Free option | Limits to know |
|---|---|---|
| n8n | Community Edition, self-hosted | Needs a machine that stays on: a laptop or a spare PC is enough |
| Evolution API | Open source (Apache 2.0 with branding conditions), self-hosted | Versions from 2.4.0 ask for a one-time activation |
| MongoDB Atlas | Free cluster | 0.5 GB storage, one per project, pauses after 30 days without connections |
| Gemini API | Free tier with an API key | Rate limits, and Google may use free-tier content to improve its products. Check that your chosen model is on the free tier. Use a paid key if that matters for your school's emails |
| Open-Meteo | Free without a key | Non-commercial use, 10,000 calls a day, credit the source |

Not counted: electricity and the machine itself.

## 3. Data model

### 3.1 MongoDB collection `n8n.test` (rename freely)

One document per chunk:

| Field | Example | Set by |
|---|---|---|
| `text` | `[School email: Picture Day \| from Office \| sent Tue Dec 02 2026] Picture day is…` | 01, 02 |
| `source` | `school_web`, `school_web_pdf`, `school_email`, `school_email_attachment` | 01, 02 |
| `url` | page URL, PDF URL, or `gmail:<messageId>` | 01, 02 |
| `title` | page title / email subject | 01, 02 |
| `chunkIndex` | 0, 1, 2… | 01, 02 |
| `crawlId` | ISO timestamp of the crawl (web only) | 01 |
| `sender`, `date` | email only | 02 |
| `embedding` | 1536 floats, unit length | 01, 02 |
| `indexed_at` | ISO timestamp | 01, 02 |

**Atlas Vector Search index** named `vector_index` on that collection:

```json
{
  "fields": [
    { "type": "vector", "path": "embedding", "numDimensions": 1536, "similarity": "dotProduct" },
    { "type": "filter", "path": "source" }
  ]
}
```

`dotProduct` requires unit-length vectors. That is why every workflow normalises vectors before inserting and before searching. (The `filter` field is optional with the current pipeline, which filters with a `$match` after the search; it lets you move the filter into `$vectorSearch` later.)

### 3.2 n8n Data Tables

**`school_families`** (one row per subscriber: a phone number or a WhatsApp group)

| Column | Type | Meaning |
|---|---|---|
| `whatsapp` | string | digits only, or a group id `1203…@g.us` |
| `push_name` | string | WhatsApp display name |
| `parent_name` | string | |
| `student_name` | string | one or more, comma separated |
| `grade` | string | `5` or `8,5` or `K` |
| `step` | string | `asked_name` → `asked_student` → `asked_grade` → `done` |
| `subscribed` | boolean | STOP sets false |
| `joined_at`, `updated_at` | string (ISO) | `updated_at` drives the 15-minute signup window |

**`school_events`** (your own events, on top of the iCal feed)

| Column | Example |
|---|---|
| `date` | `2026-12-15` (yyyy-MM-dd) |
| `time` | `9:00 AM` (optional) |
| `event` | `Grade 5 field trip` |
| `grades` | `5` / `5,8` / `ALL` / empty = all |
| `note` | `Bring a packed lunch` |

**`school_broadcasts`** (send log, written by 07)

| Column | Example |
|---|---|
| `sent_at` | ISO timestamp |
| `kind` | `daily_brief`, `week_ahead`, `qa_answer`, `onboarding`, `announcement`, `email_alert` |
| `whatsapp` | recipient |
| `status` | `sent` or `failed <code>` |
| `preview` | first 120 characters |

## 4. The shared chunk-and-embed recipe

Used five times (web pages, web PDFs, email bodies, email PDFs, and the query side in 05):

1. **Chunk**: 1,000 characters with 150 overlap. Each chunk is prefixed with where it came from (`[School website: <title>]`, `[School email: <subject> | from <sender> | sent <date>]`), so the model sees provenance inside the retrieved text.
2. **Group**: 50 chunks per item, so each Gemini call embeds 50 chunks.
3. **Embed**: HTTP Request to `models/gemini-embedding-001:batchEmbedContents`, `taskType: RETRIEVAL_DOCUMENT`, `outputDimensionality: 1536`. Batching 1 request every 1.5 s, retry 5× with 5 s wait, continue on error.
4. **Attach + normalise**: a Code node pairs `embeddings[k]` with `chunks[k]` (via `itemMatching`), skips any vector that isn't 1536 long, divides by its L2 norm.
5. **Insert**: MongoDB node, operation `insert`, explicit field list.

PDFs go through a reader first:

1. Download (HTTP Request, response format `file`, follow redirects, `neverError`).
2. **Only real PDFs under 8 MB** (Code): drops HTML pages served instead of the file (login pages, consent pages) and large files that can exhaust n8n memory.
3. **PDF → base64** (Code, `this.helpers.getBinaryDataBuffer`).
4. **Read PDF (Gemini)**: `gemini-2.5-flash:generateContent` with `inline_data` (`application/pdf`) and the prompt *"Extract all the text of this PDF document. Keep every date, time, place, name, list and table row. Return plain text only, no commentary."* `temperature 0`, `maxOutputTokens 16000`, thinking budget 0.

Gemini reads scanned PDFs and tables far better than plain text extraction, which matters for school flyers.

## 5. Workflow by workflow

### 01 · Web Scraper (Atlas RAG)

**Goal:** the whole school website and every PDF it links to, searchable.

**Main path (server crawl)**

| Node | Type | What it does |
|---|---|---|
| Start crawl now | Manual Trigger | Starts a full crawl |
| Get sitemap | HTTP Request | `GET /sitemap.xml`, browser User-Agent, never error |
| Seed crawl queue | Code | Resets static data; queue = home page + every `<loc>` in the sitemap; normalises URLs; `MAX_PAGES = 800`; new `crawlId` |
| Review crawl queue | Code | Pops up to 15 unseen URLs, marks them seen, returns `{urls, hasMore}` |
| Batch has URLs? | IF | `hasMore` true → crawl; false → finish |
| Unroll batch to URLs | Split Out | One item per URL |
| Fetch school page | HTTP Request | 5 requests/second batching, 20 s timeout, follow redirects, full response as text, continue on error |
| Scrape page to text + links | Code | See below |
| Chunk + group pages → Embed page chunks → Attach vector → Insert page chunks | recipe §4 | `source = school_web` |
| Next batch | Code | Returns one item to **Review crawl queue**, closing the loop |

`Scrape page to text + links`:
- Detects bot-challenge pages (`Client Challenge`, `cf-chl-`, `Just a moment...`) and counts them as `blocked`.
- Walks every `<a href>`: same-site links join the queue (skipping images, CSS, JS, office docs, feeds, API/asset paths); `.pdf` links and Google Drive file links (rewritten to `uc?export=download&id=…`) are stored as PDFs to read later.
- Also finds PDF URLs and section paths embedded in JavaScript (sites built on JS frameworks don't always render `<a>` tags server-side).
- Text: takes `<main>` if present; strips script, style, noscript, comments, nav, header, footer; keeps line breaks for block tags; decodes entities. If the result is under 200 characters, falls back to strings in `__NEXT_DATA__` / `__NUXT_DATA__`.
- Always emits one item per page, so the loop never stalls on an empty batch.
- No `new URL()`: the n8n Code sandbox in use lacked it, so URL handling is regex-based.

**Finish**

| Node | What it does |
|---|---|
| Finish crawl | Summary: pages fetched, indexed, blocked, PDFs found; `healthy = pagesIndexed ≥ 5` |
| List site PDFs | Up to 300 PDFs, from the crawl or from a browser upload |
| Download → Only real PDFs under 8 MB → base64 → Read (Gemini) → chunk → embed → insert | `source = school_web_pdf` |
| Crawl looks healthy? → Remove chunks from older crawls | Deletes `school_web*` chunks whose `crawlId` differs, **only** if this crawl was healthy |

The health gate means a blocked crawl never empties the store; the previous crawl stays searchable.

**Second entry: Browser upload**

Some school sites put bot challenges in front of non-browser requests. The webhook `POST /webhook/<your-secret-path>` accepts `{ crawlId, final, pages: [{url,title,text}], pdfs: [{url,title,page}] }` (as `text/plain` JSON, CORS limited to the school origin) from a crawl done in a real browser. `Parse upload` → `Browser pages` feeds the same chunk path; PDFs go to `List site PDFs`; when `final` is true, the old-crawl cleanup runs for that `crawlId`.

**Schedule:** the workflow currently has no Schedule Trigger (its sticky note mentions 02:00 daily). Add a Schedule Trigger → `Get sitemap` if your site allows server crawling.

### 02 · Email to RAG (Atlas)

**Live path**

| Node | What it does |
|---|---|
| New school email | Gmail Trigger, every 10 min, `q: from:(<district-domain>)`, read or unread, downloads attachments, `simple: false` (full message incl. HTML) |
| Remember already-indexed mail | Static data `mailIndexed[id]`; each message indexed once |
| Mail → chunks | Text body, or HTML converted to text; removes URLs and the mailing platform's footer; recipe §4 with subject/sender/date prefix; `source = school_email` |
| Embed → Attach vector → Insert | recipe §4 |
| Find PDF links & files | One item per PDF: real attachments (binary) and linked PDFs (`.pdf` in URL, link text or `download` attribute; Google Drive links) |
| Linked PDF? | IF `url` not empty → Download PDF; else straight on |
| Only real PDFs under 8 MB → base64 → Read (Gemini) → chunk → embed → insert | prefix `[School email attachment: <file> \| email: <subject> \| sent <date>]`; `source = school_email_attachment` |

Why linked PDFs: many school mailing platforms send "attachments" as download links, not MIME attachments. Indexing only real attachments misses most of them.

**Backfill path:** `Start now` → `Clear old email chunks` (delete `source ∈ {school_email, school_email_attachment}`) → `Get school emails (last 120 days)` (up to 300) → same branches. Run it once after setup, or after changing the chunking.

### 03 · Daily Morning Brief

| Node | What it does |
|---|---|
| School schedule | Cron `0 17 * * 0-4` (evening preview, Sun–Thu) and `0 6 * * 1-5` (morning) |
| Weather today (Open-Meteo) | 3-day forecast: daily max/min, feels-like max/min, precipitation probability, snowfall, weather code, wind, UV; hourly temperature and feels-like; °F, mph, inches |
| School calendar (iCal) | GET the school's iCal feed as text; never error |
| Today's school events | Data Table `school_events` where `date` = target day (tomorrow if run after noon) |
| Subscribed families | Data Table `school_families`, all rows |
| Compose one brief per family | Code, see below |
| Send via 07 | Execute Workflow, `{ kind: 'daily_brief', messages: [...] }` |

`Compose one brief per family`:
- `isEvening = hour ≥ 12` → target day is tomorrow.
- `schoolDay()` picks the 08:00 (drop-off) and 15:00 (pickup) hourly values.
- `outfit()` rules on the colder feels-like of the two: ≤20°F heavy coat, hat, gloves, scarf · ≤35 winter coat, hat, gloves · ≤50 warm jacket/fleece · ≤62 light jacket/sweatshirt · ≤78 t-shirt + light layer · else light clothes + water bottle. Adds: layers if pickup is ≥15°F warmer; snow boots for snow codes or ≥0.2 in snow; rain jacket for wet codes or ≥50% precipitation; "icy roads, leave early" for freezing codes; "windy, zip up" for ≥20 mph; sunscreen for UV ≥6.
- `parseIcs()` unfolds lines, handles `TZID`, UTC and all-day dates, and multi-day events (DTEND exclusive for all-day).
- `forGrade()` matches `school_events.grades` against the family's grades (`ALL`/empty = everyone).
- Skips families not `done`, not subscribed, or without a number.
- If the iCal feed fails, the brief still goes out with the weather.

### 04 · Sunday Week Ahead

Same helpers as 03. Cron `0 17 * * 0`, 7-day forecast, `school_events` from tomorrow to +5 days. For each of Mon–Fri: sky, high/low, rain %, drop-off feels-like, outfit, iCal events and the family's grade events. Header line: coldest drop-off of the week and which days need rain/snow gear. `kind: 'week_ahead'`.

### 05 · WhatsApp Q&A (RAG)

| Node | What it does |
|---|---|
| Question from 06 | Execute Workflow Trigger: `{ number, question, parent, student, grade }` |
| Embed question | `embedContent`, `taskType: RETRIEVAL_QUERY`, 1536 dims |
| Vector search | MongoDB `aggregate` (pipeline below) |
| Gemini answer from sources only | `gemini-2.5-flash`, temperature 0.1, 400 tokens, runs once |
| Reply payload | `{ kind: 'qa_answer', messages: [{ to: number, text }] }`, with the fallback text if Gemini returns nothing |
| Reply via 07 | Execute Workflow |

```js
[
  { $vectorSearch: { index: 'vector_index', path: 'embedding',
      queryVector: <normalised question vector>, numCandidates: 300, limit: 30 } },
  { $match: { source: { $in: ['school_web','school_web_pdf','school_email','school_email_attachment'] } } },
  { $limit: 8 },
  { $project: { _id: 0, text: 1, source: 1, url: 1, title: 1, date: 1,
      score: { $meta: 'vectorSearchScore' } } }
]
```

Prompt rules (paraphrased; read the node for the exact text):
- You answer parents of a student at the school on WhatsApp; today's date; child and grade.
- SOURCES are school website pages and emails; answer even if the date has passed, and say it already happened.
- Use ONLY the SOURCES. Otherwise reply exactly with the fixed "could not find… check with the school office" line.
- Under 80 words, plain text, end with `Source: <title or URL>`.

Hits with `score < 0.5` are removed before the prompt is built. (The sticky note in the workflow says 0.6; the code uses 0.5. Pick one and make both agree.)

### 06 · WhatsApp Onboarding

| Node | What it does |
|---|---|
| Evolution webhook | `POST /webhook/school-onboard`; set Evolution's instance webhook to this URL, event `MESSAGES_UPSERT` |
| Read message | Filters and normalises the event (rules below); keeps one message |
| Find family | Data Table lookup by `whatsapp` |
| Next step | State machine (below); returns `{ route, row, question, messages }` |
| Save family | Data Table **upsert** by `whatsapp` |
| Question for Q&A? | IF `route == 'qa'` |
| Q&A payload → Ask 05 Q&A | Fire-and-forget call to 05 |
| Reply payload → Reply via 07 | Fire-and-forget call to 07 |

`Read message` filtering:
- Only `messages.upsert` events.
- Ignores status broadcasts and newsletters.
- **Loop guard:** messages with `fromMe` are only accepted if typed by a person (not API-sent; Baileys API message ids start with `3EB0`) **and** start with `@SchoolBot`. Without this, the bot's own replies trigger it again.
- Groups are allowed: the group id is the subscriber.
- Strips the `@SchoolBot` handle from the text; `strict = isGroup || fromMe`.

`Next step` rules:
- The number is shared with another bot, so a message must start with `@SchoolBot`, **except** plain replies from a known number mid-signup within 15 minutes of the last step. In groups `@SchoolBot` is always required.
- Keywords: `STOP`/`UNSUBSCRIBE`, `START`/`SUBSCRIBE`, `HELP`/`?`, `CHANGE`/`RESET`.
- Unknown number → welcome + ask name. Then `asked_name` (ignores greetings like "hi", "vanakkam") → `asked_student` → `asked_grade` (keeps digits, `K` and commas) → `done`, subscribed.
- `done` + subscribed + any other text → `route = 'qa'`.

Note: the confirmation text says "06:30 school-day brief", but workflow 03 runs at 06:00. Align the text with the schedule.

### 07 · Send to Subscribers (the only sender)

| Node | What it does |
|---|---|
| Called by a School Hub workflow | Execute Workflow Trigger, passthrough |
| Read subscribers | `school_families`, all rows |
| Build outbox | Two input shapes (below) |
| Send WhatsApp (Evolution) | `POST <evolution-host>/message/sendText/<instance>`, body `{ number, text, options: { delay: 1200 } }`; batch 1 every 2.5 s; full response; never error |
| Log each send | Insert into `school_broadcasts`, status from HTTP code |

Input shapes:
1. `{ kind, messages: [{ to, text }] }` → sent as given (used by 03, 04, 05, 06).
2. `{ kind, text, grade? }` → broadcast to every `done` + subscribed family whose grades overlap `grade` (blank = all), with `{parent}` and `{student}` replaced, deduplicated (used by 08).

Numbers are reduced to digits; group ids are kept as is.

### 08 · Announcements

**Form path:** n8n Form "School Hub announcement" (Message, Grades) → Set `{ kind: 'announcement', text: '📣 School update\n\n' + Message, grade }` → 07.

**Email alert path:** Gmail Trigger every 15 min (`from:(<district-domain>) newer_than:1d`) → Gemini with JSON output:

```
{"alert": true|false, "summary": "max 2 sentences, include date, time and action", "grades": "comma list or empty"}
```

`alert` is true only for closures, delays, early dismissal, deadlines, forms, events needing action and safety; newsletters are false. → `Keep alerts, dedupe` (static data `alerted[messageId]`, one alert per email) → 07 with `kind: 'email_alert'`.

## 6. Setup, in order

1. Create the three Data Tables (§3.2) with the exact column names. The files in `../data-tables/` have the headers ready to import.
2. Create the Atlas collection and the `vector_index` (§3.1, ready to paste from `../atlas/vector_index.json`). Wait until the index is "Active".
3. Create credentials: Gemini, MongoDB, Gmail OAuth2, Header Auth for Evolution (`apikey: <key>`).
4. Import the workflows **in this order**: 07, 05, 06, 03, 04, 08, 01, 02. Execute Workflow nodes reference other workflows by id; after import, reopen each "Send via 07", "Reply via 07", "Ask 05 Q&A" node and pick the workflow from the list.
5. Replace placeholders: school origin and sitemap (01), district email domain (02, 08), iCal URL (03, 04), latitude/longitude (03, 04), Evolution host and instance name (07), the browser-upload webhook path (01, choose a long random one), prompts mentioning the school (05).
6. Run 01 (Start crawl now) and 02 (Start now) once. Check the collection fills with all four `source` values.
7. Activate 02, 03, 04, 06, 08 (and 01 if you add a schedule). 05 and 07 are sub-workflows and need no activation in recent n8n versions, but keep them published.
8. In Evolution API, point the instance webhook at `/webhook/school-onboard` with event `MESSAGES_UPSERT`.
9. From a second phone, send `@SchoolBot Hi` and finish the signup. Ask a question. Submit the announcement form with your own grade. Check `school_broadcasts`.

## 7. Troubleshooting

| Symptom | Likely cause |
|---|---|
| Crawl indexes 0–4 pages, store unchanged | Site served a bot challenge (`blockedPages` in Finish crawl). Use the browser upload path. |
| Q&A always says "could not find" | Index not active, wrong index name, or vectors not normalised; or `score < 0.5` for everything. Run the aggregate by hand in Atlas. |
| Bot replies to itself forever | Loop guard removed, or your Evolution version uses a different message-id prefix for API sends. |
| Parent's plain replies ignored | More than 15 minutes since the last signup step, or it's a group (needs `@SchoolBot`). |
| Some families never get messages | Row not `step = done` or `subscribed` stored as a string other than `true`. |
| PDFs missing from answers | Download returned HTML (consent/login page) and was filtered out, or file > 8 MB. |
| Gemini 429 errors | Lower batch sizes / raise batch intervals; retries are already on. |

## 8. The exported workflows

`../workflows/` holds sanitised import files, one per workflow (`01-web-scraper.json` … `08-announcements.json`). Import them with **Workflows → Import from File**. They have no credentials, webhook ids, pinned data or static data.

Placeholders to replace after import:

| Placeholder | Where |
|---|---|
| `https://your-school.example` | 01: Get sitemap, Seed crawl queue, Scrape page to text + links (also the PDF-host regex), Browser upload → Allowed origins |
| `school-hub-ingest-CHANGE-ME-TO-A-LONG-RANDOM-STRING` | 01: Browser upload path |
| `your-district.example` | 02: both Gmail nodes · 08: New school email |
| `https://your-school-cms.example/calendar.ics` | 03, 04: School calendar (iCal) |
| `YOUR_LAT` / `YOUR_LON` | 03, 04: Open-Meteo URL (also change `timezone=` and the units if you're not in the US) |
| `YOUR SCHOOL NAME (YOUR DISTRICT)` | 05: Gemini answer prompt |
| `YOUR_EVOLUTION_HOST`, `YOUR_INSTANCE` | 07: Send WhatsApp (Evolution) |
| `REPLACE_WITH_05_ID`, `REPLACE_WITH_07_ID` | Every "Send via 07", "Reply via 07" and "Ask 05 Q&A" node: re-select the workflow from the list |
| `America/New_York` | Workflow settings of 01, 03, 04, and the `TZ` constant / date expressions in 03, 04, 05 |
