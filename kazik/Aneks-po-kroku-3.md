# Aneks nr 1, wersja 2 (stan po kroku 3)

Ta wersja zastępuje poprzednią wersję Aneksu nr 1. Pozostaje rozszerzeniem głównych instrukcji: pliku Kazik-KOMPLET.md (sekcje A–E) i mojego polecenia audytu.

## Zasady

- Kroki 1–3 są wdrożone i przetestowane. Niczego z nich nie cofaj i nie przerabiaj bez mojej zgody.
- Poniższe punkty audytu wykonaj wyłącznie przez odczyt. Nie wymagają zmian w plikach.
- Krok 4 zaczynasz dopiero po oddaniu tego raportu i moim wyraźnym „jedziemy z krokiem 4”. Na początku raportu napisz jednym akapitem, co dokładnie obejmuje krok 4 w Twoim planie i które pliki zmieni.
- Jeśli coś tutaj kłóci się z głównymi instrukcjami albo z tym, co już wdrożyłeś, opisz sprzeczność i zapytaj mnie.
- Dalej obowiązuje: bez Labelwina, bez importu, bez wysyłki, bez powiększania kolejki, bez promocji adaptera. Każdy wynik to Entwurf zur Prüfung.

## Brakujące punkty audytu

Każde stwierdzenie poprzyj ścieżką pliku i numerem linii. Oddziel to, co przeczytałeś, od założeń.

1. **Co zmieniły kroki 2–3.** Lista zmienionych plików z funkcjami i liniami: bramka dowodów, walidacja źródła ceny, obsługa X, pola diagnostyczne, przeliczenia w preisrechnung.py, blokada promocji w verify_release, odczyt zwrotny X84/MDB, mapa GAEB-ID → rekord MDB. Stan wyjściowy podaj przez odwołanie do manifest.json, bez powtarzania.
2. **Wersja instrukcji.** Czy sekcja A i polecenia etapów z sekcji B zostały już podmienione? Podaj obecny SHA-256 pliku Anweisung-Eigenkalkulation.md i rzeczywisty wpis z dziennika trenera o wczytaniu. Czy trening, wycena i sprawdziany wczytują ten sam pełny plik, czy gdzieś istnieje skrót? Podaj miejsca wczytania.
3. **Odpowiedź X.** Pokaż, gdzie parser i punktacja przyjmują X w zadaniu „Katalogvariante” i w wyborze składnika A/B/C/X oraz jak X jest liczone w wyniku.
4. **Kto liczy.** Dla opakowania, zużycia, czasu na jednostkę i czasu całkowitego wskaż miejsce w kodzie i potwierdź, czy po kroku 2 jakakolwiek z tych wartości nadal pochodzi z odpowiedzi modelu.
5. **Wskaźnik adaptera.** Wyjaśnij, co oznacza wskaźnik Adapter-000002 przy kandydacie Adapter-003058: który adapter jest faktycznie używany w wycenie i w treningu.
6. **Dane treningowe.** Rozkład poprawnych odpowiedzi A/B/C/X w przykładach treningowych oraz czy kolejność kandydatów jest losowana.
7. **Wcześniejsze testy.** Pełne rozbicie plików tmp/Kazik-Komponentenvergleich-003050.json i tmp/Kazik-Positionsvergleich-003049-003050.json: dla każdego przypadku odpowiedź modelu, poprawna odpowiedź i kategoria. Podaj, ile razy model wybrał A, B, C i X.
8. **Punkt E.4.** Czy istnieje pełna oferta X83 z referencyjnym X84 i MDB, której nie ma w treningu, kolejce ani archiwum? Podaj, jak to sprawdziłeś (sumy kontrolne, rodzina, źródło). Jeśli jej nie ma, napisz wprost, czego brakuje.

## Frechen 2.3 po otwarciu pozycji

Pozycja jest otwarta, więc zgodnie z regułą blokady pokaż mi przed jakąkolwiek dalszą zmianą:
- dokładne zdanie z X83, które wymaga cynkowania ogniowego lub Sendzimira, i miejsce, z którego pochodzi (tekst pozycji, nagłówek, uwagi wstępne, załącznik);
- dokładny zapis o cynkowaniu w KFE: strona, wiersz, opis wspólny;
- kandydatów z DATANORM z potwierdzonym rodzajem cynkowania, jeśli tacy są;
- zapisane pola powod_otwarcia i brakujacy_dowod;
- ślad przeliczenia, które zostałoby użyte przy dopasowaniu: 44,15 EUR/m, mnożnik 1,45, stawka robocizny, zaokrąglenia.

Nie zmieniaj reguły dopasowania powierzchni, żeby zamknąć tę pozycję. Decyzję, czy ogólne „verzinkt” w KFE wystarcza, podejmuję ja.

## Przed krokiem 4 i w jego trakcie

- Testy 10/10 i 14/14 to testy kodu. Nie są pomiarem umiejętności adaptera i tak je nazywaj w raportach.
- Zanim zmienisz przykłady treningowe lub harmonogram, zmierz wersję odniesienia i Adapter-003058 na tym samym odseparowanym pakiecie pozycji, przy obecnej instrukcji i obecnych bramkach.
- Zestawy testowe trzymaj osobno od treningu: rozdział po źródle, rodzinie, opisie zakresu i sumie kontrolnej.
- Po kroku 4 podaj osobno: testy kodu, wynik rzeczywistej próby adaptera, kontrolę eksportu.
