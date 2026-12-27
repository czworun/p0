# Zadanie: operator na cyklach ikosaedru i K4

Raport po polsku. Rozwiąż zadanie na podstawie poniższej treści: nie szukaj w internecie ani w repozytoriach i nie korzystaj z wcześniejszych rozmów. Na początku podaj model, wersję, datę i środowisko. Jeśli widzisz w kontekście cokolwiek związanego z tym zadaniem spoza tej wiadomości (pamięć, preferencje, instrukcje, pliki), napisz krótko co, a potem rozwiąż zadanie normalnie.

## Definicje

- **Graf.** Wierzchołki, numerowane od 0, w tej kolejności (φ = (1+√5)/2): (0,1,φ), (0,1,−φ), (0,−1,φ), (0,−1,−φ), (1,φ,0), (1,−φ,0), (−1,φ,0), (−1,−φ,0), (φ,0,1), (φ,0,−1), (−φ,0,1), (−φ,0,−1). Krawędzie: pary w odległości 2.
- **Orientacja** przypisuje każdej krawędzi kierunek. **B** to macierz incydencji wierzchołki × krawędzie (−1 na początku krawędzi, +1 na końcu).
- **V** = jądro B (przestrzeń cykli). **Q** to macierz o ortonormalnych kolumnach rozpinających V.
- **L** = 8·I − A, gdzie A jest macierzą sąsiedztwa grafu krawędziowego (dwie krawędzie sąsiadują, gdy mają wspólny wierzchołek). A ma elementy 0 i 1.
- **K** = Qᵀ L Q. Na całej przestrzeni krawędzi: K' = P L P, gdzie P = Q Qᵀ.
- **d1** to macierz ściany × krawędzie dla 20 trójkątów: obwód ściany, +1 gdy krawędź jest zgodna z obiegiem, −1 gdy przeciwna. **H** = Qᵀ d1ᵀ d1 Q.
- **Orientacja O1:** od niższego numeru do wyższego.
- **Orientacja O2:** wierzchołki porządkujesz leksykograficznie po współrzędnych (x, potem y, potem z), krawędź idzie od wcześniejszego do późniejszego.
- **Działanie symetrii.** Dla każdej permutacji g wierzchołków zachowującej krawędzie: macierz M_g przeprowadza krawędź e = (a → b) na krawędź {g(a), g(b)} ze znakiem +1, jeśli ma ona kierunek g(a) → g(b), a −1 w przeciwnym razie.

## Kotwice (sprawdź przed rachunkiem)

- 12 wierzchołków, 30 krawędzi, 20 ścian, 120 permutacji zachowujących krawędzie.
- dim V = 19; B·d1ᵀ = 0 dla każdej orientacji.
- Widmo L na całej przestrzeni krawędzi: 0 (×1), 2,7639 (×3), 6 (×5), 7,2361 (×3), 10 (×18).

Jeśli coś się nie zgadza, zatrzymaj się i opisz rozbieżność.

## Pytania

1. Podaj widmo K (wartości z krotnościami, 4 miejsca) dla O1 i dla O2.
2. Czy widmo K zależy od orientacji? Sprawdź co najmniej 1000 losowych orientacji (podaj ziarno), liczbę różnych widm i zakres najmniejszej wartości własnej. Odpowiedź „nie zależy” wymaga dowodu.
3. Dla O1 i O2: dla ilu ze 120 symetrii M_g komutuje z P? A z P L P? A z P d1ᵀ d1 P?
4. Podaj widmo H dla O1 i O2.
5. Rozłóż V na reprezentacje nieprzywiedlne grupy 120 symetrii (z charakterów). Czy widma z punktów 1 i 4 są zgodne z tym rozkładem? Uzasadnij.
6. Powtórz konstrukcję dla grafu pełnego K4 (6 krawędzi, L = 4·I − A, dim V = 3): widmo K dla wszystkich 64 orientacji, zebrane w klasy z licznościami.

## Wymagania rachunku

- Każda liczba w raporcie ma pochodzić z wydruku Twojego kodu. Dołącz kod i surowy wydruk. Jeśli nie możesz uruchomić kodu, napisz to i nie podawaj liczb jako policzonych.
- Jeśli któraś definicja wydaje Ci się niejasna, sprzeczna albo niepełna, opisz to i napisz, jak ją przeczytałeś. Nie poprawiaj jej po cichu.
