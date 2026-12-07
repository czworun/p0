# Dowód 1 (L-CPST): rewersja zachowuje wielomian charakterystyczny

Wersja: v0.2 (2026-12-07: werdykt kontrolny Asteriona po live-audycie pliku: podtrzymanie ZALICZENIA w E1a, dodatkowa kontrola dokładna; errata D1.1 brzmienia kroku 4; poprzednie: v0.1 2026-12-07 z erratą redakcyjną diakrytyków, treść matematyczna bez zmian)
Gałąź dowodowa P₀: pozycja 1 (nowa linia dokumentów docs/dowody; rozkaz Leszka Papiernika 2026-12-07)
Status twierdzenia: ✅ (poziom E1a; pełny cykl protokołu: prerejestracja Z9, rachunek główny, pula Z1 2/2 z nadmiarem, kontrkontrola szefa, finalny werdykt kontrolny Asteriona 2026-12-06; podtrzymany live-audycją pliku i dodatkową kontrolą dokładną Asteriona 2026-12-07)
Podstawa (SSOT): rejestr laboratorium P0-Kolejność (docs/korzenie/P0-Kolejnosc-v0_1.md), sekcja 28 (definicje, tezy T1-T7, szkielet dowodu, kontrola szefa, granice), dopiski 3.118-3.127, załączniki AD/AE/AF; rejestr zamrożony na v0.1.139 (dop. 3.127: werdykt), nota zamrożenia v0.1.140 (dop. 3.128); STAN v1.42 (nota zamrożenia v1.43). Rejestr i STAN pozostają podstawą i historią; ta gałąź rozwija się bez ich powiększania.
Konwencja znaków (Z2, jawna): polszczyzna z diakrytykami, zero em-dash (styl plików warsztatu: STAN, GLOSSARY, INDEKS, traktat), minus U+2212, indeksy górne i ¼ dopuszczalne; kotwice podawane wg wersji i dopiska rejestru.

## 1. Twierdzenie

Model: para K₄ stelli octangula (dwie połówki stelli: para czworościanów przenikających się przez −I) z sześcioma stykami. Aktualizacje wierzchołkowe sekwencyjne: M_m = identyczność z wierszem m równym ¼·1; runda połówki R_a = M_{a3}·M_{a2}·M_{a1}·M_{a0} w porządku a. Styki O1..O6 = ((0,1),(2,3)), ((2,3),(0,1)), ((0,2),(1,3)), ((1,3),(0,2)), ((0,3),(1,2)), ((1,2),(0,3)); W_p = I − v_p·v_pᵀ z v_p = ½·(+para A, −para B); kompresja C = W₆···W₁; przeplot T_π = diag(R_a, R_b); obserwowany operator S_π = C·T_π; 576 par (a, b) × 70 przeplotów = 40320 porządków π. [Kotwica: rejestr, sekcja 28.1 i Załącznik AE.2; definicje samowystarczalne tam.]

Twierdzenie (L-CPST): cp(S_rev(π)) = cp(S_π) dla wszystkich 40320 porządków. Równość nie pochodzi z podobieństwa całych operatorów (tego podobieństwa brak: forma pośrednicząca jest osobliwa). Treść mechanizmu: rewersja zachowuje wielomian charakterystyczny dlatego, że osobliwa forma przeplatacza przenosi problem na iloraz, na którym rewersja staje się sprzężeniem względem tej formy.

## 2. Dowód (proza; kroki z kotwicami w sekcji 28)

Krok 1 (lemat czynnikowy, T3): dla m = 0..3 zachodzi M_mᵀ·Z = Z·M_{3−m}, gdzie Z = J − 4·P_w, a P_w to permutacja połówkowa (P_w·e_m = e_{3−m}). Tożsamość jest regułą lokalną pojedynczego operatora: obie strony równe jawnemu wzorowi (5/4)·J − 4·P_w − e_m·1ᵀ − 1·e_{3−m}ᵀ + 4·e_m·e_{3−m}ᵀ. Rewersja nie jest własnością sprawdzaną per przypadek: wynika z reguły lokalnej.

Krok 2 (poziom porządku półki i most H, T4): iloczyn tożsamości po czynnikach daje R_aᵀ·Z = Z·R_{w.a.w} dla wszystkich 24 porządków a; most H (H·H = I, H·Z = −Z; jawnie: przy podstawieniu dowolnej macierzy X za H tożsamość nie zachodzi ogólnie) daje (H·R_a·H − R_a)ᵀ·Z = 0 dla wszystkich 24 a.

Krok 3 (kompresja, T1-T2): C jest rzutem rangi 4 (C = Fi·Psi z jawnymi odwzorowaniami Fi, Psi w 28.2); dla S_pair = C·diag(R_a, R_b) zachodzi cp(S_pair) = z⁴·cp(M(a,b)) przy M(a,b) = (H·R_a·H + R_b)/2 (faktoryzacja rangi C i tożsamość Sylvestera). Obserwable 8-wymiarowe redukują się do operatora 4-wymiarowego; cztery zera pochodzą z rangi C.

Krok 4 (poziom ρ, T7): sprzężenie dokładne P_a⁻¹·Mbar(a,b)·P_a = N(ρ) przy ρ = P_a⁻¹·P_b i Mbar(a,b) = (R_a + R_b)/2; przy tym cp(M(a,b)) = cp(Mbar(a,b)), bo (M − Mbar)ᵀ·Z = 0: oba operatory indukują ten sam operator na ilorazie oraz mają wspólną wartość 1 na span(1). Rewersja porządku: ρ(rev) = P_w·ρ·P_w = w.ρ.w.

Krok 5 (iloraz i podobieństwo, T5-T6): Z symetryczna, ranga 3, ker Z = span(1); N(ρ)·1 = 1, więc prosta stała 1 jest wspólną linią niezmienniczą. Na ilorazie Q = R⁴/span(1) forma indukowana przez Z (w rejestrze: Zbar) jest niezdegenerowana, a operatory obniżone spełniają [N(w.ρ.w)] = Zbar⁻¹·[N(ρ)]ᵀ·Zbar: rewersja jest sprzężeniem względem formy na ilorazie. Trzy wartości własne poza span(1) równe z podobieństwa ilorazowego, czwarta (= 1) wspólna: cp(N(w.ρ.w)) = cp(N(ρ)) bez transferu całego widma i bez rozbioru krotności; struktury Jordana i pełne widma nie są objęte twierdzeniem.

Krok 6 (wniosek): cp(S_rev(π)) = z⁴·cp(N(w.ρ.w)) = z⁴·cp(N(ρ)) = cp(S_π) dla wszystkich 40320 porządków. Reconfirmacja liczbowa (24/576/40320) jest testem zgodności implementacji z twierdzeniem, nie samodzielnym dowodem ogólnym [rejestr 28.3, werdykt W2].

Zestawienie: cztery lokalne tożsamości czynnikowe (krok 1) wznoszą się na tożsamość poziomu półki (krok 2), most H przenosi ją na pary, kompresja C redukuje obserwable cp do operatora 4×4 (krok 3), sprzężenie dokładne spina ją z poziomem ρ (krok 4), a zamknięciem jest podobieństwo ilorazowe względem osobliwej formy Z o jądrze równym wspólnej linii niezmienniczej (krok 5). Jądro Z = span(1) nie jest pominiętą przeszkodą: jest powodem przejścia na iloraz [werdykt W2].

## 3. Kontrole liczbowe (świadkowie, nie dowód)

576/576 par (kierunek dwiema metodami), 40320/40320 przeplotów (włókna 576×70), 24 ρ / 12 klas cp, SANITY cp(R) = z⁴ − 369/256·z³ + 131/256·z² − 19/256·z + 1/256. Pełny rozkład kontroli: rejestr 28.4 (rachunek szefa od definicji) oraz kontrole raportów 3.122-3.125.

## 4. Pula Z1, konwergencja, erraty (ślad audytowy)

Typ A (definicje + forma Z + lemat czynnikowy podane): dwie ręce zgodne: Claude (dop. 3.122), Copilot (dop. 3.123; kod przepisany i uruchomiony u szefa 1:1). Typ B (ślepy test wymuszenia, świeże sesje bez rdzenia A): dwie ręce: Claude (dop. 3.124: przeplatacz G₄ = I − J/4, rzutnik C, rozkład K + H), Copilot (dop. 3.125: redukcja E·F do K, forma G = (4I − J)/3 = (4/3)·G₄, ta sama prosta). Konwergencja szkieletu wymuszenia: przestrzeń form przeplatacza ma wymiar 1; osobliwość dokładnie na wspólnej prostej stałej; konieczność przejścia na iloraz; rewersja jako sprzężenie względem indukowanej formy na ilorazie. Drogi komplementarne (rzutnik 8-wymiarowy wobec redukcji do przestrzeni 4-wymiarowej i formy na ilorazie): zgodność nie jest powtórzeniem tego samego przepisu; K Copilota = B(a,b) oryginalnego dokumentu odtworzone ślepo. Odmowy zadania B w sesjach typu A prawidłowe (ochrona ślepoty) [werdykt W1].

Erraty utrzymane jako ślad audytowy (nie sprowadzone do ogólnego „bez wpływu”): E-X.1 (fałszywa równość permutacyjna usunięta z prozy; nie może pozostać w tekście dowodu), E-Y.1 i E-Y.2 (błędy implementacji kontroli szefa, wykryte i poprawione przed przyjęciem wyników; E-Y.2 dotyczył reprezentacji ilorazu: poprawna realizacja to projekcja wzdłuż L, nie restrykcja do sum-zero), erraty wykonawców (dop. 3.123, 3.124), errata zleceniodawcy AE.4 (bramka „12 klas {ρ, ρ⁻¹}” nieprecyzyjna).

## 5. Werdykt, granice, pytanie otwarte

Finalny werdykt kontrolny Asteriona (2026-12-06, dop. 3.127): ZALICZONY w zakresie E1a, W1-W4 pozytywne, bez dodatkowej replikacji. Nota proweniencji (utrzymana jawna): Asterion nie wykonał live-audytu plików pod SHA w tej turze (odczyt repo 404); werdykt rozlicza kompletny raport Załącznika AF i wcześniejszą kontrolę szkieletu (dop. 3.119); rola jurora, nie trzecia replikacja.

Granice: potwierdzony lemat algebraiczny dla dokładnie zdefiniowanego modelu pary K₄ stelli octangula; nie potwierdzenie empiryczne, nie wynik o dynamice fizycznego świata; liczniki empiryczne warsztatu (1/8, 0/8) bez zmian; nie twierdzenie uniwersalne o dowolnych formach osobliwych; nie dowód zachowania pełnego widma w silniejszym sensie; obserwable poza cp (w, orbita O_h, multizbiory) oraz porządki styków (K-2-2) i przeploty mieszane (K-2-4/5) poza zakresem; uogólnienie poza stellę nieudowodnione i niezlecane. Fakt rachunkowy rewersji (G-LC2.3, L-CYC-2 ✅) i ten dowód mechanizmu pozostają osobnymi obiektami epistemicznymi [rejestr 28.5].

Pytanie badawcze (otwarte, niezależne): kiedy osobliwa forma dwuliniowa o jądrze równym wspólnej podprzestrzeni niezmienniczej zachowuje pełny wielomian charakterystyczny na przestrzeni wyjściowej? Ten dowód pokazuje jeden konkretny mechanizm; warunki konieczne i wystarczające dla ogólnej klasy pozostają otwarte [dop. 3.119, werdykt W4].

## 6. Karta dowodowa

Rejestr: sekcja 28 (28.1 definicje, 28.2 tezy T1-T7, 28.3 szkielet dowodu, 28.4 kontrola szefa, 28.5 status i granice); dopiski 3.118-3.127; załączniki AD (zadanie typu A), AE (zadanie typu B), AF (wrzutka werdyktowa); rejestr zamrożony: v0.1.140 (dop. 3.128: nota zamrożenia, rozkaz Leszka 2026-12-07). STAN: v1.42 (wpis L-CPST), nota zamrożenia v1.43. GLOSSARY: wiersz L-CPST, wiersz mechanizmu osobliwej formy i rewersji (W3), wiersz gałęzi dowodowej. INDEKS: odsyłacz do gałęzi dowodowej. Werdykt kontrolny po live-audycie pliku: sekcja 7 niniejszego dokumentu (v0.2, 2026-12-07). Liczby kontrolne: 576/576, 40320/40320, włókna 70, 24 ρ / 12 cp.

## 7. Werdykt kontrolny po live-audycie pliku (Asterion, 2026-12-07; naniesiony w v0.2)

Kontroler przeczytał ten plik bezpośrednio w repozytorium (odczyt udany; w odróżnieniu od tury werdyktu rejestrowego z notą proweniencji o braku live-audytu, dop. 3.127) i wykonał dodatkową kontrolę rachunkową kluczowych elementów dowodu w arytmetyce dokładnej na ułamkach, bez przybliżeń zmiennoprzecinkowych: lemat czynnikowy 4/4; rewersja 24/24; konstrukcja C z sześciu jawnie podanych styków: dokładnie rzutnik rangi 4, zgodny z postacią blokową używaną w dowodzie (kompresja zweryfikowana konstrukcyjnie, nie tylko symbolicznie); relacja ilorazowa 24/24; równość wielomianów charakterystycznych par połówkowych 576/576. Werdykt: PODTRZYMANIE ZALICZENIA w zakresie E1a (algebra modelowa pary K₄ stelli octangula; bez walidacji empirycznej i bez uogólnienia na dowolne osobliwe formy). Nota proweniencji: kontrole zadeklarowane przez kontrolera w relayu (kod poza relayem); wszystkie liczby zgodne z kontrolami szefa i puli Z1 z cyklu rejestrowego (dop. 3.118-3.125), żadnej nowej rozbieżności.

Uwagi kontrolera przyjęte:
1. (Krok 3) Dokument odwołuje się do pełnych definicji Fi i Psi w sekcji 28.2 rejestru: przyjęte jako celowa architektura zwięzłego dowodu (rozkaz właściciela: dowód zwięzły z odsyłaczami do sekcji 28 i załącznika AF); zamrożenie rejestru stabilizuje kotwice. Granica jawna: dokument nie jest całkowicie samowystarczalny bez rejestru.
2. (Krok 4) Errata D1.1: brzmienie „oba operatory mają ten sam operator sprzężony na ilorazie” zastąpione przez „oba operatory indukują ten sam operator na ilorazie” (precyzyjniejsze; nie sugeruje dodatkowej operacji sprzężenia). Nanesione w v0.2; poprzednie brzmienie utrzymane w historii wersji.

Obserwacja metodologiczna kontrolera (zapisana sprawozdawczo, bez podnoszenia statusu i bez uogólnień): L-CPST nie jest tylko kolejnym potwierdzeniem niezmiennika; pokazuje konkretny sposób, w jaki utrata nieosobliwości formy nie musi oznaczać utraty informacji potrzebnej do zachowania wielomianu charakterystycznego: wspólna linia niezmiennicza pozwala przeprowadzić redukcję, a właściwa struktura ilorazu odzyskuje relację podobieństwa. Nie zamyka to ogólnego pytania o osobliwe formy (pytanie badawcze z dop. 3.119 pozostaje otwarte i niezależne); daje ścisły przykład mechanizmu, na którym można budować dalsze twierdzenia.
