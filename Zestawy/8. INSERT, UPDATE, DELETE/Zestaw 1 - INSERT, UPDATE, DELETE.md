# Zestaw 5 — Modyfikowanie danych: `INSERT`, `UPDATE` i `DELETE`

**Baza:** Twoja kopia **`warsztat_<twój login>`** na serwerze szkolnym (np. `warsztat_jakant`) | **Narzędzie:** phpMyAdmin → zakładka **SQL**
**Materiał pomocniczy:** ściąga „INSERT, UPDATE i DELETE”
**Odpowiedzi:** plik `Zestaw 5 - odpowiedzi.md` — zaglądaj dopiero **po** rozwiązaniu zadania.
**Zakres:** `INSERT` (lista kolumn, wiele wierszy, `DEFAULT`, `NULL`, AUTO_INCREMENT), `UPDATE` (kilka kolumn, obliczenia, `NULL`),
`DELETE`, ograniczenia (`NOT NULL`, `UNIQUE`, `CHECK`, `ENUM`, klucze obce), reguły `CASCADE` / `SET NULL` / `RESTRICT`,
`TRUNCATE`, podzapytania w `UPDATE`/`DELETE`, `INSERT … SELECT`, transakcje.

Baza to program warsztatu samochodowego w Witkowie: klienci, ich samochody, mechanicy, cennik usług, zlecenia napraw
i pozycje (usługi wykonane w ramach naprawy).

**Tabele w bazie:**

| Tabela | Co zawiera | Klucze obce i reguły |
|---|---|---|
| `klienci` | 30 klientów: `id`, `imie`, `nazwisko`, `telefon` (UNIQUE), `email` (UNIQUE, może być NULL), `miasto` (DEFAULT 'Witkowo'), `rabat` (DEFAULT 0, CHECK 0–30), `data_rejestracji` (DEFAULT dziś) | — |
| `samochody` | 35 aut: `id`, `id_klienta`, `rejestracja` (UNIQUE), `marka`, `model`, `rok_produkcji` (CHECK 1960–2027), `paliwo` (ENUM, DEFAULT 'benzyna'), `przebieg` (DEFAULT 0) | `id_klienta` → `klienci.id` **ON DELETE CASCADE**, ON UPDATE CASCADE |
| `mechanicy` | 7 mechaników: `id`, `imie`, `nazwisko`, `stawka_godzinowa` (DEFAULT 80.00), `data_zatrudnienia` | — |
| `naprawy` | 83 zlecenia: `id`, `id_samochodu`, `id_mechanika` (może być NULL), `opis`, `data_przyjecia` (DEFAULT dziś), `data_zakonczenia`, `status` (ENUM, DEFAULT 'przyjeta') | `id_samochodu` → `samochody.id` **RESTRICT**; `id_mechanika` → `mechanicy.id` **ON DELETE SET NULL** |
| `uslugi` | 23 usługi (cennik): `id`, `nazwa` (UNIQUE), `kategoria` (ENUM), `cena` (CHECK > 0), `czas_min` (DEFAULT 60), `aktywna` (DEFAULT 'T') | — |
| `pozycje_naprawy` | 110 pozycji: `id_naprawy` + `id_uslugi` (**klucz złożony**), `ilosc` (DEFAULT 1), `cena` (z dnia naprawy) | `id_naprawy` → `naprawy.id` **ON DELETE CASCADE**; `id_uslugi` → `uslugi.id` **RESTRICT** |
| `archiwum_napraw` | 3 wpisy testowe: `id`, `id_naprawy`, `rejestracja`, `opis`, `data_zakonczenia`, `data_archiwizacji` (DEFAULT teraz) | **brak** kluczy obcych |

**Zasady:**
- Pracujesz na **własnej kopii** bazy — inni jej nie widzą, a Ty nie widzisz cudzych. Jeśli coś pójdzie bardzo źle
  (np. `DELETE` bez `WHERE`), **zgłoś się do nauczyciela** — przywróci kopię. Nie próbuj „naprawiać” danych na oko.
- **Najpierw SELECT, potem zmiana.** Przed `UPDATE`/`DELETE` uruchom `SELECT *` z **tym samym** `WHERE` albo kliknij
  **Symuluj zapytanie** — zobaczysz, ile wierszy zmienisz.
- **Sprawdź się sam.** Po każdym zadaniu napisz **własny SELECT**, który pokaże efekt zmiany (np. `SELECT *` z tym
  samym `WHERE`), i oceń, czy dane wyglądają tak, jak trzeba. Dopiero potem rozwiń **Kontrolę** pod zadaniem
  i porównaj z oczekiwanym wynikiem — jest tam też gotowy SELECT kontrolny, gdyby Twój pokazywał coś innego.
- **SELECT sprawdzający uruchamiaj osobno**, w **pustym** oknie SQL. Jeśli wkleisz go razem z `UPDATE`/`DELETE`,
  phpMyAdmin pokaże tylko komunikat z `UPDATE`/`DELETE`, a wyniku SELECT-a — nie.
- Zadania dotyczą **różnych** wierszy, więc możesz je robić w dowolnej kolejności (wyjątek: 24 przed 25), a wynik
  kontroli od kolejności nie zależy. Nie rób jednego zadania dwa razy — np. podwyżka o 10% wykonana dwa razy to +21%.
- Zadania z ⚠️ **mają się nie udać**. Zapisz w zeszycie **numer błędu** i jednym zdaniem, **co go spowodowało**.
- **Nie odznaczaj** pola „Włącz sprawdzanie kluczy obcych” pod oknem SQL.
- `dziś` w wynikach kontroli = dzisiejsza data. Wartości `id` nowych wierszy mogą się u Ciebie różnić — dlatego kontrole ich nie pokazują.
- Postęp widzi nauczyciel — sprawdzarka czyta Twoją kopię bazy.

---

## Część I — Rozgrzewka: jeden wiersz, jedno polecenie

Proste `INSERT`, `UPDATE` i `DELETE`. W każdym zadaniu zmieniasz jeden lub dwa wiersze.

**Zadanie 1.** Do warsztatu przyszedł nowy klient: **Oliwer Baran**, telefon **698765432**, mieszka w Witkowie, e-maila nie podał.
Dodaj go do tabeli `klienci`. Podaj **tylko te kolumny, które naprawdę musisz** — resztę niech uzupełni baza.

<details><summary>Podpowiedź</summary>

Wystarczą trzy kolumny: `imie`, `nazwisko`, `telefon`. Pozostałe:
`id` nada AUTO_INCREMENT, `miasto` ma wartość domyślną `'Witkowo'`, `rabat` — `0`, `data_rejestracji` — dzisiejszą datę,
a `email` (bez wartości domyślnej, ale może być pusty) dostanie `NULL`. Telefon to tekst (`char`) — w apostrofach.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| imie | nazwisko | miasto | rabat | email | data_rejestracji |
|---|---|---|---|---|---|
| Oliwer | Baran | Witkowo | 0 | NULL | *dziś* |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT imie, nazwisko, miasto, rabat, email, data_rejestracji
FROM klienci
WHERE telefon = '698765432';
```

</details>

**Zadanie 2.** Pan **Jan Kowalski** (telefon 601234567) został stałym klientem — od dziś ma **10% rabatu**.

<details><summary>Podpowiedź</summary>

W bazie jest **dwóch** Kowalskich! Warunek musi trafić w dokładnie jedną osobę — użyj kolumny **unikalnej**
(`telefon`) albo `id`. Zanim zmienisz, sprawdź `SELECT * FROM klienci WHERE …` z tym samym warunkiem.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| imie | nazwisko | telefon | rabat |
|---|---|---|---|
| Jan | Kowalski | 601234567 | 10 |
| Marek | Kowalski | 611234567 | 0 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT imie, nazwisko, telefon, rabat
FROM klienci
WHERE nazwisko = 'Kowalski';
```

</details>

**Zadanie 3.** Warsztat przestaje montować haki holownicze — od dwóch lat nikt nie zamówił tej usługi.
Usuń usługę **Montaż haka holowniczego** z cennika (tabela `uslugi`).

<details><summary>Podpowiedź</summary>

`DELETE FROM tabela WHERE warunek;` Najpierw uruchom `SELECT * FROM uslugi WHERE nazwa = 'Montaż haka holowniczego';`
— jeśli zwraca dokładnie 1 wiersz, zamień `SELECT *` na `DELETE`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| ile |
|---|
| 0 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT COUNT(*) AS ile
FROM uslugi
WHERE nazwa LIKE 'Montaż%';
```

</details>

**Zadanie 4.** Pan **Marek Kowalski** przyjechał na przegląd. Licznik jego Skody Octavii (**PGN2M88**) pokazuje **154300** km —
zaktualizuj przebieg.

<details><summary>Podpowiedź</summary>

Liczbę wpisujemy **bez apostrofów i bez spacji** (`154300`, nie `'154 300'`). Rejestracja to tekst — w apostrofach.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| rejestracja | marka | model | przebieg |
|---|---|---|---|
| PGN2M88 | Skoda | Octavia | 154300 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT rejestracja, marka, model, przebieg
FROM samochody
WHERE rejestracja = 'PGN2M88';
```

</details>

**Zadanie 5.** Piekarnia pana **Grzegorza Kłosa** (telefon 607890123) kupiła dwa nowe auta dostawcze: **Fiat Doblo**, rok **2026**,
rejestracje **PGN7K01** i **PGN7K02**. Oba są fabrycznie nowe (przebieg 0) i jeżdżą na benzynę.
Dodaj oba samochody **jednym** poleceniem `INSERT`. Kolumn `paliwo` i `przebieg` **nie podawaj** — sprawdź, co wpisze baza.

<details><summary>Podpowiedź</summary>

Najpierw znajdź id klienta: `SELECT id FROM klienci WHERE telefon = '607890123';`.
Kilka wierszy w jednym `INSERT`: `VALUES (…), (…);` — nawiasy oddzielone przecinkiem.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| rejestracja | marka | model | rok_produkcji | paliwo | przebieg | id_klienta |
|---|---|---|---|---|---|---|
| PGN7K01 | Fiat | Doblo | 2026 | benzyna | 0 | 9 |
| PGN7K02 | Fiat | Doblo | 2026 | benzyna | 0 | 9 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT rejestracja, marka, model, rok_produkcji, paliwo, przebieg, id_klienta
FROM samochody
WHERE rejestracja LIKE 'PGN7K0%';
```

</details>

**Zadanie 6.** Od **4 stycznia 2027** w warsztacie zaczyna pracę **Kacper Szymański**. Stawki jeszcze nie ustalono — dostaje
**stawkę domyślną**. Dodaj go **bez listy kolumn**: `INSERT INTO mechanicy VALUES (…);` — tak jak w wielu arkuszach
egzaminacyjnych.

<details><summary>Podpowiedź</summary>

Bez listy kolumn podajesz wartość dla **każdej** kolumny, w kolejności z zakładki **Struktura**:
`id, imie, nazwisko, stawka_godzinowa, data_zatrudnienia`. Za `id` wpisz `NULL` (AUTO_INCREMENT nada numer),
za stawkę — słowo `DEFAULT` (bez apostrofów). Datę zapisujemy `'RRRR-MM-DD'`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| id | imie | nazwisko | stawka_godzinowa | data_zatrudnienia |
|---|---|---|---|---|
| 8 | Kacper | Szymański | 80.00 | 2027-01-04 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT *
FROM mechanicy
WHERE nazwisko = 'Szymański';
```

</details>

**Zadanie 7.** Pani **Ewa Szulc** (telefon 602345678) prosi o usunięcie swojego adresu e-mail — nie chce dostawać wiadomości.
Klientka **zostaje** w bazie, znika tylko e-mail.

<details><summary>Podpowiedź</summary>

To nie jest `DELETE` (usunąłby całą klientkę!), tylko `UPDATE … SET email = NULL`. `NULL` piszemy **bez apostrofów**.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| imie | nazwisko | email |
|---|---|---|
| Ewa | Szulc | NULL |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT imie, nazwisko, email
FROM klienci
WHERE telefon = '602345678';
```

</details>

**Zadanie 8.** Zlecenie nr **76** (BMW, „Hałas przy hamowaniu”) przejmuje **Dariusz Mazur** (id 3) i od razu zaczyna pracę.
Ustaw w tym zleceniu **jednym** poleceniem: mechanika na Mazura **i** status na `w trakcie`.

<details><summary>Podpowiedź</summary>

Kilka kolumn w `SET` oddzielamy **przecinkiem**: `SET kolumna1 = …, kolumna2 = …`. Nie łącz ich słowem `AND`!

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| id | id_mechanika | status |
|---|---|---|
| 76 | 3 | w trakcie |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT id, id_mechanika, status
FROM naprawy
WHERE id = 76;
```

</details>

## Część II — Ograniczenia i klucze obce: przewidź, uruchom, wyjaśnij

Tu baza **broni się przed złymi danymi**. Część poleceń ma się nie udać — wtedy zapisz w zeszycie **numer błędu** i jednym zdaniem, **co go spowodowało**, a potem popraw polecenie. Przy usuwaniu **najpierw przewiduj**, co stanie się z wierszami w innych tabelach.

**Zadanie 9.** Nowa klientka **Natalia Górska** z Gniezna (e-mail **n.gorska@gmail.com**) podała w formularzu telefon **612345678**.
Dodaj ją do tabeli `klienci`.

⚠️ **To polecenie ma się nie udać.** Zapisz numer błędu i nazwę klucza z komunikatu. Sprawdź SELECT-em, czyj to numer.

Klientka pomyliła cyfry — poprawny numer to **699111222**. Dodaj ją jeszcze raz z poprawnym numerem.

<details><summary>Podpowiedź</summary>

Kolumna `telefon` jest `UNIQUE` (zobacz zakładkę **Struktura** → **Indeksy**). Czyj to numer:
`SELECT imie, nazwisko FROM klienci WHERE telefon = '612345678';`

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| imie | nazwisko | telefon | email | miasto |
|---|---|---|---|---|
| Natalia | Górska | 699111222 | n.gorska@gmail.com | Gniezno |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT imie, nazwisko, telefon, email, miasto
FROM klienci
WHERE nazwisko = 'Górska';
```

</details>

**Zadanie 10.** Pani **Ewa Szulc** (id 4) kupiła drugi samochód. Dane z formularza: **Kia Ceed**, rejestracja **PGN4S02**,
rok produkcji **2052**, paliwo **gaz**, przebieg **12000**. Wpisz je do tabeli `samochody` **dokładnie tak, jak są w formularzu**.

⚠️ Baza odrzuci polecenie **dwa razy**. Za każdym razem zapisz numer błędu i popraw **tylko to**, na co wskazuje komunikat.
Właściwy rok to **2025**, a w bazie paliwo gazowe to `LPG`.

<details><summary>Podpowiedź</summary>

Kolumna `paliwo` to `ENUM` — dozwolone wartości zobaczysz w zakładce **Struktura**. Rok łamie ograniczenie `CHECK`
o nazwie `rok_od_1960_do_2027` — sama nazwa mówi, co sprawdza.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| rejestracja | marka | model | rok_produkcji | paliwo | przebieg |
|---|---|---|---|---|---|
| PGN4S02 | Kia | Ceed | 2025 | LPG | 12000 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT rejestracja, marka, model, rok_produkcji, paliwo, przebieg
FROM samochody
WHERE rejestracja = 'PGN4S02';
```

</details>

**Zadanie 11.** Pan **Henryk Malinowski** przyjechał swoim Fordem Focusem (**PGN4H55**). Przyjmij auto do naprawy i od razu przypisz
**Sebastiana Krawczyka** (id 6). Daty przyjęcia i statusu **nie podawaj**.

Najpierw spróbuj dodać naprawę, podając **tylko** `id_samochodu` i `id_mechanika`.
⚠️ Zapisz numer błędu i nazwę kolumny z komunikatu. Potem dodaj naprawę jeszcze raz z opisem **Stuki w zawieszeniu**.

<details><summary>Podpowiedź</summary>

Id samochodu: `SELECT id FROM samochody WHERE rejestracja = 'PGN4H55';`.
W zakładce **Struktura** tabeli `naprawy` zobacz, które kolumny mają `Null: Nie` i **nie** mają wartości domyślnej.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| id_samochodu | id_mechanika | opis | data_przyjecia | data_zakonczenia | status |
|---|---|---|---|---|---|
| 6 | 6 | Stuki w zawieszeniu | *dziś* | NULL | przyjeta |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT id_samochodu, id_mechanika, opis, data_przyjecia, data_zakonczenia, status
FROM naprawy
WHERE id_samochodu = 6 AND id > 83;
```

</details>

**Zadanie 12.** Dwoje klientów prosi o usunięcie swoich danych (RODO): **Zofia Lis** (tel. 608901234) i **Tomasz Wrona** (tel. 609012345).

**Zanim cokolwiek usuniesz:** sprawdź SELECT-ami, czy mają samochody i czy te samochody były naprawiane.
Zapisz w zeszycie **przewidywanie**: co stanie się z ich autami? Reguła klucza obcego `samochody_klienci` to
`ON DELETE CASCADE`.

Potem usuń oboje — każde **osobnym** poleceniem — i porównaj komunikat phpMyAdmina z tym, co naprawdę zniknęło.

<details><summary>Podpowiedź</summary>

Auta klienta: `SELECT * FROM samochody WHERE id_klienta = (SELECT id FROM klienci WHERE telefon = '609012345');`
Naprawy tych aut: `SELECT * FROM naprawy WHERE id_samochodu IN (…);`

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| klienci | auta_pana_wrony |
|---|---|
| 0 | 0 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT
  (SELECT COUNT(*) FROM klienci WHERE telefon IN ('608901234', '609012345')) AS klienci,
  (SELECT COUNT(*) FROM samochody WHERE rejestracja IN ('PSL1W23', 'PSL1W24')) AS auta_pana_wrony;
```

</details>

**Zadanie 13.** O usunięcie danych prosi też pani **Barbara Nowicka** (tel. 610123456). Spróbuj ją usunąć tak samo jak w zadaniu 12.

⚠️ **Polecenie ma się nie udać.** Zapisz: numer błędu, **nazwę tabeli** z komunikatu i wyjaśnij jednym–dwoma zdaniami,
dlaczego błąd dotyczy tabeli `naprawy`, choć usuwałeś klientkę. Czy usunęło się chociaż jej auto?

<details><summary>Podpowiedź</summary>

Prześledź łańcuch: `klienci` → (CASCADE) → `samochody` → (?) → `naprawy`. Jaką regułę ma klucz `naprawy_samochody`?
Sprawdź w **Struktura** → **Widok relacyjny** tabeli `naprawy`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| klientka | jej_auto |
|---|---|
| 1 | 1 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT
  (SELECT COUNT(*) FROM klienci WHERE telefon = '610123456') AS klientka,
  (SELECT COUNT(*) FROM samochody WHERE rejestracja = 'PGN2N22') AS jej_auto;
```

</details>

**Zadanie 14.** Mechanik **Ryszard Kaczmarek** odszedł z pracy. Usuń go z tabeli `mechanicy`.

Przed usunięciem **policz SELECT-em**, przy ilu naprawach jest wpisany, i zapisz przewidywanie: co będzie w kolumnie
`naprawy.id_mechanika` tych napraw? Reguła klucza obcego `naprawy_mechanicy` to `ON DELETE SET NULL`.

<details><summary>Podpowiedź</summary>

Id pana Kaczmarka: `SELECT id FROM mechanicy WHERE nazwisko = 'Kaczmarek';`. Naprawy: `… WHERE id_mechanika = 4`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| kaczmarek | zakonczone_bez_mechanika |
|---|---|
| 0 | 12 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT
  (SELECT COUNT(*) FROM mechanicy WHERE nazwisko = 'Kaczmarek') AS kaczmarek,
  (SELECT COUNT(*) FROM naprawy WHERE id_mechanika IS NULL AND status = 'zakonczona') AS zakonczone_bez_mechanika;
```

</details>

**Zadanie 15.** Recepcja wpisała dwa razy to samo zlecenie: naprawy nr **79** i **80** dotyczą tego samego Renault Megane
(PGN5K19) i mają te same usługi. Usuń **duplikat — naprawę nr 80**.

Najpierw przewidź: co stanie się z pozycjami tej naprawy w tabeli `pozycje_naprawy`? Sprawdź SELECT-em, ile ich jest.

<details><summary>Podpowiedź</summary>

Pozycje: `SELECT * FROM pozycje_naprawy WHERE id_naprawy = 80;`. Reguła klucza `pozycje_naprawy` → **Widok relacyjny**
tabeli `pozycje_naprawy`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| id | pozycji |
|---|---|
| 79 | 2 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT n.id, COUNT(p.id_uslugi) AS pozycji
FROM naprawy n
LEFT JOIN pozycje_naprawy p ON p.id_naprawy = n.id
WHERE n.id IN (79, 80)
GROUP BY n.id;
```

</details>

**Zadanie 16.** Warsztat oddaje regenerację alternatorów firmie zewnętrznej. Spróbuj usunąć usługę **Regeneracja alternatora** z cennika.

⚠️ **Ma się nie udać.** Zapisz numer błędu i nazwę klucza obcego z komunikatu.

Usługi nie da się usunąć, bo występuje w historii napraw. Zamiast tego **wycofaj ją z cennika**: ustaw w kolumnie
`aktywna` wartość `N`.

<details><summary>Podpowiedź</summary>

Porównaj z zadaniem 3. Kto „trzyma” tę usługę? `SELECT * FROM pozycje_naprawy WHERE id_uslugi = 12;`

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| nazwa | cena | aktywna |
|---|---|---|
| Regeneracja alternatora | 450.00 | N |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT nazwa, cena, aktywna
FROM uslugi
WHERE nazwa = 'Regeneracja alternatora';
```

</details>

**Zadanie 17.** W naprawie nr **73** (Mazda 3, „Nie działają światła mijania”) mechanik wymienił **jeszcze jedną żarówkę**.
Spróbuj dodać do tej naprawy pozycję „Wymiana żarówki” (id usługi **13**, cena **25.00**).

⚠️ **Ma się nie udać** — zapisz numer błędu i nazwę klucza. Dlaczego? Zamiast nowej pozycji **zwiększ o 1 ilość**
w pozycji, która już istnieje.

<details><summary>Podpowiedź</summary>

Klucz główny `pozycje_naprawy` to **para** (`id_naprawy`, `id_uslugi`). Zwiększanie: `SET ilosc = ilosc + 1`.
W `WHERE` muszą być **obie** kolumny klucza.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| id_naprawy | id_uslugi | ilosc | cena |
|---|---|---|---|
| 73 | 13 | 2 | 25.00 |
| 73 | 14 | 1 | 250.00 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT id_naprawy, id_uslugi, ilosc, cena
FROM pozycje_naprawy
WHERE id_naprawy = 73;
```

</details>

**Zadanie 18.** Pan **Henryk Malinowski** (tel. 603456789) wynegocjował rabat **40%**. Spróbuj go ustawić.

⚠️ **Ma się nie udać.** Zapisz numer błędu i nazwę ograniczenia. Jaki największy rabat dopuszcza baza?
Ustaw panu Malinowskiemu właśnie taki.

<details><summary>Podpowiedź</summary>

Nazwa ograniczenia mówi wszystko. Pełną treść zobaczysz poleceniem `SHOW CREATE TABLE klienci;`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| imie | nazwisko | rabat |
|---|---|---|
| Henryk | Malinowski | 30 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT imie, nazwisko, rabat
FROM klienci
WHERE telefon = '603456789';
```

</details>

**Zadanie 19.** Naprawa nr **71** (Volkswagen Polo, wymiana rozrządu) jest skończona. Mechanik zapisał na karcie datę zakończenia
**2026-10-31**. Ustaw w tej naprawie status `zakonczona` i tę datę — jednym poleceniem.

⚠️ Baza odrzuci polecenie. Zapisz numer błędu i nazwę ograniczenia, a potem sprawdź **datę przyjęcia** tej naprawy.
Czy po błędzie zmienił się chociaż status? Mechanik pomylił miesiąc — właściwa data to **2026-11-30**.

<details><summary>Podpowiedź</summary>

Ograniczenie `zakonczenie_po_przyjeciu` porównuje **dwie kolumny** tego samego wiersza.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| id | data_przyjecia | data_zakonczenia | status |
|---|---|---|---|
| 71 | 2026-11-12 | 2026-11-30 | zakonczona |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT id, data_przyjecia, data_zakonczenia, status
FROM naprawy
WHERE id = 71;
```

</details>

## Część III — Kilka tabel naraz: podzapytania, INSERT … SELECT, transakcje

Warunki i wartości bierzemy z innych tabel. Nie wpisuj numerów „z głowy” — tam, gdzie zadanie każe, użyj podzapytania.

**Zadanie 20.** Pani **Agnieszka Dudek** (tel. 604567890) dzwoni, że wyjeżdża, i odwołuje **wszystkie swoje przyjęte** naprawy
(status `przyjeta`). Zmień ich status na `anulowana`. Pozostałe naprawy pani Dudek (np. zakończone) mają zostać bez zmian.

Nie sprawdzaj numerów aut ani napraw ręcznie — warunek zbuduj z **podzapytań**: klientka → jej samochody → ich naprawy.

<details><summary>Podpowiedź</summary>

Buduj od środka. Najpierw uruchom samo:
`SELECT id FROM samochody WHERE id_klienta = (SELECT id FROM klienci WHERE telefon = '604567890');` — powinny wyjść 2 auta.
Potem wstaw je w `WHERE id_samochodu IN (…)` i dopisz warunek na status.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| id | rejestracja | status |
|---|---|---|
| 8 | PSL6D11 | zakonczona |
| 77 | PSL6D10 | anulowana |
| 78 | PSL6D11 | anulowana |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT n.id, s.rejestracja, n.status
FROM naprawy n
JOIN samochody s ON n.id_samochodu = s.id
JOIN klienci k ON s.id_klienta = k.id
WHERE k.telefon = '604567890'
ORDER BY n.id;
```

</details>

**Zadanie 21.** Pan **Adam Sikora** sprzedał swojego Opla Astrę (**PGN5S12**) pani **Karolinie Jabłońskiej** (tel. 606789012).
Zmień właściciela auta. Id nowej właścicielki wstaw **podzapytaniem** po numerze telefonu — nie wpisuj liczby ręcznie.

<details><summary>Podpowiedź</summary>

Podzapytanie może stać po prawej stronie `=` w `SET`, jeśli zwraca **jedną** wartość: `SET id_klienta = (SELECT id FROM …)`.
**Nie zapomnij o `WHERE`** — bez niego wszystkie auta w bazie zmienią właściciela! Przed uruchomieniem kliknij
**Symuluj zapytanie** — powinien być dopasowany 1 wiersz.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| rejestracja | marka | model | imie | nazwisko |
|---|---|---|---|---|
| PGN5S12 | Opel | Astra | Karolina | Jabłońska |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT s.rejestracja, s.marka, s.model, k.imie, k.nazwisko
FROM samochody s
JOIN klienci k ON s.id_klienta = k.id
WHERE s.rejestracja = 'PGN5S12';
```

</details>

**Zadanie 22.** Rano kierownik rozdziela pracę: **wszystkie przyjęte naprawy** (status `przyjeta`), które **nie mają jeszcze mechanika**,
dostaje **Łukasz Pawlak** (id 5).

Uważaj na dwie pułapki: (1) jak w SQL sprawdza się „brak wartości”? (2) **zakończone** naprawy bez mechanika
(np. po odejściu pana Kaczmarka) mają zostać bez zmian.

<details><summary>Podpowiedź</summary>

„Brak wartości” to `IS NULL`. Porównanie `= NULL` nigdy nie jest prawdą — polecenie się wykona bez błędu,
ale zmieni **0** wierszy. Najpierw sprawdź `SELECT * FROM naprawy WHERE …` z Twoim warunkiem.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| nieprzydzielone | naprawy_pawlaka |
|---|---|
| 0 | 13 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT
  (SELECT COUNT(*) FROM naprawy WHERE status = 'przyjeta' AND id_mechanika IS NULL) AS nieprzydzielone,
  (SELECT COUNT(*) FROM naprawy WHERE id_mechanika = 5) AS naprawy_pawlaka;
```

</details>

**Zadanie 23.** W naprawie nr **75** (Kia Sportage, „Przegląd przed zimą”) mechanik wymienił też olej. Dodaj do tej naprawy pozycję
**Wymiana oleju i filtra** w **aktualnej cenie z cennika**.

Nie przepisuj ręcznie ani ceny, ani id usługi — użyj `INSERT … SELECT` z tabeli `uslugi`. Ilości nie podawaj.

<details><summary>Podpowiedź</summary>

Zamiast `VALUES (…)` piszesz zwykłego SELECT-a. Kolumny SELECT-a trafiają po kolei do kolumn z nawiasu po nazwie tabeli.
Numer naprawy to **stała** w SELECT-cie: `SELECT 75, id, cena FROM uslugi WHERE …`. Najpierw uruchom sam SELECT.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| id_naprawy | nazwa | ilosc | cena |
|---|---|---|---|
| 75 | Przegląd serwisowy | 1 | 200.00 |
| 75 | Wymiana oleju i filtra | 1 | 180.00 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT p.id_naprawy, u.nazwa, p.ilosc, p.cena
FROM pozycje_naprawy p
JOIN uslugi u ON p.id_uslugi = u.id
WHERE p.id_naprawy = 75
ORDER BY u.nazwa;
```

</details>

**Zadanie 24.** Tabela `archiwum_napraw` zawiera tylko trzy wpisy testowe z wdrożenia programu. Wyczyść ją poleceniem **`TRUNCATE`**
(nie `DELETE`!).

Odpowiedz w zeszycie: od jakiego numeru `id` zacznie się teraz numeracja? Czym `TRUNCATE` różni się od `DELETE` bez `WHERE`?
**Zrób to zadanie przed zadaniem 25.**

<details><summary>Podpowiedź</summary>

`TRUNCATE TABLE nazwa;` — bez `WHERE`, zawsze czyści całą tabelę. phpMyAdmin zapyta „Czy na pewno…?”.
Masz prawo do `TRUNCATE` **tylko** na tej jednej tabeli.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść (zaraz po `TRUNCATE`, przed zadaniem 25):

| wierszy |
|---|
| 0 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT COUNT(*) AS wierszy
FROM archiwum_napraw;
```

</details>

**Zadanie 25.** Skopiuj do `archiwum_napraw` naprawy **zakończone w 2025 roku** — liczy się **data zakończenia**!
Dla każdej takiej naprawy wstaw: numer naprawy (`id_naprawy`), numer rejestracyjny auta, opis i datę zakończenia.
`id` i `data_archiwizacji` niech uzupełnią się same.

Numer rejestracyjny jest w tabeli `samochody` — potrzebny będzie `JOIN`. Naprawy **zostają** w tabeli `naprawy`.

<details><summary>Podpowiedź</summary>

Najpierw napisz i uruchom sam SELECT (4 kolumny w tej samej kolejności co w nawiasie `INSERT`). Gdy wynik jest dobry,
dopisz nad nim `INSERT INTO archiwum_napraw (…)`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| wierszy | pierwsze_id | ostatnie_id |
|---|---|---|
| 34 | 1 | 34 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT COUNT(*) AS wierszy, MIN(id) AS pierwsze_id, MAX(id) AS ostatnie_id
FROM archiwum_napraw;
```

</details>

**Zadanie 26.** Kierownik pyta: „Co by się stało, gdyby ktoś przez pomyłkę wykonał `DELETE FROM naprawy;` bez `WHERE`?”
Sprawdzimy to **bezpiecznie**, bez utraty danych.

1. Napisz SELECT, który policzy wiersze w tabelach `naprawy` i `pozycje_naprawy`, uruchom go i zapisz obie liczby.
2. Wklej **cały blok naraz** (trzy polecenia w jednym oknie SQL) i kliknij **Wykonaj**:
   ```sql
   START TRANSACTION;
   DELETE FROM naprawy;
   ROLLBACK;
   ```
3. Uruchom swój SELECT jeszcze raz. Czy coś zniknęło?
4. Wklej jeszcze raz cały blok z punktu 2, ale **nie klikaj Wykonaj** — kliknij **Symuluj zapytanie**.
   Ile wierszy usunąłby ten `DELETE`?
5. Która **jeszcze** tabela straciłaby wtedy wszystkie wiersze i dlaczego?

⚠️ **Nigdy** nie uruchamiaj samego `DELETE FROM naprawy;` — tylko w bloku z `START TRANSACTION` i `ROLLBACK`.

<details><summary>Podpowiedź</summary>

phpMyAdmin po wykonaniu bloku pokazuje komunikat tylko **ostatniego** polecenia (`ROLLBACK`), dlatego liczby sprawdzasz
osobnym SELECT-em. „Symuluj zapytanie” niczego nie zmienia — tylko liczy wiersze, które polecenie by objęło.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść: **te same liczby przed blokiem i po nim** (na świeżej kopii: 83 napraw i 110 pozycji — u Ciebie mogą być inne po wcześniejszych zadaniach).

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT
  (SELECT COUNT(*) FROM naprawy) AS naprawy,
  (SELECT COUNT(*) FROM pozycje_naprawy) AS pozycje;
```

</details>

**Zadanie 27.** **Michał Zając** (id 7) zrezygnował po okresie próbnym. Jego **otwarte** naprawy (status `w trakcie`) przejmuje
**Krzysztof Wójcik** (id 1), a potem pana Zająca trzeba usunąć z tabeli `mechanicy`.

Zrób obie zmiany w **jednej transakcji** — jeden blok: `START TRANSACTION;` … `COMMIT;`.
Zastanów się nad **kolejnością** poleceń: co by się stało, gdybyś najpierw usunął mechanika?

<details><summary>Podpowiedź</summary>

Kolejność: najpierw `UPDATE` (przepisz naprawy), potem `DELETE` (usuń mechanika). Cały blok wklej naraz.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| zajac | przejete_przez_wojcika |
|---|---|
| 0 | 2 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT
  (SELECT COUNT(*) FROM mechanicy WHERE id = 7) AS zajac,
  (SELECT COUNT(*) FROM naprawy WHERE id IN (69, 70) AND id_mechanika = 1) AS przejete_przez_wojcika;
```

</details>

**Zadanie 28.** W naprawie nr **72** (Audi A6, „Piszczą hamulce”) klient zrezygnował ze **wszystkich usług diagnostycznych**
— zostaje sama wymiana klocków. Usuń z tej naprawy pozycje, których usługa należy do kategorii `diagnostyka`.

W `pozycje_naprawy` nie ma kategorii — użyj **podzapytania** do tabeli `uslugi`.

<details><summary>Podpowiedź</summary>

`SELECT id FROM uslugi WHERE kategoria = 'diagnostyka'` zwraca listę id → `id_uslugi IN (…)`.
Warunek na numer naprawy jest **obowiązkowy** — bez niego znikną pozycje diagnostyczne ze wszystkich napraw!

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| nazwa | kategoria | cena |
|---|---|---|
| Wymiana klocków hamulcowych | mechanika | 220.00 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT u.nazwa, u.kategoria, p.cena
FROM pozycje_naprawy p
JOIN uslugi u ON p.id_uslugi = u.id
WHERE p.id_naprawy = 72;
```

</details>

## Część IV — W stylu egzaminu INF.03

Na egzaminie każde zapytanie jest opisane jednym zdaniem, a Ty zapisujesz je w pliku `kwerendy.txt`. Tu zapisz je w zeszycie, a potem uruchom.

**Zadanie 29.** **Zapytanie 1:** wstawiające do tabeli `uslugi` usługę **Ozonowanie wnętrza** z kategorii **klimatyzacja** w cenie
**99 zł**. Pozostałe pola mają przyjąć wartości domyślne.

<details><summary>Podpowiedź</summary>

„Pozostałe pola mają przyjąć wartości domyślne” = **nie wymieniaj ich** w liście kolumn.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| nazwa | kategoria | cena | czas_min | aktywna |
|---|---|---|---|---|
| Ozonowanie wnętrza | klimatyzacja | 99.00 | 60 | T |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT nazwa, kategoria, cena, czas_min, aktywna
FROM uslugi
WHERE nazwa = 'Ozonowanie wnętrza';
```

</details>

**Zadanie 30.** **Zapytanie 2:** zwiększające o **10%** ceny wszystkich usług z kategorii **opony**.

<details><summary>Podpowiedź</summary>

Nowa wartość może zależeć od starej: `SET cena = cena * 1.1`. Uruchom **tylko raz** — każde uruchomienie to kolejne +10%.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| nazwa | cena |
|---|---|
| Naprawa przebitej opony | 66.00 |
| Przechowanie opon | 165.00 |
| Wymiana opon | 132.00 |
| Wyważanie kół | 88.00 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT nazwa, cena
FROM uslugi
WHERE kategoria = 'opony'
ORDER BY nazwa;
```

</details>

**Zadanie 31.** **Zapytanie 3:** usuwające z tabeli `naprawy` wszystkie naprawy o statusie **anulowana** przyjęte **przed 1 stycznia 2026**.

<details><summary>Podpowiedź</summary>

Dwa warunki naraz → `AND`. Data w apostrofach, porównanie `<` (przed). Najpierw SELECT z tym samym `WHERE`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| rok | anulowane |
|---|---|
| 2026 | 2 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT YEAR(data_przyjecia) AS rok, COUNT(*) AS anulowane
FROM naprawy
WHERE status = 'anulowana' AND data_przyjecia < '2026-11-01'
GROUP BY rok;
```

</details>

**Zadanie 32.** **Zapytanie 4:** zwiększające o **5%** stawkę godzinową mechaników zatrudnionych **przed 2020 rokiem**.

<details><summary>Podpowiedź</summary>

„Przed 2020 rokiem” = `data_zatrudnienia < '2020-01-01'` albo `YEAR(data_zatrudnienia) < 2020`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| imie | nazwisko | data_zatrudnienia | stawka_godzinowa |
|---|---|---|---|
| Paweł | Lewandowski | 2017-09-01 | 94.50 |
| Dariusz | Mazur | 2019-05-15 | 89.25 |
| Krzysztof | Wójcik | 2012-03-01 | 99.75 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT imie, nazwisko, data_zatrudnienia, stawka_godzinowa
FROM mechanicy
WHERE data_zatrudnienia < '2020-01-01'
ORDER BY nazwisko;
```

</details>

## Zadania z gwiazdką ⭐

Dla szybszych. Łączą kilka rzeczy naraz.

**Zadanie 33.** Pani **Danuta Czarnecka** przyjechała Toyotą Yaris (**PGN6T19**) — „Piszczą hamulce”. Przyjmij auto do naprawy
(mechanik **Paweł Lewandowski**, id 2) i **w tym samym bloku** dodaj do tej naprawy dwie pozycje: **Diagnostyka
komputerowa** i **Wymiana klocków hamulcowych** — w cenach z cennika.

Nie sprawdzaj numeru nowej naprawy. Użyj funkcji `LAST_INSERT_ID()` — zwraca id wiersza ostatnio wstawionego
**w tym samym połączeniu** (czyli w tym samym bloku w phpMyAdmin).

<details><summary>Podpowiedź</summary>

Dwa polecenia w jednym oknie SQL: `INSERT INTO naprawy …;` a pod nim `INSERT INTO pozycje_naprawy … SELECT LAST_INSERT_ID(), id, cena FROM uslugi WHERE nazwa IN (…);`.
Uruchomione osobno nie zadziałają — nowe „Wykonaj” to nowe połączenie, a w nim `LAST_INSERT_ID()` zwraca 0.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| opis | status | id_mechanika | pozycji | razem |
|---|---|---|---|---|
| Piszczą hamulce | przyjeta | 2 | 2 | 340.00 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT n.opis, n.status, n.id_mechanika, COUNT(p.id_uslugi) AS pozycji, SUM(p.cena) AS razem
FROM naprawy n
LEFT JOIN pozycje_naprawy p ON p.id_naprawy = n.id
WHERE n.id_samochodu = (SELECT id FROM samochody WHERE rejestracja = 'PGN6T19') AND n.id > 83
GROUP BY n.id;
```

</details>

**Zadanie 34.** Warsztat zaprasza właścicieli **wszystkich aut elektrycznych** na bezpłatny przegląd. Dla każdego auta elektrycznego
utwórz **jednym poleceniem** nową naprawę z opisem **Przegląd układu wysokiego napięcia**, przypisaną do
**Sebastiana Krawczyka** (id 6). Data przyjęcia i status — domyślne.

<details><summary>Podpowiedź</summary>

Jak w zadaniu 23, tylko SELECT zwraca kilka wierszy — tyle napraw powstanie. Stałe (`6`, opis) wpisz w SELECT.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| rejestracja | marka | model | status | id_mechanika |
|---|---|---|---|---|
| PGN3W17 | Tesla | Model 3 | przyjeta | 6 |
| PSL2M20 | Nissan | Leaf | przyjeta | 6 |
| PSL3W25 | Hyundai | Kona | przyjeta | 6 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT s.rejestracja, s.marka, s.model, n.status, n.id_mechanika
FROM naprawy n
JOIN samochody s ON n.id_samochodu = s.id
WHERE n.opis = 'Przegląd układu wysokiego napięcia'
ORDER BY s.rejestracja;
```

</details>

**Zadanie 35.** Klienci, którzy mają **co najmniej 5 zakończonych napraw** (we wszystkich swoich autach razem), dostają rabat **15%** —
ale tylko jeśli ich obecny rabat jest **mniejszy** (nikomu nie obniżamy).

Zrób to **jednym** poleceniem `UPDATE` z podzapytaniem (`JOIN`, `GROUP BY … HAVING`).

<details><summary>Podpowiedź</summary>

Najpierw sam SELECT: id klientów z co najmniej 5 zakończonymi naprawami (połącz `samochody` z `naprawy`, grupuj po
`id_klienta`, `HAVING COUNT(*) >= 5`). Powinny wyjść 3 osoby. Potem `UPDATE … WHERE rabat < 15 AND id IN (…)`.

</details>

<details><summary>Kontrola — rozwiń dopiero po sprawdzeniu własnym SELECT-em</summary>

Powinno wyjść:

| imie | nazwisko | rabat |
|---|---|---|
| Robert | Bielecki | 15 |
| Wiesław | Pietrzak | 15 |

Gotowy SELECT kontrolny (uruchom osobno, w pustym oknie SQL):

```sql
SELECT imie, nazwisko, rabat
FROM klienci
WHERE rabat = 15
ORDER BY nazwisko;
```

</details>
