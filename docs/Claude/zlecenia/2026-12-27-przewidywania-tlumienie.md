# TETRA-20 z tłumieniem: przewidywania przed rachunkiem (Z9)

2026-12-27, Claude. Żadnego rachunku z tłumieniem nie wykonałem. Znam wyniki przebiegów zachowawczych, więc przewidywania **nie są ślepe**.

Pierwsza wersja (tylko w rozmowie) miała w B1 próg |x(0)| ≤ 1. Po lekturze notatnika „7atraktorow.ipynb” (SHA-256 1e3eeafbd447bf5e9081021d1b1ca501be12f5d119d0e4ee098032a6fdd74f99) widać, że start to x(0) = 0,05·P·N(0,1), czyli |x(0)| ≈ 0,2, a przy |x| = 1 człon nieliniowy już przeważa. B1 zmieniłem przed jakimkolwiek rachunkiem z tłumieniem.

## Model (nowy, nie poprawka TETRA-20)

ẍ = -Kx - ηẋ + εΦ(x,x) - γ‖x‖²x, x w V_cyc (19 wymiarów), ε = γ = 20, η > 0.

Φ(x,x) = 6·T_k(·,x,x) jak w notatniku, Φ = ∇U, U(x) = x·Φ(x,x)/3. Baza siedmiu niezmienników T_k z tego samego generatora (ziarno 20260916) i z tą samą normalizacją.

Dwa warianty: **K1** = L_cyc z zamrożoną orientacją; **K2** = (26/3)·I (ekwiwariantny).

## A. Wynika z matematyki (kontrola programu, nie hipotezy)

Energia E = ½‖ẋ‖² + V(x), V = ½xᵀKx - εU + (γ/4)‖x‖⁴, spełnia dE/dt = -η‖ẋ‖².

- A1. E nie rośnie; ruch dąży do zbioru punktów ∇V = 0. Cykli granicznych i chaosu trwałego nie ma.
- A2. K jest dodatnio określona, więc x = 0 jest minimum, czyli atraktorem, dla każdego I_k.
- A3. Położenia minimów nie zależą od η. Od η zależą baseny.
- A4. Dla K = cI niezerowe minima to lokalne maksima U na sferze, z promieniem r = (3εu + √(9ε²u² - 4γc)) / 2γ, gdzie u = U na sferze jednostkowej. Istnieją przy u > 0,439; leżą niżej niż zero przy u > 0,466.

Niezgodność z A oznacza błąd programu.

## B. Przewidywania, które mogą upaść

Warunki: v(0) = 0, po 200 przebiegów na każdy z czterech startów: (s) x(0) = 0,05·P·N(0,1) jak w notatniku oraz kierunki losowe na sferze z |x(0)| = 1, 4, 8. η z {0,1; 1; 10}. Dla każdego k i obu K.

| nr | przewidywanie | upada, gdy |
|---|---|---|
| B1a | Start (s), η = 10: co najmniej 90% przebiegów kończy w x = 0 | dla któregoś k lub K jest mniej niż 90% |
| B1b | Start (s), η = 0,1, K1: dla co najmniej 4 z 7 k ponad połowa przebiegów kończy poza zerem | takich k jest mniej niż 4 |
| B2 | Niezerowe minima istnieją dla wszystkich 7 k, przy K1 i K2 | dla któregoś k nie ma żadnego |
| B3 | Przy K2 najgłębsze minimum ma nietrywialny stabilizator w I_h (orbita mniejsza niż 120) dla co najmniej 6 z 7 k | co najmniej 2 z 7 mają stabilizator trywialny |
| B4 | Przy K2 stabilizator najgłębszego minimum ma rząd co najmniej 6 dla co najmniej 4 z 7 k | mniej niż 4 z 7 |
| B5 | Przy K1 żadne niezerowe minimum nie ma w stabilizatorze obrotu rzędu 3 ani 5 | znajdzie się takie minimum |

B5 opiera się na tym, że P·L·P komutuje tylko z 4 elementami I_h; dopuszcza przypadkowe wyjątki, które obaliłyby przewidywanie.

## Jak mierzyć

- Stop: ‖ẋ‖ < 1e-8 i ‖∇V‖ < 1e-8, potem dopracowanie metodą Newtona. Minimum: hesjan dodatnio określony.
- Dwa punkty to to samo minimum, gdy odległość < 1e-6. Stabilizator: ‖g·x - x‖ < 1e-6‖x‖.
- Najgłębsze minimum szukać także osobno (optymalizacja z wielu startów o dużym |x|), bo losowe przebiegi mogą je ominąć.
- B3 i B4 dotyczą najgłębszego znalezionego minimum; to przeszukiwanie, nie dowód globalności.
- Przebiegi niezbieżne w limicie czasu liczyć osobno i nie wliczać do x = 0.

## Czego to nie rozstrzyga

Nic o liczbach z TETRA-20 (model zachowawczy). Nic o świecie poza modelem.
