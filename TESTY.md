# Testy szybkości i poprawności

[Wróć do opisu gry](README.md)

Tu są wszystkie pomiary, na których oparta jest wersja 0.9: 49 pozycji (sztuczki, zestawy i próby kontrolne), każda na trzech procesorach i w pięciu scenach, razem 735 pomiarów. Są też te, które nic nie dały.

## Jak czytać tabele

- W komórce są **klatki na sekundę po zmianie**, a w nawiasie różnica czasu pracy procesora na klatkę w milisekundach. Minus znaczy szybciej.
- Gra ma górny limit 25 klatek na sekundę, czyli 40 ms na klatkę. Dlatego przy 50 MHz zysk widać tylko w milisekundach.
- Pierwszy wiersz każdej tabeli to gra bez zmian (wersja 0.8), a w nawiasie jest cały czas klatki.
- Każda sztuczka była mierzona osobno, więc zysków nie można po prostu dodać.
- Małe różnice to zwykły rozrzut pomiaru. W grupie „Rysowanie sceny” jest to ok. 0,15 ms (przy 14 MHz ok. 0,25 ms), bo każda próba dostała te same klatki. W dwóch pozostałych grupach gra biegła zwyczajnie i rozrzut jest większy: przy 28 MHz zwykle do ok. 0,5 ms, przy 14 MHz do ok. 3 ms.
- Z tego samego powodu wiersze „gra 0.8 bez zmian” trochę się różnią między grupami.
- O losie sztuczki decydowały też dodatkowe próby na identycznych klatkach, zużycie pamięci i wygląd, a nie tylko te tabele.

## Warunki

- Amiberry w trybie dokładnym co do cyklu: A1200, AGA, 2 MB chip, 8 MB fast.
- Procesory: 68030 50 MHz, 68030 28 MHz i 68020 14 MHz.
- Gładki mrok w podziemiach, bez pogody.
- **To emulacja. Na prawdziwej A1200 gra nie była jeszcze mierzona.**

## Wynik: wersja 0.8, 0.9 i 0.9 z PASKIEM NA DOLE

Klatki na sekundę:

| Procesor | Wersja | Marsz | Polowanie | Postój | Walka | Walka w lochu | Marsz w lochu |
|---|---|---|---|---|---|---|---|
| 68030 50 MHz | 0.8 | 24,7 | 25,0 | 25,1 | 24,9 | 24,5 | – |
| | 0.9 | 24,7 | 25,0 | 25,1 | 24,9 | 24,5 | 25,0 |
| | 0.9 z paskiem | 24,8 | 25,0 | 25,2 | 24,9 | 24,6 | 25,0 |
| 68030 28 MHz | 0.8 | 16,6 | 18,4 | 24,5 | 19,3 | 17,6 | – |
| | 0.9 | 18,5 | 19,9 | 24,8 | 22,7 | 22,8 | 18,3 |
| | 0.9 z paskiem | **23,5** | **24,7** | **25,0** | **23,8** | **23,8** | **21,1** |
| 68020 14 MHz | 0.8 | 6,7 | 7,3 | 16,9 | 8,8 | 8,3 | – |
| | 0.9 | 7,4 | 7,9 | 17,8 | 10,4 | 10,9 | 8,0 |
| | 0.9 z paskiem | **11,5** | **15,1** | **22,1** | **10,7** | **12,3** | **8,8** |

Kreska: w wersji 0.8 marszu w lochu jeszcze nie mierzyliśmy.

Czas pracy na klatkę w milisekundach:

| Procesor | Wersja | Marsz | Polowanie | Postój | Walka | Walka w lochu | Marsz w lochu |
|---|---|---|---|---|---|---|---|
| 68030 50 MHz | 0.8 | 30,8 | 28,1 | 16,4 | 30,6 | 33,3 | – |
| | 0.9 | 28,7 | 26,4 | 14,9 | 26,0 | 26,1 | 29,8 |
| | 0.9 z paskiem | 19,9 | 16,3 | 12,8 | 24,7 | 23,1 | 26,8 |
| 68030 28 MHz | 0.9 | 53,0 | 48,3 | 25,2 | 44,3 | 43,5 | 54,8 |
| | 0.9 z paskiem | 34,8 | 27,2 | 21,6 | 41,8 | 38,7 | 47,4 |

Najdłuższe przycięcie przy 28 MHz (wejście do lochu): 288 ms, z paskiem 236 ms, w 0.8 ok. 340 ms.

## Ile kosztują efekty z menu GRAFIKA

Zmierzone w wersji 0.8, klatki na sekundę po wyłączeniu jednego efektu. W 0.9 poświaty, liczby, minimapa, mrok i ogień kosztują już mniej.

| 68030 28 MHz | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| wszystko włączone, pada deszcz | 16,4 | 18,1 | 24,5 | 17,3 | 17,6 |
| bez mroku | 16,4 | 18,1 | 24,5 | 17,3 | 22,3 |
| mrok prosty | 16,4 | 18,1 | 24,5 | 17,3 | 18,7 |
| bez deszczu | 16,8 | 18,4 | 24,5 | 19,3 | 17,6 |
| bez poświat | 16,4 | 18,2 | 24,5 | 18,8 | 19,0 |
| bez liczb obrażeń | 16,4 | 18,2 | 24,5 | 19,0 | 19,3 |
| bez minimapy | 17,6 | 19,3 | 24,6 | 18,5 | 17,7 |
| bez migotania ognia | 16,4 | 18,2 | 24,5 | 17,4 | 18,4 |
| bez żywej wody | 16,6 | 18,2 | 24,5 | 17,6 | 17,7 |
| bez pory dnia | 16,4 | 18,1 | 24,5 | 17,4 | 17,6 |
| bez wiatru w roślinach | 16,4 | 18,1 | 24,5 | 17,3 | 17,6 |
| zestaw SZYBKI (jeszcze bez paska) | 17,0 | 18,5 | 24,6 | 21,3 | 21,0 |
| wszystko wyłączone | 18,2 | 19,7 | 24,7 | 24,5 | 23,9 |

## Testy poprawności wersji 0.9

Wszystkie **35 z 35** zestawów testów przeszły. Każdy uruchamia się na osobnej emulowanej Amidze. Sprawdzają między innymi:

- walkę, czary, klasy, przedmioty, gniazda, rzemiosło, zioła i żyły rud
- lochy, legowiska unikatów, tropy, zadania, wydarzenia i handel
- świat, szukanie drogi, pogodę, zapis i odczyt gry, muzykę
- rysowanie, ekran i przewijanie

Osobno porównaliśmy ponad 240 zrzutów ekranu z wersją 0.8. Różnią się cztery zrzuty menu GRAFIKA, w którym doszły nowe opcje, i jeden zrzut jednym pikselem.

Pamięć: z 4 MB fast gra przeszła objazd miast, unikatów i 123 podziemi bez braku pamięci, ale najmniej wolnego było 43 KB. Zalecane jest 8 MB.

# Pełna macierz: procesor, sztuczka, klatki

## Rysowanie sceny

| Sztuczka | Co z nią |
|---|---|
| **Wszystkie zwycięskie z tej grupy razem** | zestaw |
| Postacie z gotowymi skokami | czeka: działa, ale wymaga nowego formatu plików |
| Gotowe obrazki liczb i tabliczek | w grze |
| Gotowy obrys poświaty zamiast ośmiu sylwetek | w grze |
| Łączenie prostokątów przed murami | w grze |
| Szybsza minimapa | w grze |
| Małe prostokąty bez wołania asemblera | w grze |
| Spis murów z zapasem | w grze |
| Ziemia bez kawałka pod paskiem | w grze |
| Podziemia: bez ziemi, której nie widać w czerni | w grze |
| Odrzucanie dalekiego miasta | w grze |
| Litery w asemblerze | w grze |
| Cienie w asemblerze | w grze |
| Postacie jako gotowy kod | odrzucone: ok. 2,7 MB pamięci za mały zysk |
| Odbicia lustrzane postaci | odrzucone: wolniej i inny wygląd |
| Rysowanie od przodu do tyłu z maską | odrzucone: dużo wolniej |
| Pociski jako sprajty sprzętowe ¹ | odrzucone: leżą nad oknami i mrokiem |
| Bez rozbłysków czarów i trafień | ptaszek ROZBŁYSKI CZARÓW |

### Rysowanie sceny: 68030 50 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 24,8 (30,7 ms) | 25,1 (28,3 ms) | 25,2 (16,3 ms) | 24,9 (31,0 ms) | 24,5 (33,7 ms) |
| **Wszystkie zwycięskie z tej grupy razem** | 24,8 (−1,6) | 25,1 (−1,4) | 25,2 (−1,4) | 24,9 (−5,7) | 24,5 (−4,5) |
| Postacie z gotowymi skokami | 24,8 (0,0) | 25,1 (0,0) | 25,2 (−0,1) | 24,9 (−0,2) | 24,5 (−0,2) |
| Gotowe obrazki liczb i tabliczek | 24,8 (−0,1) | 25,1 (0,0) | 25,2 (−0,1) | 24,9 (−1,3) | 24,5 (−1,3) |
| Gotowy obrys poświaty zamiast ośmiu sylwetek | 24,9 (0,0) | 25,1 (0,0) | 25,2 (0,0) | 24,9 (−1,5) | 24,5 (−1,4) |
| Łączenie prostokątów przed murami | 24,8 (+0,1) | 25,1 (+0,1) | 25,2 (−0,1) | 24,9 (−0,5) | 24,5 (0,0) |
| Szybsza minimapa | 24,8 (−0,9) | 25,1 (−0,8) | 25,2 (−0,6) | 24,9 (−0,8) | 24,5 (0,0) |
| Małe prostokąty bez wołania asemblera | 24,8 (−0,2) | 25,1 (−0,2) | 25,2 (−0,2) | 24,9 (−0,5) | 24,5 (−0,3) |
| Spis murów z zapasem | 24,8 (−0,1) | 25,1 (−0,2) | 25,2 (−0,2) | 24,9 (−0,1) | 24,5 (−0,2) |
| Ziemia bez kawałka pod paskiem | 24,8 (−0,1) | 25,1 (0,0) | 25,2 (−0,1) | 24,9 (−0,1) | 24,5 (0,0) |
| Podziemia: bez ziemi, której nie widać w czerni | 24,8 (0,0) | 25,1 (0,0) | 25,2 (0,0) | 24,9 (0,0) | 24,5 (−0,6) |
| Odrzucanie dalekiego miasta | 24,8 (−0,2) | 25,1 (−0,2) | 25,2 (0,0) | 24,9 (+0,1) | 24,5 (+0,1) |
| Litery w asemblerze | 24,9 (0,0) | 25,1 (0,0) | 25,2 (0,0) | 24,9 (−0,1) | 24,5 (−0,3) |
| Cienie w asemblerze | 24,8 (0,0) | 25,1 (+0,1) | 25,2 (0,0) | 24,9 (−0,1) | 24,5 (−0,1) |
| Postacie jako gotowy kod | 24,8 (−0,1) | 25,1 (0,0) | 25,2 (−0,1) | 24,9 (−0,4) | 24,5 (−0,4) |
| Odbicia lustrzane postaci | 24,8 (+0,1) | 25,1 (+0,1) | 25,2 (+0,1) | 24,9 (+0,2) | 24,5 (+0,1) |
| Rysowanie od przodu do tyłu z maską | 24,8 (+2,4) | 25,1 (+0,6) | 25,1 (+2,6) | 22,3 (+14,3) | 21,1 (+14,2) |
| Pociski jako sprajty sprzętowe ¹ | 24,8 (0,0) | 25,1 (0,0) | 25,2 (−1,0) | 24,9 (−0,3) | 24,5 (−0,5) |
| Bez rozbłysków czarów i trafień | 24,8 (0,0) | 25,1 (0,0) | 25,2 (0,0) | 24,9 (−1,0) | 24,5 (−1,2) |

### Rysowanie sceny: 68030 28 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 16,8 (58,2 ms) | 18,2 (53,4 ms) | 24,8 (30,2 ms) | 18,6 (54,2 ms) | 17,4 (58,1 ms) |
| **Wszystkie zwycięskie z tej grupy razem** | 17,7 (−3,2) | 19,0 (−2,7) | 24,8 (−2,7) | 22,2 (−8,9) | 19,8 (−7,4) |
| Postacie z gotowymi skokami | 16,9 (−0,3) | 18,2 (0,0) | 24,8 (0,0) | 18,8 (−0,6) | 17,5 (−0,5) |
| Gotowe obrazki liczb i tabliczek | 16,9 (−0,3) | 18,2 (−0,1) | 24,8 (−0,3) | 19,4 (−2,3) | 18,0 (−2,0) |
| Gotowy obrys poświaty zamiast ośmiu sylwetek | 16,9 (−0,1) | 18,1 (0,0) | 24,8 (+0,1) | 19,6 (−2,8) | 18,1 (−2,5) |
| Łączenie prostokątów przed murami | 16,9 (−0,1) | 18,2 (0,0) | 24,8 (−0,2) | 18,9 (−0,8) | 17,4 (−0,1) |
| Szybsza minimapa | 17,3 (−1,7) | 18,7 (−1,6) | 24,8 (−1,2) | 19,1 (−1,5) | 17,4 (0,0) |
| Małe prostokąty bez wołania asemblera | 17,0 (−0,5) | 18,3 (−0,4) | 24,8 (−0,3) | 18,9 (−0,8) | 17,4 (−0,3) |
| Spis murów z zapasem | 17,0 (−0,5) | 18,3 (−0,3) | 24,9 (−0,3) | 18,8 (−0,5) | 17,5 (−0,4) |
| Ziemia bez kawałka pod paskiem | 16,9 (−0,1) | 18,2 (−0,7) | 24,8 (−0,1) | 18,7 (−0,1) | 17,4 (0,0) |
| Podziemia: bez ziemi, której nie widać w czerni | 16,9 (0,0) | 18,2 (0,0) | 24,8 (+0,1) | 18,6 (0,0) | 17,6 (−1,0) |
| Odrzucanie dalekiego miasta | 17,0 (−0,5) | 18,3 (−0,5) | 24,8 (+0,1) | 18,6 (0,0) | 17,4 (0,0) |
| Litery w asemblerze | 16,9 (−0,1) | 18,2 (−0,1) | 24,8 (−0,1) | 18,7 (−0,2) | 17,6 (−0,7) |
| Cienie w asemblerze | 16,9 (−0,2) | 18,2 (0,0) | 24,8 (+0,1) | 18,7 (−0,3) | 17,5 (−0,3) |
| Postacie jako gotowy kod | 16,9 (−0,4) | 18,2 (−0,1) | 24,8 (−0,2) | 18,8 (−0,8) | 17,6 (−0,7) |
| Odbicia lustrzane postaci | 16,9 (0,0) | 18,2 (+0,1) | 24,8 (+0,3) | 18,5 (+0,3) | 17,4 (0,0) |
| Rysowanie od przodu do tyłu z maską | 15,7 (+4,8) | 17,7 (+1,7) | 24,8 (+5,0) | 12,8 (+24,6) | 12,4 (+23,8) |
| Pociski jako sprajty sprzętowe ¹ | 16,9 (+0,1) | 18,2 (+0,1) | 24,6 (−1,5) | 18,5 (−0,3) | 17,4 (−0,7) |
| Bez rozbłysków czarów i trafień | 16,9 (−0,1) | 18,2 (0,0) | 24,8 (+0,1) | 19,0 (−1,3) | 17,9 (−1,5) |

### Rysowanie sceny: 68020 14 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 6,7 (149,4 ms) | 7,2 (138,2 ms) | 13,2 (76,7 ms) | 8,1 (124,7 ms) | 7,9 (128,6 ms) |
| **Wszystkie zwycięskie z tej grupy razem** | 7,0 (−7,5) | 7,6 (−6,7) | 14,3 (−6,3) | 9,5 (−18,8) | 8,9 (−14,8) |
| Postacie z gotowymi skokami | 6,7 (−0,4) | 7,3 (−0,4) | 13,3 (−0,6) | 8,2 (−1,7) | 7,9 (−1,3) |
| Gotowe obrazki liczb i tabliczek | 6,7 (−0,8) | 7,3 (−0,5) | 13,3 (−0,9) | 8,4 (−4,0) | 8,0 (−2,7) |
| Gotowy obrys poświaty zamiast ośmiu sylwetek | 6,7 (+0,2) | 7,2 (+0,1) | 13,1 (0,0) | 8,5 (−6,3) | 8,2 (−5,6) |
| Łączenie prostokątów przed murami | 6,7 (−0,1) | 7,2 (−0,1) | 13,3 (−0,5) | 8,2 (−2,1) | 7,9 (−0,3) |
| Szybsza minimapa | 6,9 (−4,0) | 7,4 (−3,7) | 13,6 (−2,3) | 8,3 (−2,8) | 7,9 (0,0) |
| Małe prostokąty bez wołania asemblera | 6,7 (−0,7) | 7,3 (−0,8) | 13,3 (−0,7) | 8,2 (−1,3) | 7,9 (−0,2) |
| Spis murów z zapasem | 6,7 (−0,3) | 7,3 (−0,3) | 13,3 (−0,9) | 8,2 (−1,1) | 7,9 (−0,8) |
| Ziemia bez kawałka pod paskiem | 6,7 (−0,2) | 7,2 (−0,2) | 13,2 (−0,4) | 8,1 (−0,5) | 7,9 (−0,2) |
| Podziemia: bez ziemi, której nie widać w czerni | 6,7 (0,0) | 7,2 (+0,1) | 13,2 (0,0) | 8,1 (−0,1) | 8,0 (−2,0) |
| Odrzucanie dalekiego miasta | 6,7 (−0,7) | 7,3 (−0,9) | 13,2 (0,0) | 8,1 (0,0) | 7,9 (0,0) |
| Litery w asemblerze | 6,7 (−0,2) | 7,2 (−0,2) | 13,2 (−0,3) | 8,2 (−1,2) | 8,0 (−1,5) |
| Cienie w asemblerze | 6,7 (−0,1) | 7,2 (−0,1) | 13,2 (−0,3) | 8,1 (−0,5) | 7,9 (−0,6) |
| Postacie jako gotowy kod | 6,7 (−0,6) | 7,3 (−0,4) | 13,3 (−0,7) | 8,2 (−2,2) | 8,0 (−1,8) |
| Odbicia lustrzane postaci | 6,7 (+1,1) | 7,2 (+0,8) | 13,1 (+0,5) | 8,1 (+0,6) | 7,9 (0,0) |
| Rysowanie od przodu do tyłu z maską | 6,1 (+14,2) | 6,8 (+9,3) | 11,2 (+13,2) | 5,8 (+50,8) | 5,7 (+47,9) |
| Pociski jako sprajty sprzętowe ¹ | 6,7 (+0,1) | 7,2 (+0,2) | 12,9 (−2,4) | 8,0 (−1,0) | 7,9 (−1,4) |
| Bez rozbłysków czarów i trafień | 6,7 (0,0) | 7,2 (−0,1) | 13,2 (−0,1) | 8,2 (−1,0) | 7,9 (−1,2) |

¹ Porównane z grą, w której dołożono trzy lecące pociski, bo w zwykłych scenach pomiaru żaden nie leciał.

## Droga obrazu na ekran

| Sztuczka | Co z nią |
|---|---|
| 128 kolorów zamiast 256 | odrzucone: mały zysk, nowe grafiki |
| 64 kolory zamiast 256 | czeka: wymaga drugiego zestawu grafik |
| Lista zmienionych pól 32x32 | odrzucone: walka wolniejsza |
| Bufor obrazu wyrównany do 16 bajtów | odrzucone: bez różnicy |
| Potrójny bufor | odrzucone: bez różnicy |
| Samo przewijanie sprzętowe | odrzucone: walka wolniejsza |
| Sam osobny pasek (podział ekranu 160+40) | ptaszek PASEK NA DOLE, w podziemiach z mrokiem |
| Przewijanie sprzętowe i osobny pasek | ptaszek PASEK NA DOLE |
| Osobny pasek, pola 32x32 i 64 kolory | odrzucone: słabsze od przewijania z paskiem |
| Przewijanie, osobny pasek i 64 kolory | czeka: wymaga drugiego zestawu grafik |

### Droga obrazu na ekran: 68030 50 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 24,7 (30,8 ms) | 25,0 (28,3 ms) | 25,1 (16,5 ms) | 24,9 (30,8 ms) | 24,5 (33,5 ms) |
| 128 kolorów zamiast 256 | 24,7 (−0,3) | 25,0 (−0,2) | 25,1 (−0,1) | 24,9 (−0,3) | 24,5 (−0,4) |
| 64 kolory zamiast 256 | 24,5 (+0,3) | 25,0 (−0,3) | 25,1 (−0,3) | 24,9 (−0,7) | 24,4 (−0,5) |
| Lista zmienionych pól 32x32 | 24,7 (+0,4) | 25,0 (+0,2) | 25,1 (−0,9) | 24,9 (+0,7) | 24,5 (+0,4) |
| Bufor obrazu wyrównany do 16 bajtów | 24,7 (0,0) | 25,0 (0,0) | 25,1 (0,0) | 24,9 (−0,2) | 24,5 (−0,1) |
| Potrójny bufor | 24,8 (−0,1) | 25,0 (−0,1) | 25,1 (+0,2) | 24,9 (+0,2) | 24,5 (+0,2) |
| Samo przewijanie sprzętowe | 24,7 (−3,7) | 25,0 (−5,3) | 25,0 (+0,2) | 25,0 (+0,3) | 24,3 (+0,9) |
| Sam osobny pasek (podział ekranu 160+40) | 24,9 (−4,8) | 25,0 (−4,9) | 25,1 (−2,2) | 24,9 (−1,7) | 24,6 (−3,1) |
| Przewijanie sprzętowe i osobny pasek | 24,9 (−8,9) | 25,1 (−10,6) | 25,2 (−1,9) | 24,9 (−0,8) | 24,6 (−1,8) |
| Osobny pasek, pola 32x32 i 64 kolory | 24,5 (−4,0) | 25,0 (−4,8) | 25,1 (−3,6) | 24,9 (−1,6) | 24,5 (−3,1) |
| Przewijanie, osobny pasek i 64 kolory | 24,8 (−9,2) | 25,1 (−11,2) | 25,1 (−2,3) | 24,9 (−1,3) | 24,5 (−2,4) |

### Droga obrazu na ekran: 68030 28 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 16,6 (59,5 ms) | 18,4 (52,9 ms) | 24,5 (27,3 ms) | 19,2 (52,6 ms) | 17,6 (57,3 ms) |
| 128 kolorów zamiast 256 | 17,2 (−2,0) | 18,9 (−1,5) | 24,6 (−0,2) | 19,4 (−0,6) | 17,8 (−0,6) |
| 64 kolory zamiast 256 | 18,3 (−5,8) | 20,4 (−5,5) | 24,6 (−0,3) | 19,8 (−1,6) | 18,0 (−1,3) |
| Lista zmienionych pól 32x32 | 16,4 (+0,8) | 18,2 (+0,7) | 24,5 (−1,0) | 18,7 (+1,3) | 17,3 (+1,1) |
| Bufor obrazu wyrównany do 16 bajtów | 16,6 (0,0) | 18,4 (0,0) | 24,5 (0,0) | 19,2 (−0,3) | 17,6 (+0,1) |
| Potrójny bufor | 16,7 (0,0) | 18,4 (+0,4) | 24,5 (+1,4) | 19,0 (+0,5) | 17,3 (+1,1) |
| Samo przewijanie sprzętowe | 19,3 (−8,8) | 23,2 (−12,0) | 24,7 (+0,9) | 18,6 (+1,1) | 16,9 (+2,1) |
| Sam osobny pasek (podział ekranu 160+40) | 20,2 (−11,3) | 22,3 (−10,0) | 24,8 (−3,0) | 20,2 (−2,6) | 19,5 (−5,5) |
| Przewijanie sprzętowe i osobny pasek | 23,3 (−21,4) | 24,5 (−22,8) | 24,9 (−3,0) | 19,4 (−1,2) | 18,4 (−3,0) |
| Osobny pasek, pola 32x32 i 64 kolory | 21,8 (−15,0) | 23,9 (−14,5) | 24,7 (−5,6) | 20,6 (−3,6) | 19,7 (−6,0) |
| Przewijanie, osobny pasek i 64 kolory | 23,2 (−23,1) | 24,5 (−24,4) | 24,9 (−3,4) | 20,1 (−2,8) | 18,9 (−4,5) |

### Droga obrazu na ekran: 68020 14 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 6,8 (147,2 ms) | 7,3 (136,3 ms) | 16,5 (61,1 ms) | 8,7 (115,9 ms) | 8,3 (121,7 ms) |
| 128 kolorów zamiast 256 | 6,8 (−0,5) | 7,4 (−2,0) | 16,8 (−1,2) | 8,9 (−2,7) | 8,4 (−2,5) |
| 64 kolory zamiast 256 | 7,5 (−14,9) | 8,9 (−23,7) | 17,1 (−2,1) | 9,3 (−7,4) | 8,7 (−5,4) |
| Lista zmienionych pól 32x32 | 6,6 (+4,4) | 7,3 (−0,4) | 17,8 (−4,2) | 8,6 (+0,8) | 8,2 (+1,4) |
| Bufor obrazu wyrównany do 16 bajtów | 6,7 (+2,3) | 7,4 (−1,8) | 16,9 (−1,5) | 8,9 (−3,4) | 8,3 (−0,1) |
| Potrójny bufor | 6,7 (+1,2) | 7,4 (−1,4) | 16,3 (+0,6) | 8,7 (−0,8) | 8,3 (−0,1) |
| Samo przewijanie sprzętowe | 7,3 (−12,1) | 8,6 (−20,7) | 15,7 (+2,7) | 8,6 (+1,0) | 7,9 (+5,0) |
| Sam osobny pasek (podział ekranu 160+40) | 8,1 (−24,5) | 8,9 (−24,4) | 20,3 (−11,3) | 9,0 (−4,3) | 9,0 (−10,3) |
| Przewijanie sprzętowe i osobny pasek | 9,8 (−46,0) | 13,1 (−61,5) | 19,3 (−9,4) | 8,7 (−1,3) | 8,6 (−4,9) |
| Osobny pasek, pola 32x32 i 64 kolory | 9,0 (−36,8) | 10,0 (−37,6) | 22,9 (−17,1) | 9,3 (−7,4) | 9,4 (−14,8) |
| Przewijanie, osobny pasek i 64 kolory | 10,7 (−55,4) | 14,4 (−68,4) | 19,6 (−10,1) | 9,1 (−5,2) | 9,1 (−11,4) |

## System, logika i kompilator

| Sztuczka | Co z nią |
|---|---|
| Wyższy priorytet zadania (19) | odrzucone: prawie nic, a głodzi system |
| Bez przełączania zadań (Forbid) | odrzucone: prawie nic |
| Bez przerwań (Disable) ² | odrzucone: nie ma muzyki, myszy ani dysku |
| DMA kursora i blittera wyłączone | odrzucone: bez różnicy |
| Bez muzyki | tylko pomiar |
| Odtwarzacz modułów zamiast nagrań (atrapa) | odrzucone: muzyka zostaje |
| Paleta bez dzieleń | w grze |
| Kolory wprost do listy Coppera | w grze |
| Bez żywej wody i migotania ognia | ptaszki ŻYWA WODA i MIGOTANIE OGNIA |
| Logika po zwartych listach | odrzucone: zysk w granicach rozrzutu |
| Pola ziemi rysowane na zapas | odrzucone: średnio wolniej |
| Spis okolicy po 520 kafelków | w grze |
| Kamera co 4 piksele | odrzucone: ruch mniej gładki |
| Pętle asemblera wyrównane do 16 bajtów | w grze |
| Kompilator: -O3 tylko w logice i ziemi | w grze, w końcu tylko w logice |
| Kompilator: -O3 wszędzie | odrzucone: rysowanie sceny zwalnia |
| Kompilator: -Os wszędzie | odrzucone: wolniej |
| Kompilator: -O1 wszędzie | odrzucone: wolniej |
| Kompilator: -m68020 zamiast -m68030 | odrzucone: bez różnicy |
| Kompilator: wszystkie pętle i funkcje co 16 bajtów | odrzucone: bez różnicy |
| **Zwycięskie z tej grupy i logika po listach razem** | zestaw |

### System, logika i kompilator: 68030 50 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 24,7 (30,7 ms) | 25,0 (28,1 ms) | 25,1 (16,5 ms) | 24,9 (30,7 ms) | 24,5 (33,0 ms) |
| Wyższy priorytet zadania (19) | 24,7 (0,0) | 25,0 (+0,1) | 25,1 (0,0) | 24,9 (+0,1) | 24,5 (+0,1) |
| Bez przełączania zadań (Forbid) | 24,7 (0,0) | 25,0 (0,0) | 25,1 (0,0) | 24,9 (0,0) | 24,5 (0,0) |
| Bez przerwań (Disable) ² | – (−0,3) | – (−0,2) | – (−0,1) | – (−0,3) | – (−0,3) |
| DMA kursora i blittera wyłączone | 24,7 (0,0) | 25,0 (0,0) | 25,1 (0,0) | 24,9 (0,0) | 24,5 (0,0) |
| Bez muzyki | 24,8 (−0,1) | 25,0 (0,0) | 25,1 (0,0) | 24,9 (−0,1) | 24,5 (−0,1) |
| Odtwarzacz modułów zamiast nagrań (atrapa) | 24,7 (−0,1) | 25,0 (0,0) | 25,1 (0,0) | 24,9 (0,0) | 24,5 (−0,1) |
| Paleta bez dzieleń | 24,7 (0,0) | 25,0 (+0,1) | 25,1 (0,0) | 24,9 (+0,1) | 24,5 (−0,3) |
| Kolory wprost do listy Coppera | 24,7 (−0,2) | 25,0 (−0,2) | 25,1 (−0,2) | 24,9 (−0,2) | 24,5 (−0,2) |
| Bez żywej wody i migotania ognia | 24,6 (+0,1) | 25,0 (−0,3) | 25,1 (−0,3) | 24,9 (−0,3) | 24,5 (−1,0) |
| Logika po zwartych listach | 24,7 (+0,1) | 25,0 (+0,1) | 25,1 (0,0) | 24,9 (+0,2) | 24,5 (+0,2) |
| Pola ziemi rysowane na zapas | 24,7 (+0,6) | 25,0 (+0,5) | 25,1 (0,0) | 24,9 (+0,1) | 24,5 (+0,1) |
| Spis okolicy po 520 kafelków | 24,7 (+0,1) | 25,0 (+0,1) | 25,1 (0,0) | 24,9 (+0,1) | 24,5 (+0,1) |
| Kamera co 4 piksele | 24,7 (−0,5) | 25,0 (−0,5) | 25,1 (−0,9) | 24,9 (−0,9) | 24,5 (+0,1) |
| Pętle asemblera wyrównane do 16 bajtów | 24,7 (−0,2) | 25,0 (−0,2) | 25,1 (0,0) | 24,9 (−0,1) | 24,5 (−0,1) |
| Kompilator: -O3 tylko w logice i ziemi | 24,7 (−0,1) | 25,0 (−0,1) | 25,1 (−0,1) | 24,9 (−0,1) | 24,5 (−0,1) |
| Kompilator: -O3 wszędzie | 24,7 (−0,1) | 25,0 (−0,1) | 25,1 (−0,1) | 24,9 (+0,1) | 24,5 (+0,2) |
| Kompilator: -Os wszędzie | 24,6 (+1,7) | 25,0 (+1,1) | 25,0 (+0,7) | 24,9 (+0,9) | 24,4 (+1,4) |
| Kompilator: -O1 wszędzie | 24,7 (+0,5) | 25,0 (+0,4) | 25,1 (+0,4) | 24,9 (+0,4) | 24,4 (+1,0) |
| Kompilator: -m68020 zamiast -m68030 | 24,7 (0,0) | 25,0 (0,0) | 25,1 (0,0) | 24,9 (0,0) | 24,5 (+0,1) |
| Kompilator: wszystkie pętle i funkcje co 16 bajtów | 24,7 (0,0) | 25,0 (0,0) | 25,1 (0,0) | 24,9 (0,0) | 24,5 (0,0) |
| **Zwycięskie z tej grupy i logika po listach razem** | 24,7 (−0,8) | 25,0 (−0,7) | 25,1 (−0,4) | 24,9 (−0,5) | 24,5 (−0,9) |

### System, logika i kompilator: 68030 28 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 16,6 (59,2 ms) | 18,2 (53,1 ms) | 24,5 (27,8 ms) | 19,2 (52,4 ms) | 17,8 (56,5 ms) |
| Wyższy priorytet zadania (19) | 16,8 (−0,5) | 18,4 (−0,2) | 24,5 (+0,2) | 19,2 (0,0) | 17,8 (+0,1) |
| Bez przełączania zadań (Forbid) | 16,7 (−0,4) | 18,2 (−0,2) | 24,7 (−0,2) | 19,2 (−0,3) | 17,8 (−0,1) |
| Bez przerwań (Disable) ² | – (−0,8) | – (−0,8) | – (−0,4) | – (−0,6) | – (−0,8) |
| DMA kursora i blittera wyłączone | 16,8 (−0,5) | 18,4 (−0,1) | 24,5 (−0,3) | 19,1 (+0,2) | 17,7 (+0,2) |
| Bez muzyki | 16,7 (−0,4) | 18,4 (−0,1) | 24,5 (+0,6) | 19,2 (0,0) | 17,8 (−0,1) |
| Odtwarzacz modułów zamiast nagrań (atrapa) | 16,7 (−0,3) | 18,4 (−0,3) | 24,5 (+0,3) | 19,2 (0,0) | 17,8 (+0,1) |
| Paleta bez dzieleń | 16,6 (+0,1) | 18,3 (+0,3) | 24,5 (0,0) | 19,2 (−0,1) | 18,1 (−0,8) |
| Kolory wprost do listy Coppera | 16,9 (−1,2) | 18,5 (−0,6) | 24,5 (−1,5) | 19,3 (−0,5) | 18,0 (−0,7) |
| Bez żywej wody i migotania ognia | 17,0 (−1,3) | 18,5 (−0,7) | 24,5 (−0,5) | 19,4 (−0,7) | 18,5 (−2,2) |
| Logika po zwartych listach | 16,7 (−0,1) | 18,3 (0,0) | 24,5 (+0,2) | 19,1 (+0,2) | 17,7 (+0,3) |
| Pola ziemi rysowane na zapas | 16,4 (+1,0) | 18,1 (+0,8) | 24,5 (−1,0) | 19,1 (+0,1) | 17,8 (+0,2) |
| Spis okolicy po 520 kafelków | 16,8 (−0,4) | 18,4 (−0,3) | 24,9 (−0,2) | 19,1 (+0,3) | 17,7 (+0,3) |
| Kamera co 4 piksele | 17,0 (−1,5) | 18,7 (−1,3) | 24,5 (−1,9) | 19,7 (−1,6) | 17,8 (+0,2) |
| Pętle asemblera wyrównane do 16 bajtów | 17,1 (−1,7) | 18,9 (−1,6) | 24,6 (−0,5) | 19,2 (−0,2) | 17,8 (−0,1) |
| Kompilator: -O3 tylko w logice i ziemi | 16,9 (−0,7) | 18,4 (−0,4) | 24,5 (−0,1) | 19,2 (−0,1) | 17,9 (−0,3) |
| Kompilator: -O3 wszędzie | 17,0 (−1,3) | 18,4 (−0,4) | 24,5 (+0,5) | 19,2 (−0,1) | 17,7 (+0,2) |
| Kompilator: -Os wszędzie | 15,4 (+4,9) | 17,4 (+3,2) | 24,4 (+2,0) | 18,3 (+2,4) | 16,9 (+3,0) |
| Kompilator: -O1 wszędzie | 16,4 (+0,9) | 18,0 (+1,0) | 24,5 (+1,0) | 18,9 (+0,7) | 17,3 (+1,8) |
| Kompilator: -m68020 zamiast -m68030 | 16,6 (+0,1) | 18,2 (0,0) | 24,7 (−0,2) | 19,2 (−0,1) | 17,8 (+0,1) |
| Kompilator: wszystkie pętle i funkcje co 16 bajtów | 16,7 (−0,2) | 18,2 (0,0) | 24,7 (−0,1) | 19,2 (−0,1) | 17,8 (+0,1) |
| **Zwycięskie z tej grupy i logika po listach razem** | 17,5 (−3,1) | 19,3 (−2,9) | 24,8 (−0,8) | 19,6 (−1,2) | 18,6 (−2,2) |

### System, logika i kompilator: 68020 14 MHz

| Sztuczka | Marsz | Polowanie | Postój | Walka | Walka w lochu |
|---|---|---|---|---|---|
| *gra 0.8 bez zmian* | 6,7 (148,0 ms) | 7,3 (134,9 ms) | 16,2 (61,9 ms) | 8,8 (114,4 ms) | 8,3 (120,2 ms) |
| Wyższy priorytet zadania (19) | 6,7 (−0,5) | 7,4 (−0,7) | 16,3 (−0,3) | 8,7 (+0,3) | 8,3 (+0,1) |
| Bez przełączania zadań (Forbid) | 6,7 (−1,5) | 7,4 (−1,2) | 16,7 (−2,4) | 8,8 (−0,7) | 8,3 (−0,7) |
| Bez przerwań (Disable) ² | – (−2,6) | – (−2,6) | – (−1,2) | – (−2,4) | – (−2,5) |
| DMA kursora i blittera wyłączone | 6,7 (+1,0) | 7,4 (−1,0) | 16,7 (−2,0) | 8,8 (−0,7) | 8,3 (0,0) |
| Bez muzyki | 6,7 (−0,9) | 7,3 (+1,1) | 16,6 (−1,5) | 8,9 (−2,2) | 8,4 (−1,1) |
| Odtwarzacz modułów zamiast nagrań (atrapa) | 6,7 (+1,2) | 7,3 (+0,6) | 17,0 (−2,9) | 8,9 (−2,1) | 8,4 (−0,2) |
| Paleta bez dzieleń | 6,7 (−0,2) | 7,2 (+2,1) | 16,4 (−0,6) | 8,9 (−1,9) | 8,7 (−4,6) |
| Kolory wprost do listy Coppera | 7,0 (−5,4) | 7,6 (−5,1) | 17,2 (−3,5) | 8,9 (−2,4) | 8,6 (−3,5) |
| Bez żywej wody i migotania ognia | 6,9 (−4,3) | 7,5 (−2,0) | 16,6 (−1,4) | 9,0 (−2,6) | 9,2 (−10,7) |
| Logika po zwartych listach | 6,7 (+0,2) | 7,3 (+0,7) | 16,8 (−2,3) | 8,8 (−0,8) | 8,4 (−0,4) |
| Pola ziemi rysowane na zapas | 6,7 (+0,3) | 7,3 (+1,9) | 16,9 (−2,7) | 8,9 (−1,4) | 8,4 (−0,5) |
| Spis okolicy po 520 kafelków | 6,7 (+0,7) | 7,3 (+0,5) | 16,5 (−1,3) | 8,8 (−0,7) | 8,4 (−0,1) |
| Kamera co 4 piksele | 6,9 (−3,9) | 7,5 (−2,1) | 17,7 (−5,2) | 9,0 (−3,3) | 8,3 (+0,2) |
| Pętle asemblera wyrównane do 16 bajtów | 6,7 (+0,8) | 7,3 (+0,6) | 16,4 (−0,5) | 8,8 (−0,2) | 8,4 (−0,2) |
| Kompilator: -O3 tylko w logice i ziemi | 6,8 (−1,1) | 7,5 (−1,9) | 17,3 (−3,9) | 8,9 (−1,3) | 8,4 (−0,7) |
| Kompilator: -O3 wszędzie | 6,8 (−2,8) | 7,5 (−2,6) | 16,8 (−2,1) | 8,8 (−0,7) | 8,4 (−0,9) |
| Kompilator: -Os wszędzie | 6,1 (+14,5) | 6,9 (+8,7) | 15,3 (+3,6) | 8,2 (+7,4) | 7,9 (+7,6) |
| Kompilator: -O1 wszędzie | 6,5 (+4,1) | 7,1 (+5,2) | 16,5 (−1,2) | 8,5 (+2,8) | 8,1 (+4,0) |
| Kompilator: -m68020 zamiast -m68030 | 6,7 (+0,7) | 7,3 (+0,1) | 16,3 (−0,3) | 8,8 (−1,1) | 8,3 (+0,4) |
| Kompilator: wszystkie pętle i funkcje co 16 bajtów | 6,7 (+1,0) | 7,4 (−1,3) | 16,5 (−1,2) | 8,8 (−1,0) | 8,4 (−0,2) |
| **Zwycięskie z tej grupy i logika po listach razem** | 7,0 (−6,6) | 7,6 (−4,7) | 16,5 (−1,2) | 9,0 (−2,9) | 9,0 (−8,4) |

² Bez przerwań licznik klatek stoi, więc znany jest tylko czas pracy na klatkę.
