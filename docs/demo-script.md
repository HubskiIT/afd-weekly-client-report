# Scenariusz demonstracji dla agencji/klienta

[English 🇬🇧](demo-script.en.md) | **Polski**

Krótka, 10-minutowa demo pokazująca pracę automatyzacji. Używaj tego scriptu do pokazania konceptu decydentom.

## Setup przed demo (5 minut wcześniej)

1. Otwórz n8n dashboard (https://n8n.cloud/ lub localhost:5678)
2. Otwórz Gmail/Outlook w drugiej zakładce (zostaw go na liście maili, żeby pokazać przychodzący raport)
3. Miej gotowy link do Google Maps wizytówki klienta

## Parte 1: Problem (2 minuty)

> "Każdy tydzień ktoś z agencji spędza godzinę, zbierając dane do raportu dla klienta:
>
> - Loguje się do Spreadsheeta i kopiuje liczby sprzedażowe z ostatniego tygodnia
> - Otwiera Google Maps wizytówkę i przepisuje nowe opinie ręcznie
> - Wklepuje to wszystko w Excela albo Worda
> - Doda coś od siebie, czemu sprzedaż wzrosła / spadła
> - Wysyła mailem w czwartek wieczorem, pod pośpiech
>
> Co jeśli to by się zautomatyzowało? Raport gotowy w każdy poniedziałek rano, zanim ktokolwiek wejdzie do biura."

## Część 2: Live demo (6 minut)

### Krok 1: Pokaż workflow (1 minuta)

1. W n8n dashboard: przejdź do workflow
2. "To jest cały proces, które uruchamia się automatycznie co poniedziałek o 7 rano"
3. Pokaż strukturę: Schedule Trigger → Sheets → Scraping Google → Obliczenia → AI podsumowanie → Email → Koniec
4. "8 kroków, zero ręcznego klikania"

### Krok 2: Uruchom workflow (2 minuty)

1. Kliknij Execute (przycisk u góry)
2. Pokaż progress — workflow zbiera dane w real-time
3. Skomentuj co się dzieje:
   - "Właśnie pobraliśmy dane sprzedażowe z ostatniego tygodnia"
   - "Scrapujemy opinie z Google Maps..."
   - "OpenAI generuje podsumowanie..."
   - "Renderujemy HTML maila..."
   - "Wysyłamy mailem..."
4. Czekaj na "Workflow completed"

### Krok 3: Sprawdź maila (2 minuty)

1. Przejdź do drugiej zakładki (Gmail/Outlook)
2. Odśwież skrzynkę (F5 albo przycisk Refresh)
3. Pokaż raport, który właśnie przyszedł — "To jest ten email, który będzie docierać każdy poniedziałek rano"
4. Otwórz go i przewiń — pokaż co zawiera:
   - Przychód tygodnia vs poprzedni tydzień (z % zmianą)
   - Liczba transakcji
   - Średnia wartość koszyka
   - Nowe opinie z Google
   - Średnia ocena
   - **AI-generated opis**, który streszcza co się stało
   - **Konkretna rekomendacja**, co zrobić

## Część 3: Pitch (2 minuty)

> "Zamiast godziny ręcznej pracy tygodniowo, raport sam wpada mailem. Oszczędzamy 4 godziny miesięcznie. A dzięki AI, rekomendacje nie brzmią jak szablon — rzeczywiście opisują to, co się zmieniło w tym tygodniu i co warto zrobić.
>
> Jeśli chcesz to wdrożyć dla Twoich klientów, potrzebujemy:
> - Arkusz Google z Waszymi danymi sprzedażowymi (możemy migrować z Waszego systemu POS)
> - Link do wizytówki Google Maps
> - Email odbiorcy raportu
>
> Reszta to konfiguracja, którą robimy raz — potem zero wsparcia ze strony klienta."

## Część 4: Q&A template

### "Czy mogę zmienić format raportu?"
> "Tak, szablon HTML jest edytowalny. Możemy dodać logo, kolory agencji, inne metryki — cokolwiek chcesz."

### "A jeśli mam więcej niż jednego klienta?"
> "Aktualnie demo robię dla jednego klienta, ale workflow daje się skalować — każdy klient mogłby mieć swój raport o innym czasie."

### "Co się stanie, jeśli API padnie lub Google zmieni strukturę?"
> "Jeśli Firecrawl (scraping Google) nie zadziała, mamy plan B — ręczne wklejenie opinii do arkusza jako dane wejściowe. Jeśli OpenAI API padnie, raport wciąż pójdzie z danymi liczbowymi, tyle że bez AI podsumowania. W praktyce te serwisy są bardzo niezawodne."

### "Ile to kosztuje?"
> "Oszczędzamy 4 godziny pracy miesięcznie, czyli ~$200-400 (w zależności od stawki).
> Koszty API to ~$5-10 miesięcznie (OpenAI, Firecrawl, Resend razem). Zwrot nakładów w tydzień, reszta to oszczędność."

### "Czy to się da zintegrować z naszym systemem POS/CRM?"
> "System POS raczej ma eksport do arkusza Google — od tego momentu nasz workflow bierze dane. Jeśli system ma API, możemy podłączyć się bezpośrednio."

## Tips na żywo

✅ **Pokazuj poddczas klikania**, co się dzieje — nie siedź w ciszy
✅ **Jeśli email nie przyszedł**, to się zdarza (sieć, limit API, itp). Pokaż wersję w n8n workflow output albo maila z wcześniejszego testu
✅ **Nie wchodź w szczegóły techniczne**, chyba że pytają — skupiaj się na wartości biznesowej
✅ **Ustaw oczekiwania**: To demo, dane mock, ale architektura jest gotowa na prawdziwe dane
✅ **Miej przygotowany URL** do Google Maps — odłożony, żeby szybko zaprezentować

---

**Czas demo: 10 minut ➜ Decyzja od klienta: "OK, chcę to mieć"**
