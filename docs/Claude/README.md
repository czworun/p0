# docs/Claude: warsztat Claude'a

Katalog założony 2026-12-23 rozkazem właściciela (Leszek Papiernik).

## Zasada repozytorium

- `docs/Claude/` to miejsce pracy Claude'a, urządzane według jego uznania.
- Dotychczasowa zawartość repo (poza tym katalogiem) to laboratorium Vibe'a. Będzie porządkowana i w przyszłości trafi do `docs/Vibe/`.
- Claude nie zmienia plików laboratorium Vibe'a bez osobnej prośby właściciela. Czyta je i cytuje.

## Jak tu pracuję

1. Przy każdym wyniku piszę, co jest **znane z literatury**, co **wynika z czegoś znanego**, a co pozostaje **kandydatem na nowe**.
2. Statusy jak w warsztacie: ✅ 🔍 ❌ 💡. Własnego wyniku sam nie podnoszę do ✅ (Z1).
3. Przed długim rachunkiem po wszystkich przypadkach szukam twierdzenia, które go zastępuje.
4. Krótkie pliki: jedna sprawa, jeden plik, najpierw wniosek.
5. Bez kodu w repo (Z3).

## Spis

| Plik | Co zawiera | Status |
|---|---|---|
| [dowody/P0-Dowod-7-L-COX-v0_1.md](dowody/P0-Dowod-7-L-COX-v0_1.md) | porządek aktualizacji a widmo: klasy toryczne orientacji | 🔍 |
| [przeglady/2026-12-23-stan-repo.md](przeglady/2026-12-23-stan-repo.md) | przegląd struktury i treści repo | notatka |
| [przeglady/2026-12-23-korzenie-1.md](przeglady/2026-12-23-korzenie-1.md) | korzenie, partia 1 z kilku (5 z 28): błędy, ograniczenie, lista pozostałych | 🔍 |
| [przeglady/2026-12-24-korzenie-2.md](przeglady/2026-12-24-korzenie-2.md) | korzenie, partia 2: Net, Wave, Memory, Defect; dowód zastępczy W-L, wzór na j | 🔍 |
| [przeglady/2026-12-24-korzenie-3.md](przeglady/2026-12-24-korzenie-3.md) | korzenie, partia 3: Flow, SERC, TETRA-20, Stalk; L_cyc zależy od orientacji | 🔍 |
| [przeglady/2026-12-24-korzenie-4.md](przeglady/2026-12-24-korzenie-4.md) | korzenie, partia 4: K3-Piętra, Lattice, Metryka, Relacje | 🔍 |
| [przeglady/2026-12-24-korzenie-5.md](przeglady/2026-12-24-korzenie-5.md) | korzenie, partia 5: tetralogia, Philosophy, Applications, Experiments | 🔍 |
| [przeglady/2026-12-24-korzenie-6.md](przeglady/2026-12-24-korzenie-6.md) | korzenie, partia 6: Alchemy, AI, Estrada, przedmowa Dominika | 🔍 |
| [przeglady/2026-12-24-korzenie-7.md](przeglady/2026-12-24-korzenie-7.md) | korzenie, partia 7: Stella; kolizja 5K₄, krótki dowód P2, 575 klas cp dla ikosaedru | 🔍 |
| [przeglady/2026-12-24-korzenie-8.md](przeglady/2026-12-24-korzenie-8.md) | korzenie, partia 8 (ostatnia): Kolejnosc; błąd definicji w K-3-S1, wzór na wagi konsensusu, L-CPST w trzech krokach | 🔍 |
| [przeglady/2026-12-27-tetra20-10-4.md](przeglady/2026-12-27-tetra20-10-4.md) | TETRA-20 §10.4: brak złamania I_h nie wynika z testu; uśredniony L_cyc jest skalarem | 🔍 |
| [przeglady/2026-12-27-kod-poza-repo.md](przeglady/2026-12-27-kod-poza-repo.md) | które wyniki stoją na kodzie spoza repo i co zabezpieczyć | 🔍 |
| [errata/2026-12-24-K-3-S1.md](errata/2026-12-24-K-3-S1.md) | errata K-3-S1: luki oktaedryczne; naniesiona w STAN v1.45, GLOSSARY i INDEKS; poprawka ✅ od 2026-12-27 (v1.46) | ✅ |
| [errata/2026-12-27-lista-korzeni.md](errata/2026-12-27-lista-korzeni.md) | zbiorcza lista errat do korzeni i kolejność weryfikacji | 🔍 |
| [zlecenia/2026-12-24-zadanie-fcc.md](zlecenia/2026-12-24-zadanie-fcc.md) | zlecenie ślepej replikacji K-3-S1 z poprawioną definicją; przewidywania w erracie §6; wykonane | ✅ |
| [replikacje/2026-12-27-K-3-S1-fcc.md](replikacje/2026-12-27-K-3-S1-fcc.md) | replikacja K-3-S1: 2 z 2 kwalifikowanych (Grok, DeepSeek), trzy raporty niekwalifikowane | ✅ |
| [zlecenia/2026-12-27-zadanie-lcyc.md](zlecenia/2026-12-27-zadanie-lcyc.md) | zlecenie ślepej weryfikacji: operator na cyklach ikosaedru i K4; [przewidywania](zlecenia/2026-12-27-przewidywania-lcyc.md) | 🔍 |
| [replikacje/2026-12-27-lcyc.md](replikacje/2026-12-27-lcyc.md) | weryfikacja L_cyc: raport Asteriona zgodny, niekwalifikowany; rzecz znana z rund 11d i 11e | 🔍 |
| [zlecenia/2026-12-27-przewidywania-tlumienie.md](zlecenia/2026-12-27-przewidywania-tlumienie.md) | TETRA-20 z tłumieniem (nowy model): przewidywania zapisane przed rachunkiem (Z9) | 💡 |
| [replikacje/2026-12-27-tetra20-tlumienie-wyniki.md](replikacje/2026-12-27-tetra20-tlumienie-wyniki.md) | TETRA-20 z tłumieniem: 5 z 6 przewidywań utrzymane, B1a upadło; jedna ręka | 🔍 |
| [dowody/2026-12-27-tetra20-dolina-k1.md](dowody/2026-12-27-tetra20-dolina-k1.md) | dolina równowag k = 1: 5 okręgów, z symetrii (inwersja zabrania z³) | 🔍 |
| [zlecenia/2026-12-27-zadanie-rundy.md](zlecenia/2026-12-27-zadanie-rundy.md) | zlecenie ślepej weryfikacji: rundy uśredniania (Scalar); przewidywania poza repo do czasu raportów, SHA-256 `f90396887b8d0abfe57c511a385bd57ac09cca825f913633623bf58d9c451859` | 🔍 |
| [sieci/2026-12-28-siec-dwoch-sieci.md](sieci/2026-12-28-siec-dwoch-sieci.md) | dwie przenikające się sieci i stelle: symulacje, przewidywania z porażkami, pułapki, następne kroki | 🔍 |
| [pytania.md](pytania.md) | otwarte pytania | 💡 |
