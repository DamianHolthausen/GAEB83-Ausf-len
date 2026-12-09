# Aneks nr 9: decyzja E.6 o dopasowaniu wierszy KFE i uzupełnienie testów

To jest moje „jedziemy” wyłącznie dla zmian opisanych w tym aneksie. Rozszerza główne instrukcje i wcześniejsze aneksy, niczego nie uchyla. Jeśli część tych punktów już wykonałeś, nie powtarzaj jej, tylko podaj stan.

## Zabezpieczenia

- Przed pierwszą zmianą uruchom wszystkie testy i zapisz wynik wyjściowy (oczekiwane 28/28). Podaj liczbę testów wykonanych i pominiętych; testy odczytu zwrotnego mają skipUnless na szablon bazy.
- Przed zmianą zrób kopię każdego zmienianego pliku z SHA-256 w ścieżce roboczej tmp/kazik-deepseek/ i dopisz ją do manifestu.
- Zmieniaj tylko to, czego wymaga ten aneks. Kroków 1–4, E.5, eksportu MDB i blokady promocji adaptera nie ruszaj.
- Jeśli po zmianie nie przejdzie jakikolwiek wcześniejszy test, zatrzymaj się i pokaż mi błąd. Nie zmieniaj testu po to, żeby przeszedł. Jedyny wyjątek jest nazwany niżej w części „Testy”.
- Jeśli coś w tym aneksie kłóci się z kodem albo wcześniejszymi decyzjami, opisz sprzeczność i zapytaj mnie.
- Bez Labelwina, bez importu, bez wysyłki, bez wyceny Neuwied, bez zmian w treningu, kolejce i wskaźniku adaptera. Każdy wynik to Entwurf zur Prüfung.

## Decyzja użytkownika E.6

Dotyczy wierszy KFE i czasów z pozycji archiwalnych. Dla artykułów z DATANORM bramka zostaje bez zmian.

1. Dopasowanie wymaga zgodności: rodzaju roboty i przedmiotu, jednostki, sposobu montażu oraz wymiaru lub klasy wymiaru.
2. Gdy wymiar z LV leży między dwoma wariantami tego samego wiersza KFE, wybierz najbliższy większy wariant. Wymiar poza zakresem wariantów zostawia pozycję otwartą.
3. Roboty towarzyszące i cechy opisane w LV, których KFE nie wymienia (mocowanie, drobny materiał, podłączenie, odpylanie i wywóz gruzu, kapturki, dobór zawiesi do nośności, perforacja dopuszczona opisem wspólnym), nie blokują wyceny, jeśli KFE im nie przeczy. Każdą zapisz w raporcie jako uwagę do sprawdzenia.
4. Sprzeczność z KFE (inny przedmiot, inny sposób montażu, wykluczone wykonanie) zostawia pozycję otwartą.
5. Główny materiał pozycji nadal wymaga ceny z dowodem: DATANORM, zakup tego samego artykułu z archiwum albo wartość materiału z dopasowanego wiersza KFE. Bez tego pozycja jest otwarta.
6. Bez zmian pozostają: kolejność źródeł ceny, reguła 1 m / 1 szt., mnożniki, E.5, wyjątek FAGSI i zestawy niewyspecyfikowane.

## Wdrożenie E.6

- Zapisz decyzję E.6 w manifest.json.
- Reguła ma być w jednym miejscu i działać tak samo w wycenie, treningu i sprawdzianach.
- Dodaj stan pozycji „kalkuliert mit Hinweis”, liczony osobno od „kalkuliert” i od otwartych.
- Uwagi zapisuj w polu zgodnosc_zestawu albo w nowym polu uwagi, razem z podstawą: E.6 i numer punktu.
- Uwagi trafiają tylko do raportu i arkusza oceny, nigdy do tekstu LV w X84 lub MDB.

## Testy

Nowe testy regresyjne dla E.6:
- koryto 60 × 400 z zawiesiami: wycenione z wiersza KFE, z uwagami o perforacji i doborze zawiesi;
- bruzda 30 × 30 przy wariantach 25 × 25 i 35 × 35: wybrany 35 × 35, uwaga o analogii;
- wymiar większy niż największy wariant: otwarta;
- inny sposób montażu niż w KFE: otwarta;
- pozycja z głównym materiałem bez ceny: otwarta mimo dopasowanego czasu;
- artykuł z DATANORM bez wymaganej cechy: nadal odpada.

Jedyny wcześniejszy test, który wolno zmienić:
- test_e5_kfe_basket_logs_finish_and_keeps_unproved_extra_scope_open koliduje z E.6. Dostosuj go do E.6, nie usuwaj. Pokaż pełny podgląd zmiany i napisz, co test sprawdza po zmianie.

Uzupełnienie testów jednostek MDB:
- Dodaj do test_confirmed_mdb_unit_aliases warianty ST, stk i St. z historycznych X83. Jeśli dziś nie przechodzą, pokaż to, zanim poprawisz tabelę jednostek.
- Zamiana Satz → Set zostaje, akceptuję.
- Podaj, co eksport robi z jednostką nieznaną, ale nie dłuższą niż 4 znaki (psch, kg, m2, Std). Tego zachowania nie zmieniaj bez mojej decyzji.
- Wypisz wszystkie jednostki występujące w X83 Frechen i F108543 Neuwied oraz to, jak każda zostanie zapisana w MDB albo czy zatrzyma eksport.

Na końcu uruchom wszystkie testy i podaj wynik z liczbą wykonanych i pominiętych.

## Po zmianie

- Powtórz próbę pięciu pozycji Frechen (2.3, 2.27, 2.46, 3.12, 5.28). Dla każdej podaj: stan, źródło ceny, przeliczenie, źródło i podstawę czasu, uwagi albo powod_otwarcia i brakujacy_dowod.
- Potwierdź SHA-256 X83 przed i po.
- Zaproponuj brzmienie E.6 po niemiecku do punktu 4 instrukcji, w krótkich zdaniach. Do pliku Anweisung-Eigenkalkulation.md wpisz je dopiero po mojej akceptacji.

## Raport

Jeden raport w ścieżce roboczej i krótkie podsumowanie w odpowiedzi:
- zmienione pliki z numerami linii i kopie z SHA-256;
- wynik testów przed i po;
- wynik pięciu pozycji Frechen;
- lista jednostek z obu ofert;
- punkty, w których czekasz na moją decyzję.

---

# Poprawka wdrożenia E.6 (po zatrzymaniu na teście „ohne Formstücke”)

Pierwsze wdrożenie E.6 dopuściło koszyk KFE z zapisem „ohne Formstücke” mimo wymaganego „Sonderformstück”. Wcześniejszy test to wykrył, wdrożenie zostało zatrzymane, a pliki produkcyjne przywrócone z kopii. Poniższy tekst jest poleceniem poprawki.

```text
Poprawka wdrożenia E.6, moje „jedziemy” dla tej zmiany:
- Zasada E.6 punkt 4 ma pierwszeństwo przed punktem 3. Jeśli KFE wprost wyłącza element wymagany przez LV („ohne …”, „nicht enthalten”, „ausgenommen”, „zuzüglich”, „gesondert”), to jest sprzeczność i pozycja zostaje otwarta. Milczenie KFE to tylko brak jakiejkolwiek wzmianki.
- Wymagany przez LV element, który jest osobnym przedmiotem z własnym materiałem (np. Sonderformstück, Formstück, Abzweig, Bogen), nie jest robotą towarzyszącą z punktu 3. Bez dowodu zostawia pozycję otwartą.
- Wcześniejszy test z „ohne Formstücke” ma przejść bez żadnej zmiany w teście.
- Dodaj test: koszyk KFE milczy o kapturkach → wyceniona z uwagą; koszyk KFE pisze „ohne Schutzkappen” przy wymaganych kapturkach → otwarta.
- Kolejność jak w Aneksie nr 9: kopie z SHA-256, wszystkie testy przed i po, zatrzymanie przy każdym błędzie wcześniejszego testu.
- Przed ponownym wdrożeniem potwierdź, że SHA-256 plików produkcyjnych zgadzają się ze stanem sprzed E.6.
Potem powtórz próbę pięciu pozycji Frechen.
```

---

# Decyzja o jednostkach w MDB (kg, m2, paus, pusta jednostka)

Ustalenia agenta z 15 historycznych MDB: `kg` występuje w STB.mdb (1 pozycja), `m2` w BFBB1.mdb (16 pozycji), `paus` nie występuje. Frechen OZ 8.14 („Rauchmelder Standard”, ilość 60, GAEB-ID I94157) ma w X83 pustą jednostkę. Neuwied ma wszystkie jednostki zmapowane.

Do wklejenia po zakończeniu poprawki E.6 i próby Frechen:

```text
Jednostki w MDB, moje „jedziemy” dla tej zmiany:
- kg i m2 zapisuj w MDB bez zmiany. Podstawa: występują w historycznych STB.mdb i BFBB1.mdb.
- paus zapisuj bez zmiany.
- Pusta jednostka w X83 nadal zatrzymuje eksport z komunikatem zawierającym OZ i GAEB-ID. Nie uzupełniaj jej samodzielnie. Zaproponuj, jak mogę podać jednostkę dla pojedynczej pozycji w osobnym pliku decyzji, bez zmiany X83.
- Dodaj testy: kg i m2 przechodzą bez zmiany; pusta jednostka zatrzymuje eksport.
- Kopie z SHA-256, wszystkie testy przed i po.
```

Wariant: jeśli Labelwin ma dostać `psch` zamiast `paus`, druga linia brzmi „paus zapisuj jako psch”. Zapisu `paus` nie potwierdzono w historycznych MDB.

---

# Rozstrzygnięcie E.1 / E.6 (wysłane agentowi, zapisane w manifest.json)

Agent zgłosił sprzeczność: E.1 wymaga, żeby koszyk KFE potwierdzał pełny zakres pozycji, a E.6 punkt 3 pozwala wycenić pozycję z uwagą, gdy KFE milczy o robotach towarzyszących. Decyzja użytkownika: E.6 jest wyjątkiem od E.1.

```text
Decyzja: tak. E.6 jest wyjątkiem od E.1 dla koszyków KFE.
- Koszyk KFE wolno użyć, gdy potwierdza główny zakres pozycji (rodzaj roboty i przedmiot, jednostka, sposób montażu, wymiar lub klasa wymiaru) i nie przeczy żadnemu wymaganiu LV.
- Roboty towarzyszące i cechy, o których KFE milczy, nie blokują wyceny. Pozycja dostaje stan „kalkuliert mit Hinweis” i uwagę w raporcie.
- Z E.1 pozostaje bez zmian: dla tego samego zakresu nie mieszaj koszyka KFE z pojedynczymi artykułami i nie rozbijaj sumy koszyka na artykuły.
- Zapisz to rozstrzygnięcie w manifest.json przy E.1 i E.6.
Wdróż E.6 według Aneksu nr 9 i powtórz próbę pięciu pozycji Frechen.

Jednostki kg, m2, paus i pusta jednostka: na razie bez zmian w kodzie. Podaj tylko, czy kg, m2 i paus występują w historycznych MDB z Labelwina i w jakim zapisie, oraz pokaż pełny opis pozycji Frechen OZ 8.14 z pustą jednostką.
```

---

# Pytanie kontrolne: kto wykonuje wycenę

Cel: potwierdzić, że decyzje wyceny podejmuje kod Kazika i lokalny model, a agent tylko poprawia kod i uruchamia próby.

```text
Pytanie kontrolne, tylko odczyt:
- Potwierdź, że w próbach Frechen i w planowanej próbie Neuwied wszystkie decyzje wyceny (frazy wyszukiwania, wybór artykułu, wybór wiersza KFE, cena, czas, stan pozycji) podejmuje kod Kazika i lokalny model, a nie Ty.
- Dla skryptów proba.py, proba-frechen.py i podsumuj-frechen.py podaj, które funkcje produkcyjne wywołują (plik i linia) i czy zawierają jakąkolwiek własną logikę doboru, filtrowania albo liczenia. Jeśli tak, wypisz ją.
- Podaj, czy w którejkolwiek próbie ręcznie podałeś artykuł, wiersz KFE, cenę, czas albo frazę wyszukiwania.
- Dla ostatniej próby pięciu pozycji Frechen rozpisz dla każdej pozycji, co zrobił model (frazy, wybór A/B/C/X), a co kod.
Zasada na przyszłość: Ty poprawiasz kod i instrukcje po mojej decyzji, wycenę wykonuje wyłącznie Kazik. Jeśli próba wymaga Twojej ingerencji w wynik, zatrzymaj się i zgłoś to.
```

---

# Stan decyzji po Aneksie nr 9

| Nr | Decyzja | Stan |
|---|---|---|
| E.5 | „verzinkt” wystarcza dla koryt, gdy X83 dopuszcza cynkowanie ogniowe lub Sendzimira | wdrożone, wpisane do punktu 2 instrukcji |
| E.6 | dla wierszy KFE wymagany wprost tylko główny zakres; reszta jako uwaga | zatwierdzone, pierwsze wdrożenie cofnięte, poprawka w kolejce |
| E.1 / E.6 | E.6 jest wyjątkiem od E.1 dla koszyków KFE | zatwierdzone, zapisane w manifeście |
| Jednostki | Stück i warianty → St.; Satz → Set | wdrożone |
| Jednostki | kg, m2, paus bez zmiany; pusta zatrzymuje eksport | do wysłania po poprawce E.6 |
| Kontrola | kto wykonuje wycenę | pytanie w kolejce, bez odpowiedzi |
