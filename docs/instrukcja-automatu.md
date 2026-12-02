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
  Gdy cennik nie ma żadnej daty, a skan leży w podfolderze z rocznikiem — weź rok z nazwy tego
  folderu i zapisz w uwagach źródła, skąd pochodzi („rok z folderu na Dysku”). Gdy nie ma ani
  daty, ani rocznika, nie zgaduj: pomiń ten skan, zostaw go w rejestrze jako
  `"status": "czeka-na-rok"` i zapytaj Konrada w podsumowaniu.
- Ceny w euro i zł: sprawdź, czy zł = euro × kurs dealera. Netto/brutto: × 1,22 (VAT 22%).
- **Ceny w obcej walucie (DEM, USD, euro, cokolwiek) wchodzą do bazy wyłącznie wtedy, gdy kurs
  jest podany na samym skanie.** Dotyczy to zwłaszcza cenników marek niemieckich z lat 90.,
  gdzie ceny bywają w markach lub dolarach. Kursu nie szukaj na własną rękę — ani w sieci, ani
  w tabelach NBP, ani w pamięci, ani w innych cennikach z tego samego roku. Nie ma kursu na
  skanie → nie wpisujesz tego cennika w ogóle: do rejestru wpada ze statusem `pominiety`
  i uwagą „brak kursu na skanie”, a Konrad dostaje o tym jedno zdanie. Gdy kurs jest, zapisz
  go w polu `kursWaluty` (albo `kursEUR`) razem z `walutaPodstawowa` i `cenaWalutaPodstawowa`,
  a w `cena` przelicz na złote.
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

1. Znajdź wszystkie foldery „do wpisania” na Dysku Konrada:
   `search_files` z `title contains 'do wpisania' and mimeType = 'application/vnd.google-apps.folder'`.
   Nie zaszywaj jednego id na stałe. Konrad trzyma skany w folderze `Cenniki\do wpisania` na
   komputerze, a Google Drive for desktop synchronizuje go do gałęzi **Komputery → <nazwa
   komputera>**, nie do „Mój dysk”. Każdy podłączony komputer (laptop, PC) dostaje własną gałąź
   i własne id, więc wyszukiwanie po nazwie obejmuje je wszystkie naraz, także folder w „Mój
   dysk”, gdyby Konrad wrzucił coś przez przeglądarkę albo z telefonu.
   Znane id na 2.12.2026: laptop `1x9e4uuVa6aFS4D5fLGJ9u3cfEUnbyg2Z`, „Mój dysk”
   `13O2gDk-Q5TlsiyTW_I2Xt0sUOV7I2yJC`.
   Pliki pobieraj z całego poddrzewa każdego z tych folderów (`'<id>' in ancestors`), bo wewnątrz
   są podfoldery z rocznikiem.
   Obok bywa folder „wpisane”, ale **nie próbuj nic tam przenosić**: foldery zsynchronizowane
   z komputera powstały poza konektorem, więc Drive zwraca dla nich
   `canMoveItemWithinDrive: false` i każda próba przeniesienia zostanie odrzucona. Konrad
   przekłada pliki ręcznie, jeśli w ogóle chce; automat opiera się wyłącznie na rejestrze.
2. Pobierz `https://ilekosztowal.github.io/data/_wpisane-skany.json` (narzędziem WebFetch —
   powłoka kontenera **nie ma** dostępu do ilekosztowal.github.io, egress proxy zwraca 403).
   Odrzuć pliki, których `fileId` już tam jest. Jeśli nic nie zostało — zakończ bez żadnych
   zmian i bez powiadomienia.
3. Pogrupuj pozostałe skany w cenniki.
   - **Podfolder z rocznikiem** (`do wpisania\1998\…`) mówi, z którego roku są ceny. Traktuj to
     jako wskazówkę Konrada, nie jako dane ze skanu: rok w bazie nadal bierzesz z cennika, gdy
     cennik datę ma. Gdy cennik daty nie ma, rocznik z nazwy folderu wystarczy — nie pytaj
     wtedy o rok, tylko odnotuj w uwagach źródła „rok z folderu na Dysku”.
   - Rocznik **nie** oznacza jednego cennika: w jednym roku może ich być kilka. Jeśli nazwy mają
     wspólny przedrostek przed ostatnim `-<liczba>` (`opel-wotex-1998-1.jpg` + `-2.jpg`), to
     jeden cennik. Przy nazwach bez sensu (zrzuty z Facebooka typu `530272386_4106…_n.jpg`)
     obejrzyj skany i pogrupuj po treści: ten sam dealer, ta sama marka, ciągłość tabeli,
     nagłówki „cd.”. Gdy nie da się rozstrzygnąć, potraktuj każdy skan jako osobny cennik
     i napisz Konradowi, że grupowanie było niepewne.
   - Jeden przebieg = maksymalnie 2 cenniki; resztę zostaw na następny raz i napisz o tym.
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
11. Przenieś przerobione skany z „do wpisania” do „wpisane”, zachowując podfolder z rocznikiem
    (`wpisane\1998\…`), i nadaj im nazwę źródła (np. `opel-wotex-1998-s1.jpg`).
    **Zanim spróbujesz, sprawdź `canMoveItemWithinDrive` danego pliku** (`get_file_metadata`).
    Dla plików w folderach zsynchronizowanych z komputera Drive zwraca `false` i odrzuci każde
    przeniesienie — nie ponawiaj i nie kombinuj obejściami. Wtedy napisz Konradowi jednym
    zdaniem, które pliki zostały w „do wpisania” i że musi je przełożyć sam; rejestr i tak
    pilnuje, żeby nie trafiły do bazy drugi raz. Gdy `canMoveItemWithinDrive` jest `true`
    (pliki wrzucone przez konektor), przenieś je normalnie przez `update_file`.
12. Napisz Konradowi krótkie podsumowanie: **wylicz, co dokładnie weszło** — nazwa źródła,
    liczba wersji, marki, nazwa pliku danych i prefiks id — co pominięte i dlaczego, oraz
    potwierdzenie, że jest na ilekosztowal.github.io. Dopisz, które skany udało się przenieść
    do „wpisane”, a które nie. Gdy nie było nic do zrobienia — nie pisz nic.

## Czego automat nie robi sam

- Nie zmienia `index.html`.
- Nie kasuje niczego na Dysku. Przenosi do „wpisane” tylko te pliki, dla których Drive na to
  pozwala; o reszcie informuje. Rejestr jest ostatecznym śladem, nie położenie pliku.
- Nie zgaduje roku cen — pyta (chyba że rocznik wynika z nazwy podfolderu).
- Nie szuka kursu waluty poza skanem. Brak kursu na skanie = cennik w obcej walucie nie wchodzi.
- Nie wgrywa cennika, którego nie potrafi odczytać na tyle, żeby liczba wierszy zgadzała się
  z liczbą cen.
