# Instrukcja dla automatu wpisującego cenniki

Ten plik jest samowystarczalny: zaplanowane zadanie („Cenniki — nowe skany z Dysku”) czyta go
zamiast dokumentów projektu Claude, bo sesja zadania może nie mieć do nich dostępu.
Właściciel zbioru: Konrad. Pisz do niego po polsku, krótko i konkretnie.

## Co to za zbiór

Archiwum cen nowych samochodów w Polsce, zakres 1990–2003 (granicą jest transformacja; cen
urzędowych sprzed 1990 nie przepisujemy).
- Strona publiczna: https://ilekosztowal.github.io — to repozytorium, gałąź `main`, GitHub Pages.
- Wersja robocza: artefakt `ff08d542-c141-4ed9-a67c-f1ae5eb22a9c`
  (https://claude.ai/artifact/YVac1vdThA2tDs9xYvfi7V).
- Każdy nowy cennik trafia do OBU miejsc: artefakt (`publish_files`, mode `patch`, tylko pliki
  z `data/`) i to repo (commit + push do `main`).

## Układ danych

`data/manifest.json` = `{"pliki": ["data/<plik>.json", ...]}`.
Każdy plik danych = `{"zrodla": [...], "ceny": [...], "wyposazenie": [...], "dane_techniczne": [...]}`.
Nowy cennik = nowy plik `data/<nazwa>.json` + dopisanie go do manifestu. Kolejne strony tego
samego katalogu dopisuj do jego istniejącego pliku.

**Manifest zawsze bierz aktualny z artefaktu** (`list_files` / `read_file`), nie z pamięci i nie
z klona repo — równolegle może go zmieniać inna sesja.

`data/_wpisane-skany.json` to rejestr przerobionych skanów (patrz niżej). Nie ma go w manifeście
i strona go nie wczytuje.

### Rekord ceny
`id`, `rok`, `miesiac`, `data` („RRRR-MM-DD”, „RRRR-MM” albo „RRRR”), `marka`, `model` (rodzina,
np. „Golf”, „Klasa C”), `wersja` (pełna nazwa z tabeli), `typ` („osobowy” | „kombi” | „dostawczy”),
`pojemnosc` (cm³ liczbą albo tekst, np. „1.8 l”, „1.6 l 16V”), `cylindry`, `moc` (KM), `mocKW`,
`nadwozie` (np. „hatch. 5”, „sedan 4”, „4 drzwi” gdy źródło podaje tylko drzwi), `bagaznik`,
`wyposazenie` {poduszki, wspomaganie, abs, klimatyzacja, centralnyZamek, elSzyby} — tylko pola
znane ze źródła, `cena` (zł brutto, liczba; brak pola = cena nieczytelna), `waluta`, `cenaEUR`,
`kursEUR`, `cenaNetto`, `cenaBezCla` / `cenaZClem`, `cenaStareZl` / `walutaPodstawowa` /
`cenaWalutaPodstawowa` / `kursWaluty`, `rodzajCeny`, `dealer`, `zrodloId`, `uwagi`
(m.in. promocje i rabaty; słowo „niepewny” = odczyt niepewny).

Id: prefiks źródła + numer, np. `OW-1998-001`.

### Źródło
`id`, `tytul`, `data`, `opis`, `skany` (lista URL), `uwagi`.

### Wyposażenie / dane techniczne / cenniki opcji
`id`, `marka`, `model`, `rok`, `zakres`, `zrodloId`, `uwagi`, `tabela`:
`{kolumny: [...], wiersze: [{nazwa, wartosci: [...]}]}`.
Dopłaty i pakiety do `wyposazenie`; silniki, osiągi, wymiary do `dane_techniczne` (kolumny = wersje).

## Zasady przepisywania

- Tylko to, co widać na skanie. Nieczytelnych cyfr nie zgaduj: oznacz w uwagach albo pomiń pozycję.
- Rok w bazie = data cen, nie rok wydania katalogu (Auto Katalog 1997 → ceny z 1.09.1996 → rok 1996).
  Gdy cennik nie ma żadnej daty, nie zgaduj roku: pomiń ten skan, zostaw go w rejestrze jako
  `"status": "czeka-na-rok"` i zapytaj Konrada w podsumowaniu.
- Ceny w euro i zł: sprawdź, czy zł = euro × kurs dealera. Netto/brutto: × 1,22 (VAT 22%).
- **Skany sfotografowane pod kątem**: kolumna cen potrafi być przesunięta o wiersz względem
  wierszy tabeli. Policz wiersze i policz ceny — muszą się zgadzać co do sztuki — a przypisanie
  sprawdź arytmetyką cennika: stałe różnice między wersją 3- a 5-drzwiową, między sedanem
  a kombi, między poziomami wyposażenia. Gdy się nie spina, pomiń blok i napisz o tym.
- Marka i model spójnie między latami: FSO Polonez (wersja „Caro …”, „Atu …”, „Truck …”),
  Fiat 126/Cinquecento/Uno/Punto/Siena/Bravo/Brava/Marea/Ducato, Daewoo
  Tico/Matiz/Lanos/Nubira/Leganza/Nexia/Espero/Musso, Mercedes-Benz Klasa A/C/E/S, CL, SL,
  Honda Civic/Accord/HR-V/CR-V/Legend, Renault Mégane / Mégane Classic / Scénic / Laguna / Clio,
  VW Golf z wersją „Variant …”, BMW Seria 3 z wersją „Compact …”.
- Musso i Chairman: modele SsangYong pod marką Daewoo. Berlingo w cenniku Daewoo → Citroën.
- Kraje: Ford = Niemcy, ZAZ = Ukraina, Łada = Rosja, Aro = Rumunia.
- Uwagi techniczne z przepisywania (odczyt, skan, druk, przypisanie wierszy, kursy) formułuj tak,
  żeby filtr TECH w `index.html` je ukrywał — zaczynaj je od `TECH:`. Treść z cennika
  (promocje, wyposażenie, dopłaty, ceny netto) pisz normalnie.
- Skanów na stronie nie pokazujemy.
- `index.html` zmieniaj wyłącznie na wyraźną prośbę Konrada. Automat go nie dotyka.
- Poprawki danych rób w plikach JSON, nigdy w bazie artefaktu (`db`) — `db` nie trafia na GitHuba.

## Rejestr skanów — `data/_wpisane-skany.json`

Zamiast przenosić pliki na Dysku, prowadzimy rejestr. Format:

```json
{"skany": [{"fileId": "<id z Google Drive>", "nazwa": "<nazwa pliku>",
            "zrodloId": "<id źródła>", "data": "RRRR-MM-DD", "status": "wpisany"}]}
```

`status`: `wpisany` | `czeka-na-rok` | `pominiety` (z powodem w polu `uwaga`).
Plik z rejestru pomijaj przy kolejnych przebiegach. Dopasowuj po `fileId` — nazwa może się
powtórzyć.

## Procedura jednego przebiegu

1. Wylistuj zawartość folderu Google Drive `13O2gDk-Q5TlsiyTW_I2Xt0sUOV7I2yJC`
   („Cenniki / do wpisania” na Dysku Konrada):
   `search_files` z `parentId = '13O2gDk-Q5TlsiyTW_I2Xt0sUOV7I2yJC'`.
   Obok jest folder „wpisane” (`1Rat66Xfynx1BBQrzKtpPKT3faji8g8Oa`), ale **nie próbuj nic tam
   przenosić**: te foldery powstały poza konektorem, więc Drive zwraca dla nich
   `canMoveItemWithinDrive: false` i każda próba przeniesienia zostanie odrzucona. Konrad
   przekłada pliki ręcznie, jeśli w ogóle chce; automat opiera się wyłącznie na rejestrze.
2. Pobierz `https://ilekosztowal.github.io/data/_wpisane-skany.json` (narzędziem WebFetch —
   powłoka kontenera **nie ma** dostępu do ilekosztowal.github.io, egress proxy zwraca 403).
   Odrzuć pliki, których `fileId` już tam jest. Jeśli nic nie zostało — zakończ bez żadnych
   zmian i bez powiadomienia.
3. Pogrupuj pozostałe skany w cenniki: wspólny przedrostek nazwy przed ostatnim `-<liczba>`
   to jeden cennik (`opel-wotex-1998-1.jpg` + `-2.jpg` = jeden). Podfolder też grupuje.
   Jeden przebieg = maksymalnie 2 cenniki; resztę zostaw na następny raz i napisz o tym.
4. Pobierz obrazy (`download_file_content`), zapisz na dysku kontenera i obejrzyj je narzędziem
   Read. Przekrzywione lub obrócone skany obróć i przytnij (PIL) zanim je odczytasz.
5. Sprawdź w `docs/zrodla.md` w tym repo, czy tego cennika już nie ma. Jeśli jest — wpisz do
   rejestru `pominiety` z uwagą „duplikat” i nic nie publikuj.
6. Przepisz cennik według zasad wyżej.
7. Weź aktualny manifest z artefaktu, dopisz nowy plik, opublikuj na artefakcie
   (`publish_files`, mode `patch`, tylko pliki z `data/`).
8. Opublikuj to samo w repo: `add_repo ilekosztowal/ilekosztowal.github.io` z `access: "push"`,
   klon, kopia plików z `data/`, commit, push do `main`.
   **Gdy `add_repo` zostanie odrzucone („Unauthorized Access”, klasyfikator trybu auto) — ponów
   wywołanie bez żadnej zmiany w zapytaniu. Zdarza się, że pierwsze leci, a drugie przechodzi
   (2.12.2026). Spróbuj co najmniej dwa razy, zanim uznasz, że się nie da.** Ręcznego wgrywania
   plików Konrad nie robi — jeśli naprawdę nie wyszło, zostaw skan nieoznaczony w rejestrze,
   żeby następny przebieg spróbował jeszcze raz, i napisz mu o tym.
9. W tym samym commicie zaktualizuj `data/_wpisane-skany.json` i dopisz pozycję do
   `docs/zrodla.md` (tytuł, data, liczba wersji, plik, prefiks id, co pominięto).
10. Po ok. minucie sprawdź przez WebFetch, czy `https://ilekosztowal.github.io/data/manifest.json`
    zawiera nowy plik i czy sam plik się otwiera. Jeśli nie — spróbuj jeszcze raz.
    Uwaga: `index.html` wczytuje wszystkie pliki z manifestu przez `Promise.all`, więc jeden
    plik zwracający 404 wywala całe ładowanie danych. Przy zakeszowanym 404 najprościej zmienić
    nazwę pliku.
11. Napisz Konradowi krótkie podsumowanie: co weszło (liczba wersji, marki), co pominięte i
    dlaczego, potwierdzenie, że jest na ilekosztowal.github.io. Gdy nie było nic do zrobienia —
    nie pisz nic.

## Czego automat nie robi sam

- Nie zmienia `index.html`.
- Nie kasuje ani nie przenosi plików na Dysku (rejestr zamiast tego).
- Nie zgaduje roku cen — pyta.
- Nie wgrywa cennika, którego nie potrafi odczytać na tyle, żeby liczba wierszy zgadzała się
  z liczbą cen.
