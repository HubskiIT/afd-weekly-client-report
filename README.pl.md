# 📬 Automatyczny tygodniowy raport dla klienta agencji

[English 🇬🇧](README.md) | **Polski**

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white)
![Firecrawl](https://img.shields.io/badge/Firecrawl-web_scraping-FF6B35?logo=firefoxbrowser&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-wysyłka_email-000000?logo=maildotru&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-źródło_danych-34A853?logo=googlesheets&logoColor=white)
![Testy](https://img.shields.io/badge/testy_logiki-5%2F5-brightgreen?logo=checkmarx&logoColor=white)
![Czas wdrożenia](https://img.shields.io/badge/czas_wdrożenia-~2h-blue?logo=clockify&logoColor=white)

> Agencje marketingowe tracą **1–2 godziny tygodniowo** na ręczne składanie raportów dla klientów: kopiowanie liczb sprzedażowych, przepisywanie opinii Google, formatowanie maili. Ta automatyzacja robi to sama — raport wpada na skrzynkę klienta **w każdy poniedziałek o 7:00**, zanim ktokolwiek zacznie dzień pracy.

**[▶️ Zobacz przykładowy raport na żywo](https://hubskiit.github.io/afd-weekly-client-report/sample-report.html)** · [Instrukcja wdrożenia](docs/setup.md) · [Scenariusz demo](docs/demo-script.md)

---

## 🔄 Jak to działa

```mermaid
flowchart LR
    A(["⏰ Harmonogram<br/>pon. 7:00"]) --> B["⚙️ Konfiguracja<br/>(jedno miejsce edycji)"]
    B --> C["📊 Google Sheets<br/>dane sprzedażowe"]
    C --> D["⭐ Firecrawl<br/>scraping opinii Google"]
    D --> E["🧮 Code<br/>delty tydzień do tygodnia"]
    E --> F["🤖 OpenAI<br/>podsumowanie + rekomendacja"]
    F --> G["📄 Code<br/>render szablonu HTML"]
    G --> H(["✉️ Resend<br/>email do klienta"])

    D -. "błąd scrapingu →<br/>raport bez opinii" .-> E
    F -. "błąd AI →<br/>fallback liczbowy" .-> G

    style A fill:#111827,color:#fff
    style H fill:#16a34a,color:#fff
```

Jeden workflow n8n, 8 node'ów, zero ręcznego klikania. Nowy klient = edycja **jednego node'a Set** (nazwa firmy, URL wizytówki, adresy e-mail).

## ✨ Co zawiera raport

| Sekcja | Źródło | Przykład |
|---|---|---|
| 💰 Przychód + zmiana WoW | Google Sheets (eksport z POS) | `14 280 zł (+4,6%)` |
| 🛒 Transakcje i średni koszyk | Google Sheets | `98 transakcji, 145,70 zł` |
| ⭐ Nowe opinie Google i ocena | Firecrawl — scraping publicznej wizytówki | `3 nowe, 4,6/5` |
| 🤖 Podsumowanie AI (2–3 zdania) | OpenAI gpt-4o-mini | *„Przychód wzrósł o 4,6% do 14 280 zł..."* |
| 💡 Jedna konkretna rekomendacja | OpenAI gpt-4o-mini | *„Sprawdź, czy promocja czerwcowa nadal działa..."* |

> [!NOTE]
> **Dlaczego scraping zamiast oficjalnego API Google Business Profile?** Oficjalne API wymaga zatwierdzenia business use case, co potrafi trwać tygodniami. Scraping publicznej wizytówki przez Firecrawl pozwala dostarczyć demo w kilka godzin — a architektura jest zaprojektowana tak, że prawdziwe API można podpiąć później bez przebudowy.

## 🛡️ Odporność na awarie

```mermaid
flowchart TD
    S{"Arkusz ma dane<br/>sprzedażowe?"} -- nie --> X["❌ Stop z czytelnym błędem<br/>(raport bez sprzedaży nie ma sensu)"]
    S -- tak --> R{"Scraping<br/>Firecrawl OK?"}
    R -- nie --> R2["⚠️ Kontynuuj bez sekcji opinii"]
    R -- tak --> AI{"OpenAI<br/>odpowiada?"}
    R2 --> AI
    AI -- nie --> AI2["⚠️ Liczbowy fallback podsumowania"]
    AI -- tak --> OK(["✅ Raport dostarczony"])
    AI2 --> OK

    style X fill:#dc2626,color:#fff
    style OK fill:#16a34a,color:#fff
```

Wszystkie 5 scenariuszy pokrywają testy logiki uruchamiane na **rzeczywistym kodzie z pliku workflow** (nie kopii): happy path, błąd scrapingu, błąd AI, pusty arkusz, jeden tydzień danych.

## 🚀 Wdróż u siebie (~2 godziny)

1. **Pobierz klucze API** — [OpenAI](https://platform.openai.com/), [Firecrawl](https://firecrawl.dev/) (darmowy tier), [Resend](https://resend.com/) (darmowy tier)
2. **Utwórz arkusz Google** z zakładką `sales` — kolumny jak w [`mock-data/sales-example.csv`](mock-data/sales-example.csv)
3. **Zaimportuj** [`workflows/weekly-report.json`](workflows/weekly-report.json) do dowolnej instancji n8n i podepnij credentials
4. **Uzupełnij node `Konfiguracja`** — nazwa firmy, URL wizytówki Google Maps, adresy e-mail
5. **Uruchom ręcznie** (Execute) → **aktywuj** workflow

Pełna instrukcja krok po kroku: **[docs/setup.md](docs/setup.md)** ([English version](docs/setup.en.md))

<details>
<summary><b>📦 Schemat danych raportu (JSON)</b></summary>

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
  "ai_summary": "Sprzedaż spadła o 12 procent względem poprzedniego tygodnia, mimo to opinie klientów pozostają bardzo dobre...",
  "recommendation": "Sprawdź, czy oferta promocyjna z czerwca nadal wyświetla się na stronie głównej."
}
```

</details>

<details>
<summary><b>📁 Struktura repozytorium</b></summary>

```
workflows/
  weekly-report.json        # eksport workflow n8n (zwalidowany, gotowy do importu)
templates/
  report-template.html      # szablon HTML maila z {{placeholderami}}
mock-data/
  sales-example.csv         # 10 tygodni przykładowych danych sprzedażowych
docs/
  setup.md / setup.en.md    # instrukcja wdrożenia (PL / EN)
  demo-script.md / demo-script.en.md   # 10-min scenariusz demo (PL / EN)
  sample-report.html        # wyrenderowany przykładowy raport (live na GitHub Pages)
.env.example                # wymagane zmienne środowiskowe
```

</details>

<details>
<summary><b>💸 Koszty utrzymania</b></summary>

| Usługa | Koszt |
|---|---|
| OpenAI (gpt-4o-mini, 1 wywołanie/tydzień) | ~$0,01/mies. — pomijalny |
| Firecrawl | darmowy tier wystarcza |
| Resend | darmowy tier: 100 maili/dzień |
| n8n | darmowy self-hosted albo trial cloud |

**Business case:** zastępuje ~4 godziny ręcznej pracy miesięcznie. Przy dowolnej stawce agencyjnej zwrot jest natychmiastowy.

</details>

## 🗺️ Roadmapa (rozszerzenia, poza MVP)

- [ ] Prawdziwe statystyki social media przez Meta Insights API (wymaga weryfikacji biznesowej Meta)
- [ ] Oficjalne Google Business Profile API zamiast scrapingu
- [ ] Brandowany PDF w załączniku zamiast inline HTML
- [ ] Panel multi-tenant — jeden workflow obsługujący wielu klientów

## 📄 Licencja

[MIT](LICENSE) — używaj, forkuj, wdrażaj u swoich klientów.
