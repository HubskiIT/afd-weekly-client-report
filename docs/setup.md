# Instrukcja wdrożenia: Automatyczny Tygodniowy Raport

[English 🇬🇧](setup.en.md) | **Polski**

Przewodnik krok po kroku od setupu do pierwszego raportu wysłanego mailem.

> **Co dostajesz w tym repo:** gotowy, zwalidowany workflow n8n
> (`workflows/weekly-report.json`) do zaimportowania na dowolną instancję n8n
> (cloud lub self-hosted). Do uruchomienia potrzebujesz tylko: kluczy API
> (sekcja poniżej), arkusza Google z danymi i uzupełnienia node'a "Konfiguracja".
> Szacowany czas wdrożenia od zera: **1–2 godziny**.

## Faza 1: Przygotowanie API (30-60 minut)

### 1.1 OpenAI API

1. Wejdź na https://platform.openai.com/
2. Zaloguj się lub załóż konto
3. Przejdź do "API keys" → "Create new secret key"
4. Skopiuj klucz do `.env`, pole `OPENAI_API_KEY`

**Koszt:** ~$0.10-0.30 na raport (GPT-4 mini, krótkie prompt)

### 1.2 Firecrawl API

1. Wejdź na https://firecrawl.dev/
2. Zaloguj się lub załóż konto (GitHub sign-in dostępny)
3. Dashboard → API Keys → Copy key
4. Skopiuj klucz do `.env`, pole `FIRECRAWL_API_KEY`

**Koszt:** Darmowy tier 25 scrape'ów dziennie (wystarczy dla demo)

### 1.3 Resend API

1. Wejdź na https://resend.com/
2. Zaloguj się lub załóż konto (email potrzebny)
3. Settings → API Keys → Create new key
4. Skopiuj klucz do `.env`, pole `RESEND_API_KEY`
5. **Ważne**: Zweryfikuj domenę nadawcy w "Domains" (Resend daje darmową subdomenę resend.dev, używaj jej na start)

**Koszt:** Darmowy tier 100 maili dziennie (wystarczy dla demo)

### 1.4 Google Maps Business URL

1. Wejdź na publiczną wizytówkę klienta na Google Maps
2. Skopiuj URL (np. `https://www.google.com/maps/place/Sklep+ABC/...`)
3. Wklej do `.env`, pole `GOOGLE_MAPS_BUSINESS_URL`

### 1.5 Email odbiorcy

Wpisz testowy email do `.env`, pole `REPORT_RECIPIENT_EMAIL` (na początek Twój własny, żeby testować wysyłkę)

## Faza 2: Setup n8n (30 minut)

### 2.1 Zainstaluj lub zaloguj się do n8n

**Opcja A: n8n cloud (szybciej)**
- Wejdź na https://n8n.cloud/
- Sign up → potwierdź email
- Powinieneś być w dashboard n8n

**Opcja B: Self-hosted Docker (bardziej zaawansowane)**
```bash
docker run -d -it \
  -p 5678:5678 \
  -e DB_TYPE=sqlite \
  -e GENERIC_TIMEZONE=Europe/Warsaw \
  n8nio/n8n
```
Potem http://localhost:5678

### 2.2 Utwórz Credentials dla każdego API

W n8n dashboard:
1. Przejdź do **Credentials** (lewy panel)
2. **Create** → **OpenAI**
   - API Key: (z kroku 1.1)
   - Save
3. **Create** → **HTTP Header Auth** (dla Firecrawl)
   - Name: Firecrawl
   - Header key: "Authorization"
   - Header value: "Bearer " + klucz z kroku 1.2
   - Save
4. **Create** → **HTTP Header Auth** (dla Resend)
   - Name: Resend
   - Header key: "Authorization"
   - Header value: "Bearer " + klucz z kroku 1.3
   - Save

## Faza 3: Import gotowego workflow

1. W n8n: **Workflows → Import from File** → wybierz `workflows/weekly-report.json`
2. Otwórz node **Konfiguracja** i uzupełnij 4 pola:
   - `business_name` — nazwa firmy klienta (pojawia się w nagłówku raportu i temacie maila)
   - `google_maps_url` — publiczny URL wizytówki Google Maps
   - `recipient_email` — adres odbiorcy raportu (na czas testów: Twój własny)
   - `sender_email` — nadawca; na start zostaw `Raporty <onboarding@resend.dev>`
3. Podepnij credentials do 4 node'ów (utworzone w Fazie 2):
   - "Pobierz dane sprzedazy" → Google Sheets OAuth2
   - "Pobierz opinie (Firecrawl)" → Header Auth z kluczem Firecrawl
   - "Podsumowanie AI (OpenAI)" → Header Auth z kluczem OpenAI
   - "Wyslij email (Resend)" → Header Auth z kluczem Resend
4. W node "Pobierz dane sprzedazy" wskaż swój arkusz (URL) i zakładkę `sales`

### Struktura workflow (8 node'ów)

1. **Poniedzialek 7:00** (Schedule Trigger) — cron: poniedziałek 7:00, strefa Europe/Warsaw
2. **Konfiguracja** (Set) — nazwa firmy, URL wizytówki Google Maps, email odbiorcy i nadawcy — **jedyne miejsce do edycji przy wdrożeniu u nowego klienta**
3. **Pobierz dane sprzedazy** (Google Sheets) — czyta zakładkę `sales` (kolumny jak w `mock-data/sales-example.csv`)
4. **Pobierz opinie (Firecrawl)** (HTTP Request) — scrape wizytówki z ekstrakcją JSON (ocena, liczba opinii, najnowsze opinie); błąd scrapingu **nie zatrzymuje** raportu
5. **Agregacja i obliczenia** (Code) — delty % tydzień do tygodnia, parsowanie opinii, budowa promptu dla AI
6. **Podsumowanie AI (OpenAI)** (HTTP Request) — gpt-4o-mini, odpowiedź JSON `{summary, recommendation}`; awaria OpenAI **nie zatrzymuje** raportu (fallback liczbowy)
7. **Renderuj raport HTML** (Code) — wypełnia szablon `templates/report-template.html`
8. **Wyslij email (Resend)** (HTTP Request) — POST do api.resend.com/emails

## Faza 4: Testowanie przed wdrożeniem

Przed uruchomieniem crona (aby nie wysyłać testowych maili każdy dzień):

1. **Uruchom workflow ręcznie** — przycisk "Execute" w n8n
2. **Sprawdź każdy krok** — przejdź po node'ach, czy dane są poprawne
3. **Sprawdź email** — czy raport przyszedł na skrzynkę odbiorcy
4. **Jeśli email wpadł do spamu** — upewnij się, że Resend ma zweryfikowaną domenę (sekcja 1.3)

## Faza 5: Włączenie crona

Gdy testy przeszły pomyślnie:

1. W workflow, kliknij na **Schedule Trigger**
2. Ustaw:
   - **Recurrence:** Weekly
   - **Day of week:** Monday
   - **Hour:** 7 (rano)
3. **Activate workflow** — przycisk u góry prawej
4. Workflow uruchomi się automatycznie każdy poniedziałek o 7:00

## Troubleshooting

### Email wpadł do spamu
- ✅ Sprawdzić, czy Resend ma zweryfikowaną domenę
- ✅ Używać darmowej subdomeny resend.dev na start
- ✅ Jeśli używasz własnej domeny: SPF, DKIM, DMARC rekordy w DNS

### Firecrawl nie scrape'a opinii
- ✅ Sprawdzić, czy URL Google Maps jest publiczny
- ✅ Jeśli Google zmienił strukturę strony: plan B to ręczne wklejenie opinii do arkusza jako dane wejściowe

### OpenAI generuje dziwne podsumowania
- ✅ Zmień prompt w node OpenAI Chat — bardziej konkretne instrukcje
- ✅ Test z różnymi danymi sprzedażowymi

### Koszty przekraczają budżet
- ✅ Zmień model OpenAI z gpt-4 na gpt-4-mini (taniej, wystarczająco dobre)
- ✅ Zmniej frecję raportów (np. co 2 tygodnie zamiast co tydzień)

## Sprawdzenie poprawności setupu

Szybka lista do pozaznaczania:

- [ ] OpenAI API key działa (test: https://platform.openai.com/account/api-keys)
- [ ] Firecrawl API key działa (test: wysyłka scrape na publiczną stronę)
- [ ] Resend API key działa (test: wysyłka testowego maila z dashbordu Resend)
- [ ] Google Maps URL jest publiczny (możesz go otworzyć w incognito)
- [ ] n8n credentials są skonfigurowane dla każdego API
- [ ] Workflow został zaimportowany i nie ma błędów w node'ach
- [ ] Workflow wykonany ręcznie wygeneruje i wyśle email
- [ ] Email dotrze do skrzynki odbiorcy (lub przynajmniej do spamu, jeśli domena nie zweryfikowana)

## Następne kroki

1. Uruchom workflow ręcznie w n8n (patrz Faza 4)
2. Sprawdź wygenerowany HTML raport w mailu
3. Jeśli wszystko OK → aktywuj cron (Faza 5)
4. W kolejnym poniedziałku raport powinien przyjść automatycznie rano
