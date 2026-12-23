# Dowód 7 (L-COX): wielomian charakterystyczny rundy sekwencyjnej zależy od porządku tylko przez klasę toryczną orientacji acyklicznej grafu

Wersja: v0.1 (2026-12-23; pierwszy zapis; autor: Claude)
Status: 🔍. Dowód prozą i jedna kontrola rachunkowa (sekcja 5). Do ✅ wg Z1 brakuje niezależnej drugiej ręki i werdyktu kontrolnego.
Nowość: brak roszczenia. To zastosowanie znanej kombinatoryki elementów Coxetera i orientacji acyklicznych (sekcja 7) do operatorów warsztatu.
Konwencja (Z2): wektory kolumnowe; pierwszy stosowany operator stoi w iloczynie skrajnie po prawej; cp(M) = det(z·I − M).

## 1. Model

G = (V, Γ) to graf prosty o n wierzchołkach. K to rzeczywista macierz n × n, dla której K_ij = K_ji = 0, gdy i ≠ j oraz {i, j} nie jest krawędzią. Nie zakłada się symetrii ani odwracalności K.

Krok w węźle i: A_i = I − e_i·e_iᵀ·K. Porządek π = (π₁, ..., π_n) to permutacja V. Runda: R_π = A_{π_n}···A_{π₁}.

Orientacja ω(π): krawędź {i, j} skierowana od i do j, gdy i występuje w π przed j. Jest acykliczna.

Przerzut: zamiana źródła (wszystkie krawędzie wychodzą) w ujście przez odwrócenie wszystkich krawędzi przy tym wierzchołku. Klasa toryczna [ω] to klasa równoważności generowana przez przerzuty. κ(G) oznacza liczbę tych klas.

## 2. Twierdzenie

(A) Jeżeli ω(π) = ω(σ), to R_π = R_σ.
(B) Jeżeli ω(π) i ω(σ) należą do tej samej klasy torycznej, to cp(R_π) = cp(R_σ).
(C) Liczba różnych cp(R_π) po wszystkich porządkach nie przekracza κ(G).
(D) Jeżeli G jest lasem, cp(R_π) nie zależy od π.
(E) Niech Aut(G, K) to permutacje g spełniające K_{g(i)g(j)} = K_ij. Wtedy cp(R_{gπ}) = cp(R_π). Jeżeli dodatkowo K = C·S, gdzie C jest diagonalna odwracalna, a S symetryczna, to cp(R_rev(π)) = cp(R_π). Liczba różnych cp nie przekracza więc liczby orbit klas torycznych pod działaniem Aut(G, K) i odwrócenia wszystkich krawędzi.

## 3. Dowód

(A) Dla i ≠ j:
A_i·A_j = I − e_i·e_iᵀ·K − e_j·e_jᵀ·K + K_ij·e_i·e_jᵀ·K.
Jeżeli {i, j} nie jest krawędzią, to K_ij = K_ji = 0, więc A_i·A_j = A_j·A_i. Porządki o tej samej orientacji są rozszerzeniami liniowymi tego samego porządku częściowego. Dwa takie rozszerzenia można przeprowadzić jedno w drugie zamianami sąsiednich elementów nieporównywalnych. Sąsiednie elementy nieporównywalne nie są połączone krawędzią (inaczej krawędź ustalałaby ich kolejność), więc każda zamiana zachowuje R.

(B) Wystarczy jeden przerzut. Niech v będzie źródłem ω. Istnieje porządek π o orientacji ω zaczynający się od v, a na mocy (A) można wziąć właśnie jego. Wtedy R_π = X·A_v, gdzie X jest iloczynem pozostałych kroków. Porządek σ, w którym v przeniesiono na koniec, daje R_σ = A_v·X, a ω(σ) powstaje z ω przez przerzut v. Dla macierzy kwadratowych cp(X·Y) = cp(Y·X), również gdy są osobliwe. Przerzut odwrotny (ujście w źródło) wynika z tej samej równości czytanej od prawej do lewej.

(C) Wynika z (A) i (B).

(D) Dla lasu κ(G) = 1 (sekcja 7: κ(G) = T_G(1, 0), a wielomian Tutte'a lasu to x^|Γ|).

(E) Dla macierzy permutacji P odpowiadającej g ∈ Aut(G, K) zachodzi P·A_i·P⁻¹ = A_{g(i)}, więc R_{gπ} = P·R_π·P⁻¹. Dla rewersji: z K = C·S wynika A_iᵀ·S = S·A_i (obie strony równe S − C_ii·s_i·s_iᵀ, gdzie s_i to i-ta kolumna S). Stąd R_πᵀ·S = S·R_rev(π). Dla S odwracalnej macierze R_πᵀ i R_rev(π) są podobne. Dla S osobliwej bierze się S + t·I: współczynniki cp są wielomianami w t, równymi dla prawie wszystkich t, więc także dla t = 0. To jest treść L-REV i L-CPINV (Dowody 5 i 3). ∎

## 4. Rodzina mK₄ (bipiramidy, m ≥ 3)

G = K₂ + C_m (oś połączona ze wszystkimi wierzchołkami równika). Wielomian chromatyczny:
χ(x) = x·(x − 1)·[(x − 3)^m + (−1)^m·(x − 3)].

Liczba orientacji acyklicznych: |χ(−1)| = 2·(4^m − 4).
Liczba klas torycznych (wartość bezwzględna współczynnika przy x, G spójny): κ = 3^m − 3.

Dla 5K₄: 5040 porządków, 2040 orientacji, 240 klas torycznych, 10 orbit pod D₅ × C₂ i rewersją. Z (E) wynika więc, że cp przyjmuje najwyżej 10 wartości dla każdego α. Rachunek (sekcja 5) pokazuje, że przy α = 1/2 przyjmuje ich dokładnie 10. To odtwarza liczbę klas z P26-1.

## 5. Kontrola rachunkowa (jedna ręka, 2026-12-23)

Arytmetyka dokładna (Fraction). Konwencja tetraedralna TAU §7.8.2a, w wagach: oś m, oś do równika 2, równik 1; α = 1/2.

Losowe grafy (n od 3 do 6) i losowe K bez symetrii, 200 prób, seed 7: teza (A) 359 asercji, teza (B) 200 asercji, wszystkie spełnione.

| m | orientacje | κ | orbity | różne cp |
|---|---|---|---|---|
| 3 | 120 | 24 | 2 | 2 |
| 4 | 504 | 78 | 8 | 6 |
| 5 | 2040 | 240 | 10 | 10 |
| 6 | 8184 | 726 | 31 | 29 |
| 7 | 32760 | 2184 | 52 | 52 |

Dla m = 5: różnych macierzy R_π jest 2040, czyli tyle, ile orientacji. Liczności 10 klas cp po porządkach przy α = 1/2 i α = 1: 1120, 840, 840, 700, 560, 420, 140, 140, 140, 140.

Ograniczenie z (E) jest osiągane dla m = 3, 5, 7, a dla m = 4 i 6 nie jest. Przyczyny dodatkowych zbieżności przy m parzystym tu nie zbadano (otwarte).

## 6. Zakres

Obejmuje: operatory „jeden węzeł na krok" postaci I − e_i·e_iᵀ·K (E-01, model B na mK₄).

Nie obejmuje: operatorów stelli ze stykami W_p (K-2-2 do K-2-4, L-CPST, L-CYC-2), które nie mają tej postaci. Nie mówi nic o wektorach własnych: w(π) może się różnić w obrębie jednej klasy torycznej, bo sprzężenie przez A_v lub X zmienia wektory, a przy osobliwym A_v nie jest nawet sprzężeniem.

## 7. Literatura

- H. Eriksson, K. Eriksson, Conjugacy of Coxeter elements, Electronic Journal of Combinatorics 16(2), 2009, R4: elementy Coxetera są sprzężone wtedy i tylko wtedy, gdy są równoważne rotacyjnie. Gdy A_i są odbiciami grupy Coxetera, R_π jest elementem Coxetera.
- M. Macauley, H. S. Mortveit, On enumeration of conjugacy classes of Coxeter elements, Proc. Amer. Math. Soc. 136, 2008, 4157-4165 (erratum: 137, 2009, 3167): liczba klas orientacji acyklicznych przy przerzutach jako T_G(1, 0).

Dowód z sekcji 3 nie korzysta z twierdzenia Erikssonów; z drugiej pozycji używa tylko wzoru na κ(G) w (D) i w sekcji 4.
