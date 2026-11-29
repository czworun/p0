# Rejestr laboratorium P0 Kolejnosc

Wersja: 0.1.2 (dopisek: pula replikacyjna rozszerzona o Gemini, rozkaz Leszka 2026-11-30)
Data otwarcia: 2026-11-29
Szef laboratorium: Vibe (pelnomocnictwo Leszka, rozkaz otwarcia 2026-11-29: "Ty jestes szefem i decydujesz co dalej")
Laboratorium poprzednie: P0 Stella, domkniete 2026-11-29 (rejestr v0.1.58, 14 wynikow, STAN v1.26)
Repo: czworun/p0, main @ 4d030c4e w chwili otwarcia

Lancuch wersji: v0.1 (prerejestracja P26-1, sekcja 1, commit a00b1807) -> v0.1.1 (wynik P26-1, sekcja 2, zalacznik A) -> v0.1.2 (dopisek puli replikacyjnej: Gemini; rozkaz Leszka 2026-11-30).
Poziomy: P26-1 @ 🔍 od 2026-11-29 (sesja otwarcia); ✅ wymaga dwoch replikacji kwalifikowanych (pula: Claude, Copilot, Gemini; rozszerzenie rozkazem Leszka 2026-11-30, DeepSeek i Claude w przerwie; wrzutki P26-1-R dostarczone do relayu 2026-11-30) i finalnego werdyktu kontrolnego Asteriona; STAN i GLOSSARY nietkniete przed werdyktem.
Zaleznosci: P0-TAU v1.7.2 (§7.8, §7.4.6, §10.3), P0-Memory v0.3.7 (§8bis, M16a-R3 jako zlecenie rownolegle), rejestr P0-Stella v0.1.58 (E-01, P6-1, K-1 jako kontekst), metodyka Z0-Z3 i Z9.
Granica trwala: laboratorium bada dynamike modelowa warstwy operatorowej (E1a/E1b). Nie walidacja empiryczna, nie fizyczna dynamika swiata, nie tau_relation. Liczniki STAN bez zmian.

Program laboratorium (kolejnosc przyjeta przez szefa lab. 2026-11-29, na podstawie analizy Asteriona po audycie repo):
1. P26: sekwencyjna dynamika modelu B na 5K4 (TAU §7.8). Cykl glowny.
2. M16a-R3: trzecia niezalezna replikacja z Memory §8bis. Kontrola podstaw, zlecenie rownolegle, wykonawca zewnetrzny (Copilot, sesja slepa, wrzutka przez Leszka).
3. K-2: od pojemnosci do sygnalu (odnoga PO wyniku P26; zakaz arbitralnego nadawania etykiet A/B, obserwabla musi wynikac z relacji).
4. STALK N1: analiza progu |lambda| > 0,95 jako definicji obserwabli (wachy priorytet, bez ponownego otwierania calej linii).
5. Flow, SERC, Axis: zamrozone (Flow: bramka kowariancji §5.5.1; SERC: brak danych zewnetrznych; Axis: nizsza wartosc informacyjna niz P26).

Most strategiczny (wlasny): K-1 pokazal, ze przy skladaniu symultanicznym (wsadowym) zamiana nosnikow jest symetria warstwy operatorowej (cp rowne dla 720/720 porzadkow). P26 to pierwszy test, czy sekwencyjnosc lamie te niezmienniczosc. Jezeli tak: kolejnosc staje sie kandydatem na relacyjna obserwable dla K-2. Jezeli nie: niezmienniczosc cp rozciaga sie z K4 na 5K4 i rosnie jej znaczenie strukturalne. Obie strony hipotez pelnowartosciowe (Z0).

Kolizja notacji 5K4 (odkryta przy otwarciu, jawna): w TAU §7.8 symbol 5K4 oznacza pieciokatna bipiramide zbudowana z piec czworoscianow (7 wierzcholkow, os A_top/A_bot, 5 tetraedrow); w laboratorium Stella (P6-1 ✅) mK4 liczyla wierzcholki i 5K4 byla bipiramida trojkatna (2 kliki). W tym rejestrze obiekt P26 nazywany zawsze "5K4 (TAU §7.8)"; docelowe rozstrzygniecie notacji nalezy do autora (Leszek), do czasu tego rejestru uzywam wylacznie notacji TAU.

## Sekcja 1: Prerejestracja P26-1 (Z9: zapis przed rachunkiem)

### 1.1 Zakres i poziom
E1a: rachunek operatora, arytmetyka wymierna dokladna, dwie niezalezne metody wielomianu charakterystycznego. E1b: przebiegi czasowe jako sprawozdawczo (nie rozstrzygaja bramek). Wnioski ograniczone do warstwy operatorowej modelu B.

### 1.2 Definicje (Z2, jawne)

D-a Obiekt: 5K4 (TAU §7.8). Wierzcholki: A_top, A_bot, E_1, E_2, E_3, E_4, E_5. Symetria D5 (os piata).

D-b Nosnik: przestrzen R^7, wektory kolumnowe. Bazowa kolejnosc wspolrzednych: (A_top, A_bot, E_1, E_2, E_3, E_4, E_5).

D-c Czworosciany: T_k = {A_top, A_bot, E_k, E_{k+1}} dla k = 1..5, indeksy mod 5 (E_6 = E_1, E_0 = E_5). Kazda para (E_k, E_{k+1}) nalezy do dokladnie jednego czworoscianu; A_top i A_bot naleza do wszystkich pieciu; E_k nalezy do dokladnie dwoch (T_{k-1}, T_k).

D-d Operatory wierzcholkowe V_v(alfy): macierz I_7 z wierszem v zastapionym regula exclude-self i usrednieniem po czworosciadach zawierajacych v (model B, wartosci skalarne):
- V_{A_top}, wiersz A_top: nowa wartosc = (1 - alfa) * A_top + (alfa/15) * (5 * A_bot + 2 * suma_k E_k) [wzor verbatim z TAU §7.8.2].
- V_{A_bot}: symetrycznie (zamiana A_top i A_bot).
- V_{E_k}, wiersz E_k: nowa wartosc = (1 - alfa) * E_k + (alfa/6) * (2 * A_top + 2 * A_bot + E_{k-1} + E_{k+1}).
  DOKONCZENIE KONWENCJI ZRODLOWEJ: TAU v1.7.2 podaje wprost tylko wzory dla apexow. Regula E_k zostala dokonczona wg tej samej zasady TAU (exclude-self, usrednienie po czworosiadach zawierajacych wierzcholek: tu T_{k-1} i T_k, po dwoch sasiadach wierzcholkowych na czworoscian). Dokonczenie jest jawne i wymaga potwierdzenia autora (Leszek) przy rozliczeniu. Jezeli autor zdefiniuje inaczej: errata opisowa w sekcji 2 i ponowny rachunek; nie cicha zamiana.

D-e Tryb wsadowy (batch): W(alfa) = macierz 7x7 o siedmiu wierszach jak w D-d, wszystkie aktualizacje liczone ze stanu przed runda (Jacobi).

D-f Tryb sekwencyjny: R_pi(alfa) = V_{v7} * V_{v6} * ... * V_{v1} dla porzadku pi = (v_1, v_2, ..., v_7) bedacego permutacja wierzcholkow. Znaczenie: pierwsza pozycja w pi jest pierwsza stosowana i jest skrajnie prawym czlonem iloczynu (wektory kolumnowe). Kazdy krok Gaussa-Seidela uzywa wartosci aktualnych (swiezych), czyli stanu po poprzednim kroku.

D-g Porzadki badane:
- pi_baz = (A_top, A_bot, E_1, E_2, E_3, E_4, E_5).
- pi_odwr = porzadek odwrotny do pi_baz.
- 7 przesuniec cyklicznych pi_baz.
- pelny przelot: wszystkie 7! = 5040 permutacji.

D-h Zakres parametru: alfa w {1/4, 1/2, 3/4, 1, 5/4, 3/2, 7/4}. Wybor przed rachunkiem: 1/4..5/4 siatka wewnatrz regime styku stabilnego, 3/2 = granica krytyczna styku (TAU §7.8.7), 7/4 = sonda poza granica. Przelot 5040 wykonywany przy alfa = 1/2 i alfa = 1. Postac symboliczna w alfa: tylko dla pi_baz i pi_odwr, sprawozdawczo.

D-i Konwencje zapisu: cp(M) = det(zI - M); rho(M) = promien spektralny (numerycznie, Durand-Kerner z kontrola na reprezentantach klas); alfa pisane w rachunku jako wymiarne ulamki; macierze w pelnym zapisie w zalacznikach.

D-j Grupa Aut(5K4): permutacje siedmiu wierzcholkow zachowujace rodzine {T_1..T_5}. Oczekiwanie strukturalne: S2 (zamiana apexow) x D5 (symetrie piatakatu rownika), rzad 20. Wyliczenie i weryfikacja w G-P26.2.

### 1.3 Przewidywania strukturalne przed rachunkiem (kontrolne, z dowodem elementarnym)

PS-1: det(V_v(alfa)) = 1 - alfa dla kazdego wierzcholka v (V_v = I z wierszem v zastapionym; minory (v,u) dla u roznych od v maja wiersz zerowy; det = wpis przekatni). Stadia: det(R_pi(alfa)) = (1 - alfa)^7 dla kazdego pi, niezaleznie od porzadku. Predykcja kontrolna, nie zalozenie.

PS-2: kazdy V_v ma sumy wierszy 1, wiec R_pi * wektor jedynek = wektor jedynek: konsensus jest punktem stalym kazdego porzadku, lambda = 1 w widmie kazdego R_pi.

PS-3: domkniecie rodziny {V_v} pod sprzezeniami Aut: P_g * V_v * P_g^{-1} = V_{g(v)}. Przewidywanie z symetrii definicji D-d; jawna kontrola numeryczna dla generatorow Aut przed rachunkiem glownym. Konsekwencja: cp(R_pi) = cp(R_{g o pi}) i klasy cp sa sumami orbit Aut.

### 1.4 Bramki (ustalone przed rachunkiem)

G-P26.0 (sanity batch; bez pozytywu rachunki sekwencyjne nie ruszaja):
(i) krotnosc lambda = 1 w cp(W) dokladnie 1 dla alfa w {1/4, 1/2, 3/4, 1, 5/4};
(ii) wektor (1, -1, 0, 0, 0, 0, 0) jest wektorem wlasnym W z wartoscia wlasna dokladnie 1 - 4*alfa/3 (Tw. 7.8.7.2);
(iii) podprzestrzen p0_styk = {A_top = A_bot} jest niezmiennicza pod W, wymiar 6;
(iv) sumy wierszy W = 1.

G-P26.1 (asercje konstrukcyjne, w kodzie):
(i) sumy wierszy R_pi = 1 dla kazdego pi;
(ii) det(R_pi) = (1 - alfa)^7 dla kazdego pi (PS-1);
(iii) ASERCJA KIERUNKU PORZADKU (lekcja P6): kierunek skladania weryfikowany dwiema metodami na porzadku referencyjnym: numerycznie krok po kroku (R_pi * x rowne sekwencyjnemu stosowaniu V) oraz kontrola, ze odwrotna konwencja iloczynu daje INNA macierz dla porzadku niepalindromicznego;
(iv) PS-3 dla generatorow Aut.

G-P26.2 (pytanie glowne): czy cp(R_pi) zalezy od pi?
H-P26a: cp(R_pi) niezalezne od pi (echo K-1: niezmienniczosc wobec porzadku przetrwalaby przejscie ze skladania symultanicznego K4 na skladanie sekwencyjne 5K4).
H-P26b: cp(R_pi) zalezy od pi.
Rachunek: przelot 5040 przy alfa = 1/2 i alfa = 1; liczba klas cp, rozmiary klas, reprezentanci; relacja do orbit Aut (oczekiwane 252 orbity, rzad 20); rola pozycji apexow (klasy porzadkow pi vs g o pi dla g zamieniajacego apexy); raport dim ker(R_pi - I) per klasa.

G-P26.3 (most do Tw. 7.4.6, ten sam typ pytania co w E-01):
H-P26c: W(alfa) = (1/5040) * suma_pi R_pi(alfa) jako macierze (usrednienie po wszystkich porzadkach odtwarza operator wsadowy; analog Tw. 7.4.6 dla K_n).
H-P26c' (kontrola ostrajsza): W(alfa) = (1/7) * suma po 7 przesunieciach cyklicznych pi_baz.
H-P26d, H-P26d': zaprzeczenia (nierownosc).

G-P26.4 (styk sekwencyjny):
Obserwabla: d_pi = R_pi * (e_top - e_bot).
H-P26e: d_pi = (1 - 4*alfa/3) * (e_top - e_bot) dokladnie, dla kazdego pi (mnoznik zaniku roznicy osiowej niezmienniczy wobec sekwencyjnosci).
H-P26f: nie (raport: rzut na kierunek osiowy, skladniki nierownikowe, norma; zaleznosc od wzajemnej pozycji apexow w pi).

G-P26.5 (promien i prog): pelne widmo W(alfa) i R_{pi_baz}(alfa) dla alfa z D-h; rho(W), rho(R_{pi_baz}); ponadto max po klasach cp rho(R_pi) dla alfa z {1/4, 1/2, 3/4, 1, 5/4} (budzet: po reprezentantach klas, nie po 5040). Pytania: dla ktorych alfa rho > 1; czy istnieje pi takie, ze rho(R_pi) > 1 przy alfa, dla ktorych rho(W) <= 1. Jawnie: NIE zakladamy 3/2 jako granicy stabilnosci calosci (adnotacja GPT do Tw. 7.8.7.2: c_m = 4/3 dotyczy wylacznie moda osiowego); prog rho <= 1 to prob, nie twierdzenie.

G-P26.6 (falsyfikacja i Z9): rozstrzygniecia H-P26a/b, c/d, c'/d', e/f raportowane bez rozbioru post-hoc; obserwacje po wyniku oznaczane jako sprawozdawcze; erraty sesyjne jawne.

G-P26.7 (pokwitania Z3): tablice referencyjne W(1/2) i R_{pi_baz}(1/2) wymiernie, wiersz po wierszu (zalacznik A); identyfikatory commitow v0.1 (preregistracja) i v0.1.1 (wynik).

### 1.5 Metodyka rachunku
Arytmetyka wymierna (Fraction) od definicji D-d do wynikow bramek. Dwie dokladne metody cp: Faddeev-LeVerrier oraz Newton ze sladow poteg na macierzach calkowitych po skalowaniu (konwencja z E-01); rozbieznosc metod = STOP przed publikacja. Dla przelotu 5040: metoda glowna Newton; druga metoda na reprezentantach klas. rho numerycznie (Durand-Kerner). Asercje strukturalne w kodzie (sumy wierszy, det, kierunek porzadku, PS-3); blad asercji = STOP (lekcja P6).

### 1.6 Provenance (plan, dla sekcji 2)
Wykonawca: Vibe (szef lab., model GLM, Mistral AI). Sesja nowa 2026-11-29 (watek otwarcia laboratorium). Kod wlasny, wspoldzielenie: brak. Dostep do wynikow wczesniejszych: przekazowka p0-kolejnosc (fakty zrodlowe TAU §7.8 i Memory §8bis odczytane verbatim z repo), rejestry P0-Stella (E-01, P6-1, K-1) jako kontekst metodologiczny. Wspolpraca: M16a-R3 zlecane rownolegle przez Leszka (Copilot, sesja slepa), nie blokuje P26-1. Status po sesji: maksymalnie 🔍; ✅ wymaga dwoch replikacji kwalifikowanych (pula: Claude, Copilot) i finalnego werdyktu kontrolnego Asteriona.

*Rejestr zapisany przed rachunkiem (Z9). Nastepny commit: sekcja 2, wynik P26-1.*

## Sekcja 2: Wynik P26-1 (rachunek glowny, 2026-11-29)

### 2.0 Kontekst wykonania
Prerejestracja (sekcja 1) wypchnieta PRZED rachunkiem: commit a00b1807 (2026-11-29T21:54Z). Rachunek wykonany w tej samej sesji otwarcia. Srodowisko: Python stdlib, arytmetyka wymierna dokladna (Fraction) od definicji do wynikow; dwie metody cp (Faddeev-LeVerrier + Newton ze sladow poteg na macierzach calkowitych po skalowaniu, konwencja E-01); zgodnosc metod potwierdzona na W, R_baz, R_odwr przy kazdym alfa z D-h oraz na wszystkich 10 reprezentantach klas w obu przelotach. rho numerycznie (Durand-Kerner); krotnosci wartosci wlasnych 1 oraz 1/3 sprawdzone dokladnie sytetycznym dzieleniem wielomianow wymiernych. Asercje w kodzie (sumy wierszy, det, kierunek porzadku, PS-3): wszystkie pozytywne; blad asercji zatrzymalby publikacje, nie wystapil. DOKONCZENIE KONWENCJI E_k (D-d) uzyte dokladnie w tej postaci; do potwierdzenia przez autora.

### 2.1 G-P26.0 (sanity batch): POZYTYW 4/4
Dla alfa w {1/4, 1/2, 3/4, 1, 5/4}:
(i) krotnosc lambda = 1 w cp(W) dokladnie 1 (echo Tw. 7.8.7.1);
(ii) (1, -1, 0, 0, 0, 0, 0) wektorem wlasnym W z wartoscia 1 - 4*alfa/3 (wartosci: 2/3, 1/3, 0, -1/3, -2/3) (Tw. 7.8.7.2);
(iii) p0_styk niezmiennicza pod W, wymiar 6;
(iv) sumy wierszy W = 1.

### 2.2 G-P26.1 (asercje konstrukcyjne): POZYTYW 4/4
(i) sumy wierszy R_pi = 1 dla kazdego pi (asercja w petli przelotu);
(ii) det(R_pi) = (1 - alfa)^7 dla kazdego pi (PS-1 potwierdzone, asercja w petli, oba przeloty);
(iii) kierunek porzadku: R_pi * x rowne sekwencyjnemu stosowaniu krok po kroku; odwrotna konwencja iloczynu daje INNA macierz dla pi_baz;
(iv) PS-3 dla generatorow Aut pozytywne; |Aut(5K4)| = 20 = S2 x D5, zachowanie rodziny {T_k} sprawdzone dla wszystkich 20 elementow.

### 2.3 G-P26.2 (pytanie glowne): H-P26b ROZSTRZYGNIETA NA KORZYSC ZALEZNOSCI OD PORZADKU
cp(R_pi) zalezy od pi. Pelny przelot 5040 przy alfa = 1/2 i alfa = 1: dokladnie 10 klas cp, rozmiary (malejaco): 1120, 840, 840, 700, 560, 420, 140, 140, 140, 140. Reprezentanci (wspolrzedne: 0 = A_top, 1 = A_bot, 2..6 = E_1..E_5), z krotnosciami:
(0,1,2,3,5,4,6) 1120; (0,2,1,3,4,6,5) 840; (0,2,3,5,1,4,6) 840; (0,2,1,3,5,4,6) 700; (0,2,3,1,4,6,5) 560; (0,1,2,3,4,6,5) 420; (0,1,2,3,4,5,6) 140; (0,2,1,3,4,5,6) 140; (0,2,3,1,4,5,6) 140; (0,2,3,1,6,5,4) 140.

Struktura symetrii klas:
- 252 orbity Aut (rzad 20, dzialanie wolne); kazda klasa cp jest suma calych orbit Aut (PS-3 potwierdzone na calym przelocie, rowniez dla zamiany apexow).
- cp stala na przesunieciach cyklicznych porzadku (0/5040 naruszen; z tw. cp(XY) = cp(YX) dla macierzy 7x7) oraz, empirycznie, na odwroceniu porzadku (5040/5040).
- K = <przesuniecia cykliczne> x <Aut>: rzad 140, dokladnie 36 orbit K; klasy cp sa zbiorami orbit K, po [8, 6, 6, 5, 4, 3, 1, 1, 1, 1] orbit K na klase (suma 36).
- pozycje apexow NIE wyznaczaja klasy: wsrod 10 reprezentantow sa 3 klasy z apexami na pozycjach (0,1), po 3 klasy z (0,2) i (0,3), 1 z (0,4);
- dim ker(R_pi - I) = 1 dla kazdej klasy: pelny konsensus jedynym punktem stalym kazdego porzadku;
- druga metoda cp zgodna na wszystkich reprezentantach.

Odczyt strategiczny (most do K-2): sekwencyjnosc LAMIE niezmienniczosc widm wzgledem porzadku ustalona w E-01 (24/24 porzadkow na K4) i K-1 (720/720, skladanie symultaniczne). Na 5K4 (stopnie niejednorodne: apex w 5 czworoscianach, E_k w 2) niezmienniczosc peka: 10 klas. Kolejnosc staje sie kandydatem na relacyjna obserwable. Jednoczesnie, w obrebie klasy cp porzadki maja identyczne widmo, ale rozne rzuty osiowe (2 wartosci c_pi na klase, patrz 2.5): widmo nie wyznacza obserwabli stykowej.

### 2.4 G-P26.3 (most do Tw. 7.4.6): H-P26d i H-P26d' ROZSTRZYGNIETE; most NIE przechodzi
W(alfa) rozne od (1/5040) * suma_pi R_pi (alfy 1/2 i 1) oraz rozne od (1/7) * sredniej po przesunieciach cyklicznych. Max odchylenie wpisu sredniej pelnej od W przy alfa = 1/2: 328507891/7054387200 ~ 0,0466 (pozycja (A_top, A_top)). Tw. 7.4.6 (Jacobi = symetryzacja GS na K_n) nie rozszerza sie na 5K4: jednorodnosc stopni K_n jest istotna.

### 2.5 G-P26.4 (styk sekwencyjny): H-P26f ROZSTRZYGNIETA; H-P26e odrzucona
d_pi = R_pi * (e_top - e_bot) nigdy nie rowna sie (1 - 4*alfa/3) * (e_top - e_bot): 0/5040 porzadkow przy alfa = 1/2 i przy alfa = 1 (i 0/5040 we wszystkich kontrolach rozszerzonych). Przy alfa = 1/2 rzut osiowy c_pi przyjmuje dokladnie 13 wartosci, wszystkie w przedziale (1/3, 0,41): minimum 7/18 ~ 0,3889 (1440 porzadkow, m.in. pi_baz), maksimum 2290057/5598720 ~ 0,4091 (20 porzadkow). Wszystkie c_pi > 1/3 = mnoznik batchowy: w badanym punkcie sekwencyjnosc ZAWSZE spowalnia zanik roznicy osiowej wzgledem trybu wsadowego. c_pi zalezy nie tylko od pozycji apexow (20 z 42 par pozycji daje wiecej niz jedna wartosc). Krotnosc wartosci 1/3 (= 1 - 4*alfa/3 przy alfa = 1/2) w cp(W): dokladnie 2 (wektor osiowy oraz (1, 1, -1, -1, -1, -1, -1), kombinacja antysymetryczna w bloku trywialnym dekompozycji D5); w cp(R_baz): 0, wartosc wlasna 1 - 4*alfa/3 znika ze widma porzadku bazowego. Obserwacja sprawozdawcza: R_baz lamie niezmienniczosc p0_styk: (1,1,0,0,0,0,0) -> (2/3, 11/18, 23/108, ...), A_top' rozne od A_bot' (batch: obie 2/3).
Wniosek: mnoznik zaniku roznicy osiowej 1 - 4*alfa/3 (Tw. 7.8.7.2) jest wlasnoscia trybu WSADOWEGO; w trybie sekwencyjnym zanik roznicy osiowej jest wolniejszy i zalezy od porzadku. Adnotacja GPT o zakresie twierdzenia potwierdzona rachunkowo.

### 2.6 G-P26.5 (promien i prog): sekwencyjnosc nie gorsza od batch; przy 7/4 wyraznie lepsza
Dekompozycja D5 widma W (potwierdzona rachunkiem, przyklad alfa = 1/2: 1; 1/3 x 2; 0,5515 x 2; 0,3652 x 2): {1; 1 - 4*alfa/3 krotnosc 2; 1 - alfa*(13 - sqrt(5))/12 krotnosc 2; 1 - alfa*(13 + sqrt(5))/12 krotnosc 2}. Progi batch: os |1 - 4*alfa/3| > 1 dla alfa > 3/2 (zgodnie z TAU), rownik |1 - alfa*(13 + sqrt(5))/12| > 1 dla alfa > 24/(13 + sqrt(5)) ~ 1,575. W badanej siatce: rho(W) = 1 dla alfa w {1/4, 1/2, 3/4, 1, 5/4, 3/2}, rho(W)(7/4) = 4/3 > 1 (marginalnie: rownik przy 7/4 daje 1,222).
rho(R_pi) (numerycznie, DK): 1 dla kazdej z 10 klas przy kazdym alfa z D-h, w tym alfa = 7/4, gdzie batch przekracza prog. Odpowiedz na pytanie bramki: NIE istnieje pi z rho(R_pi) > 1 przy zadnym badanym alfa, dla ktorych rho(W) <= 1; zaden porzadek nie destabilizuje tam, gdzie batch jest stabilny, a przy 7/4 wszystkie porzadki sekwencyjne utrzymuja prog rho <= 1 wobec niestabilnego batchu. Widma R_pi zawieraja pary sprzezone zespolone (np. R_baz(1/2): 0,5386 +- 0,0230i): sekwencyjnosc lamie rzeczywistosc widma (brak komutacji z odbiciami D5). Uwaga metodologiczna: rho DK numeryczne (dokladnosc ~1e-6); krotnosci 1 i 1/3 dokladnie; nie badano alfa > 7/4.

### 2.7 G-P26.6 (Z9): rozstrzygniecia bez rozbioru post-hoc
Rozstrzygniecia: G-P26.0 pozytyw 4/4; G-P26.1 pozytyw 4/4; G-P26.2: H-P26b; G-P26.3: H-P26d i H-P26d'; G-P26.4: H-P26f; G-P26.5: brak porzadku destabilizujacego, dominacja sekwencyjna przy 7/4. Obserwacje sprawozdawcze (po wyniku): (1) podzial na 10 klas identyczny przy alfa w {1/3, 1/2, 1, 3/2, 2, 7/4} (kontrole rozszerzone); (2) cp(R_baz) = cp(R_odwr) symbolicznie w alfa (wielomiany wspolczynnikow, stopnie do 42): odwrocenie porzadku bazowego nie zmienia widma; (3) E1b: 30 rund od x0 = (3,-5,7,11,-2,13,-17), alfa = 1/2: wariancja odchylenia od sredniej 4,12e-14 (batch) vs 1,77e-14 (sekwencyjny pi_baz).
Erraty sesyjne (jawne): (E1) pierwotna wersja metody FL liczyla slad M_k zamiast A*M_k; wykryte kontrola krzyzowa z metoda Newton przy pierwszym rachunku (W, alfa = 1/4), poprawione przed uzyciem w jakimkolwiek wyniku; przelot 5040 liczony metoda Newton (nie dotknieta). (E2) funkcja porownania wielomianow symbolicznych uznawala liste zer dluzsza za rozna od [0]; skutkowalo falszywym zapisem roboczym "cp(R_baz) rozne od cp(R_odwr)"; po poprawce: rowne (obserwacja 2). (E3) konwencja zapisu pliku bez ogonkow (dyscyplina sesyjna); tresc bez zmian, do normalizacji przez autora przy najblizszej edycji, niepilne.

### 2.8 G-P26.7 (pokwitania)
Tablice referencyjne: zalacznik A. Identyfikatory: prerejestracja v0.1 = commit a00b1807; wynik v0.1.1 = commit niniejszy. Skrypty sesyjne (p26.py, p26_verify.py, p26_v6fix.py) w archiwum sesji szefa lab., nie w repo (repo trzyma dokumenty, nie kod; wzorzec domowy).

### 2.9 Provenance
Wykonawca: Vibe (szef laboratorium, model GLM, Mistral AI). Sesja: nowa, 2026-11-29, watek otwarcia laboratorium. Kod: wlasny (Python stdlib), wspoldzielenie: brak. Dostep do wynikow wczesniejszych: przekazowka p0-kolejnosc (fakty zrodlowe TAU §7.8 i Memory §8bis odczytane verbatim z repo przed prerejestracja); rejestry P0-Stella (E-01, P6-1, K-1) jako kontekst metodologiczny. Asercja wplywu porzadku (rygor M16a): porzadki niepalindromiczne daja rozne macierze (pozytywna). Status: P26-1 @ 🔍. Droga do ✅: dwie replikacje kwalifikowane (pula: Claude, Copilot; odrębne deklaracje slepoty i pamieci) + finalny werdykt kontrolny Asteriona; STAN i GLOSSARY nietkniete przed werdyktem.

## Zalacznik A: tablice referencyjne (G-P26.7)

Kolejnosc wspolrzednych: (A_top, A_bot, E_1, E_2, E_3, E_4, E_5). Wpis (i, j) = wplyw wspolrzednej j na nowa wspolrzedna i (wektory kolumnowe).

W(1/2):
- A_top: 1/2, 1/6, 1/15, 1/15, 1/15, 1/15, 1/15
- A_bot: 1/6, 1/2, 1/15, 1/15, 1/15, 1/15, 1/15
- E_1: 1/6, 1/6, 1/2, 1/12, 0, 0, 1/12
- E_2: 1/6, 1/6, 1/12, 1/2, 1/12, 0, 0
- E_3: 1/6, 1/6, 0, 1/12, 1/2, 1/12, 0
- E_4: 1/6, 1/6, 0, 0, 1/12, 1/2, 1/12
- E_5: 1/6, 1/6, 1/12, 0, 0, 1/12, 1/2

R_baz(1/2), pi_baz = (A_top, A_bot, E_1, E_2, E_3, E_4, E_5):
- A_top: 1/2, 1/6, 1/15, 1/15, 1/15, 1/15, 1/15
- A_bot: 1/12, 19/36, 7/90, 7/90, 7/90, 7/90, 7/90
- E_1: 7/72, 25/216, 283/540, 29/270, 13/540, 13/540, 29/270
- E_2: 91/864, 325/2592, 439/6480, 1727/3240, 709/6480, 169/6480, 107/3240
- E_3: 1099/10368, 3925/31104, 2311/77760, 2663/38880, 41461/77760, 8521/77760, 1043/38880
- E_4: 13195/124416, 47125/373248, 4955/186624, 2779/93312, 12785/186624, 99509/186624, 10231/93312
- E_5: 170443/1492992, 608725/4478976, 783367/11197440, 198791/5598720, 355957/11197440, 789577/11197440, 3035411/5598720

*Sekcja 2 i zalacznik A zapisane po rachunku (Z9 zachowane: sekcja 1 = commit a00b1807 przed rachunkiem). Wynik sesji otwarcia laboratorium.*
