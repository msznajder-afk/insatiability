# Insatiability: Tales of the Silk Road

**[English description: README.en.md](README.en.md)**

**Siedem języków / seven languages:** polski, English, Deutsch, italiano, español, português, français. Wybór jest na ekranie tytułowym: strzałki w lewo i w prawo albo klik w nazwę języka.

# WYMAGANIA

| | SPRZĘT | JAK DZIAŁA |
|---|---|---|
| <h2>MINIMUM</h2> | <h2>A1200, 68020 14 MHz<br>2 MB CHIP + 4 MB FAST<br>DYSK TWARDY</h2> | <h3>RUSZA, ALE WOLNO</h3> ok. 9–15 kl./s w ruchu, część obrazków prostsza |
| <h2>ROZSĄDNIE</h2> | <h2>A1200, 68030 28 MHz<br>2 MB CHIP + 8 MB FAST<br>DYSK TWARDY</h2> | <h3>PŁYNNIE</h3> 21–25 kl./s z PASKIEM NA DOLE |
| <h2>ZALECANE</h2> | <h2>A1200, 68030 50 MHz<br>2 MB CHIP + 8 MB FAST<br>DYSK TWARDY</h2> | <h3>PEŁNA PRĘDKOŚĆ</h3> ok. 25 kl./s ze wszystkimi efektami |

- **Goła A1200 bez karty z pamięcią fast nie wystarczy.**
- **Pamięć fast: zalecane 8 MB, minimum 4 MB.** Przy 4 MB świat, zadania i miejsca są te same, tylko obraz bywa skromniejszy.
- **Start z Workbencha:** przy 8 MB po prostu kliknij ikonę, zostaje ponad 1,5 MB zapasu. Przy 4 MB gra też działa, ale czasem zabraknie jakiegoś obrazka. Żeby oddać jej całą pamięć, przytrzymaj oba przyciski myszy przy włączaniu, wybierz Boot With No Startup-Sequence i wpisz `CD DH0:Insatiability`, a potem `Insatiability` (gdy gra jest w tej szufladzie na DH0).
- Kickstart 3.1 albo 3.2. Na dysku ok. 500 MB na pełną wersję, a na małą ok. 120 MB.
- **Gra sama sprawdza szybkość Amigi** przy pierwszym uruchomieniu i dobiera efekty. Później zrobi to przycisk **DOPASUJ DO TEJ AMIGI** (Esc, GRAFIKA).
- Liczby pochodzą z emulatora i z 8 MB fast. Na prawdziwej A1200 gra nie była jeszcze sprawdzana.

## Która Amiga, jaka konfiguracja

Wszędzie potrzebny jest dysk twardy. **Zalecana** = gra się wygodnie, **full experience** = najwięcej, co gra daje na tym modelu.

| Model | Obraz | Zalecana | Full experience | Kickstart | Sprawdzone |
|---|---|---|---|---|---|
| **A1200** | AGA, 256 kolorów | 68030 28 MHz, 8 MB fast | 68030 50 MHz, 8 MB fast | 3.1 lub 3.2 | w emulatorze |
| **A4000** | AGA, 256 kolorów | 68030, 8 MB fast | 68040, 8 MB fast lub więcej | 3.1 lub 3.2 | jeszcze nie |
| **CD32** | AGA, 256 kolorów | rozszerzenie z 68030, 8 MB fast i dyskiem | to samo z 68030 50 MHz | 3.1 | jeszcze nie |
| **A500, A500+, A2000, CDTV** | OCS lub ECS, 64 kolory | 68020 14 MHz, 2 MB chip, 4 MB fast | 68030 50 MHz, 2 MB chip, 8 MB fast | 1.3+ | w emulatorze z 68020 |
| **A600** | ECS, 64 kolory | 68020 14 MHz, 2 MB chip, 4 MB fast | 68030 50 MHz, 2 MB chip, 8 MB fast | 2.05+ | układy ECS w emulatorze |
| **A3000** | ECS, 64 kolory | fabryczny 68030, 2 MB chip, 4 MB fast | 68030 50 MHz, 2 MB chip, 8 MB fast | 2.04+ | jeszcze nie |
| **A1000** | OCS, 64 kolory | 68020, 1 MB chip po przeróbce, 4 MB fast | nie polecamy | 1.3 z dyskietki | tylko krótka próba z 512 KB chip |

- Modele AGA mają zawsze 2 MB chip. W A500, A2000 i CDTV 2 MB chip wymaga przeróbki, z 1 MB gra też działa.
- Muzyka ludów, chillout i muzyka podziemi są tylko w pełnej paczce dla AGA.
- Tam, gdzie jest "jeszcze nie", i przy 68030 na układach OCS i ECS, konfiguracja to szacunek.

## Amiga 500, 600 i CDTV (wersja próbna)

Od 0.21.3 jest osobna paczka bez AGA, **Insatiability-ECS.zip**: ta sama gra w 64 kolorach, z filmami i w siedmiu językach.

- **Potrzebne:** karta z 68020 lub szybszym, 4 MB pamięci fast, dysk twardy (ok. 120 MB) i Kickstart 1.3 lub nowszy.
- **Pamięć chip:** zalecane 2 MB. Z 1 MB gra też działa, ale zostaje jej mało wolnej pamięci.
- **Szybkość przy 68020 14 MHz:** ok. 9–10 kl./s w marszu i w walce, 18 na postoju.
- **Sprawdzana tylko w emulatorze.** Jeśli masz taką Amigę, napisz, jak poszło.

# O GRZE

Izometryczny action-RPG z karawanami na Amigę 1200 (AGA, 68030, 2 MB chip + 8 MB fast). Działa też na PC w emulatorze WinUAE.

*Gildii Nienasycenie z serwera Eldorado.*

![Ekran tytułowy](obrazki/tytul.png)

## Pobieranie

Pliki są w zakładce [Releases](../../releases/latest):

- **Insatiability-gra.zip** (324 MB): pełna wersja z muzyką 44 ludów, 120 utworami chillout i 12 ponurymi do podziemi
- **Insatiability-gra-mala.zip** (51 MB): ta sama gra bez tych utworów, grają same pętle krain
- **Insatiability-ECS.zip** (42 MB): próbna wersja na Amigę 500, 600 i CDTV z kartą 68020

## Jak uruchomić na Windowsie

Potrzebujesz [WinUAE](https://www.winuae.net) oraz własnego pliku Kickstart 3.1 albo 3.2 do A1200. Kickstart jest objęty prawem autorskim, więc nie ma go w paczce.

1. Rozpakuj zip i kliknij dwa razy `INSTALUJ.bat`.
2. Gdy zapyta o ROM, przeciągnij plik Kickstartu na okno i naciśnij Enter.
3. Uruchom grę ikoną z pulpitu.

Masz starszą wersję? Uruchom nowy `INSTALUJ.bat` w to samo miejsce, a zapisy zostaną.

Widzisz tylko napis `1>`? Wpisz `Insatiability` i naciśnij Enter. Jeśli Amiga nie zna polecenia, w ustawieniach dysku (Path) wskaż sam katalog `Gra`.

Instrukcja dla prawdziwej Amigi i opis sterowania są w paczce (`INSTRUKCJA.txt`, a obok w pozostałych sześciu językach). Nowej postaci gra sama proponuje samouczek. Menu jest pod Esc.

Słabsza Amiga? W menu Esc, GRAFIKA kliknij DOPASUJ DO TEJ AMIGI albo sam wybierz ZESTAW EFEKTÓW: SZYBKI. Na 68030 50 MHz gra trzyma ok. 25 klatek na sekundę, a na 28 MHz zbliża się do tego po włączeniu opcji PASEK NA DOLE (zmierzone w emulatorze).

To wersja próbna. Działa w WinUAE 6 i w Amiberry. Na prawdziwej A1200 nie była jeszcze sprawdzana.

## Umiejętności

Do wyboru jest 7 drzewek magii i 13 drzewek broni, razem 160 umiejętności. Zaczynasz z jednym drzewkiem magii i jednym broni, a na poziomach 20, 40, 60, 80 i 100 dobierasz po jednym dowolnym. Drzewka łączą się: na przykład miecz bije o 35% mocniej wroga, którego spowolnił lód. Pełny spis z liczbami: **[UMIEJETNOSCI.md](UMIEJETNOSCI.md)**.

Bronie: miecz, topór, halabarda, łuk, różdżka, włócznia, kusza, sztylety, kosa, kostur, maczuga, oszczepy i glewia. Każda ma własne drzewko, 11 stopni z osobnym obrazkiem i swoje unikaty, a używać jej może każda klasa.

Magia: ogień, lód, błyskawice, powietrze, ziemia, theter i ether. Każdy żywioł ma swoje wybuchy, fale uderzeniowe i dźwięki.

![Rój ognia, fala mrozu, lodowe meteory, piorun, burza i wichura](obrazki/czary.png)
![Okno drzewek i wzmocnione ciosy z pomarańczowymi liczbami](obrazki/drzewka.png)

## Poziomy trudności

Wybierasz przy tworzeniu postaci, zmienisz w każdej chwili w menu Esc.

| Poziom | Awanse | Potwory (życie / obrażenia) |
|---|---|---|
| **Zwiedzanie świata** | szybkie | +10% / +16% |
| **Mizerny** | 2 razy dłuższe | +25% / +40% |
| **Zahartowany** | prawie 4 razy dłuższe | +50% / +80% |
| **Wyjadacz** | ponad 5 razy dłuższe | +75% / +120% |
| **Survival** | 7 razy dłuższe | +100% / +160% |

Liczby dla 28. poziomu postaci. Im trudniej, tym większa premia za pokonanie silniejszych: warto szykować eliksiry, amulety i ulepszony sprzęt.

![Poziom trudności gry](obrazki/trudnosc.png)

## Testy

Klatki na sekundę w wersji 0.9 (górny limit gry to 25):

| Procesor | Marsz | Polowanie | Postój | Walka | Walka w lochu | Marsz w lochu |
|---|---|---|---|---|---|---|
| 68030 50 MHz | 24,7 | 25,0 | 25,1 | 24,9 | 24,5 | 25,0 |
| 68030 28 MHz | 18,5 | 19,9 | 24,8 | 22,7 | 22,8 | 18,3 |
| 68030 28 MHz, PASEK NA DOLE | **23,5** | **24,7** | **25,0** | **23,8** | **23,8** | **21,1** |
| 68020 14 MHz | 7,4 | 7,9 | 17,8 | 10,4 | 10,9 | 8,0 |
| 68020 14 MHz, PASEK NA DOLE | **11,5** | **15,1** | **22,1** | **10,7** | **12,3** | **8,8** |

- Każdy procesor miał 2 MB chip i 8 MB fast. Pomiary pochodzą z dokładnej emulacji, nie z prawdziwej A1200.
- Wersja 0.21, ta sama kolejność: 50 MHz 24,8 / 25,1 / 25,1 / 24,9 / 24,4 / 25,0; 28 MHz 17,0 / 18,7 / 24,8 / 19,6 / 20,2 / 18,1; 28 MHz z paskiem 23,3 / 24,8 / 25,0 / 20,3 / 22,2 / 20,2.
- Testy poprawności: 56 z 56 zestawów przeszło (wersja 0.22), w tym jeden sprawdza po kolei każde z 10 000 zadań.
- Wszystkie 735 pomiarów, także sztuczek, które nic nie dały: **[TESTY.md](TESTY.md)**.

[![Film otwierający grę: kliknij, żeby pobrać całość z dźwiękiem](obrazki/wstep.gif)](https://github.com/msznajder-afk/insatiability/raw/main/film/wstep.mp4)

**[Pobierz film otwierający](https://github.com/msznajder-afk/insatiability/raw/main/film/wstep.mp4)** (MP4, 22 MB, 67 sekund, z dźwiękiem). To ten sam obraz i dźwięk, które gra odtwarza na Amidze. Od wersji 0.20.2 krzyki i tłum to prawdziwe nagrania CC0 z [freesound.org](https://freesound.org): craigsmith, ShangusBurger, stuxer, joseppujol, marc3122, Archeos, scorpion67890, qubodup, Sebasteks, oldedgar i unfa. Dziękujemy!

![Nowe w 0.22: szulernia, czyli kości, karty TRZY SZEREGI oraz szachy ŚWIT I ZMIERZCH z pojedynkami na arenie](obrazki/szulernia22.png)

**Szulernia (od 0.22):** mieszkańcy miast zagrają z tobą w kości, karty i szachy, o honor albo o złoto. Karty do talii zdobywa się za zadania, a dwunastu mistrzów kart siedzi od Tbilisi, przez Londyn, aż po Kair. Każdy pokonany mówi, gdzie szukać następnego.

![Sześć nowych łamigłówek przy zapieczętowanych wrotach: krążki, szyfr, most i pochodnia, szale, kamienie i gwiazdy](obrazki/lamiglowki215.png)
![Nowe w 0.21: ten sam zielnik po angielsku, niemiecku, włosku, hiszpańsku, portugalsku i francusku](obrazki/jezyki21.png)
![Film otwierający, bitwa o Samarkandę i ostatni dukat](obrazki/film20.png)
![Nowe w 0.20: kuźnia Dobrogosta, osioł arcymag, wóz z prochem, niewidomy malarz, maszyna brata Klemensa, szuflada Stwórcy](obrazki/zadania20.png)
![Nowe w 0.20: księgarz, mapy krain, czarna mapa i bankier](obrazki/ksiegi20.png)
![Nowe w 0.19.1: kompas z bieżącym zadaniem, kronika z listą kroków i nagrodą, sprzedaż całej strony torby](obrazki/kompas191.png)
![Nowe w 0.19: cała fabuła w trzech aktach, godło gildii, Mammon, imiona i zawody mieszkańców](obrazki/fabula19.png)
![Nowe w 0.18: fabuła, akt I: napisy na niebie, rozmowa z wyborem, dżin, ptak Simurg, kronika z kartami gildii, zasadzka](obrazki/fabula18.png)
![Nowe w 0.17: Barnaba i śmiejące się zioła, Gertruda ćma, wybuchający borowik, ogr Grog, smok w szlafroku i Halina, wrota z zagadką](obrazki/zadania17.png)
![Zadania z humorem: druidzi warzą napój mocy, kłótnia kapłanów, rybak Bogdan i złota rybka](obrazki/druidzi.png)
![Nowe miejsca w 0.14: Atlantyda, podziemne jezioro, Sahara, goryli las, krąg druidów, lodowiec w Alpach, Dolina Królów, martwy las](obrazki/nowe-miejsca.png)
![231 obrazków sprzętu: każdy rodzaj zmienia się co 10 poziomów](obrazki/stopnie.png)
![Kanion Szaryn, Delta Nilu i Prastara Puszcza](obrazki/miejsca.png)
![Skaliste góry](obrazki/gory.png)
![Zamek Drakuli: hrabia i ogród z fontanną krwi](obrazki/zamek.png)
![Aleja tornad i wyschnięte Morze Aralskie](obrazki/tornado.png)
![Mury Samarkandy i Gniezna](obrazki/mury.png)
![Terakotowa armia w grobowcu cesarza](obrazki/armia.png)
![Zamarznięty Bajkał i duch jeziora](obrazki/bajkal.png)
![Krypta](obrazki/krypta.png)
![Sarkofag i jego lokator](obrazki/sarkofag.png)
![Biblioteczka ze zwojami](obrazki/biblioteczka.png)
![Podziemia](obrazki/podziemia.png)
![Burza piaskowa](obrazki/burza.png)
![Jubiler: biżuteria z własnych kamieni](obrazki/jubiler.png)
![Mapa świata](obrazki/mapa.png)
