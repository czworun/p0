# Dwie przenikające się sieci i stelle: symulacje z 27 i 28.12.2026

Claude (Sonnet 5.6), rozmowa z właścicielem. Notatka dla kolejnych modeli i dla właściciela.

**Status: 🔍 / 💡.** Jedna ręka, jedno uruchomienie, bez replikacji (Z1). Kod poza repo (Z3), sumy w §9.

## 0. Wniosek

1. Sześcienny układ stelli (dwie sieci, każdy czworościan A ma wspólny środek z czworościanem B) **istnieje geometrycznie** i jest to znany układ: kryształ typu NaCl (dwie sieci FCC).
2. Z bezładu powstaje czasem w całości, zwykle z defektami.
3. Przy gęstości i rozmiarach dobranych pod ten kryształ porządek bierze się głównie z **upakowania**: samo odpychanie daje 71% stelli.
4. Po rozluźnieniu gęstości do 0,75 samo odpychanie daje 30%, a z przyciąganiem (A-B, kierunkowym wśród swoich lub oboma) 63 do 73%. Potrzebna jest **spójność**; który jej rodzaj, ta próba nie rozróżnia.
5. Dwanaście kierunków ikosaedru **nie narzuca** pięciokrotnego kształtu: węzeł wykorzystuje średnio ok. 5,7 kierunku, najwyżej 7.
6. Nie znalazłem niczego ponad znaną fizykę i matematykę. To nie jest wynik o świecie ani o P₀ jako teorii.

## 1. Pytanie i założenia właściciela

Koncepcja: sieć relacyjna z dwóch przenikających się sieci, jak dwa czworościany w stelli; węzeł **może** mieć do 12 sąsiadów (nie musi), jak w ikosaedrze; układy, w których głównym ograniczeniem jest defekt. Ustalenia z rozmowy:

- Sieci są równorzędne; punktem wspólnym może być P₀ po usunięciu defektu. Sieci są względem siebie obrócone.
- P₀ jako sieć relacyjna nie ma tworzyć nowej matematyki, tylko sprawdzać konsekwencje istniejącej.
- Sieć ma dążyć do P₀; relacje są możliwe, nie konieczne.
- Z dwóch wariantów narodzin P₀ właściciel wybrał B: P₀ rodzi się w każdym domkniętym K4.
- Położenia węzłów mają być bezładne (dodałem też bezwładność ruchu).

## 2. Etap 1: ustalone relacje na S³ (dwie 600-komórki)

Uśrednianie równoczesne, węzeł razem z sobą (waga 1), 12 sąsiadów własnych (1), relacje do drugiej sieci (w).

**Układ jednorodny** (B = q·A, q = środek komórki): każdy węzeł ma 4 najbliższych z drugiej sieci pod 22,24°, tworzących czworościan. Różnica sieci maleje co krok razy (13-4w)/(13+4w), dla w=1: 9/17. Najwolniejszy mod wewnętrzny dla w=1: 0,848. Próg zamiany kolejności w ≈ 0,298. Cztery przewidywania P1-P4 zgodne. To zwykłe widmo uśredniania na grafie.

W tym układzie nie ma dokładnej stelli (najbliżej 6,72°).

**Układ odbiciowy** (B = odbicie A przez środek komórki): dokładnie 24 stelle (ich środki tworzą 24-komórkę), 24 węzły wspólne, pozostałe 96 po jednej stelli; 3 relacje w stelli pod 25,24° i 1 poza nią pod 15,52°. Mocniejsza stella (s = 1, 5, 50) szybciej skleja A i B, a spowalnia wyrównanie całości (0,845; 0,901; 0,984). Trzy przewidywania zgodne.

**Ikosaedry** wokół 24 węzłów wspólnych pokrywają wszystkie 720 krawędzi, więc wzmacniałem tylko 288 relacji środek-wierzchołek. Różnica A-B po 10 krokach: 0,26 (t=5), 0,0085 (s=5, t=5). Zapowiedziane drganie dla dużego t **nie wystąpiło**.

**Kiedy cała sieć dochodzi do P₀** (węzły w odległości 0,01 od średniej ważonej stopniem): krok 11 (jednorodny), 12, 16 (stella 5), 104 (stella 50), 156 (ikosaedr 50); dla w=0 nigdy. P₀ jest tu z definicji średnią, więc to tempo zbieżności, a nie powstawanie czegoś nowego.

**Zastrzeżenie właściciela, słuszne:** ten etap miał narzucone położenia i relacje. Sieć ma krystalizować, a nie tylko się przenikać.

## 3. Etap 2: krystalizacja na S³ i narodziny P₀

**Krystalizacja** (jednakowe węzły, Lennard-Jones w odległości cięciwy, stygnięcie T od 1 do 0,01):

- N=120: 600-komórka bez defektów w 20 z 20 prób, także przy szybkim stygnięciu.
- N=240: 8 wolnych prób dało tę samą strukturę (energia -7,119 na węzeł, 661 z 1555 krawędzi z inną niż 5 liczbą czworościanów). Osobna optymalizacja z losowego startu dała energię wyższą. To nie dowodzi, że to minimum globalne.

**Narodziny P₀ (model B).** Figura: kubooktaedr ze środkiem, 36 relacji, 8 możliwych K4; każdy domknięty K4 rodzi P₀ w środku ciężkości, z figurą o połowę mniejszą. Każda relacja istnieje z szansą p.

- Średnia liczba potomków 8p⁶, próg p = 1/√2 ≈ 0,707.
- Ikosaedr dokładny: K4 nie domyka się nigdy (krawędź różna od promienia). Z tolerancją 5%: próg 20^(-1/6) ≈ 0,607.
- Z ograniczeniem przestrzennym: gdy identyczne P₀ i relacje się zlewają, defektów nie ma (P₀ jednego poziomu leżą na jednej sieci FCC). Bez zlewania jedyne defekty to podwójne roszczenia do tej samej relacji i rodzi się mniej P₀. Trzy przewidywania W1-W3 **upadły**.

## 4. Etap 3: stelle na kracie sześciennej

**Geometria.** Podział wierzchołków kraty według parzystości daje dwie sieci FCC. W każdym sześcianie czworościan A i czworościan B mają wspólny środek (wspólne P₀), ich krawędzie (przekątne ścian) przecinają się w środkach ścian; sąsiednie czworościany jednej sieci dzielą jedną krawędź; węzeł ma 12 sąsiadów własnej sieci.

**Dynamika losowych relacji** (L=8, pojawienie 0,3, znikanie 0,3 poza gotowym K4, rozpad gotowego K4 z szansą r):

| reguła na ścianie | r | wynik |
|---|---|---|
| A i B mogą istnieć razem | 0 | 100% stelli w 10 z 10, po ok. 40 do 50 krokach |
| tylko jedna przekątna | 0 | nigdy stelle; zamrożone ziarna, ok. 37,5% sześcianów pustych |
| tylko jedna | 0,001 (długo) | wygrywa jedna sieć (8 z 8: 4 razy A, 4 razy B) |
| tylko jedna | 0,01 | układ topnieje (91% pustych) |

Tu krata była narzucona, losowe były tylko relacje.

## 5. Etap 4: z bezładu w przestrzeni

### 5.1 Model

- N węzłów, pół A, pół B, losowe położenia w pudełku periodycznym o boku (N/gęstość)^(1/3).
- Ruch Langevina (m=1, dt=0,005, tłumienie 1), T maleje geometrycznie od 1,5 do 0,02 przez 400 000 kroków, potem 10 000 kroków w T=0 z tłumieniem 5. „Szybkie”: 20 000 kroków stygnięcia. Ziarna 1 do 10.
- Lennard-Jones ucięty przy r=2. A-B: minimum w r=1, siła 1. A-A i B-B: minimum w r=√2; siła **0,5 w modelu bez kierunków, 1 w modelach z kierunkami** (różnica, patrz §7).
- Kierunki: 12 wektorów w układzie węzła, który się obraca (bezwładność 1, orientacja początkowa losowa). Waga W = exp((cos θ - 1)/0,0341), θ = kąt do najbliższego kierunku (szerokość ok. 15°). Dla pary swoich: rdzeń odpychający zawsze, głębokość przyciągania mnożona przez W_i·W_j. To model typu „cząstki z łatkami”.
- „Samo odpychanie” dla pary: ten sam potencjał podniesiony o głębokość i ucięty w minimum.

### 5.2 Definicje pomiarów

- Czworościan: 4 węzły jednej sieci, wszystkie pary bliżej niż 1,7.
- Stella: czworościan A i B o środkach bliżej niż 0,3. „Stelle %” = liczba stelli / N.
- Pełne otoczenie: dokładnie 6 obcych (r<1,2) i 12 swoich (r<1,7). Idealny kryształ: 100% węzłów.
- Relacja w kierunku: para swoich z r<1,7 i W_i·W_j > 0,5.

### 5.3 Wyniki, gęstość 1 (po 10 prób)

| N | swoi | A-B | stelle | pełne otoczenie | idealne |
|---|---|---|---|---|---|
| 64 | bez kierunków (0,5) | pełne | | najwyżej 38% | 0 |
| 216 szybkie | bez kierunków (0,5) | pełne | | 44% | 0 |
| 216 | bez kierunków (0,5) | pełne | 73,7% | 65% | 1 |
| 216 | kubooktaedr | pełne | 82,5% | 68% | 2 |
| 216 | ikosaedr | pełne | 87,8% | 78% | 2 |
| 216 | ikosaedr | słabe (0,2) | 83,3% | 71% | 2 |
| 216 | ikosaedr | samo odpychanie | 88,9% | 77% | 2 |
| 216 | samo odpychanie | pełne | 71,2% | 57% | 0 |
| 216 | samo odpychanie | samo odpychanie | 71,3% | 53% | 0 |

Relacje w kierunkach na węzeł: kubooktaedr 11,26 (najwyżej 12, żadnego kierunku podwójnie), ikosaedr 5,73 do 5,81 (najwyżej 7; nikt nie ma 12). W modelu bez kierunków przy N=216 ponad 12 bliskich swoich ma nieliczne węzły (9 z 4960 we wszystkich próbach, najwięcej 14), więc „do 12” wynika tam z upakowania, nie z twardego zakazu.

Przy N=64 idealny kryształ ma niższą energię (-6,467 na węzeł) niż znalezione stany (-5,42 do -5,74): układ utknął.

### 5.4 Wyniki, gęstość 0,75 (N=216, po 10 prób)

| swoi | A-B | stelle | pełne otoczenie | idealne |
|---|---|---|---|---|
| samo odpychanie | samo odpychanie | 29,5% | 10% | 0 |
| ikosaedr | samo odpychanie | 62,8% (od 39 do 89) | 40% | 0 |
| samo odpychanie | pełne | 65,9% | 39% | 0 |
| ikosaedr | pełne | 72,7% | 56% | 2 |

Dwa idealne kryształy (ziarna 2 i 4) są równomiernie rozciągnięte: odległość A-B 1,101 = (1/0,75)^(1/3).

## 6. Przewidywania i ich los

Zapisane przed danym obliczeniem w plikach **poza repo**; czas i kolejność potwierdza tylko moje słowo, to słabsze niż Z9. SHA-256 (początek):

| plik `...-przewidywania-X.md` | SHA-256 | los |
|---|---|---|
| dwie-sieci | dbcfc18205cc | P1-P4 zgodne |
| stella | 93c5c2a9482e | S1-S3 zgodne |
| ikosaedr | 045d953e5783 | I1 upadło, I2 zgodne |
| krystalizacja | df96c2d81715 | K1, K3, K4, K5 zgodne; K2 upadło |
| zderzenia | f90ca7c28fe6 | W1-W3 upadły |
| stelle | 5165deefbccc | T1, T2 zgodne; T3 tylko dla małego r |
| bezlad | df807099d6d8 | U1 upadło, U2 w połowie, U3 upadło |
| 12kierunkow | 51718b32995b | oba upadły |
| ikosaedr-kierunki | 93fce8eda3f1 | J1, J2 upadły; J3 zgodne |
| kontrola-bez-przyciagania | d865b926ae71 | C1 zgodne, ledwo (71,2 przy progu 70) |
| sam-ikosaedr | 45911cfd78f0 | S1, S3 upadły; S2 zgodne tylko formalnie (5,81 wobec 5,76) |
| samo-odpychanie | a83d542f66f8 | O1 zgodne |
| gestosc | 6a03167086fe | G1-G3 zgodne (G1 ledwo) |
| ktore-przyciaganie | 16c160db303c | H1 zgodne; H2 formalnie (różnica to szum) |

## 7. Pułapki i poprawki (przeczytaj przed powtórzeniem)

1. **Siła przyciągania swoich nie była ta sama:** 0,5 bez kierunków, 1 z kierunkami. Wiersza 73,7% nie wolno porównywać wprost z kubooktaedrem i ikosaedrem jako „wpływu kierunków”. Porównanie ikosaedr 88,9% wobec samego odpychania 71,3% pokazuje wpływ przyciągania kierunkowego, nie wpływ samej kierunkowości. Brakuje próby: przyciąganie bez kierunków o sile 1.
2. **Narzucone:** podział na A i B, odległości 1 i √2, liczba węzłów i pudełko pasujące do kryształu (216 = 8·3³, bok 6). Przy 0,75 pudełko nie pasuje do nierozciągniętego kryształu.
3. **Progi pomiaru** (1,7; 1,2; 0,3; W·W>0,5; 15°) wybrałem sam. Przy 0,75 ich nie zmieniłem, co może zaniżać wynik samego odpychania.
4. **10 prób to mało.** Różnice rzędu kilku punktów i „1 wobec 2 kryształów” nic nie znaczą.
5. **Twierdziłem i musiałem cofnąć:** że ikosaedr rozsypie kryształ (nie rozsypał); że stelle biorą się z przyciągania A-B (nie, przy gęstości 1 z upakowania); potem że przyciąganie mało znaczy (przy 0,75 znaczy).
6. Kubooktaedr to mój wybór zgodny z siecią sześcienną; właściciel mówił o ikosaedrze.

## 8. Czego nie wiemy i możliwe następne kroki

- Czy kierunkowość daje coś ponad zwykłe przyciąganie o tej samej sile (próba z §7.1).
- Co powstaje bez narzuconych dwóch odległości i bez podziału na A i B; czy podział może wyłonić się sam.
- Zależność od N, gęstości (więcej niż dwa punkty), szerokości kierunków i tempa stygnięcia.
- Gęstość dużo niższa lub swobodna (ciśnienie zamiast sztywnego pudełka).
- Jak (i czy) związać P₀ z mierzalną wielkością w modelu z bezładu; tu P₀ to tylko wspólny środek stelli.

**Z literatury (z pamięci, źródeł nie sprawdzałem):** dynamika konsensusu; frustracja geometryczna i upakowanie ikosaedralne (Frank; 600-komórka jako idealna struktura na S³); samoorganizacja koloidów typu NaCl i cząstki z łatkami; przejścia fazowe i ziarna w modelach typu Isinga; procesy Galtona-Watsona.

## 9. Kod (poza repo, Z3)

C (gcc -O3 -march=native -ffast-math) i Python. Paczka `siec-kod-2026-12-28.zip` przekazana właścicielowi; obszar roboczy sesji nie jest trwały. Interaktywne strony (prywatne artefakty właściciela): „Dwie sieci: symulator”, „Krystalizacja na S³”, „Narodziny P₀”, „Stelle w sześcianach”, „Stelle z bezładu”.

SHA-256 (początek):

| plik | SHA-256 |
|---|---|
| salt/md.c | 0c680c9c4fc4 |
| salt/pm.c | 3ab390a0fe87 |
| salt/pi.c | 74bb119b358a |
| salt/pl.c | 605accaebe25 |
| salt/po.c | 15a48b5863e6 |
| salt/co.c | 91c4edc816b1 |
| salt/dl.c | 83ff748fcb05 |
| salt/do.c | 91c4edc816b1 |
| salt/di.c | 776dc31040e4 |
| salt/an.py | ed42a735cc5b |
| salt/an75.py | 3e13b8c58be1 |
| salt/res6.py | 6a4eef1380e1 |
| kryst/sim.c | 446916f68c33 |
| kryst/an.py | e8a450b7d018 |
| paczka zip | b5afdaba266b |

`dwie_sieci.py` w paczce czyta geometrię ze `siec_s3.py` (w oryginale `/tmp/c.py`, ścieżkę trzeba poprawić).
