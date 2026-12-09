# Aneks nr 2 (stan po kroku 4): diagnoza testu 18 pozycji

Rozszerzenie głównych instrukcji (Kazik-KOMPLET.md, polecenie audytu, Aneks nr 1 w wersji 2). Niczego nie uchyla.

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

Podaj wynik w tym samym układzie co w punkcie 1. To jest pomiar na istniejącym kodzie; jeśli wymaga nowego skryptu, zapisz go pod tmp/kazik-deepseek/ i nie podłączaj do wyceny.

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

## 7. Zaległe punkty

Domknij w tym samym raporcie brakujące punkty z Aneksu nr 1 w wersji 2: odwołania plik + linia dla zmian z kroków 2–4, rozkład A/B/C/X w danych treningowych, rozbicie obu plików z wcześniejszymi testami, wyjaśnienie wskaźnika Adapter-000002, diagnoza otwartej pozycji Frechen 2.3, punkt E.4.

Potwierdź na końcu: kolejka niepowiększona, adapter niepromowany, trener w stanie takim jak w manifest.json albo opisz różnicę.
