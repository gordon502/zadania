# Zestaw 5 — odpowiedzi

**Baza:** `warsztat_<login>`. Każde polecenie zostało uruchomione na bazie — komunikaty i wyniki są prawdziwe
(MariaDB 11, phpMyAdmin 5.2). W komunikatach błędów zamiast nazwy Twojej bazy jest `warsztat_login`.

**Jak korzystać:**
- Zaglądaj tu **po** rozwiązaniu zadania (albo gdy podpowiedź nie wystarczyła).
- Twoje polecenie **nie musi** wyglądać identycznie — ważne, żeby zmieniło te same wiersze w ten sam sposób
  (kontrola daje ten sam wynik). Np. `WHERE id = 3` zamiast `WHERE telefon = '…'` też jest dobre, jeśli trafia w ten sam wiersz.
- ❌ przy poleceniu = tak ma być, to polecenie **miało** się nie udać.

---

## Część I — Rozgrzewka: jeden wiersz, jedno polecenie

### Zadanie 1 — Nowy klient — wartości domyślne

```sql
INSERT INTO klienci (imie, nazwisko, telefon)
VALUES ('Oliwer', 'Baran', '698765432');
```

phpMyAdmin: ✅ „Wstawiono wiersz: 1.”

**Kontrola:**

| imie | nazwisko | miasto | rabat | email | data_rejestracji |
|---|---|---|---|---|---|
| Oliwer | Baran | Witkowo | 0 | NULL | *dziś* |

> 💡 Kolumn pominiętych w `INSERT` nie trzeba wypełniać — baza wstawia wartość z `DEFAULT`, a jeśli jej nie ma, `NULL`
> (o ile kolumna pozwala na `NULL`). Witkowo, rabat 0 i dzisiejsza data pojawiły się same.

### Zadanie 2 — Rabat dla Jana Kowalskiego

```sql
UPDATE klienci
SET rabat = 10
WHERE telefon = '601234567';
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| imie | nazwisko | telefon | rabat |
|---|---|---|---|
| Jan | Kowalski | 601234567 | 10 |
| Marek | Kowalski | 611234567 | 0 |

> 💡 `WHERE nazwisko = 'Kowalski'` zmieniłoby rabat **obu** panom (phpMyAdmin pokazałby „2 zmodyfikowane rekordy”).
> Wiersz wskazujemy kluczem głównym albo kolumną `UNIQUE` — telefon jest unikalny.

### Zadanie 3 — Usunięcie nieużywanej usługi

```sql
DELETE FROM uslugi
WHERE nazwa = 'Montaż haka holowniczego';
```

phpMyAdmin: ✅ „Usunięto 1 wiersz.”

**Kontrola:**

| ile |
|---|
| 0 |

> 💡 Usługa zniknęła bez problemu, bo **żadna pozycja naprawy na nią nie wskazuje**. Porównaj z zadaniem 16 — tam taki sam
> `DELETE` się nie uda.

### Zadanie 4 — Nowy przebieg samochodu

```sql
UPDATE samochody
SET przebieg = 154300
WHERE rejestracja = 'PGN2M88';
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| rejestracja | marka | model | przebieg |
|---|---|---|---|
| PGN2M88 | Skoda | Octavia | 154300 |

### Zadanie 5 — Dwa auta jednym INSERT-em

```sql
INSERT INTO samochody (id_klienta, rejestracja, marka, model, rok_produkcji)
VALUES (9, 'PGN7K01', 'Fiat', 'Doblo', 2026),
       (9, 'PGN7K02', 'Fiat', 'Doblo', 2026);
```

phpMyAdmin: ✅ „Wstawiono wiersze: 2.”

**Kontrola:**

| rejestracja | marka | model | rok_produkcji | paliwo | przebieg | id_klienta |
|---|---|---|---|---|---|---|
| PGN7K01 | Fiat | Doblo | 2026 | benzyna | 0 | 9 |
| PGN7K02 | Fiat | Doblo | 2026 | benzyna | 0 | 9 |

> 💡 Klient ma `id` = 9. `paliwo` ma `DEFAULT 'benzyna'`, a `przebieg` — `DEFAULT 0`, więc baza wpisała je sama.
> phpMyAdmin: „Wstawiono wiersze: 2.”

### Zadanie 6 — Nowy mechanik — INSERT bez listy kolumn

```sql
INSERT INTO mechanicy
VALUES (NULL, 'Kacper', 'Szymański', DEFAULT, '2027-01-04');
```

phpMyAdmin: ✅ „Wstawiono wiersz: 1.”

**Kontrola:**

| id | imie | nazwisko | stawka_godzinowa | data_zatrudnienia |
|---|---|---|---|---|
| 8 | Kacper | Szymański | 80.00 | 2027-01-04 |

> 💡 Bez listy kolumn liczba wartości musi się zgadzać z liczbą kolumn — inaczej błąd **#1136** (*Column count doesn't match
> value count*). `NULL` w kolumnie AUTO_INCREMENT oznacza „nadaj kolejny numer”, a `DEFAULT` — „wstaw wartość domyślną” (80.00).
> Jeśli Twój mechanik dostał id większe niż 8 — wcześniej jakiś INSERT się nie udał i „zużył” numer. Dziury w numeracji są normalne.

### Zadanie 7 — Usunięcie e-maila (NULL)

```sql
UPDATE klienci
SET email = NULL
WHERE telefon = '602345678';
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| imie | nazwisko | email |
|---|---|---|
| Ewa | Szulc | NULL |

> 💡 `DELETE` usuwa całe wiersze. Pojedynczą wartość „kasujemy” przez `UPDATE … SET kolumna = NULL` (o ile kolumna pozwala na `NULL`).

### Zadanie 8 — Dwie kolumny w jednym UPDATE

```sql
UPDATE naprawy
SET id_mechanika = 3, status = 'w trakcie'
WHERE id = 76;
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| id | id_mechanika | status |
|---|---|---|
| 76 | 3 | w trakcie |

> 💡 Przecinek w `SET` = „zmień jedno i drugie”. Z `AND` zapytanie znaczyłoby coś zupełnie innego:
> `SET id_mechanika = (3 AND status = 'w trakcie')` — czyli 0 lub 1 zamiast 3.

## Część II — Ograniczenia i klucze obce: przewidź, uruchom, wyjaśnij

### Zadanie 9 — Zajęty numer telefonu (UNIQUE)

```sql
INSERT INTO klienci (imie, nazwisko, telefon, email, miasto)
VALUES ('Natalia', 'Górska', '612345678', 'n.gorska@gmail.com', 'Gniezno');
```

phpMyAdmin: ❌ `#1062 - Duplicate entry '612345678' for key 'telefon'`

```sql
INSERT INTO klienci (imie, nazwisko, telefon, email, miasto)
VALUES ('Natalia', 'Górska', '699111222', 'n.gorska@gmail.com', 'Gniezno');
```

phpMyAdmin: ✅ „Wstawiono wiersz: 1.”

**Kontrola:**

| imie | nazwisko | telefon | email | miasto |
|---|---|---|---|---|
| Natalia | Górska | 699111222 | n.gorska@gmail.com | Gniezno |

> 💡 **#1062 Duplicate entry '612345678' for key 'telefon'** — numer należy już do pana **Wiesława Pietrzaka**, a kolumna
> `telefon` jest unikalna. Odrzucony `INSERT` niczego nie wstawił — dlatego drugi `INSERT` (z dobrym numerem) daje tylko jedną Górską.

### Zadanie 10 — Auto z błędami w formularzu (ENUM i CHECK)

```sql
INSERT INTO samochody (id_klienta, rejestracja, marka, model, rok_produkcji, paliwo, przebieg)
VALUES (4, 'PGN4S02', 'Kia', 'Ceed', 2052, 'gaz', 12000);
```

phpMyAdmin: ❌ `#1265 - Data truncated for column 'paliwo' at row 1`

```sql
INSERT INTO samochody (id_klienta, rejestracja, marka, model, rok_produkcji, paliwo, przebieg)
VALUES (4, 'PGN4S02', 'Kia', 'Ceed', 2052, 'LPG', 12000);
```

phpMyAdmin: ❌ `` #4025 - CONSTRAINT `rok_od_1960_do_2027` failed for `warsztat_login`.`samochody` ``

```sql
INSERT INTO samochody (id_klienta, rejestracja, marka, model, rok_produkcji, paliwo, przebieg)
VALUES (4, 'PGN4S02', 'Kia', 'Ceed', 2025, 'LPG', 12000);
```

phpMyAdmin: ✅ „Wstawiono wiersz: 1.”

**Kontrola:**

| rejestracja | marka | model | rok_produkcji | paliwo | przebieg |
|---|---|---|---|---|---|
| PGN4S02 | Kia | Ceed | 2025 | LPG | 12000 |

> 💡 1. **#1265 Data truncated for column 'paliwo'** — `'gaz'` nie ma na liście `ENUM` (benzyna, diesel, LPG, hybryda, elektryczny).
> 2. **#4025 CONSTRAINT `rok_od_1960_do_2027` failed** — rok 2052 łamie ograniczenie `CHECK`.
> 
> Baza zgłasza błędy po kolei: najpierw typ/lista wartości, potem `CHECK`. Dlatego po pierwszej poprawce pojawia się drugi błąd.

### Zadanie 11 — Naprawa bez opisu (NOT NULL bez DEFAULT)

```sql
INSERT INTO naprawy (id_samochodu, id_mechanika)
VALUES (6, 6);
```

phpMyAdmin: ❌ `#1364 - Field 'opis' doesn't have a default value`

```sql
INSERT INTO naprawy (id_samochodu, id_mechanika, opis)
VALUES (6, 6, 'Stuki w zawieszeniu');
```

phpMyAdmin: ✅ „Wstawiono wiersz: 1.”

**Kontrola:**

| id_samochodu | id_mechanika | opis | data_przyjecia | data_zakonczenia | status |
|---|---|---|---|---|---|
| 6 | 6 | Stuki w zawieszeniu | *dziś* | NULL | przyjeta |

> 💡 **#1364 Field 'opis' doesn't have a default value** — kolumna `opis` jest `NOT NULL` i nie ma `DEFAULT`, więc trzeba ją podać.
> `data_przyjecia` (`DEFAULT curdate()`) i `status` (`DEFAULT 'przyjeta'`) uzupełniły się same, `data_zakonczenia` dostała `NULL`.

### Zadanie 12 — RODO: klient bez aut i klient z autami (CASCADE)

```sql
DELETE FROM klienci
WHERE telefon = '608901234';
```

phpMyAdmin: ✅ „Usunięto 1 wiersz.”

```sql
DELETE FROM klienci
WHERE telefon = '609012345';
```

phpMyAdmin: ✅ „Usunięto 1 wiersz.”

**Kontrola:**

| klienci | auta_pana_wrony |
|---|---|
| 0 | 0 |

> 💡 - **Zofia Lis** nie ma aut — usunięcie dotyczy tylko jej wiersza.
> - **Tomasz Wrona** ma dwa auta (PSL1W23, PSL1W24), żadne nie było naprawiane. `ON DELETE CASCADE` usunął je
>   **automatycznie** razem z właścicielem.
> - phpMyAdmin przy panu Wronie pokazuje „Usunięto 1 wiersz.” — liczy tylko wiersze z tabeli `klienci`.
>   Wiersze usunięte kaskadowo **nie są wliczane** do komunikatu. Kaskada działa po cichu!

### Zadanie 13 — RODO: klientka z historią napraw (CASCADE + RESTRICT)

```sql
DELETE FROM klienci
WHERE telefon = '610123456';
```

phpMyAdmin: ❌ `` #1451 - Cannot delete or update a parent row: a foreign key constraint fails (`warsztat_login`.`naprawy`, CONSTRAINT `naprawy_samochody` FOREIGN KEY (`id_samochodu`) REFERENCES `samochody` (`id`)) ``

**Kontrola:**

| klientka | jej_auto |
|---|---|
| 1 | 1 |

> 💡 **#1451 Cannot delete or update a parent row: a foreign key constraint fails (… `naprawy`, CONSTRAINT `naprawy_samochody` …)**
> 
> Kaskada próbowała usunąć auto pani Nowickiej (`samochody_klienci` → CASCADE), ale to auto ma historię napraw,
> a klucz `naprawy_samochody` ma regułę `RESTRICT` — historii napraw nie wolno usunąć. Jeden „zakaz” w łańcuchu
> **zatrzymuje całe polecenie**: nie usunęło się nic — ani auto, ani klientka.
> 
> W praktyce warsztat musi przechowywać historię napraw (rozliczenia, gwarancje), więc zamiast usuwać, **anonimizuje**
> dane klienta (`UPDATE` imienia, nazwiska, telefonu).

### Zadanie 14 — Mechanik odchodzi (SET NULL)

```sql
SELECT COUNT(*) FROM naprawy WHERE id_mechanika = 4;
```

| COUNT(*) |
|---|
| 9 |

```sql
DELETE FROM mechanicy
WHERE id = 4;
```

phpMyAdmin: ✅ „Usunięto 1 wiersz.”

**Kontrola:**

| kaczmarek | zakonczone_bez_mechanika |
|---|---|
| 0 | 12 |

> 💡 Pan Kaczmarek prowadził **9** napraw. Po usunięciu jego wiersza `ON DELETE SET NULL` wpisał w tych naprawach
> `id_mechanika = NULL` — **naprawy zostały**, zniknęło tylko powiązanie z mechanikiem. Zakończonych napraw bez
> mechanika jest teraz **12**: 3 były już wcześniej (mechanik, który odszedł w 2025 r.) + 9 pana Kaczmarka.

### Zadanie 15 — Duplikat naprawy (CASCADE na pozycjach)

```sql
SELECT * FROM pozycje_naprawy WHERE id_naprawy = 80;
```

| id_naprawy | id_uslugi | ilosc | cena |
|---|---|---|---|
| 80 | 18 | 1 | 120.00 |
| 80 | 19 | 1 | 80.00 |

```sql
DELETE FROM naprawy
WHERE id = 80;
```

phpMyAdmin: ✅ „Usunięto 1 wiersz.”

**Kontrola:**

| id | pozycji |
|---|---|
| 79 | 2 |

> 💡 Naprawa nr 80 miała **2** pozycje (wymiana opon, wyważanie). Klucz `pozycje_naprawy` ma `ON DELETE CASCADE`,
> więc pozycje zniknęły razem z naprawą — w tabeli nie zostały „osierocone” wiersze. Naprawa nr 79 została nietknięta.

### Zadanie 16 — Usługa z historii (RESTRICT) → wycofanie z cennika

```sql
DELETE FROM uslugi
WHERE nazwa = 'Regeneracja alternatora';
```

phpMyAdmin: ❌ `` #1451 - Cannot delete or update a parent row: a foreign key constraint fails (`warsztat_login`.`pozycje_naprawy`, CONSTRAINT `pozycje_uslugi` FOREIGN KEY (`id_uslugi`) REFERENCES `uslugi` (`id`)) ``

```sql
UPDATE uslugi
SET aktywna = 'N'
WHERE nazwa = 'Regeneracja alternatora';
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| nazwa | cena | aktywna |
|---|---|---|
| Regeneracja alternatora | 450.00 | N |

> 💡 **#1451 … CONSTRAINT `pozycje_uslugi` …** — usługa występuje w 2 pozycjach dawnych napraw, a klucz `pozycje_uslugi` ma
> regułę `RESTRICT`. To dobrze: gdyby usługa zniknęła, stare rachunki straciłyby nazwę usługi.
> Rozwiązanie z praktyki to **„miękkie usuwanie”** — wiersz zostaje, ale oznaczamy go jako nieaktywny (`aktywna = 'N'`).

### Zadanie 17 — Druga żarówka (klucz złożony)

```sql
INSERT INTO pozycje_naprawy (id_naprawy, id_uslugi, cena)
VALUES (73, 13, 25.00);
```

phpMyAdmin: ❌ `#1062 - Duplicate entry '73-13' for key 'PRIMARY'`

```sql
UPDATE pozycje_naprawy
SET ilosc = ilosc + 1
WHERE id_naprawy = 73 AND id_uslugi = 13;
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| id_naprawy | id_uslugi | ilosc | cena |
|---|---|---|---|
| 73 | 13 | 2 | 25.00 |
| 73 | 14 | 1 | 250.00 |

> 💡 **#1062 Duplicate entry '73-13' for key 'PRIMARY'** — klucz główny jest złożony z dwóch kolumn, więc para
> (naprawa 73, usługa 13) może wystąpić tylko raz. Tak zaprojektowana tabela wymusza zapis „ta sama usługa × ilość”
> zamiast powtarzania wierszy. `SET ilosc = ilosc + 1` bierze starą wartość i dodaje 1.

### Zadanie 18 — Za duży rabat (CHECK przy UPDATE)

```sql
UPDATE klienci
SET rabat = 40
WHERE telefon = '603456789';
```

phpMyAdmin: ❌ `` #4025 - CONSTRAINT `rabat_od_0_do_30` failed for `warsztat_login`.`klienci` ``

```sql
UPDATE klienci
SET rabat = 30
WHERE telefon = '603456789';
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| imie | nazwisko | rabat |
|---|---|---|
| Henryk | Malinowski | 30 |

> 💡 **#4025 CONSTRAINT `rabat_od_0_do_30` failed** — `CHECK (rabat BETWEEN 0 AND 30)` pilnuje wartości także przy `UPDATE`,
> nie tylko przy `INSERT`. Największy dozwolony rabat to **30**.

### Zadanie 19 — Zakończenie naprawy (CHECK na dwóch datach)

```sql
UPDATE naprawy
SET status = 'zakonczona', data_zakonczenia = '2026-10-31'
WHERE id = 71;
```

phpMyAdmin: ❌ `` #4025 - CONSTRAINT `zakonczenie_po_przyjeciu` failed for `warsztat_login`.`naprawy` ``

```sql
UPDATE naprawy
SET status = 'zakonczona', data_zakonczenia = '2026-11-30'
WHERE id = 71;
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| id | data_przyjecia | data_zakonczenia | status |
|---|---|---|---|
| 71 | 2026-11-12 | 2026-11-30 | zakonczona |

> 💡 **#4025 CONSTRAINT `zakonczenie_po_przyjeciu` failed** — `CHECK (data_zakonczenia >= data_przyjecia)`, a naprawę
> przyjęto 2026-11-12. Odrzucone polecenie nie zmienia **niczego** — status też został `w trakcie`. Polecenie wykonuje się
> w całości albo wcale.

## Część III — Kilka tabel naraz: podzapytania, INSERT … SELECT, transakcje

### Zadanie 20 — Klientka odwołuje naprawy (UPDATE z podzapytaniem)

```sql
UPDATE naprawy
SET status = 'anulowana'
WHERE status = 'przyjeta'
  AND id_samochodu IN (SELECT id FROM samochody
                       WHERE id_klienta = (SELECT id FROM klienci WHERE telefon = '604567890'));
```

phpMyAdmin: ✅ „2 zmodyfikowane rekordy.”

**Kontrola:**

| id | rejestracja | status |
|---|---|---|
| 8 | PSL6D11 | zakonczona |
| 77 | PSL6D10 | anulowana |
| 78 | PSL6D11 | anulowana |

> 💡 Podzapytanie zwraca **listę** id aut pani Dudek, więc używamy `IN (…)`, a nie `=`. Warunek `status = 'przyjeta'`
> chroni zakończoną naprawę z 2025 roku. phpMyAdmin: „2 zmodyfikowane rekordy”.

### Zadanie 21 — Sprzedaż auta (podzapytanie w SET)

```sql
UPDATE samochody
SET id_klienta = (SELECT id FROM klienci WHERE telefon = '606789012')
WHERE rejestracja = 'PGN5S12';
```

phpMyAdmin: ✅ „1 zmodyfikowany rekord.”

**Kontrola:**

| rejestracja | marka | model | imie | nazwisko |
|---|---|---|---|---|
| PGN5S12 | Opel | Astra | Karolina | Jabłońska |

> 💡 Historia napraw auta zostaje — naprawy wskazują na **samochód**, a nie na klienta, więc „przechodzą” razem z autem
> do nowej właścicielki.

### Zadanie 22 — Przydział nieobsadzonych napraw (IS NULL)

```sql
UPDATE naprawy
SET id_mechanika = 5
WHERE status = 'przyjeta' AND id_mechanika IS NULL;
```

phpMyAdmin: ✅ „3 zmodyfikowane rekordy.”

**Kontrola:**

| nieprzydzielone | naprawy_pawlaka |
|---|---|
| 0 | 13 |

> 💡 Trzy przyjęte naprawy bez mechanika dostały pana Pawlaka (miał 10, ma 13). `WHERE id_mechanika = NULL` dałoby
> „0 zmodyfikowanych rekordów” — bez żadnego błędu, więc taki błąd łatwo przeoczyć.

### Zadanie 23 — Pozycja z ceną z cennika (INSERT … SELECT)

```sql
INSERT INTO pozycje_naprawy (id_naprawy, id_uslugi, cena)
SELECT 75, id, cena
FROM uslugi
WHERE nazwa = 'Wymiana oleju i filtra';
```

phpMyAdmin: ✅ „Wstawiono wiersz: 1.”

**Kontrola:**

| id_naprawy | nazwa | ilosc | cena |
|---|---|---|---|
| 75 | Przegląd serwisowy | 1 | 200.00 |
| 75 | Wymiana oleju i filtra | 1 | 180.00 |

> 💡 `INSERT … SELECT` wstawia tyle wierszy, ile zwróci SELECT (tu 1). Cena trafiła do pozycji „zamrożona” — gdy cennik
> się zmieni (zadanie 30), ta pozycja zachowa cenę z dnia naprawy. `ilosc` dostała `DEFAULT 1`.

### Zadanie 24 — Czyszczenie archiwum (TRUNCATE)

```sql
TRUNCATE TABLE archiwum_napraw;
```

phpMyAdmin: ✅ „MySQL zwrócił pusty wynik (zero wierszy).”

**Kontrola:**

| wierszy |
|---|
| 0 |

> 💡 - `TRUNCATE` usuwa **wszystkie** wiersze i **zeruje licznik AUTO_INCREMENT** — następny wiersz dostanie `id = 1`
>   (po `DELETE` dostałby 4). Zobaczysz to w zadaniu 25.
> - Nie ma `WHERE`, nie da się go cofnąć `ROLLBACK`-iem, nie uruchamia kaskad — na tabeli, na którą wskazują klucze
>   obce, w ogóle nie zadziała (#1701). Wymaga uprawnienia `DROP`.

### Zadanie 25 — Archiwizacja napraw z 2025 (INSERT … SELECT z JOIN)

```sql
INSERT INTO archiwum_napraw (id_naprawy, rejestracja, opis, data_zakonczenia)
SELECT n.id, s.rejestracja, n.opis, n.data_zakonczenia
FROM naprawy n
JOIN samochody s ON n.id_samochodu = s.id
WHERE n.status = 'zakonczona' AND YEAR(n.data_zakonczenia) = 2025;
```

phpMyAdmin: ✅ „Wstawiono wiersze: 34.”

**Kontrola:**

| wierszy | pierwsze_id | ostatnie_id |
|---|---|---|
| 34 | 1 | 34 |

> 💡 Archiwum ma tyle wierszy, ile zwrócił SELECT, a numeracja zaczyna się od **1** — dzięki `TRUNCATE` z zadania 24.
> Pułapka: naprawę nr 39 przyjęto 29.12.2025, ale zakończono 5.01.2026 — **nie** należy do archiwum 2025.
> Filtr po `data_przyjecia` dałby o jeden wiersz za dużo.

### Zadanie 26 — Bezpieczna próba: DELETE bez WHERE w transakcji

```sql
START TRANSACTION;
DELETE FROM naprawy;
ROLLBACK;
```

phpMyAdmin: ✅ „MySQL zwrócił pusty wynik (zero wierszy).”

> 💡 - Po bloku liczby są **takie same** jak przed nim — `ROLLBACK` cofnął wszystko, co zrobiono od `START TRANSACTION`.
> - „Symuluj zapytanie” pokazuje, ile napraw usunąłby `DELETE` (wszystkie — na świeżej kopii 83; u Ciebie zależy od
>   wcześniejszych zadań).
> - Zniknęłyby też **wszystkie pozycje** (`pozycje_naprawy`) — klucz `pozycje_naprawy` ma `ON DELETE CASCADE`.
>   Archiwum by ocalało — nie ma klucza obcego.
> - Transakcja bez `COMMIT` też się cofa: phpMyAdmin po każdym „Wykonaj” zamyka połączenie, a niezatwierdzona
>   transakcja jest wtedy wycofywana.

### Zadanie 27 — Mechanik rezygnuje — dwie zmiany w jednej transakcji

```sql
START TRANSACTION;
UPDATE naprawy
SET id_mechanika = 1
WHERE id_mechanika = 7 AND status = 'w trakcie';
DELETE FROM mechanicy
WHERE id = 7;
COMMIT;
```

phpMyAdmin: ✅ „MySQL zwrócił pusty wynik (zero wierszy).”

**Kontrola:**

| zajac | przejete_przez_wojcika |
|---|---|
| 0 | 2 |

> 💡 Gdyby najpierw usunąć mechanika, `ON DELETE SET NULL` wyczyściłby `id_mechanika` w jego naprawach — a potem nie byłoby
> już wiadomo, **które** naprawy były jego (`WHERE id_mechanika = 7` nic by nie znalazło). Transakcja gwarantuje,
> że wykonają się **oba** polecenia albo **żadne** (gdyby jedno się nie udało, przed `COMMIT` można zrobić `ROLLBACK`).

### Zadanie 28 — Rezygnacja z diagnostyki (DELETE z podzapytaniem)

```sql
DELETE FROM pozycje_naprawy
WHERE id_naprawy = 72
  AND id_uslugi IN (SELECT id FROM uslugi WHERE kategoria = 'diagnostyka');
```

phpMyAdmin: ✅ „Usunięto 2 wiersze.”

**Kontrola:**

| nazwa | kategoria | cena |
|---|---|---|
| Wymiana klocków hamulcowych | mechanika | 220.00 |

> 💡 Usunięto 2 pozycje (diagnostyka komputerowa i sprawdzenie układu hamulcowego), została wymiana klocków.
> `DELETE` z podzapytaniem działa jak `UPDATE` z podzapytaniem — podzapytanie dostarcza listę wartości do warunku.

## Część IV — W stylu egzaminu INF.03

### Zadanie 29 — Zapytanie 1 — nowa usługa (INSERT, DEFAULT)

```sql
INSERT INTO uslugi (nazwa, kategoria, cena)
VALUES ('Ozonowanie wnętrza', 'klimatyzacja', 99);
```

phpMyAdmin: ✅ „Wstawiono wiersz: 1.”

**Kontrola:**

| nazwa | kategoria | cena | czas_min | aktywna |
|---|---|---|---|---|
| Ozonowanie wnętrza | klimatyzacja | 99.00 | 60 | T |

> 💡 `czas_min` dostał `DEFAULT 60`, `aktywna` — `DEFAULT 'T'`, a `id` — kolejny numer z AUTO_INCREMENT.

### Zadanie 30 — Zapytanie 2 — podwyżka cen opon (UPDATE z obliczeniem)

```sql
UPDATE uslugi
SET cena = cena * 1.1
WHERE kategoria = 'opony';
```

phpMyAdmin: ✅ „4 zmodyfikowane rekordy.”

**Kontrola:**

| nazwa | cena |
|---|---|
| Naprawa przebitej opony | 66.00 |
| Przechowanie opon | 165.00 |
| Wymiana opon | 132.00 |
| Wyważanie kół | 88.00 |

> 💡 phpMyAdmin: „4 zmodyfikowane rekordy”. Ceny w pozycjach dawnych napraw się **nie** zmieniły — tam są ceny z dnia naprawy.

### Zadanie 31 — Zapytanie 3 — usunięcie starych anulowanych napraw

```sql
DELETE FROM naprawy
WHERE status = 'anulowana' AND data_przyjecia < '2026-01-01';
```

phpMyAdmin: ✅ „Usunięto 4 wiersze.”

**Kontrola:**

| rok | anulowane |
|---|---|
| 2026 | 2 |

> 💡 Usunięto 4 naprawy z 2025 roku; dwie anulowane z 2026 zostały. Jedna z usuniętych miała pozycję (diagnostykę) —
> zniknęła kaskadowo. Kontrola celowo pomija listopad 2026 — tam mogą być naprawy anulowane przez Ciebie w zadaniu 20.

### Zadanie 32 — Zapytanie 4 — podwyżka dla mechaników ze stażem

```sql
UPDATE mechanicy
SET stawka_godzinowa = stawka_godzinowa * 1.05
WHERE data_zatrudnienia < '2020-01-01';
```

phpMyAdmin: ✅ „3 zmodyfikowane rekordy.”

**Kontrola:**

| imie | nazwisko | data_zatrudnienia | stawka_godzinowa |
|---|---|---|---|
| Paweł | Lewandowski | 2017-09-01 | 94.50 |
| Dariusz | Mazur | 2019-05-15 | 89.25 |
| Krzysztof | Wójcik | 2012-03-01 | 99.75 |

> 💡 phpMyAdmin: „3 zmodyfikowane rekordy” (Wójcik, Lewandowski, Mazur).

## Zadania z gwiazdką ⭐

### Zadanie 33 — ⭐ Naprawa i pozycje w jednym bloku (LAST_INSERT_ID)

```sql
INSERT INTO naprawy (id_samochodu, id_mechanika, opis)
VALUES ((SELECT id FROM samochody WHERE rejestracja = 'PGN6T19'), 2, 'Piszczą hamulce');
INSERT INTO pozycje_naprawy (id_naprawy, id_uslugi, cena)
SELECT LAST_INSERT_ID(), id, cena
FROM uslugi
WHERE nazwa IN ('Diagnostyka komputerowa', 'Wymiana klocków hamulcowych');
```

phpMyAdmin: ✅ „Wstawiono wiersze: 2.”

**Kontrola:**

| opis | status | id_mechanika | pozycji | razem |
|---|---|---|---|---|
| Piszczą hamulce | przyjeta | 2 | 2 | 340.00 |

> 💡 Tak robią to aplikacje (np. sklep w PHP zapisujący zamówienie i jego pozycje): wstawiają wiersz „nadrzędny”, odczytują
> nadany mu numer i używają go w wierszach „podrzędnych”. W PHP odpowiednikiem jest `mysqli_insert_id()`.

### Zadanie 34 — ⭐ Przegląd dla wszystkich elektryków (INSERT … SELECT)

```sql
INSERT INTO naprawy (id_samochodu, id_mechanika, opis)
SELECT id, 6, 'Przegląd układu wysokiego napięcia'
FROM samochody
WHERE paliwo = 'elektryczny';
```

phpMyAdmin: ✅ „Wstawiono wiersze: 3.”

**Kontrola:**

| rejestracja | marka | model | status | id_mechanika |
|---|---|---|---|---|
| PGN3W17 | Tesla | Model 3 | przyjeta | 6 |
| PSL2M20 | Nissan | Leaf | przyjeta | 6 |
| PSL3W25 | Hyundai | Kona | przyjeta | 6 |

> 💡 Powstały 3 naprawy (Tesla, Nissan, Hyundai) — jednym poleceniem, bez wypisywania aut ręcznie.

### Zadanie 35 — ⭐ Rabat dla stałych klientów (UPDATE + GROUP BY/HAVING)

```sql
UPDATE klienci
SET rabat = 15
WHERE rabat < 15
  AND id IN (SELECT s.id_klienta
             FROM samochody s
             JOIN naprawy n ON n.id_samochodu = s.id
             WHERE n.status = 'zakonczona'
             GROUP BY s.id_klienta
             HAVING COUNT(*) >= 5);
```

phpMyAdmin: ✅ „2 zmodyfikowane rekordy.”

**Kontrola:**

| imie | nazwisko | rabat |
|---|---|---|
| Robert | Bielecki | 15 |
| Wiesław | Pietrzak | 15 |

> 💡 Warunek spełniają 3 osoby, ale pani **Krystyna Adamska** ma już 20% — `rabat < 15` chroni ją przed obniżką.
> Rabat 15% dostali pan Bielecki (miał 0) i pan Pietrzak (miał 5).
