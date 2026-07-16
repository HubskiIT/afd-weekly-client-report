---
title: Automated Weekly Client Report
---

# 📬 Automated Weekly Client Report

An n8n automation demo for marketing agencies: sales data from Google Sheets, Google reviews via Firecrawl,
an AI-written summary, and an HTML report e-mailed **every Monday at 7:00 AM** — replacing 1–2 hours
of manual work per client per week.

## 🔗 Quick links

| | |
|---|---|
| ▶️ **[Live sample report](sample-report.html)** | the actual e-mail a client receives (mock data) |
| 📦 **[GitHub repository](https://github.com/HubskiIT/afd-weekly-client-report)** | workflow, template, mock data, tests |
| 🇬🇧 **[Deployment guide (EN)](setup.en.html)** | zero → first report in ~2 hours |
| 🇵🇱 **[Instrukcja wdrożenia (PL)](setup.html)** | od zera do pierwszego raportu w ~2 h |
| 🎤 **[Demo script (EN)](demo-script.en.html)** / **[(PL)](demo-script.html)** | 10-minute client pitch walkthrough |

## ⚙️ Architecture

**Schedule (Mon 7 AM)** → **Google Sheets** (sales) → **Firecrawl** (Google reviews) → **Code** (week-over-week deltas) → **OpenAI** (summary + recommendation) → **Code** (HTML render) → **Resend** (e-mail)

Failure-resilient: a scrape or AI failure never blocks the report — only a missing sales sheet stops it, with a clear error.

---

*Built with [n8n](https://n8n.io/) · [Firecrawl](https://firecrawl.dev/) · [OpenAI](https://platform.openai.com/) · [Resend](https://resend.com/) · MIT license*
