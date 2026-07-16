# Client Demo Script

**English** | [Polski 🇵🇱](demo-script.md)

A tight 10-minute demo showing the automation in action. Use it to pitch the concept to agency decision-makers.

## Pre-demo setup (5 minutes before)

1. Open the n8n dashboard with the imported workflow
2. Open Gmail/Outlook in a second tab (inbox view, ready to refresh)
3. Have the client's Google Maps listing URL at hand

## Part 1: The problem (2 min)

> "Every week someone at the agency spends an hour building the client report:
>
> - logs into a spreadsheet and copies last week's sales numbers,
> - opens the Google Maps listing and re-types new reviews by hand,
> - pastes everything into Excel or Word,
> - adds a sentence about why sales went up or down,
> - e-mails it Thursday evening, in a rush.
>
> What if it happened by itself? Report ready every Monday morning, before anyone walks into the office."

## Part 2: Live demo (6 min)

### Step 1 — Show the workflow (1 min)

Open the workflow canvas. *"This is the entire process — it runs by itself every Monday at 7 AM. Eight steps, zero manual clicks."*

### Step 2 — Run it (2 min)

Click **Execute** and narrate as nodes light up:
- *"Pulling last week's sales data..."*
- *"Scraping Google reviews..."*
- *"AI is writing the summary..."*
- *"Rendering the e-mail... and sending."*

### Step 3 — Show the inbox (2 min)

Switch tabs, refresh, open the report:
- revenue vs previous week (with % change),
- transactions and average basket,
- new Google reviews and rating,
- **AI-written summary** and **one concrete recommendation**.

## Part 3: The pitch (2 min)

> "Instead of an hour of manual work a week, the report just arrives. That's ~4 hours a month saved per client. And thanks to AI, the summary isn't a template — it actually describes what changed this week and what to do about it.
>
> To roll this out for your clients we need three things: a Google Sheet with sales data (we can wire up an export from your POS), the Google Maps listing link, and the recipient's e-mail. We configure it once — after that, zero effort on your side."

## Q&A cheat sheet

**"Can we change the report layout?"**
> Yes — the HTML template is fully editable: logo, brand colors, extra metrics, whatever you need.

**"What about multiple clients?"**
> This demo serves one client, but the design scales — each client gets their own config, schedule and recipient.

**"What if an API goes down or Google changes their page?"**
> Built-in resilience: if the review scrape fails, the report still ships without the reviews section. If the AI fails, the report ships with an automatic numeric summary. Only a missing sales sheet stops it — with a clear error.

**"What does it cost to run?"**
> API costs are ~$1–2/month total. Compare that to 4 hours of agency time — ROI is immediate.

**"Can it hook into our POS/CRM?"**
> Most POS systems export to Google Sheets, which is exactly where this workflow reads from. If the system has an API, we can connect directly.

## Live-demo tips

- ✅ Narrate while clicking — never demo in silence
- ✅ If the e-mail doesn't arrive (network hiccup, rate limit), show the workflow output in n8n or a previously delivered e-mail
- ✅ Skip technical details unless asked — lead with business value
- ✅ Set expectations: mock data, but a production-ready architecture
- ✅ Keep the Maps URL ready in a bookmark

---

**Demo time: 10 minutes → target outcome: "OK, I want this."**
