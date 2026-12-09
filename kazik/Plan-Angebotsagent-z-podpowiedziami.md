# Nowy kierunek: Angebotsagent z podpowiedziami – plik do dyskusji z Codexem

**Tryb: DYSKUSJA.** Nie pisz kodu, nie zmieniaj plików, nie uruchamiaj aplikacji, wycen ani treningu. Odczyt plików dozwolony (MDB tylko na lokalnych kopiach). Nie uruchamiaj Labelwina, nie importuj, nie wysyłaj plików. Odpowiedz faktami, oddziel fakty od przypuszczeń.

## 1. Skąd ta zmiana (fakty z Twoich raportów)

- Pełna automatyczna wycena nie zadziałała w trzech podejściach:
  - Labelwin_Agent_LV / Franek: 27 kwot bez podstawy na 165 pozycji (odrzucone), 0/9 czasów w ±1 min, komplet zestawu 2/30, składniki 2/45, dokładny dobór 6/21 z pamięcią i bez.
  - Kazik: 11/40 Neuwied, 3/5 Frechen; model 0.6B + adapter 0/13 odpowiedzi w schemacie, wkład 3 SKU.
- Angebotsagent (WPF, 02.12.2026) działa: odczyt X83, ręczny numer artykułu + EK + minuty, rachunek EP = EK × 1,45 + min × 92/60, eksport X84/XLSX/PDF, weryfikacja numeru w DATANORM Sonepar i ELDIS, blokada eksportu przy lukach. Próby UI 18/18 i 16/16.
- Dell: i7-10700, 16 GB RAM, brak GPU. Model 4B: 33–45 s na wywołanie, ok. 9 tokenów/s wyjścia.

**Wniosek:** nie pełna automatyka, tylko podpowiedzi + kliknięcie użytkownika + pamięć wyborów.

## 2. Docelowe działanie

1. Użytkownik wczytuje X83 w Angebotsagencie (okno bez zmian).
2. **Wyszukiwarka** (lokalna, natychmiastowa) dla każdej pozycji podaje:
   - top 5 wierszy KFE (czynność + czas),
   - top 5 artykułów DATANORM dla każdego składnika (z twardym filtrem wymiarów),
   - na górze trafienia z **pamięci wyborów** użytkownika.
3. **Model** pracuje w tle z wyprzedzeniem (użytkownik pracuje nad poz. 1, model porządkuje 2, 3, 4…; albo całe LV przez noc):
   - ustawia kolejność kandydatów i krótko uzasadnia („5x2,5 zgodne, NYM-J, producent wg LV”),
   - oznacza braki („400V bez mocy – przekrój niepewny”),
   - nie liczy cen i niczego nie wpisuje sam.
4. **Użytkownik klika** wiersz KFE i artykuły → EK i minuty wpisują się same. Jeśli nic nie pasuje – wpisuje ręcznie jak dziś.
5. **Kod liczy:** cena DATANORM, Cu 1 145 €/100 kg (stała, bez daty), 92 €/h, mnożnik 1,45. NSHV zawsze ręcznie.
6. **Każdy wybór trafia do pamięci** (tekst pozycji → wiersz KFE + artykuły + ilości + akceptacja). Następne LV dostaje lepsze podpowiedzi. To jest uczenie bez reguł i bez treningu.

Bez reguł pod konkretne pozycje, bez długiego promptu, bez adaptera, trening wyłączony.

## 3. Elementy do wykorzystania (z Twojego raportu)

| Co | Skąd |
|---|---|
| Okno, rachunek, eksport X84/XLSX/PDF, weryfikacja SKU | Angebotsagent: gaeb_io.py, materialquellen.py, PositionRows.cs, Gaeb.cs |
| Wyszukiwanie FTS5 / BM25 + reranking cech | Franek_Pelny: scope_search.py, pelny.py, zrodla.py |
| KFE jako szkielet (13 573 wierszy, 11 794 OK) | kfe_belege.py, kalkulation.db, kfe_normen.sqlite |
| Zestawy i składniki z MDB | mdb_view.py, mdb_lernkarten.py |
| Zabezpieczenia Kazika | normalizacja wymiarów i jednostek, dowody ceny i opakowania, kontrola koszyka KFE, wzór Cu, odczyt zwrotny X84/MDB, SHA-256 X83 |
| Wsad startowy pamięci (po weryfikacji użytkownika) | 3 358 wierszy historische_kalkulation.sqlite, 380 relacji opis–SKU i 190 opis–KFE z *_DOPASOWANIA.csv, 79 kart mdb_entscheidungen.json |

## 4. Model

- Kandydat: **qwen3:4b-instruct-2507-q4_K_M** (pobrany, nieużywany). Porównać z qwen3.5:4b-q4_K_M (używany w czacie Angebotsagenta).
- Rola wyłącznie: kolejność kandydatów + uzasadnienie + wskazanie braków. Krótki JSON, ID kandydatów z listy, cytat z LV.
- Dokładamy model tylko, jeśli pomiar pokaże, że poprawia kolejność względem samej wyszukiwarki.

## 5. Pomiar przed budową

Na pozycjach z MDB użytkownika (94 pewnie dopasowane, potem szerzej) i Neuwied 1.1.2.3.20 / .60–.80:

1. **Wyszukiwarka:** czy właściwy wiersz KFE jest w top 5 / top 10; czy artykuł użytkownika lub techniczny odpowiednik jest w top 5 / top 20 (dla każdego składnika osobno).
2. **Model:** czy po jego uporządkowaniu właściwy kandydat jest częściej na 1. miejscu niż bez niego. Osobno qwen3:4b-instruct-2507 i qwen3.5:4b. Czas na pozycję.
3. **Praktyka:** ile pozycji użytkownik zamyka jednym kliknięciem.

## 6. Pytania do Ciebie

1. Czy ten kierunek jest technicznie spójny z kodem Angebotsagenta (most C#–Python, WPF)? Co trzeba zmienić w oknie, żeby pokazać listę podpowiedzi i kliknięcie?
2. Wyszukiwarka: FTS5/BM25 z Franka wystarczy na start? Ile potrwałoby zbudowanie indeksu embeddingów dla KFE (13,5 tys.) i dla DATANORM (ok. 1,98 mln) na tym CPU? Podaj pomiar na próbce lub oznacz jako szacunek.
3. Jak zorganizować pracę modelu w tle (kolejka, priorytet bieżącej pozycji), żeby okno nigdy nie czekało?
4. Pamięć wyborów: jaki format i jak odróżnić zatwierdzone wybory od starych, niezweryfikowanych danych (380/190 relacji, 148 kart unverified)?
5. Najkrótszy sprawdzian z punktu 5 – co możesz zmierzyć od razu w trybie odczytu, bez zmian w aplikacji?
6. Co w tym planie jest błędne, czego brakuje, co zrobiłbyś inaczej?

Wynik: odpowiedź w czacie lub Raport-dyskusja-podpowiedzi.md. Bez zmian w plikach produkcyjnych.
