# Dolina równowag dla k = 1: wyjaśnienie

2026-12-27, Claude. Jedna ręka (🔍). Dotyczy modelu z tłumieniem z częścią liniową K2 = (26/3)·I. Argument nie jest ślepy: powstał po zobaczeniu doliny.

## Wniosek

Dolina to **5 okręgów minimów**, po jednym na każdą z pięciu podgrup T_h w I_h. Okrąg wynika z symetrii. Dla samego potencjału nie trzeba żadnej dodatkowej, ukrytej symetrii ciągłej.

## Argument

Niech D2 to trzy obroty o 180° wraz z identycznością, a Fix jego podprzestrzeń stała w V_cyc (wymiar 4). Normalizator D2 to T_h (24 elementy). Fix rozkłada się na

- e0: niezmienniczy względem obrotów rzędu 3, parzysty względem inwersji,
- płaszczyznę z (e1, e2): obroty rzędu 3 obracają ją o 120°, nieparzysta,
- r: niezmienniczy względem obrotów rzędu 3, nieparzysty.

Potencjał sześcienny U jest niezmienniczy, więc na x = a·e0 + z + r·e_r:

- z³ jest dozwolone przez obroty, ale **zabronione przez inwersję** (trzy czynniki nieparzyste);
- r³, a²r i r|z|² odpadają z tego samego powodu;
- a·z i r·z w wyrazach stopnia 3 odpadają przez obrót rzędu 3.

Zostaje U = α·a³ + β·a·|z|² + γ·a·r². Zależy tylko od |z|, więc ma symetrię obrotową, której cała grupa I_h nie ma. Punkty krytyczne na Fix są krytyczne w całej przestrzeni (zasada symetrycznej krytyczności, Palais).

## Wzór

Dla r = 0, ρ = |z| > 0, V = (c/2)(a² + ρ²) - ε·U + (γ₄/4)(a² + ρ²)², przy c = 26/3, ε = γ₄ = 20:

- ρ² = a²·(2β - 3α)/β,
- κ = 1 + (2β - 3α)/β,
- 20κ·a² - 40β·a + c = 0.

Okrąg istnieje, gdy ρ² > 0 i równanie ma pierwiastki rzeczywiste.

## Sprawdzenie

- z³ znika dla wszystkich 7 niezmienników (do 3·10⁻¹⁵).
- k = 1: a = 2,8446, ρ = 3,1952, V = -531,8117, ‖∇V‖ = 4·10⁻¹², jedna wartość własna zero, brak ujemnych. To znaleziona dolina.
- k = 1 ma też mały okrąg siodeł (V = 0,0146), a k = 0 dwa okręgi siodeł (V = 0,036 i -80,2). Dla k = 2 do 6 okręgów tego typu nie ma.

## Status względem literatury

Narzędzia są znane (teoria ekwiwariantna). Nie twierdzę, że to nowy wynik. Dla K1 (L_cyc) argument nie działa, bo K1 nie ma tej symetrii, i doliny tam nie widać.
