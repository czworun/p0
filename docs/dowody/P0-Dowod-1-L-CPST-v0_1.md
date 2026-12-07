# Dowod 1 (L-CPST): rewersja zachowuje wielomian charakterystyczny

Wersja: v0.1 (2026-12-07)
Galaz dowodowa P0: pozycja 1 (nowa linia dokumentow docs/dowody; rozkaz Leszka Papiernika 2026-12-07)
Status twierdzenia: ✅ (poziom E1a; pelny cykl protokolu: prerejestracja Z9, rachunek glowny, pula Z1 2/2 z nadmiarem, kontrkontrola szefa, finalny werdykt kontrolny Asteriona 2026-12-06)
Podstawa (SSOT): rejestr laboratorium P0-Kolejnosc (docs/korzenie/P0-Kolejnosc-v0_1.md), sekcja 28 (definicje, tezy T1-T7, szkielet dowodu, kontrola szefa, granice), dopiski 3.118-3.127, zalaczniki AD/AE/AF; rejestr zamrozony na v0.1.139 (dop. 3.127: werdykt), nota zamrozenia v0.1.140 (dop. 3.128); STAN v1.42 (nota zamrozenia v1.43). Rejestr i STAN pozostaja podstawa i historia; ta galaz rozwija sie bez ich powiekszania.
Konwencja znakow (Z2, jawna): polszczyzna, zero em-dash (styl plikow warsztatu), minus U+2212 dopuszczalny. Kotwice podawane wg wersji i dopiska rejestru.

## 1. Twierdzenie

Model: para K4 stelli octangula (dwie polowki stelli: para czworoscianow przenikajacych sie przez −I) z szescioma stykami. Aktualizacje wierzcholkowe sekwencyjne: M_m = identycznosc z wierszem m rownym 1/4·1; runda polowki R_a = M_{a3}·M_{a2}·M_{a1}·M_{a0} w porzadku a. Styki O1..O6 = ((0,1),(2,3)), ((2,3),(0,1)), ((0,2),(1,3)), ((1,3),(0,2)), ((0,3),(1,2)), ((1,2),(0,3)); W_p = I − v_p·v_pᵀ z v_p = 1/2·(+para A, −para B); kompresja C = W6·...·W1; przeplot T_pi = diag(R_a, R_b); obserwowany operator S_pi = C·T_pi; 576 par (a, b) × 70 przeplotow = 40320 porzadkow pi. [Kotwica: rejestr, sekcja 28.1 i Zalacznik AE.2; definicje samowystarczalne tam.]

Twierdzenie (L-CPST): cp(S_rev(pi)) = cp(S_pi) dla wszystkich 40320 porzadkow. Rownosc nie pochodzi z podobienstwa calych operatorow (tego podobienstwa brak: forma posredniczaca jest osobliwa). Tresc mechanizmu: rewersja zachowuje wielomian charakterystyczny dlatego, ze osobliwa forma przeplatacza przenosi problem na iloraz, na ktorym rewersja staje sie sprzezeniem wzgledem tej formy.

## 2. Dowod (proza; kroki z kotwicami w sekcji 28)

Krok 1 (lemat czynnikowy, T3): dla m = 0..3 zachodzi M_mᵀ·Z = Z·M_{3−m}, gdzie Z = J − 4·P_w, a P_w to permutacja polowkowa (P_w·e_m = e_{3−m}). Tozsamosc jest regula lokalna pojedynczego operatora: obie strony rowne jawnemu wzorowi (5/4)·J − 4·P_w − e_m·1ᵀ − 1·e_{3−m}ᵀ + 4·e_m·e_{3−m}ᵀ. Rewersja nie jest wlasnoscia sprawdzana per przypadek: wynika z reguly lokalnej.

Krok 2 (poziom porzadku polki i most H, T4): iloczyn tozsamosci po czynnikach daje R_aᵀ·Z = Z·R_{w.a.w} dla wszystkich 24 porzadkow a; most H (H·H = I, H·Z = −Z; jawnie: przy podstawieniu dowolnej macierzy X za H tozsamosc nie zachodzi ogolnie) daje (H·R_a·H − R_a)ᵀ·Z = 0 dla wszystkich 24 a.

Krok 3 (kompresja, T1-T2): C jest rzutem rangi 4 (C = Fi·Psi z jawnymi odwzorowaniami Fi, Psi); dla S_pair = C·diag(R_a, R_b) zachodzi cp(S_pair) = z⁴·cp(M(a,b)) przy M(a,b) = (H·R_a·H + R_b)/2 (faktoryzacja rangi C i tozsamosc Sylvestera). Obserwable 8-wymiarowe redukuja sie do operatora 4-wymiarowego; cztery zera pochodza z rangi C.

Krok 4 (poziom rho, T7): sprzezenie dokladne P_a⁻¹·Mbar(a,b)·P_a = N(rho) przy rho = P_a⁻¹·P_b i Mbar(a,b) = (R_a + R_b)/2; przy tym cp(M(a,b)) = cp(Mbar(a,b)), bo (M − Mbar)ᵀ·Z = 0: oba operatory maja ten sam operator sprzezony na ilorazie i wspolna wartosc 1 na span(1). Rewersja porzadku: rho(rev) = P_w·rho·P_w = w.rho.w.

Krok 5 (iloraz i podobienstwo, T5-T6): Z symetryczna, ranga 3, ker Z = span(1); N(rho)·1 = 1, wiec prosta stala 1 jest wspolna linia niezmiennicza. Na ilorazie Q = R⁴/span(1) forma indukowana Zbar jest niezdegenerowana, a operatory obnizone spelniaja [N(w.rho.w)] = Zbar⁻¹·[N(rho)]ᵀ·Zbar: rewersja jest sprzezeniem wzgledem formy na ilorazie. Trzy wartosci wlasne poza span(1) rowne z podobienstwa ilorazowego, czwarta (= 1) wspolna: cp(N(w.rho.w)) = cp(N(rho)) bez transferu calego widma i bez rozbioru krotnosci; struktury Jordany i pelne widma nie sa objete twierdzeniem.

Krok 6 (wniosek): cp(S_rev(pi)) = z⁴·cp(N(w.rho.w)) = z⁴·cp(N(rho)) = cp(S_pi) dla wszystkich 40320 porzadkow. Reconfirmacja liczbowych (24/576/40320) jest testem zgodnosci implementacji z twierdzeniem, nie samodzielnym dowodem ogolnym [rejestr 28.3, werdykt W2].

Zestawienie: cztery lokalne tozsamosci czynnikowe (krok 1) wznosza sie na tozsamosc poziomu polki (krok 2), most H przenosi ja na pary, kompresja C redukuje obserwable cp do operatora 4×4 (krok 3), sprzezenie dokladne spina ja z poziomem rho (krok 4), a zamknieciem jest podobienstwo ilorazowe wzgledem osobliwej formy Z o jadrze rownym wspolnej linii niezmienniczej (krok 5). Jadro Z = span(1) nie jest pominieta przeszkoda: jest powodem przejscia na iloraz [werdykt W2].

## 3. Kontrole liczbowe (swiadkowie, nie dowod)

576/576 par (kierunek dwiema metodami), 40320/40320 przeplotow (wlokna 576×70), 24 rho / 12 klas cp, SANITY cp(R) = z⁴ − 369/256·z³ + 131/256·z² − 19/256·z + 1/256. Pelny rozklad kontroli: rejestr 28.4 (rachunek szefa od definicji) oraz kontrole raportow 3.122-3.125.

## 4. Pula Z1, konwergencja, erraty (slad audytowy)

Typ A (definicje + forma Z + lemat czynnikowy podane): dwie rece zgodne: Claude (dop. 3.122), Copilot (dop. 3.123; kod przepisany i uruchomiony u szefa 1:1). Typ B (slepy test wymuszenia, swieze sesje bez rdzenia A): dwie rece: Claude (dop. 3.124: przeplatacz G4 = I − J/4, rzutnik C, rozklad K + H), Copilot (dop. 3.125: redukcja E·F do K, forma G = (4I − J)/3 = (4/3)·G4, ta sama prosta). Konwergencja szkieletu wymuszenia: przestrzen form przeplatacza ma wymiar 1; osobliwosc dokladnie na wspolnej prostej stalej; koniecznosc przejscia na iloraz; rewersja jako sprzezenie wzgledem indukowanej formy na ilorazie. Drogi komplementarne (rzutnik 8-wymiarowy wzgledem redukcji do przestrzeni 4-wymiarowej i formy na ilorazie): zgodnosc nie jest powtorezeniem tego samego przepisu; K Copilota = B(a,b) oryginalnego dokumentu odtworzone slepo. Odmowy zadania B w sesjach typu A prawidlowe (ochrona slepoty) [werdykt W1].

Erraty utrzymane jako slad audytowy (nie sprowadzone do ogolnego „bez wplywu”): E-X.1 (falszywa rownosc permutacyjna usunieta z prozy; nie moze pozostac w tekscie dowodu), E-Y.1 i E-Y.2 (bledy implementacji kontroli szefa, wykryte i poprawione przed przyjeciem wynikow; E-Y.2 dotyczyl reprezentacji ilorazu: poprawna realizacja to projekcja wzdluz L, nie restrykcja do sum-zero), erraty wykonawcow (dop. 3.123, 3.124), errata zleceniodawcy AE.4 (bramka „12 klas {rho, rho⁻¹}” nieprecyzyjna).

## 5. Werdykt, granice, pytanie otwarte

Finalny werdykt kontrolny Asteriona (2026-12-06, dop. 3.127): ZALICZONY w zakresie E1a, W1-W4 pozytywne, bez dodatkowej replikacji. Nota proweniencji (utrzymana jawna): Asterion nie wykonal live-audytu plikow pod SHA w tej turze (odczyt repo 404); werdykt rozlicza kompletny raport Zalacznika AF i wczesniejsza kontrolke szkieletu (dop. 3.119); rola jurora, nie trzecia replikacja.

Granice: potwierdzony lemat algebraiczny dla dokladnie zdefiniowanego modelu pary K4 stelli octangula; nie potwierdzenie empiryczne, nie wynik o dynamice fizycznego swiata; liczniki empiryczne warsztatu (1/8, 0/8) bez zmian; nie twierdzenie uniwersalne o dowolnych formach osobliwych; nie dowod zachowania pelnego widma w silniejszym sensie; obserwable poza cp (w, orbita O_h, multizbiory) oraz porzadki stykow (K-2-2) i przeploty mieszane (K-2-4/5) poza zakresem; uogolnienie poza stelle nieudowodnione i niezlecane. Fakt rachunkowy rewersji (G-LC2.3, L-CYC-2 ✅) i ten dowod mechanizmu pozostaja osobnymi obiektami epistemicznymi [rejestr 28.5].

Pytanie badawcze (otwarte, niezalezne): kiedy osobliwa forma dwuliniowa o jadrze rownym wspolnej podprzestrzeni niezmienniczej zachowuje pelny wielomian charakterystyczny na przestrzeni wyjsciowej? Ten dowod pokazuje jeden konkretny mechanizm; warunki konieczne i wystarczajace dla ogolnej klasy pozostaja otwarte [dop. 3.119, werdykt W4].

## 6. Karta dowodowa

Rejestr: sekcja 28 (28.1 definicje, 28.2 tezy T1-T7, 28.3 szkielet dowodu, 28.4 kontrola szefa, 28.5 status i granice); dopiski 3.118-3.127; zalaczniki AD (zadanie typu A), AE (zadanie typu B), AF (wrzutka werdyktowa); rejestr zamrozony: v0.1.140 (dop. 3.128: nota zamrozenia, rozkaz Leszka 2026-12-07). STAN: v1.42 (wpis L-CPST), nota zamrozenia v1.43. GLOSSARY: wiersz L-CPST, wiersz mechanizmu osobliwej formy i rewersji (W3), wiersz galezi dowodowej. INDEKS: odsylacz do galezi dowodowej. Liczby kontrolne: 576/576, 40320/40320, wlokna 70, 24 rho / 12 cp.
