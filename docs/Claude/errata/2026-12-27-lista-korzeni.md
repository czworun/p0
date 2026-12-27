# Lista errat do korzeni (z ośmiu partii przeglądu)

2026-12-27, Claude. Zestawienie z [przeglądów](../przeglady/) z 23 i 24 grudnia. **Niczego tu nie przeliczałem ponownie:** każda pozycja to jedna ręka (🔍). Oznaczenia w korzeniach sprawdziłem tylko dla części pozycji. Plików korzeni nie zmieniałem. K-3-S1 ma już [osobną erratę](2026-12-24-K-3-S1.md) i tu jej nie ma.

## Wniosek

- Najpilniejsze są cztery pakiety do ślepej weryfikacji: **L_cyc**, **Scalar**, **Flow**, **Wave/Net/Memory**.
- Jedna przyczyna dotyka kilku dokumentów naraz: widmo L_cyc zależy od umownej orientacji krawędzi.
- Żaden status nie zmienia się na podstawie tej listy. Zmiana wymaga Z1 i decyzji właściciela.

Sposób sprawdzenia: **R** rachunek, zlecenie dla dwóch wykonawców; **D** dowód do niezależnej oceny; **L** lektura tekstu i definicji.

## A. Dotyka twierdzeń z oznaczeniem ✅

| nr | gdzie | co jest nie tak | skutek dla statusu | spr. | partia |
|---|---|---|---|---|---|
| A1 | TETRA-20 §9.4.7, Stalk §2, TAU | Teksty nie podają, że L_cyc zależy od orientacji. Sam fakt warsztat ustalił już w rundach 11d i 11e; P·L·P nie jest I_h-ekwiwariantny | liczby ważne tylko przy zamrożonej konwencji; dopisać zastrzeżenie; sprawdzić wnioski z symetrii | R | 3 |
| A1a | TETRA-20 §9–§10 | układ zachowuje energię (potwierdzone w kodzie), więc nie ma atraktorów; [notatka](../przeglady/2026-12-27-tetra20-10-4.md) | liczby się odtwarzają, odczyt „atraktor” nie | R | dodatek |
| A2 | TAU §4.1–4.2 | L_cyc(K₄) = {4,4,6} tylko dla części orientacji (24 z 64) | τ_period = 0,500 to własność konwencji | R | 1 |
| A3 | Lattice §1.1, §2.2 | „6 klas częstości” stoi na widmie z A1 | dopisać tę samą konwencję | L | 4 |
| A4 | Scalar §6.1 (S-CYCLE) | kontrprzykład: diamond, kolejność (0,1,3,2), widmo rzeczywiste | ✅ → ❌ | R | 1 |
| A5 | Scalar §4.4.4 (S3b), §6.2 | obalone przez audyt Centroid v5.2, Scalar tego nie uwzględnia | ✅ → ❌ lub zawęzić | L | 1 |
| A6 | Flow, Twierdzenie 4(a) | γ liniowe w sin θ przeczy tabeli z §5.5.1 | ✅ do cofnięcia w części (a) | R | 3 |
| A7 | Flow §7.4–7.5 (T_a = Euler–Arnold), Defect §12G.4 | pełny Euler–Arnold z tą metryką nie ma kanału B×B→A; T_a to on cały | zawęzić ✅ | D | 3 |
| A8 | Flow §5.5.1 | Hom(V_cyc^⊗3, triv) = 0 jest fałszywe, wymiar 1 | poprawić wyjaśnienie | R | 3 |
| A9 | Wave §4.3bis, lemat W-L | wynik się trzyma, dowód przez indukcję (Lematy A, C) jest błędny | ✅ zostaje po wymianie dowodu | D | 2 |
| A10 | Memory §2.3bis, to samo w Net | R₄ jest bijekcją; liczba klas 1 tylko w ℝ⁴/⟨1⟩ | ✅ „brak orbity mocnej” → ❌; poprawić H-MEM-1 | R | 2 |
| A11 | Net N9, Wave §6 | na V_ρ stabilizator ma rząd 48, z T rząd 8; na ℝ⁴ dokładnie S₄ | zależy od definicji δ, której nie znalazłem | L, R | 2, 5 |
| A12 | Defect §12G.3 (to samo Flow §7.3) | brak nieskończonej rodziny z kubicznym niezmiennikiem: fałsz (su(n), n ≥ 3) | zostaje węższe twierdzenie | D | 2, 3 |
| A13 | SERC §3.3 | opiera się na RML, którego nie ma w repo | ✅ → 💡 (propozycja) | L | 3 |
| A14 | AI, REL-09 | brak kontroli λ = 0, 10 ziaren zamiast 30 | ✅ tylko dla naruszenia więzu; poprawa −37% nieprzypisana | L | 6 |

## B. Błędne liczby i zdania

| nr | gdzie | jest | powinno być | spr. | partia |
|---|---|---|---|---|---|
| B1 | Centroid §6.3 (🔍) | diamond 19/24 | 16/24 | R | 1 |
| B2 | Scalar §4.4.2, K3+K1 | faza 25,77° | 15,79° | R | 1 |
| B3 | TAU §7.4.9; Scalar S11-A (💡) | 67,40°; \|λ\| = 1/8 | 67,512°; \|λ\| = 0,123830 | R | 1 |
| B4 | Axis §16ter.4, TAU §7.8.1 | skurcz krawędzi 2,675% | 1,328% dla szprych | R | 1 |
| B5 | TAU, adnotacja | wcześniejszy mówca waży więcej | późniejszy | L | 1 |
| B6 | Wave, W10 | j = (m + t) mod 4 (720/1076) | j = (m − t) mod 4 (1076/1076) | R | 2 |
| B7 | Wave §3.1 | widmo przykładu A | wychodzi przy odwrotnym czytaniu słowa | R | 2 |
| B8 | Defect §9.2 | 9 klas widm | 10, brakuje trójkąta z krawędzią | R | 2 |
| B9 | Stalk §1 | symetria rzędu 48; wierzchołki bez zera | rząd 24 (Lattice, errata S-1); każdy ma jedno zero | R | 3 |
| B10 | Lattice §3.5 | P₀ pary w środku ściany; dąży do średniej; asymetria przyspiesza | obok środka; wagi (0,16; 0,36; 0,48); spowalnia | R | 4 |
| B11 | Applications §4.1, §3.1 | R ∉ S₄ nie przywraca zbioru; M_m to gossip Boyda | obroty wokół osi m zachowują M_m; to krok Gaussa-Seidela | D | 5 |
| B12 | Stella | „5K₄” i „7K₄” | nazwy kolidują z TAU i Kolejnością | L | 7 |
| B13 | Kolejnosc, lemat L-K2M-c | V_i i V_j komutują (16/16) | tylko między połówkami | R | 8 |

## C. Testy i odczyty, które nie rozstrzygają

| nr | gdzie | problem | partia |
|---|---|---|---|
| C1 | SERC §12.1, §18 | D_ij = x_i − x_j daje zawsze Δ = 0. **Poprawić przed użyciem z pacjentami** | 3 |
| C2 | SERC, H-SERC-5 i 6 | norma liczby zamiast macierzy; okres 13,97 rundy przy zaniku ×0,17 nieobserwowalny | 3 |
| C3 | K3-Piętra §2.2, §3 | „P₀ w defekcie” nie wynika z sondy bez reguły wyboru luk | 4 |
| C4 | Relacje §9.2, Test A | nie mógł wypaść inaczej | 4 |
| C5 | Experiments E-02, E-03, E-07 | porównanie nie izoluje czynnika; warunek nie może zajść; wymagania sprzeczne | 5 |
| C6 | Experiments E-05; zanik e^(−0,085L) | nie odtworzyłem; trzeba zdefiniować wielkość | 5 |
| C7 | Philosophy §16, Applications §4.3 | „nadmiarowość” to brak aktualizacji | 5 |
| C8 | AI §3.2, REL-11 | testy porównują zero z zerem lub wynikają z liniowości | 6 |
| C9 | Stella, „obserwatorium faz” | fazy zależą od porządku | 7 |
| C10 | Alchemy AL-H8, AL-H10 (🔍) | jednoznaczność tylko generycznie; τ zależy od δ przy stałych R₀, ε | 6 |

## D. Uzupełnienia (nie są błędami wyniku)

- D-R1 i SERC §14.1 potrzebują założenia D_A ∈ Im(d).
- Tetralogia: parametr γ nic nie robi; rozwinięcie entropii wymaga Σz_i = 1; T_c ≈ |α|/2 wymaga β = |α|/2.
- Krótsze dowody lub odpowiedzi: Axis pyt. 2, Estrada R-1b i odwracalność, Stella P2, L-CPST, wzór na wagi konsensusu.
- Dowody 3 i 5 w docs/dowody to to samo twierdzenie.

## Kolejność weryfikacji

| pakiet | pozycje | dlaczego |
|---|---|---|
| 1. L_cyc | A1, A2, A3 | jedna przyczyna, trzy lub więcej dokumentów; krótki rachunek |
| 2. Scalar | A4, B1, B2, B3 | jeden operator, kontrprzykłady i liczby |
| 3. Flow | A6, A8, potem A7 | dwa rachunki i jeden dowód |
| 4. Wave, Net, Memory | A9–A11, B6, B7 | dotyka H-MEM-1 |

C1: ostrzeżenie dopisane w SERC §12.1 2026-12-27 za zgodą właściciela. Sam sposób zbierania danych (§18) nadal wymaga poprawki.
