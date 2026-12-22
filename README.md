# School Hub: your kid's school on WhatsApp, with n8n

Eight n8n workflows that read a school's website, emails and calendar, and turn them into a WhatsApp service for parents. My own setup costs $0 in subscriptions and API bills.

[![We missed it](docs/cover.jpg)](https://youtu.be/NY-toZXK4lU)

**Watch:** [video walkthrough on YouTube](https://youtu.be/NY-toZXK4lU) · **Read:** [the full write-up on my blog](https://blog.creativestudio14.com/post/n8n-school-whatsapp-bot/)

## What it does

- **6 AM brief** on school days, with a preview at 5 PM the evening before: weather at drop-off and pickup, what to wear, today's events
- **Week ahead** every Sunday at 5 PM
- **Ask anything:** "@SchoolBot when is Christmas holiday" gets an answer only from school sources, with the source named. If it isn't there, the bot says so and doesn't guess
- **Urgent alerts:** closures, delays, early dismissals, deadlines and forms become a two-sentence WhatsApp
- **Announcements** from a simple form, filtered by grade

## How it fits together

```
school website ─► 01 ─┐                    ┌─► 05 answers questions ─┐
                      ├─► MongoDB Atlas ───┘                         │
school emails ──► 02 ─┘   (vector search)                            │
                                                                     ▼
WhatsApp ───────► 06 sign up, routes messages ──────────────► 07 the only sender ─► WhatsApp
weather + calendar ─► 03 daily brief, 04 week ahead ────────────────►│
form + urgent emails ─► 08 announcements ───────────────────────────►┘
```

| File | Does | Starts from |
|---|---|---|
| [01-web-scraper](workflows/01-web-scraper.json) | Crawls the school website and its PDFs into the vector store | Manual, or a browser upload |
| [02-email-to-rag](workflows/02-email-to-rag.json) | Adds school emails and their PDFs | Gmail, every 10 minutes |
| [03-daily-morning-brief](workflows/03-daily-morning-brief.json) | Weather, clothes and events, one message per family | Schedule |
| [04-sunday-week-ahead](workflows/04-sunday-week-ahead.json) | The same for Monday to Friday | Schedule |
| [05-whatsapp-qa](workflows/05-whatsapp-qa.json) | Answers questions from school sources only | Called by 06 |
| [06-whatsapp-onboarding](workflows/06-whatsapp-onboarding.json) | Signs families up in the chat | WhatsApp webhook |
| [07-send-to-subscribers](workflows/07-send-to-subscribers.json) | Sends every message, paced and logged | Called by the others |
| [08-announcements](workflows/08-announcements.json) | Form broadcasts and urgent email alerts | Form, and Gmail every 15 minutes |

## What you need

| Part | Free option | Know before you start |
|---|---|---|
| n8n | Community Edition, self-hosted | A laptop or spare PC that stays on is enough |
| Evolution API | Open source, self-hosted | Versions from 2.4.0 ask for a one-time activation |
| MongoDB Atlas | Free cluster | 0.5 GB storage |
| Gemini API | Free tier | Rate limits. Google may use free-tier content to improve its products |
| Gmail | Free | The account that receives the school emails |
| Open-Meteo | Free, no key | Non-commercial use. [Weather data by Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0) |

Checked on 2026-12-22. Free tiers change, so look at each one again before you start.

## Set it up

1. Create three n8n Data Tables. The headers are in [data-tables/](data-tables/). If you create them by importing the CSV files, n8n makes every column a string, and that works. If you create `school_families` by hand, make `subscribed` a boolean.
2. Create the Atlas collection and add the search index from [atlas/vector_index.json](atlas/vector_index.json), named `vector_index`.
3. Import the workflows in this order: **07, 05, 06, 03, 04, 08, 01, 02**.
4. Add your own credentials: Gemini, MongoDB, Gmail, and a Header Auth for Evolution API.
5. In every "Send via 07", "Reply via 07" and "Ask 05 Q&A" node, pick the workflow from the list again.
6. Replace the placeholders:

| Placeholder | In |
|---|---|
| `https://your-school.example` | 01 |
| `school-hub-ingest-CHANGE-ME-TO-A-LONG-RANDOM-STRING` | 01. Treat this path like a password |
| `your-district.example` | 02, 08 |
| `https://your-school-cms.example/calendar.ics` | 03, 04 |
| `YOUR_LAT`, `YOUR_LON` | 03, 04 |
| `YOUR SCHOOL NAME (YOUR DISTRICT)` | 05 |
| `YOUR_EVOLUTION_HOST`, `YOUR_INSTANCE` | 07 |
| `America/New_York` | 01, 03, 04, 05 |

7. Publish 07 first, then 05. n8n won't publish the workflows that call them until they are published. Run 01 and 02 once by hand, then publish the rest.
8. **Test with your own number first.** Send `@SchoolBot Hi` and finish the signup.

The full guide, with every node, the data model and troubleshooting, is in [docs/SETUP.md](docs/SETUP.md).

## Please read before you use it with other families

- **WhatsApp:** Evolution API drives a normal WhatsApp account, not the official Business API. Numbers that send too much can be banned. Read WhatsApp's terms, keep the pacing in 07, and only message people who signed up.
- **Children's data:** the tables hold names, grades and phone numbers. Keep n8n private, use strong logins, and tell families what you store.
- **School content:** only crawl a site you're allowed to, and keep the request rate low.
- **AI answers can be wrong.** For anything important, check with the school office.

## Not automated

I start the website crawl by hand, and the bot only knows what the school publishes.

## License

[MIT](LICENSE) for the workflows and docs. n8n, WhatsApp, Gemini, MongoDB, Gmail and Open-Meteo belong to their owners. This project isn't affiliated with them or with any school.
