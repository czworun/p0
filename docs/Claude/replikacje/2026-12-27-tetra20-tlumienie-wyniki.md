# TETRA-20 z tłumieniem: wyniki (nowy model)

2026-12-27, Claude. Przewidywania: [osobny plik](../zlecenia/2026-12-27-przewidywania-tlumienie.md), commit 55a37e6, przed rachunkiem. Jedna ręka (🔍).

## Wniosek

- Pięć z sześciu przewidywań się utrzymało, **B1a upadło**.
- Z tłumieniem atraktorami są punkty (i w jednym przypadku ciągła dolina), nie cykle.
- Przy części liniowej ekwiwariantnej najgłębsze znalezione minima zachowują część symetrii ikosaedru dla 7 z 7 niezmienników.

## Przewidywania

| nr | treść w skrócie | wynik | liczby |
|---|---|---|---|
| B1a | start (s), η = 10: co najmniej 90% do zera | **upadło** | do zera od 17,5% do 60,5% |
| B1b | start (s), η = 0,1, K1: ponad połowa poza zerem dla co najmniej 4 k | utrzymane | co najmniej 99% dla 7 z 7 |
| B2 | niezerowe minima dla 7 k, K1 i K2 | utrzymane | 14 z 14 |
| B3 | K2: nietrywialny stabilizator dla co najmniej 6 k | utrzymane | 7 z 7 |
| B4 | K2: rząd co najmniej 6 dla co najmniej 4 k | utrzymane | 5 z 7 |
| B5 | K1: brak obrotów rzędu 3 i 5 w stabilizatorach | utrzymane | 0 znalezionych |

## Najgłębsze znalezione minima

| k | V (K1) | stabilizator K1 | V (K2) | \|x\| (K2) | stabilizator K2 | w tym obroty |
|---|---|---|---|---|---|---|
| 0 | -358,91 | 1 | -349,85 | 3,864 | 3 | 3 |
| 1 | -561,25 | 1 | -555,70 | 4,324 | 6 | 6 |
| 2 | -615,18 | 1 | -608,58 | 4,421 | 3 | 3 |
| 3 | -2208,95 | 1 | -2208,26 | 6,069 | 12 | 12 |
| 4 | -475,78 | 1 | -468,02 | 4,147 | 6 | 3 |
| 5 | -30843,6 | 4 | -30752,7 | 11,674 | 24 | 12 |
| 6 | -536,38 | 4 | -524,04 | 4,263 | 24 | 12 |

Rząd liczony w I_h (120 elementów). Głębokości dla K1 i K2 są bliskie, bo przy tych |x| przeważa człon nieliniowy.

## Nieprzewidziane

Dla K2 i k = 1 istnieje **ciągła rodzina równowag** na poziomie V = -531,81: hesjan ma jedną wartość własną zero (do 3·10⁻¹¹), pozostałe sprawdzone są dodatnie. Znalazłem na niej 1068 różnych punktów. Skąd bierze się ta dolina, nie wiem. Nie dotyczy najgłębszego minimum (V = -555,70, niezdegenerowane).

## Jak liczone i odstępstwa od zapisu

- Baza: normy siedmiu tensorów i widmo L_cyc zgodne z notatnikiem.
- 33 600 przebiegów. Energia między próbkami rosła najwyżej o 2·10⁻¹⁰.
- Stop przy ‖ẋ‖ < 1e-4 i ‖∇V‖ < 1e-4 (zapisane było 1e-8), potem Newton do 1e-10. Limit czasu 600.
- 15 przebiegów niezbieżnych w limicie (K1, k = 1, η = 10). 193 odrzucone po Newtonie, wszystkie K2, k = 1: 165 przesunęło się o ponad 0,01, 28 ma hesjan nie dodatnio określony (dolina).
- Najgłębsze minima: dodatkowo 1500 startów BFGS na przypadek. To przeszukiwanie, nie dowód globalności.
- A4 (wzór na promień) nie sprawdzałem osobno.

## Czego to nie mówi

Nic o liczbach TETRA-20 z modelu zachowawczego i nic o świecie poza modelem. Znaczenie B3 i B4 jest ograniczone: symetryczne minima wielomianów niezmienniczych są rzeczą typową i znaną.

## Sumy SHA-256 (kod poza repo, Z3)

```
ac7def153615bf26c19b96ec1c55dba3e39c99169375743f1fd19d8eb2ae3128  basis.py
df234fa47a08902b60af37465bef82cb02dfc58250f0202e1cb8cb04af65dcb3  sim.c
50e28a9b129e6b3fa58a1184a4e1553119072686765a82a660045131a2ecb6d1  an.py
1bd8f282df340ad8d3d621fa30736d13de4b1031e4e1ff47a6b5299eebdbe452  an2.py
d7b34d190d3b900c3f248bf7543f9e1546b7b4701c08f2192862356713ed2856  end.bin
```
