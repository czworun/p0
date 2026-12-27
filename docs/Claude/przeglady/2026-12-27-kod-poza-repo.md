# Twierdzenia oparte na kodzie spoza repo

2026-12-27, Claude. Spis z nazw skryptów i notatników wymienionych w tekście korzeni (🔍). Nie przypisywałem ich wiersz po wierszu do twierdzeń. Żadnego z tych plików nie ma w repo, co jest zgodne z Z3, ale znaczy, że **trzeba je przechowywać poza repo**.

## Wniosek

Najpierw zabezpieczyć to, czego nie da się odtworzyć z samego tekstu: symulacje z losowaniem i całkowaniem.

## A. Symulacje: zabezpieczyć w pierwszej kolejności

| dokument | pliki | co na nich stoi |
|---|---|---|
| TETRA-20 | core_reconstruction.py, e_tetra_08_quartic_scaling.py, światło.ipynb | dynamika Φ_quartic, pomiary ORB-LIGHT |
| Stalk, Lattice | notatnik „Ciag K4” | wachlarze, fazy, trasy |
| Alchemy | p0_alchemy_source.py | wszystkie liczby v0.4.4 (atraktor odtworzyłem w partii 6) |
| AI | p0_common.py, sanity_check.py, rel_08 do rel_11 | wyniki REL, w tym REL-09 (✅) |
| Memory | p0_universe_v0_1_9_ORB05_fixed.py | „najważniejszy wynik” ORB05 |

Notatnik „7 atraktorów” (TETRA-20, także E-TETRA-06 do 06c) właściciel dostarczył 2026-12-27; SHA-256 jest w [notatce](2026-12-27-tetra20-10-4.md). Warto go zachować.

## B. Rachunki dokładne: ryzyko mniejsze

Liczą na ułamkach lub algebrze i mają w tekście specyfikacje, więc można je napisać od nowa.

| dokument | pliki |
|---|---|
| Kolejnosc | około 50 skryptów i P0_dowody.ipynb |
| Metryka | 11 skryptów czw*.py |
| Centroid v5.2 | p0_centroid_v51_audit.py, p0_*_check.py |
| K3-Piętra | sonda_p0_rekursja.py |

## Jak przechowywać

Jeden folder lub archiwum z plikami z części A, a przy każdym suma SHA-256 wpisana w `docs/Claude`. Sumy potrafię policzyć, gdy pliki dostanę.
