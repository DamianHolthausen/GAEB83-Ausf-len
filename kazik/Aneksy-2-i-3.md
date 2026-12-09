# Aneksy nr 2 i nr 3 (stan po kroku 4)

Rozszerzenie głównych instrukcji (Kazik-KOMPLET.md i wcześniejsze polecenia). Niczego nie uchyla. Część I to diagnoza testu 18 pozycji (Aneks nr 2). Część II to próba pełnej oferty ze sprawdzeniem przez użytkownika (Aneks nr 3).

Kolejność: przeszukanie z części II krok A możesz robić równolegle z częścią I, bo oba są tylko odczytem. Wycena z części II krok B startuje dopiero po oddaniu raportu z części I i po mojej zgodzie.

## Stan bazowy i ścieżka robocza

- Kroki 1–4 są wykonane i stanowią bazę: kopia 29 plików z SHA-256 w manifest.json, bramki dowodów, X, 7 pól diagnostycznych, preisrechnung.py, blokada automatycznej promocji w verify_release, odczyt kontekstu, odczyt zwrotny X84/MDB, spójne instrukcje i mapy. Nie cofaj ich i nie wdrażaj ponownie.
- Jedna ścieżka robocza: wszystko, co powstaje w ramach tych aneksów (raport, tabele, skrypty pomiarowe, wyniki powtórzonych testów, kopie MDB do odczytu, X84/MDB i arkusz oceny z części II), zapisuj pod tmp/kazik-deepseek/, w nowym podkatalogu z datą. Podaj jego nazwę na początku raportu.
- Starsze pliki wyników w tmp/ tylko czytaj tam, gdzie leżą. Nie przenoś ich i nie nadpisuj.
- Trening: w czasie diagnozy kandydat ma pozostać Adapter-003058. Jeśli zadanie Windows „Qwen - Dauertraining GAEB” działa i tworzy nowe partie, zgłoś to na początku raportu i zapytaj mnie, zanim cokolwiek z nim zrobisz.
- Oddaj jeden raport w ścieżce roboczej i krótkie podsumowanie w odpowiedzi. Na końcu wypisz punkty, w których czekasz na moją decyzję.

# Część I: diagnoza testu 18 pozycji (Aneks nr 2)

## Zasady

- Ten aneks to wyłącznie diagnoza przez odczyt. Nie zmieniaj kodu, instrukcji, poleceń etapów, przykładów treningowych, kolejki ani wskaźnika adaptera.
- Kroków 1–4 nie cofaj i nie przerabiaj.
- Nie pobieraj i nie trenuj żadnego nowego modelu bez mojej zgody.
- Poprawki proponujesz w raporcie. Wdrażasz je dopiero po moim wyraźnym „jedziemy”.
- Każde stwierdzenie o kodzie poprzyj ścieżką pliku i numerem linii. Oddziel fakty od założeń.

## 1. Na której warstwie liczony jest wynik testu

Odpowiedz wprost: czy 6/12, 2/6, „4 ceny bez pełnego dowodu” i „opakowanie jako podstawa czasu” dotyczą surowej odpowiedzi modelu, czy końcowego wyniku po bramkach z kroku 2?

Podaj tabelę wszystkich 18 przypadków, osobno dla odniesienia i dla Adapter-003058:
- numer przypadku, kategoria, oczekiwany wynik;
- surowa odpowiedź modelu;
- decyzja bramki (przepuszczone / zablokowane i dlaczego);
- wynik końcowy, który trafiłby do X84 i MDB;
- ocena: trafione / błąd, osobno dla warstwy modelu i dla wyniku końcowego.

Jeśli surowe odpowiedzi modelu nie zostały zapisane, wolno powtórzyć test na tych samych 18 przypadkach, bez żadnych zmian w kodzie i danych. Wynik powtórki zapisz w ścieżce roboczej i podaj, czy zgadza się z pierwszym przebiegiem.

Napisz, który adapter jest odniesieniem w tym teście i z jaką wersją instrukcji (SHA-256) oba były mierzone.

Dla sześciu pozostałych pozycji podaj wynik w każdej kategorii osobno: materiał, X, przeliczenie zakupu, źródło czasu, przeliczenie czasu.

## 2. Cztery ceny bez pełnego dowodu

Dla każdego z czterech przypadków pokaż:
- oryginalny opis, ilość i jednostkę pozycji testowej;
- kandydatów i dowody podane modelowi;
- który obowiązkowy dowód był niepełny (artykuł, cena, jednostka ceny, zużycie, zgodność zestawu);
- zapisane wartości pól powod_otwarcia, brakujacy_dowod, zrodlo_ceny, przeliczenie, zgodnosc_zestawu;
- czy cena dotarła do wyniku końcowego i eksportu, czy istniała tylko w surowej odpowiedzi;
- funkcję i linię, która powinna była ją zablokować, oraz powód, dla którego tego nie zrobiła.

Zaklasyfikuj każdy przypadek do jednej z grup:
- A: luka w bramce lub walidacji (kod przepuścił cenę);
- B: bramka zablokowała, a test policzył surową odpowiedź modelu;
- C: odczyt źródła oznaczył dowód jako pełny, choć nim nie był;
- D: błędne oczekiwanie w samym przypadku testowym.

## 3. Opakowanie jako podstawa czasu

- Skąd wzięła się ta podstawa: z odpowiedzi modelu, z kfe_bezug.py czy z innego miejsca? Podaj plik i linię.
- Dlaczego reguła 1 m / 1 szt. z kroku 2 jej nie zastąpiła?
- Czy po kroku 2 jakakolwiek wartość czasu, opakowania lub zużycia nadal pochodzi z odpowiedzi modelu? Wymień wszystkie takie miejsca.

## 4. Wynik samego kodu, bez modelu

Policz na tych samych 18 przypadkach wynik reguły bez modelu: po bramce dowodów wybierz kandydata, jeśli dokładnie jeden spełnia wszystkie obowiązkowe cechy, w każdym innym przypadku X. Czas i przeliczenia liczy kod.

Podaj wynik w tym samym układzie co w punkcie 1. To jest pomiar na istniejącym kodzie; jeśli wymaga nowego skryptu, zapisz go w ścieżce roboczej i nie podłączaj do wyceny.

## 5. Dane do decyzji o modelu

Tylko zebranie danych, bez pobierania i bez treningu:
- sprzęt Della: procesor, RAM, karta graficzna i jej pamięć;
- czas jednej partii treningowej i czas odpowiedzi na jedną pozycję przy Qwen3-0.6B;
- czy na dysku są już inne modele lokalne i jakie;
- co w kodzie trzeba by zmienić, żeby uruchomić ten sam test na innym modelu bazowym bez adaptera (plik i linia, sama lista).

## 6. Zestaw testowy

- Tych 18 przypadków po analizie błędów staje się zestawem diagnostycznym. Nie używaj go więcej jako bramki odbioru.
- Zaproponuj nowy odseparowany zestaw do odbioru, 40–60 pozycji, z tymi samymi kategoriami. Podaj, z jakich źródeł go zbudujesz i jak sprawdzisz brak przecieku (suma kontrolna, rodzina, opis zakresu). Nie buduj go jeszcze.
- Każdy z pięciu potwierdzonych błędów ma po naprawie dostać własny test regresyjny kodu. Na razie tylko je opisz.

## 7. Zaległe punkty audytu

Domknij w tym samym raporcie. Lista jest kompletna, nie potrzebujesz do niej wcześniejszych aneksów:
- lista plików, funkcji i linii zmienionych w krokach 2–4;
- miejsca wczytania instrukcji w treningu, wycenie i sprawdzianach oraz rzeczywisty wpis z dziennika trenera z obecnym SHA-256;
- gdzie parser i punktacja przyjmują X w zadaniu „Katalogvariante” i w wyborze składnika A/B/C/X;
- rozkład poprawnych odpowiedzi A/B/C/X w przykładach treningowych i czy kolejność kandydatów jest losowana;
- rozbicie plików tmp/Kazik-Komponentenvergleich-003050.json i tmp/Kazik-Positionsvergleich-003049-003050.json: dla każdego przypadku odpowiedź modelu, poprawna odpowiedź, kategoria;
- co oznacza wskaźnik Adapter-000002 przy kandydacie Adapter-003058 i który adapter faktycznie liczy wycenę;
- Frechen 2.3: dokładne zdanie o cynkowaniu z X83 i miejsce, z którego pochodzi, zapis z KFE (strona, wiersz, opis wspólny), zapisane pola powod_otwarcia i brakujacy_dowod. Reguły dopasowania powierzchni nie zmieniaj; decyzję podejmuję ja.

Potwierdź na końcu: kolejka niepowiększona, adapter niepromowany, trener w stanie takim jak w manifest.json albo opisz różnicę.

# Część II: próba pełnej oferty ze sprawdzeniem przez użytkownika (Aneks nr 3)

Referencją w tej próbie jest moja ocena, nie plik wzorcowy. Zastępuje to brakujący komplet X83 + X84 + MDB z punktu E.4.

## Krok A: znajdź na tym komputerze ofertę X83 bez wyceny

Zasady przeszukania:
- Tylko odczyt. Niczego nie przenoś, nie kopiuj poza ścieżkę roboczą, nie zmieniaj i nie usuwaj.
- Szukaj na wszystkich dyskach lokalnych plików GAEB zapytań: .x83, .d83, .p83, także w archiwach ZIP, jeśli da się je odczytać bez rozpakowywania w miejscu.
- Otwieraj wyłącznie pliki GAEB i pliki źródeł Kazika. Innych dokumentów nie czytaj.
- Nie uruchamiaj Labelwina. Bazy MDB czytaj tylko na lokalnych kopiach.

Dla każdego znalezionego X83 z co najmniej 20 pozycjami do wyceny podaj:
- ścieżkę, sumę SHA-256, datę pliku, numer projektu, odbiorcę, liczbę pozycji i rodziny robót;
- czy istnieje jakakolwiek wycena tej oferty: X84, D84, MDB, XLSX, PDF, pozycje archiwum. Sprawdzaj po numerze projektu, odbiorcy i dopasowaniu opisów pozycji, nie po nazwie folderu;
- czy plik lub jego pozycje są w treningu, kolejce albo spisie źródeł, i w jakiej postaci (sam opis czy z cenami i czasami);
- liczbę pozycji objętych zgodą FAGSI;
- poziom ekspozycji: 0 = nigdzie nie występuje i nie ma wyceny; 1 = same opisy były w treningu lub kolejce; 2 = istnieje wycena w źródłach.

Wynik kroku A:
- Tabela kandydatów posortowana od najniższej ekspozycji. Przy każdym napisz, czego nie dało się sprawdzić.
- Zaproponuj jeden plik i poczekaj na moją zgodę. Sam potwierdzę, czy oferta nie była wyceniana w Labelwinie.
- Jeśli nie ma żadnego pliku o ekspozycji 0 lub 1, napisz to wprost. Wtedy plan B to X83 Frechen.

Plan B, Frechen. Jeśli do niego dojdzie, przed startem podaj dodatkowo:
- zapisane wyniki wcześniejszych prób Kazika na Frechen; nie mogą być użyte jako dowód ani trafić do wyszukiwania;
- liczbę pozycji z tej samej grupy KFE co 2.3; te pozycje i samą 2.3 licz w wyniku osobno, bo były użyte przy poprawkach;
- ile pozycji otworzy wymóg cynkowania ogniowego lub Sendzimira; czekaj na moją decyzję w tej sprawie.

## Krok B: wycena, dopiero po moim „jedziemy z tym plikiem”

- Na czas próby wyłącz z wyszukiwania wszystkie źródła pochodzące z tej samej oferty. Wypisz, które wyłączyłeś.
- Kazik zapisuje X84, MDB i raport dowodów. Raport dla każdej pozycji: OZ, GAEB-ID, artykuł, źródło ceny, przeliczenie, źródło i podstawa czasu albo powod_otwarcia i brakujacy_dowod.
- Przygotuj dla mnie arkusz oceny: jedna linia na pozycję, pole oceny (dobrze / zły materiał / zła cena lub czas / powinna być otwarta) i pole uwagi.
- Automatycznie sprawdź i podaj osobno: liczbę cen bez pełnego dowodu, SHA-256 X83 przed i po, wynik odczytu zwrotnego X84 i MDB.
- Nazwij wynik zgodnie z ekspozycją: przy poziomie 1 lub 2 to próba robocza, nie niezależny odbiór.
- Moich ocen i wyniku nie dodawaj do treningu ani kolejki bez mojej zgody.
- Wynik pozostaje Entwurf zur Prüfung. Bez Labelwina, bez importu, bez wysyłki.
