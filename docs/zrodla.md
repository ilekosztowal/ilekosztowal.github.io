# Cenniki już wgrane (sprawdzaj przed dopisaniem nowego)

Skrót do wykrywania duplikatów. Pełne opisy i uwagi: dokument projektu Claude
`claude/baza-cennikow-zrodla.md`.

| Źródło | Rok cen | Plik danych | Prefiks id |
|---|---|---|---|
| Ceny nowych samochodów w Polsce, Info-Ekspert, s. 238–241 | 1993 (lipiec) | data/info-ekspert-1993.json | IE-1993- |
| „Mazda 121L”, prezentacja modelu, magazyn AUTO s. 17 | 1994 (2.07) | data/auto-1994-mazda-121.json | AM94- |
| Auto Katalog 1997, s. 269–271 (Eurotax) | 1996 (1.09) | data/ak-1997.json | AK-1997- |
| Cennik Polonez nr 2/97, Centrum Daewoo | 1997 (1.02) | data/cenniki-1997-1998.json | PL-1997- |
| Fiat, PolinCar Nowy Sącz/Limanowa | 1997 (1.07) | data/fiat-polincar-1997.json | FP-1997- |
| Daewoo, Salon D.U. Lublin | 1997 | data/daewoo-du-1997.json | DU-1997- |
| Renault, Carrara s.c. Lublin | 1998 | data/cenniki-1997-1998.json | RC-1998- |
| Cennik Polonez, Polmozbyt Lublin | 1998 | data/cenniki-1997-1998.json | PL-1998- |
| Škoda Felicia, Auto-Wimar s.c. | 1998 | data/skoda-autowimar-1998.json | SW-1998- |
| Fiat, Autosalony Posicz Lublin | 1998 | data/fiat-posicz-1998.json | FPL-1998- |
| Opel, dealer Wotex Lublin, KONTYNGENT '98 | 1998 (do 31.03) | data/opel-wotex-1998.json | OW-1998- |
| Renault, „Kontyngent 1998”, Auto Fus Warszawa | 1998 | data/renault-auto-fus-1998.json | AF-1998- |
| Fiat Auto Poland / Viamot, cennik opcji nr 1/1a/98 | 1998 (od 2.01) | data/fiat-viamot-opcje-1998.json | FV-1998- |
| Tabela gazetowa (tytuł nieznany), fragment Daewoo–Polonez | 1998 | data/tabela-1998-a.json | T98A- |
| Samochody Świata 2000, s. 436–438 | 1999 (24.09) | data/samochody-swiata-2000.json | SW-1999- |
| Samochody Świata 2001, s. 383–385 | 2000 | data/samochody-swiata-2001.json | SW-2000- |
| Auto Świat Katalog Nowości 2000, tabela Hondy | 2000 | data/honda-2000.json | HN-2000- |
| Auto Świat Katalog Nowości 2001 (Nissan Primera) | 2001 | data/ask-nowosci-2001.json | ASK-2001- |
| Auto Świat nr 34, test Audi allroad 2.5 TDI, s. 26 | 2001 | data/audi-allroad-as-nr34-2001.json | AST34-2001- |
| Auto Świat Katalog Testy 2001, s. 94 (Peugeot 206 S16) | 2001 | data/as-katalog-testy-2001.json | KT-2001- |
| Artykuł prasowy „Czas premier” (tytuł pisma nieznany) | 2001 | data/prasa-czas-premier-2001.json | PR-2001- |
| Cennik Daewoo-FSO | 2001 (8.10) | data/daewoo-fso-2001.json | DF-2001-10- |
| Auto Świat Katalog Nowości 2002 (wiele stron) | 2002 | data/ask-nowosci-2002.json | ASK-2002- |
| Auto Świat Market nr 17/18, Ceny w salonach | 2003 (IV) | data/asm-2003-04.json | ASM-2003-04- |
| Auto Moto 8/2003, auta 30–40 tys. PLN | 2003 (VII) | data/auto-moto-2003-08.json | AM-2003-08- |

Luki: 1990–1992 i 1995 — brak cenników.
- „Auto Motor i Sport” 1/1999, s. 23, test Alfy Romeo 166 2.0 Twin Spark: 1 wersja, 111 460 zł + dopłaty i dane techniczne — data/ams-test-1999-01.json, AMS-1999-01-. Ceny przeliczone w piśmie z ITL (100 ITL = 0,2107 PLN). Pominięto oceny punktowe, hałas i cenę OC.
- „Auto Świat” nr 34/1996 (21.08), s. 20–21, test Fiata Cinquecento Sporting 1100: 1 wersja, 23 800 zł + wyposażenie i dane techniczne — data/auto-swiat-1996-34.json, AS34-1996-.
- „Auto Świat” nr 8/2001 (21.02), s. 20–23, porównanie Lexusa LS 430 (314 000 zł) i Mercedesa S 430 (350 600 zł) + wyposażenie i dane techniczne — data/auto-swiat-2001-08.json, AS8-2001-.
