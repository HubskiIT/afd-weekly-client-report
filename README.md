# Automatyczny Tygodniowy Raport dla Klienta Agencji

Demo automatyzacji zbierającej cotygodniowe dane sprzedażowe i opinie klientów, generujące AI-powered podsumowanie i wysyłające gotowy raport mailem każdego poniedziałku o 7:00 rano.

## Cel i kontext

Agencja obsługuje małą firmę (sklep, gabinet, salon). Zamiast ręcznie zbierać dane do raportu dla klienta każdy tydzień (co zajmuje 1-2 godziny), workflow uruchamia się automatycznie, zbiera dane sprzedażowe, scrapuje opinie Google i wysyła gotowy HTML-owy raport mailem.

## Co budujemy w MVP

1. **Dane sprzedażowe** — arkusz Google z przykładowymi danymi
2. **Opinie Google** — scraping publicznej wizytówki Google Maps przez Firecrawl
3. **Podsumowanie AI** — OpenAI generuje opis zmian tydzień do tygodnia + konkretna rekomendacja
4. **Raport HTML** — czytelny format wysyłany mailem (bez PDF na starcie)
5. **Harmonogram** — cron w n8n, poniedziałek 7:00 rano

## Architektura

```
Trigger (schedule)
    ↓
Pobranie danych sprzedażowych (Google Sheets)
    ↓
Pobranie opinii (Firecrawl scrape)
    ↓
Agregacja i obliczenia (Node Code)
    ↓
Podsumowanie AI (OpenAI)
    ↓
Renderowanie HTML (Node Code + szablon)
    ↓
Wysyłka maila (Resend API)
    ↓
Archiwizacja (opcjonalnie — Google Sheets historia)
```

## Stack techniczny

- **n8n** — orchestrator workflow
- **Google Sheets API** — dane sprzedażowe (mock)
- **Firecrawl** — scraping opinii Google
- **OpenAI API** — generowanie podsumowania
- **Resend API** — wysyłka HTML maila

## Struktura plików

```
workflows/
  weekly-report.json        # Eksport workflow n8n (zwalidowany, wdrożony na instancji)
templates/
  report-template.html      # Szablon HTML z placeholderami
mock-data/
  sales-example.csv         # Przykładowe dane sprzedażowe (10 tygodni)
docs/
  setup.md                  # Instrukcja wdrożenia krok po kroku
  demo-script.md            # Scenariusz demonstracji dla agencji
  sample-report.html        # Przykładowy wyrenderowany raport (dane mock)
.env.example               # Zmienne środowiskowe do skonfigurowania
README.md                  # Ten plik
```

## Status projektu

- ✅ Workflow zbudowany i zwalidowany (0 błędów) — gotowy do importu na dowolną instancję n8n: `workflows/weekly-report.json`
- ✅ Logika przetestowana na danych mock: happy path, błąd scrapingu, błąd OpenAI, pusty arkusz, jeden tydzień danych — 5/5 scenariuszy
- ✅ Obsługa błędów wbudowana: brak danych w arkuszu zatrzymuje workflow z czytelnym komunikatem; awarie Firecrawl/OpenAI **nie blokują** wysyłki raportu (fallbacki)
- ✅ Przykładowy wynik: `docs/sample-report.html` (wyrenderowany raport na danych mock)

**Wdrożenie u siebie** (szczegóły w [docs/setup.md](docs/setup.md), ~1–2 h):
1. Załóż konta i pobierz klucze API: OpenAI, Firecrawl, Resend
2. Utwórz arkusz Google z zakładką `sales` i wklej dane (format: `mock-data/sales-example.csv`)
3. Zaimportuj `workflows/weekly-report.json` do n8n i podepnij credentials
4. Uzupełnij node **Konfiguracja** (nazwa firmy, URL wizytówki Google Maps, adresy email)
5. Przetestuj ręcznie (Execute) → aktywuj workflow

## Quick Start

1. **Skopiuj .env.example na .env i uzupełnij klucze API:**
   ```bash
   cp .env.example .env
   ```

2. **Przygotuj n8n** (self-hosted lub n8n cloud)

3. **Zaimportuj workflow** z `workflows/weekly-report.json`

4. **Skonfiguruj zmienne środowiskowe** w n8n credentials

5. **Przetestuj workflow** ręcznie (zanim uruchomisz cron)

## Zmienne środowiskowe

Patrz `.env.example`. Klucze API do:
- `OPENAI_API_KEY` — generowanie podsumowania
- `FIRECRAWL_API_KEY` — scraping opinii Google
- `RESEND_API_KEY` — wysyłka maila
- `GOOGLE_SHEETS_CREDENTIALS` — dostęp do danych sprzedażowych
- `GOOGLE_MAPS_BUSINESS_URL` — publiczny URL wizytówki Google
- `REPORT_RECIPIENT_EMAIL` — adres odbiorcy (testowy: Twój email)

## Schemat danych raportu

Raport zawiera JSON z polami:

```json
{
  "period": { "from": "2026-07-06", "to": "2026-07-12" },
  "sales": {
    "revenue": 12450,
    "revenue_change_pct": -12.3,
    "transactions": 87,
    "avg_basket": 143.1
  },
  "reviews": {
    "new_count": 3,
    "average_rating": 4.6,
    "latest": [
      { "author": "Anna K.", "rating": 5, "text": "Bardzo miła obsługa." }
    ]
  },
  "ai_summary": "Sprzedaż spadła o 12 procent...",
  "recommendation": "Sprawdź, czy oferta promocyjna..."
}
```

## Rozszerzenia (nie w MVP)

- Prawdziwe statystyki social media (Meta Insights API)
- Prawdziwe Google Business Profile API
- Generowanie PDF zamiast HTML
- Panel do obsługi wielu klientów (multi-tenant)

## Koszty

- **OpenAI** — ~$0.10-0.30 na raport (bardzo tanio)
- **Firecrawl** — darmowy tier wystarczy na demo
- **Resend** — darmowy tier wystarczy na kilka raportów tygodniowo
- **n8n** — darmowy tier lub self-hosted

## Support

Dokumentacja szczegółowa: `docs/setup.md`
Scenariusz demo: `docs/demo-script.md`
