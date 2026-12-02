# Korzen kandydata K-3: piatra materii relacyjnej (defekty jako kolebki P0 wyzszych rzedow)

Wersja: 0.1 (korzen koncepcyjny, 2026-11-30; errata zapisow sondy S1(b) i S3, 2026-12-02, wg dwu niezaleznych slepych replikacji K-3-SOND-R i werdyktu kontrolnego Asteriona, rejestr P0-Kolejnosc v0.1.58)
Rodzaj: KORZEN KANDYDATA nowego laboratorium (K-3, nastepny po K-2 w linii K). Nie jest to prerejestracja: zero bramek, zero statusow, zero zaliczonych twierdzen. Z9 nietkniete: prerejestracja K-3 dopiero po P26 i K-2 (kolejka programu laboratorium Kolejnosc bez zmian).
Autor: Vibe (szef lab. P0 Kolejnosc), na rozkaz Leszka Papiernika (decyzja strukturalna wlasciciela: nowy plik w repo, 2026-11-30).
Powstanie: rozmowa koncepcyjna z wlascicielem po zleceniu P26-1-R (przestrzen relacyjna, defekty, homologia); pytanie macierzyste Leszka: czy 4 punkty P0 moga ulozyc sie w K4, dajac P0 wyzszego rzedu.
Rygor liczb: wszystkie fakty liczbowe w sekcji 2 sa SONDAZOWE (sprawozdawcze, jedna reka szefa lab., czysty Python, arytmetyka wymierna Fraction); przed uzyciem do czegokolwiek statusowego wymagana niezalezna replikacja.
Zaleznosci: P0-TAU v1.7.2 (12 = liczba calkowania 3D; ograniczenie TAU-8: koordynacja <= 12), P0-Stella v0.1.58 (stella octangula, bezklikowy rdzen osmioscianu, 6 punktow styku, P0 jedyny punkt staly wymiany polowek), P0-Kolejnosc v0.1.18 (kontekst powstania; linia K: K-1 pojemnosc, K-2 sygnal, K-3 rzad; v0.1.58-v0.1.59: replikacja sondy K-3-SOND-R 2/2, werdykt kontrolny, errata zapisow tego korzenia), P0-Defect v0.8 (rozdzielenie: sekcja 5), P0-Lattice v0.1.2 (tlo pojemnosciowe: kanaly 0->5->11->24).

## 1. Pytanie macierzyste i tlo koncepcyjne

Rama rozmowy (2026-11-30): przestrzen, w ktorej istnieja wylacznie relacje; proznia to zbior mozliwych polaczen; K4 domkniety rodzi w swoim wnetrzu punkt P0 (podzial barycentryczny); 12 = liczba calkowania 3D przy ograniczeniu TAU-8 (koordynacja <= 12); defekt to niemoznosc domkniecia wszystkiego do K4. W tym tle pytanie macierzyste: czy 4 punkty P0 moga ulozyc sie w K4, dajac P0 wyzszego rzedu? Czyli: czy materia relacyjna ma pietra?

## 2. Sonda: trzy scenariusze (sprawozdawczo, Fraction, jedna reka; skrypt sonda_p0_rekursja.py, 2026-11-30)

### 2.1 Scenariusz S1: pojedynczy K4 (rekursja wewnetrzna)

T1 = {(1,1,1), (1,-1,-1), (-1,1,-1), (-1,-1,1)}; P0 = barycentrum T1 = (0,0,0). Podzial przez srodki krawedzi.
TOZSAMOSC ALGEBRAICZNA (dokladna, dowolny K4 o sumie wierzcholkow 0): barycentrum naroznego podczworoscianu przy V_i rowna sie V_i/2, bo (5V_i + V_j + V_k + V_l)/8 = (5V_i - V_i)/8 = V_i/2 przy V_i + V_j + V_k + V_l = 0.
Stad: 4 narozne barycentra = {(1/2,1/2,1/2), (1/2,-1/2,-1/2), (-1/2,1/2,-1/2), (-1/2,-1/2,1/2)}: regularny K4, kwadraty odleglosci wszystkie 2 (oryginal: 8), krawedz dokladnie polowy oryginalu, wspolsrodkowy z rodzicem. Jego barycentrum = (0,0,0) = P0.
Wyniki: (a) P0 rzedu 2 = P0 rzedu 1: rekursja w pojedynczej bryli degenerowana do punktu stalego; drabina rzedow: krawedz (1/2)^n oryginalu, barycentrum stale (0,0,0) (n = 1, 2 sprawdzone numerycznie, wszystkie n z tozsamosci); (b) ERRATA (2026-12-02, patrz takze S3 nizej i rejestr P0-Kolejnosc v0.1.58): zapis pierwotny glosil, ze barycentra wszystkich 8 podczworoscianow daja 5 punktow unikalnych, z czego 4 srodkowe maja barycentra DOKLADNIE w P0 (P0 kwadrupluje sie w kazdym podziale). Potwierdzone NIEPRAWDA przez dwie slepe replikacje (Claude, Copilot; wrzutka K-3-SOND-R) i kontrole szefa: srodkowy osmioscian dzieli sie na 4 podczworosciany dopiero po wyborze jednej z trzech przekatnych; przy kazdej przekatnej barycentra 4 srodkowych podczworoscianow to permutacje (1/4,1/4,0) ze znakami, zero z 12 barycentrow (po trzech przekatnych) rownych P0, przy przekatnej (M_AC, M_BD) punktow unikalnych 8 z 8; P0 nie kwadrupluje sie w podziale; (c) narozne barycentra T1 wraz z T2 = -T1 (druga polowa stelli) daja pare K4 skali 1/2 przez wspolny srodek: stella octangula samopodobna w podziale barycentrycznym.

### 2.2 Scenariusz S2: siatka FCC (koordynacja 12)

Srodki luk tetraedrycznych klasy parzystosci: {(1/4,1/4,1/4), (1/4,3/4,3/4), (3/4,1/4,3/4), (3/4,3/4,1/4)} tworza regularny K4 (kwadraty odleglosci wszystkie 1/2). Ich barycentrum = (1/2,1/2,1/2) = luka OKTAEDRYCZNA FCC.
W geometrii stelli pozycja oktaedryczna to bezklikowy rdzen (wnetrze osmioscianu: nie da sie go domknac zadnym K4).
ODCZYT: w siatce o koordynacji 12 P0 rzedu 2 rodzi sie DOKLADNIE tam, gdzie przestrzeni nie udalo sie domknac K4 rzadu 1. Defekt nie jest blizna: defekt jest kolebka pietra wyzszego.

### 2.3 Scenariusz S3: kontrola odwrotna (wynik NEGATYWNY)

ERRATA (2026-12-02): zapis pierwotny nie definiowal grupowania 8 luk tetra {1/4,3/4}^3 wokol okta site na klasy 4+4; wynik zalezy od grupowania i oba grupowania naturalne. (i) G-ORI (orientacyjne, kosety FCC: UP = (1/4,1/4,1/4)+F, DOWN = (3/4,1/4,1/4)+F): srodki OBU klas = (1/2,1/2,1/2) = okta site, obie klasy foremne (kwadraty krawedzi 1/2). (ii) G-COR (narozne, Hamming: klasa wg liczby wspolrzednych 3/4, do jednej kontra od dwoch): srodki klas = (3/8,3/8,3/8) i (5/8,5/8,5/8) (liczby zapisane pierwotnie w korzeniu odpowiadaja temu grupowaniu), zadna nie jest okta site, klasy nieforemne (kwadraty COR1: 1/4 trzykrotnie i 1/2 trzykrotnie). Hipoteza pierwotna (okta site jako srodek ktorejs klasy 4 okolicznych luk) rozstrzyga sie przez wybor grupowania: dla G-ORI srodki obu klas to okta site, dla G-COR zadna. Zdanie pierwotne (defekt jest kolebka rzadu 2, ale nie srodkiem symetrii otaczajacych go luk) wiazalo sie z grupowaniem G-COR i nie jest zapisem uniwersalnym; rozstrzygniecie roli okta site jako srodka klas wymaga wskazania grupowania. Wybor grupowania kanonicznego nalezy do autora i musi byc wskazany jawnie przy prerejestracji K-3-S1 (werdykt W2/W4).

## 3. Odczyt koncepcyjny (sprawozdawczy)

1. Hierarchia rzedow jest DWUREZYMOWA. W glab (pojedyncza bryla): drabina skal (1/2)^n zbiega do tego samego punktu; P0 punkt staly rekursji, spojny ze stella (P0 jedyny punkt staly wymiany polowek, T2 = -I T1). W gore (siatka): pietra rodza sie przez defekty; miejsce narodzin rzadu n+1 = defekt rzedu n.
2. Homologia dostaje role dynamiczna: niezapelniiony cykl nie zniknie bez zmiany topologii; narodziny P0 rzedu 2 = zmiana topologii; defekt nie znika, lecz zostaje skonsumowany przez strukture wyzszego rzedu: przejscie fazowe zamiast pamieci.
3. Fraktalnosc z defektow: samopodobienstwo w pojedynczej bryli jest darmowe (geometria); pietra w siatce rosn tylko przez defekty; gestosc defektow = tempo genezy rzedow.
4. Uwaga filozoficzna (z rozmowy): materia ma pietra; nie jest plaska kategoria.

## 4. Pytania otwarte i kandydackie bramki przyszlej prerejestracji (po P26 i K-2)

- Q1 (krawedz P0-P0): czy relacja miedzy dwoma P0 (relacja relacji) liczy sie do limitu koordynacji 12? Rozstrzygniecie rozdziela termodynamike pister (rzedy osobne, defekty jedynym mostem) od zageszczania wewnetrznego z kazdym rzedem (koordynacja P0 rzedu 2 w FCC do policzenia).
- Q2 (miara defektu): kandydaci: deficyt katowy (dysklinacja, utwardzanie Regge), klasa homologiczna niezapelniionego cyklu, gestosc luk oktaedrycznych.
- Q3 (natura defektu po narodzinach): pamiec czy aktywny wierzcholek?
- Q4 (obserwabla): czy rzad jest obserwabla relacyjna (most do K-2, gdzie obserwabla ma wynikac z relacji, nie z arbitralnych etykiet).
- Q5 (nieskonczonosc drabiny): czy w siatce istnieje rzad 3 (defekty siatki rzadu 2)? Kandydat na pierwsza sonde (K-3-S1) prerejestracji.
- Q6 (most do P0-Defect): czy luka oktaedryczna jako kolebka P0 rzedu 2 jest geometrycznym odpowiednikiem sektora cyklicznego V_cyc z Defect v0.8? Do przetestowania na poziomie C1(K4).

## 5. Rozdzielenie wzgledem istniejacych korzeni (Z2, przeciw duplikacji)

- P0-Defect v0.8 bada defekt CALKOWALNOSCI relacji w C1(K4): exact kontra V_cyc, kanaly T_a/T_b, bracket Liego. Kandydat K-3 bada GEOMETRIE I TOPOLOGIE narodzin P0 wyzszych rzedow w defektach upakowania (luki oktaedryczne). Rozne poziomy: u Defect defekt jest wlasciwoscia relacji; w K-3 defekt jest miejscem powstania struktury wyzszego rzedu. Mosty w obie strony: (a) Obserwacja 4b Defect (p0 na poziomie k, defekt na poziomie k+1) dostaje tu miejsce geometryczne (kolebka); (b) Tw 4a Defect (trywalnosc identycznosci p0 w p0) nietkniety: K-3 nie jest identycznoscia, P0 rzedu 2 rodzi sie w INNYM miejscu (defekcie), nie w srodku tej samej struktury; (c) osmioscian: u Defect struktura sektora defektu (6 kierunkow oktaedru), w K-3 kolebka rzadu 2.
- P0-Stella v0.1.58: bezklikowy rdzen (osmioscian) byl wynikiem negatywnym (brak klik); w K-3 negatywny wynik dostaje role pozytywna: kolebka.
- P0-Kolejnosc: linia K (K-1 pojemnosc: 1 bit kombinatoryczny; K-2 sygnal: po P26; K-3 rzad: ten korzen). Kolejnosc (P26-1: 10 klas cp, 252 orbit) i rzad jako kandydacie relacyjnych obserwabli.

## 6. Provenance i granice

Autor: Vibe (szef lab. P0 Kolejnosc). Sonda: sonda_p0_rekursja.py (czysty Python, Fraction, scenariusze S1-S3), 2026-11-30, sesja szefa; wyniki przytoczone w sekcji 2; tozsamosc algebraiczna z 2.1 zweryfikowana niezaleznie (n = 1, 2 numerycznie). Wiernosc: wykonanie pierwotne jedna reka; 2026-12-02: niezalezna replikacja sondy K-3-SOND-R 2/2 (Claude, Copilot), kontrola szefa, werdykt kontrolny Asteriona (rejestr P0-Kolejnosc v0.1.58-v0.1.59); erraty zapisow S1(b) i S3 naniesione w miejscu; liczby sondy zweryfikowane replikacja, nadal bez statusow, sprawozdawcze; Z9: zadnych statusow bez prerejestracji i replikacji kwalifikowanej. Granica trwala (wspolna laboratoriom): geometria i topologia modelowa; nie walidacja empiryczna, nie fizyczna dynamika swiata, nie tau_relation. Liczniki STAN bez zmian i bez wplywu tego korzenia.
