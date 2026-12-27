# Zadanie: rundy uśredniania na małych grafach

Raport po polsku. Rozwiąż zadanie na podstawie poniższej treści: nie szukaj w internecie ani w repozytoriach i nie korzystaj z wcześniejszych rozmów. Na początku podaj model, wersję, datę i środowisko. Jeśli widzisz w kontekście cokolwiek związanego z tym zadaniem spoza tej wiadomości (pamięć, preferencje, instrukcje, pliki), napisz krótko co, a potem rozwiąż zadanie normalnie.

## Definicje

- Stan to wektor liczb rzeczywistych (r_1, ..., r_n).
- **Krok węzła i:** r_i zastępujemy średnią z r_i i wartości wszystkich sąsiadów i. Pozostałe współrzędne się nie zmieniają.
- **Runda:** kroki węzłów 1, 2, ..., n w tej kolejności, każdy na stanie po poprzednim.
- **Graf stały:** sąsiedztwo dane z góry. Runda jest wtedy macierzą W.
- **Graf progowy:** j jest sąsiadem i, gdy j ≠ i oraz |r_i - r_j| < 1. Sąsiedztwo wyznaczamy na nowo przed każdym krokiem węzła, z aktualnego stanu.

## Pytania

1. Graf stały. Dla grafów: trójkąt K3, ścieżka P3, ścieżka P4, K3 z wierzchołkiem izolowanym, K3 z liściem, K4 bez jednej krawędzi, K4: rozpatrz wszystkie ponumerowania wierzchołków. Dla każdego grafu podaj różne wielomiany charakterystyczne W, ile ponumerowań daje każdy z nich i kąty (w stopniach, 3 miejsca) nierzeczywistych wartości własnych. Dla K4 bez krawędzi podaj też, ile z 24 ponumerowań daje nierzeczywiste wartości własne.
2. Zdanie Z: „Jeśli graf jest grafem przedziałów jednostkowych, to przy każdej numeracji W ma nierzeczywiste wartości własne wtedy i tylko wtedy, gdy graf zawiera trójkąt". Prawda czy fałsz? Uzasadnij dla n = 3 i 4.
3. Graf pełny K_n, n ≥ 3. Dla których n macierz W ma rzeczywiste wartości własne różne od 1? Ile i jakiego znaku? Udowodnij albo napisz, że dowodu nie masz.
4. Graf pełny K_n, n → ∞. Niech λ_n będzie nierzeczywistą wartością własną o największym module i dodatniej części urojonej. Znajdź granicę |λ_n| i kąta, z dokładnością do 5 cyfr, oraz równanie, które ją wyznacza.
5. Graf progowy, n = 3 i n = 4. Czy po jednej rundzie liczba krawędzi może być mniejsza niż przed rundą? Dowód albo kontrprzykład na ułamkach, osobno dla każdego n.

## Wymagania

- Wielomiany i kontrprzykłady licz dokładnie (ułamki).
- Każda liczba w raporcie ma pochodzić z wydruku Twojego kodu. Dołącz kod i surowy wydruk. Jeśli nie możesz uruchomić kodu, napisz to i nie podawaj liczb jako policzonych.
- Jeśli definicja wydaje się niejasna albo niepełna, napisz, jak ją przeczytałeś. Nie poprawiaj jej po cichu.
