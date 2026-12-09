# Aneks 11 – decyzje użytkownika, P5–P7 i pełna Neuwied (2026-12-09)

Blok do wklejenia Codexowi w całości.

```
Decyzje użytkownika – wdrażasz po kolei, każdy punkt z testem, kopia przed zmianą, manifest z SHA-256 (sumy „po” zapisywane po każdym etapie osobno). Decyzje dopisz do Anweisung-Eigenkalkulation.md (punkt 6) i Preisregeln.json.

1. MIEDŹ (zmiana P6)
- Kupfernotiz.json = stała stawka ustawiana przez użytkownika, bez daty i źródła. Teraz 1 145 €/100 kg. Kazik zawsze jej używa. Pozycja kablowa otwarta tylko, gdy stawki w pliku brak.
- Nic nie doliczamy (bez 1% Bezugskosten).
- DATANORM: dopłata €/m = (stawka − baza z rekordu B) × kg/km ÷ 100 000. Doliczana do ceny zakupu PRZED mnożnikiem – mnożnik 1,45 obejmuje cenę bazową i miedź.
- KFE: wszędzie stawka użytkownika. Dla koszyków z własną bazą Cu (np. Cu 890) doliczyć (stawka − baza KFE) × waga Cu z KFE ÷ 100 000 do materiału netto, przed mnożnikiem 1,45.
- Uwaga przy każdym kablu z miedzią: „Cu-Zuschlag mit fester Kupferbasis <stawka> €/100 kg”.
- MDB dla Labelwina: jak w historycznych eksportach – miedź wliczona w EK, pola cugewicht/cudel/cumenge = 0, cubruttomulti = 1.

2. ROBOCIZNA
- Zawsze 92 €/h dla wszystkich pozycji. Stawki 55 i 112 nie są używane – usuń je z reguł lub oznacz jako nieużywane.

3. SPOSÓB UKŁADANIA (P7 – potwierdzone)
- „fertig verlegt” bez sposobu układania → KFE 01.23 (istniejąca trasa), uwaga „Verlegeart nicht angegeben, Kabeltrasse angenommen”, stan najwyżej „kalkuliert mit Hinweis”.

4. E.7 – NOWE BRZMIENIE (zastępuje poprzednie)
- NSHV: zawsze wycenia użytkownik. Kazik zostawia otwartą, „Manuell kalkulieren”.
- NSUV / UV / Unterverteilung, Zähleranschlusssäule, Zählerschrank:
  – rozpisane na części z ilościami i opisem (obudowa, aparaty, liczby sztuk) → Kazik wycenia część po części, z dowodem ceny i czasu dla każdej części; brak dowodu jednej części → pozycja otwarta;
  – opisane ogólnie, bez ilości lub bez dokładnego opisu → otwarta, „Manuell kalkulieren”.
- Pokaż klasyfikację Neuwied 1.1.1.1.10, 1.1.1.1.20, 1.1.1.1.30, 1.1.5.1.10, 1.2.3.1.580, 1.2.4.1.120: krótki opis, czy rozpisane z ilościami, decyzja.

5. P5 – wdrożyć zgodnie z wcześniejszym planem
- Lista „Anforderungen aus Vorbemerkungen” z cytatem i linią X83 na początku szkicu.
- Pozycje z pasującym składnikiem: uwaga „Vorbemerkung prüfen: <cytat>”, stan najwyżej „kalkuliert mit Hinweis”, bez zmiany artykułu i ceny.
- Normy DIN/VDE/VOB, napięcia sieci, skale rysunków nie dają uwagi.

6. KONTROLA PRZED PEŁNYM PRZEBIEGIEM
- Przelicz Neuwied 1.1.2.1.210, .220, .230 ze stawką 1 145. Oczekiwane (sprawdzone ręcznie):
  .210: 15,2883 + 93,4206 = 108,7089 × 1,45 = 157,6279 + 41,40 = 199,03 €/m
  .220: 19,9047 + 120,7517 = 140,6564 × 1,45 = 203,9518 + 47,84 = 251,79 €/m
  .230: 1,5483 + 3,2976 = 4,8459 × 1,45 = 7,0266 + 6,44 = 13,47 €/m
- Frechen 2.27 (koszyk KFE) zmieni cenę przez miedź – pokaż przed/po z rozbiciem.
- Pokaż stan i uwagę 1.1.2.1.230 oraz opis nadrzędny grupy KFE 01.13 (czy obejmuje wciąganie w rurę).
- Wszystkie dotychczasowe testy zielone, żaden nie usunięty ani osłabiony.

7. PEŁNA WYCENA NEUWIED F108543 (165 pozycji)
- Po zaliczeniu punktu 6. Ten sam adapter (Adapter-003058), bez modelu 4B.
- Usypianie i Windows Update wstrzymane na czas przebiegu, potem przywrócone.
- Raport: stany pozycji, źródła cen i czasów, powody otwarcia wg rodziny, lista wycenionych (artykuł, cena zakupu, Cu, czas, cena €/jm, uwagi), suma netto wycenionych, czas przebiegu.
- Wynik: „Entwurf zur Prüfung”. Bez Labelwina, bez importu, bez wysyłki.

8. TRENING i 4B
- Trening wyłączony do oceny wyniku Neuwied przez użytkownika.
- Test 4 wariantów (4B) dopiero po tej ocenie.
```

---

## Dopisek po kontroli 06 (2026-12-09, ok. 17:15)

Wynik kontroli: ceny 1.1.2.1.210 = 199,03 €/m, .220 = 251,79 €/m, .230 = 13,47 €/m, Frechen 2.27 = 23,42 → 26,26 €/m (korekta Cu KFE (1145 − 890) × 768 ÷ 100 000 = 1,9584 €/m). Wszystkie sprawdzone ręcznie co do centa. FAGSI po zmianie w etapie 04: 72 ceny archiwalne, 0 różnic na 120 pozycjach F106487, OZ 1.1.1.1.10 pusta ze statusem „Manuell kalkulieren”.

Klasyfikacja E.7 Neuwied: 1.1.1.1.10 NSHV, 1.1.1.1.20 NSUV (ilości „ca.”, aparat „1x 160 A” bez typu) i 1.1.1.1.30 Zähleranschlusssäule (bez listy części) – ręcznie; 1.1.5.1.10, 1.2.3.1.580, 1.2.4.1.120 – zwykła ścieżka.

Uwaga dla użytkownika: opis NSUV 1.1.1.1.20 jest prawie dosłowną kopią NSHV 1.1.1.1.10 (te same 21× D02, 21× RCD, ok. 35× 1B10A, 60× 3B16A). Możliwy błąd kopiowania w LV – do wyjaśnienia pytaniem do projektanta (Bieterfrage).

Blok do wklejenia Codexowi **po zakończeniu pełnej Neuwied** (nie przerywać wyceny):

```
Po zakończeniu pełnej Neuwied, przed kolejnymi zmianami:

P5 – zawęzić:
1. Uwaga „Vorbemerkung prüfen” tylko gdy cytat zawiera konkretne wymaganie materiałowe (np. halogenfrei, E30/E90/Funktionserhalt, konkretny Fabrikat/Typ, RAL/Farbe artykułu, IP/IK) ORAZ rodzaj składnika pozycji pasuje (kabel ↔ halogenfrei/Funktionserhalt; osprzęt ↔ Fabrikat/Farbe/IP).
2. Nie traktować jako wymagań: obowiązków organizacyjnych (zgłoszenia, dokumentacja, rewizje, datenblätter), skal rysunków, ogólnych klauzul „gleichwertig”.
3. Cytat zawsze jako pełne zdanie, bez duplikatów (ten sam tekst w kilku liniach = jedna uwaga).
4. Test: Frechen 2.27 nie dostaje uwagi o zgłaszaniu zmian; osprzęt Frechen dostaje uwagę Busch-Jäger Busch-Balance SI / ocean.

preisstand: dla cen DATANORM wpisywać „DATANORM <dostawca> <data pakietu>”, „historisch” tylko dla cen z archiwum ofert.
```

Otwarte pytanie do Codexa: czego dotyczą pliki `blad-importu-przed-korekta` i `kontrola-import-przed-korekt…` w folderze aneksu 11 i czy błąd naprawiono przed startem pełnej wyceny.

---

## Przyspieszenie wyceny (do kolejki po zakończeniu pełnej Neuwied)

Stan: 64–92 s na pozycję, ok. 3 h na 165 pozycji Neuwied. Przyczyna nieznana – najpierw pomiar. Bieżącego przebiegu nie przerywać ani nie mierzyć w trakcie.

```
Po zakończeniu pełnej Neuwied – przyspieszenie, najpierw pomiar, bez zmiany wyników:

1. Pomiar: na 10 pozycjach Neuwied (różne rodziny) zmierz czas każdego etapu: wczytanie modelu, wywołania modelu (liczba i czas), wyszukiwanie DATANORM, wyszukiwanie KFE, odczyt archiwum, bramki, zapis. Tabela: etap, łączny czas, % całości.
2. Propozycja: 3 największe zyski z szacunkiem oszczędności. Do rozważenia: model ładowany raz na przebieg, indeksy w pamięci, cache wyników wyszukiwania, pomijanie modelu gdy decyzję podejmuje kod (E.7, Manuell kalkulieren), równoległe liczenie pozycji (ile rdzeni/RAM ma Dell).
3. Warunek: po przyspieszeniu te same 50 pozycji Neuwied i 5 kontroli Frechen muszą dać identyczne wyniki (stany, ceny, uwagi) – porównanie pozycja po pozycji. Wszystkie testy zielone.
Nic nie wdrażaj przed moją akceptacją propozycji.
```

### Analiza czasu już teraz – sam odczyt zapisów, bez przerywania przebiegu

```
Nie przerywaj wyceny i nie uruchamiaj niczego obciążającego. Tylko odczyt zapisanych checkpointów i logów bieżącego przebiegu Neuwied:

1. Czas każdej zapisanej pozycji (różnica znaczników czasu): min, średnia, max, suma.
2. Czas wg rodziny, wg stanu (kalkuliert / mit Hinweis / offen / Manuell kalkulieren) i wg tego, czy model był wywołany.
3. 10 najwolniejszych pozycji: OZ, czas, ile wywołań modelu, ile wyszukiwań DATANORM/KFE, czy było archiwum.
4. Czy pozycje „Manuell kalkulieren” (E.7) też trwają długo – jeśli tak, to czas idzie na nic.
5. Na tej podstawie: co prawdopodobnie zjada czas i 3 propozycje przyspieszenia z szacunkiem oszczędności. Oddziel fakty z logów od przypuszczeń.
Nic nie zmieniaj w kodzie.
```

---

## Decyzja: zatrzymać pełną Neuwied (stan 71/165), naprawić zestawy

Powód: z 71 pozycji wycenione tylko 3 kable; najwolniejsze pozycje (osprzęt 4449, ok. 2,2 min/poz.) i tak kończą otwarte. Proponowane przyspieszenia dawały 10–20 min na ok. 4 h. Kazik nie składa zestawów wymienionych w LV (np. 1.1.2.3.20: Hager A1 + Rahmen + Schalterdose + 8 m NYM 3x2,5). Zgodnie z regułą użytkownika „zestaw niewyspecyfikowany pusty” – zestaw wyspecyfikowany ma być wyceniony.

```
Zatrzymaj wycenę Neuwied po zapisie bieżącej pozycji. Zachowaj wszystkie zapisane wyniki. Przywróć usypianie i Windows Update. Trening wyłączony.

Potem wdrażasz po kolei, każdy punkt z testem, kopia przed zmianą, manifest SHA-256:

1. Licznik czasu etapów w każdej pozycji: model (liczba wywołań i czas), DATANORM, KFE, archiwum, bramki. Zapis w checkpoincie.

2. Wczesne zakończenie: gdy brak obowiązkowego dowodu przesądza o otwarciu pozycji, nie szukać dalszych składników. Wynik pozycji (stan, powód) bez zmian.

3. Zestawy wyspecyfikowane w LV (zasada użytkownika: zestaw niewyspecyfikowany pusty → wyspecyfikowany wyceniamy):
– gdy LV wymienia części (np. Steckdose + Rahmen + Schalterdose + „8 m Mantelleitung 3x2,5mm²”), Kazik wycenia część po części: każda część z dowodem ceny (DATANORM z miedzią wg P6 / archiwum / KFE), ilość części z LV, czas z KFE dla całego zestawu lub sumy części;
– producent podany w LV (np. Hager A1) → szukać tego producenta; inny producent tylko z uwagą „gleichwertig”;
– brak dowodu dla którejkolwiek części → pozycja otwarta z nazwą brakującej części;
– „inkl. Leitungsanteil” BEZ długości → otwarta, powód „Länge Leitungsanteil fehlt”;
– drobny materiał (Befestigungs-/Kleinmaterial) nie blokuje – uwaga, jeśli brak dowodu.
Testy: 1.1.2.3.20 (Doppelsteckdose Hager A1 + 8 m NYM-J 3x2,5) wyceniona z rozbiciem; 1.1.2.1.170 (Stromkreiszuleitung bez długości) otwarta.

4. P5 zawęzić i poprawić preisstand – według bloku z Aneksu 11 (dopisek po kontroli 06).

5. Ponowna wycena tylko pozycji rodziny 4449 i 4441 z pierwszych 71 Neuwied + 5 kontroli Frechen + 3 kable (.210/.220/.230 muszą zostać 199,03 / 251,79 / 13,47).
Raport: ile wycenionych przed/po, każda nowo wyceniona z rozbiciem części (artykuł, cena, Cu, ilość, czas, cena €/jm), tabela czasu etapów.
Wszystkie testy zielone. Czekaj na moją ocenę przed dalszą wyceną.
```

---

## Przebieg próby po zatrzymaniu Neuwied (2026-12-09)

- Pełna Neuwied zatrzymana po zapisie pozycji 80; 80 checkpointów z SHA-256. Usypianie i Windows Update przywrócone, trening zatrzymany, nadzór przebiegu usunięty.
- Punkty 1–4 wdrożone, 66 testów zaliczonych.
- Kontrola kabli: 199,03 / 251,79 / 13,47 €/m – zgodne.
- 1.1.2.3.20 (Doppelsteckdose Hager A1 + Rahmen + Schalterdose + 8 m NYM-J 3x2,5): **97,23 €/szt.**, osobne dowody dla czterech składników. Zgrubna ocena rzędu wielkości: materiał ok. 40 € po ×1,45, robocizna ok. 57 € (ok. 37 min) – wiarygodne; dokładne sprawdzenie po rozbiciu w raporcie.
- 1.1.2.1.170 (Stromkreiszuleitung bez długości): otwarta – zgodnie z regułą.
- Kontrola Frechen wykazała, że uwaga P5 o IP 44 dla osprzętu trafiała do pozycji koryta – poprawione.
- Korekta: Codex chciał zachować stare ceny kontroli Frechen i przeliczyć tylko uwagi. Polecono przeliczyć 5 kontroli Frechen i 3 kable w całości ostateczną wersją kodu, z ceną i uwagami przed/po oraz SHA-256 kodu.
- Codex miał w źródłach nieaktualną kopię Aneksu 11 (bez sekcji „Decyzja: zatrzymać pełną Neuwied”) – pracował z treści wklejonej w czacie.
- Postęp: o 18:10 19 z 45 pozycji, średnio **39,7 s/poz.** (przed zmianami ok. 88 s) – wczesne zakończenie przyspieszyło ok. dwukrotnie. Szacowany koniec ok. 18:50. Usypianie wyłączone na czas próby, skrypt `czuwaj-zasilanie.ps1` przywraca 120 min po zakończeniu.

Do sprawdzenia w raporcie końcowym: liczba wycenionych pozycji 4449 (przed: 0), rozbicie zestawu 97,23 € co do centa, ceny 5 kontroli Frechen (2.27 = 26,26 €/m), brak cen z internetu, tabela czasu etapów.

---

## Raport próby 45 pozycji i decyzje o Leitungsanteil (2026-12-09 wieczór)

Wynik próby: Neuwied 4/40 wycenione (przed 3), Frechen 3/5 bez zmian. 1.1.2.3.20 = 97,23 €/szt. sprawdzone ręcznie co do centa (materiał 36,6670 + robocizna 23,7667 + 36,8000). Ceny wyłącznie z DATANORM Sonepar/ELDIS. Kontrole: kable 199,03 / 251,79 / 13,47, Frechen 2.3 / 2.27 / 5.28 = 105,26 / 26,26 / 14,62 – bez zmian; zbędna uwaga P5 przy 2.27 usunięta.
Główna blokada: „Länge Leitungsanteil fehlt” w 23 pozycjach. Czas: model 99,5% (29 wywołań, 2 378 s, ok. 82 s/wywołanie); DATANORM+KFE+bramki < 13 s.

Decyzje użytkownika:
1. „inkl. Leitungsanteil” bez długości → 15 m na punkt, uwaga „Leitungslänge angenommen: 15 m”.
2. Przekrój, gdy LV go nie podaje: gniazdko/łącznik 230V → NYM-J 3x2,5; oprawa/Leuchtenauslass 230V → NYM-J 3x1,5; E-Anschluß 230V → NYM-J 3x2,5; E-Anschluß 400V do 6,5 kW → NYM-J 5x2,5; do 12 kW → NYM-J 5x4; do 28 kW → NYM-J 5x10. Przekrój podany w LV ma pierwszeństwo.
3. Czas układania tego przewodu: KFE 01.050.1300, 3,0 min/m, uwaga „Verlegeart nicht angegeben”.

```
Raport przyjęty. Decyzje użytkownika – wdrażasz po kolei, każdy punkt z testem, kopia przed zmianą, manifest SHA-256, decyzje dopisz do Anweisung-Eigenkalkulation.md i Preisregeln.json:

1. Leitungsanteil bez długości: 15 m na punkt, uwaga „Leitungslänge angenommen: 15 m”. Długość podana w LV ma pierwszeństwo.

2. Przekrój, gdy LV go nie podaje (podany w LV ma pierwszeństwo):
– gniazdko / łącznik 230V → NYM-J 3x2,5
– oprawa / Leuchtenauslass 230V → NYM-J 3x1,5
– E-Anschluß 230V (urządzenie) → NYM-J 3x2,5
– E-Anschluß 400V do 6,5 kW → NYM-J 5x2,5
– E-Anschluß 400V do 12 kW → NYM-J 5x4
– E-Anschluß 400V do 28 kW → NYM-J 5x10
Uwaga „Leitungsquerschnitt angenommen: <typ>”. Moc powyżej 28 kW lub brak mocy przy 400V → otwarta.

3. Czas układania tego przewodu: KFE 01.050.1300, 3,0 min/m, uwaga „Verlegeart nicht angegeben”. Miedź wg P6 (1 145, z mnożnikiem 1,45).

4. Sprawdź z tekstu DATANORM: 0899734 ma „erhöhter Berührungsschutz”, 0898501 to ramka 2-fach właściwej serii. Jeśli nie – popraw wybór i pokaż.

5. Model (99,5% czasu, 82 s/wywołanie): na 3 wywołaniach pokaż długość promptu i odpowiedzi w tokenach, czy działa tryb thinking Qwen3, max_new_tokens, CPU/GPU. Zaproponuj zmianę (np. enable_thinking=False, limit tokenów) i zmierz na tych samych 3 wywołaniach – decyzje muszą być identyczne. Nie wdrażaj bez mojej akceptacji.

6. Ponów próbę tych samych 40 pozycji Neuwied + 5 kontroli Frechen + 3 kable (199,03 / 251,79 / 13,47 bez zmian).
Raport: wycenione przed/po, każda nowo wyceniona z rozbiciem (artykuły, ceny, Cu, długość, przekrój, czas, cena €/jm, uwagi), lista pozostałych otwartych z powodem, tabela czasu etapów.
Trening wyłączony. Usypianie zablokowane na czas próby i przywrócone po niej.
```

---

## Diagnoza wolnego modelu (82 s/wywołanie) – blok do wklejenia

Stan: thinking już wyłączony (hipoteza obalona); Codex testuje 4 vs 8 wątków CPU. Przyczyna nieznana – pełny pomiar.

```
Przerwij test wątków. Zrób pełną diagnozę czasu modelu – tylko pomiar, bez zmiany wycen i bez zmiany kodu produkcyjnego (osobny skrypt w tmp/).

A. Stan obecny – dla 3 rzeczywistych wywołań z próby (różne pozycje), tabela:
1. Tokeny promptu (wejście) i tokeny odpowiedzi (wyjście).
2. Czas prefill (przetwarzanie promptu) i czas generowania osobno; tokeny/s dla obu.
3. Ustawienia: biblioteka i wersja (transformers/llama.cpp/Ollama), dtype (float32/bf16/int8/Q4), urządzenie (CPU/GPU), torch.get_num_threads(), max_new_tokens, num_beams, do_sample, use_cache.
4. Czy model i adapter LoRA są ładowane raz na przebieg, czy przy każdym wywołaniu. Czy adapter jest scalony (merge_and_unload) czy działa jako nakładka.
5. Co jest w prompcie: ile znaków instrukcji, ile kandydatów DATANORM/KFE, ile tekstu LV. Pokaż 1 pełny prompt.
6. Sprzęt: model CPU, liczba rdzeni/wątków, RAM, obciążenie CPU podczas wywołania.

B. Eksperymenty na tych samych 3 wywołaniach (każdy osobno, zmierz czas i porównaj odpowiedź z obecną):
1. Adapter scalony z modelem (merge_and_unload).
2. max_new_tokens ograniczone do długości potrzebnej na odpowiedź JSON (+20%).
3. Prompt skrócony: max 10 najlepszych kandydatów, tekst LV bez powtórzeń.
4. bf16 zamiast float32 (jeśli CPU obsługuje).
5. Tylko pomiar porównawczy szybkości: ten sam model bazowy Qwen3-0.6B w Ollamie (GGUF Q8), lokalnie 127.0.0.1, bez adaptera – tokeny/s.

C. Wynik: tabela eksperyment → czas, czy odpowiedź identyczna. Wskaż przyczynę (fakt z pomiaru) i propozycję zmiany dającej największy zysk przy identycznych decyzjach. Nie wdrażaj bez mojej akceptacji. Potem kontynuuj punkt 6 (próba 40 pozycji) na obecnych ustawieniach.
```

---

## Próba B6 – wynik i kolejne decyzje (2026-12-09, ok. 20:40)

Wynik: Neuwied 8/40 wycenione (było 4), Frechen 3/5 bez zmian, żadna cena bez dowodu, kontrole bez zmian. Nowe: 1.1.2.1.170 = 92,86; .180 = 100,80; .190 = 129,51; .200 = 157,70 €/St (15 m NYM-J 3x1,5 / 3x2,5 / 5x2,5 / 5x6, 45 min, Cu baza 150) – sprawdzone ręcznie co do centa.
Czas: przebieg 45 pozycji 226 s z B6 (1 195 s pełny prompt); model 193 s vs 1 159 s. B6 zostaje.
Model: 0/13 zgodnego JSON w obu wariantach; SKU w dowodach ceny te same – wycenę robi kod.

Decyzje użytkownika:
1. E-Anschluß = przewód 15 m wg tabeli + podłączenie urządzenia (czas z KFE), bez dodatkowego materiału (wariant A).
2. Leuchtenauslass / Lüfteranschluss bez napięcia → 230V, NYM-J 3x1,5.

```
Raport B6 przyjęty, B6 zostaje. Decyzje użytkownika – wdrażasz po kolei, każdy punkt z testem, kopia przed zmianą, manifest SHA-256, decyzje dopisz do Anweisung-Eigenkalkulation.md i Preisregeln.json:

1. „E-Anschluß … inkl. Leitungsanteil” = przewód 15 m (lub długość z LV) wg tabeli przekrojów + podłączenie urządzenia: czas podłączenia z KFE (wiersz dla przyłącza urządzenia o danym napięciu/mocy), bez dodatkowego materiału. Uwaga „Geräteanschluss: nur Anschluss, Gerät bauseits”. Brak wiersza KFE dla podłączenia → otwarta z nazwą brakującego czasu.

2. Leuchtenauslass i Lüfteranschluss bez podanego napięcia → 230V, NYM-J 3x1,5, uwaga „Spannung angenommen: 230V”.

3. Gniazdka i łączniki z „Weitere LV-Leistungen und Bauteile nicht vollständig belegt” (1.1.2.3.40–150): dla każdej pokaż, czego dokładnie brakuje (cytat z LV + brakujący składnik/czas). Jeśli brakuje tylko przewodu – stosuj 15 m i tabelę przekrojów jak w pkt 1 i 2.

4. 1.1.2.3.140 i 1.1.2.3.170 („Vorgegebener Leitungstyp separat nachzuweisen”): pokaż pełny tekst LV, wymagany typ przewodu i dlaczego nie znaleziono go w DATANORM. Nie zmieniaj reguł dla nich.

5. Ponów próbę: 40 pozycji Neuwied + 5 Frechen + 3 kable. Kontrole bez zmian (199,03 / 251,79 / 13,47; 2.3 / 2.27 / 5.28 = 105,26 / 26,26 / 14,62; 1.1.2.3.20 = 97,23; 1.1.2.1.170–.200 = 92,86 / 100,80 / 129,51 / 157,70).
Raport: wycenione przed/po, każda nowo wyceniona z rozbiciem (artykuły, ceny, Cu, długość, przekrój, czas z wierszem KFE, cena €/jm, uwagi), lista pozostałych otwartych z powodem pogrupowanym (ile pozycji na powód), czas próby.
Trening wyłączony. Usypianie zablokowane na czas próby i przywrócone po niej.
```
