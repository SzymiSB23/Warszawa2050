# Warszawa 2050 – Biblioteka promptów

## Dokumentacja procesu Vibe Coding

Niniejszy dokument zawiera prompty wykorzystane podczas iteracyjnego tworzenia aplikacji Warszawa 2050 w Google Gemini w ramach wyzwania Google for Education.

Biblioteka dokumentuje proces projektowy – od opracowania koncepcji i założeń modelu ekonomicznego, przez implementację mechaniki rozgrywki, aż po dopracowanie interfejsu, funkcji edukacyjnych i testowanie aplikacji.

Prompty przedstawiono w kolejności chronologicznej, zgodnie z przebiegiem prac nad projektem.

Prompty zostały opracowane przy wsparciu Google Gemini w osobnej konwersacji, na podstawie moich pomysłów, założeń projektowych, preferencji oraz bieżących uwag dotyczących działania aplikacji. Następnie przekazywałem je do odrębnej konwersacji Gemini, w której realizowana była implementacja gry w środowisku Canvas.

Proces miał charakter iteracyjny – samodzielnie określałem kierunek rozwoju projektu, oceniałem rezultaty, identyfikowałem problemy i podejmowałem decyzje dotyczące kolejnych zmian, wykorzystując sztuczną inteligencję jako narzędzie wspierające projektowanie i programowanie.


## Struktura procesu projektowego

Biblioteka obejmuje 27 promptów dokumentujących kolejne etapy rozwoju aplikacji:

- Prompty 00–01 – model matematyczny, silnik ekonomiczny i MVP.
- Prompty 02–04 – interaktywna mapa Warszawy i stylistyka aplikacji.
- Prompty 05–07 – rozwój UX/UI, wykresów i Mikropedii.
- Prompty 08–12 – Kurier Warszawski, korekty merytoryczne i stabilizacja kodu.
- Prompty 13–19 – wydarzenia strategiczne i rozbudowa testów automatycznych.
- Prompty 20–26 – optymalizacja interfejsu, samouczek, redakcja treści i identyfikacja wizualna.

Dokumentacja zachowuje również polecenia dotyczące diagnostyki błędów, przywracania stabilnych wersji aplikacji i ograniczania zakresu modyfikacji, przedstawiając rzeczywisty przebieg procesu iteracyjnego.
---

## Historia promptów





### Prompt 0 - Początkowy
ROLA I ZASADY PRACY
Tworzymy edukacyjną grę strategiczną „Warszawa 2050” jako pojedynczy, samowystarczalny plik HTML (czysty HTML + vanilla JS, ZERO zewnętrznych bibliotek, ZERO Reacta, ZERO CDN-ów).

Pracujemy ściśle etapami. W tej wiadomości realizujesz WYŁĄCZNIE ETAP 1 i ZATRZYMUJESZ SIĘ.
Zasady dla Etapu 1:
- ZERO interfejsu gry, ZERO mapy, ZERO ozdobnego CSS (dozwolone wyłącznie podstawowe style czytelności dla raportu testów: font monospace/sans-serif i zwykła tabela z obramowaniem).
- ZERO dodatkowych mechanik spoza specyfikacji (bez podatków, kredytów, cen maksymalnych, losowości, wydarzeń, quizów).
- Kod ma być maksymalnie prosty, deterministyczny i podzielony na 3 wyraźne, niezależne obiekty w jednym tagu `<script>`: `DATA`, `ENGINE`, `TESTS`.
- `ENGINE` nie może mieć ŻADNYCH odwołań do DOM (`document`, `window`).
- Wszystkie obliczenia w `ENGINE` wykonuj na pełnych liczbach zmiennoprzecinkowych (zaokrąglaj dopiero w prezentacji wyników oraz w końcowym wzorze na `Wynik = Math.round(...)`).
- Funkcje w `ENGINE` nie mogą mutować przekazanego stanu (zawsze zwracaj nowy obiekt stanu).

---
MODUŁ 1: `DATA` (stałe i kalibracja)

1. Stałe modelu (`DATA.CONSTANTS`):
- `beta = 1.5`
- `alpha = 1.5`
- `mu = 0.40`
- `G_max = 10`
- `P_min = 1500`, `P_max = 9000`
- `maxOutflowRatio = 0.20`

2. 6 stref (`DATA.ZONES`, tablica 6 obiektów z `id: 1..6`, `name`, `districts` [tablica nazw dzielnic], `D0`, `S0`, `Q0`, `P_baz`, `w`):
- 1: Centrum Biznesowe | ["Śródmieście", "Wola"] | D0=172.0, S0=160.0, Q0=82, P_baz=4500, w=0.20
- 2: Południe Prestiżowe | ["Mokotów", "Ursynów", "Wilanów"] | D0=238.0, S0=230.0, Q0=74, P_baz=4100, w=0.22
- 3: Północny Zachód | ["Żoliborz", "Bielany", "Bemowo"] | D0=173.0, S0=170.0, Q0=68, P_baz=3800, w=0.16
- 4: Południowy Zachód | ["Ochota", "Włochy", "Ursus"] | D0=112.0, S0=110.0, Q0=62, P_baz=3600, w=0.12
- 5: Północny Wschód | ["Praga-Północ", "Targówek", "Białołęka"] | D0=172.0, S0=175.0, Q0=52, P_baz=3200, w=0.17
- 6: Południowy Wschód | ["Praga-Południe", "Wawer", "Rembertów", "Wesoła"] | D0=153.0, S0=155.0, Q0=56, P_baz=3300, w=0.13

3. 5 kadencji (`DATA.TERMS`, indeksowane kadencją 1..5):
- Kadencja 1 (2026–2030) „Presja metropolii”: dD_zewn = 10.0, budget = 8.0, housingLocked = false
- Kadencja 2 (2031–2035) „Fala studencka i zawodowa”: dD_zewn = 12.0, budget = 8.0, housingLocked = false
- Kadencja 3 (2036–2040) „Szczyt zapotrzebowania”: dD_zewn = 10.0, budget = 8.0, housingLocked = false
- Kadencja 4 (2041–2045) „Stabilizacja wzrostu”: dD_zewn = 5.0, budget = 7.5, housingLocked = false
- Kadencja 5 (2046–2050) „Finisz metropolii”: dD_zewn = 3.0, budget = 5.5, housingLocked = true

4. Definicje 3 inwestycji (`DATA.INVESTMENTS`):
- `housing`: koszt 2.0 mld zł, +5.0 tys. lokali do `B_tok[i]` (wchodzi do `S[i]` w kolejnej kadencji), zablokowane w Kadencji 5.
- `transport`: koszt 2.5 mld zł, +15 pkt do `Q[i]` natychmiast (clamp 0..100).
- `green`: koszt 1.0 mld zł, +3 pkt do `Q[i]` natychmiast (clamp 0..100) ORAZ +2 pkt do globalnego `G` (twardy sufit `G <= 10`).

---
MODUŁ 2: `ENGINE` (czysta logika matematyczna)

Zaimplementuj sztywny kontrakt funkcji, z którego skorzystamy w kolejnych etapach:
- `clamp(x, min, max)`
- `calcRent(P_baz, D, S)` -> `clamp(P_baz * (1 + beta * (D / S - 1)), 1500, 9000)`
- `createInitialState()` -> zwraca stan dla `t = 0` (rok 2026):
  `{ turn: 0, G: 0, zones: [{ id, D, S, Q, P, B_tok: 0, dM: 0, l, v }, ...], metrics: { sumD, sumS, L_miasto, L_lokalne, P_avg, Q_avg, Z }, spentBudget: 0, actionsTaken: null }`
  UWAGA: `P` dla `t = 0` MUSI być wyliczone przez `calcRent`, a `metrics` przez wspólną funkcję liczącą wskaźniki (tę samą co w Kroku 4).
- `validateActions(termIndex, actions)` -> `actions` to obiekt/tablica decyzji dla 6 stref (dla każdej strefy `{ housing: bool, transport: bool, green: bool }`). Sprawdza:
  1) czy w kadencji z `housingLocked === true` nigdzie nie wybrano `housing`,
  2) czy łączny koszt (zaokrąglony do 1e-9 przy porównaniu float) nie przekracza `budget` kadencji.
  Zwraca `{ valid: bool, cost: number, error: string | null }`.
- `stepTurn(prevState, actions)` -> wykonuje walidację (rzuca błąd, jeśli `valid === false`), a następnie dokładnie 4 liniowe kroki dla kadencji `t = prevState.turn + 1` (1..5):

KROK 1 — Odbiór mieszkań, infrastruktura, napływ:
- `S_new[i] = S_prev[i] + B_tok_prev[i]`
- `B_tok_new[i] = actions[i].housing ? 5.0 : 0.0`
- `Q_new[i] = clamp(Q_prev[i] + (actions[i].transport ? 15 : 0) + (actions[i].green ? 3 : 0), 0, 100)`
- `D_po_szoku[i] = D_prev[i] + w[i] * dD_zewn[t]`
- `liczba_zieleni = suma(actions[i].green ? 1 : 0)`
- `G_new = Math.min(10, G_prev + 2 * liczba_zieleni)`

KROK 2 — Migracja między strefami (UŻYWA `P_prev[i]` z poprzedniej kadencji!):
- `A[i] = Q_new[i] - alpha * (P_prev[i] / 100)`
- `A_avg = suma(A[j]) / 6`
- `dM_raw[i] = mu * (A[i] - A_avg)`
- Dla stref z `dM_raw[i] < 0`: `dM_out[i] = Math.max(dM_raw[i], -0.20 * D_po_szoku[i])`
- `O = suma(Math.abs(dM_out[i]))` po strefach z `dM_raw[i] < 0`
- `I = suma(dM_raw[i])` po strefach z `dM_raw[i] > 0`
- Dla `dM_raw[i] > 0`: `dM[i] = I > 0 ? dM_raw[i] * (O / I) : 0`
- Dla `dM_raw[i] < 0`: `dM[i] = dM_out[i]`
- Dla `dM_raw[i] === 0`: `dM[i] = 0`
- `D_new[i] = D_po_szoku[i] + dM[i]`

KROK 3 — Szacowany czynsz rynkowy:
- `P_new[i] = calcRent(P_baz[i], D_new[i], S_new[i])`

KROK 4 — Niedobory, średnie ważone, zadowolenie:
- `l[i] = Math.max(0, D_new[i] - S_new[i])`
- `v[i] = Math.max(0, S_new[i] - D_new[i])`
- `sumD = suma(D_new[i])`, `sumS = suma(S_new[i])`
- `L_miasto = Math.max(0, sumD - sumS)`
- `L_lokalne = Math.min(suma(l[i]), suma(v[i]))`
- `P_avg = suma(D_new[i] * P_new[i]) / sumD`
- `Q_avg = suma(D_new[i] * Q_new[i]) / sumD`
- `Z = clamp(50 + 0.45 * Q_avg + G_new - 0.020 * (P_avg - 3500) - 0.50 * L_miasto - 0.25 * L_lokalne, 0, 100)`

- `calculateFinalScore(history)` -> przyjmuje pełną historię `[state0, state1, state2, state3, state4, state5]`:
  - `Z_avg_5 = (Z[1] + Z[2] + Z[3] + Z[4] + Z[5]) / 5`
  - `score = Math.round(0.60 * Z[5] + 0.40 * Z_avg_5)`
  - `rating`: 80–100 „Wzór metropolii”, 65–79 „Stabilny rozwój”, 50–64 „Stagnacja”, 0–49 „Kryzys mieszkaniowy”.

---
MODUŁ 3: `TESTS` (weryfikacja i audyt strategii)

1. `verifyModelIntegrity(history)` — sprawdza dla każdego stanu w historii (tolerancja `1e-6`):
- `Math.abs(suma(dM[i])) <= 1e-6`
- `Math.abs(sumD - (1020.0 + skumulowany dD_zewn)) <= 1e-6`
- `Math.abs(sumS - (1000.0 + skumulowane oddane mieszkania z B_tok poprzednich tur)) <= 1e-6`
- `Math.abs(suma(l[i]) - (L_miasto + L_lokalne)) <= 1e-6`
- brak `NaN`/`Infinity`, `D >= 0`, `S > 0`, `P` w `[1500, 9000]`, `Q` w `[0, 100]`, `G` w `[0, 10]`.
Zwraca `{ passed: bool, errors: string[] }`.

2. `runStrategyAudit()` — symuluje pełne 5 kadencji (z wywołaniem `verifyModelIntegrity` dla każdej strategii) dla 4 strategii:
- Strategia 1 (Pasywna): 0 zł w każdej kadencji.
- Strategia 2 (Tylko mieszkania): w K1–K3 po 4 pakiety mieszkań (w strefach z największym `D - S`), w K4 3 pakiety mieszkań (budżet 7.5 mld), w K5 0 zł (budowa zablokowana).
- Strategia 3 (Tylko zieleń): w K1–K4 zieleń we wszystkich 6 strefach (6.0 mld), w K5 zieleń w 5 strefach z najniższym `Q` (5.0 mld <= 5.5 mld).
- Strategia 4 (Zrównoważona — 10 mieszkań, 4 transporty, 5 zieleni, łącznie 35.0 mld):
  - K1 (8.0 mld): 3 mieszkania (najwyższy `D - S`) + 2 zieleń (najniższe `Q`)
  - K2 (7.5 mld): 2 mieszkania (najwyższy `D - S`) + 1 transport (najniższe `Q`) + 1 zieleń (najniższe `Q`)
  - K3 (7.5 mld): 2 mieszkania (najwyższy `D - S`) + 1 transport (najniższe `Q`) + 1 zieleń (najniższe `Q`)
  - K4 (7.0 mld): 3 mieszkania (najwyższy `D - S`) + 1 zieleń (najniższe `Q`)
  - K5 (5.0 mld): 2 transporty (najniższe `Q`)

---
WYJŚCIE NA STRONIE (ETAP 1)
Po otwarciu pliku HTML automatycznie uruchom testy i wyrenderuj prosty raport HTML (oraz wypisz skrót w `console.log`):
1. Tabela stanu startowego `t = 0` (2026) ze wszystkimi 6 strefami (`D, S, Q, P`) oraz sumami kontrolnymi (`sumD, sumS, L_miasto, L_lokalne, Z(0)`), aby łatwo porównać ze specyfikacją.
2. Status testów `verifyModelIntegrity` (PASS/FAIL + lista błędów dla każdej z 4 strategii).
3. Tabela porównawcza 4 strategii z `runStrategyAudit()`:
   Kolumny: Strategia | Wydatki [mld] | S_2050 | D_2050 | L_miasto | L_lokalne | P_avg | Q_avg | G | Z[1..5] | Wynik i ocena.

Wygeneruj kompletny plik HTML dla Etapu 1 i ZATRZYMAJ SIĘ.


### Prompt 01

Etap 1 zaliczony — wszystkie liczby startowe, testy `PASS` oraz audyt 4 strategii zgadzają się ze specyfikacją. Przechodzimy do ETAPU 2.

ZASADY DLA ETAPU 2 (BEZWZGLĘDNE):
1. NIE MODYFIKUJ logiki ani wzorów w `DATA`, `ENGINE` i `TESTS`. Zachowaj je w niezmienionej postaci.
2. Istniejący raport testów z Etapu 1 zwiń do elementu `<details><summary>Diagnostyka silnika (testy Etapu 1)</summary>...</details>` na samym dole strony (ma nadal działać, ale nie przeszkadzać w grze).
3. Nadal budujemy wersję „SUCHĄ” — minimum czystego CSS (tylko podstawowy układ flex/grid, cienkie ramki, czytelne odstępy i wyraźne zaznaczenie aktywnego przycisku/strefy). ZERO gradientów, cieni, animacji, motywów kolorystycznych, ikon zewnętrznych i bibliotek.
4. NIE buduj jeszcze mapy SVG (zrobimy to dopiero w Etapie 3). Wybór stref umieść w dedykowanym kontenerze `<div id="map-slot"></div>` renderowanym przez osobną funkcję `UI.renderZoneSelector()`, tak aby w Etapie 3 łatwo podmienić ten jeden element na mapę SVG.
5. Dodaj wyłącznie moduł `UI` — żadnych nowych mechanik gry spoza specyfikacji.

---
MODUŁ 4: `UI` (stan aplikacji i „suchy” interfejs grywalny)

1. Stan interfejsu (`UI.state`):
- `history`: tablica stanów z `ENGINE`, startuje jako `[ENGINE.createInitialState()]`.
- `selectedZoneId`: domyślnie `1` (strefa 1..6).
- `draftActions`: obiekt decyzji bieżącej kadencji dla stref `1..6` (`{ housing: false, transport: false, green: false }`), resetowany po każdej turze.
- `lastSummary`: tablica 3–4 krótkich punktów podsumowania mikroekonomicznego z ostatnio zakończonej kadencji (`null` w turze 0).

2. Układ ekranu (prosty, czytelny, wszystko na jednym widoku):

A) GÓRNY PASEK KPI (`#kpi-bar`):
- Kadencja: np. „Kadencja 1/5 (2026–2030) — Presja metropolii” (lub „Rok 2050 — Podsumowanie” po K5) oraz prognozowany napływ zewnętrzny bieżącej kadencji (`+dD_zewn tys. gosp.`).
- Budżet kadencji: „Pozostało: X.X / Y.Y mld zł” (z krótką adnotacją: „niewydany budżet przepada”).
- Kluczowe wskaźniki bieżącego stanu:
  - Zadowolenie `Z`: `XX.X%`
  - Deficyt ogólnomiejski (`L_miasto`): `XX.X tys.`
  - Lokalne niedopasowanie (`L_lokalne`): `XX.X tys.`
  - Śr. szacowany czynsz rynkowy (`P_avg`): `XXXX zł`
  - Śr. jakość życia (`Q_avg`): `XX.X pkt`
  - Premia zieleni: `G / 10 pkt` (zawsze widoczny licznik!)
- Przycisk akcji tury: „Zakończ kadencję X/5” (wywołuje `ENGINE.stepTurn`, zapisuje stan do `history`, generuje podsumowanie mikroekonomiczne, czyści `draftActions`) oraz przycisk „Restart”.

B) LEWA/GŁÓWNA CZĘŚĆ (`#map-slot` — tymczasowy selektor 6 stref zamiast mapy SVG):
- 6 prostych przycisków/kafelków dla stref 1..6.
- Na każdym przycisku pokaż krótko: nazwę strefy, bilans `D - S` (lub `D / S`), szacowany czynsz rynkowy `P` [zł], `Q`, ewentualnie `B_tok` (jeśli > 0: „w budowie: +5 tys.”) oraz skrócone znaczniki zaplanowanych w tej turze inwestycji (np. `[M] [T] [Z]`).
- Kliknięcie ustawia `selectedZoneId` i wyraźnie obramowuje wybraną strefę.

C) PRAWY PANEL WYBRANEJ STREFY (`#zone-panel`):
- Wymagany dokładny nagłówek:
  `Strefa X: [Nazwa] (obejmuje: [lista dzielnic]) — inwestycje obejmują całą strefę`
- Statystyki wybranej strefy:
  - Popyt (`D`): `XX.X tys. gosp.`
  - Podaż (`S`): `XX.X tys. lokali`
  - Mieszkania w budowie (`B_tok`): `X.X tys. lokali (wejdą w kolejnej kadencji)`
  - Bilans strefy (`D - S`): niedobór lub wolne mieszkania
  - Szacowany czynsz rynkowy (`P`): `XXXX zł/mies.` (NIGDY nie używaj nazwy „cena równowagi P*”)
  - Jakość życia (`Q`): `XX pkt / 100`
  - Ostatnia migracja netto (`dM`): `+/-X.X tys.` (od kadencji 1)
- 3 przyciski inwestycji (ZERO suwaków, zasada toggle — ponowne kliknięcie cofa decyzję i zwraca budżet):
  1. **Budowa mieszkań (2.0 mld zł)** — opis: `+5.0 tys. lokali w kolejnej kadencji (opóźnienie 1 kadencji)`.
    - W Kadencji 5 przycisk MUSI być `disabled` z jawnym komunikatem:
       `Niedostępne w ostatniej kadencji — cykl budowy trwa 5 lat i lokale nie zdążą wejść na rynek przed rokiem 2050`.
2. **Rozwój transportu (2.5 mld zł)** — opis: `+15 pkt do jakości życia Q natychmiast (max 100)`.
3. **Zieleń i przestrzeń publiczna (1.0 mld zł)** — opis: `+3 pkt do Q natychmiast oraz +2 pkt do globalnej premii zieleni G (aktualnie G/10; po osiągnięciu 10 tylko +3 Q)`.
- Jeśli na niezaznaczoną jeszcze inwestycję brakuje pozostałego budżetu kadencji, przycisk ma być `disabled` (ale już zaznaczoną inwestycję zawsze można kliknąć ponownie, aby ją cofnąć!).
- Pokaż prosty podgląd zaplanowanych w tej kadencji decyzji w całym mieście (lista lub krótka tabelka, żeby gracz widział, na co wydaje budżet).

D) PANEL PODSUMOWANIA PO KADENCJI (`#turn-summary`):
- Widoczny po zakończeniu Kadencji 1..5 (nad lub pod panelem głównym).
- Zawiera 3–4 zwięzłe, dynamicznie wyliczane punkty z konkretnych danych (`prevState` vs `currState`), łączące wyniki z pojęciami mikroekonomii:
  1. **Podaż i opóźnienie (krótki vs długi okres):** ile mieszkań weszło z poprzedniej kadencji, ile nowych zlecono w budowie oraz zmiana deficytu ogólnomiejskiego `L_miasto`.
  2. **Czynsze i lokalne niedopasowanie:** zmiana `P_avg` (zł) oraz `L_lokalne` (tys.), plus wskazanie strefy o najwyższym czynszu lub największym braku mieszkań.
  3. **Substytucja i migracja między strefami:** która strefa zyskała najwięcej mieszkańców (`max dM`) i która straciła najwięcej (`min dM`).
  4. **Efekty zewnętrzne i koszt alternatywny:** zmiana `Q_avg`, aktualny stan premii zieleni `G / 10` (z uwagą, jeśli osiągnięto sufit 10/10) oraz ile mld zł budżetu pozostało niewydane (przepadło).

E) EKRAN KOŃCOWY 2050 (`#final-report`):
- Pojawia się po zakończeniu Kadencji 5 (zastępując możliwość dalszych decyzji, przy zachowaniu widoku danych końcowych).
- Wyświetla:
  - Wynik końcowy (`score` / 100) oraz ocenę słowną z `ENGINE.calculateFinalScore(history)`.
  - Tabelę przebiegu wszystkich 5 kadencji (t=0..5: `sumS`, `sumD`, `L_miasto`, `L_lokalne`, `P_avg`, `Q_avg`, `G`, `Z`, wydany budżet).
  - Przycisk „Zagraj ponownie”.

Wygeneruj kompletny, działający, pojedynczy plik HTML dla Etapu 2 i ZATRZYMAJ SIĘ.

### Prompt 02
Etap 2 zaliczony — budżet cofa się poprawnie, blokada budowy w Kadencji 5 działa, a testy nadal zwracają 4× PASS. Przechodzimy do ETAPU 3: pełnoekranowy układ „Map-First” i interaktywna mapa SVG wszystkich 18 dzielnic Warszawy.

ZASADY DLA ETAPU 3 (BEZWZGLĘDNE):
1. NIE MODYFIKUJ logiki, wzorów ani stałych w `DATA` (poza dodaniem nowej stałej z geometrią mapy), `ENGINE` oraz `TESTS`. Testy muszą nadal zwracać 4× PASS.
2. NIE dodawaj żadnych nowych mechanik gry spoza specyfikacji.
3. Cały plik nadal pozostaje jednym samowystarczalnym plikiem HTML (czysty HTML + CSS + vanilla JS, ZERO zewnętrznych bibliotek, ZERO CDN-ów, ZERO ładowania zewnętrznych plików SVG/GeoJSON).
4. Zmień układ strony na **pełnoekranowy Map-First** (`100vw × 100vh`, bez pionowego scrollowania strony), gdzie mapa Warszawy zajmuje **80–85%+ ekranu**, a panele są kompaktowymi nakładkami (HUD), a nie ciężkim układem kolumnowym.
5. Zachowaj czystą, funkcjonalną estetykę (bez zbędnych wodotrysków — pełny szlif wizualny HoI4/Civ i optymalizację pod iframe Google Sites zrobimy w Etapie 4).

---
1. UKŁAD PEŁNOEKRANOWY „MAP-FIRST” (80–85%+ EKRANU NA MAPĘ)

- `html, body`: `margin: 0; height: 100vh; overflow: hidden;`
- **Górny cienki pasek HUD (`#kpi-bar`)**: wysokość max ~56–64px, jedna zwarta linia z: Kadencją (i napływem `+dD`), pozostałym budżetem kadencji, kluczowymi wskaźnikami (`Z`, `L_miasto`, `L_lokalne`, `P_avg`, `Q_avg`, `G/10`) oraz przyciskami `Zakończ kadencję` i `Restart`.
- **Scena mapy (`#map-slot`)**: `flex: 1; position: relative; width: 100%; height: 100%;` — mapa SVG skaluje się płynnie na całą dostępną przestrzeń (`width: 100%; height: 100%`, `preserveAspectRatio="xMidYMid meet"`).
- **Pływający przełącznik warstw i legenda (lewy górny róg mapy)**:
  - 2 przyciski: `Czynsze (P)` | `Bilans (D−S)`
  - Krótka legenda kolorów dla aktywnego widoku.
- **Pływający panel strefy (`#zone-panel`, prawa krawędź mapy)**:
  - Kompaktowa szerokość (~310–330px), `position: absolute; top: 12px; right: 12px; max-height: calc(100% - 24px); overflow-y: auto;`.
  - Ma przycisk zamknięcia `×` w rogu, aby gracz mógł obejrzeć 100% mapy; kliknięcie dowolnej dzielnicy na mapie otwiera/aktualizuje panel dla jej strefy.
  - Zachowaj wszystkie elementy z Etapu 2: dokładny nagłówek `Strefa X: [Nazwa] (obejmuje: [lista dzielnic]) — inwestycje obejmują całą strefę`, statystyki strefy, 3 przyciski inwestycji (z cofaniem, blokadą w K5 i blokadą przy braku budżetu) oraz zwięzły podgląd zaplanowanych inwestycji w całym mieście.
- **Pływające podsumowanie kadencji (`#turn-summary`, lewy dolny róg mapy)**:
  - Pojawia się po zakończeniu kadencji 1..5 jako zwarta, zamykana karta (przycisk `×` + mały przycisk `Podsumowanie K[t]`, by móc je ponownie otworzyć), aby nie zasłaniać mapy na stałe.
- **Ekran końcowy 2050 (`#final-report`)**:
  - Wyśrodkowane okno modalne (overlay) po zakończeniu K5 z wynikiem, oceną, tabelą K0–K5, przyciskiem `Zobacz mapę 2050` (chowa modal, zostawiając mały przycisk `Pokaż raport 2050`) oraz `Zagraj ponownie`.
- **Diagnostyka Etapu 1**:
  - Zamiast rozciągać stronę na dole, umieść mały dyskretny przycisk w prawym dolnym rogu mapy (`Testy: 4/4 PASS`), który otwiera/zamyka proste okno z raportem `TESTS`.

---
2. INTERAKTYWNA MAPA SVG 18 DZIELNIC WARSZAWY (`MAP_DATA` + `UI.renderZoneSelector`)

Stwórz w kodzie moduł/obiekt `MAP_DATA` z czystym, starannie dopasowanym `viewBox="0 0 1000 900"`, zawierający:
1. **Wisłę** — wyraźną wstęgę rzeki płynącą z południowego wschodu (ok. `x=640, y=890`) przez środek miasta (`x=515, y=420`) na północny zachód (`x=390, y=20`), dzielącą Warszawę na część lewobrzeżną i prawobrzeżną.
2. **Wszystkie 18 rzeczywistych dzielnic Warszawy** jako sąsiadujące ze sobą wielokąty (`<path>` lub `<polygon>`), które stykają się wspólnymi krawędziami (bez losowych przerw i nakładania się) i wiernie oddają rzeczywisty układ geograficzny Warszawy:
  - **Lewy brzeg (na zachód od Wisły):**
    - Strefa 3 (Północny Zachód): **Bielany** (północny zachód przy Wiśle), **Żoliborz** (mały, między Bielanami, Wolą, Śródmieściem a Wisłą), **Bemowo** (zachód, na południe od Bielan, na zachód od Woli).
    - Strefa 1 (Centrum Biznesowe): **Śródmieście** (serce przy Wiśle, na południe od Żoliborza), **Wola** (na zachód od Śródmieścia, na wschód od Bemowa).
    - Strefa 4 (Południowy Zachód): **Ochota** (kompaktowa, na południe od Woli, zachód od Śródmieścia/Mokotowa), **Włochy** (na zachód od Ochoty/Mokotowa, południe od Bemowa/Woli), **Ursus** (wyraźny wysunięty cypel na samym zachodzie, przy Włochach).
    - Strefa 2 (Południe Prestiżowe): **Mokotów** (duży, przy Wiśle, na południe od Śródmieścia i Ochoty), **Ursynów** (duży południowy klin, na południe od Mokotowa i Włoch), **Wilanów** (południowy wschód lewego brzegu przy Wiśle, na wschód od Ursynowa i południe od Mokotowa).
  - **Prawy brzeg (na wschód od Wisły):**
    - Strefa 5 (Północny Wschód): **Białołęka** (duża dzielnica na samej północy po prawej stronie Wisły), **Targówek** (na południe od Białołęki, na północny wschód od Pragi-Północ), **Praga-Północ** (kompaktowa przy Wiśle, naprzeciw Żoliborza i Śródmieścia).
    - Strefa 6 (Południowy Wschód): **Praga-Południe** (przy Wiśle, na południe od Pragi-Północ i Targówka), **Rembertów** (na wschód od Targówka i Pragi-Południe), **Wesoła** (wysunięty cypel na samym wschodzie, przy Rembertowie i Wawrze), **Wawer** (największa dzielnica na południowym wschodzie przy Wiśle, naprzeciw Mokotowa i Wilanowa).

3. **Interakcje i warstwy danych na mapie:**
- Każda dzielnica ma `data-district` i `data-zone` (1..6), a dzielnice tej samej strefy są zgrupowane (np. `<g class="zone-group" data-zone="1">`).
  - **Podświetlanie całej strefy:** najechanie lub kliknięcie DOWOLNEJ dzielnicy podświetla WSZYSTKIE dzielnice należące do tej samej strefy (wyraźny obrys strefy / rozjaśnienie), a dla aktywnie wybranej strefy utrzymuje wyraźne zaznaczenie na mapie.
  - **Granice stref vs dzielnic:** wewnętrzne granice dzielnic w tej samej strefie narysuj cieńszą/subtelniejszą linią (np. przerywaną lub półprzezroczystą), a granice między 6 strefami wyraźniejszą linią, aby gracz od razu widział zarówno 18 dzielnic, jak i podział na 6 stref.
  - **Etykiety na mapie:**
    - Czytelne nazwy wszystkich 18 dzielnic (z `pointer-events: none`, żeby nie przeszkadzały w klikaniu).
    - Dla każdej z 6 stref mała, czytelna etykieta/znacznik strefy (np. `S1 · 5006 zł` w widoku Czynsze albo `S1 · -12.0 tys.` w widoku Bilans `D−S`, plus małe znaczniki zaplanowanych w tej turze inwestycji `[M] [T] [Z]` oraz ikona/tekst budowy `B_tok` jeśli > 0).
  - **Tooltip przy najechaniu (pływający przy kursorze):**
    - Pokazuje: nazwę dzielnicy, nazwę strefy (`Strefa X: ...`), szacowany czynsz rynkowy `P`, bilans `D − S` (niedobór/nadwyżka), `Q` oraz mieszkania w budowie `B_tok`.
  - **Kolorowanie (2 widoki mapy):**
    - Widok `Czynsze (P)`: prosta, czytelna skala kolorystyczna od tańszych (~3000 zł: zielonkawy/jasny) przez średnie (~4000 zł: żółty/pomarańczowy) po drogie (5000+ zł: czerwony).
    - Widok `Bilans (D−S)`: niebieski/turkusowy dla nadwyżki lokali (`S > D`), neutralny jasny dla równowagi (`~0`), pomarańczowy/czerwony dla deficytu (`D > S`).

Wygeneruj kompletny, działający, pojedynczy plik HTML dla Etapu 3 i ZATRZYMAJ SIĘ.

### Prompt 03

Etap 3 działa poprawnie (układ Map-First, podświetlanie całych stref, przełączanie widoków i panele). Przechodzimy do ETAPU 4 (FINALNEGO): poprawki mapy (Wisła, legenda, zoom/pan, rozmiar napisów), strategiczna warstwa wizualna (klimat HoI4 / Civilization) oraz pełna gotowość pod osadzenie w iframe w Google Sites.

ZASADY DLA ETAPU 4 (BEZWZGLĘDNE):
1. NIE MODYFIKUJ logiki, wzorów ani danych kalibracyjnych w `DATA`, `ENGINE` i `TESTS`. Testy muszą nadal zwracać 4× PASS.
2. NIE dodawaj żadnych nowych mechanik gry spoza specyfikacji.
3. Cały projekt pozostaje JEDNYM samowystarczalnym plikiem HTML — ZERO zewnętrznych bibliotek, ZERO Google Fonts/CDN, ZERO zewnętrznych obrazów, ZERO `localStorage` oraz ZERO `window.alert()` / `window.confirm()` (które bywają blokowane w sandboxie iframe Google Sites).
4. Zachowaj prostotę i czystość kodu — bez ciężkich animacji obciążających CPU.

---
1. CZTERY KONKRETNE POPRAWKI MAPY Z ETAPU 3

A) DOKŁADNIEJSZY PRZEBIEG WISŁY:
- Popraw geometrię ścieżki Wisły oraz stykających się z nią brzegów dzielnic (lewy brzeg: Bielany, Żoliborz, Śródmieście, Mokotów, Wilanów; prawy brzeg: Białołęka, Praga-Północ, Praga-Południe, Wawer).
- Wisła ma płynąć naturalnym, lekko zakrzywionym korytem dokładnie wzdłuż styku lewego i prawego brzegu (z południowego wschodu między Wawrem a Wilanowem, lekko łukiem na północny zachód przy Śródmieściu/Pradze, aż między Bielanami a Białołęką), z wyraźnym korytem rzeki i delikatnym obrysem brzegów, bez nienaturalnych przerw i bez „wchodzenia” na ląd.

B) LEGENDA W 100% SPÓJNA Z KOLORAMI MAPY (JEDNO ŹRÓDŁO PRAWDY):
- Zastąp nieprecyzyjne/rozjeżdżające się gradienty **5-stopniowymi dyskretnymi skalami** zdefiniowanymi w jednym obiekcie konfiguracyjnym `MAP_SCALES`.
- Zarówno kolorowanie stref na mapie SVG, jak i generowanie wierszy legendy w HTML MUSZĄ korzystać z tej samej tablicy progów w `MAP_SCALES`, dzięki czemu kolor w legendzie zawsze w 100% odpowiada kolorowi na mapie:
  - Skala `rent` (Szacowany czynsz rynkowy `P` [zł/mies.]):
    1. `< 3300 zł` — stonowana zieleń (niski)
    2. `3300 – 3799 zł` — oliwkowo-żółty (umiarkowany)
    3. `3800 – 4299 zł` — bursztynowy / pomarańczowy (podwyższony)
    4. `4300 – 4899 zł` — ceglasty / pomarańczowo-czerwony (wysoki)
    5. `>= 4900 zł` — głęboka czerwień (bardzo wysoki)
  - Skala `balance` (Bilans `D − S` [tys. lokali]):
    1. `<= -2.0` (Nadwyżka mieszkań) — chłodny niebieski / turkus
    2. `-2.0 do +2.0` (Blisko równowagi) — stonowany szaro-zielony / neutralny
    3. `+2.0 do +6.0` (Umiarkowany niedobór) — ciepły żółto-bursztynowy
    4. `+6.0 do +12.0` (Duży niedobór) — intensywny pomarańczowy
    5. `> +12.0` (Krytyczny niedobór) — głęboka czerwień

C) PROSTY, PŁYNNY ZOOM I PRZESUWANIE MAPY (PAN & ZOOM):
- Owiń zawartość mapy wewnątrz SVG w jedną grupę `<g id="map-viewport">`, sterowaną prostym stanem `{ scale, tx, ty }` (`transform="translate(tx, ty) scale(scale)"`).
- Obsłuż:
  1. Przybliżanie/oddalanie kółkiem myszy (`wheel` z `e.preventDefault()` na kontenerze mapy, zakres skali np. `0.85` do `2.8`, z płynnym skalowaniem względem kursora lub środka).
  2. Przesuwanie mapy przez przeciąganie myszą (`pointerdown` / `pointermove` / `pointerup`) z progiem ruchu `5px`, tak aby zwykłe kliknięcie dzielnicy zawsze niezawodnie wybierało strefę i NIE było mylone z przesuwaniem.
  3. Kompaktowe przyciski na mapie: `+`, `−`, `Reset` (w lewym górnym rogu pod legendą lub lewym dolnym rogu), aby zoom działał też wygodnie na touchpadzie i w iframe Google Sites.

D) WIĘKSZE I BARDZIEJ CZYTELNE NAPISY NA MAPIE:
- Powiększ czcionki nazw 18 dzielnic (np. `13–15px` w skali viewBox, wyraźny krój sans-serif, `font-weight: 600`) oraz etykiet/odznak 6 stref (większe, czytelne kapsuły/etykiety z kontrastowym tłem i `font-variant-numeric: tabular-nums`).
- Dodaj subtelną obwódkę pod napisami dzielnic (`paint-order: stroke; stroke: rgba(15, 23, 42, 0.85); stroke-width: 3px; stroke-linejoin: round;`), dzięki czemu tekst będzie idealnie czytelny na każdym kolorze tła — zarówno jasnym, jak i ciemnym.
- Upewnij się, że etykiety stref (np. `S1 · 5006 zł`) są ulokowane czytelnie i nie zasłaniają głównych nazw dzielnic.

---
2. STRATEGICZNA WARSTWA WIZUALNA (KLIMAT HoI4 / CIVILIZATION)

Wprowadź spójny, dopracowany, minimalistyczno-strategiczny styl mapy dowodzenia:
- **Paleta barw:**
  - Tło mapy (obszar poza granicami Warszawy): głęboki ciemny granat/grafit taktyczny (`#0f172a` / `#131c2e`) z bardzo subtelną siatką kartograficzną (opcjonalnie delikatne linie w SVG o niskim opacity ~0.05).
  - Panele HUD (`#kpi-bar`, `#zone-panel`, legenda, `#turn-summary`, modal 2050): półprzezroczysty ciemny grafit (`rgba(15, 23, 42, 0.93)`) z cienkimi metalicznymi ramkami (`1px solid rgba(148, 163, 184, 0.25)`), wyraźnymi nagłówkami i złoto-bursztynowym akcentem (`#d97706` / `#f59e0b`) dla wybranej strefy, aktywnych zakładek i głównego przycisku `Zakończ kadencję`.
  - Typografia: wyłącznie szybkie fonty systemowe (`system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif`) + `font-variant-numeric: tabular-nums` dla wszystkich liczb (budżet, czynsze, KPI), aby wartości nie „skakały” przy zmianach.
- **Granice i stany na mapie:**
  - Granice wewnętrzne 18 dzielnic w obrębie tej samej strefy: cienka linia przerywana (`rgba(15, 23, 42, 0.45)`).
  - Zewnętrzne granice między 6 strefami: wyraźniejsza, grubsza linia ciągła.
  - Wybrana strefa: wyraźny złoty/jasny obrys i lekkie podbicie jasności, żeby gracz natychmiast widział zasięg swojej inwestycji.
  - Hover dzielnicy: subtelne rozjaśnienie całej strefy + elegancki, kontrastowy tooltip przy kursorze (który nigdy nie wychodzi poza krawędź okna).
- **Przyciski inwestycji w panelu strefy:**
  - Czytelna karta każdego z 3 typów inwestycji (koszt w wyraźnej plakietce, konkretny efekt, wyraźny stan zaznaczony z etykietą np. `✓ Zaplanowano (kliknij, aby cofnąć)`).
  - Stan zablokowany w Kadencji 5 (Budowa mieszkań): przygaszony, z wyraźnym komunikatem ze specyfikacji.
  - Przycisk `Zakończ kadencję X/5`: wyraźny główny przycisk akcji w górnym pasku HUD.

---
3. OPTYMALIZACJA POD OSADZENIE W GOOGLE SITES (IFRAME)

- Zapewnij pełną responsywność dla typowych rozmiarów ramki iframe w Google Sites (np. `960×600`, `1200×700`, `1440×850`):
  - Górny pasek `#kpi-bar` nie może powodować poziomego paska przewijania — przy węższej szerokości elementy układają się zgrabnie w 2 kompaktowych liniach.
  - Prawy panel strefy (`#zone-panel`) mieści się zawsze wewnątrz wysokości widoku (`max-height: calc(100% - 24px); overflow-y: auto;`) z cienkim, dyskretnym paskiem przewijania.
  - Ekran końcowy 2050 (`#final-report`) oraz okno diagnostyki testów mieszczą się w `90vh` z wewnętrznym scrollem, gdyby okno iframe było niższe.
  - Przycisk `Restart` działa bez `window.confirm()` (może mieć np. dwuklik „Restart” -> „Na pewno?” albo natychmiastowy reset, bez blokujących okien przeglądarki).
- Upewnij się, że przycisk `Testy: 4/4 PASS` w rogu nadal działa i pozwala otworzyć raport integralności oraz audyt 4 strategii.

Wygeneruj kompletny, finalny, gotowy do wklejenia w Google Sites plik HTML.

### Prompt 04

Etap 4 działa w 100% poprawnie (legenda, zoom/pan, klikalność, responsywność i testy 4× PASS). Wykonaj teraz WYŁĄCZNIE lifting wizualny samej mapy SVG (styl „grand strategy / taktyczna makieta pseudo-2.5D”).

NAJWAŻNIEJSZE OGRANICZENIA (BEZWZGLĘDNE):
1. NIE MODYFIKUJ modułów `DATA`, `ENGINE`, `TESTS` ani znaczenia przedziałów i progów w `MAP_SCALES`. Testy muszą nadal zwracać 4× PASS.
2. NIE zmieniaj logiki gry, stanu aplikacji, mechaniki inwestycji, budżetów, kadencji, układu paneli HUD ani obsługi zoom/pan i kliknięć (`data-zone`, `data-district`).
3. ZAKAZ używania CSS 3D (`perspective`, `rotateX`, `rotateY`) na mapie — psuje to ostrość tekstu i celność zoom/kliknięć w SVG. Efekt pseudo-2.5D osiągnij wyłącznie czystym, lekkim SVG + CSS.
4. NIE dodawaj zewnętrznych bibliotek, obrazów, fontów ani ciężkich animacji pętlowych (mapa musi działać płynnie w 60 FPS w iframe Google Sites).
5. Wprowadź zmiany chirurgicznie w istniejącym pliku HTML (modyfikując wyłącznie style CSS mapy, `<defs>` oraz warstwę renderowania mapy SVG i ewentualnie kosmetykę legendy).

---
PRZED KODEM (KRÓTKO):
W 3–4 zdaniach opisz krótko przyjęty kierunek wizualny („taktyczna makieta pseudo-2.5D”), a następnie zaktualizuj plik HTML.

---
SPECYFIKACJA LIFTINGU WIZUALNEGO MAPY (PSEUDO-2.5D „TAKTYCZNA MAKIETA”)

1. TŁO STOŁU TAKTYCZNEGO (POZA GRANICAMI MIASTA):
- Głębokie, ciemnogranatowe tło z delikatną radialną winietą (lekki „reflektor” skupiony na centrum Warszawy, ciemniejsze narożniki).
- Bardzo subtelna siatka kartograficzna (cieniutkie linie współrzędnych o niskim `opacity`) oraz dyskretny, minimalistyczny znak północy / róża wiatrów w wolnym rogu tła mapy (`pointer-events: none`), nie kolidujący z panelami HUD.

2. EFEKT GŁĘBI I GRUBOŚCI PŁYTY MIASTA (PSEUDO-2.5D BEZ ZNIEKSZTAŁCANIA KLIKNIĘĆ):
Wewnątrz `<g id="map-viewport">` ułóż warstwy w ścisłej kolejności od dołu do góry:
- **Warstwa 1 — Miękki cień rzutu miasta:** zduplikowane ścieżki dzielnic (lub obrys miasta) w kolorze ciemnego granatu/czerni, przesunięte o ok. `translate(4, 18)` z jednym lekkim filtrem rozmycia (`feGaussianBlur`), tworzące wrażenie, że makieta unosi się lekko nad stołem.
- **Warstwa 2 — Cokół / grubość 2.5D (extrusion):** ta sama sylwetka miasta w ciemnym, chłodnym kolorze krawędzi (np. `#0b1220` / `#162033` z delikatnym obrysem), przesunięta o `translate(0, 10)` bezpośrednio pod główną warstwą dzielnic. Daje to natychmiastowy efekt trójwymiarowej grubości makiety bez ruszania geometrii klikalnych dzielnic.
- **Warstwa 3 — Główne 18 dzielnic (6 grup stref `.zone-group`):**
  - Wypełnienie nadal pochodzi 1:1 z `MAP_SCALES` (pełna zgodność z legendą!), ale zyskują subtelny relief dzięki nałożeniu delikatnego, półprzezroczystego gradientu kierunkowego (światło z lewego górnego rogu, bardzo lekki cień w prawym dolnym rogu — tak, aby nie przekłamać koloru z legendy).
  - Wyraźna hierarchia granic:
    - wewnętrzne granice dzielnic w tej samej strefie: cienkie, eleganckie, lekko prześwitujące,
    - granice między 6 strefami: wyraźniejsze, z subtelnym ciemnym obrysem zewnętrznym i bardzo cienkim jasnym rozbłyskiem krawędziowym (efekt fazowanej krawędzi / bevel).
- **Warstwa 4 — Uniesienie aktywnej i najeżdżanej strefy:**
  - Przy najechaniu (`hover`): delikatne rozjaśnienie całej strefy i subtelne podbicie obrysu.
  - Dla wybranej strefy (`.is-selected`): płynne, lekkie uniesienie całej grupy strefy w górę (`transform: translateY(-4px)` z krótkim `transition: transform 0.18s ease`), delikatny cień pod strefą oraz elegancki złoto-bursztynowy obrys z miękką poświatą (`#fbbf24`), dzięki czemu wybrana strefa wygląda jak podniesiony pionek/sektor na mapie strategicznej.
  - Upewnij się, że aktywna strefa jest renderowana na wierzchu (lub nie jest przycinana sąsiednimi obrysami).

3. BARDZIEJ ATRAKCYJNA, „WCIĘTA” WISŁA:
- Zbuduj Wisłę z 3 lekkich warstw tej samej ścieżki (`pointer-events: none`):
  1. Ciemniejsze, lekko szersze koryto / cień brzegów (wrażenie wcięcia rzeki poniżej poziomu lądu),
  2. Główna wstęga wody z pionowym/skośnym gradientem głębokiego taktycznego błękitu/granatu (np. od `#1d4ed8`/`#0369a1` do `#0c4a6e`),
  3. Cienka, subtelna, półprzezroczysta linia nurtu pośrodku (jasny cyjan, niskie `opacity`), dodająca życia rzece bez kiczu.

4. CZYTELNOŚĆ ETYKIET I DOPRACOWANIE ODZNAK STREF:
- Zachowaj powiększone, ostre napisy 18 dzielnic z obwódką (`paint-order: stroke`).
- Odznaki 6 stref (`S1 · 5006 zł` / `S1 · -12.0 tys.` + znaczniki `[M] [T] [Z]`) wystylizuj jak eleganckie, ciemne taktyczne plakietki z cienką ramką, subtelnym cieniem i małą kolorową kropką odpowiadającą aktywnemu kolorowi strefy z `MAP_SCALES`.
- Jeśli aktywna strefa unosi się o `-4px`, jej etykieta/odznaka powinna unosić się razem z nią (albo pozostać spójnie wycentrowana).

5. LEGENDA I SPÓJNOŚĆ KOLORÓW:
- Uporządkuj lekko wygląd próbek w legendzie (np. lekko zaokrąglone „kafelki” z delikatnym obrysem i tym samym kierunkowym połyskiem), pilnując, aby 5 przedziałów kolorystycznych dla `Czynsze (P)` i `Bilans (D−S)` nadal pochodziło w 100% z `MAP_SCALES` i dokładnie odpowiadało kolorom na mapie.

Zastosuj wyłącznie ten lifting wizualny mapy i zachowaj pełną poprawność wszystkich funkcji oraz testów 4× PASS.

### Prompt 05

Mapa 2.5D wygląda świetnie i wszystko działa bezbłędnie. Przechodzimy do kontrolowanego ulepszenia UX/UI, które realizujemy w 3 osobnych krokach: Etap A, Etap B i Etap C.

W TEJ WIADOMOŚCI WYKONUJESZ WYŁĄCZNIE ETAP A I ZATRZYMUJESZ SIĘ.

BEZWZGLĘDNE OGRANICZENIA BEZPIECZEŃSTWA:
1. NIE MODYFIKUJ modułów `DATA`, `ENGINE`, `TESTS` ani żadnych wzorów, parametrów, budżetów czy warunków zwycięstwa. Testy muszą nadal zwracać 4× PASS.
2. NIE MODYFIKUJ geometrii, kolorów, warstw 2.5D, Wisły ani obsługi zoom/pan i kliknięć mapy SVG.
3. NIE dodawaj jeszcze przycisków „Wykresy i analiza” ani „Mikropedia” (zrobimy to dopiero w Etapie B i C).
4. Nie przepisuj całej aplikacji od zera — zmodyfikuj wyłącznie style CSS oraz funkcje renderujące górny pasek (`#kpi-bar`) i prawy panel strefy (`#zone-panel`) w module `UI`.
5. Zachowaj pełną zgodność z Google Sites (jeden plik HTML, brak zewnętrznych bibliotek, brak `alert()`/`confirm()`, responsywność dla okien 960×600 i większych).

---
KRÓTKI PLAN PRZED KODEM:
W 4–5 zwięzłych punktach wypisz, które dokładnie funkcje/sekcje CSS zmieniasz w Etapie A, a następnie zaktualizuj plik HTML.

---
ZAKRES ETAPU A:

### 1. PRZEPROJEKTOWANIE GÓRNEGO PASKA (`#kpi-bar`) — 2 ZWARTE POZIOMY
Zastąp ciasny pasek z technicznymi symbolami przejrzystym, dwupoziomowym nagłówkiem o rozsądnej łącznej wysokości (ok. 96–112px, tak aby mapa nadal zajmowała ok. 80%+ ekranu i bez przewijania strony):

- **Poziom 1 (pasek kadencji i dowodzenia):**
  - Po lewej: tytuł/kadencja (np. `Kadencja 1/5 (2026–2030) · Presja metropolii`) oraz czytelna informacja o napływie w tej kadencji (`Napływ: +10 tys. gospodarstw`).
  - Na środku: wyraźnie wyeksponowany **Budżet kadencji** (np. `Pozostały budżet: 8,0 / 8,0 mld zł` z krótką etykietą `niewydany przepada`). Przy wyborze inwestycji wartość od razu się aktualizuje i delikatnie podświetla zmianę.
  - Po prawej: przyciski `Zakończ kadencję X/5` (wyraźny złoto-bursztynowy przycisk akcji) oraz `Restart`.

- **Poziom 2 (6 większych, czytelnych kafelków ekonomicznych):**
  Zastąp techniczne symbole prostymi polskimi nazwami, powiększ główne liczby (`tabular-nums`) i dodaj małą ikonkę informacji `i` na każdym kafelku (wyświetlającą krótki, zrozumiały opis po najechaniu lub kliknięciu — upewnij się, że chmurka nie ucina się przy krawędziach ekranu i ma wysoki `z-index` nad mapą):
1. **Zadowolenie mieszkańców** (lekko wyróżniony kafelek główny, np. `60,1%`) — opis `i`: *„Główny wskaźnik sukcesu (0–100%). Rośnie dzięki wyższej jakości życia i zieleni, a spada przy wysokich czynszach i braku mieszkań.”*
2. **Brakujące mieszkania** (wartość `L_miasto`, np. `20,0 tys.`) — opis `i`: *„Fizyczny deficyt w całej Warszawie: o tyle gospodarstw domowych jest więcej niż wszystkich dostępnych mieszkań w mieście.”*
3. **Niedopasowanie lokalne** (wartość `L_lokalne`, np. `5,0 tys.`) — opis `i`: *„Mieszkania istnieją w innych częściach miasta, ale brakuje ich tam, gdzie ludzie chcą mieszkać (braki w jednych strefach przy wolnych lokalach w innych).”*
4. **Średni czynsz** (wartość `P_avg`, np. `3 930 zł`) — opis `i`: *„Szacowany średni czynsz miesięczny ważony liczbą mieszkańców. Rośnie, gdy popyt przewyższa podaż mieszkań.”*
5. **Jakość życia** (wartość `Q_avg`, np. `66,6 pkt`) — opis `i`: *„Średni poziom transportu, infrastruktury i otoczenia w mieście (skala 0–100). Zwiększa atrakcyjność stref i zadowolenie.”*
6. **Premia za zieleń** (wartość `G`, np. `+0 / 10 pkt`) — opis `i`: *„Ogólnomiejski bonus z parków i zieleni bezpośrednio doliczany do zadowolenia wszystkich mieszkańców. Maksymalna premia to +10 pkt (5 inwestycji).”*

- **Strzałki i kolory zmian (od Kadencji 1 w górę):**
  - Porównaj bieżący stan z poprzednią kadencją (`prevState`) i pokaż małą, czytelną zmianę obok/pod liczbą (np. `▲ +3,2`, `▼ -120 zł`).
  - Stosuj intuicyjne kolory:
    - Zielony = zmiana korzystna (wzrost: Zadowolenie, Jakość życia, Premia za zieleń; spadek: Brakujące mieszkania, Niedopasowanie lokalne, Średni czynsz).
    - Czerwony/pomarańczowy = zmiana niekorzystna (odwrotnie).
    - Szary `—` przy braku zmiany lub w stanie startowym `t = 0`.

---
### 2. UPROSZCZENIE I LEPSZA HIERARCHIA PANELU STREFY (`#zone-panel`)
Zachowaj pływającą formę panelu po prawej stronie (z przyciskiem zamknięcia `×`), ale uporządkuj go tak, aby gracz od razu rozumiał sytuację strefy bez przedzierania się przez ścianę liczb i bez nadmiernego przewijania:

1. **Nagłówek strefy:**
  - Wyraźna nazwa strefy (`Strefa X: [Nazwa]`), pod nią dyskretnie lista dzielnic (`Obejmująca: ...`) i krótka adnotacja `Inwestycje obejmują całą strefę`.
2. **Jednozdaniowa diagnoza strefy (wyróżniony boks pod nagłówkiem):**
  - Wyliczana automatycznie prostym językiem z realnych liczb strefy (bez zmiany modelu), np.:
    - jeśli `D - S >= 8`: „Poważny niedobór mieszkań winduje tu czynsze — budowa nowych lokali lub lepszy dojazd z tańszych stref pomoże odciążyć rynek.”
    - jeśli `D - S > 2`: „Chętnych jest więcej niż dostępnych mieszkań, co podnosi lokalne czynsze.”
    - jeśli `Q < 60` i `S >= D`: „Strefa ma wolne mieszkania i niższe czynsze, ale niska jakość życia i transportu zniechęca mieszkańców.”
    - jeśli `S - D >= 2`: „Strefa ma wolne mieszkania — poprawa transportu lub zieleni może przyciągnąć tu chętnych z droższych części miasta.”
    - w przeciwnym razie: „Rynek w tej strefie jest względnie zrównoważony — możesz wzmacniać jakość życia lub przygotować się na napływ nowych mieszkańców.”
3. **3 główne, czytelne kafelki na górze panelu:**
  - **Szacowany czynsz** (duża liczba, np. `5 006 zł/mies.`)
  - **Bilans mieszkań** (prosty komunikat z kolorem: np. `Brakuje 12,0 tys.` lub `Wolne: 3,0 tys.` lub `Równowaga`)
  - **Jakość życia** (`82 / 100`)
4. **Szczegóły rynku (kompaktowa siatka 2×2 lub zwijana sekcja poniżej głównych kafelków):**
  - Bez usuwania żadnych danych pokaż w lekkiej, mniej dominującej formie:
    - Chętni (popyt): `172,0 tys.`
    - Dostępne mieszkania (podaż): `160,0 tys.`
    - W budowie (wejdą za 1 kadencję): `0,0 tys.` (wyróżnione, jeśli `> 0`)
    - Migracja w ostatniej kadencji: `+X,X / -X,X tys.`
5. **3 karty inwestycji jako jasne decyzje strategiczne (bez żargonu i symboli `Q`, `G`, `B_tok`):**
   Zachowaj pełną mechanikę toggle (kliknięcie wybiera, ponowne kliknięcie cofa i zwraca budżet), blokadę przy braku budżetu i wymaganą blokadę budowy w Kadencji 5. Każda karta powinna w zwięzłym, skanowalnym układzie pokazywać:
- **Tytuł decyzji + plakietka kosztu** (np. `2,0 mld zł`) + wyraźny stan (`✓ Wybrano — kliknij, by cofnąć`).
- **Zysk i czas efektu** (krótka linijka z wyraźną etykietą „Kiedy: ...”).
- **Skutek ekonomiczny** (1 zwięzłe zdanie prostym językiem).

   Konkretne, zrozumiałe treści dla 3 kart:
- **Budowa mieszkań miejskich (`2,0 mld zł`):**
  - *Zysk:* `+5 000 nowych mieszkań` · *Efekt:* **w kolejnej kadencji (opóźnienie 5 lat)**.
  - *Skutek:* Zmniejsza brak mieszkań i hamuje wzrost czynszów dopiero po ukończeniu budowy.
  - *(W Kadencji 5: przycisk nieaktywny z dokładnym komunikatem ze specyfikacji: „Niedostępne w ostatniej kadencji — cykl budowy trwa 5 lat i lokale nie zdążą wejść na rynek przed rokiem 2050”.)*
- **Rozwój transportu — metro, kolej, tramwaje (`2,5 mld zł`):**
  - *Zysk:* `+15 pkt do jakości życia w strefie` · *Efekt:* **natychmiast**.
  - *Skutek:* Szybko podnosi atrakcyjność strefy; przyciąga mieszkańców z innych dzielnic (co w zatłoczonej strefie może dodatkowo podbić czynsz).
- **Zieleń i przestrzeń publiczna (`1,0 mld zł`):**
  - *Zysk:* `+3 pkt do jakości życia w strefie` + **`+2 pkt` do ogólnomiejskiej premii za zieleń** · *Efekt:* **natychmiast**.
  - *Skutek:* Poprawia lokalne otoczenie i bezpośrednio podnosi zadowolenie całej Warszawy do limitu premii (obecnie `X/10 pkt`; po osiągnięciu `10/10` nadal poprawia jakość życia w strefie, ale nie zwiększa już premii ogólnej).

6. **Zwarty podgląd zaplanowanych decyzji w tej kadencji:**
- Na samym dole panelu zostaw kompaktową listę (np. pigułki/krótkie wiersze) z wybranymi inwestycjami w całym mieście oraz łącznym wydatkiem, żeby gracz wiedział, na co wydał budżet w innych strefach.

Zastosuj WYŁĄCZNIE zmiany z Etapu A, zweryfikuj, że testy nadal zwracają 4× PASS i ZATRZYMAJ SIĘ przed Etapem B.

### Prompt 06

Etap A działa bezbłędnie (proporcje mapy idealne, pasek czytelny, panel strefy i inwestycje działają, testy 4× PASS). Przechodzimy teraz do ETAPU B i ZATRZYMUJEMY SIĘ po jego zakończeniu.

BEZWZGLĘDNE OGRANICZENIA BEZPIECZEŃSTWA:
1. NIE MODYFIKUJ modułów `DATA`, `ENGINE`, `TESTS`, `MAP_SCALES`, mapy SVG 2.5D ani świeżo dopracowanego górnego paska `#kpi-bar` i panelu strefy `#zone-panel`. Testy muszą nadal zwracać 4× PASS.
2. W Etapie B NIE rysuj jeszcze finalnych wykresów SVG i NIE pisz pełnych artykułów Mikropedii (wypełnimy je dokładnie w Etapie C). Teraz budujesz WYŁĄCZNIE kafelki w lewym dolnym rogu, responsywny mechanizm otwierania/zamykania/przełączania obu paneli oraz ich czyste szkielety gotowe pod Etap C.
3. Nie przepisuj całej aplikacji — dodaj wyłącznie nowe style CSS, kontenery HTML oraz prostą obsługę stanu nakładek w module `UI`.
4. Zachowaj pełną zgodność z Google Sites (jeden plik HTML, zero zewnętrznych bibliotek, poprawne działanie w oknach od 960×600 w górę).

---
KRÓTKI PLAN PRZED KODEM:
W 3–4 krótkich punktach napisz, gdzie dokładnie umieścisz dok z przyciskami, jak unikniesz kolizji z obecnymi elementami (legendą, przyciskami zoomu `+ / − / Reset`, podsumowaniem kadencji i przyciskiem testów) oraz jakie nowe funkcje dodasz w `UI`. Następnie zaktualizuj plik HTML.

---
ZAKRES ETAPU B:

### 1. DWA WYRAŹNE KAFELKI W LEWYM DOLNYM ROGU (`#edu-dock`)
- Umieść w lewym dolnym rogu obszaru mapy dwa estetyczne, klikalne kafelki stojące bezpośrednio obok siebie (w jednym wierszu), w tej samej ciemnej stylistyce strategicznej ze złoto-bursztynowym akcentem dla stanu aktywnego:
  1. **Kafelek 1:** ikona wykresu (prosty inline SVG) + tytuł **`Wykresy i analiza`** + krótki podtytuł `Rynek i trendy`
  2. **Kafelek 2:** ikona książki (prosty inline SVG) + tytuł **`Mikropedia`** + krótki podtytuł `6 pojęć ekonomii`
- **Brak kolizji z obecnymi elementami:** sprawdź bieżące położenie przycisków zoomu (`+ / − / Reset`), legendy, podsumowania kadencji i przycisku testów. Jeśli przyciski zoomu znajdowały się w lewym dolnym rogu, przesuń je czysto w lewy górny róg (np. bezpośrednio pod legendę) albo tuż nad `#edu-dock`, tak aby nic na siebie nie zachodziło ani na 960×600, ani na dużym ekranie.

### 2. MECHANIZM OTWIERANIA, PRZEŁĄCZANIA I ZAMYKANIA PANELI
- Dodaj prosty stan w `UI`: `activeDrawer: null | 'charts' | 'mikropedia'` oraz `activeMikropediaTopic: 'popyt-podaz'`, a także pomocnicze funkcje:
  - `openChartsPanel()`
  - `openMikropedia(topicId)` (gotowa pod linkowanie pojęć w Etapie C)
  - `closeEduPanels()`
- **Zachowanie:**
  - Kliknięcie kafelka `Wykresy i analiza` otwiera panel analityczny (ponowne kliknięcie tego samego kafelka zamyka go).
  - Kliknięcie `Mikropedia` płynnie przełącza na panel Mikropedii (tylko jeden z tych dwóch paneli jest otwarty naraz).
  - Zamknięcie działa na 3 sposoby: przycisk `×` w nagłówku panelu, kliknięcie poza panelem (delikatne półprzezroczyste tło/backdrop) lub klawisz `Escape`.
  - Otwieranie i zamykanie paneli NIE zmienia stanu gry, nie resetuje wybranej strefy ani nie psuje zaplanowanych inwestycji.
- **Izolacja zdarzeń mapy (bardzo ważne!):**
  - Przewijanie kółkiem myszy (`wheel`) oraz przeciąganie wewnątrz otwartego panelu NIE MOŻE zoomować ani przesuwać mapy 2.5D pod spodem.

### 3. ESTETYCZNE SZKIELETY OBU PANELI (GOTOWE POD ETAP C)
Panele powinny otwierać się jako elegancki, czytelny panel wysuwany od lewej / od dołu (np. szerokość `min(760px, 92vw)`, wysokość do ok. `78vh`, z płynną animacją przejścia, wewnętrznym scrollem i wysokim `z-index` nad mapą, ale pod ekranem końcowym 2050):

- **Panel 1 — `#panel-charts` („Wykresy i analiza rynku”):**
  - Nagłówek z tytułem, przełącznikiem zakresu danych (`Cała Warszawa` + lista 6 stref `S1`–`S6` wygenerowana z `DATA`) oraz przyciskiem `×`.
  - 3 przejrzyste zakładki (lub sekcje): `Średni czynsz`, `Popyt i podaż`, `Zadowolenie` z czystymi kontenerami docelowymi (`#chart-rent-slot`, `#chart-ds-slot`, `#chart-satisfaction-slot`) oraz krótkim komunikatem roboczym pokazującym, że panel poprawnie czyta aktualny stan i długość historii z silnika (np. „Połączono z silnikiem: zapisane punkty w historii: X · Wykresy zostaną wypełnione w Etapie C”).

- **Panel 2 — `#panel-mikropedia` („Mikropedia — Ekonomia miasta”):**
  - Nagłówek z tytułem, krótkim podtytułem i przyciskiem `×`.
  - Układ dwukolumnowy (na wąskich ekranach jednokolumnowy):
    - Po lewej: klikalna lista 6 zagadnień (z obsługą aktywnego wyboru):
      1. `popyt-podaz` — Popyt i podaż
      2. `niedobor` — Niedobór i niedopasowanie
      3. `okres` — Krótki i długi okres
      4. `koszt-alternatywny` — Koszt alternatywny
      5. `efekty-zewnetrzne` — Efekty zewnętrzne
      6. `substytucja` — Substytucja i transport
    - Po prawej: czysty kontener `#mikropedia-article` wyświetlający aktualnie wybrany tytuł zagadnienia i krótki placeholder („Treść artykułu i przykłady z gry zostaną dodane w Etapie C”).

Zastosuj WYŁĄCZNIE zmiany z Etapu B, zweryfikuj, że testy nadal zwracają 4× PASS i ZATRZYMAJ SIĘ przed Etapem C.

### Prompt 07

Etap B działa wzorowo (oba kafelki są dobrze widoczne, panele otwierają/zamykają się płynnie bez zoomowania mapy pod spodem, a testy zwracają 4× PASS). Przechodzimy teraz do FINALNEGO ETAPU C: wypełnienia panelu „Wykresy i analiza rynku”, dodania 6 haseł „Mikropedii” oraz dyskretnych odnośników z interfejsu do Mikropedii.

BEZWZGLĘDNE OGRANICZENIA BEZPIECZEŃSTWA:
1. NIE MODYFIKUJ modułów `DATA`, `ENGINE`, `TESTS`, `MAP_SCALES`, mapy SVG 2.5D, mechaniki gry ani proporcji górnego paska i panelu strefy. Testy muszą nadal zwracać 4× PASS.
2. ZERO zewnętrznych bibliotek wykresowych (żadnego Chart.js, D3 itd.) — wszystkie wykresy i schematy generuj jako czysty, lekki inline SVG.
3. Wykresy w panelu „Wykresy i analiza” MUSZĄ opierać się WYŁĄCZNIE na rzeczywistych danych z tablicy `history` silnika. NIE generuj fikcyjnych krzywych równowagi rynkowej i NIE udawaj, że wykresy teoretyczne są obliczeniami gry.
4. Nie przepisuj całej aplikacji od zera — wypełnij utworzone w Etapie B sloty w `#panel-charts` i `#panel-mikropedia`, dodaj funkcje generujące SVG/komentarze w module `UI` oraz podepnij odnośniki do `openMikropedia(topicId)`.
5. Zachowaj pełną zgodność z Google Sites (jeden plik HTML, brak `alert()`/`confirm()`, płynne działanie w oknach od 960×600 w górę).

---
KRÓTKI PLAN PRZED KODEM:
W 4 krótkich punktach wymień funkcje, które dodajesz w module `UI` (renderowanie 3 wykresów SVG, generator komentarzy z `history`, treść i dynamiczne boxy Mikropedii oraz odnośniki z interfejsu). Następnie zaktualizuj plik HTML.

---
### 1. PANEL „WYKRESY I ANALIZA RYNKU” (`#panel-charts`)

Podłącz przygotowany w Etapie B przełącznik zakresu (`Cała Warszawa` lub konkretna strefa `S1`–`S6`) oraz 3 zakładki do rzeczywistej tablicy `history` z silnika.
- **Stan początkowy (`history.length === 1`, przed 1. kadencją):** wykresy muszą działać bez błędów (zero dzielenia przez zero!) — pokaż dane początkowe dla punktu `Start (2025)` na pełnej, stałej osi 6 punktów czasu (`2025`, `2030`, `2035`, `2040`, `2045`, `2050`) oraz czytelny komunikat: *„Widzisz punkt startowy (2025). Zakończ 1. kadencję, aby zobaczyć, jak Twoje decyzje zmieniają trendy na rynku.”*
- **Automatyczne odświeżanie:** po zakończeniu kadencji, restarcie gry lub zmianie strefy w selektorze wykresy i komentarze od razu aktualizują się na bieżąco.
- **Spójny styl wykresów SVG:** ciemne tło kartograficzne, delikatna siatka pozioma, czytelne podpisy osi (`tabular-nums`), konkretne wartości przy punktach/słupkach (lub w lekkim podglądzie), czytelna legenda kolorów nad wykresem.

Zaimplementuj 3 wykresy + dynamiczny boks **„Co mówią dane?”** obok/pod każdym wykresem:

#### A. Zakładka 1 — Zmiany średniego czynszu (`#chart-rent-slot`)
- **Wykres liniowy SVG** (oś X: lata `2025`–`2050`, oś Y: czynsz w `zł/mies.`, z sensownym marginesem skali):
  - Gdy wybrano `Cała Warszawa`: główna linia średniego czynszu w mieście (`P_avg`) w kolorze złoto-bursztynowym z wyraźnymi punktami i etykietami wartości.
  - Gdy wybrano konkretną strefę (`S1`–`S6`): linia czynszu wybranej strefy (`zone.P`) w kolorze wyróżniającym ORAZ subtelna, przerywana linia odniesienia dla średniej całej Warszawy (`P_avg`), aby gracz od razu widział, czy dana strefa jest droższa czy tańsza od miasta i jak zmienia się ten dystans.
- **Dynamiczne wyjaśnienie mikroekonomiczne (na bazie realnych zmian `prev` → `curr`):**
  - Wylicz realną różnicę czynszu (`ΔP`), zmianę popytu (`ΔD`) i podaży (`ΔS`) w ostatniej kadencji (dla miasta lub wybranej strefy) i wygeneruj 2–3 konkretne, zrozumiałe zdania, np.:
    - jeśli `ΔS > 0` i czynsz spadł lub wzrósł słabo: *„Oddanie nowych mieszkań zwiększyło podaż (+X tys. lokali), co ograniczyło presję na wzrost czynszów (zmiana: Y zł).”*
    - jeśli `ΔD > ΔS` i czynsz wzrósł: *„Liczba chętnych rosła szybciej niż liczba dostępnych mieszkań, dlatego presja popytu podniosła czynsz o +Y zł.”*
    - jeśli `t === 0`: krótka diagnoza punktu startowego (czy wybrana strefa jest powyżej czy poniżej średniej miejskiej i dlaczego).

#### B. Zakładka 2 — Popyt i podaż mieszkań (`#chart-ds-slot`)
- **Wykres słupkowy grupowany SVG** dla każdej rozegranej kadencji (`2025`–`2050`):
  - Dla każdego roku dwa stojące obok siebie słupki w `tys.`:
    1. **Chętni na mieszkanie (popyt `D`)** — np. ciepły pomarańcz/bursztyn,
    2. **Dostępne mieszkania (podaż `S`)** — np. chłodny błękit/turkus.
  - Działa zarówno dla `Cała Warszawa` (`sumD` vs `sumS`), jak i dla wybranej strefy (`zone.D` vs `zone.S`).
  - Nad każdą parą słupków (lub w zwięzłym podpisie pod osią) pokaż czytelnie bieżącą lukę, np. `−20,0 tys.` (deficyt) lub `+3,0 tys.` (wolne).
- **Dynamiczne wyjaśnienie mikroekonomiczne:**
  - Prostym językiem tłumaczy, skąd bierze się aktualna różnica między słupkami (napływ nowych gospodarstw, oddane mieszkania z poprzedniej kadencji albo migracja między strefami po inwestycjach w transport).
  - Jeśli w mieście lub wybranej strefie są mieszkania w budowie (`pipeline > 0`), wyraźnie zaznacz: *„W budowie jest obecnie X tys. lokali — powiększą niebieski słupek podaży w kolejnej kadencji.”*

#### C. Zakładka 3 — Zadowolenie mieszkańców (`#chart-satisfaction-slot`)
- **Wykres liniowy z lekkim wypełnieniem pola (area) SVG** dla wskaźnika `Z` (`0–100%`) w kolejnych kadencjach (`2025`–`2050`), z wyraźnie zaznaczonymi punktami i wartościami procentowymi.
  - Jeśli gracz ma w selektorze wybraną konkretną strefę, wyświetl zwięzłą, estetyczną notatkę: *„Zadowolenie mieszkańców mierzone jest łącznie dla całej Warszawy”*, a wykres zawsze pokazuje realny przebieg `Z` dla miasta.
- **Czytelny rozkład 4 czynników wpływających na wynik (bez żargonu wzoru):**
  - Pokaż w 2 krótkich kolumnach („Co podnosi wynik” vs „Co obniża wynik”) realne bieżące wartości:
    - **Podnosi:** Jakość życia (`Q_avg pkt`) oraz Premia za zieleń (`+G / 10 pkt`).
    - **Obniża:** Wysokość czynszów (`P_avg zł`) oraz Brakujące mieszkania (`L_miasto tys.`) + niedopasowanie lokalne (`L_lokalne tys.`).
- **Dynamiczne wyjaśnienie mikroekonomiczne:**
  - Porównuje ostatnią zmianę `ΔZ` z realnymi zmianami w ostatniej kadencji i wskazuje w 2 zdaniach główny powód wzrostu lub spadku zadowolenia.

---
### 2. PANEL „MIKROPEDIA” (`#panel-mikropedia`)

Wypełnij wszystkie 6 zagadnień ze zdefiniowanymi w Etapie B identyfikatorami. Każde hasło ma mieć lekką, skanowalną budowę (bez długich bloków akademickiego tekstu):
1. **W skrócie** — 2–3 proste zdania zrozumiałe dla każdego.
2. **Przykład z Warszawy** — 1–2 konkretne zdania z realiów miasta.
3. **Teraz w Twojej grze** — wyróżniony boks z **żywymi liczbami z bieżącego stanu gry** (odświeżany przy każdym otwarciu hasła!).
4. **Prosty schemat (opcjonalnie)** — czysty, mały inline SVG tam, gdzie realnie pomaga zrozumieć pojęcie:
  - w `popyt-podaz`: prosty podręcznikowy schemat krzywych popytu i podaży z **wyraźnym podpisem**: *„Ilustracja teorii mikroekonomii (schemat podręcznikowy — silnik gry wylicza czynsz na podstawie proporcji popytu do podaży)”*,
  - w `okres`: prosta 3-etapowa oś czasu (`Kadencja N: Decyzja i koszt` → `5 lat budowy` → `Kadencja N+1: Nowe mieszkania na rynku`),
  - w `substytucja`: prosty schemat strzałkowy (`Droga strefa` → `Inwestycja w transport w tańszej strefie` → `Odpływ części chętnych i spadek presji`).
5. **Rozwiń szczegóły** — zwijana sekcja (`<details>` z estetycznym przyciskiem `Pokaż więcej szczegółów`), zawierająca 2–3 zdania o głębszym mechanizmie ekonomicznym i dylematach strategicznych.

Treści i żywe dane dla 6 haseł:
1. **`popyt-podaz` — Popyt i podaż:** jak relacja liczby chętnych (`D`) do liczby mieszkań (`S`) kształtuje czynsze. *W Twojej grze:* aktualny średni czynsz (`P_avg`), najdroższa vs najtańsza strefa i ich bilans mieszkań.
2. **`niedobor` — Niedobór i niedopasowanie mieszkań:** kluczowa różnica między brakiem mieszkań w całym mieście (`L_miasto`) a lokalnym niedopasowaniem (`L_lokalne` — puste lokale na obrzeżach przy ciasnocie w centrum). *W Twojej grze:* bieżące `L_miasto` tys. vs `L_lokalne` tys. + informacja, ile stref ma dziś deficyt, a ile wolne lokale.
3. **`okres` — Krótki i długi okres (dlaczego budownictwo trwa):** dlaczego transport i zieleń działają od razu, a mieszkania wchodzą na rynek z 5-letnim opóźnieniem (i dlatego nie można ich zacząć w Kadencji 5). *W Twojej grze:* liczba mieszkań aktualnie w budowie (`pipeline`) i kadencja, w której trafią na rynek (lub informacja, że nic obecnie się nie buduje).
4. **`koszt-alternatywny` — Koszt alternatywny:** ograniczony budżet kadencji (który przepada, jeśli go nie wydasz) oznacza, że każda inwestycja zabiera środki innej opcji. *W Twojej grze:* bieżący pozostały budżet kadencji oraz przykład, co jeszcze można za niego sfinansować (np. ile budów mieszkań lub projektów zieleni).
5. **`efekty-zewnetrzne` — Efekty zewnętrzne:** jak inwestycja w jednej strefie (np. parki i zieleń) przynosi korzyść całemu miastu (premia do zadowolenia wszystkich mieszkańców), a z drugiej strony jak poprawa atrakcyjności zatłoczonej strefy może podnieść czynsze sąsiadom. *W Twojej grze:* aktualny poziom ogólnomiejskiej premii za zieleń (`G / 10 pkt`) oraz ile inwestycji w zieleń brakuje do maksimum.
6. **`substytucja` — Substytucja lokalizacji i wpływ transportu:** mieszkańcy porównują czynsz i jakość dojazdu — lepsze metro lub tramwaj w tańszej strefie czyni ją realnym zamiennikiem drogiego centrum i rozładowuje presję czynszową. *W Twojej grze:* największa zmiana migracji z ostatniej kadencji (lub w `t = 0` wskazanie stref z wolnymi mieszkaniami i niższą jakością, gdzie transport ma największy potencjał).

---
### 3. DYSKRETNE ODNOŚNIKI Z INTERFEJSU DO MIKROPEDII

Dodaj w istniejących podpowiedziach i kartach inwestycji delikatne, nienachalne przyciski/linki tekstowe `Zobacz w Mikropedii →` wywołujące `openMikropedia('...')`:
- W chmurkach informacyjnych (`i`) górnego paska `#kpi-bar` (upewnij się, że chmurki `i` można kliknąć/utrzymać otwarte pod kursorem, aby kliknięcie linku w środku działało niezawodnie na myszce i touchpadzie!):
  - `Brakujące mieszkania` → `openMikropedia('niedobor')`
  - `Niedopasowanie lokalne` → `openMikropedia('niedobor')`
  - `Średni czynsz` → `openMikropedia('popyt-podaz')`
  - `Premia za zieleń` → `openMikropedia('efekty-zewnetrzne')`
  - Przy etykiecie budżetu kadencji (`i` lub mały link) → `openMikropedia('koszt-alternatywny')`
- W panelu strefy `#zone-panel` (mały dyskretny link na dole odpowiedniej karty inwestycji lub obok etykiety czasu efektu, ze `stopPropagation()`, aby kliknięcie linku NIE zaznaczało/odznaczało inwestycji!):
  - Karta **Budowa mieszkań** → link `? Dlaczego 5 lat` → `openMikropedia('okres')`
  - Karta **Rozwój transportu** → link `? Jak działa migracja` → `openMikropedia('substytucja')`
  - Karta **Zieleń i przestrzeń** → link `? Premia dla całego miasta` → `openMikropedia('efekty-zewnetrzne')`

Zastosuj WYŁĄCZNIE zmiany z Etapu C, upewnij się, że nie powstały żadne błędy w konsoli, że wszystkie testy nadal zwracają 4× PASS i wygeneruj kompletny, finalny plik HTML gotowy do osadzenia w Google Sites.

### Prompt 08

Etap C działa bardzo dobrze (wykresy, Mikropedia, odnośniki i testy 4/4 PASS). Przechodzimy do ostatniego, dopracowującego ETAPU D: 4 korekty merytoryczno-wizualne oraz przebudowa podsumowania po kliknięciu „Zakończ kadencję” na pełnoekranowy ekran prasowy.

BEZWZGLĘDNE OGRANICZENIA BEZPIECZEŃSTWA:
1. NIE MODYFIKUJ modułów `DATA`, `ENGINE`, `TESTS`, `MAP_SCALES`, mapy 2.5D ani mechaniki gry. Nazwy pól w silniku (np. `Z`) zostają bez zmian — zmieniamy WYŁĄCZNIE etykiety wyświetlane w UI. Testy muszą nadal zwracać 4× PASS.
2. Nie przepisuj całej aplikacji od zera — wprowadź chirurgiczne poprawki w `UI` (etykiety, oś wykresów, plakietki źródeł) oraz zastąp obecny modal `#turn-summary` nowym pełnoekranowym widokiem prasowym.
3. Zachowaj pełną zgodność z Google Sites (jeden plik HTML, brak zewnętrznych bibliotek i fontów, brak `alert()`/`confirm()`, poprawne przewijanie i układ w oknach od 960×600 w górę).

---
NAJPIERW KRÓTKO (4–5 ZDAŃ):
Opisz krótko koncepcję wizualną i układ nowego pełnoekranowego ekranu prasowego oraz listę miejsc, w których wprowadzasz poprawki merytoryczne. Następnie zaktualizuj kompletny plik HTML/CSS/JS.

---
CZĘŚĆ 1 — 4 POPRAWKI MERYTORYCZNE I CZYTELNOŚCI

1. **UJEDNOLICENIE OSI CZASU (ZERO „2025”):**
  - Sprawdź rok startowy używany w grze (`2026`). Wszystkie wykresy, osie X, komunikaty stanu początkowego, raporty i opisy w Mikropedii muszą zaczynać się od **`2026`** (np. oś X: `Start (2026)`, `2030`, `2035`, `2040`, `2045`, `2050` — dopasowana dokładnie do końców kolejnych 5 kadencji).
  - Usuń WSZYSTKIE wystąpienia roku `2025` z wykresów, etykiet i opisów tekstowych.

2. **UCZCIWA OŚ Y NA WYKRESIE „POPYT I PODAŻ” (`#chart-ds-slot`):**
- Oś Y wykresu słupkowego MUSI zaczynać się od **`0`** (`yMin = 0`), a górna granica ma mieć lekki zapas (`yMax = ceil(maxVal * 1.12)` lub ładnie zaokrąglona wartość powyżej maksimum).
  - Dzięki temu wysokość słupków odzwierciedla rzeczywistą skalę miasta i nie wyolbrzymia optycznie różnicy między popytem a podażą.
  - Aby sama różnica pozostała natychmiast czytelna mimo pełnej skali od zera, pokaż nad każdą parą słupków (lub w czystej etykiecie pod rokiem) wyraźny, kolorowy wskaźnik luki: np. `Deficyt −20,0 tys.` / `Wolne +3,0 tys.` wraz z wartością procentową lub dokładnymi liczbami słupków.

3. **WYRAŹNE OZNACZENIE: „DANE Z TWOJEJ SYMULACJI” vs „SCHEMAT TEORETYCZNY”:**
- Wprowadź dwie spójne, czytelne plakietki (badge):
  - **`● DANE Z TWOJEJ SYMULACJI`** (np. chłodny turkus/zieleń) — umieść wyraźnie w nagłówku każdego z 3 wykresów w panelu „Wykresy i analiza” oraz na boksach „Teraz w Twojej grze” w Mikropedii.
    - **`▲ SCHEMAT TEORETYCZNY (POGLĄDOWY)`** (np. ciepły bursztyn/fiolet) — umieść wyraźnie nad każdym rysunkiem poglądowym w Mikropedii (krzywe D/S, oś czasu budowy, schemat substytucji) wraz z krótkim podpisem wyjaśniającym, że to ilustracja teorii ekonomii, a nie wykres wygenerowany z bieżących obliczeń gry.

4. **PRECYZYJNA NAZWA WSKAŹNIKA: „INDEKS ZADOWOLENIA MIESZKAŃCÓW”:**
- W całym interfejsie użytkownika (górny kafelek `#kpi-bar`, tytuł zakładki i wykresu, ekran prasowy, ekran końcowy 2050, opisy w Mikropedii) zastąp ogólne „Zadowolenie” / „Zadowolenie mieszkańców” bardziej precyzyjną nazwą **`Indeks zadowolenia mieszkańców`** (w bardzo ciasnych miejscach dopuszczalne `Indeks zadowolenia`).
  - W podpowiedzi `i` w górnym pasku doprecyzuj: *„Syntetyczny wskaźnik modelowy (0–100) łączący jakość życia, premię za zieleń, poziom czynszów oraz skalę braków mieszkaniowych.”*

---
CZĘŚĆ 2 — PEŁNOEKRANOWY EKRAN PRASOWY PO KLIKNIĘCIU „ZAKOŃCZ KADENCJĘ”

Całkowicie przebuduj wizualnie ekran końca kadencji (zastępując dotychczasowe małe okno `#turn-summary`) w pełnoekranową, immersyjną gazetę strategiczną — „**KURIER WARSZAWSKI**” (klimat prasy po turze w stylu *Hearts of Iron 4*, ale utrzymany w nowoczesnej, ciemnej estetyce gry, bez rażącej bieli i bez kopiowania 1:1).

### A. Estetyka i układ (pełny ekran, czytelny w Google Sites)
- Warstwa pełnoekranowa (`position: fixed; inset: 0; z-index: ...;`) z ciemnym, szlachetnym tłem i wewnętrznym, płynnym przewijaniem (przewijanie kółkiem na gazecie NIE MOŻE zoomować mapy pod spodem!).
- Centralna szpalta gazety (`max-width: 1080px; margin: 0 auto;`) w klimacie ciemnej edycji drukarskiej:
  - Głęboki grafit/ciepły antracyt tła szpalty (np. `#141923` / `#181d28`), bardzo czytelny kremowo-jasny tekst (`#f1ede4`), cienkie podwójne linie drukarskie (`border-top: 3px double rgba(...)`) i złoto-bursztynowe akcenty.
  - Nagłówki prasowe w klasycznym fontcie szeryfowym systemowym (`Georgia, 'Times New Roman', serif`) dla klimatu gazety, a treść artykułów i liczby w czytelnym sans-serif (`tabular-nums`).

### B. Obowiązkowa zawartość ekranu prasowego (wszystko na realnych danych z `prevState` → `currState`!)
1. **Winieta prasowa na samej górze:**
  - Nazwa pisma: **`KURIER WARSZAWSKI`** · podtytuł `WYDANIE SPECJALNE · PODSUMOWANIE KADENCJI`
  - Metadane w jednym wierszu między podwójnymi liniami: numer i lata zakończonej kadencji (np. `KADENCJA 1/5 (2026–2030)`), budżet wykorzystany vs niewykorzystany (`Wydano: X,X / 8,0 mld zł`), aktualny **`Indeks zadowolenia mieszkańców`** ze strzałką zmiany.
2. **Duży nagłówek główny (Headline) + 1–2 zdania wstępu (Lead):**
  - Generowane dynamicznie na podstawie tego, co faktycznie zdominowało turę (np. wyraźny spadek czynszów, alarmujący wzrost czynszów / kryzys mieszkaniowy, przełom komunikacyjny i skok jakości życia, wielka fala migracji wewnątrz miasta, względna stabilizacja rynku).
3. **3 wyraźne boksy bilansu kadencji (obok siebie w 3 kolumnach, na wąskich ekranach pod sobą):**
  - **Co się poprawiło** (zielony akcent): konkretne 2–3 wskaźniki/zjawiska na plus z liczbami (lub „Brak istotnych popraw w tej kadencji”).
  - **Co się pogorszyło** (ceglasto-czerwony akcent): konkretne 2–3 pogorszenia z liczbami (lub „Udało się uniknąć pogorszenia kluczowych wskaźników”).
  - **Największy skutek Twoich decyzji** (złoto-bursztynowy akcent): jedno konkretne, najważniejsze następstwo podjętych inwestycji (np. skala oddanych lub rozpoczętych budów, największy wzrost jakości w strefie po transporcie, premia za zieleń albo skutek niewydania budżetu).
4. **Układ szpaltowy — 5 zwięzłych artykułów prasowych (2 kolumny na desktopie, 1 na mniejszych ekranach):**
   Każdy artykuł ma krótki nagłówek dziennikarski, 2–3 konkretne zdania i realne liczby z symulacji:
- **Artykuł 1: Podaż mieszkań i opóźnienie inwestycji** — ile lokali właśnie weszło na rynek z poprzedniej kadencji, ile nowych budów rozpoczęto teraz (i kiedy trafią na rynek), albo ostrzeżenie, że brak nowych budów zemści się w kolejnej turze.
- **Artykuł 2: Czynsze i lokalne niedopasowanie** — jak zmienił się średni czynsz (`P_avg`), najdroższa i najtańsza strefa oraz relacja między brakiem mieszkań w mieście (`L_miasto`) a lokalnym niedopasowaniem (`L_lokalne`).
- **Artykuł 3: Migracje i substytucja między strefami** — które strefy przyciągnęły najwięcej chętnych, a z których odpłynęli mieszkańcy (na podstawie realnych przepływów migracyjnych z silnika).
- **Artykuł 4: Jakość życia, transport i zieleń** — zmiana średniej jakości życia (`Q_avg`), przyrost premii za zieleń (`G/10`) i ich przełożenie na Indeks zadowolenia mieszkańców.
- **Artykuł 5 (wyróżniona ramka felietonowa): Komentarz Ekonomisty Miasta** — krótka, trafna ocena sytuacji strategicznej w 2–3 zdaniach + konkretna wskazówka pod kolejną kadencję (w 5. kadencji: podsumowanie kierunku rozwoju Warszawy do 2050).
5. **Sekcja „Co to znaczy ekonomicznie?” (wyraźna ramka edukacyjna pod szpaltami):**
- 2–3 proste, zrozumiałe zdania tłumaczące kluczowy mechanizm ekonomiczny widoczny właśnie w tej kadencji (np. dlaczego ceny rosły mimo rozpoczętej budowy — opóźnienie podaży; albo dlaczego transport w tańszej strefie obniżył presję w centrum — substytucja).
  - Opcjonalnie 1–2 małe przyciski/linki do odpowiedniego hasła w Mikropedii (kliknięcie zamyka gazetę i otwiera dane hasło w Mikropedii, zachowując normalny stan po zakończonej turze).
6. **Przypięty dolny pasek akcji (zawsze widoczny na dole ekranu prasowego):**
   Dokładnie 2 czytelne przyciski:
- **`Przejdź do kolejnej kadencji`** (główny złoto-bursztynowy przycisk; jeśli to była finałowa Kadencja 5/5, tekst przycisku to **`Przejdź do Raportu Końcowego 2050`** i otwiera on dotychczasowy ekran końcowy 2050).
- **`Zobacz szczegółowe wykresy`** (przycisk wtórny — zamyka ekran prasowy i od razu otwiera panel „Wykresy i analiza” z już zaktualizowanymi danymi zakończonej kadencji).

Zastosuj wszystkie zmiany z Etapu D, sprawdź brak błędów w konsoli i zweryfikuj, że testy nadal zwracają 4× PASS.

### Prompt 9

STOP — w ostatniej edycji (dodanie „Kuriera Warszawskiego” i poprawek z Etapu D) powstał błąd składniowy HTML: w podglądzie zamiast interfejsu wyświetla się surowy kod CSS zaczynający się od komentarza sekcji 5B oraz selektorów `.chart-header-bar`, `.source-badge`, `.press-sheet`.

Wykonaj WYŁĄCZNIE minimalną naprawę struktury tagów HTML.

BEZWZGLĘDNE ZASADY HOTFIXA:
1. NIE przebudowuj aplikacji, NIE usuwaj nowych funkcji z Etapu D („Kurier Warszawski”, poprawki osi i etykiet) i NIE dotykaj modułów `DATA`, `ENGINE`, `TESTS` ani mapy SVG 2.5D.
2. NIE przepisuj całego pliku od zera, jeśli wystarczy poprawienie błędnie umieszczonego lub zduplikowanego znacznika.
3. Sprawdź w całym pliku wystąpienia WSZYSTKICH znaczników:
  - `<head>` i `</head>`
  - `<style>` i `</style>`
  - `<body>` i `</body>`
  - `<script>` i `</script>`
4. Zlokalizuj dokładne miejsce tuż przed komentarzem sekcji 5B / `.chart-header-bar`:
  - sprawdź, czy nad tym blokiem nie ma przedwczesnego lub zduplikowanego `</style>`,
  - sprawdź, czy blok CSS z Etapu D nie został wklejony już za `</style>` (lub za `</head>` / wewnątrz `<body>`),
  - sprawdź, czy na końcu tego bloku CSS znajduje się dokładnie jedno poprawne zamknięcie `</style>` bezpośrednio przed `</head>`.
5. Przenieś / napraw WYŁĄCZNIE uszkodzone zamknięcie lub położenie bloku CSS, tak aby cały CSS (łącznie z `.chart-header-bar`, `.source-badge`, `.press-sheet`) znajdował się wewnątrz jednego prawidłowego bloku `<style>...</style>` w `<head>`.

PRZED POPRAWKĄ (W 2–3 ZDANIACH):
Wskaż dokładnie, który znacznik był uszkodzony lub zdublowany i w którym miejscu pliku, a następnie zastosuj minimalną poprawkę w pliku HTML. Jeżeli nie jesteś w 100% pewien przyczyny, nie zgaduj — wklej podejrzane ~20 linii wokół `</style>` i `.chart-header-bar`.


### Prompt 10

Wracamy do dopracowania projektu po przywróceniu działającego Etapu C. Aby uniknąć uszkodzenia pliku w edytorze, wprowadzamy ostatnie poprawki w 3 małych krokach.

WYKONAJ WYŁĄCZNIE KROK D1 I ZATRZYMAJ SIĘ.

BEZWZGLĘDNE ZASADY OCHRONY PLIKU:
1. Wykonaj wyłącznie punktowe edycje istniejących tekstów i etykiet — NIE nadpisuj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`) i NIE używaj skrótów typu `// ... reszta kodu`.
2. Po edycji plik MUSI nadal zaczynać się od `<!DOCTYPE html>`, mieć dokładnie jedną parę `<style>...</style>` i kończyć się na `</html>`.
3. NIE modyfikuj modułów `DATA`, `ENGINE`, `TESTS`, `MAP_SCALES`, nazw pól obiektów w JS ani mapy SVG 2.5D. Testy muszą nadal zwracać 4× PASS.

ZAKRES KROKU D1 (TYLKO TEKSTY I ETYKIETY W `UI`):
1. **Spójna oś czasu bez „2025”:**
  - Sprawdź rzeczywisty rok startowy (`2026`) oraz lata końcowe kolejnych 5 kadencji zdefiniowane już w `DATA` / `ENGINE` / `history`.
  - Usuń WSZYSTKIE ręcznie wpisane wystąpienia roku `2025` z osi X wykresów, komunikatów stanu początkowego (`t === 0`), etykiet i opisów w Mikropedii — zastąp je rokiem startowym `2026` oraz dokładnymi latami kadencji zgodnymi z silnikiem gry.
2. **Precyzyjna nazwa „Indeks zadowolenia mieszkańców”:**
  - We wszystkich widocznych dla gracza napisach w UI (kafelek w `#kpi-bar`, zakładka i nagłówek wykresu, dotychczasowe podsumowanie tury, raport końcowy, opisy w Mikropedii) zastąp ogólne „Zadowolenie” / „Zadowolenie mieszkańców” nazwą **`Indeks zadowolenia mieszkańców`** (w bardzo wąskich zakładkach lub kolumnach dopuszczalne `Indeks zadowolenia`).
  - W podpowiedzi `i` w górnym pasku doprecyzuj: *„Syntetyczny wskaźnik modelowy (0–100) łączący jakość życia, premię za zieleń, poziom czynszów oraz skalę braków mieszkaniowych.”*

Zastosuj wyłącznie Krok D1, potwierdź w 2 zdaniach, że plik zaczyna się od `<!DOCTYPE html>` oraz testy zwracają 4× PASS, i ZATRZYMAJ SIĘ.

### Prompt 11

Krok D1 działa poprawnie. Przechodzimy teraz do KROKU D2. WYKONAJ WYŁĄCZNIE KROK D2 I ZATRZYMAJ SIĘ.

BEZWZGLĘDNE ZASADY OCHRONY PLIKU:
1. Wykonaj wyłącznie punktowe edycje — NIE nadpisuj początku dokumentu (`<!DOCTYPE html>`, `<head>`) i NIE skracaj istniejącego kodu.
2. Nowe klasy CSS dopisz WYŁĄCZNIE wewnątrz istniejącego bloku stylów, bezpośrednio NAD jedynym znacznikiem zamykającym `</style>`. Nie dodawaj drugiego `</style>`.
3. NIE modyfikuj modułów `DATA`, `ENGINE`, `TESTS`, mapy SVG 2.5D ani górnego paska i panelu strefy. Testy muszą nadal zwracać 4× PASS.

ZAKRES KROKU D2 (WYKRESY I MIKROPEDIA):
1. **Uczciwa oś Y od zera na wykresie słupkowym „Popyt i podaż” (`#chart-ds-slot`):**
  - Ustaw dolną granicę osi Y na sztywno na **`0`** (`yMin = 0`), zarówno dla `Cała Warszawa`, jak i dla pojedynczych stref `S1`–`S6`.
  - Ustaw górną granicę `yMax` z zapasem ok. 18% nad maksymalną wartością (`maxVal * 1.18`, zaokrągloną do ładnej liczby podziałki), aby etykiety nad słupkami nie ucinały się przy górnej krawędzi SVG.
  - Nad każdą parą słupków wyświetl wyraźny, czytelny podpis realnej luki: np. `−20,0 tys.` (ciepły kolor ostrzegawczy przy deficycie) lub `+3,0 tys.` (chłodny turkus/zieleń przy nadwyżce wolnych mieszkań), aby różnica była od razu widoczna mimo pełnej skali od zera.
2. **Wyraźne plakietki źródła danych (`DANE Z TWOJEJ SYMULACJI` vs `SCHEMAT TEORETYCZNY`):**
  - Tuż przed `</style>` dodaj lekkie, kompaktowe klasy CSS dla plakietek: `.source-badge`, `.source-badge.sim` (chłodny turkus/zieleń) oraz `.source-badge.theory` (ciepły bursztyn/fiolet).
  - Wyświetl plakietkę **`● DANE Z TWOJEJ SYMULACJI`** w nagłówku każdego z 3 wykresów w panelu „Wykresy i analiza” oraz nad boksami „Teraz w Twojej grze” w Mikropedii.
  - Wyświetl plakietkę **`▲ SCHEMAT TEORETYCZNY (POGLĄDOWY)`** nad każdym rysunkiem poglądowym w Mikropedii (krzywe D/S, oś czasu budowy, schemat substytucji) wraz z jednozdaniowym podpisem wyjaśniającym, że jest to ilustracja teorii ekonomii, a nie wykres wygenerowany z obliczeń symulacji.

Zastosuj wyłącznie Krok D2, zweryfikuj strukturę `<!DOCTYPE html> ... </style> ... </html>` oraz 4× PASS i ZATRZYMAJ SIĘ.

### Prompt 12

Krok D2 działa bezbłędnie. Przechodzimy do ostatniego KROKU D3: przebudowy dotychczasowego małego podsumowania tury (`#turn-summary`) na pełnoekranowy ekran prasowy „Kurier Warszawski”.

BEZWZGLĘDNE ZASADY OCHRONY PLIKU (BARDZO WAŻNE):
1. Wykonaj wyłącznie celowane zmiany w 3 miejscach:
  - kompaktowy CSS gazety wstaw WYŁĄCZNIE bezpośrednio NAD istniejącym, jedynym znacznikiem `</style>`,
  - kontener HTML gazety wstaw/zastąp w miejscu dotychczasowego `#turn-summary` wewnątrz `<body>`,
  - funkcję renderującą podsumowanie tury podmień wyłącznie w module `UI`.
2. NIE nadpisuj góry pliku (`<!DOCTYPE html>`, `<head>`), NIE usuwaj żadnych dotychczasowych stylów ani funkcji i NIE używaj skrótów typu `// ... bez zmian`.
3. NIE modyfikuj modułów `DATA`, `ENGINE`, `TESTS`, mapy SVG 2.5D, wykresów ani Mikropedii. NIE zmieniaj momentu, w którym `ENGINE` przelicza turę — gazeta wyłącznie odczytuje realne dane porównawcze z dwóch ostatnich wpisów w `history` (`prev` → `curr`) oraz istniejących pól stanu gry (sprawdź ich dokładne nazwy w kodzie przed użyciem!). Testy muszą nadal zwracać 4× PASS.
4. Pełna zgodność z Google Sites: jeden plik HTML, zero zewnętrznych fontów/bibliotek, zero `alert()`/`confirm()`, pełna czytelność już od `960×600`.

ZAKRES KROKU D3 (PEŁNOEKRANOWY „KURIER WARSZAWSKI”):

1. **Układ pełnoekranowy odporny na iframe Google Sites:**
  - Zamiast `position: fixed` na samej stopce zastosuj kontener pełnoekranowy `.press-overlay` z `position: fixed; inset: 0; z-index: 950; display: flex; flex-direction: column;` i ciemnym tłem.
  - Środek `.press-scroll` ma `flex: 1; overflow-y: auto; padding: 20px 16px;` (dodaj zatrzymanie propagacji zdarzenia `wheel`, aby przewijanie gazety NIE zoomowało mapy pod spodem).
  - Dolny pasek akcji `.press-footer` jest normalnym elementem na dole flexa (`flex-shrink: 0`) — dzięki temu zawsze jest widoczny i nigdy nie zasłania tekstu.
  - Centralna szpalta gazety `.press-sheet` (`max-width: 1040px; margin: 0 auto;`): klimat ciemnej wieczornej prasy strategicznej (inspirowanej gazetą po turze w HOI4, ale spójnej z ciemnym UI gry) — tło `#141923`, kremowy tekst `#f1ede4`, podwójne linie drukarskie (`3px double rgba(241,237,228,0.22)`), szeryfowe nagłówki (`Georgia, 'Times New Roman', serif`), akcenty złoto-bursztynowe i liczby z `tabular-nums`.

2. **Zawartość wydania (wyliczana WYŁĄCZNIE z realnych danych zakończonej kadencji `prev` → `curr`):**
- **Winieta prasowa:** `KURIER WARSZAWSKI` · `WYDANIE SPECJALNE · PODSUMOWANIE KADENCJI` + pasek metadanych między podwójnymi liniami: numer i lata zakończonej kadencji (zgodne z silnikiem), wydany budżet vs limit kadencji oraz aktualny **`Indeks zadowolenia mieszkańców`** z realną deltą (`+X,X` / `−X,X`).
  - **Główny nagłówek (Headline) + krótki wstęp (Lead, 1–2 zdania):** dobierany dynamicznie na podstawie dominującego zjawiska zakończonej tury (np. spadek czynszów, narastający kryzys/wzrost czynszów, wyraźny skok jakości życia po transporcie, duża fala migracji między strefami lub stabilizacja rynku).
  - **3 boksy bilansu (3 kolumny obok siebie, poniżej `900px` w 1 kolumnie):**
    1. *Co się poprawiło* (zielony akcent — 2–3 realne poprawy z liczbami),
    2. *Co się pogorszyło* (ceglasto-czerwony akcent — 2–3 realne pogorszenia z liczbami),
    3. *Największy skutek Twoich decyzji* (złoto-bursztynowy akcent — jedno konkretne następstwo inwestycji gracza w tej turze albo skutek niewydania budżetu).
  - **5 krótkich artykułów w układzie 2 kolumn (1 kolumna na węższych ekranach), każdy po 2–3 konkretne zdania z liczbami:**
    1. *Podaż mieszkań i opóźnienie inwestycji* — ile lokali weszło właśnie na rynek, ile rozpoczęto teraz i kiedy powiększą podaż (lub ostrzeżenie o braku nowych budów),
    2. *Czynsze i lokalne niedopasowanie* — zmiana `P_avg`, najdroższa vs najtańsza strefa oraz relacja `L_miasto` do `L_lokalne`,
    3. *Migracje i substytucja między strefami* — realne przepływy chętnych między strefami (kto zyskał, a kto stracił popyt),
    4. *Jakość życia, transport i zieleń* — zmiana `Q_avg`, poziom premii za zieleń (`G/10`) i wpływ na Indeks zadowolenia mieszkańców,
    5. *Komentarz Ekonomisty Miasta* — wyróżniona ramka felietonowa z krótką diagnozą strategiczną i wskazówką na kolejną kadencję (w 5. kadencji: podsumowanie kierunku rozwoju Warszawy).
  - **Ramka „Co to znaczy ekonomicznie?” (pod artykułami):** 2–3 proste zdania tłumaczące główny mechanizm mikroekonomiczny widoczny w tej turze + 1–2 małe przyciski do powiązanego hasła w Mikropedii (kliknięcie zamyka gazetę i wywołuje `openMikropedia(...)` bez ponownego przeliczania tury).

3. **Dolny pasek akcji (`.press-footer`) — dokładnie 2 przyciski:**
- **`Przejdź do kolejnej kadencji`** (główny przycisk złoto-bursztynowy — zamyka gazetę i wraca do mapy gotowej do kolejnej tury; po finałowej 5. kadencji etykieta brzmi **`Przejdź do Raportu Końcowego 2050`** i otwiera dotychczasowy ekran końcowy),
  - **`Zobacz szczegółowe wykresy`** (przycisk wtórny — zamyka gazetę i od razu otwiera `#panel-charts` z już zaktualizowanymi danymi zakończonej kadencji).
  - Dodatkowo zostaw w UI dyskretny przycisk `Ostatnie wydanie prasy` (aktywny po rozegraniu min. 1 kadencji), aby gracz mógł ponownie otworzyć ostatni numer „Kuriera Warszawskiego” po zamknięciu wykresów lub Mikropedii.

Zastosuj Krok D3, sprawdź, że plik zaczyna się od `<!DOCTYPE html>`, ma dokładnie jeden blok `<style>...</style>` i wszystkie testy nadal zwracają 4× PASS.

### Prompt 13

Rozpoczynamy wdrożenie systemu wydarzeń decyzyjnych między kadencjami. Realizujemy to bezpiecznie w dwóch krokach (E1 i E2), wdrażając na razie WYŁĄCZNIE Wydarzenie #1 (początek 2. kadencji).

TERAZ WYKONAJ WYŁĄCZNIE KROK E1 (LOGIKA + INTEGRACJA BUDŻETU I PODAŻY + PEŁNE TESTY) I ZATRZYMAJ SIĘ. NIE BUDUJ JESZCZE OKNA MODALNEGO ANI ARTYKUŁU W KURIERZE (TO ZROBIMY W E2).

BEZWZGLĘDNE ZASADY OCHRONY PLIKU I SILNIKA:
1. NIE nadpisuj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`) i NIE używaj skrótów typu `// ... reszta kodu`. Plik po edycji MUSI zaczynać się od `<!DOCTYPE html>`, mieć dokładnie jeden blok `<style>...</style>` i kończyć się na `</html>`.
2. NIE modyfikuj wzorów matematycznych w `ENGINE`, kalibracji w `DATA`, modułu `MAP_SCALES`, mapy SVG 2.5D ani dotychczasowych 4 testów w `TESTS`. Dotychczasowe testy MUSZĄ nadal zwracać 4/4 PASS bez żadnych zmian.
3. NIE dodawaj żadnych nowych mechanik spoza Wydarzenia #1.

---
NAJPIERW KRÓTKA DIAGNOZA (3 PUNKTY PRZED EDYCJĄ):
1. Wskaż dokładne ID stref z `DATA`: strefę docelową (poprzemysłową/przejściową), jedną strefę sąsiednią (korki w Opcji 1) oraz dwie strefy centralne/sąsiednie (relokacja popytu w Opcji 2).
2. Opisz w 2 zdaniach, jak w obecnym kodzie `ENGINE` przechodzi `B_tok` -> `S` między kadencjami oraz jak dokładnie zapewnisz, że mieszkania z Wydarzenia #1 (wybranego na początku Kadencji 2) NIE zwiększą `S` w Kadencji 2, wejdą do `S` dopiero w Kadencji 3 i NIE zostaną doliczone drugi raz w Kadencji 4.
3. Wskaż dokładne miejsca w kodzie (walidacja `ENGINE` oraz logika blokowania przycisków w `UI`), które sprawdzają limit budżetu kadencji, i potwierdź, jak podepniesz korektę budżetu z wydarzenia (`budgetDelta`, domyślnie `0`), nie łamiąc wstecznej kompatybilności.

---
ZAKRES KODU W KROKU E1:

### 1. NOWE POLA STANU GRY (ZEROWANE PRZY RESTARCIE)
Dodaj do stanu aplikacji/rozgrywki (i wyzeruj w funkcji restartu):
- `pendingEvent: null` (ID wydarzenia oczekującego na decyzję gracza),
- `resolvedEvents: {}` (mapa rozstrzygniętych wydarzeń, np. `{ ev_term2_brownfield: { optionId, triggerTerm: 2, zoneId, appliedEffects } }`),
- `termBudgetDeltas: {}` (mapa korekt budżetu per kadencja, np. `{ 2: +0.8 }` lub `{ 2: -0.8 }`),
- `deferredEventSupply: []` (kolejka opóźnionej podaży z wydarzeń, np. `{ id, zoneId, amount, deliverAfterTurn: 2, applied: false }`, przenoszona jednorazowo do `B_tok` po rozliczeniu Kadencji 2, dzięki czemu naturalny mechanizm `ENGINE` dostarczy te mieszkania do `S` dopiero w Kadencji 3 i wyzeruje `B_tok` przed Kadencją 4).

### 2. REALNA INTEGRACJA BUDŻETU Z SYSTEMEM INWESTYCJI
- W `ENGINE.validateActions(termIndex, actions, budgetDelta = 0)` oraz `ENGINE.stepTurn(prevState, actions, budgetDelta = 0)` dodaj opcjonalny parametr `budgetDelta = 0` (domyślnie `0`, więc wszystkie dotychczasowe wywołania i `4/4 PASS` działają w 100% bez zmian):
  - Efektywny limit kadencji to `Math.max(0, term.budget + budgetDelta)`.
  - Zarówno `validateActions`, `stepTurn`, jak i funkcja licząca pozostały budżet i stan `disabled` przycisków inwestycji w `UI` MUSZĄ korzystać z tego samego efektywnego budżetu kadencji (`term.budget + (termBudgetDeltas[termIndex] || 0)`).

### 3. MODUŁ `EVENTS` — WYDARZENIE #1 (`ev_term2_brownfield`, POCZĄTEK KADENCJI 2)
- Metadane: `id: 'ev_term2_brownfield'`, `triggerTerm: 2` (aktywne, gdy bieżący stan ma `turn === 1`, czyli przed rozegraniem Kadencji 2), tytuł: *„Przyszłość wielkiego kwartału poprzemysłowego”*.
- **Opcja 1 (`dev_sale` — Sprzedaż deweloperom / gęsta zabudowa):**
  - `budgetDelta: +0.8` mld zł dla Kadencji 2 (efektywny budżet K2 = `8.8` mld),
  - `+4.0 tys.` mieszkań do kolejki podaży (wejście do `S` wyłącznie w **Kadencji 3**),
  - `−8 pkt` `Q` w docelowej strefie oraz `−3 pkt` `Q` w strefie sąsiedniej (clamp `0..100`).
- **Opcja 2 (`city_park` — Wielki Park Miejski):**
  - `+2 pkt` globalnej premii za zieleń `G` (clamp `0..10`),
  - `+5 pkt` `Q` w docelowej strefie (clamp `0..100`),
  - `budgetDelta: -0.8` mld zł dla Kadencji 2 (efektywny budżet K2 = `7.2` mld),
  - **Relokacja popytu o sumie zerowej (`ΔsumD === 0`):** `+2.0 tys.` do `D` docelowej strefy oraz po `−1.0 tys.` od `D` dwóch wskazanych stref centralnych/sąsiednich (bez zmiany całkowitej liczby gospodarstw w mieście).
- **Opcja 3 (`mixed_ppp` — Dzielnica mieszana PPP):**
  - `+2.5 tys.` mieszkań do kolejki podaży (wejście do `S` wyłącznie w **Kadencji 3**),
  - `+1 pkt` `G` (clamp `0..10`),
  - `+2 pkt` `Q` w docelowej strefie (clamp `0..100`),
  - `budgetDelta: -0.5` mld zł dla Kadencji 2 (efektywny budżet K2 = `7.5` mld).
- *(Uwaga techniczna przy modyfikacji `Q`, `G`, `D` na bieżącym stanie `state1`: pamiętaj o spójnym przeliczeniu wskaźników bieżącego stanu albo bez mutowania wpisów wcześniejszych kadencji w `history`, tak aby wykresy i `prevState` dla K2 były spójne).*

### 4. TWARDA WALIDACJA W `EVENTS.applyChoice(gameState, eventId, optionId)`
Funkcja MUSI sprawdzić wszystkie poniższe warunki PRZED jakąkolwiek zmianą stanu — jeśli którykolwiek zawiedzie, NIE wolno jej zmodyfikować ani jednego pola i zwraca `{ applied: false, reason: '...' }`:
1. Wydarzenie o `eventId` istnieje w `EVENTS`.
2. Wydarzenie faktycznie oczekuje na decyzję (`gameState.pendingEvent === eventId`).
3. Wydarzenie nie było jeszcze rozstrzygnięte (`!gameState.resolvedEvents[eventId]`).
4. Gra znajduje się dokładnie we właściwej kadencji (`currentTurn === event.triggerTerm - 1`, czyli `turn === 1` przed rozegraniem Kadencji 2).
5. Wybrana opcja `optionId` istnieje wśród 3 opcji tego wydarzenia.

Po przejściu walidacji funkcja aplikuje skutki, zapisuje wpis w `resolvedEvents[eventId]`, ustawia `pendingEvent = null` i zwraca `{ applied: true, reason: null }`.

### 5. ROZBUDOWANA PACZKA TESTÓW `EVENT_TESTS` (URUCHAMIANA NA SKLONOWANYM STANIE)
Napisz niezależne, deterministyczne testy sprawdzające wszystkie wymagania bezpieczeństwa:
1. **Test 1 — Twarde strażniki `applyChoice` (odporność na błędne wywołania):**
  - Sprawdź 4 nieprawidłowe wywołania: (a) gdy `pendingEvent === null`, (b) w złej kadencji (np. `turn === 0` lub `turn === 2`), (c) z nieistniejącym `optionId`, (d) powtórne wywołanie już rozstrzygniętego wydarzenia.
  - Dla każdego potwierdź `applied === false` oraz brak jakiejkolwiek zmiany stanu (porównanie snapshotu JSON przed i po).
2. **Test 2 — Porównanie A/B podaży i brak podwójnego doliczania (Opcja 1 i Opcja 3):**
  - Przeprowadź dwa identyczne przebiegi przez Kadencje 1–4 (z dokładnie takimi samymi decyzjami inwestycyjnymi w obu przebiegach):
    - Przebieg A: bez wydarzenia,
    - Przebieg B: z Opcją 1 (`+4.0 tys.`) zastosowaną na początku K2 (oraz analogiczny przebieg C dla Opcji 3 `+2.5 tys.`).
  - Zwróć i sprawdź dokładne różnice podaży `ΔS = S_event - S_base` w docelowej strefie oraz w całej Warszawie:
    - Po K2: `ΔS === 0.0` (nie weszło za wcześnie!),
    - Po K3: `ΔS === +4.0` dla Opcji 1 (oraz `+2.5` dla Opcji 3),
    - Po K4: `ΔS === +4.0` dla Opcji 1 (oraz `+2.5` dla Opcji 3 — NIE `+8.0` / `+5.0`, czyli brak podwójnego doliczenia!).
3. **Test 3 — Realna egzekucja zmienionego budżetu przez system inwestycji:**
  - Po Opcji 1 (`+0.8 mld`, limit K2 = `8.8 mld`): akcja kosztująca `8.5 mld` (np. 3× mieszkania `6.0` + 1× transport `2.5`) MUSI przejść `validateActions` i `stepTurn` (a bez wydarzenia przy `8.0 mld` musi zostać odrzucona!). Akcja za `9.0 mld` musi zostać odrzucona.
  - Po Opcji 2 (`-0.8 mld`, limit K2 = `7.2 mld`): akcja kosztująca `7.5 mld` (np. 2× mieszkania `4.0` + 1× transport `2.5` + 1× zieleń `1.0`) MUSI zostać odrzucona przez `validateActions` i `stepTurn` (a bez wydarzenia przy `8.0 mld` przechodzi!), natomiast akcja za `7.0 mld` musi przejść.
  - Po Opcji 3 (`-0.5 mld`, limit K2 = `7.5 mld`): akcja za `7.5 mld` przechodzi, a za `8.0 mld` zostaje odrzucona.
4. **Test 4 — Bilans ludności (`ΔsumD === 0`) i limity `Q`/`G`:**
  - Dla Opcji 2 sprawdź `Math.abs(sumD_after - sumD_before) < 1e-9` oraz dokładne przesunięcia `+2.0 / -1.0 / -1.0`.
  - Sprawdź poprawne przycinanie `Q` (`0..100`) i `G` (`0..10`).
5. **Test 5 — Czysty restart:**
  - Po zastosowaniu wydarzenia wywołaj funkcję restartu i sprawdź, że `pendingEvent === null`, `resolvedEvents` jest puste, `termBudgetDeltas` jest puste i `deferredEventSupply` jest puste.

---
WYMAGANE WYJŚCIE PO KROKU E1:
1. Zaktualizuj raport diagnostyczny w oknie testów (obok `Testy: 4/4 PASS` pokaż `Wydarzenia: 5/5 PASS` oraz szczegółową tabelę/listę wyników każdego z 5 testów wraz z liczbami z porównania A/B).
2. W swojej odpowiedzi na czacie wypisz **dokładne wyniki wszystkich testów** (4/4 silnik + 5/5 wydarzenia, w tym dokładne wartości `ΔS` po K2, K3, K4 oraz wyniki testów budżetowych `8.5 / 7.5 / 8.0 mld`).
3. Potwierdź, że plik zaczyna się od `<!DOCTYPE html>` i ma jeden blok `<style>...</style>`, a następnie **ZATRZYMAJ SIĘ** i poczekaj na moje zielone światło przed Krokiem E2.

### Prompt 14


Wyniki Kroku E1 są w pełni zatwierdzone (4/4 PASS silnik + 5/5 PASS system wydarzeń, poprawny timing K3 i realna egzekucja budżetu). Przechodzimy do KROKU E2: interfejsu okna decyzyjnego Wydarzenia #1 oraz artykułu „Echa decyzji Ratusza” w Kurierze Warszawskim.

BEZWZGLĘDNE ZASADY OCHRONY PLIKU I SILNIKA:
1. Wykonaj wyłącznie celowane edycje w 3 miejscach:
  - kompaktowy CSS okna decyzyjnego i ramki prasowej wstaw WYŁĄCZNIE bezpośrednio NAD jedynym znacznikiem `</style>`,
  - kontener HTML okna decyzyjnego (`#event-modal`) dodaj wewnątrz `<body>`,
  - obsługę wyświetlania okna, odświeżania HUD/panelu strefy i artykułu w Kurierze dodaj wyłącznie w module `UI`.
2. NIE nadpisuj początku pliku (`<!DOCTYPE html>`, `<head>`), NIE usuwaj istniejących stylów i NIE używaj skrótów typu `// ... reszta kodu`. Plik musi zaczynać się od `<!DOCTYPE html>`, mieć jeden blok `<style>...</style>` i kończyć się na `</html>`.
3. NIE modyfikuj modułów `DATA`, `ENGINE`, `EVENTS` (poza ewentualnym dodaniem czystych tekstów/opisów do obiektu wydarzenia, bez ruszania logiki `applyChoice`), `TESTS`, `EVENT_TESTS` ani geometrii mapy SVG 2.5D. Oba zestawy testów MUSZĄ nadal zwracać `4/4 PASS` oraz `5/5 PASS`.
4. Pełna zgodność z Google Sites (brak `alert()`/`confirm()`, brak zewnętrznych bibliotek, poprawne przewijanie na `960×600`, zablokowane zdarzenie `wheel` na modalu, żeby przewijanie okna nie zoomowało mapy pod spodem).

---
ZAKRES KROKU E2:

### 1. BEZPIECZNY PRZEPŁYW WYZWALANIA (PO KADENCJI 1)
- Przy zakończeniu Kadencji 1 (przejście na stan `turn === 1`, przed rozpoczęciem rozgrywki Kadencji 2) ustaw `pendingEvent = 'ev_term2_brownfield'` dokładnie raz — wyłącznie gdy `!resolvedEvents['ev_term2_brownfield']`.
- Najpierw normalnie otwiera się pełnoekranowy „Kurier Warszawski” za Kadencję 1 (bez zmian).
- **Ścieżka A:** gracz klika w Kurierze **`Przejdź do kolejnej kadencji`** → Kurier się zamyka i od razu otwiera się `#event-modal`.
- **Ścieżka B:** gracz klika w Kurierze **`Zobacz szczegółowe wykresy`** → otwierają się wykresy; dopiero w momencie ich zamknięcia (gdy `pendingEvent` wciąż nie jest `null`) automatycznie otwiera się `#event-modal`.
- Dopóki `pendingEvent !== null`, przycisk **`Zakończ kadencję`** pozostaje zablokowany (ochrona przed pominięciem decyzji).
- Po kliknięciu **`Zatwierdź decyzję`** wywołaj `EVENTS.applyChoice(...)` i tylko gdy zwróci `{ applied: true }`:
  1. zamknij `#event-modal`,
  2. natychmiast odśwież cały HUD (z nowym efektywnym budżetem K2 `8,8` / `7,2` / `7,5 mld zł`, stanem `disabled` przycisków inwestycji, globalną zielenią `G`), mapę SVG oraz panel wybranej strefy,
  3. odblokuj **`Zakończ kadencję`**.
- Ponowne otwarcie „Ostatniego wydania prasy” lub wykresów po rozstrzygnięciu decyzji NIGDY nie otwiera ponownie `#event-modal`.
- Wywołanie `UI.resetGame()` zawsze zamyka `#event-modal` (jeśli był otwarty) i resetuje zaznaczoną kartę, tak aby w nowej rozgrywce wydarzenie wyzwoliło się czysto po Kadencji 1.

### 2. OKNO DECYZYJNE `#event-modal`
- Stylistyka spójna z ciemnym, kartograficzno-prasowym klimatem gry (ciemny grafit, kremowy tekst, złoto-bursztynowe akcenty, szeryfowy nagłówek, wygodne przewijanie na ekranie `960×600`, izolacja `wheel`).
- Nagłówek:
  - etykieta **`DECYZJA STRATEGICZNA · KADENCJA 2`**,
  - tytuł: *„Przyszłość wielkiego kwartału poprzemysłowego”*,
  - 2–3 zdania fabularnego wprowadzenia z dynamicznie wstawioną nazwą strefy docelowej (`S5`) pobraną z `DATA`,
  - dyskretna plakietka zjawisk: *Koszt alternatywny · Opóźnienie podaży · Efekty zewnętrzne*.
- **3 karty wyboru** (3 kolumny na szerokim ekranie, 1 kolumna na węższym):
  - Na wierzchu karty: tytuł opcji, 2 zdania zrozumiałego opisu i krótka linia kierunku (np. *Zastrzyk gotówki i podaży · Spadek jakości i korki* — bez ściany liczb).
  - Na dole każdej karty rozwijak **`Szczegóły ekonomiczne`** (`<details>` z `stopPropagation()`, żeby rozwijanie nie przeszkadzało w zaznaczaniu karty) pokazujący dokładne wartości z konfiguracji wydarzenia (z realnymi nazwami stref z `DATA` dla `S5`, strefy sąsiedniej oraz `S1`/`S3`):
    - **Opcja 1 (`dev_sale`):** `+0,8 mld zł` budżetu K2 · `+4,0 tys.` mieszkań (wejdą w Kadencji 3) · `−8 pkt Q` w strefie docelowej · `−3 pkt Q` w strefie sąsiedniej + 1 zdanie o efekcie zewnętrznym.
    - **Opcja 2 (`city_park`):** `−0,8 mld zł` z budżetu K2 · `+2 pkt G` (całe miasto) · `+5 pkt Q` w strefie docelowej · relokacja popytu `+2,0 tys. D` do strefy docelowej oraz po `−1,0 tys. D` z dwóch wskazanych stref *(bilans ludności Warszawy: bez zmian)* + 1 zdanie o zielonej gentryfikacji.
    - **Opcja 3 (`mixed_ppp`):** `−0,5 mld zł` z budżetu K2 · `+2,5 tys.` mieszkań (wejdą w Kadencji 3) · `+1 pkt G` · `+2 pkt Q` w strefie docelowej + 1 zdanie o kompromisie PPP.
- Dolny pasek akcji: przycisk **`Zatwierdź decyzję`** (nieaktywny dopóki gracz nie kliknie jednej z 3 kart; kliknięta karta ma wyraźne złoto-bursztynowe obramowanie). Brak przycisku „Anuluj/Zamknij” bez wyboru.

### 3. WIDOCZNOŚĆ OPÓŹNIONEJ PODAŻY W PANELU STREFY (KADENCJA 2)
- Gdy w Kadencji 2 gracz kliknie docelową strefę (`S5`), a w `deferredEventSupply` znajduje się oczekująca podaż dla tej strefy (`+4,0 tys.` lub `+2,5 tys.`), pokaż w panelu strefy czytelną wzmiankę obok informacji o inwestycjach/podaży (np. *„Z decyzji Ratusza: +4,0 tys. lokali w budowie — wejdą na rynek w Kadencji 3”*). Po wejściu tych mieszkań w Kadencji 3 dopisek znika, żeby nie wprowadzać w błąd.

### 4. ARTYKUŁ „ECHA DECYZJI RATUSZA” W KURIERZE WARSZAWSKIM (PO KADENCJI 2)
- Renderuj ten artykuł WYŁĄCZNIE w wydaniu Kuriera Warszawskiego podsumowującym **Kadencję 2** (`turn === 2`), jeśli `resolvedEvents['ev_term2_brownfield']` istnieje. (Nie powtarzaj go w wydaniach za Kadencję 3, 4 ani 5).
- Wyświetl go jako estetycznie wyróżnioną ramkę redakcyjną z nadtytułem **`ECHA DECYZJI RATUSZA`**, dopasowaną do wybranej opcji i zasilaną prawdziwymi danymi z podsumowania Kadencji 2 (nazwa strefy `S5` i sąsiedniej z `DATA`, aktualny czynsz i jakość `Q` w `S5`, globalna zieleń `G`, liczba mieszkań w drodze na Kadencję 3):
  - **`dev_sale`:** ton o kompromisie budżetowo-mieszkaniowym — dodatkowy zastrzyk do kasy miasta pozwolił na szersze inwestycje, a `4,0 tys.` nowych mieszkań wejdzie na rynek w Kadencji 3, jednak mieszkańcy strefy docelowej i sąsiedniej narzekają na gęstą zabudowę, korki i spadek jakości życia (`Q`).
  - **`city_park`:** ton o wielkim sukcesie wizerunkowym z ukrytym kosztem — park podbił nastroje i ogólnomiejską zieleń (`G`), lecz uszczuplił budżet K2 i przyciągnął `2,0 tys.` chętnych z innych dzielnic Warszawy, podnosząc presję czynszową wokół parku.
  - **`mixed_ppp`:** ton o wyważonym kompromisie — urbaniści chwalą połączenie zieleni, poprawy `Q` i `2,5 tys.` mieszkań w drodze na Kadencję 3, podczas gdy krytycy wytykają koszt uzbrojenia terenu i mniejszą skalę reakcji na głód mieszkaniowy.

---
WYMAGANE POTWIERDZENIE PO KROKU E2:
1. Potwierdź, że `TESTS.runStrategyAudit` zwraca `4/4 PASS` oraz `EVENT_TESTS.runAll` zwraca `5/5 PASS`.
2. Potwierdź zachowanie struktury pliku (`<!DOCTYPE html>`, jeden blok `<style>...</style>`, koniec `</html>`).
3. Wypisz krótko, jakie dokładnie nazwy stref z `DATA` wyświetlają się w oknie Wydarzenia #1 i w artykule Kuriera.


### Prompt 15

Rozbudowujemy system wydarzeń decyzyjnych o pozostałe trzy kadencje (Kadencja 3, Kadencja 4 i Kadencja 5). Wdrażamy to w dwóch małych krokach (E3 i E4), z zachowaniem prostego, przystępnego języka dla gracza bez wiedzy ekonomicznej.

TERAZ WYKONAJ WYŁĄCZNIE KROK E3 (DANE I LOGIKA WYDARZEŃ #2–#4 + TESTY) I ZATRZYMAJ SIĘ. NIE ZMIENIAJ JESZCZE OKNA MODALNEGO ANI ARTYKUŁÓW W KURIERZE (TO ZROBIMY W E4).

BEZWZGLĘDNE ZASADY OCHRONY PLIKU I SILNIKA:
1. NIE nadpisuj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`) i NIE używaj skrótów typu `// ... reszta kodu`. Plik musi zaczynać się od `<!DOCTYPE html>`, mieć dokładnie jeden blok `<style>...</style>` i kończyć się na `</html>`.
2. NIE modyfikuj wzorów matematycznych w `ENGINE`, danych w `DATA`, modułu `MAP_SCALES`, mapy SVG 2.5D ani dotychczasowych 4 testów w `TESTS` (`4/4 PASS` musi pozostać nienaruszone).
3. Wykorzystaj wyłącznie istniejące, już przetestowane mechanizmy z Wydarzenia #1 (`termBudgetDeltas`, `deferredEventSupply`, modyfikację `Q` i `G` z `clamp`). Żadnych nowych mechanik.

---
ZAKRES KODU W KROKU E3:

### 1. DOPISANIE 3 WYDARZEŃ DO MODUŁU `EVENTS` (OBOK `ev_term2_brownfield`)

- **Wydarzenie #2 (`ev_term3_sct`, początek Kadencji 3 — aktywne przy `turn === 2`):**
  - Tytuł: *„Strefa Czystego Transportu w Centrum”*
  - Strefa docelowa: `S1` (Centrum Biznesowe)
  - **Opcja 1 (`sct_full` — *Pełna strefa + nowe tramwaje*):** `budgetDelta: -0.8` mld zł (dla K3), `+6 pkt Q` w `S1`, `+1 pkt G` (całe miasto, clamp max 10).
  - **Opcja 2 (`sct_mild` — *Łagodne zasady tylko dla najstarszych aut*):** `budgetDelta: -0.3` mld zł (dla K3), `+3 pkt Q` w `S1`.
  - **Opcja 3 (`sct_cancel` — *Rezygnacja ze strefy i płatne parkingi*):** `budgetDelta: +0.7` mld zł (dla K3), `−5 pkt Q` w `S1` (clamp min 0).

- **Wydarzenie #3 (`ev_term4_short_rent`, początek Kadencji 4 — aktywne przy `turn === 3`):**
  - Tytuł: *„Wysyp mieszkań na wynajem dla turystów”*
  - Strefa docelowa: `S2` (Śródmieście / sąsiedztwo centrum — użyj dokładnego ID `S2` z `DATA`)
  - **Opcja 1 (`rent_cap` — *Surowy limit wynajmu turystycznego*):** `budgetDelta: -0.8` mld zł (dla K4), `+3.0 tys.` mieszkań do kolejki `deferredEventSupply` dla `S2` (`deliverAfterTurn: 4`, czyli wejdą do podaży `S` dokładnie w **Kadencji 5** przed finałem 2050), `+2 pkt Q` w `S2`.
  - **Opcja 2 (`rent_tax` — *Podatek turystyczny bez zakazów*):** `budgetDelta: +0.8` mld zł (dla K4), `−5 pkt Q` w `S2`.
  - **Opcja 3 (`rent_soft` — *Umiarkowane zasady dla właścicieli*):** `budgetDelta: -0.3` mld zł (dla K4), `+1.5 tys.` mieszkań do kolejki `deferredEventSupply` dla `S2` (`deliverAfterTurn: 4` -> wejdą w **Kadencji 5**).

- **Wydarzenie #4 (`ev_term5_heatwave`, początek Kadencji 5 — aktywne przy `turn === 4`):**
  - Tytuł: *„Fala upałów przed finałem 2050”*
  - Zakres: cała Warszawa (wszystkie 6 stref `S1`–`S6`)
  - **Opcja 1 (`heat_green` — *Program „Błękitno-zielona Warszawa”*):** `budgetDelta: -0.8` mld zł (dla K5), `+2 pkt G` (całe miasto, clamp max 10).
  - **Opcja 2 (`heat_cool` — *Miejskie strefy chłodu i osłony*):** `budgetDelta: -0.4` mld zł (dla K5), `+2 pkt Q` w każdej z 6 stref (`S1`–`S6`, clamp max 100).
  - **Opcja 3 (`heat_save` — *Oszczędności na dokończenie inwestycji*):** `budgetDelta: +0.7` mld zł (dla K5), `−1 pkt G` (clamp min 0), `−2 pkt Q` w każdej z 6 stref (`S1`–`S6`, clamp min 0).

### 2. ROZSZERZENIE PACZKI TESTÓW `EVENT_TESTS` (BEZ PSUCIA ISTNIEJĄCYCH 5 TESTÓW)
Zachowaj dotychczasowe 5 testów i dodaj 3 nowe testy dla Wydarzeń #2–#4 (łącznie **8/8 PASS**):
- **Test 6 — Wydarzenie #2 (Kadencja 3, SCT):** sprawdza poprawne działanie strażnika kadencji (`turn === 2`), egzekucję budżetu K3 (`+0.7` / `−0.8` / `−0.3` mld zł) oraz zmiany `Q[S1]` i `G` dla wszystkich 3 opcji.
- **Test 7 — Wydarzenie #3 (Kadencja 4, najem turystyczny) i wejście lokali w Kadencji 5:** porównanie A/B przez K4 i K5 potwierdzające, że `+3.0 tys.` (Opcja 1) i `+1.5 tys.` (Opcja 3) NIE powiększają `S[S2]` jeszcze w K4 (`ΔS2 === 0.0`), ale wchodzą dokładnie w K5 (`ΔS2 === +3.0` / `+1.5`), zdążając obniżyć czynsz przed rokiem 2050.
- **Test 8 — Wydarzenie #4 (Kadencja 5, fala upałów, efekty ogólnomiejskie):** sprawdza, że Opcja 2 podnosi `Q` o `+2 pkt` we wszystkich 6 strefach, a Opcja 3 obniża `Q` o `−2 pkt` we wszystkich 6 strefach i `G` o `−1 pkt` (z zachowaniem granic `0..100` i `0..10`).

Zaktualizuj licznik diagnostyczny na `Testy: 4/4 PASS · Wydarzenia: 8/8 PASS`, wypisz na czacie wyniki testów i **ZATRZYMAJ SIĘ** przed Krokiem E4.


### Prompt 16

Cofnąłem plik do działającej wersji po Kroku E3 (`4/4 PASS` + `8/8 PASS`). Dzielimy E4 na dwa małe, bezpieczne kroki (`E4a` i `E4b`), żeby edytor nie uciął góry pliku.

TERAZ WYKONAJ WYŁĄCZNIE KROK E4a (WYZWALANIE I TEKSTY OKNA DECYZJI W `UI`) I ZATRZYMAJ SIĘ. NIE ZMIENIAJ JESZCZE KURIERA WARSZAWSKIEGO (ZROBIMY TO W E4b).

BEZWZGLĘDNE ZASADY OCHRONY PLIKU:
1. NIE ruszaj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`) ani modułów `DATA`, `ENGINE`, `EVENTS` (`MODUŁ 3B`), `TESTS` i `EVENT_TESTS`. Edytuj WYŁĄCZNIE istniejące funkcje w module `UI`.
2. NIE używaj skrótów typu `// ... reszta kodu`. Po edycji plik MUSI zaczynać się od `<!DOCTYPE html>` i kończyć na `</html>`.
3. Wszystkie teksty pisz prostym, codziennym językiem dla gracza bez wiedzy ekonomicznej (zero żargonu typu „alokacja”, „podaż”, „efekty zewnętrzne” — pisz o liczbie mieszkań, budżecie miasta, komforcie życia i premii za zieleń).

ZAKRES KROKU E4a (WYŁĄCZNIE W `UI`):

1. **Wyzwalanie wydarzeń przed Kadencjami 2, 3, 4 i 5:**
  - W miejscu w `UI`, gdzie po Kadencji 1 (`turn === 1`) ustawiane jest `pendingEvent = 'ev_term2_brownfield'`, rozszerz logikę na kolejne tury:
    - `turn === 1` (start K2) → `'ev_term2_brownfield'`
    - `turn === 2` (start K3) → `'ev_term3_sct'`
    - `turn === 3` (start K4) → `'ev_term4_short_rent'`
    - `turn === 4` (start K5) → `'ev_term5_heatwave'`
    - `turn === 5` (koniec gry) → brak wydarzenia (`null`, przejście prosto do Raportu Końcowego 2050).
  - Zachowaj identyczne zabezpieczenia co dla K2 (otwarcie dopiero po zamknięciu Kuriera lub wykresów, blokada `Zakończ kadencję` do czasu wyboru, brak możliwości ponownego wywołania już rozstrzygniętego wydarzenia).

2. **Przystępne treści w oknie `#event-modal` dla Wydarzeń #2, #3 i #4:**
- Dopasuj renderowanie `#event-modal` tak, aby obsługiwało wszystkie 4 wydarzenia z `EVENTS.DEFINITIONS` (korzystając z dokładnych pól i `targetZoneId` z `EVENTS` oraz nazw stref z `DATA`):
  - **Wydarzenie #2 (`ev_term3_sct`, Kadencja 3 — Strefa Czystego Transportu w Centrum):**
    - Wstęp: w Centrum Biznesowym (`targetZoneId: 1`) narasta problem smogu i korków. Mieszkańcy chcą czystszego powietrza, ale kierowcy obawiają się ograniczeń wjazdu.
    - Opcja 1 (*Pełna strefa + nowe tramwaje*): zysk `+6 pkt` komfortu w Centrum i `+1 pkt` premii za zieleń dla miasta · koszt `−0,8 mld zł` z budżetu K3. Szczegóły: *„Czystsze powietrze i częstsze tramwaje podnoszą wygodę życia w centrum oraz nastroje w całym mieście, ale wymagają dużego wydatku z kasy miasta.”*
    - Opcja 2 (*Łagodne zasady tylko dla najstarszych aut*): zysk `+3 pkt` komfortu w Centrum · koszt `−0,3 mld zł` z budżetu K3. Szczegóły: *„Ostrożny krok: mniej spalin bez dużych wydatków, ale poprawa jest o połowę mniejsza niż przy pełnej strefie.”*
    - Opcja 3 (*Rezygnacja ze strefy i płatne parkingi*): zysk `+0,7 mld zł` do budżetu K3 · strata `−5 pkt` komfortu w Centrum. Szczegóły: *„Więcej pieniędzy w budżecie na inne inwestycje, ale hałas i spaliny pogarszają warunki życia w sercu miasta.”*
  - **Wydarzenie #3 (`ev_term4_short_rent`, Kadencja 4 — Wysyp mieszkań na wynajem dla turystów):**
    - Wstęp: w strefie `targetZoneId: 2` setki mieszkań znikają z rynku długoterminowego, bo właściciele wolą wynajmować je turystom na weekendy. Brakuje lokali dla stałych mieszkańców.
    - Opcja 1 (*Surowy limit wynajmu turystycznego*): zysk `+3 000 mieszkań` wróci dla mieszkańców w **Kadencji 5** oraz `+2 pkt` komfortu w tej strefie · koszt `−0,8 mld zł` z budżetu K4. Szczegóły: *„Kiedy mniej lokali służy turystom, więcej mieszkań trafia do zwykłych warszawiaków w kolejnej kadencji i hamuje wzrost czynszów — ale miasto traci część wpływów i płaci za kontrole.”*
    - Opcja 2 (*Podatek turystyczny bez zakazów*): zysk `+0,8 mld zł` do budżetu K4 · strata `−5 pkt` komfortu w tej strefie. Szczegóły: *„Miasto zarabia na turystach, ale mieszkańcy narzekają na hałas, ciągłą rotację gości i brak wolnych lokali.”*
    - Opcja 3 (*Umiarkowane zasady dla właścicieli*): zysk `+1 500 mieszkań` wróci dla mieszkańców w **Kadencji 5** · koszt `−0,3 mld zł` z budżetu K4. Szczegóły: *„Kompromis: część mieszkań wraca na zwykły rynek najmu przed finałem 2050, przy niewielkim obciążeniu budżetu.”*
  - **Wydarzenie #4 (`ev_term5_heatwave`, Kadencja 5 — Fala upałów przed finałem 2050):**
    - Wstęp: lato w Warszawie przynosi rekordowe upały. Betonowe place nagrzewają się do granic wytrzymałości, a mieszkańcy oczekują reakcji Ratusza przed finałem 2050.
    - Opcja 1 (*Program „Błękitno-zielona Warszawa”*): zysk `+2 pkt` ogólnomiejskiej premii za zieleń · koszt `−0,8 mld zł` z budżetu K5. Szczegóły: *„Nowe drzewa, skwery i retencja wody bezpośrednio podnoszą Indeks zadowolenia wszystkich mieszkańców Warszawy na finiszu gry.”*
    - Opcja 2 (*Miejskie strefy chłodu i osłony*): zysk `+2 pkt` komfortu życia w **każdej** z 6 stref Warszawy · koszt `−0,4 mld zł` z budżetu K5. Szczegóły: *„Tańsze, szybkie działania osłonowe poprawiają codzienne warunki życia równomiernie w całym mieście.”*
    - Opcja 3 (*Oszczędności na dokończenie inwestycji*): zysk `+0,7 mld zł` do budżetu K5 · strata `−1 pkt` premii za zieleń oraz `−2 pkt` komfortu w **każdej** z 6 stref. Szczegóły: *„Zyskujesz dodatkową gotówkę na ostatnie inwestycje przed 2050 rokiem, ale mieszkańcy odczuwają skutki upałów w całym mieście.”*

3. **Wzmianka w panelu strefy dla `deferredEventSupply`:**
- Upewnij się, że istniejąca w panelu strefy wzmianka o mieszkaniach oczekujących z decyzji Ratusza działa dla dowolnej strefy z `deferredEventSupply` (nie tylko strefy 5, ale też strefy 2 w Kadencji 4 — pokazując właściwy numer kadencji wejścia `deliverAfterTurn + 1`).

Zastosuj wyłącznie Krok E4a, potwierdź `<!DOCTYPE html>`, `4/4 PASS` + `8/8 PASS` i ZATRZYMAJ SIĘ.

### Prompt 17

Krok E4a działa poprawnie. Przechodzimy do ostatniego kroku E4b: dodania artykułów „Echa decyzji Ratusza” w Kurierze Warszawskim po Kadencjach 3, 4 i 5.

TERAZ WYKONAJ WYŁĄCZNIE KROK E4b (TYLKO FUNKCJA ARTYKUŁU W KURIERZE W `UI`).

BEZWZGLĘDNE ZASADY OCHRONY PLIKU:
1. NIE ruszaj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`) ani modułów `DATA`, `ENGINE`, `EVENTS`, `TESTS`, `EVENT_TESTS`. Edytuj WYŁĄCZNIE fragment renderujący ramkę `ECHA DECYZJI RATUSZA` w Kurierze Warszawskim wewnątrz `UI`.
2. NIE używaj skrótów typu `// ... reszta kodu`. Po edycji plik MUSI zaczynać się od `<!DOCTYPE html>` i kończyć na `</html>`.
3. Pisz prostym, przystępnym językiem dziennikarskim bez ekonomicznego żargonu.

ZAKRES KROKU E4b:
Rozszerz funkcję renderującą ramkę **`ECHA DECYZJI RATUSZA`** w Kurierze Warszawskim tak, aby oprócz Kadencji 2 (`ev_term2_brownfield`) wyświetlała dopasowany artykuł również po Kadencjach 3, 4 i 5 (zawsze wyłącznie dla tej konkretnej kadencji i na realnych danych z podsumowania tury):

- **Po Kadencji 3 (`turn === 3`, decyzja `ev_term3_sct` w strefie 1):**
  - `sct_full`: o wprowadzeniu pełnej Strefy Czystego Transportu — mieszkańcy Centrum chwalą czystsze powietrze i nowe tramwaje (wzrost komfortu w strefie 1 oraz premii za zieleń), choć opozycja wytyka wysoki koszt z budżetu K3.
  - `sct_mild`: o łagodnym wariancie strefy — ostrożne ograniczenia poprawiły nieco komfort w Centrum bez obciążania kasy miasta, choć aktywiści oceniają ten krok jako połowiczny.
  - `sct_cancel`: o rezygnacji ze strefy i płatnych parkingach — do budżetu K3 wpłynęły dodatkowe środki, ale mieszkańcy Centrum skarżą się na spaliny, hałas i spadek komfortu życia.

- **Po Kadencji 4 (`turn === 4`, decyzja `ev_term4_short_rent` w strefie 2):**
  - `rent_cap`: o surowych ograniczeniach najmu turystycznego — koszt kontroli i mniejsze wpływy uszczupliły budżet K4, ale `3,0 tys.` mieszkań wraca na zwykły rynek i odciąży najemców w finałowej Kadencji 5.
  - `rent_tax`: o podatku turystycznym bez limitów — kasa miasta zyskała dodatkowe środki, lecz mieszkańcy strefy 2 narzekają na hałas weekendowych gości i spadek komfortu życia.
  - `rent_soft`: o umiarkowanych zasadach najmu — kompromis pozwolił odzyskać `1,5 tys.` mieszkań dla warszawiaków na finałową Kadencję 5 przy niewielkim koszcie dla budżetu.

- **Po Kadencji 5 (`turn === 5`, decyzja `ev_term5_heatwave` w całej Warszawie):**
  - `heat_green`: o programie „Błękitno-zielona Warszawa” — inwestycja w zieleń i retencję podniosła ogólnomiejską premię za zieleń oraz Indeks zadowolenia mieszkańców na finiszu 2050 roku.
  - `heat_cool`: o miejskich strefach chłodu i osłonach — szybkie działania ochronne poprawiły komfort życia we wszystkich 6 strefach Warszawy podczas rekordowych upałów.
  - `heat_save`: o cięciach i oszczędnościach na finisz — dodatkowe środki pomogły domknąć budżet K5, ale upały obniżyły komfort życia w całym mieście i premię za zieleń.

Zastosuj Krok E4b, potwierdź zachowanie `<!DOCTYPE html> ... </html>` oraz `4/4 PASS` + `8/8 PASS`.


### Prompt 18

Warstwa UI z Kroków E4a i E4b jest już w pliku, ale wcześniej pominąłem Krok E3. Dogrywamy teraz E3 w dwóch małych krokach (`E3a` i `E3b`), żeby nie uszkodzić pliku.

TERAZ WYKONAJ WYŁĄCZNIE KROK E3a (DEFINICJE I MECHANIKI WYDARZEŃ #2–#4 W `MODUŁ 3B: EVENTS`) I ZATRZYMAJ SIĘ. TESTY DOPISZEMY W E3b.

BEZWZGLĘDNE ZASADY OCHRONY PLIKU:
1. NIE ruszaj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`) ani modułów `DATA`, `UI` (E4a i E4b mają zostać nienaruszone!) i bazowych testów silnika `TESTS`.
2. NIE używaj skrótów typu `// ... reszta kodu`. Po edycji plik MUSI zaczynać się od `<!DOCTYPE html>` i kończyć na `</html>`.
3. Dopasuj nazwy pól i jednostki (np. budżet w mld vs mln, mieszkania w szt. vs tys.) DOKŁADNIE do konwencji użytej już w istniejącym `ev_term2_brownfield` oraz do tego, czego oczekuje `UI` z Kroku E4a/E4b.

ZAKRES KROKU E3a:

1. **Dodaj do `EVENTS.DEFINITIONS` brakujące 3 wydarzenia (obok istniejącego `ev_term2_brownfield`):**
  - **`ev_term3_sct`** (`triggerTerm: 3`, `targetZoneId: 1` — Centrum Biznesowe):
    - `sct_full`: budżet K3 `-0.8` mld zł, komfort strefy 1 `+6`, ogólnomiejska premia za zieleń `+1`.
    - `sct_mild`: budżet K3 `-0.3` mld zł, komfort strefy 1 `+3`.
    - `sct_cancel`: budżet K3 `+0.7` mld zł, komfort strefy 1 `-5`.
  - **`ev_term4_short_rent`** (`triggerTerm: 4`, `targetZoneId: 2`):
    - `rent_cap`: budżet K4 `-0.8` mld zł, komfort strefy 2 `+2`, odroczona podaż mieszkań dla strefy 2: `+3 000` lokali wchodzących na Kadencję 5 (`deliverAfterTurn: 4`).
    - `rent_tax`: budżet K4 `+0.8` mld zł, komfort strefy 2 `-5`.
    - `rent_soft`: budżet K4 `-0.3` mld zł, odroczona podaż mieszkań dla strefy 2: `+1 500` lokali wchodzących na Kadencję 5 (`deliverAfterTurn: 4`).
  - **`ev_term5_heatwave`** (`triggerTerm: 5`, `targetZoneId: null` — całe miasto):
    - `heat_green`: budżet K5 `-0.8` mld zł, ogólnomiejska premia za zieleń `+2`.
    - `heat_cool`: budżet K5 `-0.4` mld zł, komfort we wszystkich 6 strefach `+2` w każdej strefie.
    - `heat_save`: budżet K5 `+0.7` mld zł, ogólnomiejska premia za zieleń `-1`, komfort we wszystkich 6 strefach `-2` w każdej strefie.

2. **Upewnij się, że wspólne mechaniki w `EVENTS` (i ewentualnie minimalny punkt styku w `ENGINE`) obsługują 4 typy efektów bez psucia bazowej matematyki (`TESTS` musi pozostać `4/4 PASS`):**
- zmiana budżetu bieżącej kadencji (z zachowaniem dolnego limitu, żeby budżet nie spadł poniżej 0),
  - zmiana komfortu w jednej strefie (`targetZoneId`) ORAZ równomiernie we wszystkich 6 strefach (dla `ev_term5_heatwave`, z zachowaniem limitów skali komfortu),
  - zmiana ogólnomiejskiej premii za zieleń (zapisywana w stanie gry i doliczana do wyniku zadowolenia/zieleni, zerowana przy restarcie gry),
  - kolejka `deferredEventSupply` działająca dla dowolnego `zoneId` i `deliverAfterTurn` (niezakodowana na sztywno tylko pod strefę 5).

3. **Spójność z `UI`:** Sprawdź jedynie, czy klucze obiektów z `EVENTS.DEFINITIONS` zgadzają się z tym, co czyta już `UI` (nie przepisuj tekstów w `UI`).

Zastosuj wyłącznie Krok E3a, potwierdź zachowanie `<!DOCTYPE html> ... </html>` oraz `4/4 PASS` dla silnika i ZATRZYMAJ SIĘ.


### Prompt 19

Krok E3a działa poprawnie. Teraz wykonaj wyłącznie Krok E3b: rozszerz moduł `EVENT_TESTS` tak, aby weryfikował wszystkie 4 wydarzenia (łącznie `8/8 PASS`).

BEZWZGLĘDNE ZASADY OCHRONY PLIKU:
1. NIE ruszaj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`) ani modułów `DATA`, `ENGINE`, `EVENTS` i `UI` (poza ewentualną aktualizacją wyświetlania wyniku testów na pasku diagnostycznym, jeśli jest potrzebna).
2. NIE używaj skrótów typu `// ... reszta kodu`. Po edycji plik MUSI zaczynać się od `<!DOCTYPE html>` i kończyć na `</html>`.

ZAKRES KROKU E3b (TYLKO `EVENT_TESTS`):
Dopisz testy do istniejącego zestawu `EVENT_TESTS` tak, aby łączny zestaw obejmował 8 czytelnych testów (`8/8 PASS`):
- Zachowaj dotychczasowe testy Wydarzenia #1 (`ev_term2_brownfield`) oraz zabezpieczenia przed wielokrotnym zastosowaniem tego samego wydarzenia.
- Dodaj test Wydarzenia #2 (`ev_term3_sct`): sprawdza zmianę budżetu K3, komfortu wyłącznie w strefie 1 oraz ogólnomiejskiej premii za zieleń dla `sct_full` i `sct_cancel`.
- Dodaj test Wydarzenia #3 (`ev_term4_short_rent`): sprawdza wpisanie `3 000` lub `1 500` lokali dla strefy 2 do `deferredEventSupply` (`deliverAfterTurn: 4`) oraz ich faktyczne dostarczenie na Kadencję 5.
- Dodaj test Wydarzenia #4 (`ev_term5_heatwave`): sprawdza zmianę komfortu we wszystkich 6 strefach jednocześnie (`heat_cool` / `heat_save`) oraz zmianę ogólnomiejskiej premii za zieleń (`heat_green`).
- Dodaj test pełnego cyklu i resetu: poprawne przypisanie wydarzeń do tur 1–4, brak wydarzenia po turze 5 oraz pełne wyczyszczenie historii decyzji, kolejki podaży i premii za zieleń po restarcie.

Zastosuj Krok E3b i potwierdź `<!DOCTYPE html> ... </html>`, `4/4 PASS` (silnik) oraz `8/8 PASS` (wydarzenia).

### Prompt 20

Wprowadzamy drobną, punktową poprawkę w oknie „Raport Końcowy — Warszawa 2050”.

BEZWZGLĘDNE ZASADY OCHRONY PLIKU I SILNIKA:
1. Wykonaj WYŁĄCZNIE minimalną edycję w 3 miejscach:
  - jedną klasę CSS dla fioletowego przycisku dopisz bezpośrednio NAD jedynym znacznikiem `</style>`,
  - dodaj przycisk w HTML modala Raportu Końcowego (obok „Zobacz mapę 2050” i „Zagraj ponownie”),
  - podepnij obsługę kliknięcia wyłącznie w module `UI`.
2. NIE nadpisuj początku pliku (`<!DOCTYPE html>`, `<head>`), NIE używaj skrótów typu `// ... reszta kodu` i NIE ruszaj modułów `DATA`, `ENGINE`, `EVENTS`, `TESTS`, `EVENT_TESTS` ani mapy SVG 2.5D. Testy muszą nadal zwracać `4/4 PASS` oraz `8/8 PASS`.

ZAKRES ZMIANY:
1. **Fioletowy przycisk w Raporcie Końcowym (`Raport Końcowy — Warszawa 2050`):**
  - W wierszu przycisków obok **`Zobacz mapę 2050`** oraz **`Zagraj ponownie`** dodaj trzeci przycisk o identycznej wysokości, zaokrągleniu i typografii: **`Zobacz wykresy`**.
  - Nadaj mu spójny z ciemnym motywem gry, wyrazisty fioletowy kolor (np. tło `#6d28d9`, hover `#7c3aed`, jasny tekst `#f5f3ff` i subtelne obramowanie).
2. **Przekierowanie po kliknięciu:**
  - Kliknięcie **`Zobacz wykresy`** zamyka modal Raportu Końcowego i natychmiast otwiera istniejący panel „Wykresy i analiza” (z pełnymi danymi 2026–2050).
  - Upewnij się też, że po zamknięciu Raportu Końcowego (przez `Zobacz wykresy`, `Zobacz mapę 2050` lub `×`) gracz ma w górnym pasku aktywny przycisk **`Raport Końcowy 2050`** (np. w miejscu nieaktywnego po 5. kadencji przycisku zakończenia tury), aby w każdej chwili mógł wrócić do podsumowania i kliknąć `Zagraj ponownie`.

Zastosuj tę drobną poprawkę i potwierdź `<!DOCTYPE html> ... </html>`, `4/4 PASS` oraz `8/8 PASS`.

### Prompt 21

Cofnąłem plik do działającej wersji. Poprzednia próba ucięła plik, bo zmieniała 3 odległe miejsca naraz.

TERAZ WPROWADŹ WYŁĄCZNIE JEDNĄ, LOKALNĄ ZMIANĘ W JEDNYM MIEJSCU PLIKU (W FUNKCJI RENDERUJĄCEJ MODAL „RAPORT KOŃCOWY — WARSZAWA 2050”).

BEZWZGLĘDNE ZASADY:
1. NIE edytuj sekcji `<style>`, `<head>`, paska HUD ani żadnych innych funkcji w pliku. Zmień WYŁĄCZNIE kilkanaście linijek wokół istniejących przycisków `btn-view-map-2050` i `btn-play-again`.
2. Zwróć/zapisz CAŁY, nienaruszony plik zaczynający się od `<!DOCTYPE html>` i kończący na `</html>` — bez wycinania reszty kodu.

ZAKRES ZMIANY (TYLKO WOKÓŁ `btn-view-map-2050` i `btn-play-again`):
1. W HTML modala Raportu Końcowego, bezpośrednio między przyciskiem **`Zobacz mapę 2050`** (`id="btn-view-map-2050"`) a **`Zagraj ponownie`** (`id="btn-play-again"`), dodaj jeden przycisk z taką samą klasą bazową jak sąsiednie przyciski (żeby miał identyczny rozmiar i zaokrąglenie) oraz fioletowym stylem inline:
   `<button id="btn-final-charts" class="btn" style="background: linear-gradient(180deg, #7c3aed 0%, #6d28d9 100%); color: #f5f3ff; border: 1px solid #a78bfa; font-weight: 700;">Zobacz wykresy</button>`
   *(dostosuj nazwę klasy bazowej dokładnie do tej, której używa `btn-view-map-2050`)*.
2. Pięć linijek niżej, obok `addEventListener` dla `btn-view-map-2050`, podepnij kliknięcie w `btn-final-charts`:
- zamyka modal Raportu Końcowego (tak samo jak `hideModal` / `this.state.finalModalOpen = false; this.renderModals();`),
  - natychmiast otwiera panel wykresów (`this.openChartsPanel()` lub właściwa nazwa istniejącej metody otwierającej wykresy w `UI`).

Nic więcej nie zmieniaj. Po edycji potwierdź, że plik zaczyna się od `<!DOCTYPE html>`, kończy na `</html>`, a testy pokazują `4/4 PASS` oraz `8/8 PASS`.

### Prompt 22

Dodajemy prosty ekran powitalny (krótki samouczek) wyświetlany automatycznie przy pierwszym uruchomieniu gry, zanim gracz zacznie pierwszą kadencję.

BEZWZGLĘDNE ZASADY OCHRONY PLIKU (KLUCZOWE):
1. Wprowadź WYŁĄCZNIE JEDNĄ, LOKALNĄ ZMIANĘ w jednym miejscu — dopisz jeden samodzielny blok IIFE (funkcję samowywołującą) na samym końcu istniejącego skryptu, tuż przed zamykającym znacznikiem `</script>`.
2. NIE edytuj `<head>`, `<style>`, znaczników w `<body>` ani modułów `DATA`, `ENGINE`, `EVENTS`, `TESTS`, `EVENT_TESTS` i istniejących metod `UI`. Wszystkie style okna powitalnego zapisz inline (w atrybutach `style="..."` generowanego HTML).
3. Zapisz CAŁY, nienaruszony plik zaczynający się od `<!DOCTYPE html>` i kończący na `</html>`. Testy muszą nadal zwracać `4/4 PASS` oraz `8/8 PASS`.

ZAKRES ZMIANY (JEDEN BLOK PRZED `</script>`):
Utwórz i wstrzyknij do `document.body` okno powitalne `#welcome-tutorial-modal` uruchamiane raz przy załadowaniu strony:
- **Wygląd i zgodność z Google Sites:**
  - Pełnoekranowe przyciemnione tło (`position: fixed; inset: 0; z-index: 9999; background: rgba(6, 10, 18, 0.84); backdrop-filter: blur(4px); display: flex; align-items: center; justify-content: center; padding: 14px;`).
  - Centralna karta spójna z ciemnym, kartograficzno-prasowym stylem gry (ciemny grafit `#111827`, cienka złoto-bursztynowa ramka, jasny kremowy tekst `#f3f4f6`, czytelne odstępy).
  - Dopasowanie do ekranu `960×600`: `max-width: 720px; width: 100%; max-height: 90vh; overflow-y: auto;`.
  - Zablokuj propagację zdarzeń `wheel`, `pointerdown` i `touchstart` na overlayu, aby przewijanie instrukcji nie przybliżało ani nie przesuwało mapy SVG pod spodem.
- **Treść okna (prosty język, bez żargonu ekonomicznego):**
  - Nadtytuł: **`WARSZAWA 2050 · KRÓTKA INSTRUKCJA`**
  - Tytuł główny: **„Zostań Prezydentem Warszawy”**
  - **Kim jesteś i co musisz zrobić?**
    *„Przez **5 kadencji (2026–2050)** zarządzasz sześcioma strefami stolicy i decydujesz, na co wydać miejski budżet. Twoim celem jest stworzenie miasta, w którym mieszkańcom żyje się jak najlepiej.”*
- **3 filary Twojej oceny** (kompaktowe 3 kafelki obok siebie, zawijające się na węższym ekranie):
  1. **Przystępne czynsze** – im więcej mieszkań względem liczby chętnych, tym wolniej rosną ceny najmu.
  2. **Komfort życia** – jakość dzielnic, transportu i codziennych usług w każdej ze stref.
  3. **Zieleń w mieście** – parki i skwery podnoszą zadowolenie wszystkich warszawiaków naraz.
- **Jak grać w 4 krokach:**
  1. **Kliknij strefę na mapie**, aby sprawdzić jej czynsze, liczbę mieszkańców i komfort życia.
  2. **Wydaj budżet kadencji** (bazowo 8 mld zł) na mieszkania, poprawę komfortu lub zieleń — niewykorzystane środki przepadają po kadencji.
  3. **Zakończ kadencję i sprawdź „Kurier Warszawski”** – zobaczysz efekty swoich działań, wykresy oraz zmierzysz się z 4 trudnymi decyzjami dla miasta.
  4. **Sprawdź wynik w 2050 roku** – szukaj równowagi i pamiętaj, że część inwestycji mieszkaniowych daje pełny efekt dopiero w kolejnej kadencji.
- **Zamykanie:**
  - Na dole wyraźny, złoto-bursztynowy przycisk **`Rozpocznij prezydenturę (2026)`** (oraz dyskretny krzyżyk `×` w prawym górnym rogu karty).
  - Kliknięcie usuwa okno `#welcome-tutorial-modal` z DOM i odsłania gotową do gry mapę (ponowne kliknięcie „Zagraj ponownie” po zakończeniu gry nie pokazuje już instrukcji po raz drugi).

Zastosuj tę pojedynczą zmianę na końcu `<script>` i potwierdź `<!DOCTYPE html> ... </html>`, `4/4 PASS` oraz `8/8 PASS`.

### Prompt 23

Rozpoczynamy spokojne, punktowe porządkowanie tekstów w interfejsie (Krok T1).

TERAZ WYKONAJ WYŁĄCZNIE KROK T1: ZREDAGUJ I ODCHUDŹ TREŚĆ OKNA „KURIER WARSZAWSKI” (GŁÓWNE PODSUMOWANIE KADENCJI ORAZ RAMKĘ „ECHA DECYZJI RATUSZA”).

BEZWZGLĘDNE ZASADY OCHRONY PLIKU I MERYTORYKI:
1. Edytuj WYŁĄCZNIE fragment w module `UI` odpowiedzialny za generowanie tekstów w modalu „Kurier Warszawski”.
2. NIE ruszaj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`), Mikropedii, okna wydarzeń (`#event-modal`), Raportu Końcowego 2050, ekranu powitalnego, mapy SVG, wykresów ani modułów `DATA`, `ENGINE`, `EVENTS`, `TESTS`, `EVENT_TESTS`.
3. Zapisz CAŁY, nienaruszony plik zaczynający się od `<!DOCTYPE html>` i kończący na `</html>` — bez skrótów typu `// ... reszta kodu`. Testy muszą nadal zwracać `4/4 PASS` oraz `8/8 PASS`.
4. NIE zmieniaj żadnych przycisków, ich ID ani przepływu gry (przejście do wykresów, kolejnej kadencji i wydarzeń musi działać identycznie jak dotąd).

ZASADY REDAKCJI KURIERA WARSZAWSKIEGO:
1. **Usuń powtórzenia i „watę słowną”:**
  - Jeśli nagłówek już mówi, co się stało (np. wzrost czynszów albo udane inwestycje), nie powtarzaj tego samego innymi słowami w pierwszym zdaniu artykułu.
  - Zamiast rozbudowanych akapitów po 4–5 zdań stosuj zwięzły styl prasowy: **krótki, konkretny lead (1–2 zdania)** + konkretne dane z podsumowania tury.
2. **Zachowaj 100% merytoryki ekonomicznej i realnych liczb:**
  - Zostaw wszystkie dynamiczne wartości z silnika (zmiany czynszów, nowe mieszkania, budżet, komfort, zadowolenie, nazwy stref).
  - Zachowaj jasny związek przyczynowo-skutkowy (dlaczego czynsz wzrósł lub wyhamował, co podniosło zadowolenie, gdzie pojawiła się presja mieszkaniowa) — napisany prostym, klarownym językiem.
3. **Skondensuj ramkę „ECHA DECYZJI RATUSZA” (Kadencje 2, 3, 4 i 5):**
  - Każdy z wariantów decyzji skróć do **maksymalnie 2 konkretnych zdań**:
    - Zdanie 1: jaka decyzja zapadła i jaki miała bezpośredni skutek (budżet / komfort / zieleń).
    - Zdanie 2: co to realnie oznacza dla mieszkańców lub kolejnej kadencji (np. powrót 3,0 tys. mieszkań w K5, przeniesienie popytu na strefę 5, mniejsza presja na czynsze).
4. **Czytelny oddech wizualny:**
  - Zadbaj, by artykuły dało się przeskanować wzrokiem w 5–10 sekund bez wrażenia ściany tekstu (i bez dodawania nowych kontenerów czy stylów w `<style>`).

Zastosuj wyłącznie Krok T1 i potwierdź na końcu: `<!DOCTYPE html> ... </html>`, `4/4 PASS` oraz `8/8 PASS`.

### Prompt 24

Przechodzimy do Kroku T2: zwięzłej, konkretnej redakcji tekstów w oknie wydarzeń decyzyjnych (`#event-modal`) dla wszystkich 4 wydarzeń (Kadencje 2, 3, 4 i 5).

BEZWZGLĘDNE ZASADY OCHRONY PLIKU I MECHANIKI:
1. Zmień WYŁĄCZNIE teksty opisowe wyświetlane w oknie `#event-modal` (w miejscu, z którego okno je pobiera — nie zmieniaj żadnych ID wydarzeń/opcji, kluczy obiektów, wartości liczbowych ani logiki działania).
2. NIE ruszaj początku pliku (`<!DOCTYPE html>`, `<head>`, `<style>`), Kuriera Warszawskiego, Mikropedii, Raportu Końcowego 2050, ekranu powitalnego, mapy SVG, wykresów ani modułów `DATA`, `ENGINE`, `TESTS`, `EVENT_TESTS`.
3. Zapisz CAŁY, nienaruszony plik zaczynający się od `<!DOCTYPE html>` i kończący na `</html>` — bez skrótów typu `// ... reszta kodu`. Testy muszą nadal zwracać `4/4 PASS` oraz `8/8 PASS`.

TWARDE ZASADY REDAKCJI DLA WSZYSTKICH 4 WYDARZEŃ (K2–K5):
1. **Wstęp wydarzenia (opis dylematu pod tytułem):**
  - Maksymalnie **2 krótkie zdania** (łącznie ok. 20–30 słów).
  - Od razu nazwij konkretny problem w danej strefie (lub całym mieście) i stawkę decyzji — bez rozbudowanego tła fabularnego.
2. **Karty 3 opcji wyboru:**
  - **Tytuł opcji:** konkretny, 3–6 słów.
  - **Zysk / Koszt na karcie:** krótkie, skanowalne hasła z dokładnymi liczbami (np. `+3 000 mieszkań w K5`, `+2 pkt komfortu (S2)`, `−0,8 mld zł z budżetu K4`). Usuń długie zdania powtarzające te same liczby słowami.
3. **Rozwijak „Szczegóły ekonomiczne” (PEŁNA MERYTORYKA):**
  - Nie spłycaj wyjaśnień — zachowaj wszystkie istotne zależności ekonomiczne i mechaniczne gry (np. jak dodatkowe mieszkania hamują wzrost czynszów w kolejnej kadencji, jak przesunięcie popytu działa w `S5`, jak premia za zieleń wpływa na Indeks zadowolenia, jakie są koszty alternatywne budżetu).
  - Zapisz je czysto i konkretnie w **1–2 precyzyjnych zdaniach** na opcję, usuwając jedynie powtórzenia i watę słowną.
4. **Spójność danych:**
  - Upewnij się, że każda liczba w opisach (mld zł, tys. mieszkań, pkt komfortu, pkt zieleni, numer kadencji wejścia mieszkań) w 100% zgadza się z faktycznym efektem w `EVENTS.DEFINITIONS`.

Zastosuj wyłącznie Krok T2 i potwierdź na końcu: `<!DOCTYPE html> ... </html>`, `4/4 PASS` oraz `8/8 PASS`.

### Prompt 25

Wykonujemy krótką redakcję tekstów w oknie wydarzeń decyzyjnych (część 1 z 2 — Krok T2a).

ZMIANA DOTYCZY WYŁĄCZNIE TEKSTÓW OPISOWYCH DLA 2 PIERWSZYCH WYDARZEŃ:
1. `ev_term2_brownfield` (Kadencja 2 — tereny poprzemysłowe)
2. `ev_term3_sct` (Kadencja 3 — Strefa Czystego Transportu)

ZASADY BEZPIECZEŃSTWA:
- Zmień WYŁĄCZNIE ciągi tekstowe (opisy dylematu, krótkie opisy opcji i teksty w rozwijaku „Szczegóły ekonomiczne”) dla tych 2 wydarzeń.
- NIE zmieniaj żadnych ID, kluczy obiektów, wartości liczbowych efektów, logiki, `<style>`, Kuriera, Mikropedii ani testów (`4/4 PASS` i `8/8 PASS` muszą zostać nienaruszone).
- Zapisz pełny, kompletny plik od `<!DOCTYPE html>` do `</html>` bez skrótów typu `// ...`.

JAK ZREDAGOWAĆ TE 2 WYDARZENIA:
- **Opis wydarzenia pod tytułem:** skróć do maksymalnie **2 konkretnych zdań** (jaki jest problem w strefie i jaka jest stawka decyzji).
- **Karty 3 opcji:** zwięzły tytuł (3–6 słów) + skanowalny zapis zysku i kosztu oparty na konkretnych liczbach z silnika (bez powtarzania tych samych liczb długimi zdaniami).
- **Rozwijak „Szczegóły ekonomiczne”:** zachowaj 100% merytoryki i mechaniki gry (np. wpływ nowych mieszkań na czynsze w kolejnej kadencji, przesunięcie popytu, premia za zieleń, koszt alternatywny budżetu), ale usuń powtórzenia i zamknij każde wyjaśnienie w **1–2 precyzyjnych zdaniach**.

Wprowadź tylko Krok T2a i zatrzymaj się.

### Prompt 26

Dodajemy małe, minimalistyczne logo wektorowe SVG z nazwą gry „WARSZAWA 2050” w lewym górnym rogu paska HUD.

BEZWZGLĘDNE ZASADY OCHRONY PLIKU (KLUCZOWE):
1. Wprowadź WYŁĄCZNIE JEDNĄ, LOKALNĄ ZMIANĘ w jednym miejscu — dopisz jeden mały, samodzielny blok IIFE na samym końcu skryptu, tuż przed zamykającym znacznikiem `</script>` (obok bloku ekranu powitalnego).
2. NIE edytuj `<head>`, `<style>`, środka pliku, tekstu wydarzeń, Kuriera, mapy ani modułów `DATA`, `ENGINE`, `EVENTS`, `TESTS`, `EVENT_TESTS`. Wszystkie style logo zapisz inline.
3. Zapisz CAŁY, nienaruszony plik od `<!DOCTYPE html>` do `</html>`. Testy muszą nadal zwracać `4/4 PASS` oraz `8/8 PASS`.

ZAKRES ZMIANY (JEDEN MAŁY BLOK PRZED `</script>`):
- Znajdź istniejący górny pasek HUD (lewy górny róg z tytułem gry) i na samym jego początku wstaw (lub podmień istniejący sam tekst tytułu, aby nazwa nie dublowała się dwukrotnie) kompaktowy element `#warszawa-brand-logo`:
  - **Ikona SVG (28×28 px, `flex-shrink: 0`):** prosta, czysta geometryczna sylwetka Warszawy w kolorze złoto-bursztynowym (`#f59e0b` / `#fbbf24`) na ciemnym grafitowym tle (`#0f172a`) z cienką złotą obwódką (`border-radius: 6px`) — minimalistyczny obrys Pałacu Kultury w centrum, dwie proste wieże po bokach i delikatna fala Wisły u dołu.
  - **Napis obok ikony:** czytelne, kompaktowe **`WARSZAWA 2050`** (`font-weight: 800; letter-spacing: 0.06em; font-size: 14px; color: #f8fafc; white-space: nowrap;`), z rokiem `2050` w złotym akcencie `#fbbf24`.
- Upewnij się, że po ewentualnym ponownym wyrenderowaniu paska HUD (np. po zakończeniu kadencji lub restarcie gry) logo pozostaje widoczne i nie duplikuje się (sprawdź `if (document.getElementById('warszawa-brand-logo')) return;` lub użyj lekkiego `MutationObserver` tylko na elemencie HUD).
- Logo musi być na tyle wąskie, żeby na ekranie `960×600` nie spychało budżetu ani przycisków w HUD do drugiej linii.

Wprowadź wyłącznie ten mały blok przed `</script>` i potwierdź `<!DOCTYPE html> ... </html>`, `4/4 PASS` oraz `8/8 PASS`.


