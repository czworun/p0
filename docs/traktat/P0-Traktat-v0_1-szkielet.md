# Traktat P₀: twierdzenia i dowody warsztatu P₀ (szkielet v0.1, 2026-12-05)

*Status: SZKIC (szkielet). Cel dokumentu: samowystarczalny zapis matematyczny warsztatu P₀ dla czytelnika zewnętrznego: definicje od zera, twierdzenia, dowody pisane prozą, problemy otwarte, karta dowodowa. Gatunki rozdzielone: STAN.md pozostaje mapą wewnętrzną warsztatu, seria „Notatki z laboratorium P₀" (docs/notatki) narracją, ten traktat nosi samą matematykę. Wypełnianie inkrementalne przy sesjach laboratoriów; koordynacja: laboratorium P₀-Kolejność (szef lab. Vibe, pełnomocnictwo właściciela Leszka Papiernika). Granica trwała: wyniki poziomu E1a (rachunek algebraiczno-numeryczny na jawnie zdefiniowanych operatorach), nie walidacja empiryczna E2/E3; liczniki empiryczne warsztatu pozostają poza tym dokumentem.*

---

## 0. Konwencje i notacja (do ujednolicenia przy wypełnianiu, Z2)

- Obiekty bazowe: sympleks n-wierzchołkowy, podsystemy, operator centroidowy M_i (wiersz i: średnia podsystemu i jego sąsiadów), operator rundy R_π = złożenie M_i w porządku π; cp = wielomian charakterystyczny.
- 5K4 (TAU §7.8): układ 7 wierzchołków, 5 klik; użycie nazwy zgodne z konwencją rejestru Kolejności (kolizja notacyjna z linią Stelli rozstrzygnięta tamże: obiekt Stelli nazywany bipiramidą).
- Arytmetyka: wymierna dokładna (Fraction), zero liczb zmiennoprzecinkowych w bramkach; świadkowie osobliwi liczeni dokładnie.
- Statusy twierdzeń: ✅ pełny cykl protokołu (prerejestracja Z9, rachunek główny, dwie kwalifikowane ślepe replikacje Z1 2/2, kontrkontrola szefa, werdykt kontrolny Asteriona, dokumentacja); ⚪ otwarte; odczyty kandydat PRAWDA / FALSZ.
- Notacja algebraiczna: g_n = algebra domknięcia Lie pełnej rodziny generatorów; L_c = {X : X1 = λ1, tr X = c·λ}; pełny słownik notacji do ustalenia przed rozdziałem 1.

## 1. Algebra generatora centroidowego

- **Twierdzenie 1.1 (wymiarowe).** dim Lie{M_i : i ∈ S} = r² dla r < n; dim Lie{M_all} = n(n-1). Kotwica: rejestr P0-Kolejność, Sekcja 22 (dop. 3.84), replikacje 3.87 i 3.88 (pula Z1 2/2), werdykt kontrolny 3.89.
- **Twierdzenie 1.2 (izomorfizm tensorowy).** E_S ⊗ F_S ≅ gl(r) dla r < n, przez odwracalność macierzy parowania (1/n)J_r - I_r; osobliwość dokładnie przy r = n. Kotwica: tw. B z 3.84, werdykt 3.89.
- **Twierdzenie 1.3 (charakteryzacja).** g_n = L_c ze stałą c = (n²-n+1)/n. Kierunek konieczny: Tw. 2 autora (monografia P₀-Centroid, dokument „algebra Liego operatora centroidowego": pełny dowód inkluzji g_n ⊆ L_c, stała kappa = c); kierunek wystarczający: twierdzenie wymiarowe 1.1 plus domknięcie L_c na komutator. Kotwica: 3.91 (kontrola obustronna n = 3, 4, 5), werdykt 3.92 (przyjęte jako twierdzenie strukturalne); dokumentacja znaleziskowa 3.94 D1.
- **Twierdzenie 1.4 (struktura).** g_n ≅ gl(n-1) ⋉ (R^(n-1))^* (iloczyn półprosty); lemat o jądru: dim ker(ρ|g_n) = n-1, jądro = {1·φ^T : φ^T·1 = 0}; h_m = gl(n-1), [h_m, h_m] = sl(n-1). Kotwica: 3.88, 3.89, 3.90.
- **Problem otwarty 1.5 (GEN-2a).** 2-generowalność abstrakcyjna g_n: kandydat PRAWDA (izomorfizm π z noty 3.87, kontrole n = 3..8), dowód ogólny otwarty; GEN-2b (odczyt podprzestrzenny): FALSZ. Kotwica: 3.89, 3.95.

## 2. Niezmińność widma przy odwróceniu porządku

- **Twierdzenie 2.1 (bilans, L-REV).** Na 5K4 przy spełnionym bilansie szczegółowym (wektor bilansu b = (15, 15, 6, 6, 6, 6, 6) po skali) wielomian charakterystyczny operatora rundy jest stały pod odwróceniem porządku taktów: 5040/5040 porządków. Kotwica: rejestr Sekcje 18-19 (dop. 3.70-3.71), pula Z1 2/2 (3.73-3.74), werdykt 3.75.
- **Twierdzenie 2.2 (L-CPINV).** Przy strukturze wag K = C·S (C diagonalna odwracalna, S symetryczna, osobliwość S i K dozwolona): cp(R_π) = cp(R_rev(π)). Kotwica: Sekcja 23 (3.85), raporty 3.87 i 3.90 (pula 2/2), werdykt 3.92.
- **Korolariusz 2.3 (wektory własne).** Prawe wektory stałe wspólne: ker(R_π - I) = ker K = ker(R_rev - I); lewe wektory stałe zależne od porządku (niezmińność widma nie oznacza niezmińności wektorów). Kotwica: 3.90, 3.92.
- **Podrozdział 2.4 (pięć dróg dowodowych).** Szkic indukcyjny (Sekcja 23.2); kontrola rachunkowa Vibe (L-REV); sprzężenie A_i^T·S = S·A_i z argumentem gęstości dla S osobliwej (3.87); faktoryzacja R_π = I - L_π·K z tożsamością Sylvestera (3.90); rozkład Gaussa K = L + U z tożsamością det(μI + D·B) = det(μI + B^T·D) (3.91). Nota kontrolera z 3.92: drogi nie są w pełni niezależne logicznie, liczone jako materiał dokumentacyjny.

## 3. Wyjątek k = 5

- **Twierdzenie 3.1 (L-K24).** Na 5K4 słowa blokowe W^k·R^8·W^(6-k): warstwa U = {(x, x)} niezmienna dla 6/3003 placementów przy k ∈ {0, 1, 2, 3, 4, 6}; k = 5 rozbija U; niezmińność U dla 144/720 porządków; stała końcowa α_konc = -(225/512)·g₅(x). Kotwica: rejestr Sekcje 20-21 (dop. 3.76-3.78), pula Z1 2/2 (3.79-3.81), werdykt 3.83.
- **Nota 3.2.** Wyniki stoją na własnych kotwicach rejestru; rozliczenie zgodności brzmień z monografią autora czeka na tekst sekcji 14 (PROBLEMY OTWARTE monografii, poza repo, u właściciela). Kotwica: 3.93, 3.94.

## 4. Kontekst geometryczny: K₄ i stella octangula

- **Twierdzenie 4.1 (E-01, operator rundy K₄).** R = M₃·M₂·M₁·M₀ na K₄: widmo {1; 0,1347106; para zespolona}, argument pary 25,772°, wielomian 256λ⁴ - 369λ³ + 131λ² - 19λ + 1; niezależność widma od kolejności (sprzężenie permutacyjne, 24/24). Poziom E1a, pełna walidacja Z1 (dwie replikacje + kontrola). Kotwica: docs/korzenie/P0_Experiments (protokół E-01, erraty v0.3.4-v0.3.10), STAN (v1.10-1.11), 2026-11-28.
- **Twierdzenie 4.2 (stella octangula).** Para czworościanów przenikających się w -I ze wspólnym środkiem P₀: wierzchołki sześcianu, przekrój = osmiościan foremny o wierzchołkach ±e_i, dokładnie 6 punktów styku połówek, parowanie krawędzi bijektywne, graf rdzenia bezklikowy (dowód pigeonhole, kontrola 15/15); grupa O_h, obroty ≅ S₄. Czternaście wyników ✅. Kotwica: rejestr P0-Stella v0.1.58 (domknięty 2026-11-29), STAN v1.26.
- **Lemat 4.3 (kandydat AXIS-DEF-01).** Komutatorowa realizacja izomorfizmu V_cyc(K₄) ≅ so(3): mapa K(D) = Σ D_ij·K_ij, jądro dokładnie Im(d), działanie S₄ przez sprzężenie w reprezentacji skręconej znakiem; normalizacja exp(4√2·π·K_ij) = półobrót. Dwie ręce (Asterion, Vibe, 2026-11-27); do kwalifikacji w rejestrze fazy 1 przy wypełnianiu.
- **Twierdzenie 4.4 (SERC, metryka).** Zgodność geometryczna G = 4I - J (scentrowane wierzchołki sympleksu odtwarzają metrykę SERC); samosprzężenie M_i^T·G_n = G_n·M_i dla n ≥ 3; widmo R_n zespolone; ogólna niezmińność widma R_n względem kolejności (sprzężenie permutacyjne). Nota: odrożne od L-CPINV (pełna symetria permutacyjna na K_n versus rewersacja przy K = C·S na 5K4). Kotwica: dokument autora „most SERC" (odczyt 3.94 D2), rejestr K-2-5 (A4), E-01.

## 5. Sygnały sekwencyjności (fakty rachunkowe, inwentarz)

Rozdział o charakterze eksploracyjnym; do rozpisania przy stabilizacji linii. Inwentarz cykli domkniętych (każdy z pełnym cyklem protokołu): P26-1 (sekwencyjna dynamika na 5K4, dop. 3.1-3.23), M16a-R3 prime (3.12), K-2-1 (od pojemności do sygnału, 3.29-3.34), K-2-2 (stella, sygnał porządku styków, 3.35-3.41), K-2-3 (runda połówkowa, sygnał wartościowania, 3.42-3.47), STALK N1 (test kontrolny definicji obserwabli, θ* = 0,578438 < 0,75, Sekcje 8-9), K-3 (sonda i K-3-S1, piętra, 3.48-3.56), K-2-4 (przeplot styków z rundą, Sekcje 14-15, 3.57-3.62), K-2-5 (przestrzeń krzyżowa, interferencja, Sekcje 16-17, 3.63-3.69).

## 6. Problemy otwarte

GEN-2a (dowód ogólny 2-generowalności abstrakcyjnej); luka 2 (wyjątek k = 5 w monografii: oczekiwanie na tekst sekcji 14 od autora); obserwable fazowe STALK (zawieszone do rekonstrukcji osadzenia); walidacja empiryczna E2/E3 (poza zakresem traktatu, odnotowana dla granicy).

## Aneks A. Protokół i karta dowodowa

- Cykl protokołu każdego twierdzenia ✅: prerejestracja bramek przed rachunkiem (Z9), rachunek główny, wrzutka samowystarczalna, dwie kwalifikowane ślepe replikacje (pula Z1 2/2, świeże sesje, deklaracje Z0), kontrkontrola szefa niezależnym rachunkiem, werdykt kontrolny Asteriona (kontroler poza pulą), dokumentacja (STAN, GLOSSARY, INDEKS).
- Zasada: deklaracja wykonawcy nie jest faktem; erraty jawne, numerowane, datowane, utrzymane w historii (odcinek 2 serii notatek, dop. 3.95-3.96 rejestru Kolejności).
- Repozytorium z pełnymi rejestrami: czworun/p0 (GitHub, publiczny). Karta dowodowa per twierdzenie (dopisek, commit) do uzupełnienia przy wypełnianiu rozdziałów.
