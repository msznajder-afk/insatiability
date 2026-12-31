# Insatiability: Tales of the Silk Road

Izometryczny action-RPG z karawanami na Amigę 1200 (AGA, 68030, 2 MB chip + 8 MB fast). Działa też na PC w emulatorze WinUAE.

*Gildii Nienasycenie z serwera Eldorado.*

![Ekran tytułowy](obrazki/tytul.png)

## Pobieranie

Pliki są w zakładce [Releases](../../releases/latest):

- **Insatiability-gra.zip** (303 MB): pełna wersja z muzyką 44 ludów, 120 utworami chillout i 12 ponurymi do podziemi
- **Insatiability-gra-mala.zip** (24 MB): ta sama gra bez tych utworów, grają same pętle krain

## Jak uruchomić na Windowsie

Potrzebujesz [WinUAE](https://www.winuae.net) oraz własnego pliku Kickstart 3.1 albo 3.2 do A1200. Kickstart jest objęty prawem autorskim, więc nie ma go w paczce.

1. Rozpakuj zip i kliknij dwa razy `INSTALUJ.bat`.
2. Gdy zapyta o ROM, przeciągnij plik Kickstartu na okno i naciśnij Enter.
3. Uruchom grę ikoną z pulpitu.

Masz starszą wersję? Uruchom nowy `INSTALUJ.bat` w to samo miejsce, a zapisy zostaną.

Widzisz tylko napis `1>`? Wpisz `Insatiability` i naciśnij Enter. Jeśli Amiga nie zna polecenia, w ustawieniach dysku (Path) wskaż sam katalog `Gra`.

Instrukcja dla prawdziwej Amigi i opis sterowania są w paczce (`INSTRUKCJA.txt`). Nowej postaci gra sama proponuje samouczek. Menu jest pod Esc.

Słabsza Amiga? W menu Esc, GRAFIKA wybierz ZESTAW EFEKTÓW: SZYBKI. Na 68030 50 MHz gra trzyma ok. 25 klatek na sekundę, a na 28 MHz zbliża się do tego po włączeniu opcji PASEK NA DOLE (zmierzone w emulatorze).

To wersja próbna. Działa w WinUAE 6 i w Amiberry. Na prawdziwej A1200 nie była jeszcze sprawdzana.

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
- Testy poprawności: 35 z 35 zestawów przeszło.
- Wszystkie 735 pomiarów, także sztuczek, które nic nie dały: **[TESTY.md](TESTY.md)**.

![Krypta](obrazki/krypta.png)
![Sarkofag i jego lokator](obrazki/sarkofag.png)
![Biblioteczka ze zwojami](obrazki/biblioteczka.png)
![Podziemia](obrazki/podziemia.png)
![Burza piaskowa](obrazki/burza.png)
![Jubiler: biżuteria z własnych kamieni](obrazki/jubiler.png)
![Mapa świata](obrazki/mapa.png)
