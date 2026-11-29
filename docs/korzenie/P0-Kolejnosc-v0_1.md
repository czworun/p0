# Rejestr laboratorium P0 Kolejnosc

Wersja: 0.1 (prerejestracja P26-1)
Data otwarcia: 2026-11-29
Szef laboratorium: Vibe (pelnomocnictwo Leszka, rozkaz otwarcia 2026-11-29: "Ty jestes szefem i decydujesz co dalej")
Laboratorium poprzednie: P0 Stella, domkniete 2026-11-29 (rejestr v0.1.58, 14 wynikow, STAN v1.26)
Repo: czworun/p0, main @ 4d030c4e w chwili otwarcia

Lancuch wersji: v0.1 (prerejestracja P26-1, sekcja 1).
Poziomy: P26-1 @ maks. 🔍 od dnia wyniku; ✅ wymaga dwoch replikacji kwalifikowanych i finalnego werdyktu kontrolnego Asteriona; STAN i GLOSSARY nietkniete przed werdyktem.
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
E1a: rachunek operatora, arytmetyka wymierna dokladna, dwie niezalezne metody wielomianu charakterystycznego. E1b: przebiegi czasowe jako sprawozdawcze (nie rozstrzygaja bramek). Wnioski ograniczone do warstwy operatorowej modelu B.

### 1.2 Definicje (Z2, jawne)

D-a Obiekt: 5K4 (TAU §7.8). Wierzcholki: A_top, A_bot, E_1, E_2, E_3, E_4, E_5. Symetria D5 (os piata).

D-b Nosnik: przestrzen R^7, wektory kolumnowe. Bazowa kolejnosc wspolrzednych: (A_top, A_bot, E_1, E_2, E_3, E_4, E_5).

D-c Czworosciany: T_k = {A_top, A_bot, E_k, E_{k+1}} dla k = 1..5, indeksy mod 5 (E_6 = E_1, E_0 = E_5). Kazda para (E_k, E_{k+1}) nalezy do dokladnie jednego czworoscianu; A_top i A_bot naleza do wszystkich pieciu; E_k nalezy do dokladnie dwoch (T_{k-1}, T_k).

D-d Operatory wierzcholkowe V_v(alfy): macierz I_7 z wierszem v zastapionym regula exclude-self i usrednieniem po czworosciadach zawierajacych v (model B, wartosci skalarne):
- V_{A_top}, wiersz A_top: nowa wartosc = (1 - alfa) * A_top + (alfa/15) * (5 * A_bot + 2 * suma_k E_k) [wzor verbatim z TAU §7.8.2].
- V_{A_bot}: symetrycznie (zamiana A_top i A_bot).
- V_{E_k}, wiersz E_k: nowa wartosc = (1 - alfa) * E_k + (alfa/6) * (2 * A_top + 2 * A_bot + E_{k-1} + E_{k+1}).
  DOKONCZENIE KONWENCJI ZRODLOWEJ: TAU v1.7.2 podaje wprost tylko wzory dla apexow. Regula E_k zostala dokonczona wg tej samej zasady TAU (exclude-self, usrednienie po czworosciadach zawierajacych wierzcholek: tu T_{k-1} i T_k, po dwoch sasiadach wierzcholkowych na czworoscian). Dokonczenie jest jawne i wymaga potwierdzenia autora (Leszek) przy rozliczeniu. Jezeli autor zdefiniuje inaczej: errata opisowa w sekcji 2 i ponowny rachunek; nie cicha zamiana.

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
