# Zadanie: czworościany foremne w sieci FCC

Raport po polsku. Rozwiąż zadanie na podstawie poniższej treści: nie szukaj w internecie ani w repozytoriach i nie korzystaj z wcześniejszych rozmów. Na początku podaj model, wersję, datę i środowisko. Jeśli widzisz w kontekście cokolwiek związanego z tym zadaniem spoza tej wiadomości (pamięć, preferencje, instrukcje, pliki), napisz krótko co, a potem rozwiąż zadanie normalnie.

## Definicje

- **Atomy M:** punkty (x, y, z), w których 2x, 2y, 2z są całkowite, a ich suma jest parzysta (sieć FCC o boku komórki 1).
- **Luki tetraedryczne T:** punkty, które mają dokładnie cztery atomy w odległości √3/4 i żadnego bliżej.
- **Luki oktaedryczne O:** punkty, które mają dokładnie sześć atomów w odległości 1/2 i żadnego bliżej.
- **Klika zbioru S:** cztery punkty z S tworzące czworościan foremny.
- **Klika minimalna:** klika o najmniejszej krawędzi spośród wszystkich klik S.
- **B(S):** zbiór barycentrów wszystkich klik minimalnych S.

Zbiory T i O wyznacz sam z definicji i podaj ich punkty w jednej komórce.

## Kotwice (sprawdź przed rachunkiem)

- K1. W komórce o boku 1 są 4 atomy, 8 luk tetraedrycznych i 4 oktaedryczne (na atom przypadają dwie tetraedryczne i jedna oktaedryczna).
- K2. Każdy atom ma 12 najbliższych sąsiadów w odległości √2/2.

Jeśli Twoje zbiory nie zgadzają się z kotwicą, zatrzymaj się i opisz rozbieżność.

## Pytania

Porównuj całe zbiory (są okresowe), nie tylko ich części w oknie.

1. Jaka jest relacja B(M) do T, a jaka B(T) do O? Odpowiedzi: równe, właściwy podzbiór, właściwy nadzbiór, żadne z tych, brak klik.
2. Czym jest X = B(O)? Wybierz jedno: (a) jeden ze zbiorów M, T, O, B(M), B(T): który; (b) inny właściwy podzbiór M; (c) zbiór spoza (a) i (b); (d) O nie ma klik.
3. To samo dla Y = B(X). W (a) do listy dochodzi X.
4. Niech C0 = M i C(k+1) = B(Ck). Wyznacz C1 do C4. Czy ciąg staje się okresowy, a jeśli tak, to z jakim okresem? Uzasadnij.
5. Dla każdego policzonego B(S) podaj 16·d² krawędzi klik minimalnych i liczbę klik na jeden barycentrum.
6. Czy którakolwiek z tych konstrukcji daje nieskończenie wiele różnych zbiorów? Odpowiedz z dowodem albo napisz, że go nie masz.

## Wymagania rachunku

- Arytmetyka dokładna (całkowita lub wymierna).
- Dla każdego B(S) dwie niezależne metody: (i) przegląd czwórek w dwóch oknach, wewnętrznym i zewnętrznym z marginesem; (ii) konstrukcja z wektorów: punkt p i wektory v, w1, w2 o równej długości, z v·w1 = v·w2 = w1·w2 = |v|²/2. Obie muszą dać to samo.
- Pokaż, że nie ma klik o krawędzi mniejszej od minimalnej.
- Każda liczba w raporcie ma pochodzić z wydruku Twojego kodu. Dołącz kod i surowy wydruk. Jeśli nie możesz uruchomić kodu, napisz to i nie podawaj liczb jako policzonych.
- Jeśli któraś definicja wydaje Ci się niejasna, sprzeczna albo niepełna, opisz to i napisz, jak ją przeczytałeś. Nie poprawiaj jej po cichu.
