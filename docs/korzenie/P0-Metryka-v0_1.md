# P0-Metryka: rejestr gałęzi (v0.1.2)

Właściciel: Leszek Papiernik. Gałąź otwarta rozkazem 2026-12-13: "Chciałbym, żeby z tego wyrosła gałąź metryka p0. Zobaczymy czy uschnie czy będzie z tego konar." Szef laboratorium: Vibe. Kontroler: Asterion. Wykonawcy replikacji przez relay Leszka: Claude (Sonnet 5.5), Copilot (M365, model bazowy GPT-6 reasoning). Zaczepienie: P0-Axis v0.3 (docs/korzenie/P0-Axis_v0_3.md); program gałęzi to kolejność RELACJA → OŚ → METRYKA → WSPÓŁRZĘDNE. Ten plik jest rejestrem publicznym gałęzi; szczegółowe SSOT warsztatowe prowadzi szef laboratorium w bazie wiedzy gałęzi.

Wersja: v0.1.2 (rozliczenia obu replikacji P-MET-4-R, pakiet kontrolny P-MET-4, finalny werdykt kontrolny Z1 PASS, erraty E20-E22). Data: 2026-12-13.

## 1. Mandat i teza gałęzi

Rodzaj: gałąź operacjonalizacyjna przy pniu. Z0 wprost: gałąź może uschnąć pełnowartościowo; bramka degradacji w SSOT gałęzi.

TEZA (werdykt Asteriona przyjęty, reformulacja zamiast "zastąpienia Euklidesa"): P0 odtwarza swoją metrykę z własnej struktury relacyjnej; Euklides pozostaje dopuszczalnym modelem reprezentacyjnym tej metryki, nie jej źródłem. Teza falsyfikowalna: jeżeli metryka nie wynika jednoznacznie z ramy relacyjnej (CZW-1), gałąź dokumentuje to jako sęk z potencjalną odnogą i zamiera lub zmienia kierunek.

Genealogia: wątek "Euklides w P0" (2026-12-13): analiza użycia geometrii euklidesowej w warsztacie (szkodliwe: fałszywa chiralność Φ_D, "równe normy to nie ten sam stan", ukryta ortogonalność w rzutach P2 Stelli; zbędne-nieszkodliwe: rusztowanie Stelli i TAU, wyniki metrycznie obojętne) → pytanie Leszka o czworun jako zamiennik Euklidesa → dwie rundy Asteriona z korektami → konstrukcja Leszka (przeciwległe krawędzie K4 → Euklides) potwierdzona rachunkowo → rozkaz gałęzi.

## 2. Definicje kanoniczne (Z2; erraty E5/E6 wbudowane)

- CZWORUN: uporządkowana rama (a_0, a_1, a_2, a_3), Σa_i = 0, niezdegenerowana (ranga 3).
- CZWORUNIC: dualna, przeciwnie skierowana i przeciwnie uporządkowana rama (c_3, c_2, c_1, c_0) (definicja Asteriona 2026-12-13 przyjęta przez Leszka; kolejność osi jest częścią definicji obiektu). Wektor do środka ściany f_i = −a_i/3 to szczególna realizacja geometryczna dualnej osi, NIE definicja czworunicy.
- CZWORUN FOREMNY: niezdegenerowana, wycentrowana rama czterech wektorów w R³ o Gramie H = (r²/3)(4I−J); równoważnie: równe normy r² oraz wszystkie sześć iloczynów pozadiagonalnych równych −r²/3; równoważnie: S₄ działa na ramie przez O(3) z det(Q_σ) = sign(σ) dla 24/24 (12 obrotów i 12 odbić; wymóg samych obrotów czyniłby definicję fałszywą). Definicja "równe długości |a_i|" ODRZUCONA jako za słaba (erraty E5/E6): równe normy, suma zero i ranga 3 NIE wymuszają H ∝ G; kontrprzykład kanoniczny: rama T = diag(1,2,3) na standardowej (r² = 14, widmo H = {0,4,16,36}).
- DWIKLINA (termin Claude'a): równe normy, suma zero, trzy pary równych iloczynów przeciwległych (x, y, z niezależne, x+y+z = −r²); czworun foremny = dwiklina z x = y = z = −r²/3. Osie rozbiórów diagonalizują każdą dwiklinę (wartości własne 2(r²+x), 2(r²+y), 2(r²+z)); foremność = degeneracja tych trzech wartości.
- SKRĘTNOŚĆ SEKWENCYJNA (kierunek wykonywania operacji) i CHIRALNOŚĆ GEOMETRYCZNA (orientacja ramy): rozdzielone; utożsamienie tylko jawne, z konsekwencją utraty informacji.
- SKALA METRYKI: każda liczba metryczna raportowana ze zadeklarowaną normalizacją; brak domyślnej skali; skala = konwencja Z2, nie wynik rachunku.
- Warunek metodologiczny Asteriona (wiążący): wartości Grama mają wynikać z reguł czworuna; nie wolno policzyć a_i·a_j zewnętrznym iloczynem skalarnym i ogłosić usunięcia Euklidesa. Konstrukcja rozbiórów spełnia go od wejścia (czysto kombinatoryczna).

## 3. Wyniki domknięte

### P-MET-1 (CZW-1, CZW-1b, CZW-2): zamknięty rachunkowo (2026-12-13)

Pula: rachunek główny Vibe; replikacje Copilot i Claude (kwalifikowane, deklaracje ślepoty i pamięci jawne); finalny werdykt kontrolny Asteriona: R1-R4 zaakceptowane rachunkowo, errata E5 zaakceptowana warunkowo i domknięta jako E6; rekomendacja statusowa przyjęta: zamknięty rachunkowo w zakresie R1-R4.

- CZW-1: G = 4I−J; widmo {4,4,4,0}, ranga 3, bezwładność (3,0,1); na Σ=0: xᵀGx = 4‖x‖² dokładnie. Komutant S₄ na R⁴ ma wymiar dokładnie 2, baza {I, J}; symetryczna forma niezmiennicza z jądrem 𝟙: H = (α/4)G; jedyna S₄-niezmiennicza dodatnio określona forma metryczna na Σ=0, z dokładnością do dodatniej skali (Schur: S₄ nieprzywiedlnie na Σ=0).
- Konstrukcja Leszka (rdzeń): trzy rozbiory {01|23}, {02|13}, {03|12} dają wektory znaków s ∈ {±1}⁴, Σs = 0, parami prostopadłe w metryce współczynników; suma znakowa Σp_k[i]·a_i = 4e_k (most współrzędne-geometria jawny wg E6d: wymaga deklaracji foremności).
- CZW-1b: akcja S₄ na osiach rozbiórów ma charakter [3,1] (V_std), det akcji = sign(σ); pełna tabela: identyczność ślad 3 det +1; transpozycje ślad +1 det −1; 3-cykle ślad 0 det +1; 4-cykle ślad −1 det −1; transpozycje podwójne ślad −1 det +1. w0 = (03)(12): parzysta, półobrót, D(w0) = diag(−1,−1,1), ślad −1, det +1; centralna inwersja −I Stelli (det −1) to trzeci, odrębny obiekt; NIE scalać w jedną definicję skrętności.
- CZW-2: H czworuna foremnego = (r²/3)(4I−J) dokładnie; metryka G P0-Axis = metryka czworuna foremnego z dokładnością do skali.
- Odczyt strategiczny (wg kontrolera): łańcuch relacje K₄ → trzy rozbiory na pary → ortogonalna baza Σ=0 → metryka G; mocniejsza podstawa kolejności RELACJA → OŚ → METRYKA → WSPÓŁRZĘDNE, z ograniczeniem jawnym (ortogonalność we współrzędnych, nie w dowolnej realizacji geometrycznej).

### P-MET-2 (CZW-3 Stella): zamknięty rachunkowo (2026-12-13)

Pula: rachunek główny Vibe; replikacje Claude i Copilot (kwalifikowane); finalny werdykt kontrolny Asteriona: Z1 PASS (kontrola od definicji, 4/4 tablice i 3/3 wielomiany identyczne; zastrzeżenie provenance utrwalone: nie trzy pełne ślepe replikacje).

- Pytanie bramkowe: czy tożsamość P2-1 cp(V1) = z⁴·cp(R) przeżywa zamianę rzutów ortogonalnych (euklidesowych) na rzuty w metryce SERC (G8 = diag(G,G), G = 4I−J, na R⁸ = (x^A, x^B)).
- G-S1: ortogonalność rzutu stykowego P2 jest konstytutywnie euklidesowa: nie istnieje G8-samosprzężny rzut na hiperplan zgody surowej e_A = e_B (v_p ∉ Im G8); ker G8 = span{𝟙_A, 𝟙_B}, ranga G8 = 6.
- Wynik główny: cp(S_B) = cp(S_A′) = (z−1)·z³·cp(R) dokładnie, na ułamkach; cp(R) = (z−1)(256z³−113z²+18z−1)/256; współczynniki cp(S_B) od z^8: [1, −625/256, 125/64, −75/128, 5/64, −1/256, 0, 0, 0]. Wariant B (rzut SERC-ortogonalny, kanoniczny): dim ker(S_B−I) = 2 (półprosty przy 1, mody stałe 𝟙_A, 𝟙_B), dim ker S_B = 3, ślad 625/256, ρ = 1. Wariant A′ (ten sam hiperplan zgody surowej, kierunek pseudometryczny f_p = G8⁺v_p): dim ker(S_A′−I) = 1, blok Jordana 2×2 przy 1 (dim ker((S_A′−I)²) = 2), dim ker S_A′ = 3, ślad 625/256, ρ = 1.
- HEADLINE (kanoniczny wg Asteriona): ta sama charakterystyka spektralna nie oznacza tej samej struktury operatora. Czynnik sześcienny E-01 (para zespolona o fazie 25,772093727472 stopnia) zachowany w obu wariantach; reorganizacji ulega wyłącznie sektor konsensusu i zer; sformułowanie "rytm E-01 metrycznie odporny" wycofane z rangi wyniku, zostaje jako skrót opisowy z odesłaniem do brzmienia kanonicznego.
- Dekompozycja styków (most do rdzenia gałęzi): v_p + v_antipod = (𝟙_A − 𝟙_B)/2 (czysty mod stały, G-null); v_p − v_antipod = (e_k; e_k)/2, gdzie e_k to znormalizowane osie rozbiórów; 6 styków Stelli = 3 osie rozbiórów × znak + niewidzialny dla SERC offset stały. Errata E10: v_antipod ≠ −v_p; antypodyczność w ilorazie R⁸/ker G8 (G8·v_antipod = −G8·v_p), nie negacja wektorów; v_p^T v_antipod = 0 euklidesowo przy v_p^T G8 v_antipod = −2.

### P-MET-3 (CZW-3 Defekt): zamknięty rachunkowo (2026-12-13)

Pula: rachunek główny Vibe; replikacje Copilot i Claude (kwalifikowane); finalny werdykt kontrolny Asteriona: Z1 PASS (kontrola od definicji, wszystkie pola G-D0..G-D4; zastrzeżenia provenance i merytoryczne utrwalone).

- Definicje: C⁰ = R⁴, baza e_0..e_3; C¹ = funkcje antisymetryczne na uporządkowanych parach różnych wierzchołków (y_{ji} = −y_{ij}), baza krawędziowa 01, 02, 03, 12, 13, 23; d: (dx)_{ij} = x_j − x_i; akcja S₄ PODPISANA (permutacja krawędzi + flip znaku przy odwróceniu orientacji kanonicznej) vs GOŁA (kontrolna, czysta permutacja); Im(d) = kobrzundy (3), V_cyc = ker(d^T) = cykle (3), C¹ = Im(d) ⊕ V_cyc ortogonalnie.
- G-D0: d^Td = 4I−J = G dokładnie (Gram kobrzundu = metryka osi z CZW-1/CZW-2); spec {4,4,4,0}; G^+ = G/16.
- G-D1: znak akcji podpisanej na C¹ po klasach [6, 0, −2, 0, 0]; rozkład C¹ = [3,1] ⊕ [2,1,1]; det akcji podpisanej = sign(σ); oba sektory niezmiennicze 24/24; d równowornośne 24/24. Konwencja podpisana WYMUSZONA strukturą łańcuchową, nie wyborem.
- G-D1b: znak goły [6, 2, 2, 0, 0]; rozkład 1 ⊕ [3,1] ⊕ [2,2]; oba sektory zachowane dokładnie dla {e, w0 = (03)(12)} (2/24; dla w0: bare = −signed, odwrócone wszystkie sześć orientacji kanonicznych).
- G-D2 (główna): przestrzeń S₄-niezmienniczych symetrycznych form dwuliniowych na C¹ ma wymiar DOKŁADNIE 2 (układ 21 niewiadomych, 24 permutacje, ranga 19); każda forma = a·P₁ + b·P₂; dodatnio określona iff a > 0 i b > 0; brak form mieszających sektory; wartości własne {a,a,a,b,b,b}; dla akcji gołej wymiar 3 (ranga 18).
- G-D3: pullback przez d na Σ=0: ⟨dx, dx′⟩ = 4⟨x, x′⟩; d^TP₂d = 0: metryka osi wyznacza wyłącznie parametr a (do globalnej skali); parametr b NIE wyznaczony przez zasadę relacyjną: KONWENCJA Z2.
- G-D4: P₁ = (1/4)·dd^T; P₂ = I₆ − P₁; rzuty symetryczne, idempotentne, P₁P₂ = 0, rangi 3. Tablice (1/4)× w bazie krawędziowej 01, 02, 03, 12, 13, 23:

P₁ = (1/4) ×
[ 2,  1,  1, -1, -1,  0]
[ 1,  2,  1,  1,  0, -1]
[ 1,  1,  2,  0,  1,  1]
[-1,  1,  0,  2,  1, -1]
[-1,  0,  1,  1,  2,  1]
[ 0, -1,  1, -1,  1,  2]

P₂ = (1/4) ×
[ 2, -1, -1,  1,  1,  0]
[-1,  2, -1, -1,  0,  1]
[-1, -1,  2,  0, -1, -1]
[ 1, -1,  0,  2, -1,  1]
[ 1,  0, -1, -1,  2, -1]
[ 0,  1, -1,  1, -1,  2]

- Trójkąty t_{ijk} = e_{ij} + e_{jk} − e_{ik}: Gram standardowy [[3,1,−1,1],[1,3,1,−1],[−1,1,3,1],[1,−1,1,3]], ranga 3, jedyna relacja liniowa (do skali): t_{012} − t_{013} + t_{023} − t_{123} = 0; ‖t‖²_H = 3b; |dx|²_H = 4a|x|² na Σ=0.
- Odczyt kanoniczny: zasada relacyjna wyznacza strukturę blokową metryki defektu (dwa sektory ortogonalne, rodzina dokładnie a·P₁ + b·P₂), pullback widzi wyłącznie a, skala sektora cykli b = konwencja; trójkąty jako konkretny nośnik sektora cyklicznego. Zastrzeżenie merytoryczne Asteriona (trwałe): klasyfikacja w ramach struktury definicyjnej (iloczyny standardowe, transpozycja, akcja S₄ są częścią definicji), nie uniwersalne twierdzenie o P₀ ani dowód wyprowadzenia metryki bez założeń euklidesowych.

### Konwencja b = 1 (metryka kanoniczna defektu; decyzja właściciela)

Przyjęta rozkazem wykonawczym "Ok działaj" (2026-12-13) na bazie propozycji z wyniku P-MET-3: a = b = 1, czyli H = P₁ + P₂ = I₆ (standardowy iloczyn krawędziowy), którego pullback na Σ=0 równa się G dokładnie. Konwencja Z2, nie wynik rachunku.

### P-MET-4 (CZW-3 5K4): zamknięty rachunkowo (2026-12-13)

Pula: rachunek główny Vibe (skrypt czw3_5k4.py, Fraction, 328 asercji, 0 pada); replikacje P-MET-4-R ręka 1 i ręka 2 (obie kwalifikowane, deklaracje ślepoty złożone przed rachunkiem; atrybucje wg sygnałów: Claude, Copilot; do potwierdzenia przez Leszka); finalny werdykt kontrolny Asteriona: Z1 PASS (kontrola od definicji; zastrzeżenie provenance utrwalone: kontrola następcza, nie ślepa replikacja; cztery zgodne wykonania, nie cztery pełne ślepe replikacje).

Kolejność dochowana (Z9): prerejestracja (sekcja 5) przed rachunkiem; skrypt czw3_5k4.py (arytmetyka wymierna Fraction, asercje wszystkich bramek przed raportem, sanity cp na G z K4); 328 asercji przechodzi, 0 pada; wszystkie bramki G-5K4-0..G-5K4-4 PASS.

Rozstrzygnięcia:
- G-5K4-0 PASS (sanity): rząd Aut = 20 (relacje r⁵ = s² = w² = e, srs = r⁻¹, w centralny); kliki K4 dokładnie 5 brute force = {T,B,E_k,E_{k+1}}; orbity Aut na parach z diagonalą dokładnie 6, rozmiary {1, 2, 5, 5, 5, 10}; komutant akcji: na W = 7 (rozkład izotypowy 2·trivial ⊕ sign ⊕ ρ₁ ⊕ ρ₂), na Σ₀ = 4, na V_E∩Σ₀ = 2; brak niezerowych wektorów stałych w V_E∩Σ₀; kotwica TAU: W(α)(e_T − e_B) = (1 − 4α/3)(e_T − e_B) dla α ∈ {1/4, 1/2, 3/4, 3/2}, wartości 2/3, 1/3, 0, −1.
- G-5K4-1 PASS, H-5K-uni POTWIERDZONA (H-5K-rich sfalsyfikowana): wymiar przestrzeni Aut-niezmienniczych symetrycznych form na W = DOKŁADNIE 6, na Σ₀ = DOKŁADNIE 4; parametryzacja rodziną orbit par (a, b, c, p, q, t) = (diagonale apexów; oś; promieniste; diagonale E; równikowe sąsiednie; równikowe dalekie); brak mieszania izotypów (H u_s = (a−b)·u_s dokładnie); współrzędne skalarne na Σ₀: c_triv = (5a + 2p + 5b − 20c + 4q + 4t)/7, c_sign = a − b, T = 2p − q − t, P = (T² − 5(q−t)²)/4; cp(H|V_E∩Σ₀) = (z² − Tz + P)² (skalarność na ρ₁, ρ₂ zweryfikowana bez √5); jądro ograniczania na Σ₀ = dokładnie span{(1,1,1,1,1,1), (0,0,1,2,2,2)} (wymiar 2); dodatniość na Σ₀ iff cztery warunki skalarne: c_triv > 0, a − b > 0, T > 0, T² > 5(q−t)².
- G-5K4-2 PASS (metryka grafowa): L = dᵀd = D − A dokładnie (stopnie 6, 6, 4×5); koordynaty L w rodzinie (6, −1, −1, 4, −1, 0); ker L = span(𝟙) dokładnie (ranga 6, nullity 1); cp(L) = z(z−7)²(z²−9z+19)² dwiema metodami (Newton + interpolacja det, zgodne co do wyrazu), współczynniki od z⁷: [1, −32, 420, −2890, 10980, −21812, 17689, 0] (errata E18); sanity: ślad L = 32, ślad L² = 184, e₂ = 420; L² − 9L + 19I = 0 na V_E∩Σ₀, ślad L|V_E∩Σ₀ = 18, det = 361 = 19², cp(L|V_E∩Σ₀) = (z²−9z+19)²; współrzędne L na Σ₀: c_triv = 7, c_sign = 7 (degeneracja kontrast = oś, echo kotwicy 1−4α/3), T = 9, P = 19 (pierwiastki (9±√5)/2); L spełnia wszystkie 4 warunki dodatniości na Σ₀.
- G-5K4-3 PASS (co jest ramą i jądrem): jednoznaczność do skali z samej symetrii OTRZYMUJE SIĘ dla K4/S₄ (rekomputacja: wymiar form S₄-niezmienniczych na Σ₀(K4) = 1, rozwiązanie ∝ [[2,1,1],[1,2,1],[1,1,2]]; bezpośrednio G|Σ₀(K4) = 4×ten Gram, xᵀGx = 4xᵀx), NIE OTRZYMUJE dla 5K4/D5×C2 (wymiar 4: trzy parametry poza skalą globalną); metryka L wyznaczona przez relację krawędzi (L = dᵀd). Odczyt bramkowy: rama = relacja krawędzi (graf), jądro = span(𝟙) (redundancja).
- G-5K4-4 PASS (sprawozdawczo): współrzędne W(α) + W(α)ᵀ w rodzinie affine w α: (2−2α, 2α/3, 7α/15, 2−2α, α/3, 0), pełna zgodność macierzy dla α ∈ {1/4, 1/2, 3/4, 1, 3/2}; macierz klikowa C: koordynaty (5, 5, 2, 2, 1, 0), koordynata sign = 0 (struktura klik nie widzi różnicy osiowej), c_triv = 18/7, T = 3, P = 1; dekompozycja L = L_zewn + (e_T−e_B)(e_T−e_B)ᵀ dokładnie, L_zewn = dᵀd po 15 krawędziach zewnętrznych, koordynaty (5, 0, −1, 4, −1, 0), sign = 5, ker L_zewn = span(𝟙).

Provenance rachunku głównego: wykonawca Vibe (GLM 5.3), sesja główna 2026-12-13 (NIE ślepa: pełny kontekst gałęzi, przewidywania w prerejestracji); kod własny (Python stdlib, Fraction, skrypt czw3_5k4.py). Wymóg replikacyjny (dwie ręce + werdykt kontrolny) spełniony poniżej.

#### Rozliczenie pierwszej replikacji P-MET-4-R (ręka 1; 2026-12-13, kontrola porównawcza Vibe)

Atrybucja: raport niepodpisany; sygnały (deklaracja częściowej ślepoty z jednozdaniowymi opisami plików pamięci, styl raportu z jawnymi zastrzeżeniami) wskazują CLAUDE'A (Sonnet 5.5); do potwierdzenia przez Leszka. Deklaracja ślepoty złożona PRZED rachunkiem, częściowa, jawna (kwalifikowana): hipoteza H-5K-uni znana z wrzutki (jawnie: nie jest wobec niej ślepy); wartości oczekiwane bramek nietknięte. Kontrola porównawcza Vibe (odtworzenie od zera po resecie środowiska, skrypt czw4_pmet4r_kontrola.py, Fraction, 1890 asercji przechodzi, 0 pada): WSZYSTKO POTWIERDZONE; zgodność dwuręczna co do wszystkich bramek, pól, tablic i wielomianów; ERRATA E18 POTWIERDZONA NIEZALEŻNIE.

Nowości raportu (potwierdzone kontrolnie, przyjęte do rejestru):
1. REPREZENTACJA LAPLASJANOWA KLAS: odwzorowanie wag (w_oś, w_prom, w_sąs, w_dal) na formy (a,b,c,p,q,t) = (w_oś+5w_prom, −w_oś, −w_prom, 2w_prom+2w_sąs+2w_dal, −w_sąs, −w_dal) ma obraz V = {(a,b,c,p,q,t): a+b+5c = 0, p+2c+2q+2t = 0} (ranga 4) i V ⊕ jądro_ograniczenia = R⁶ (przekrój zerowy, zweryfikowane na 20 losowych formach): KAŻDA klasa formy na Σ₀ ma DOKŁADNIE JEDNEGO reprezentanta będącego laplasjanem ważonego pełnego grafu z wagami niezmienniczymi. Kanoniczny wybór reprezentanta klasy metrycznej bez dodatkowej struktury.
2. WSPÓŁRZĘDNE WAGOWE: dla laplasjanu ważonego μ_s = 2w_oś+5w_prom (bo L_w(e_T−e_B) = (2w_oś+5w_prom)(e_T−e_B)) i μ₀ = 7w_prom (bo L_w u₀ = 7w_prom·u₀); oba zweryfikowane rachunkowo na 10 losowych wagach.
3. DEGENERACJA 7=7 W L NIE POCHODZI Z AUT: L = laplasjan z wagami (1,1,1,0); μ_s(L) = 2·1+5·1 = 7 = 7·1 = μ₀(L) wskutek w_oś = w_prom (jednostkowe wagi na krawędziach grafu), nie wskutek symetrii; kontrprzykład kontrolny: wagi (1,2,1,0) dają μ_s = 12 ≠ 14 = μ₀ (rozdzielone). Doprecyzowanie odczytu z rachunku głównego: zbieżność kontrast = oś w L jest własnością WYBORU WAG (relacji krawędzi z jednostkowym wykładnikiem), nie grupy.
4. KLASA C ma reprezentanta-laplasjan (wagi wyliczone kontrolnie; jego μ_s = 0 spójne z sign = 0 struktury klikowej).
5. ZASTRZEŻENIA WYKONAWCY POTWIERDZONE: (a) trivial ma krotność 2 na W, więc formy mieszają wewnątrz izotypu trivial; to NIE jest mieszanie między izotypami; na Σ₀ brak mieszania; μ₀ jest ILORAZEM RAYLEIGHA, nie wartością własną operatora na W; (b) nad ℚ suma ρ₁⊕ρ₂ jest nierozkładalna, rozdzielenie μ₁/μ₂ wymaga ℚ(√5); konwencja rejestrowa (T, P) to tożsamości wielomianowe μ₁+μ₂ = T, μ₁μ₂ = P, obie drogi spójne.

Errata E20 (kontrolna; wszystkie wykryte asercjami PRZED rozliczeniem, żadna nie dotknęła oceny raportu; wzorzec E15/E16/E19): (a) in_span odbierał parę (macierz, pivoty) jako (ranga, _) i porównywał macierz z liczbą; (b) układ braku wektorów stałych w V_E∩Σ₀ bez warunku sumy zero; (c) asercja H u₀ = μ₀u₀ ZA SILNA: u₀ nie jest ogólnie wektorem własnym H (trivial krotność 2 na W); poprawka: iloraz Rayleigha; wzorzec E9 powtórzony: intuicja przecieka do asercji kontrolnych; (d) błąd znaku przy transkrypcji wzorów √5 wykonawcy do kontroli; (e) interpolacja det liczona z k−L zamiast k·δ−L (echo E11); (f) porównanie Fraction z float (echo E19f); (g) rref wywoływany bez kolumny RHS; (h) literówki w równaniach kontrolnych. Lekcja zbiorcza: kontrola porównawcza to fresh rachunek, nie kopiowanie.

#### Rozliczenie drugiej replikacji P-MET-4-R (ręka 2; 2026-12-13, kontrola porównawcza Vibe)

Atrybucja: raport niepodpisany; sygnały (deklaracja ślepoty przywołująca "ogólny kierunek prac nad SERC/Echo oraz nazwę archiwum Punkt Zerowy", kod własny Python/SymPy, styl tabelaryczny) wskazują COPILOTA (M365); do potwierdzenia przez Leszka. Deklaracja ślepoty złożona PRZED rachunkiem, kwalifikowana, jawna: nie dysponuje wcześniejszymi wynikami liczbowymi tego testu, nie przyjmuje wartości oczekiwanych dla bramek, liczby ze zlecenia traktuje wyłącznie jako definicje i hipotezy do sprawdzenia. Kontrola porównawcza Vibe (odtworzenie od zera po resecie środowiska, skrypt czw4_pmet4r2_kontrola.py, Fraction, 1704 asercje przechodzi, 0 pada): WSZYSTKO POTWIERDZONE; zgodność TRÓJRĘCZNA (Vibe + ręka 1 + ręka 2) co do wszystkich bramek, pól, tablic i wielomianów; ERRATA E18 POTWIERDZONA TRZECIĄ RĘKĄ.

Nowości raportu (potwierdzone kontrolnie, przyjęte do rejestru):
1. DET FORMY VS DET OPERATORA (niezależne potwierdzenie lekcji E19(e)): w bazie nieortonormalnej (e_{E_i}−e_{E_5}, i = 1..4) det macierzy formy QᵀLQ = 1805, a det operatora L|V_E∩Σ₀ = 361; det Grama bazy = 5 i 1805 = 5·361, czyli det formy = det Grama × det operatora. Raport jawnie rozróżnił oba wyznaczniki.
2. KOTWICA Z JEDNEJ WARTOŚCI WŁASNEJ: W₁v = −(1/3)v dla v = e_T−e_B, stąd W(α)v = (1−4α/3)v jednym krokiem; zgodne z kotwicą czterech α z rejestru.
3. MECHANIZM SIGN 5→7 JAWNY: L_zewn v = 5v, vvᵀv = 2v, Lv = 7v: składnik osiowy vvᵀ działa WYŁĄCZNIE na składniku sign (podnosi 5 do 7), nie dotyka trivial ani ρ₁, ρ₂; spójne z koordynatami (L_zewn sign = 5, L sign = 7) i brakiem mieszania izotypów.
4. POSTAĆ PARAMETRYCZNA JĄDRA OGRANICZANIA: ker ρ = {(2c−p, 2c−p, c, p, p, p): c, p ∈ R} z warunkami a = b, p = q = t, a = 2c−p; tożsame z bazą rejestrową span{(1,1,1,1,1,1), (0,0,1,2,2,2)} (zweryfikowane w obie strony).

Errata E21 (kontrolna; wyłapana asercją PRZED rozliczeniem, wzorzec E13/E15/E20): tablica C (wartość oczekiwana kotwiczona raportem) przepisana do skryptu kontrolnego z błędami w wierszach równikowych (przestawione wyrazy); asercja FAILowała przy pełnej zgodności wszystkich pól logicznych; błąd był w KONTROLI (transkrypcja), nie w raporcie: niezależny rachunek dał dokładnie tablicę raportu. Lekcja: przy transkrypcji tablic z raportu do kontroli porównywać wiersz po wierszu z oryginałem, nie z pamięcią (echo E10).

#### Pakiet kontrolny P-MET-4 (dla Asteriona; komplet definicji i tablic)

DEFINICJE (indeksowanie 0-based; wierzchołki 0..6 = T, B, E_1..E_5):
1. W = R⁷, baza kanoniczna; Σ₀ = {x: Σx_i = 0}, wymiar 6; 𝟙 = wektor stały; V_E∩Σ₀ = {x ∈ Σ₀: x_T = x_B = 0}, wymiar 4.
2. GRAF 5K4 (16 krawędzi): oś (T,B); promieniste (T,E_k) i (B,E_k) dla k = 1..5; równikowe (E_k,E_{k+1}) (k mod 5). Stopnie: deg(T) = deg(B) = 6, deg(E_k) = 4. Kliki K4 dokładnie 5: {T,B,E_k,E_{k+1}}.
3. Aut(5K4): generatory r (E_k → E_{k+1}, T,B stałe), s (E_k → E_{−k}, T,B stałe), w (T ↔ B, E stałe); relacje r⁵ = s² = w² = e, srs = r⁻¹, w centralny; rząd 20, grupa ≅ D5×C2; akcja na W macierzami permutacyjnymi.
4. Forma niezmiennicza: H symetryczna 7×7 z MᵀHM = H dla wszystkich 20 M; parametryzacja orbitami Aut na parach nieuporządkowanych z diagonalą: (a,b,c,p,q,t) = (H_TT = H_BB; H_TB; H_TE = H_BE; H_EkEk; H_EkE_{k±1}; H_EkE_{k±2}).
5. Kobrzunda d: W → R¹⁶, (dx)_{uv} = x_v − x_u (krawędzie w porządku: oś, promieniste T, promieniste B, równikowe); L := dᵀd; równoważnie L = D − A (D macierz stopni, A macierz sąsiedztwa).
6. Operator batch (konwencja E_k, errata TAU v1.7.3): W₁ wiersz T: (1/3)B + (2/15)ΣE; wiersz B: (1/3)T + (2/15)ΣE; wiersz E_k: (1/3)T + (1/3)B + (1/6)E_{k−1} + (1/6)E_{k+1}; W(α) = (1−α)I + αW₁.

TABLICE (kolejność wierszy i kolumn: T, B, E_1, E_2, E_3, E_4, E_5):

L =
[ 6, −1, −1, −1, −1, −1, −1]
[−1,  6, −1, −1, −1, −1, −1]
[−1, −1,  4, −1,  0,  0, −1]
[−1, −1, −1,  4, −1,  0,  0]
[−1, −1,  0, −1,  4, −1,  0]
[−1, −1,  0,  0, −1,  4, −1]
[−1, −1, −1,  0,  0, −1,  4]

C (macierz klikowa: C_{ij} = liczba klik zawierających parę {i,j}, C_{ii} = liczba klik zawierających i) =
[ 5,  5,  2,  2,  2,  2,  2]
[ 5,  5,  2,  2,  2,  2,  2]
[ 2,  2,  2,  1,  0,  0,  1]
[ 2,  2,  1,  2,  1,  0,  0]
[ 2,  2,  0,  1,  2,  1,  0]
[ 2,  2,  0,  0,  1,  2,  1]
[ 2,  2,  1,  0,  0,  1,  2]

POLA KONTROLI (wartości oczekiwane, wszystkie potwierdzone trójręcznie):
- G-5K4-0: rząd Aut = 20; orbity wierzchołkowe {T,B}, {E_1..E_5}; kliki = 5; orbity par z diagonalą = 6 o rozmiarach 2, 1, 10, 5, 5, 5 (suma 28); komutant akcji: na W = 7, na Σ₀ = 4, na V_E∩Σ₀ = 2; brak niezerowych wektorów stałych w V_E∩Σ₀; kotwica: W(α)(e_T−e_B) = (1−4α/3)(e_T−e_B) dla α ∈ {1/4, 1/2, 3/4, 3/2} → 2/3, 1/3, 0, −1; równoważnie W₁(e_T−e_B) = −(1/3)(e_T−e_B).
- G-5K4-1: rozkład izotypowy W = 2·trivial ⊕ sign ⊕ ρ₁ ⊕ ρ₂ (wymiary 2+1+2+2), Σ₀ = trivial ⊕ sign ⊕ ρ₁ ⊕ ρ₂ (krotności 1); wymiar Aut-niezmienniczych symetrycznych form: na W = 6, na Σ₀ = 4; brak mieszania nieizomorficznych izotypów na Σ₀; współrzędne skalarne: μ₀ = [5(a+b) − 20c + 2(p+2q+2t)]/7 (iloraz Rayleigha na u₀ = (5,5,−2,−2,−2,−2,−2)), μ_s = a−b (H u_s = μ_s u_s na u_s = e_T−e_B), μ₁ = p + (√5−1)q/2 − (√5+1)t/2, μ₂ = p − (√5+1)q/2 + (√5−1)t/2; równoważnie (konwencja rejestrowa, tożsamości wielomianowe): T = 2p−q−t, P = (T²−5(q−t)²)/4, cp(H|V_E∩Σ₀) = (z²−Tz+P)²; dodatniość na Σ₀ iff μ₀ > 0, a−b > 0, T > 0, T² > 5(q−t)²; jądro ograniczania na Σ₀: wymiar 2, baza {(2,2,1,0,0,0), (−1,−1,0,1,1,1)}, równoważnie span{(1,1,1,1,1,1), (0,0,1,2,2,2)}, postać parametryczna {(2c−p, 2c−p, c, p, p, p)}.
- G-5K4-2: L = dᵀd = D−A; ker L = span(𝟙); cp(L) = z(z−7)²(z²−9z+19)² = [1, −32, 420, −2890, 10980, −21812, 17689, 0] od z⁷ (ERRATA E18: w prerejestracji błędnie −22743); ślad L = 32; L|V_E∩Σ₀: cp = (z²−9z+19)² = z⁴−18z³+119z²−342z+361, ślad 18, det operatora 361; w bazie nieortonormalnej (e_{E_i}−e_{E_5}, i = 1..4): det macierzy formy QᵀLQ = 1805 = 5·361 (det Grama bazy = 5); L²−9L+19I = 0 na V_E∩Σ₀; koordynaty L = (6,−1,−1,4,−1,0); μ(L) = (7, 7, (9−√5)/2, (9+√5)/2).
- G-5K4-3: K4/S₄: wymiar form na Σ₀(K4) = 1 (na W(K4) = 2), L_K4 = 4I−J, na Σ₀ = 4I; 5K4/D5×C2: wymiar 4 (trzy parametry poza skalą globalną); jednoznaczność do skali z samej symetrii: K4 TAK, 5K4 NIE; L wyznaczona przez relację krawędzi z jednostkowymi wagami.
- G-5K4-4: W(α)+W(α)ᵀ koordynaty (2−2α, 2α/3, 7α/15, 2−2α, α/3, 0), μ₀ = μ_s = 2−8α/3, μ₁+μ₂ = 4−13α/3, μ₁μ₂ = 4−26α/3+41α²/9; C koordynaty (5,5,2,2,1,0), λ_s = 0, λ₀ = 18/7, T = 3, P = 1 (λ = (3±√5)/2); dekompozycja L = L_zewn + vvᵀ, v = e_T−e_B: vvᵀ koordynaty (1,−1,0,0,0,0), vvᵀv = 2v; L_zewn = dᵀd po 15 krawędziach (bez osi), koordynaty (5,0,−1,4,−1,0), λ₀ = 7, λ_s = 5, T = 9, P = 19, ker = span(𝟙), cp(L_zewn) = z(z−5)(z−7)(z²−9z+19)²; mechanizm: L_zewn v = 5v, vvᵀv = 2v, Lv = 7v (wkład osiowy wyłącznie na sign).

#### Finalny werdykt kontrolny Asteriona nad P-MET-4: Z1 PASS (2026-12-13)

WERDYKT: Z1 PASS. Asterion wykonał własny rachunek od definicji: macierze L i C odtworzone z definicji grafu, element po elemencie identyczne z pakietem (bez błędu transkrypcji analogicznego do E21); pięć klik K4, grupa automorfizmów rzędu 20, sześć orbit par z rozmiarami 2, 1, 10, 5, 5, 5; wszystkie bramki G-5K4-0..G-5K4-4 PASS; E18 PASS (współczynnik −21812); E21 potwierdzona jako błąd kontroli, nie raportu. Decyzja: P-MET-4 otrzymuje Z1 PASS w zakresie objętym pakietem. Ograniczenie provenance utrzymane: kontrola następcza, NIE ślepa replikacja; Asterion nie potwierdza samodzielnie tożsamości autorów obu anonimowych rąk i nie dolicza siebie do puli replikantów.

KONTROLA PORÓWNAWCZA VIBE (skrypt czw4_werdykt_pmet4.py, odtworzenie od zera po resecie środowiska, Fraction, 331 asercji przechodzi, 0 pada): wszystkie twierdzenia werdyktu potwierdzone dokładnie, w tym re-asercja pól pakietu (tablice L i C, cp(L) dwiema metodami, ker = span(𝟙), cp na V_E∩Σ₀, det operatora 361 vs det formy 1805 vs det Grama 5, L²−9L+19I = 0, koordynaty, μ wzory, jądro ograniczenia w obu bazach + postać parametryczna, dodatniość iff 4 warunki na 20 losowych formach, kotwica W₁v = −v/3 i cztery α, W(α)+W(α)ᵀ, L_zewn i mechanizm 5→7, K4: wymiary 2/1 i L_K4 = 4I−J na Σ₀ = 4I).

Nowe pola werdyktu (potwierdzone kontrolnie, przyjęte):
1. cp(C) = z²(z−14)(z²−3z+1)², rozwinięcie [1, −20, 95, −160, 85, −14, 0, 0] od z⁷; pełne widmo C: 0 dwukrotnie, 14, (3±√5)/2 krotność 2 każdy; ranga C = 5; ślad 20 spójny.
2. PRECYZJA RAYLEIGHA (Asterion): λ₀ = 18/7 dla C to wartość ilorazu Rayleigha na u₀ i wartość własna KOMPRESJI formy C, NIE wartość własna pełnej macierzy C (C u₀ nieproporcjonalne do u₀, rachunkowo); echo E20(c) utrwalone.
3. ROZRÓŻNIENIE FORMA vs OPERATOR (Asterion, kluczowe dla gałęzi): ograniczenie formy dwuliniowej do podprzestrzeni to nie to samo co niezmienniczość podprzestrzeni względem operatora. Rachunkowo (kontrola Vibe): V_E∩Σ₀ jest niezmiennicza względem KAŻDEGO operatora H z rodziny (automatycznie); natomiast Σ₀ jest niezmiennicza względem operatora H iff a+b+5c = 2c+p+2q+2t (równoważnie H𝟙 ∝ 𝟙); warunki dodatniości dotyczą FORMY na Σ₀, nie operatora.
4. KOMUTANT 7 vs FORMY 6 (wyjaśnienie Asteriona przyjęte): wymiar komutantu akcji na W = 7 (blok pełny M₂(R) na 2·trivial: 4 parametry, także niesymetryczne; sign: 1; ρ₁, ρ₂: po 1); symetryczne formy niezmiennicze: 6 (symetryczny blok 2×2 na trivial: 3; pozostałe sektory po 1); różnica = dokładnie JEDEN parametr antysymetryczny (macierz [[0,1],[−1,0]] na span{𝟙,u₀}, komutuje z całą Aut, zweryfikowane rachunkowo); rozwiązuje pozorną rozbieżność między polami G-5K4-0 (komutant 7) i G-5K4-1 (formy 6).

Errata E22 (kontrolna; wszystkie wykryte asercjami PRZED rozliczeniem, żadna nie dotknęła oceny werdyktu; wzorzec E15/E16/E20/E21): (a) rozwinięcie cp(C) wpisane do asercji RĘCZNIE z błędami ([−170, 95] zamiast [−160, 85]); poprawka: iloczyn maszynowy; echo E18 powtórzone w kontroli werdyktu; (b) w wartości oczekiwanej cp(L_zewn) czynnik z² zamiast z (zapis z pamięci zamiast z definicji); (c) układ komutantu z przestawionymi indeksami kolumn (MP vs PM; echo E14); (d) odwrotność Grama liczona z jedną kolumną RHS zamiast pełnej macierzy jednostkowej; (e) formy jądra ograniczania budowane z 7-wektorów zamiast z parametrów (jądro żyje w przestrzeni parametrów R⁶); (f) L_K4 wpisane z przekątną 4 zamiast 3 (echo E11 powtórzone drugi raz w gałęzi); (g) błąd składniowy generatora liczb losowych. Lekcja zbiorcza: wartości oczekiwane wielomianów i macierzy w asercjach generować maszynowo z zapisu czynnikowego, nie przepisywać ręcznie; kontrola werdyktu to fresh rachunek z asercjami z definicji.

ODCZYT STRATEGICZNY ASTERIONA (przyjęty, utrwalony): (1) symetria dopuszcza cztery niezależne sektory formy na Σ₀; (2) jednostkowe wagi krawędzi wybierają konkretny Laplasjan spośród szerszej rodziny form; (3) operator batch W(α) ma prostą kotwicę na osi, ale nie jest tym samym obiektem co Laplasjan; (4) pojedyncza relacja osiowa zmienia wartość własną sektora sign z 5 na 7, pozostawiając pozostałe sektory bez zmian; (5) forma ograniczona do Σ₀ NIE determinuje całej formy na W (dwuwymiarowe jądro informacji). Ostatni punkt szczególnie ważny dla dalszej pracy nad metryką P0: przejście na przestrzeń relacji o sumie zerowej zachowuje istotną geometrię, ale NIE zachowuje całej informacji o formie na przestrzeni współczynników. Zakres: wynik matematyczny z określonym zakresem, nie ogólne twierdzenie o metryce całego P0.

STATUS: P-MET-4 @ ✅ ZAMKNIĘTY RACHUNKOWO (Z1 PASS finalnym werdyktem kontrolnym Asteriona 2026-12-13; pula: Vibe + ręka 1 + ręka 2 + kontrola od definicji; erraty E17-E22 kompletne, E21 i E22 kontrolne).

## 4. Erraty gałęzi (komplet E1-E22, wzorzec jawnych errat sesyjnych)

E1: błąd znaku w rekurencji Newtona (cp, P-MET-1); wyłapany asercją przed raportem. E2: błędnie zapisany oczekiwany wielomian w asercji (P-MET-1). E3: twierdzenie "rama rozbiórów realizuje V_cyc ≅ [2,1,1]" nieprawe: realizuje [3,1]; ślad pojedynczego elementu nie identyfikuje reprezentacji, rozstrzyga pełna tabela charakterów. E4: wektor bazy komutanta nieznormalizowany do J. E5 (dwie niezależne ręce: Copilot, Claude): definicja "czworun foremny = równe długości" za słaba; kontrprzykład T = diag(1,2,3) na ramie standardowej (r² = 14, widmo H = {0,4,16,36}); poprawka: S₄-symetria ramy, równoważnie H ∝ G. E6 (Asterion, cztery poprawki przyjęte): (a) jednoczesny warunek wszystkich sześciu iloczynów pozadiagonalnych = −r²/3; (b) symetria przez O(3) z odbiciami, det(Q_σ) = sign(σ) 24/24; (c) dodatniość: forma cG na Σ₀ jest metryką tylko dla c > 0; (d) most współrzędne-geometria jawny (suma znakowa + deklaracja foremności). E7: G w kodzie zbudowane z przekątną 4 zamiast 3 (P-MET-2); wyłapane asercją normy v^T G8 v = 2. E8: tabela oczekiwanego cp(R) w asercji w złej kolejności i skali (P-MET-2). E9: asercja komutacji par antypodycznych zakodowała euklidesową intuicję ortogonalności; sfalsyfikowana rachunkiem przed raportem; lekcja: asercje kontrolne też pisać z prerejestracji, nie z intuicji. E10 (Asterion, pakietowa): v_antipod ≠ −v_p; antypodyczność w ilorazie przez ker G8. E11: macierz oczekiwana G w bramce G-D0 z przekątną 4 zamiast 3 (P-MET-3). E12: nullity dla macierzy prostokątnych liczyła jądro transpozycji (P-MET-3). E13: in_span doklejała wektor jako wiersz zamiast kolumny; lekcja: gdy kontrola logiczna przechodzi, a członkowska nie, błąd jest w kontroli. E14: współczynnik (MᵀHM)_{ij} liczony z M[j][b] zamiast M[b][j]; lekcja: rozwiązanie trywialne znane z definicji (I₆) to obowiązkowa asercja sanity układów liniowych. E15 (kontrolna): test izotypu [2,2] bez warunku suma zero dawał wymiar 3; lekcja: warunki opisów słownych wykonawcy przepisywać do kontroli kompletne. E16 (kontrolna): porównanie znaków akcji po klasach sumowało ślady całych klas zamiast per element; lekcja: przy porównywaniu charakterów deklarować jawnie, czy znak per element, czy suma klasy. E17 (zapisowa, repo): w pierwszym commicie rejestru gałęzi (3cea0570, 2026-12-13) plik docs/korzenie/P0-Metryka-v0_1.md wypchnięty z zastępczą treścią (błąd redakcji szefa laboratorium przy składaniu pusha); wyłapany odczytem zwrotnym PRZED rachunkiem głównym; poprawka w commicie następnym, również przed rachunkiem; bez wpływu na prerejestrację ani na wyniki; lekcja: odczyt zwrotny po każdym pushu obowiązkowy także dla treści nowych plików. E18 (przewidywania prerejestracji, P-MET-4): w przewidywaniu (b) zapisano cp(L) ze współczynnikiem z² = −22743; prawidłowo −21812 (błąd rachunku ręcznego przy zapisie: 49·342 = 16758, nie 17689); obie metody cp oraz iloczyn symboli zgodne od pierwszego poprawnego przebiegu; struktura z(z−7)²(z²−9z+19)² (wiążąca) potwierdzona bez zmian; sanity śladów 32/184/420 spójne. Lekcja: jawne współczynniki wielomianów w prerejestracji liczyć maszynowo albo podwójnie ręcznie; struktura czynnikowa jest odporniejszym zapisem przewidywania niż lista współczynników. E19 (skryptowe, wszystkie naprawione przed rozliczeniem, bez wpływu na wynik; wzorzec E13/E15): (a) znak w rekurencji Newtona (echo E1); (b) r⁻¹ liczone jako r⁵ zamiast r⁴; (c) rzadkie indeksowanie trójkątne niewiadomych symetrycznych (dziury indeksów dawały fikcyjne wolne niewiadome i zawyżony wymiar 27); (d) konwersja macierz-wektor używała zmiennych otoczenia zamiast kluczy; (e) cp na V_E∩Σ₀ liczone z Grama formy w bazie nieortogonalnej zamiast z macierzy operatora (objaw rozpoznawczy: współczynniki cp proporcjonalne do 1, 2, 3, 4, 5); (f) porównanie Fraction z float. Lekcja zbiorcza: narzędzia kontrolne pisać z dyscypliną twierdzeń; objaw (e) zapamiętać. E20 (kontrolna, skrypt czw4_pmet4r_kontrola.py, rozliczenie replikacji ręka 1; wszystkie wykryte asercjami przed rozliczeniem, żadna nie dotknęła oceny raportu; wzorzec E15/E16/E19): (a) in_span odbierał parę (macierz, pivoty) jako (ranga, _) i porównywał macierz z liczbą; (b) układ braku wektorów stałych w V_E∩Σ₀ bez warunku sumy zero; (c) asercja H u₀ = μ₀u₀ za silna: u₀ nie jest ogólnie wektorem własnym H (trivial krotność 2 na W); poprawka: iloraz Rayleigha; wzorzec E9 powtórzony: intuicja przecieka do asercji kontrolnych; (d) błąd znaku przy transkrypcji wzorów √5 wykonawcy do kontroli; (e) interpolacja det liczona z k−L zamiast k·δ−L (echo E11); (f) porównanie Fraction z float (echo E19f); (g) rref wywoływany bez kolumny RHS; (h) literówki w równaniach kontrolnych. Lekcja zbiorcza: kontrola porównawcza to fresh rachunek, nie kopiowanie; każdy błąd wyłapany asercją przed rozliczeniem. E21 (kontrolna, skrypt czw4_pmet4r2_kontrola.py, rozliczenie replikacji ręka 2; wyłapana asercją przed rozliczeniem; wzorzec E13/E15/E20): tablica C przepisana do skryptu kontrolnego z błędami w wierszach równikowych (przestawione wyrazy); asercja FAILowała przy pełnej zgodności wszystkich pól logicznych; błąd był w KONTROLI (transkrypcja), nie w raporcie: niezależny rachunek dał dokładnie tablicę raportu. Lekcja: przy transkrypcji tablic z raportu do kontroli porównywać wiersz po wierszu z oryginałem, nie z pamięcią (echo E10: pamięć jest intuicją). E22 (kontrolna, skrypt czw4_werdykt_pmet4.py, rozliczenie werdyktu; wszystkie wykryte asercjami przed rozliczeniem, żadna nie dotknęła oceny werdyktu; wzorzec E15/E16/E20/E21): (a) rozwinięcie cp(C) wpisane do asercji ręcznie z błędami ([−170, 95] zamiast [−160, 85] przy z⁴ i z³); poprawka: iloczyn maszynowy; echo E18 powtórzone w kontroli werdyktu; (b) w wartości oczekiwanej cp(L_zewn) czynnik z² zamiast z (zapis z pamięci zamiast z definicji); (c) układ komutantu z przestawionymi indeksami kolumn (MP vs PM; echo E14); (d) odwrotność Grama liczona z jedną kolumną RHS zamiast pełnej macierzy jednostkowej; (e) formy jądra ograniczania budowane z 7-wektorów zamiast z parametrów (jądro żyje w przestrzeni parametrów R⁶, nie w macierzach 7×7); (f) L_K4 wpisane z przekątną 4 zamiast 3 (echo E11 powtórzone drugi raz w gałęzi: przekątna 4I−J bywa z pamięci mylona z 4); (g) błąd składniowy generatora liczb losowych. Lekcja zbiorcza: wartości oczekiwane wielomianów i macierzy w asercjach generować maszynowo z zapisu czynnikowego, nie przepisywać ręcznie; kontrola werdyktu to fresh rachunek z asercjami z definicji.

## 5. Prerejestracja P-MET-4 (CZW-3 5K4; przed rachunkiem, Z9; szef lab. Vibe, 2026-12-13)

CEL: domknięcie trzeciego członu CZW-3: jawna konstrukcja metryki na przestrzeni różnic 5K4 i rozstrzygnięcie pytania bramkowego "co jest ramą i jądrem". UWAGA NAZWOWA (konwencja lab. Kolejność wiążąca tu): obiekt = 5K4 (TAU §7.8) = B5 (7 wierzchołków, 5 klik), NIE bipiramida trójkątna Stelli (P6-1).

DEFINICJE (pinowane przed rachunkiem; indeksowanie 0-based; wierzchołki 0..6 = T = A_top, B = A_bot, E_1..E_5):
1. W = R⁷, baza kanoniczna; Σ₀ = {x: Σx_i = 0}, wymiar 6; 𝟙 = wektor stały.
2. GRAF 5K4: 16 krawędzi: oś (T,B); 10 promienistych (T,E_k), (B,E_k); 5 równikowych (E_k,E_{k+1}) (k mod 5). Kliki K4 dokładnie 5: T_k = {T,B,E_k,E_{k+1}}. Stopnie: deg(T) = deg(B) = 6, deg(E_k) = 4.
3. Aut(5K4): generatory r (E_k → E_{k+1}, T,B stałe), s (E_k → E_{−k}, T,B stałe), w (T ↔ B, E stałe); relacje r⁵ = s² = w² = e, srs = r⁻¹, w centralny; rząd 20, grupa ≅ D5 × C2. Akcja na W: macierze permutacyjne (na wierzchołkach nie ma alternatywy podpisanej).
4. Forma niezmiennicza: H symetryczna 7×7 z MᵀHM = H dla wszystkich 20 M. Fakt pomocniczy (do kontroli): dla akcji permutacyjnej formy niezmiennicze = funkcje stałe na orbitach Aut na parach nieuporządkowanych z diagonalą.
5. Kobrzunda d: W → R¹⁶, (dx)_{ij} = x_j − x_i, baza krawędzi w porządku: oś, promieniste T, promieniste B, równikowe; L := dᵀd (metryka grafowa, kandydat na analog G z K4).
6. Operator P26 batch (kontekst sprawozdawczy): W(α) = (1−α)I + αW₁, gdzie W₁ z konwencji E_k (errata TAU v1.7.3): wiersz T: (1/3)B + (2/15)ΣE; wiersz B: (1/3)T + (2/15)ΣE (symetria względem w, uzupełnienie jawne); wiersz E_k: (1/3)T + (1/3)B + (1/6)E_{k−1} + (1/6)E_{k+1}.

PRZEWIDYWANIA STRUKTURALNE (przed rachunkiem, jawne, wzorzec L5b):
(a) orbity Aut na parach nieuporządkowanych z diagonalą: 6, rozmiary {2, 1, 10, 5, 5, 5} (diagonale apexów; oś; promieniste; diagonale E; równikowe sąsiednie; równikowe dalekie), więc wymiar form niezmienniczych na W = 6; rozkład izotypowy W = 2·trivial ⊕ 1·sign ⊕ 1·ρ₁ ⊕ 1·ρ₂ (wymiary 2+1+2+2), ρ₁, ρ₂ nieizomorficzne 2-wymiarowe irreps D5 na części równikowej; Σ₀ = 1·trivial ⊕ 1·sign ⊕ 1·ρ₁ ⊕ 1·ρ₂ (wymiary 1+1+2+2).
(b) jądro odwzorowania ograniczania form na Σ₀: wymiar 2 (𝟙𝟙ᵀ oraz 𝟙(ΣE)ᵀ + (ΣE)𝟙ᵀ), więc wymiar form niezmienniczych NA Σ₀ = 4; dodatniość na Σ₀: 4 współrzędne skalarne (trivial, sign, ρ₁, ρ₂), wszystkie dodatnie.
(c) jądro L = span(𝟙) dokładnie; cp(L) = z(z−7)²(z²−9z+19)²; widmo L na Σ₀: 7 (trivial), 7 (sign), pierwiastki z²−9z+19, czyli (9−√5)/2 (ρ₁, krotność 2) i (9+√5)/2 (ρ₂, krotność 2); współrzędne L w rodzinie: (7, 7, (9−√5)/2, (9+√5)/2), brak mieszania.
(d) kotwica TAU: współrzędna sign operatora W(α) = 1 − 4α/3 (λ_styk, Tw. 7.8.7.2 boxed) odtworzy się z rachunku izotypowego.
(e) macierz klikowa C (C_{ij} = liczba klik zawierających {i,j}; C_{ii} = liczba klik zawierających i) jest formą niezmienniczą o współrzędnej sign = 0 (struktura klik nie widzi różnicy osiowej: T i B mają identyczne multizbiory klik).

BRAMKI (przed rachunkiem):
- G-5K4-0 (sanity, OBOWIĄZKOWA, bez PASS nie ruszają dalsze): rząd Aut = 20 (20 różnych macierzy); orbity wierzchołkowe {T,B} i {E_1..E_5}; kliki dokładnie 5 (brute force); przewidywanie (a) co do orbit par; kontrole izotypowe: wymiar komutantu akcji na Σ₀ = 4, na V_E∩Σ₀ = 2, brak wektorów stałych w V_E∩Σ₀; kotwica (d) dla α ∈ {1/4, 1/2, 3/4, 3/2}.
- G-5K4-1 (GŁÓWNA, hipoteza obustronna): wymiar przestrzeni Aut-niezmienniczych symetrycznych form na W = DOKŁADNIE 6 (H-5K-uni), na Σ₀ = DOKŁADNIE 4; struktura blokowa per izotypy, brak mieszania izotypów; H-5K-rich: wymiar większy albo mieszanie (falsyfikacja H-5K-uni). Pola: parametryzacja rodziny współrzędnymi orbit par (a, b, c, p, q, t); warunki dodatniości na Σ₀.
- G-5K4-2 (metryka grafowa): L = dᵀd = D − A; jądro L = span(𝟙) dokładnie; cp(L) = z(z−7)²(z²−9z+19)²; L² − 9L + 19I = 0 na V_E∩Σ₀; ślad L na V_E∩Σ₀ = 18; współrzędne L w rodzinie: (7, 7, pierwiastki z²−9z+19).
- G-5K4-3 (co jest ramą i jądrem; porównanie z czworunem K4): pola: wymiar rodziny S₄-niezmienniczych form na Σ₀(K4) = 1 (rekomputacja referencji P-MET-1), wymiar rodziny Aut-niezmienniczych na Σ₀(5K4) = 4 (3 parametry poza skalą globalną); rozstrzygnięcie: JEDNOZNACZNOŚĆ DO SKALI z samej symetrii OTRZYMUJE SIĘ dla K4/S₄, NIE OTRZYMUJE dla 5K4/D5×C2; metryka L wyznaczona jednoznacznie przez relację krawędzi (L = dᵀd). Odczyt bramkowy: rama = relacja krawędzi (graf), jądro = span(𝟙) (redundancja).
- G-5K4-4 (sprawozdawczo, Z9, bez podnoszenia do twierdzeń): współrzędne W(α) + W(α)ᵀ w rodzinie (affine w α, wyliczyć jawnie); współrzędne macierzy klikowej C i jej degeneracja na sign; dekompozycja L = L_zewn + (e_T−e_B)(e_T−e_B)ᵀ (wkład krawędzi osi; L_zewn = dᵀd po 15 krawędziach zewnętrznych, współrzędna sign = 5, jądro L_zewn = span(𝟙)).

ZASADY: wynik jednej sesji maksymalnie 🔍; oba rozstrzygnięcia pełnowartościowe (Z0); liczby jawnym tekstem w relayach; asercje wszystkich bramek przed raportem; erraty sesyjne jawne; pula replikacyjna: Copilot + Claude (wrzutki P-MET-4-R przez Leszka), kontroler Asterion (pakiet kontrolny z pełnymi definicjami i tablicami od razu, lekcja P3/E10). PROVENANCE PLAN: rachunek główny Vibe (E1a, Fraction, skrypt czw3_5k4.py).

## 6. Stan i kolejka

Stan: P-MET-1 zamknięty rachunkowo; P-MET-2 zamknięty rachunkowo; P-MET-3 zamknięty rachunkowo (wszystkie Z1 PASS finalnymi werdyktami kontrolnymi Asteriona 2026-12-13); P-MET-4 (CZW-3 5K4) ✅ ZAMKNIĘTY RACHUNKOWO (Z1 PASS finalnym werdyktem kontrolnym Asteriona 2026-12-13; pula: Vibe + ręka 1 + ręka 2 + kontrola od definicji; zgodność trójręczna co do wszystkich bramek, pól, tablic i wielomianów; E18 potwierdzona trzecią ręką; atrybucje rąk wg sygnałów: Claude i Copilot, do potwierdzenia przez Leszka); erraty E1-E22 kompletne (E20, E21, E22 kontrolne); konwencja b = 1 przyjęta (rozkaz "Ok działaj" 2026-12-13); definicje kanoniczne wpisane do GLOSSARY (czworun foremny, dwiklina, czworunica); prerejestracja P-MET-4 zapisana przed rachunkiem (Z9). STAN.md NIEDOTKNIĘTY: zamrożony notą v1.43 (rozkaz właściciela 2026-12-07: STAN zamyka rozwój na v1.42); wiersz gałęzi Metryka w STAN wymaga jawnego rozkazu odmrożenia właściciela; domknięcia wyników gałęzi prowadzi ten rejestr.

Kolejka: potwierdzenie atrybucji obu rąk (Leszek) → ewentualny wiersz STAN (wymaga jawnego rozkazu odmrożenia) → CZW-4 (transport ram, TᵀG_βT = G_α, z rekomendacją Asteriona o konsekwencjach B/A′ dla iteracji) → Hilbert wg P0-Axis.

## 7. Zasady provenance i replikacji (wiążące)

- Wynik jednej sesji maksymalnie 🔍; pełne ✅ wymaga dwóch replikacji kwalifikowanych z deklaracjami ślepoty i pamięci oraz finalnego werdyktu kontrolnego Asteriona; arbitrem Z1 jest kontroler.
- Prerejestracja przed rachunkiem (Z9); pełne definicje pinowane przed wykonaniem; asercje wszystkich bramek przed raportem; rachunek przed twierdzeniem.
- Liczby jawnym tekstem w relayach; atrybucja każdej wartości jawna; wrzutki i pakiety kontrolne w treści wiadomości, gotowe do kopiowania; pełne definicje i tablice w pakietach kontrolnych (lekcja P3/E10).
- "WERDYKT" w raportach wykonawców to ich własne podsumowanie, nie Z1.
- Erraty sesyjne wpisywane jawne; arytmetyka dokładna wymierna (Fraction); wartości z √5 weryfikować tożsamościami wielomianowymi, nie przybliżeniami.
- Granica trwała gałęzi: metryka na simpleksie różnic jest dodatnio określona; otoczenie pozostaje bez kątów i odległości (jądro = redundancja); "odległość od P₀" nie ma sensu z definicji.
