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
