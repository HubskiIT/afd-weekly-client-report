# Deployment Guide: Automated Weekly Client Report

**English** | [Polski 🇵🇱](setup.md)

Step-by-step guide from zero to the first report delivered by e-mail.

> [!TIP]
> **What you get in this repo:** a ready, validated n8n workflow (`workflows/weekly-report.json`)
> importable into any n8n instance (cloud or self-hosted). All you need to add:
> API keys (below), a Google Sheet with data, and 4 values in the `Konfiguracja` node.
> Estimated deployment time from scratch: **1–2 hours**.

## Phase 1: API accounts (30–60 min)

### 1.1 OpenAI

1. Go to https://platform.openai.com/ and sign in
2. **API keys → Create new secret key**
3. Copy the key into `.env` → `OPENAI_API_KEY`

**Cost:** ~$0.01/month (gpt-4o-mini, one short call per week)

### 1.2 Firecrawl

1. Go to https://firecrawl.dev/ (GitHub sign-in available)
2. **Dashboard → API Keys → Copy key**
3. Copy into `.env` → `FIRECRAWL_API_KEY`

**Cost:** free tier is enough for a weekly scrape

### 1.3 Resend

1. Go to https://resend.com/ and sign up
2. **Settings → API Keys → Create new key**
3. Copy into `.env` → `RESEND_API_KEY`

> [!IMPORTANT]
> For testing, use the built-in sender `onboarding@resend.dev` — no domain verification needed.
> For production, verify your own domain in **Domains** (SPF + DKIM records), otherwise
> reports may land in spam — which would defeat the purpose of the whole automation.

### 1.4 Google Maps business URL

Open the client's public Google Maps listing and copy the URL
(e.g. `https://www.google.com/maps/place/Business+Name/...`). You'll paste it into the workflow later.

## Phase 2: n8n setup (30 min)

### 2.1 Get an n8n instance

**Option A — n8n cloud (fastest):** sign up at https://n8n.cloud/

**Option B — self-hosted Docker:**
```bash
docker run -d -it \
  -p 5678:5678 \
  -e DB_TYPE=sqlite \
  -e GENERIC_TIMEZONE=Europe/Warsaw \
  n8nio/n8n
```
Then open http://localhost:5678

### 2.2 Create credentials

In n8n → **Credentials → Create**:

| # | Type | Name | Value |
|---|---|---|---|
| 1 | Google Sheets OAuth2 | Google Sheets | sign in with the Google account that owns the sheet |
| 2 | HTTP Header Auth | Firecrawl | header `Authorization`, value `Bearer <FIRECRAWL_API_KEY>` |
| 3 | HTTP Header Auth | OpenAI | header `Authorization`, value `Bearer <OPENAI_API_KEY>` |
| 4 | HTTP Header Auth | Resend | header `Authorization`, value `Bearer <RESEND_API_KEY>` |

## Phase 3: Import the ready workflow

1. n8n → **Workflows → Import from File** → select `workflows/weekly-report.json`
2. Open the **Konfiguracja** node and fill in 4 fields:
   - `business_name` — client's business name (appears in the report header and e-mail subject)
   - `google_maps_url` — public Google Maps listing URL
   - `recipient_email` — report recipient (use your own address while testing)
   - `sender_email` — keep `Raporty <onboarding@resend.dev>` to start
3. Attach credentials to 4 nodes (created in Phase 2):
   - "Pobierz dane sprzedazy" → Google Sheets OAuth2
   - "Pobierz opinie (Firecrawl)" → Header Auth (Firecrawl)
   - "Podsumowanie AI (OpenAI)" → Header Auth (OpenAI)
   - "Wyslij email (Resend)" → Header Auth (Resend)
4. In "Pobierz dane sprzedazy" point to your spreadsheet (URL) and the `sales` tab

### Workflow structure (8 nodes)

1. **Poniedzialek 7:00** (Schedule Trigger) — cron: Monday 7:00 AM, Europe/Warsaw timezone
2. **Konfiguracja** (Set) — business name, Maps URL, e-mails — **the only place to edit when onboarding a new client**
3. **Pobierz dane sprzedazy** (Google Sheets) — reads the `sales` tab (columns as in `mock-data/sales-example.csv`)
4. **Pobierz opinie (Firecrawl)** (HTTP Request) — scrape with JSON extraction (rating, review count, latest reviews); a scrape failure does **not** stop the report
5. **Agregacja i obliczenia** (Code) — week-over-week % deltas, review parsing, AI prompt building
6. **Podsumowanie AI (OpenAI)** (HTTP Request) — gpt-4o-mini, JSON response `{summary, recommendation}`; an OpenAI failure does **not** stop the report (numeric fallback)
7. **Renderuj raport HTML** (Code) — fills the `templates/report-template.html` template
8. **Wyslij email (Resend)** (HTTP Request) — POST to api.resend.com/emails

## Phase 4: Google Sheet with data

1. Create a Google Sheet with a tab named **`sales`**
2. Columns (exactly these headers): `week_start, week_end, revenue, transactions, avg_basket`
3. For testing, paste the contents of `mock-data/sales-example.csv`
4. In production, this sheet is fed by an export from the client's POS / e-commerce system

## Phase 5: Test before going live

> [!WARNING]
> Test manually before activating the cron — you don't want half-configured reports e-mailed to a client.

1. **Execute the workflow manually** (Execute button in n8n)
2. **Inspect each node's output** — step through the nodes and check the data
3. **Check the inbox** — the report should arrive within seconds
4. If it landed in spam → verify the sender domain in Resend (see 1.3)

## Phase 6: Activate the schedule

1. The **Poniedzialek 7:00** trigger is pre-configured (weekly, Monday, 7:00 AM)
2. Click **Activate** (top-right toggle)
3. The report now sends automatically every Monday morning

## Troubleshooting

| Problem | Fix |
|---|---|
| E-mail lands in spam | Verify sender domain in Resend (SPF + DKIM); use `onboarding@resend.dev` for tests |
| Firecrawl returns no reviews | Check the Maps URL is public (open in incognito); Google may have changed page structure — the report still ships without the reviews section |
| Empty report / workflow error | Check the `sales` tab name and column headers — the workflow stops with a clear error if no sales rows are found |
| AI summary sounds generic | Tune the prompt in the "Agregacja i obliczenia" Code node (the `promptLines` array) |
| Costs too high | Already minimal (gpt-4o-mini); optionally reduce frequency to bi-weekly |

## Pre-launch checklist

- [ ] OpenAI API key works
- [ ] Firecrawl API key works
- [ ] Resend API key works (send a test e-mail from the Resend dashboard)
- [ ] Google Maps URL is public (opens in incognito)
- [ ] n8n credentials created for all 4 services
- [ ] Workflow imported, no node errors
- [ ] `Konfiguracja` node filled in
- [ ] Manual execution delivers the e-mail
- [ ] Workflow activated
