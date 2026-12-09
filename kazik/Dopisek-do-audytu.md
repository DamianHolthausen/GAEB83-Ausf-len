# Aneks nr 1 do głównych instrukcji

To jest rozszerzenie głównych instrukcji, czyli pliku Kazik-KOMPLET.md (sekcje A–E) i mojego polecenia audytu. Traktuj wszystkie trzy teksty jako jedno zadanie.

- Aneks niczego nie zastępuje ani nie uchyla. Dokłada dodatkowe punkty do audytu i do planu.
- Wykonaj go w tym samym raporcie, nie jako osobną pracę.
- Jeśli coś w aneksie kłóci się z głównymi instrukcjami, nie rozstrzygaj sam: opisz sprzeczność w raporcie i zapytaj mnie.
- Zakaz zmian obowiązuje dalej: tylko audyt i plan, czekasz na moje „jedziemy z tym planem”.
- Kolejne uzupełnienia będę oznaczać jako Aneks nr 2, nr 3 itd. Obowiązują wszystkie naraz.

Na początku raportu zapisz stan wyjściowy:
- czy zadanie Windows „Qwen - Dauertraining GAEB” działa;
- ostatni zapisany adapter i numer partii;
- stan kolejki (przerobione / w kolejce);
- SHA-256 obecnego pliku Lernbestand/Gesamtangebote/Anweisung-Eigenkalkulation.md.

Zasada raportu:
- Każde stwierdzenie o kodzie poprzyj ścieżką pliku i numerem linii.
- Oddziel wyraźnie to, co przeczytałeś w kodzie, od założeń. Czego nie sprawdziłeś, oznacz jako niesprawdzone.

Sprawdź dodatkowo te pliki:
- KI_Trainer/Dauertraining-GAEB/angebotsentwurf.py i fagsi_archiv.py;
- Lernbestand/Werkzeuge/kfe_bezug.py i moduł ćwiczeń składnikowych;
- Lernbestand/Gesamtangebote/angebotspruefung.py, angebot_mdb_schreiben.ps1, Prüfreserve.json, FAGSI-Archivfreigabe.json;
- natywny eksporter X84 i parser pozycji używane przez angebotsdateien.py.

Odpowiedz na te pytania:
1. Wersja instrukcji. Czy trening, wycena i sprawdziany wczytują ten sam pełny plik instrukcji? Czy istnieje skrócona kopia lub skrót tworzony w kodzie? Podaj wszystkie miejsca wczytania.
2. Odpowiedź X. Jak parser i punktacja traktują X w zadaniu „Katalogvariante” (dziś polecenie dopuszcza tylko A albo B) oraz w wyborze składnika A/B/C/X? Czy X jest przyjmowane, odrzucane, czy liczone jako błąd?
3. Frechen 2.3. Pokaż rzeczywisty ślad obliczenia z pliku wyniku: skąd pochodzi 44,15 EUR/m, w którym miejscu kodu wchodzi mnożnik 1,45, jaka stawka robocizny, jakie zaokrąglenia, jak powstaje 105,26 EUR i 4315,66 EUR.
4. Kto liczy. Dla opakowania, zużycia, czasu na jednostkę i czasu całkowitego wskaż, czy wartość liczy kod, czy bierze ją z odpowiedzi modelu.
5. Dane treningowe. Podaj rozkład poprawnych odpowiedzi A/B/C/X w przykładach treningowych i sprawdź, czy kolejność kandydatów jest losowana.
6. Wyniki testów. Sprawdź, czy z plików tmp/Kazik-Komponentenvergleich-003050.json i tmp/Kazik-Positionsvergleich-003049-003050.json da się odczytać dla każdego przypadku odpowiedź modelu i poprawną odpowiedź. Jeśli tak, podaj zestawienie.
7. Punkt E.4. Czy istnieje pełna oferta X83 z referencyjnym X84 i MDB, której nie ma w treningu, kolejce ani archiwum? Jeśli nie, napisz wprost, czego brakuje.

W planie wdrożenia dodaj:
- ponowny pomiar wersji odniesienia na tym samym pakiecie po podmianie instrukcji i poleceń etapów;
- zabezpieczenie, że kolejka nie zostanie powiększona, a adapter nie zostanie automatycznie wypromowany w trakcie prac.
