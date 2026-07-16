# Projekt 3: Automatyczny tygodniowy raport dla klienta agencji

Brief techniczny do wklejenia w Claude Code. Gotowy prompt startowy znajdziesz w sekcji 9.

## 1. Cel i kontekst biznesowy

Agencja obsługuje małą firmę (sklep, gabinet, salon). Co tydzień albo co miesiąc ktoś ręcznie zbiera dane do raportu dla klienta: sprzedaż, opinie Google, czasem statystyki social media. Zajmuje to godzinę albo dwie i zwykle jest robione na ostatnią chwilę. Automatyzacja zbiera te dane sama i wysyła gotowy raport mailem w każdy poniedziałek rano.

Dlaczego akurat ten zakres na demo. Pełna wersja z prawdziwym API Google Business Profile i prawdziwym API Meta Insights wymagałaby zatwierdzenia dostępu przez Google i Meta, co bywa procesem trwającym tygodnie i nie zależy od Ciebie ani od tempa pracy. Do portfolio liczy się to, żeby demo działało i dało się je pokazać szybko, dlatego architektura poniżej omija te wąskie gardła, ale jest zaprojektowana tak, żeby prawdziwe API dało się podłączyć później bez przebudowy całości.

## 2. Zakres MVP, czyli co budujemy teraz

1. Dane sprzedażowe. Arkusz Google z przykładowymi danymi, symulujący eksport z systemu POS albo sklepu internetowego.
2. Opinie Google. Scraping publicznej wizytówki Google Maps przez Firecrawl. To omija konieczność zatwierdzenia API przez Google, więc da się to zbudować w kilka godzin zamiast czekać tygodniami na dostęp.
3. Podsumowanie AI. OpenAI generuje krótki, ludzki opis zmian tydzień do tygodnia oraz jedną konkretną rekomendację.
4. Raport w formie HTML wysyłany mailem. Rezygnujemy z PDF na starcie, bo generowanie PDF dokłada dodatkową zależność, którą można dodać później jako rozszerzenie.
5. Harmonogram. Cron w n8n uruchamiający cały przepływ w każdy poniedziałek o 7:00.

## 3. Co zostawiamy jako rozszerzenie, nie buduj tego teraz

1. Prawdziwe statystyki social media przez Meta Insights API, bo wymaga weryfikacji biznesowej konta Meta Developer, co jest osobnym, długim procesem.
2. Prawdziwe Google Business Profile API zamiast scrapingu, bo wymaga zgłoszenia legitymate business use case do Google.
3. Generowanie ładnego PDF zamiast HTML.
4. Panel do obsługi wielu klientów naraz (multi tenant), na razie jeden przykładowy klient wystarczy do pokazania konceptu.

## 4. Architektura krok po kroku

1. Trigger. Schedule Trigger w n8n, cron ustawiony na poniedziałek 7:00.
2. Pobranie danych sprzedażowych. Node Google Sheets, odczyt zakładki z przykładowymi danymi tygodniowymi (przychód, liczba transakcji, średnia wartość koszyka).
3. Pobranie opinii. Wywołanie Firecrawl (scrape publicznego URL wizytówki Google Maps), wyciągnięcie ocen i treści najnowszych opinii.
4. Agregacja i obliczenia. Node Code (JavaScript), liczy zmiany procentowe tydzień do tygodnia dla sprzedaży oraz średnią ocenę i liczbę nowych opinii.
5. Podsumowanie AI. Node HTTP Request albo natywny node OpenAI, prompt z danymi liczbowymi, zwraca dwa, trzy zdania podsumowania po polsku plus jedną rekomendację.
6. Renderowanie raportu. Node Code wypełnia szablon HTML (patrz plik szablon_raportu.html) danymi z poprzednich kroków.
7. Wysyłka maila. HTTP Request do Resend API (albo node Gmail, patrz sekcja 6), treść HTML jako body maila.
8. Archiwizacja, opcjonalnie. Zapis kopii raportu jako nowy wiersz w arkuszu Google albo strona w Notion, przydatne jako historia dla klienta agencji.

## 5. Wybór narzędzi: pluginy, skille, MCP i API

Sprawdziłem katalog claudemarketplaces.com pod kątem tego, co realnie przyspieszy budowę tego projektu w Claude Code.

Automatyzacja i workflow n8n. MCP n8n-mcp (czlonkowski/n8n-mcp) to dokładnie ten sam konektor, który mam już aktywny w tej sesji Cowork, więc znasz już jego działanie z naszej rozmowy. Daje dostęp do ponad 2000 node'ów n8n wraz z dokumentacją oraz do biblioteki ponad 2300 gotowych szablonów workflow. Dlaczego warto go mieć też w Claude Code: pozwala tworzyć, walidować i wdrażać workflow n8n bezpośrednio przez API zamiast klikać ręcznie w interfejsie, a wbudowana walidacja wielopoziomowa (validate_node, potem validate_workflow) łapie błędy w konfiguracji nodów, zanim jeszcze uruchomisz workflow na produkcji. Instalacja: darmowy tier na dashboard.n8n-mcp.com (100 wywołań dziennie, wystarczy na budowę i testy demo) albo self-host przez npx, Docker albo Railway, jeśli wolisz nie zależeć od limitu.

Skill do kodu w n8n. n8n-code-javascript (czlonkowski/n8n-skills). Dlaczego akurat ten: node Code w kroku 4 architektury (obliczanie delty tydzień do tygodnia) to najczęstsze źródło błędów w n8n, bo dostęp do danych z poprzednich nodów i format zwracanej wartości mają swoją specyfikę, która nie jest oczywista. Ten skill uczy Claude Code, jak to robić poprawnie za pierwszym razem.

Scraping opinii Google. Firecrawl, ten sam konektor, który mam już podłączony w tej sesji Cowork (mcp__firecrawl-mcp), więc nie trzeba dodatkowej instalacji, wystarczy przekazać go też do configu Claude Code albo wywoływać jego REST API bezpośrednio z node'a HTTP Request w n8n. Plan B, gdyby konkretna strona sprawiała problem: Scrapling MCP Server, stealth HTTP i przeglądarka z omijaniem zabezpieczeń typu Cloudflare, 62 tysiące instalacji w katalogu, dobra alternatywa jeśli Google zmieni strukturę strony wizytówki.

Wysyłka maila. Resend MCP Server (friendlygeorge/resend-mcp-server), 18 narzędzi obejmujących pełne API Resend, w tym wysyłkę pojedynczych i masowych maili oraz zarządzanie domenami nadawcy. Dlaczego akurat to, a nie standardowy node Gmail w n8n: Resend ma darmowy plan wystarczający na tygodniowe raporty, prostsze uwierzytelnienie jednym kluczem API zamiast OAuth Google, oraz lepszą dostarczalność dla maili wysyłanych automatycznie, co ma znaczenie, żeby raport nie wpadł klientowi agencji do spamu. W samym n8n nie ma natywnego node'a Resend, więc wywołujesz ich REST API zwykłym node'em HTTP Request z nagłówkiem Authorization Bearer i kluczem API. Plan B: standardowy node Gmail w n8n, jeśli wolisz zostać przy jednym koncie Google i nie zakładać kolejnego konta usługowego.

Generowanie dokumentu, jeśli i kiedy dojdziemy do rozszerzenia z PDF. Skill pdf-generator (jwynia/agent-skills), tryb scratch pozwala budować dokument z danych w formacie JSON, z tabelami, tekstem i obrazami, bez dodatkowych zależności poza Deno. Instalacja do projektu w Claude Code, jedna komenda w terminalu:

```
npx -y skills add jwynia/agent-skills --skill pdf-generator --agent claude-code
```

Archiwizacja w Notion, jeśli klient agencji pracuje w Notion zamiast arkuszy. Skill notion-automation (claude-office-skills) opisuje wprost wzorzec cotygodniowych podsumowań mailowych budowanych z zapytań do bazy, czyli dokładnie nasz przypadek użycia, warto po niego sięgnąć przy projektowaniu archiwum raportów.

Podsumowanie wyboru. Do samej budowy tego projektu w Claude Code realnie potrzebujesz trzech rzeczy z katalogu: n8n-mcp (masz już aktywny tutaj, dodaj też do Claude Code), Firecrawl (masz już aktywny tutaj) oraz Resend MCP albo zwykły klucz API Resend wywoływany z n8n. Skill pdf-generator i notion-automation to opcje na później, gdy demo będzie działać i zechcesz je rozbudować.

## 6. Stack techniczny, podsumowanie

1. n8n jako orchestrator (self-hosted albo n8n cloud)
2. Google Sheets API, dane sprzedażowe (mock)
3. Firecrawl API, scraping opinii Google
4. OpenAI API, generowanie podsumowania w języku naturalnym
5. Resend API (albo Gmail node w n8n), wysyłka maila
6. Opcjonalnie Google Drive albo Notion API, archiwizacja raportów

## 7. Struktura plików do repo

```
projekt3-tygodniowy-raport/
  workflows/
    weekly-report.json          eksport workflow n8n
  templates/
    report-template.html        szablon HTML z placeholderami
  mock-data/
    sales-example.csv           przykładowe dane sprzedażowe
  docs/
    setup.md                    instrukcja wdrożenia krok po kroku
    demo-script.md               scenariusz do pokazania agencji
  .env.example
  README.md
```

## 8. Zmienne środowiskowe

```
OPENAI_API_KEY=
FIRECRAWL_API_KEY=
RESEND_API_KEY=
GOOGLE_SHEETS_CREDENTIALS=
GOOGLE_MAPS_BUSINESS_URL=          publiczny link do wizytówki, do scrapingu opinii
REPORT_RECIPIENT_EMAIL=            adres testowy, w demo Twój własny
```

## 9. Przykładowy schemat danych raportu, JSON

```json
{
  "period": {
    "from": "2026-07-06",
    "to": "2026-07-12"
  },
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
  "ai_summary": "Sprzedaż spadła o 12 procent względem poprzedniego tygodnia, mimo to opinie klientów pozostają bardzo dobre. Warto sprawdzić, czy promocja z zeszłego miesiąca nadal jest aktywna na stronie.",
  "recommendation": "Sprawdź, czy oferta promocyjna z czerwca nadal wyświetla się na stronie głównej."
}
```

## 10. Plan budowy w fazach

1. Setup i dane mock, 2 do 3 godzin. Arkusz Google z przykładowymi danymi, konfiguracja n8n, zmienne środowiskowe.
2. Scraping opinii przez Firecrawl, 2 godziny. Wywołanie, parsowanie odpowiedzi, obsługa przypadku braku nowych opinii.
3. Agregacja i obliczenia delty, 1 do 2 godzin. Node Code, testy na przykładowych danych z różnych tygodni.
4. Podsumowanie AI, 1 do 2 godzin. Dopracowanie promptu, żeby podsumowanie brzmiało konkretnie, a nie ogólnikowo.
5. Szablon HTML i wysyłka maila, 2 do 3 godzin. Czytelny układ, test wyświetlania w Gmailu i Outlooku.
6. Testy end to end i dopracowanie, 2 godziny. Pełny przebieg od triggera do maila, obsługa błędów, np. brak danych w arkuszu.

Łącznie realnie 10 do 14 godzin pracy, rozłożone na kilka dni, nie trzeba robić tego jednym ciągiem.

## 11. Gotowy prompt startowy do Claude Code

Wklej to jako pierwszą wiadomość w nowej sesji Claude Code, w folderze projektu:

```
Buduję demo automatyzacji dla portfolio: automatyczny tygodniowy raport dla klienta
agencji marketingowej. Pełny brief techniczny znajduje się w pliku
projekt3_tygodniowy_raport_brief.md w tym folderze, przeczytaj go w całości przed
rozpoczęciem pracy.

Zacznij od fazy 1 z sekcji 10 briefu: stwórz strukturę plików z sekcji 7, plik
.env.example z sekcji 8, oraz przykładowy plik CSV z danymi sprzedażowymi na
kilka tygodni wstecz (mock_dane_sprzedaz.csv, dołączony obok tego pliku, możesz
go rozbudować).

Do budowy i walidacji workflow n8n używaj MCP n8n-mcp, jeśli jest podłączony w
tej sesji. Trzymaj się zasady z sekcji 5: najpierw sprawdź dostępne szablony
przez search_templates, zanim zaczniesz budować node po nodzie od zera.

Po każdej fazie z sekcji 10 zatrzymaj się i pokaż mi co powstało, zanim
przejdziesz do kolejnej. Nie buduj niczego z sekcji 3 briefu (rozszerzenia),
dopóki nie poproszę wprost.
```

## 12. Pitch dla agencji

Jak macie klienta, u którego robicie ręcznie tygodniowe raporty i zajmuje to godzinę, mogę to zautomatyzować tak, że raport sam wpada na maila w każdy poniedziałek o siódmej rano, zamiast być klikany w pośpiechu w czwartek wieczorem.

Liczby do case study: z 60 minut ręcznej pracy tygodniowo do 0 minut, raport gotowy zanim ktokolwiek w agencji zacznie dzień pracy.

## 13. Ryzyka i plan B

1. Scraping opinii Google może się zepsuć, jeśli Google zmieni strukturę strony wizytówki. Plan B: przełączenie na Scrapling MCP Server albo tymczasowe ręczne wklejanie linku do arkusza jako dane wejściowe.
2. Koszt OpenAI API. Przy skali kilku wywołań tygodniowo koszt jest pomijalny, nie ma potrzeby optymalizacji na tym etapie.
3. Dostarczalność maila. Upewnij się, że domena nadawcy w Resend ma poprawnie zweryfikowane rekordy SPF i DKIM, inaczej raport może wpadać do spamu, co podważyłoby sens całej automatyzacji.
4. Dostęp do n8n-mcp. Darmowy tier ma limit 100 wywołań dziennie, przy intensywnej pracy nad workflow można go wyczerpać w jeden dzień, wtedy self-hosting przez npx albo Docker jest szybkim wyjściem.
