# Aneksy nr 4–8 (polecenia dla agenta na Dellu)

Zapis poleceń wklejanych agentowi po krokach 1–4, w kolejności wysłania. Każdy aneks rozszerza główne instrukcje (Kazik-KOMPLET.md, Aneksy nr 2 i 3) i niczego nie uchyla. Wspólne zakazy: bez Labelwina, bez importu, bez wysyłki, bez zmian w treningu i kolejce, bez promocji adaptera. Każdy wynik to Entwurf zur Prüfung.

## Aneks nr 4: domknięcie części I i przygotowanie kroku B

```text
Aneks nr 4: domknięcie części I i przygotowanie kroku B. Kroki 1–4 pozostają bez zmian. Ścieżka robocza jak dotąd.

A. Wyjaśnij, tylko odczyt:
- Czym jest „bramka zgodności z kluczem”: podaj plik i linię. Czy używa klucza odpowiedzi testu, czy jest bramką dowodów z wyceny produkcyjnej?
- Potwierdź wprost: czy w przebiegu pełnej ścieżki jakakolwiek z 18 pozycji dotarła do bramki dowodów ceny, czy wszystkie zatrzymał brak ilości LV.
- Podaj brakujące punkty raportu, jeśli ich nie ma: wynik samego kodu bez modelu, sprzęt Della, rozkład A/B/C/X w treningu, znaczenie wskaźnika Adapter-000002, zapisy o cynkowaniu dla Frechen 2.3.

B. Poprawka zestawu testowego (tylko dane testowe w ścieżce roboczej, bez zmian w kodzie produkcyjnym):
- Uzupełnij ilości LV w 18 przypadkach. Pokaż mi wartości przed użyciem.
- Powtórz pełną ścieżkę wyceny dla odniesienia i Adapter-003058. Podaj, ile pozycji dociera do modelu, ile cen bez pełnego dowodu zatrzymuje kod i w którym miejscu, ile dociera do wyniku końcowego.
- Tych 18 przypadków traktuj jako zestaw diagnostyczny, nie bramkę odbioru.

C. Jednostki w MDB (najpierw propozycja, wdrożenie po moim „jedziemy”):
- Odczytaj z historycznych MDB z Labelwina, jakie zapisy jednostek tam występują i jaka jest długość pola. Podaj plik i przykłady.
- Zaproponuj tabelę: jednostka z X83 → jednostka w MDB. Nie wymyślaj skrótów, których nie ma w historycznych MDB. Jednostki bez odpowiednika wypisz osobno.
- X83 i X84 zachowują oryginalną jednostkę. Odczyt zwrotny porównuje MDB z X83 przez tę tabelę i zapisuje to w macierzy kontroli.
- Zaproponuj test regresyjny: pozycja sztukowa, metrowa i jednostka bez odpowiednika (ma zatrzymać eksport z czytelnym powodem).

D. Krok B na F108543 Neuwied, dopiero po B i C oraz po moim „jedziemy z tym plikiem”:
- Wyłącz z wyszukiwania wcześniejszą diagnostykę i wszystkie źródła pochodzące z tej oferty. Wypisz je.
- Wynik automatyczny dla wszystkich 165 pozycji: wycenione, otwarte z powodem, ceny bez pełnego dowodu, odczyt zwrotny X84 i MDB, SHA-256 X83 przed i po.
- Arkusz oceny dla mnie: zaproponuj 30–40 pozycji dobranych z każdej rodziny robót i wskaż 10 z nich do wyceny na ślepo. Dla tych 10 nie pokazuj mi wyniku Kazika, dopóki nie oddam własnych wartości.
- Nazwij wynik próbą roboczą. Entwurf zur Prüfung, bez Labelwina, bez importu, bez wysyłki, bez dodawania do treningu i kolejki.
```

### Dopisek do Aneksu nr 4

```text
Dopisek do Aneksu nr 4, tylko odczyt, bez zmian w kodzie:
Dla każdej z 18 pozycji, osobno dla odniesienia i Adapter-003058, podaj w tabeli:
- oczekiwany wynik (wycena z jakiego źródła albo otwarta);
- frazy wyszukiwania, które wygenerował model;
- liczbę kandydatów znalezionych w DATANORM, KFE i archiwum;
- liczbę kandydatów po bramce dowodów i cechę, przez którą odpadli pozostali;
- zapisane powod_otwarcia i brakujacy_dowod;
- etap, na którym pozycja się zatrzymała: wyszukiwanie, bramka przed modelem, wybór modelu, bramka ceny, czas.
Podsumuj: ile pozycji miało zostać wycenionych, a zostało otwartych, i z jakiej przyczyny (brak dowodu w prawdziwych źródłach, puste wyszukiwanie, odrzucenie przez bramkę, odpowiedź X modelu).
Sprawdź osobno, czy dowody podane w starym teście istnieją w rzeczywistych źródłach używanych przez wycenę.
```

## Aneks nr 5: jednostka sztukowa w MDB

```text
Aneks nr 5: jednostka sztukowa w MDB. To jest moje „jedziemy” tylko dla tej jednej poprawki eksportu MDB. Reszta zakazów bez zmian.

Decyzja:
- Przy zapisie MDB jednostkę „Stück” zapisuj jako „St.”. To samo dla wariantów „Stk”, „Stck”, „St” z X83, jeśli oznaczają sztukę; wypisz, które warianty faktycznie występują w posiadanych X83.
- Zamiana dotyczy wyłącznie pola jednostki w MDB. X83 pozostaje nietknięty, a X84 zachowuje jednostkę oryginalną.
- Pozostałe jednostki zapisuj tak, jak występują w historycznych MDB: m, Set, h. Jednostka bez odpowiednika albo dłuższa niż 4 znaki zatrzymuje eksport z czytelnym powodem; nie skracaj jej samodzielnie.

Wdrożenie:
- Przed zmianą zrób kopię zmienianych plików z SHA-256 w ścieżce roboczej i dopisz je do manifestu.
- Tabelę jednostek trzymaj w jednym miejscu (plik konfiguracyjny albo jedna funkcja), nie w kilku.
- Odczyt zwrotny porównuje jednostkę z MDB z jednostką z X83 przez tę tabelę i zapisuje to w macierzy kontroli jako zamianę zamierzoną, nie jako niezgodność.
- Dodaj testy regresyjne: pozycja „Stück” → „St.” w MDB i zgodny odczyt zwrotny; pozycja metrowa bez zmian; jednostka bez odpowiednika zatrzymuje eksport.
- Uruchom wszystkie dotychczasowe testy regresyjne i podaj wynik.

W raporcie podaj:
- zmienione pliki i linie;
- czy zapis „St.” występuje w którymkolwiek historycznym MDB z Labelwina (w pięciu sprawdzonych był „Stck”);
- wynik zapisu i odczytu MDB dla 18 pozycji testowych po poprawce.

Bez Labelwina, bez importu, bez wysyłki.
```

### Dopytanie do Aneksu nr 5

```text
Dopytanie do Aneksu nr 5, tylko odczyt:
- Czy tabela jednostek obsługuje warianty ST, stk i St. (wielkość liter, kropka)? Pokaż tabelę w całości i miejsce w kodzie.
- Zamianę Satz → Set dopisałeś bez mojej decyzji. Podaj, w ilu historycznych MDB występuje Set i dla jakich pozycji. Decyzję podejmę po tej informacji.
- Wypisz wszystkie jednostki z 41 historycznych X83, które dziś zatrzymałyby eksport MDB.
```

## Aneks nr 6: naprawa bramki kandydatów

```text
Aneks nr 6: naprawa bramki kandydatów. To jest moje „jedziemy” wyłącznie dla punktu A. Punkty B i C to tylko odczyt.

A. Poprawka w trainerrecherche.py (okolice linii 184):
- Etykiety ról nadawane przez program (Hauptmaterial i podobne) nie mogą być wymagane w tekście katalogu. Bramka ma sprawdzać cechy wymagane przez LV: funkcję, wymiary, grubość, perforację, powłokę, system.
- Zasada zostaje: cecha jest spełniona tylko wtedy, gdy tekst katalogu wprost ją podaje. Bramki nie luzuj w żaden inny sposób.
- Sprawdź, czy ten sam błąd (etykieta programu szukana w tekście źródła) występuje w innych miejscach: przy osprzęcie, przy dopasowaniu KFE, przy dowodzie czasu, w kalkulationsquellen.py i kfe_belege.py. Wypisz miejsca; napraw tylko te, które są tym samym błędem, i pokaż każdą zmianę.
- Przed zmianą kopia plików z SHA-256 w ścieżce roboczej i wpis do manifestu.
- Dodaj testy regresyjne na prawdziwych tekstach DATANORM: pasujący artykuł przechodzi bramkę; podobny artykuł o złym wymiarze odpada; artykuł bez podanej powłoki odpada przy wymaganej powłoce; pusta lista daje X.
- Uruchom wszystkie dotychczasowe testy i podaj wynik. Wypisz, które z nich sprawdzają przypadek pozytywny (dobry artykuł przechodzi), a które tylko odrzucenie.

B. Dowód czasu, tylko odczyt:
- Wyjaśnij, dlaczego żadna z 18 pozycji nie dostała dopasowanego dowodu czasu: podaj etap, plik i linię. Rozdziel przyczyny: syntetyczne dane testu, puste wyszukiwanie KFE, odrzucenie przez bramkę.
- Jeśli to błąd kodu, zaproponuj poprawkę i poczekaj na moje „jedziemy”.

C. Frazy wyszukiwania, tylko odczyt:
- Pokaż po trzy przykłady fraz odniesienia i Adapter-003058 dla tych samych pozycji oraz kryterium, według którego fraza jest „nieużyteczna”.
- Podaj, skąd program wziął trafienia, gdy model nie podał użytecznych fraz (zapasowe wyszukiwanie: plik i linia).

D. Próba dymna po punkcie A, na prawdziwych danych:
- Przepuść przez pełną ścieżkę 5–8 pozycji z X83 Frechen z różnych rodzin robót, w tym 2.3. Bez używania wcześniejszych wyników Kazika jako dowodu.
- Dla każdej podaj: liczbę kandydatów przed bramką i po niej, wybór, źródło ceny, źródło i podstawę czasu albo powod_otwarcia i brakujacy_dowod.
- Zestawu 18 syntetycznych pozycji nie używaj więcej do oceny pełnej ścieżki. Zostaje tylko do sprawdzania wyboru modelu.

Neuwied nadal czeka na moje „jedziemy z tym plikiem”. Bez Labelwina, bez importu, bez wysyłki, bez zmian w treningu i kolejce.
```

## Aneks nr 7: decyzja o powłoce koryt (E.5)

```text
Aneks nr 7: decyzja o powłoce koryt. To jest moje „jedziemy” dla tej jednej zmiany.

Decyzja użytkownika (E.5):
- Dla koryt kablowych, drabin kablowych i ich osprzętu ze stali: jeśli X83 wymaga „verzinkt”, „sendzimirverzinkt”, „bandverzinkt” albo dopuszcza „feuerverzinkt oder sendzimirverzinkt”, to zapis „verzinkt” w KFE lub w tekście katalogu jest wystarczającym dowodem powłoki.
- Reguła nie obowiązuje, gdy X83 wymaga wyłącznie cynkowania zanurzeniowego (tauchfeuerverzinkt, DIN EN ISO 1461), stali nierdzewnej, aluminium, lakieru lub powłoki proszkowej. Wtedy dowód musi wprost potwierdzać to wykonanie, inaczej pozycja zostaje otwarta.
- Artykuł, którego tekst wprost podaje inne wykonanie (galvanisch verzinkt, Edelstahl, Aluminium, Kunststoff), odpada.
- Reguła dotyczy tylko powłoki. Wymiary, grubość blachy, perforacja i system są sprawdzane jak dotąd.

Wdrożenie:
- Kopia zmienianych plików z SHA-256 w ścieżce roboczej i wpis do manifestu. Zapisz decyzję E.5 w manifest.json.
- Regułę trzymaj w jednym miejscu i stosuj tak samo w wycenie, treningu i sprawdzianach.
- W polu zgodnosc_zestawu lub przeliczenie zapisuj, że powłokę uznano na podstawie decyzji E.5.
- Testy regresyjne: koryto „verzinkt” przy wymaganiu „feuerverzinkt oder sendzimirverzinkt” przechodzi; to samo koryto przy wymaganiu wyłącznie „tauchfeuerverzinkt” zostaje otwarte; artykuł „Edelstahl” przy wymaganiu „verzinkt” odpada; koryto „verzinkt” o złej szerokości odpada.
- Uruchom wszystkie testy i podaj wynik.

Po zmianie:
- Powtórz próbę na pozycjach Frechen, w tym 2.3. Dla każdej podaj źródło ceny, przeliczenie, źródło i podstawę czasu albo powod_otwarcia i brakujacy_dowod.
- Dla 2.3 podaj osobno, czy cena pochodzi z koszyka KFE (wiersz 02.230.0714), i co nadal blokuje zgodność osprzętu katalogowego z systemem.
- Dopisz tę regułę do Anweisung-Eigenkalkulation.md dopiero po mojej zgodzie na brzmienie: zaproponuj jedno zdanie po niemiecku do punktu 2.

Bez Labelwina, bez importu, bez wysyłki, bez wyceny Neuwied.
```

## Aneks nr 8: czego nie pokrywa koszyk KFE (propozycja E.6)

```text
Aneks nr 8, tylko odczyt i propozycja. Bez zmian w kodzie do mojego „jedziemy”.

1. Frechen 2.3: wypisz dokładnie, których wymagań LV koszyk KFE (strona 240, wiersz 02.230.0714 na stronie 241) nie pokrywa. Dla każdego podaj zdanie z X83, to, co mówi KFE (albo że milczy), oraz czy KFE temu przeczy.
2. Podziel wymagania 2.3 na dwie grupy i pokaż podział:
   a) decydujące o cenie i czasie: przedmiot, wymiary, sposób montażu i mocowania, jednostka, zakres osprzętu;
   b) pozostałe cechy produktu: grubość blachy, perforacja, kapturki, powłoka.
3. Podaj wynik 2.3 w dwóch wariantach: przy obecnej bramce oraz gdyby dla wierszy KFE wymagane było wprost tylko a), a cechy z b) nie blokowały ceny, o ile KFE im nie przeczy, i trafiały do raportu jako „niepotwierdzone w KFE”. Dla DATANORM bez zmian.
4. Podaj, ile pozycji w próbie Frechen jest dziś otwartych z powodu cech z grupy b).
5. Wypisz wszystkie zmiany w test_kazik_step2.py i w pozostałych istniejących testach od kroku 2: które testy dodano, które zmieniono, które usunięto i dlaczego. Potwierdź, że żadna wcześniejsza asercja nie została osłabiona.
Decyzję o regule z punktu 3 podejmuję ja.
```

## Decyzje użytkownika zapisane w tych aneksach

| Nr | Decyzja | Stan |
|---|---|---|
| Aneks 5 | „Stück” i warianty w MDB jako „St.” | wdrożone według raportu agenta |
| Aneks 5 | „Satz” → „Set” dopisane przez agenta | czeka na potwierdzenie |
| E.5 | „verzinkt” wystarcza dla koryt, gdy X83 dopuszcza cynkowanie ogniowe lub Sendzimira | wdrożone według raportu agenta |
| E.6 | dla wierszy KFE wprost wymagane tylko cechy decydujące o cenie i czasie | propozycja, bez decyzji |
