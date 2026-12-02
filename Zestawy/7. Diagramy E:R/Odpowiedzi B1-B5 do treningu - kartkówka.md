# Klucz do treningu — od bazy do diagramu (B1–B5)

Odpowiedzi do zadań **B1–B5** z pracy „Od bazy do diagramu” dla wszystkich 10 baz — z wyjaśnieniem, **dlaczego** tak jest i **gdzie** to zobaczyć w phpMyAdmin. Na kartkówce dostaniesz **nową bazę**, więc nie ucz się odpowiedzi na pamięć — ucz się **toku rozumowania**.

**Jak trenować:** weź bazę, zrób B1–B5 samodzielnie na kartce, a dopiero potem porównaj z kluczem. Przy każdej różnicy wróć do phpMyAdmin i znajdź, skąd się wzięła.

## Bazy do trenowania

Wszystkie bazy są już na serwerze — w phpMyAdmin wybierz je z listy po lewej, nic nie importujesz.

| Nr | Baza w phpMyAdmin | Firma | Czego dotyczy |
|---|---|---|---|
| 1 | `autorent` | [Wypożyczalnia samochodów „AutoRent”](#temat-1) | wypożyczalnia samochodów |
| 2 | `powergym` | [Klub fitness „PowerGym”](#temat-2) | klub fitness |
| 3 | `przytulisko` | [Schronisko dla zwierząt „Przytulisko”](#temat-3) | schronisko dla zwierząt |
| 4 | `zielone_swiatlo` | [Szkoła jazdy „Zielone Światło”](#temat-4) | ośrodek szkolenia kierowców |
| 5 | `zdrowie_plus` | [Przychodnia „Zdrowie+”](#temat-5) | przychodnia |
| 6 | `pod_lipami` | [Hotel „Pod Lipami”](#temat-6) | hotel |
| 7 | `bitbyte` | [Sklep internetowy „BitByte”](#temat-7) | sklep internetowy z częściami komputerowymi |
| 8 | `fixit` | [Serwis komputerowy i GSM „FixIT”](#temat-8) | serwis komputerowy i GSM |
| 9 | `zakladka` | [Biblioteka miejska „Zakładka”](#temat-9) | biblioteka miejska |
| 10 | `lingwista` | [Szkoła językowa „Lingwista”](#temat-10) | szkoła językowa |

## Gdzie co sprawdzić w phpMyAdmin

| Szukam | Gdzie | Na co uważać |
|---|---|---|
| liczba wierszy tabeli | baza → **Struktura** — kolumna „Wiersze” | Przy tabelach InnoDB liczba bywa przybliżona (znak `~`). Pewny wynik: **SQL** → `SELECT COUNT(*) FROM tabela;` albo **Przeglądaj** („… ogółem”). |
| klucz główny | tabela → **Struktura** → sekcja **Indeksy**, wiersz `PRIMARY` (kolumna „Kolumna”) | Dwie kolumny w `PRIMARY` = klucz złożony. |
| klucze obce | baza → **Więcej** → **Projektant** (linie między tabelami) albo tabela → **Struktura** → **Widok relacyjny** | Linia/wpis prowadzi od `id_…` do `id` innej tabeli. |
| `UNIQUE` na kluczu obcym | tabela → **Struktura** → **Indeksy**: indeks na kolumnie `id_…`, kolumna „Unikalny” | Liczy się tylko indeks **na samej kolumnie klucza obcego**. Inne unikalne kolumny (`pesel`, `numer`, `email`) nie mają znaczenia dla związku. Indeks „Unikalny: Nie” na `id_…` MySQL tworzy sam dla każdego klucza obcego — to nie jest UNIQUE. |
| `NULL` / `NOT NULL` | tabela → **Struktura**, kolumna „Null” (Tak / Nie) | „Null: Nie” = `NOT NULL`. |
| wszystko naraz | **SQL** → `SHOW CREATE TABLE tabela;` | Widać `PRIMARY KEY`, `UNIQUE KEY`, `FOREIGN KEY` i `NOT NULL` w jednym miejscu. |

W Indeksach jest też kolumna „Moc” — to liczba **różnych wartości** w indeksie, nie liczba wierszy tabeli.

## Reguły, z których wynikają wszystkie odpowiedzi

| Widzę w bazie | Wniosek |
|---|---|
| klucz obcy **bez** `UNIQUE` | **1:N** — klucz obcy jest po stronie „wiele” (stopka przy tej encji) |
| klucz obcy **z** `UNIQUE` | **1:1** — ta sama wartość może wystąpić najwyżej raz |
| dwa klucze obce, które **razem** są kluczem głównym | **tabela łącząca** → jeden związek **N:M** |
| klucz obcy `NOT NULL` | wiersz **musi** mieć „rodzica” → przy rodzicu `\|\|` |
| klucz obcy `NULL` | wiersz **może** nie mieć „rodzica” → przy rodzicu `o\|` |
| czy „rodzic” musi mieć „dzieci”? | **nie widać tego w strukturze** — tylko dane (B6) coś podpowiadają |

## Diagramy Martina w Mermaid

Diagramy B5 są zapisane w Mermaid — podgląd Markdown narysuje je jako „kurze stopki” (GitHub, Obsidian, VS Code z rozszerzeniem *Markdown Preview Mermaid Support*). Znaki w kodzie Mermaid i na kartce:

| Na kartce (ściąga) | W kodzie Mermaid | Znaczy |
|---|---|---|
| `\|\|` | `\|\|` | dokładnie jeden (1..1) |
| `o\|` | `o\|` (po lewej stronie linii: `\|o`) | zero albo jeden (0..1) |
| `\|<` stopka + kreska | `\|{` (po lewej: `}\|`) | jeden albo wiele (1..N) |
| `o<` stopka + kółko | `o{` (po lewej: `}o`) | zero albo wiele (0..N) |

Mermaid rysuje typy kolumn (`int`, `varchar` …) — na kartce ich nie piszesz. Wystarczą nazwy atrybutów i oznaczenie PK.

Na diagramach są **oba** końce każdej linii. W samym B5 rysujesz pewny znak przy „rodzicu” (z B4) i liczność przy „dziecku” (z B3). Kółko albo kreskę przy „dziecku” dorysowujesz dopiero po zapytaniu z B6 — w tabeli „Jak czytać końce linii” każdy taki znak jest opisany.

## Spis tematów

1. [Wypożyczalnia samochodów „AutoRent” — `autorent`](#temat-1)
2. [Klub fitness „PowerGym” — `powergym`](#temat-2)
3. [Schronisko dla zwierząt „Przytulisko” — `przytulisko`](#temat-3)
4. [Szkoła jazdy „Zielone Światło” — `zielone_swiatlo`](#temat-4)
5. [Przychodnia „Zdrowie+” — `zdrowie_plus`](#temat-5)
6. [Hotel „Pod Lipami” — `pod_lipami`](#temat-6)
7. [Sklep internetowy „BitByte” — `bitbyte`](#temat-7)
8. [Serwis komputerowy i GSM „FixIT” — `fixit`](#temat-8)
9. [Biblioteka miejska „Zakładka” — `zakladka`](#temat-9)
10. [Szkoła językowa „Lingwista” — `lingwista`](#temat-10)

---

<a id="temat-1"></a>

## Temat 1 — Wypożyczalnia samochodów „AutoRent” · baza `autorent`

Baza `autorent` — wypożyczalnia samochodów. Tabele: `klienci`, `karty_klienta`, `samochody`, `wypozyczenia`, `wyposazenie`, `wypozyczenia_wyposazenie`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `karty_klienta` | 4 | `id` | encja |
| `klienci` | 10 | `id` | encja |
| `samochody` | 8 | `id` | encja |
| `wyposazenie` | 5 | `id` | encja |
| `wypozyczenia` | 18 | `id` | encja |
| `wypozyczenia_wyposazenie` | 11 | `id_wypozyczenia`, `id_wyposazenia` (złożony) | **tabela łącząca** |

**Tabela łącząca: `wypozyczenia_wyposazenie`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_wypozyczenia`, `id_wyposazenia`), a **każda z nich jest kluczem obcym** — `id_wypozyczenia` wskazuje na `wypozyczenia`, `id_wyposazenia` na `wyposazenie`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `ilosc` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `karty_klienta.id_klienta` → `klienci.id` | **tak** | nie | w Indeksach jest indeks na kolumnie `id_klienta` z „Unikalny: **Tak**”; w Strukturze „Null: Nie” |
| `wypozyczenia.id_klienta` → `klienci.id` | nie | nie | w Indeksach indeks `id_klienta` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `wypozyczenia.id_samochodu` → `samochody.id` | nie | nie | w Indeksach indeks `id_samochodu` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `wypozyczenia_wyposazenie.id_wyposazenia` → `wyposazenie.id` | nie | nie | w Indeksach `id_wyposazenia` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_wypozyczenia`; „Null: Nie” — część klucza głównego nie może być pusta |
| `wypozyczenia_wyposazenie.id_wypozyczenia` → `wypozyczenia.id` | nie | nie | w Indeksach `id_wypozyczenia` występuje tylko w `PRIMARY`, razem z `id_wyposazenia` → unikalna jest **para** kolumn, a nie sama `id_wypozyczenia`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| KLIENT — KARTA_KLIENTA | **1:1** | Klucz obcy `karty_klienta.id_klienta` ma `UNIQUE` → ten sam `id_klienta` może wystąpić w tabeli `karty_klienta` najwyżej raz → jeden klient ma najwyżej jedną kartę stałego klienta, a karta należy do jednego klienta. |
| KLIENT — WYPOŻYCZENIE | **1:N** | Klucz obcy `id_klienta` jest w tabeli `wypozyczenia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden klient może mieć wiele wypożyczeń. Strona „wiele” = WYPOŻYCZENIE. |
| SAMOCHÓD — WYPOŻYCZENIE | **1:N** | Klucz obcy `id_samochodu` jest w tabeli `wypozyczenia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden samochód może być wypożyczony wiele razy. Strona „wiele” = WYPOŻYCZENIE. |
| WYPOŻYCZENIE — WYPOSAŻENIE | **N:M** | Tabela łącząca `wypozyczenia_wyposazenie`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → jedno wypożyczenie może obejmować wiele elementów wyposażenia, a ten sam element (np. fotelik) może być dobrany do wielu wypożyczeń. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `karty_klienta.id_klienta` jest **NOT NULL** → Każda karta stałego klienta **musi** należeć do klienta (dokładnie jednego). Na diagramie przy encji KLIENT: `||`.
- `wypozyczenia.id_klienta` jest **NOT NULL** → Każde wypożyczenie **musi** mieć klienta (dokładnie jednego). Na diagramie przy encji KLIENT: `||`.
- `wypozyczenia.id_samochodu` jest **NOT NULL** → Każde wypożyczenie **musi** dotyczyć samochodu (dokładnie jednego). Na diagramie przy encji SAMOCHÓD: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `wypozyczenia_wyposazenie` wskazuje dokładnie jeden wiersz `wypozyczenia` i dokładnie jeden wiersz `wyposazenie` → przy encjach WYPOŻYCZENIE i WYPOSAŻENIE (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_klienta`, `id_samochodu`, `id_wyposazenia`, `id_wypozyczenia`) — związek pokazuje linia. Tabela łącząca `wypozyczenia_wyposazenie` → encja asocjacyjna **DOBRANE_WYPOSAŻENIE** (jeden wiersz = jeden element wyposażenia dobrany do jednego wypożyczenia) z atrybutem `ilosc`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  KLIENT ||--o| KARTA_KLIENTA : "posiada"
  KLIENT ||--|{ WYPOZYCZENIE : "wypożycza"
  SAMOCHOD ||--o{ WYPOZYCZENIE : "dotyczy"
  WYPOZYCZENIE ||--o{ DOBRANE_WYPOSAZENIE : ""
  WYPOSAZENIE ||--o{ DOBRANE_WYPOSAZENIE : ""
  KARTA_KLIENTA {
    int id PK
    char numer
    date data_wydania
    int punkty
  }
  KLIENT {
    int id PK
    varchar imie
    varchar nazwisko
    char pesel
    varchar nr_prawa_jazdy
    varchar telefon
    varchar email
  }
  SAMOCHOD["SAMOCHÓD"] {
    int id PK
    varchar marka
    varchar model
    varchar nr_rejestracyjny
    char vin
    year rok_produkcji
    enum paliwo
    int przebieg
    tinyint klimatyzacja
    decimal cena_doby
  }
  WYPOZYCZENIE["WYPOŻYCZENIE"] {
    int id PK
    date data_wydania
    date planowana_data_zwrotu
    date faktyczna_data_zwrotu
    decimal kwota
  }
  WYPOSAZENIE["WYPOSAŻENIE"] {
    int id PK
    varchar nazwa
    decimal cena_doby
    tinyint liczba_sztuk
  }
  DOBRANE_WYPOSAZENIE["DOBRANE_WYPOSAŻENIE"] {
    tinyint ilosc
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| KLIENT — KARTA_KLIENTA | przy KLIENT: `\|\|` dokładnie jeden (`karty_klienta.id_klienta` NOT NULL) | przy KARTA_KLIENTA: `o\|` zero albo jeden — w danych **jest** 6 wierszy `klienci` bez pary w `karty_klienta` → kółko |
| KLIENT — WYPOŻYCZENIE | przy KLIENT: `\|\|` dokładnie jeden (`wypozyczenia.id_klienta` NOT NULL) | przy WYPOŻYCZENIE: `\|<` jeden albo wiele — w danych **nie ma** wiersza `klienci` bez pary w `wypozyczenia` → kreska |
| SAMOCHÓD — WYPOŻYCZENIE | przy SAMOCHÓD: `\|\|` dokładnie jeden (`wypozyczenia.id_samochodu` NOT NULL) | przy WYPOŻYCZENIE: `o<` zero albo wiele — w danych **jest** 1 wiersz `samochody` bez pary w `wypozyczenia` → kółko |
| WYPOŻYCZENIE — DOBRANE_WYPOSAŻENIE | przy WYPOŻYCZENIE: `\|\|` dokładnie jeden (`wypozyczenia_wyposazenie.id_wypozyczenia` NOT NULL) | przy DOBRANE_WYPOSAŻENIE: `o<` zero albo wiele — w danych **jest** 9 wierszy `wypozyczenia` bez pary w `wypozyczenia_wyposazenie` → kółko |
| WYPOSAŻENIE — DOBRANE_WYPOSAŻENIE | przy WYPOSAŻENIE: `\|\|` dokładnie jeden (`wypozyczenia_wyposazenie.id_wyposazenia` NOT NULL) | przy DOBRANE_WYPOSAŻENIE: `o<` zero albo wiele — w danych **jest** 1 wiersz `wyposazenie` bez pary w `wypozyczenia_wyposazenie` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-2"></a>

## Temat 2 — Klub fitness „PowerGym” · baza `powergym`

Baza `powergym` — klub fitness. Tabele: `klubowicze`, `szafki`, `wejscia`, `trenerzy`, `zajecia`, `zapisy`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `klubowicze` | 10 | `id` | encja |
| `szafki` | 8 | `id` | encja |
| `trenerzy` | 5 | `id` | encja |
| `wejscia` | 26 | `id` | encja |
| `zajecia` | 7 | `id` | encja |
| `zapisy` | 15 | `id_klubowicza`, `id_zajec` (złożony) | **tabela łącząca** |

**Tabela łącząca: `zapisy`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_klubowicza`, `id_zajec`), a **każda z nich jest kluczem obcym** — `id_klubowicza` wskazuje na `klubowicze`, `id_zajec` na `zajecia`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `data_zapisu` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `szafki.id_klubowicza` → `klubowicze.id` | **tak** | **tak** | w Indeksach jest indeks na kolumnie `id_klubowicza` z „Unikalny: **Tak**”; w Strukturze „Null: **Tak**” |
| `wejscia.id_klubowicza` → `klubowicze.id` | nie | nie | w Indeksach indeks `id_klubowicza` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `zajecia.id_trenera` → `trenerzy.id` | nie | nie | w Indeksach indeks `id_trenera` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `zapisy.id_klubowicza` → `klubowicze.id` | nie | nie | w Indeksach `id_klubowicza` występuje tylko w `PRIMARY`, razem z `id_zajec` → unikalna jest **para** kolumn, a nie sama `id_klubowicza`; „Null: Nie” — część klucza głównego nie może być pusta |
| `zapisy.id_zajec` → `zajecia.id` | nie | nie | w Indeksach `id_zajec` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_klubowicza`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| KLUBOWICZ — SZAFKA | **1:1** | Klucz obcy `szafki.id_klubowicza` ma `UNIQUE` → ten sam `id_klubowicza` może wystąpić w tabeli `szafki` najwyżej raz → jeden klubowicz wynajmuje najwyżej jedną szafkę, a szafka jest wynajęta najwyżej jednemu klubowiczowi. |
| KLUBOWICZ — WEJŚCIE | **1:N** | Klucz obcy `id_klubowicza` jest w tabeli `wejscia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden klubowicz może mieć wiele wejść. Strona „wiele” = WEJŚCIE. |
| TRENER — ZAJĘCIA | **1:N** | Klucz obcy `id_trenera` jest w tabeli `zajecia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden trener może prowadzić wiele zajęć. Strona „wiele” = ZAJĘCIA. |
| KLUBOWICZ — ZAJĘCIA | **N:M** | Tabela łącząca `zapisy`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → jeden klubowicz może być zapisany na wiele zajęć, a na jedne zajęcia może się zapisać wielu klubowiczów. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `szafki.id_klubowicza` jest **NULL** → Każda szafka **może** mieć klubowicza (najwyżej jednego) — `NULL` oznacza wolną szafkę. Na diagramie przy encji KLUBOWICZ: `o|`.
- `wejscia.id_klubowicza` jest **NOT NULL** → Każde wejście **musi** należeć do klubowicza (dokładnie jednego). Na diagramie przy encji KLUBOWICZ: `||`.
- `zajecia.id_trenera` jest **NOT NULL** → Każde zajęcia **muszą** mieć trenera (dokładnie jednego). Na diagramie przy encji TRENER: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `zapisy` wskazuje dokładnie jeden wiersz `klubowicze` i dokładnie jeden wiersz `zajecia` → przy encjach KLUBOWICZ i ZAJĘCIA (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_klubowicza`, `id_trenera`, `id_zajec`) — związek pokazuje linia. Tabela łącząca `zapisy` → encja asocjacyjna **ZAPIS** (jeden wiersz = zapis jednego klubowicza na jedne zajęcia) z atrybutem `data_zapisu`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  KLUBOWICZ |o--o| SZAFKA : "wynajmuje"
  KLUBOWICZ ||--o{ WEJSCIE : "wchodzi"
  KLUBOWICZ ||--o{ ZAPIS : ""
  ZAJECIA ||--o{ ZAPIS : ""
  TRENER ||--o{ ZAJECIA : "prowadzi"
  SZAFKA {
    int id PK
    smallint numer
    enum strefa
    decimal cena_miesiac
  }
  KLUBOWICZ {
    int id PK
    varchar imie
    varchar nazwisko
    date data_urodzenia
    varchar telefon
    varchar email
    char nr_karty
    enum karnet
    date karnet_wazny_do
    tinyint newsletter
  }
  ZAJECIA["ZAJĘCIA"] {
    int id PK
    varchar nazwa
    enum dzien_tygodnia
    time godzina
    tinyint limit_miejsc
  }
  WEJSCIE["WEJŚCIE"] {
    int id PK
    datetime data_godz_wejscia
    time godz_wyjscia
  }
  TRENER {
    int id PK
    varchar imie
    varchar nazwisko
    varchar telefon
    varchar specjalizacja
    decimal stawka
  }
  ZAPIS {
    date data_zapisu
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| KLUBOWICZ — SZAFKA | przy KLUBOWICZ: `o\|` zero albo jeden (`szafki.id_klubowicza` NULL) | przy SZAFKA: `o\|` zero albo jeden — w danych **jest** 5 wierszy `klubowicze` bez pary w `szafki` → kółko |
| KLUBOWICZ — WEJŚCIE | przy KLUBOWICZ: `\|\|` dokładnie jeden (`wejscia.id_klubowicza` NOT NULL) | przy WEJŚCIE: `o<` zero albo wiele — w danych **jest** 1 wiersz `klubowicze` bez pary w `wejscia` → kółko |
| KLUBOWICZ — ZAPIS | przy KLUBOWICZ: `\|\|` dokładnie jeden (`zapisy.id_klubowicza` NOT NULL) | przy ZAPIS: `o<` zero albo wiele — w danych **jest** 2 wiersze `klubowicze` bez pary w `zapisy` → kółko |
| ZAJĘCIA — ZAPIS | przy ZAJĘCIA: `\|\|` dokładnie jeden (`zapisy.id_zajec` NOT NULL) | przy ZAPIS: `o<` zero albo wiele — w danych **jest** 1 wiersz `zajecia` bez pary w `zapisy` → kółko |
| TRENER — ZAJĘCIA | przy TRENER: `\|\|` dokładnie jeden (`zajecia.id_trenera` NOT NULL) | przy ZAJĘCIA: `o<` zero albo wiele — w danych **jest** 1 wiersz `trenerzy` bez pary w `zajecia` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-3"></a>

## Temat 3 — Schronisko dla zwierząt „Przytulisko” · baza `przytulisko`

Baza `przytulisko` — schronisko dla zwierząt. Tabele: `wolontariusze`, `boksy`, `zwierzeta`, `wizyty`, `karmy`, `porcje`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `boksy` | 6 | `id` | encja |
| `karmy` | 6 | `id` | encja |
| `porcje` | 21 | `id_zwierzecia`, `id_karmy` (złożony) | **tabela łącząca** |
| `wizyty` | 18 | `id` | encja |
| `wolontariusze` | 7 | `id` | encja |
| `zwierzeta` | 14 | `id` | encja |

**Tabela łącząca: `porcje`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_zwierzecia`, `id_karmy`), a **każda z nich jest kluczem obcym** — `id_zwierzecia` wskazuje na `zwierzeta`, `id_karmy` na `karmy`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `porcja_g` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `boksy.id_wolontariusza` → `wolontariusze.id` | **tak** | nie | w Indeksach jest indeks na kolumnie `id_wolontariusza` z „Unikalny: **Tak**”; w Strukturze „Null: Nie” |
| `wizyty.id_zwierzecia` → `zwierzeta.id` | nie | nie | w Indeksach indeks `id_zwierzecia` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `zwierzeta.id_boksu` → `boksy.id` | nie | nie | w Indeksach indeks `id_boksu` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `porcje.id_karmy` → `karmy.id` | nie | nie | w Indeksach `id_karmy` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_zwierzecia`; „Null: Nie” — część klucza głównego nie może być pusta |
| `porcje.id_zwierzecia` → `zwierzeta.id` | nie | nie | w Indeksach `id_zwierzecia` występuje tylko w `PRIMARY`, razem z `id_karmy` → unikalna jest **para** kolumn, a nie sama `id_zwierzecia`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| WOLONTARIUSZ — BOKS | **1:1** | Klucz obcy `boksy.id_wolontariusza` ma `UNIQUE` → ten sam `id_wolontariusza` może wystąpić w tabeli `boksy` najwyżej raz → jeden wolontariusz opiekuje się najwyżej jednym boksem, a boks ma jednego opiekuna. |
| ZWIERZĘ — WIZYTA | **1:N** | Klucz obcy `id_zwierzecia` jest w tabeli `wizyty` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jedno zwierzę może mieć wiele wizyt u weterynarza. Strona „wiele” = WIZYTA. |
| BOKS — ZWIERZĘ | **1:N** | Klucz obcy `id_boksu` jest w tabeli `zwierzeta` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → w jednym boksie może mieszkać wiele zwierząt. Strona „wiele” = ZWIERZĘ. |
| ZWIERZĘ — KARMA | **N:M** | Tabela łącząca `porcje`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → jedno zwierzę może jeść wiele rodzajów karmy, a tę samą karmę może jeść wiele zwierząt. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `boksy.id_wolontariusza` jest **NOT NULL** → Każdy boks **musi** mieć wolontariusza-opiekuna (dokładnie jednego). Na diagramie przy encji WOLONTARIUSZ: `||`.
- `wizyty.id_zwierzecia` jest **NOT NULL** → Każda wizyta **musi** dotyczyć zwierzęcia (dokładnie jednego). Na diagramie przy encji ZWIERZĘ: `||`.
- `zwierzeta.id_boksu` jest **NOT NULL** → Każde zwierzę **musi** mieszkać w boksie (dokładnie jednym). Na diagramie przy encji BOKS: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `porcje` wskazuje dokładnie jeden wiersz `zwierzeta` i dokładnie jeden wiersz `karmy` → przy encjach ZWIERZĘ i KARMA (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_boksu`, `id_karmy`, `id_wolontariusza`, `id_zwierzecia`) — związek pokazuje linia. Tabela łącząca `porcje` → encja asocjacyjna **PORCJA** (jeden wiersz = dzienna porcja jednej karmy dla jednego zwierzęcia) z atrybutem `porcja_g`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  WOLONTARIUSZ ||--o| BOKS : "opiekuje się"
  BOKS ||--o{ ZWIERZE : "mieszka w"
  ZWIERZE ||--o{ WIZYTA : "przechodzi"
  ZWIERZE ||--|{ PORCJA : ""
  KARMA ||--o{ PORCJA : ""
  WOLONTARIUSZ {
    int id PK
    varchar imie
    varchar nazwisko
    varchar telefon
    varchar email
    date data_dolaczenia
  }
  BOKS {
    int id PK
    smallint numer
    char budynek
    tinyint max_zwierzat
  }
  WIZYTA {
    int id PK
    date data
    varchar opis_zabiegu
    decimal koszt
  }
  ZWIERZE["ZWIERZĘ"] {
    int id PK
    varchar imie
    enum gatunek
    enum plec
    varchar rasa
    date data_urodzenia
    date data_przyjecia
    decimal waga
    tinyint wykastrowane
    text opis
    char nr_czipa
  }
  KARMA {
    int id PK
    varchar nazwa
    varchar producent
    decimal cena_kg
  }
  PORCJA {
    smallint porcja_g
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| WOLONTARIUSZ — BOKS | przy WOLONTARIUSZ: `\|\|` dokładnie jeden (`boksy.id_wolontariusza` NOT NULL) | przy BOKS: `o\|` zero albo jeden — w danych **jest** 1 wiersz `wolontariusze` bez pary w `boksy` → kółko |
| BOKS — ZWIERZĘ | przy BOKS: `\|\|` dokładnie jeden (`zwierzeta.id_boksu` NOT NULL) | przy ZWIERZĘ: `o<` zero albo wiele — w danych **jest** 1 wiersz `boksy` bez pary w `zwierzeta` → kółko |
| ZWIERZĘ — WIZYTA | przy ZWIERZĘ: `\|\|` dokładnie jeden (`wizyty.id_zwierzecia` NOT NULL) | przy WIZYTA: `o<` zero albo wiele — w danych **jest** 2 wiersze `zwierzeta` bez pary w `wizyty` → kółko |
| ZWIERZĘ — PORCJA | przy ZWIERZĘ: `\|\|` dokładnie jeden (`porcje.id_zwierzecia` NOT NULL) | przy PORCJA: `\|<` jeden albo wiele — w danych **nie ma** wiersza `zwierzeta` bez pary w `porcje` → kreska |
| KARMA — PORCJA | przy KARMA: `\|\|` dokładnie jeden (`porcje.id_karmy` NOT NULL) | przy PORCJA: `o<` zero albo wiele — w danych **jest** 1 wiersz `karmy` bez pary w `porcje` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-4"></a>

## Temat 4 — Szkoła jazdy „Zielone Światło” · baza `zielone_swiatlo`

Baza `zielone_swiatlo` — ośrodek szkolenia kierowców. Tabele: `samochody`, `instruktorzy`, `kursanci`, `jazdy`, `tematy`, `obecnosci`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `instruktorzy` | 5 | `id` | encja |
| `jazdy` | 24 | `id` | encja |
| `kursanci` | 10 | `id` | encja |
| `obecnosci` | 20 | `id_kursanta`, `id_tematu` (złożony) | **tabela łącząca** |
| `samochody` | 6 | `id` | encja |
| `tematy` | 6 | `id` | encja |

**Tabela łącząca: `obecnosci`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_kursanta`, `id_tematu`), a **każda z nich jest kluczem obcym** — `id_kursanta` wskazuje na `kursanci`, `id_tematu` na `tematy`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `data_obecnosci` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `instruktorzy.id_samochodu` → `samochody.id` | **tak** | nie | w Indeksach jest indeks na kolumnie `id_samochodu` z „Unikalny: **Tak**”; w Strukturze „Null: Nie” |
| `jazdy.id_instruktora` → `instruktorzy.id` | nie | nie | w Indeksach indeks `id_instruktora` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `jazdy.id_kursanta` → `kursanci.id` | nie | nie | w Indeksach indeks `id_kursanta` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `obecnosci.id_kursanta` → `kursanci.id` | nie | nie | w Indeksach `id_kursanta` występuje tylko w `PRIMARY`, razem z `id_tematu` → unikalna jest **para** kolumn, a nie sama `id_kursanta`; „Null: Nie” — część klucza głównego nie może być pusta |
| `obecnosci.id_tematu` → `tematy.id` | nie | nie | w Indeksach `id_tematu` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_kursanta`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| SAMOCHÓD — INSTRUKTOR | **1:1** | Klucz obcy `instruktorzy.id_samochodu` ma `UNIQUE` → ten sam `id_samochodu` może wystąpić w tabeli `instruktorzy` najwyżej raz → jeden instruktor ma jeden samochód szkoleniowy, a samochód jest przypisany najwyżej jednemu instruktorowi. |
| KURSANT — JAZDA | **1:N** | Klucz obcy `id_kursanta` jest w tabeli `jazdy` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden kursant może mieć wiele jazd. Strona „wiele” = JAZDA. |
| INSTRUKTOR — JAZDA | **1:N** | Klucz obcy `id_instruktora` jest w tabeli `jazdy` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden instruktor może prowadzić wiele jazd. Strona „wiele” = JAZDA. |
| KURSANT — TEMAT | **N:M** | Tabela łącząca `obecnosci`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → jeden kursant może być obecny na wielu tematach zajęć teoretycznych, a na jednym temacie może być wielu kursantów. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `instruktorzy.id_samochodu` jest **NOT NULL** → Każdy instruktor **musi** mieć samochód (dokładnie jeden). Na diagramie przy encji SAMOCHÓD: `||`.
- `jazdy.id_kursanta` jest **NOT NULL** → Każda jazda **musi** mieć kursanta (dokładnie jednego). Na diagramie przy encji KURSANT: `||`.
- `jazdy.id_instruktora` jest **NOT NULL** → Każda jazda **musi** mieć instruktora (dokładnie jednego). Na diagramie przy encji INSTRUKTOR: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `obecnosci` wskazuje dokładnie jeden wiersz `kursanci` i dokładnie jeden wiersz `tematy` → przy encjach KURSANT i TEMAT (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_instruktora`, `id_kursanta`, `id_samochodu`, `id_tematu`) — związek pokazuje linia. Tabela łącząca `obecnosci` → encja asocjacyjna **OBECNOŚĆ** (jeden wiersz = obecność jednego kursanta na jednym temacie) z atrybutem `data_obecnosci`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  INSTRUKTOR |o--|| SAMOCHOD : "jeździ"
  INSTRUKTOR ||--o{ JAZDA : "prowadzi"
  KURSANT ||--o{ JAZDA : "odbywa"
  TEMAT ||--o{ OBECNOSC : ""
  KURSANT ||--o{ OBECNOSC : ""
  SAMOCHOD["SAMOCHÓD"] {
    int id PK
    varchar nr_rejestracyjny
    varchar marka
    varchar model
    year rok_produkcji
    enum skrzynia
  }
  INSTRUKTOR {
    int id PK
    varchar imie
    varchar nazwisko
    varchar telefon
    varchar nr_legitymacji
    decimal stawka
  }
  JAZDA {
    int id PK
    date data
    time godzina
    tinyint liczba_godzin
    varchar uwagi
  }
  TEMAT {
    int id PK
    tinyint numer
    varchar tytul
    tinyint czas_h
  }
  KURSANT {
    int id PK
    varchar imie
    varchar nazwisko
    char pesel
    varchar telefon
    varchar email
    enum kategoria
    date data_rozpoczecia
    char nr_pkk
    tinyint teoria_zdana
  }
  OBECNOSC["OBECNOŚĆ"] {
    date data_obecnosci
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| SAMOCHÓD — INSTRUKTOR | przy SAMOCHÓD: `\|\|` dokładnie jeden (`instruktorzy.id_samochodu` NOT NULL) | przy INSTRUKTOR: `o\|` zero albo jeden — w danych **jest** 1 wiersz `samochody` bez pary w `instruktorzy` → kółko |
| INSTRUKTOR — JAZDA | przy INSTRUKTOR: `\|\|` dokładnie jeden (`jazdy.id_instruktora` NOT NULL) | przy JAZDA: `o<` zero albo wiele — w danych **jest** 1 wiersz `instruktorzy` bez pary w `jazdy` → kółko |
| KURSANT — JAZDA | przy KURSANT: `\|\|` dokładnie jeden (`jazdy.id_kursanta` NOT NULL) | przy JAZDA: `o<` zero albo wiele — w danych **jest** 2 wiersze `kursanci` bez pary w `jazdy` → kółko |
| TEMAT — OBECNOŚĆ | przy TEMAT: `\|\|` dokładnie jeden (`obecnosci.id_tematu` NOT NULL) | przy OBECNOŚĆ: `o<` zero albo wiele — w danych **jest** 1 wiersz `tematy` bez pary w `obecnosci` → kółko |
| KURSANT — OBECNOŚĆ | przy KURSANT: `\|\|` dokładnie jeden (`obecnosci.id_kursanta` NOT NULL) | przy OBECNOŚĆ: `o<` zero albo wiele — w danych **jest** 1 wiersz `kursanci` bez pary w `obecnosci` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-5"></a>

## Temat 5 — Przychodnia „Zdrowie+” · baza `zdrowie_plus`

Baza `zdrowie_plus` — przychodnia. Tabele: `gabinety`, `lekarze`, `pacjenci`, `wizyty`, `leki`, `przepisane_leki`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `gabinety` | 5 | `id` | encja |
| `lekarze` | 4 | `id` | encja |
| `leki` | 7 | `id` | encja |
| `pacjenci` | 10 | `id` | encja |
| `przepisane_leki` | 18 | `id_wizyty`, `id_leku` (złożony) | **tabela łącząca** |
| `wizyty` | 20 | `id` | encja |

**Tabela łącząca: `przepisane_leki`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_wizyty`, `id_leku`), a **każda z nich jest kluczem obcym** — `id_wizyty` wskazuje na `wizyty`, `id_leku` na `leki`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `dawkowanie`, `liczba_opakowan` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `lekarze.id_gabinetu` → `gabinety.id` | **tak** | nie | w Indeksach jest indeks na kolumnie `id_gabinetu` z „Unikalny: **Tak**”; w Strukturze „Null: Nie” |
| `wizyty.id_lekarza` → `lekarze.id` | nie | nie | w Indeksach indeks `id_lekarza` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `wizyty.id_pacjenta` → `pacjenci.id` | nie | nie | w Indeksach indeks `id_pacjenta` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `przepisane_leki.id_leku` → `leki.id` | nie | nie | w Indeksach `id_leku` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_wizyty`; „Null: Nie” — część klucza głównego nie może być pusta |
| `przepisane_leki.id_wizyty` → `wizyty.id` | nie | nie | w Indeksach `id_wizyty` występuje tylko w `PRIMARY`, razem z `id_leku` → unikalna jest **para** kolumn, a nie sama `id_wizyty`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| GABINET — LEKARZ | **1:1** | Klucz obcy `lekarze.id_gabinetu` ma `UNIQUE` → ten sam `id_gabinetu` może wystąpić w tabeli `lekarze` najwyżej raz → jeden lekarz ma jeden gabinet, a w gabinecie przyjmuje najwyżej jeden lekarz. |
| PACJENT — WIZYTA | **1:N** | Klucz obcy `id_pacjenta` jest w tabeli `wizyty` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden pacjent może mieć wiele wizyt. Strona „wiele” = WIZYTA. |
| LEKARZ — WIZYTA | **1:N** | Klucz obcy `id_lekarza` jest w tabeli `wizyty` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden lekarz może przyjąć wiele wizyt. Strona „wiele” = WIZYTA. |
| WIZYTA — LEK | **N:M** | Tabela łącząca `przepisane_leki`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → na jednej wizycie można przepisać wiele leków, a ten sam lek może być przepisany na wielu wizytach. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `lekarze.id_gabinetu` jest **NOT NULL** → Każdy lekarz **musi** mieć gabinet (dokładnie jeden). Na diagramie przy encji GABINET: `||`.
- `wizyty.id_pacjenta` jest **NOT NULL** → Każda wizyta **musi** mieć pacjenta (dokładnie jednego). Na diagramie przy encji PACJENT: `||`.
- `wizyty.id_lekarza` jest **NOT NULL** → Każda wizyta **musi** mieć lekarza (dokładnie jednego). Na diagramie przy encji LEKARZ: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `przepisane_leki` wskazuje dokładnie jeden wiersz `wizyty` i dokładnie jeden wiersz `leki` → przy encjach WIZYTA i LEK (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_gabinetu`, `id_lekarza`, `id_leku`, `id_pacjenta`, `id_wizyty`) — związek pokazuje linia. Tabela łącząca `przepisane_leki` → encja asocjacyjna **PRZEPISANY_LEK** (jeden wiersz = jeden lek przepisany na jednej wizycie) z atrybutami `dawkowanie`, `liczba_opakowan`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  LEKARZ |o--|| GABINET : "zajmuje"
  LEKARZ ||--o{ WIZYTA : "przyjmuje"
  PACJENT ||--o{ WIZYTA : "umawia"
  WIZYTA ||--o{ PRZEPISANY_LEK : ""
  LEK ||--o{ PRZEPISANY_LEK : ""
  GABINET {
    int id PK
    smallint numer
    tinyint pietro
    char telefon_wewn
  }
  LEKARZ {
    int id PK
    varchar imie
    varchar nazwisko
    char nr_pwz
    enum specjalizacja
    varchar telefon
  }
  PACJENT {
    int id PK
    varchar imie
    varchar nazwisko
    char pesel
    date data_urodzenia
    varchar telefon
    varchar email
  }
  WIZYTA {
    int id PK
    datetime data_godzina
    enum status
    tinyint nfz
    decimal oplata
    varchar rozpoznanie
  }
  LEK {
    int id PK
    varchar nazwa
    varchar dawka
    decimal cena
    tinyint na_recepte
  }
  PRZEPISANY_LEK {
    varchar dawkowanie
    tinyint liczba_opakowan
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| GABINET — LEKARZ | przy GABINET: `\|\|` dokładnie jeden (`lekarze.id_gabinetu` NOT NULL) | przy LEKARZ: `o\|` zero albo jeden — w danych **jest** 1 wiersz `gabinety` bez pary w `lekarze` → kółko |
| LEKARZ — WIZYTA | przy LEKARZ: `\|\|` dokładnie jeden (`wizyty.id_lekarza` NOT NULL) | przy WIZYTA: `o<` zero albo wiele — w danych **jest** 1 wiersz `lekarze` bez pary w `wizyty` → kółko |
| PACJENT — WIZYTA | przy PACJENT: `\|\|` dokładnie jeden (`wizyty.id_pacjenta` NOT NULL) | przy WIZYTA: `o<` zero albo wiele — w danych **jest** 2 wiersze `pacjenci` bez pary w `wizyty` → kółko |
| WIZYTA — PRZEPISANY_LEK | przy WIZYTA: `\|\|` dokładnie jeden (`przepisane_leki.id_wizyty` NOT NULL) | przy PRZEPISANY_LEK: `o<` zero albo wiele — w danych **jest** 5 wierszy `wizyty` bez pary w `przepisane_leki` → kółko |
| LEK — PRZEPISANY_LEK | przy LEK: `\|\|` dokładnie jeden (`przepisane_leki.id_leku` NOT NULL) | przy PRZEPISANY_LEK: `o<` zero albo wiele — w danych **jest** 1 wiersz `leki` bez pary w `przepisane_leki` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-6"></a>

## Temat 6 — Hotel „Pod Lipami” · baza `pod_lipami`

Baza `pod_lipami` — hotel. Tabele: `goscie`, `pokoje`, `rezerwacje`, `uslugi`, `dokupione_uslugi`, `opinie`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `dokupione_uslugi` | 14 | `id_rezerwacji`, `id_uslugi` (złożony) | **tabela łącząca** |
| `goscie` | 9 | `id` | encja |
| `opinie` | 7 | `id` | encja |
| `pokoje` | 8 | `id` | encja |
| `rezerwacje` | 16 | `id` | encja |
| `uslugi` | 5 | `id` | encja |

**Tabela łącząca: `dokupione_uslugi`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_rezerwacji`, `id_uslugi`), a **każda z nich jest kluczem obcym** — `id_rezerwacji` wskazuje na `rezerwacje`, `id_uslugi` na `uslugi`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `ile_razy` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `opinie.id_rezerwacji` → `rezerwacje.id` | **tak** | nie | w Indeksach jest indeks na kolumnie `id_rezerwacji` z „Unikalny: **Tak**”; w Strukturze „Null: Nie” |
| `rezerwacje.id_goscia` → `goscie.id` | nie | nie | w Indeksach indeks `id_goscia` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `rezerwacje.id_pokoju` → `pokoje.id` | nie | nie | w Indeksach indeks `id_pokoju` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `dokupione_uslugi.id_rezerwacji` → `rezerwacje.id` | nie | nie | w Indeksach `id_rezerwacji` występuje tylko w `PRIMARY`, razem z `id_uslugi` → unikalna jest **para** kolumn, a nie sama `id_rezerwacji`; „Null: Nie” — część klucza głównego nie może być pusta |
| `dokupione_uslugi.id_uslugi` → `uslugi.id` | nie | nie | w Indeksach `id_uslugi` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_rezerwacji`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| REZERWACJA — OPINIA | **1:1** | Klucz obcy `opinie.id_rezerwacji` ma `UNIQUE` → ten sam `id_rezerwacji` może wystąpić w tabeli `opinie` najwyżej raz → do jednej rezerwacji jest najwyżej jedna opinia, a opinia dotyczy jednej rezerwacji. |
| GOŚĆ — REZERWACJA | **1:N** | Klucz obcy `id_goscia` jest w tabeli `rezerwacje` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden gość może mieć wiele rezerwacji. Strona „wiele” = REZERWACJA. |
| POKÓJ — REZERWACJA | **1:N** | Klucz obcy `id_pokoju` jest w tabeli `rezerwacje` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden pokój może mieć wiele rezerwacji. Strona „wiele” = REZERWACJA. |
| REZERWACJA — USŁUGA | **N:M** | Tabela łącząca `dokupione_uslugi`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → do jednej rezerwacji można dokupić wiele usług, a tę samą usługę można dokupić do wielu rezerwacji. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `opinie.id_rezerwacji` jest **NOT NULL** → Każda opinia **musi** dotyczyć rezerwacji (dokładnie jednej). Na diagramie przy encji REZERWACJA: `||`.
- `rezerwacje.id_goscia` jest **NOT NULL** → Każda rezerwacja **musi** mieć gościa (dokładnie jednego). Na diagramie przy encji GOŚĆ: `||`.
- `rezerwacje.id_pokoju` jest **NOT NULL** → Każda rezerwacja **musi** dotyczyć pokoju (dokładnie jednego). Na diagramie przy encji POKÓJ: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `dokupione_uslugi` wskazuje dokładnie jeden wiersz `rezerwacje` i dokładnie jeden wiersz `uslugi` → przy encjach REZERWACJA i USŁUGA (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_goscia`, `id_pokoju`, `id_rezerwacji`, `id_uslugi`) — związek pokazuje linia. Tabela łącząca `dokupione_uslugi` → encja asocjacyjna **DOKUPIONA_USŁUGA** (jeden wiersz = jedna usługa dokupiona do jednej rezerwacji) z atrybutem `ile_razy`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  GOSC ||--|{ REZERWACJA : "robi"
  POKOJ ||--o{ REZERWACJA : "dotyczy"
  REZERWACJA ||--o| OPINIA : "oceniona w"
  REZERWACJA ||--o{ DOKUPIONA_USLUGA : ""
  USLUGA ||--o{ DOKUPIONA_USLUGA : ""
  OPINIA {
    int id PK
    tinyint ocena
    text komentarz
    date data_wystawienia
  }
  GOSC["GOŚĆ"] {
    int id PK
    varchar imie
    varchar nazwisko
    varchar nr_dokumentu
    char kraj
    varchar telefon
    varchar email
  }
  POKOJ["POKÓJ"] {
    int id PK
    smallint numer
    tinyint pietro
    enum typ
    decimal cena_noc
    tinyint balkon
  }
  REZERWACJA {
    int id PK
    date data_przyjazdu
    date data_wyjazdu
    tinyint liczba_osob
    varchar uwagi
  }
  USLUGA["USŁUGA"] {
    int id PK
    varchar nazwa
    decimal cena
    enum naliczanie
  }
  DOKUPIONA_USLUGA["DOKUPIONA_USŁUGA"] {
    tinyint ile_razy
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| GOŚĆ — REZERWACJA | przy GOŚĆ: `\|\|` dokładnie jeden (`rezerwacje.id_goscia` NOT NULL) | przy REZERWACJA: `\|<` jeden albo wiele — w danych **nie ma** wiersza `goscie` bez pary w `rezerwacje` → kreska |
| POKÓJ — REZERWACJA | przy POKÓJ: `\|\|` dokładnie jeden (`rezerwacje.id_pokoju` NOT NULL) | przy REZERWACJA: `o<` zero albo wiele — w danych **jest** 1 wiersz `pokoje` bez pary w `rezerwacje` → kółko |
| REZERWACJA — OPINIA | przy REZERWACJA: `\|\|` dokładnie jeden (`opinie.id_rezerwacji` NOT NULL) | przy OPINIA: `o\|` zero albo jeden — w danych **jest** 9 wierszy `rezerwacje` bez pary w `opinie` → kółko |
| REZERWACJA — DOKUPIONA_USŁUGA | przy REZERWACJA: `\|\|` dokładnie jeden (`dokupione_uslugi.id_rezerwacji` NOT NULL) | przy DOKUPIONA_USŁUGA: `o<` zero albo wiele — w danych **jest** 5 wierszy `rezerwacje` bez pary w `dokupione_uslugi` → kółko |
| USŁUGA — DOKUPIONA_USŁUGA | przy USŁUGA: `\|\|` dokładnie jeden (`dokupione_uslugi.id_uslugi` NOT NULL) | przy DOKUPIONA_USŁUGA: `o<` zero albo wiele — w danych **jest** 1 wiersz `uslugi` bez pary w `dokupione_uslugi` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-7"></a>

## Temat 7 — Sklep internetowy „BitByte” · baza `bitbyte`

Baza `bitbyte` — sklep internetowy z częściami komputerowymi. Tabele: `klienci`, `kategorie`, `produkty`, `zamowienia`, `pozycje_zamowienia`, `paczki`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `kategorie` | 5 | `id` | encja |
| `klienci` | 10 | `id` | encja |
| `paczki` | 9 | `id` | encja |
| `pozycje_zamowienia` | 26 | `id_zamowienia`, `id_produktu` (złożony) | **tabela łącząca** |
| `produkty` | 12 | `id` | encja |
| `zamowienia` | 14 | `id` | encja |

**Tabela łącząca: `pozycje_zamowienia`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_zamowienia`, `id_produktu`), a **każda z nich jest kluczem obcym** — `id_zamowienia` wskazuje na `zamowienia`, `id_produktu` na `produkty`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `liczba_sztuk`, `cena_zakupu` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `paczki.id_zamowienia` → `zamowienia.id` | **tak** | nie | w Indeksach jest indeks na kolumnie `id_zamowienia` z „Unikalny: **Tak**”; w Strukturze „Null: Nie” |
| `produkty.id_kategorii` → `kategorie.id` | nie | nie | w Indeksach indeks `id_kategorii` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `zamowienia.id_klienta` → `klienci.id` | nie | nie | w Indeksach indeks `id_klienta` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `pozycje_zamowienia.id_produktu` → `produkty.id` | nie | nie | w Indeksach `id_produktu` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_zamowienia`; „Null: Nie” — część klucza głównego nie może być pusta |
| `pozycje_zamowienia.id_zamowienia` → `zamowienia.id` | nie | nie | w Indeksach `id_zamowienia` występuje tylko w `PRIMARY`, razem z `id_produktu` → unikalna jest **para** kolumn, a nie sama `id_zamowienia`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| ZAMÓWIENIE — PACZKA | **1:1** | Klucz obcy `paczki.id_zamowienia` ma `UNIQUE` → ten sam `id_zamowienia` może wystąpić w tabeli `paczki` najwyżej raz → jedno zamówienie jest wysłane najwyżej w jednej paczce, a paczka dotyczy jednego zamówienia. |
| KATEGORIA — PRODUKT | **1:N** | Klucz obcy `id_kategorii` jest w tabeli `produkty` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jedna kategoria może obejmować wiele produktów. Strona „wiele” = PRODUKT. |
| KLIENT — ZAMÓWIENIE | **1:N** | Klucz obcy `id_klienta` jest w tabeli `zamowienia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden klient może złożyć wiele zamówień. Strona „wiele” = ZAMÓWIENIE. |
| ZAMÓWIENIE — PRODUKT | **N:M** | Tabela łącząca `pozycje_zamowienia`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → jedno zamówienie może zawierać wiele produktów, a ten sam produkt może być w wielu zamówieniach. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `paczki.id_zamowienia` jest **NOT NULL** → Każda paczka **musi** dotyczyć zamówienia (dokładnie jednego). Na diagramie przy encji ZAMÓWIENIE: `||`.
- `produkty.id_kategorii` jest **NOT NULL** → Każdy produkt **musi** należeć do kategorii (dokładnie jednej). Na diagramie przy encji KATEGORIA: `||`.
- `zamowienia.id_klienta` jest **NOT NULL** → Każde zamówienie **musi** mieć klienta (dokładnie jednego). Na diagramie przy encji KLIENT: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `pozycje_zamowienia` wskazuje dokładnie jeden wiersz `zamowienia` i dokładnie jeden wiersz `produkty` → przy encjach ZAMÓWIENIE i PRODUKT (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_kategorii`, `id_klienta`, `id_produktu`, `id_zamowienia`) — związek pokazuje linia. Tabela łącząca `pozycje_zamowienia` → encja asocjacyjna **POZYCJA_ZAMÓWIENIA** (jeden wiersz = jeden produkt w jednym zamówieniu) z atrybutami `liczba_sztuk`, `cena_zakupu`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  KLIENT ||--o{ ZAMOWIENIE : "składa"
  ZAMOWIENIE ||--o| PACZKA : "wysłane w"
  ZAMOWIENIE ||--|{ POZYCJA_ZAMOWIENIA : ""
  PRODUKT ||--o{ POZYCJA_ZAMOWIENIA : ""
  KATEGORIA ||--o{ PRODUKT : "obejmuje"
  KLIENT {
    int id PK
    varchar imie
    varchar nazwisko
    varchar email
    varchar telefon
    varchar adres
    char kod_pocztowy
    tinyint firma
    char nip
  }
  KATEGORIA {
    int id PK
    varchar nazwa
    varchar opis
    tinyint widoczna
  }
  PACZKA {
    int id PK
    varchar nr_przesylki
    enum kurier
    date data_nadania
    date data_doreczenia
  }
  ZAMOWIENIE["ZAMÓWIENIE"] {
    int id PK
    datetime data_godzina
    enum status
    enum platnosc
  }
  PRODUKT {
    int id PK
    varchar nazwa
    varchar producent
    char ean
    decimal cena
    smallint stan
    tinyint gwarancja_mies
    text opis
  }
  POZYCJA_ZAMOWIENIA["POZYCJA_ZAMÓWIENIA"] {
    smallint liczba_sztuk
    decimal cena_zakupu
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| KLIENT — ZAMÓWIENIE | przy KLIENT: `\|\|` dokładnie jeden (`zamowienia.id_klienta` NOT NULL) | przy ZAMÓWIENIE: `o<` zero albo wiele — w danych **jest** 2 wiersze `klienci` bez pary w `zamowienia` → kółko |
| ZAMÓWIENIE — PACZKA | przy ZAMÓWIENIE: `\|\|` dokładnie jeden (`paczki.id_zamowienia` NOT NULL) | przy PACZKA: `o\|` zero albo jeden — w danych **jest** 5 wierszy `zamowienia` bez pary w `paczki` → kółko |
| ZAMÓWIENIE — POZYCJA_ZAMÓWIENIA | przy ZAMÓWIENIE: `\|\|` dokładnie jeden (`pozycje_zamowienia.id_zamowienia` NOT NULL) | przy POZYCJA_ZAMÓWIENIA: `\|<` jeden albo wiele — w danych **nie ma** wiersza `zamowienia` bez pary w `pozycje_zamowienia` → kreska |
| PRODUKT — POZYCJA_ZAMÓWIENIA | przy PRODUKT: `\|\|` dokładnie jeden (`pozycje_zamowienia.id_produktu` NOT NULL) | przy POZYCJA_ZAMÓWIENIA: `o<` zero albo wiele — w danych **jest** 3 wiersze `produkty` bez pary w `pozycje_zamowienia` → kółko |
| KATEGORIA — PRODUKT | przy KATEGORIA: `\|\|` dokładnie jeden (`produkty.id_kategorii` NOT NULL) | przy PRODUKT: `o<` zero albo wiele — w danych **jest** 1 wiersz `kategorie` bez pary w `produkty` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-8"></a>

## Temat 8 — Serwis komputerowy i GSM „FixIT” · baza `fixit`

Baza `fixit` — serwis komputerowy i GSM. Tabele: `klienci`, `urzadzenia`, `zlecenia`, `stanowiska`, `serwisanci`, `prace`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `klienci` | 8 | `id` | encja |
| `prace` | 19 | `id_zlecenia`, `id_serwisanta` (złożony) | **tabela łącząca** |
| `serwisanci` | 4 | `id` | encja |
| `stanowiska` | 5 | `id` | encja |
| `urzadzenia` | 12 | `id` | encja |
| `zlecenia` | 16 | `id` | encja |

**Tabela łącząca: `prace`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_zlecenia`, `id_serwisanta`), a **każda z nich jest kluczem obcym** — `id_zlecenia` wskazuje na `zlecenia`, `id_serwisanta` na `serwisanci`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `godziny` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `serwisanci.id_stanowiska` → `stanowiska.id` | **tak** | nie | w Indeksach jest indeks na kolumnie `id_stanowiska` z „Unikalny: **Tak**”; w Strukturze „Null: Nie” |
| `urzadzenia.id_klienta` → `klienci.id` | nie | nie | w Indeksach indeks `id_klienta` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `zlecenia.id_urzadzenia` → `urzadzenia.id` | nie | nie | w Indeksach indeks `id_urzadzenia` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `prace.id_serwisanta` → `serwisanci.id` | nie | nie | w Indeksach `id_serwisanta` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_zlecenia`; „Null: Nie” — część klucza głównego nie może być pusta |
| `prace.id_zlecenia` → `zlecenia.id` | nie | nie | w Indeksach `id_zlecenia` występuje tylko w `PRIMARY`, razem z `id_serwisanta` → unikalna jest **para** kolumn, a nie sama `id_zlecenia`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| STANOWISKO — SERWISANT | **1:1** | Klucz obcy `serwisanci.id_stanowiska` ma `UNIQUE` → ten sam `id_stanowiska` może wystąpić w tabeli `serwisanci` najwyżej raz → jeden serwisant ma jedno stanowisko, a przy stanowisku pracuje najwyżej jeden serwisant. |
| KLIENT — URZĄDZENIE | **1:N** | Klucz obcy `id_klienta` jest w tabeli `urzadzenia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden klient może mieć wiele urządzeń. Strona „wiele” = URZĄDZENIE. |
| URZĄDZENIE — ZLECENIE | **1:N** | Klucz obcy `id_urzadzenia` jest w tabeli `zlecenia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jedno urządzenie może mieć wiele zleceń naprawy. Strona „wiele” = ZLECENIE. |
| ZLECENIE — SERWISANT | **N:M** | Tabela łącząca `prace`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → przy jednym zleceniu może pracować wielu serwisantów, a jeden serwisant może pracować przy wielu zleceniach. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `serwisanci.id_stanowiska` jest **NOT NULL** → Każdy serwisant **musi** mieć stanowisko (dokładnie jedno). Na diagramie przy encji STANOWISKO: `||`.
- `urzadzenia.id_klienta` jest **NOT NULL** → Każde urządzenie **musi** należeć do klienta (dokładnie jednego). Na diagramie przy encji KLIENT: `||`.
- `zlecenia.id_urzadzenia` jest **NOT NULL** → Każde zlecenie **musi** dotyczyć urządzenia (dokładnie jednego). Na diagramie przy encji URZĄDZENIE: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `prace` wskazuje dokładnie jeden wiersz `zlecenia` i dokładnie jeden wiersz `serwisanci` → przy encjach ZLECENIE i SERWISANT (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_klienta`, `id_serwisanta`, `id_stanowiska`, `id_urzadzenia`, `id_zlecenia`) — związek pokazuje linia. Tabela łącząca `prace` → encja asocjacyjna **PRACA** (jeden wiersz = praca jednego serwisanta przy jednym zleceniu) z atrybutem `godziny`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  KLIENT ||--|{ URZADZENIE : "posiada"
  URZADZENIE ||--|{ ZLECENIE : "dotyczy"
  ZLECENIE ||--o{ PRACA : ""
  SERWISANT ||--o{ PRACA : ""
  SERWISANT |o--|| STANOWISKO : "ma stanowisko"
  KLIENT {
    int id PK
    varchar imie
    varchar nazwisko
    varchar telefon
    varchar email
  }
  URZADZENIE["URZĄDZENIE"] {
    int id PK
    enum rodzaj
    varchar marka
    varchar model
    varchar nr_seryjny
    char imei
  }
  STANOWISKO {
    int id PK
    tinyint numer
    enum strefa
    tinyint stacja_lutownicza
  }
  ZLECENIE {
    int id PK
    date data_przyjecia
    text opis_usterki
    enum status
    tinyint gwarancja
    decimal koszt
    date data_odbioru
  }
  SERWISANT {
    int id PK
    varchar imie
    varchar nazwisko
    varchar telefon
    date data_zatrudnienia
    decimal stawka
  }
  PRACA {
    decimal godziny
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| KLIENT — URZĄDZENIE | przy KLIENT: `\|\|` dokładnie jeden (`urzadzenia.id_klienta` NOT NULL) | przy URZĄDZENIE: `\|<` jeden albo wiele — w danych **nie ma** wiersza `klienci` bez pary w `urzadzenia` → kreska |
| URZĄDZENIE — ZLECENIE | przy URZĄDZENIE: `\|\|` dokładnie jeden (`zlecenia.id_urzadzenia` NOT NULL) | przy ZLECENIE: `\|<` jeden albo wiele — w danych **nie ma** wiersza `urzadzenia` bez pary w `zlecenia` → kreska |
| ZLECENIE — PRACA | przy ZLECENIE: `\|\|` dokładnie jeden (`prace.id_zlecenia` NOT NULL) | przy PRACA: `o<` zero albo wiele — w danych **jest** 2 wiersze `zlecenia` bez pary w `prace` → kółko |
| SERWISANT — PRACA | przy SERWISANT: `\|\|` dokładnie jeden (`prace.id_serwisanta` NOT NULL) | przy PRACA: `o<` zero albo wiele — w danych **jest** 1 wiersz `serwisanci` bez pary w `prace` → kółko |
| STANOWISKO — SERWISANT | przy STANOWISKO: `\|\|` dokładnie jeden (`serwisanci.id_stanowiska` NOT NULL) | przy SERWISANT: `o\|` zero albo jeden — w danych **jest** 1 wiersz `stanowiska` bez pary w `serwisanci` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-9"></a>

## Temat 9 — Biblioteka miejska „Zakładka” · baza `zakladka`

Baza `zakladka` — biblioteka miejska. Tabele: `czytelnicy`, `karty`, `autorzy`, `ksiazki`, `autorstwa`, `wypozyczenia`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `autorstwa` | 13 | `id_autora`, `id_ksiazki` (złożony) | **tabela łącząca** |
| `autorzy` | 7 | `id` | encja |
| `czytelnicy` | 10 | `id` | encja |
| `karty` | 10 | `id` | encja |
| `ksiazki` | 11 | `id` | encja |
| `wypozyczenia` | 20 | `id` | encja |

**Tabela łącząca: `autorstwa`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_autora`, `id_ksiazki`), a **każda z nich jest kluczem obcym** — `id_autora` wskazuje na `autorzy`, `id_ksiazki` na `ksiazki`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `rola` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `karty.id_czytelnika` → `czytelnicy.id` | **tak** | nie | w Indeksach jest indeks na kolumnie `id_czytelnika` z „Unikalny: **Tak**”; w Strukturze „Null: Nie” |
| `wypozyczenia.id_czytelnika` → `czytelnicy.id` | nie | nie | w Indeksach indeks `id_czytelnika` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `wypozyczenia.id_ksiazki` → `ksiazki.id` | nie | nie | w Indeksach indeks `id_ksiazki` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `autorstwa.id_autora` → `autorzy.id` | nie | nie | w Indeksach `id_autora` występuje tylko w `PRIMARY`, razem z `id_ksiazki` → unikalna jest **para** kolumn, a nie sama `id_autora`; „Null: Nie” — część klucza głównego nie może być pusta |
| `autorstwa.id_ksiazki` → `ksiazki.id` | nie | nie | w Indeksach `id_ksiazki` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_autora`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| CZYTELNIK — KARTA | **1:1** | Klucz obcy `karty.id_czytelnika` ma `UNIQUE` → ten sam `id_czytelnika` może wystąpić w tabeli `karty` najwyżej raz → jeden czytelnik ma najwyżej jedną kartę, a karta należy do jednego czytelnika. |
| CZYTELNIK — WYPOŻYCZENIE | **1:N** | Klucz obcy `id_czytelnika` jest w tabeli `wypozyczenia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden czytelnik może mieć wiele wypożyczeń. Strona „wiele” = WYPOŻYCZENIE. |
| KSIĄŻKA — WYPOŻYCZENIE | **1:N** | Klucz obcy `id_ksiazki` jest w tabeli `wypozyczenia` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jedna książka może być wypożyczona wiele razy. Strona „wiele” = WYPOŻYCZENIE. |
| AUTOR — KSIĄŻKA | **N:M** | Tabela łącząca `autorstwa`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → jeden autor może napisać wiele książek, a jedna książka może mieć wielu autorów. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `karty.id_czytelnika` jest **NOT NULL** → Każda karta **musi** należeć do czytelnika (dokładnie jednego). Na diagramie przy encji CZYTELNIK: `||`.
- `wypozyczenia.id_czytelnika` jest **NOT NULL** → Każde wypożyczenie **musi** mieć czytelnika (dokładnie jednego). Na diagramie przy encji CZYTELNIK: `||`.
- `wypozyczenia.id_ksiazki` jest **NOT NULL** → Każde wypożyczenie **musi** dotyczyć książki (dokładnie jednej). Na diagramie przy encji KSIĄŻKA: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `autorstwa` wskazuje dokładnie jeden wiersz `autorzy` i dokładnie jeden wiersz `ksiazki` → przy encjach AUTOR i KSIĄŻKA (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_autora`, `id_czytelnika`, `id_ksiazki`) — związek pokazuje linia. Tabela łącząca `autorstwa` → encja asocjacyjna **AUTORSTWO** (jeden wiersz = udział jednego autora w jednej książce) z atrybutem `rola`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  CZYTELNIK ||--|| KARTA : "otrzymuje"
  CZYTELNIK ||--o{ WYPOZYCZENIE : "wypożycza"
  KSIAZKA ||--o{ WYPOZYCZENIE : "dotyczy"
  AUTOR ||--|{ AUTORSTWO : ""
  KSIAZKA ||--|{ AUTORSTWO : ""
  KARTA {
    int id PK
    char numer
    date data_wydania
    date data_waznosci
  }
  CZYTELNIK {
    int id PK
    varchar imie
    varchar nazwisko
    char pesel
    varchar telefon
    varchar email
  }
  AUTOR {
    int id PK
    varchar imie
    varchar nazwisko
    char kraj
  }
  KSIAZKA["KSIĄŻKA"] {
    int id PK
    varchar tytul
    char isbn
    year rok_wydania
    varchar gatunek
    tinyint liczba_egzemplarzy
  }
  WYPOZYCZENIE["WYPOŻYCZENIE"] {
    int id PK
    date data_wypozyczenia
    date termin_zwrotu
    date data_zwrotu
    decimal kara
  }
  AUTORSTWO {
    enum rola
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| CZYTELNIK — KARTA | przy CZYTELNIK: `\|\|` dokładnie jeden (`karty.id_czytelnika` NOT NULL) | przy KARTA: `\|\|` dokładnie jeden — w danych **nie ma** wiersza `czytelnicy` bez pary w `karty` → kreska |
| CZYTELNIK — WYPOŻYCZENIE | przy CZYTELNIK: `\|\|` dokładnie jeden (`wypozyczenia.id_czytelnika` NOT NULL) | przy WYPOŻYCZENIE: `o<` zero albo wiele — w danych **jest** 2 wiersze `czytelnicy` bez pary w `wypozyczenia` → kółko |
| KSIĄŻKA — WYPOŻYCZENIE | przy KSIĄŻKA: `\|\|` dokładnie jeden (`wypozyczenia.id_ksiazki` NOT NULL) | przy WYPOŻYCZENIE: `o<` zero albo wiele — w danych **jest** 2 wiersze `ksiazki` bez pary w `wypozyczenia` → kółko |
| AUTOR — AUTORSTWO | przy AUTOR: `\|\|` dokładnie jeden (`autorstwa.id_autora` NOT NULL) | przy AUTORSTWO: `\|<` jeden albo wiele — w danych **nie ma** wiersza `autorzy` bez pary w `autorstwa` → kreska |
| KSIĄŻKA — AUTORSTWO | przy KSIĄŻKA: `\|\|` dokładnie jeden (`autorstwa.id_ksiazki` NOT NULL) | przy AUTORSTWO: `\|<` jeden albo wiele — w danych **nie ma** wiersza `ksiazki` bez pary w `autorstwa` → kreska |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.

---

<a id="temat-10"></a>

## Temat 10 — Szkoła językowa „Lingwista” · baza `lingwista`

Baza `lingwista` — szkoła językowa. Tabele: `lektorzy`, `sale`, `grupy`, `kursanci`, `udzialy`, `platnosci`.

### B1 — Tabele

| Tabela | Wierszy | Klucz główny | Co to jest |
|---|---|---|---|
| `grupy` | 6 | `id` | encja |
| `kursanci` | 12 | `id` | encja |
| `lektorzy` | 5 | `id` | encja |
| `platnosci` | 22 | `id` | encja |
| `sale` | 5 | `id` | encja |
| `udzialy` | 17 | `id_kursanta`, `id_grupy` (złożony) | **tabela łącząca** |

**Tabela łącząca: `udzialy`.** Jej klucz główny jest **złożony z dwóch kolumn** (`id_kursanta`, `id_grupy`), a **każda z nich jest kluczem obcym** — `id_kursanta` wskazuje na `kursanci`, `id_grupy` na `grupy`. W Projektancie widać przy niej dwa kluczyki i dwie linie do innych tabel. Poza kluczami ma tylko `data_zapisu`, `wynik_testu` — cechy **pary**, nie jednej z tabel.

> Gdzie sprawdzić: liczba wierszy — baza → **Struktura** (kolumna „Wiersze”) albo dokładnie: **SQL** → `SELECT COUNT(*) FROM nazwa_tabeli;`. Klucz główny — tabela → **Struktura** → **Indeksy**, wiersz `PRIMARY`.

### B2 — Klucze obce

| Klucz obcy | UNIQUE | NULL | Skąd to wiem |
|---|---|---|---|
| `grupy.id_lektora` → `lektorzy.id` | nie | nie | w Indeksach indeks `id_lektora` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `grupy.id_sali` → `sale.id` | **tak** | **tak** | w Indeksach jest indeks na kolumnie `id_sali` z „Unikalny: **Tak**”; w Strukturze „Null: **Tak**” |
| `platnosci.id_kursanta` → `kursanci.id` | nie | nie | w Indeksach indeks `id_kursanta` ma „Unikalny: Nie” (MySQL sam go tworzy dla klucza obcego); w Strukturze „Null: Nie” |
| `udzialy.id_grupy` → `grupy.id` | nie | nie | w Indeksach `id_grupy` ma własny indeks z „Unikalny: Nie” (MySQL tworzy go dla klucza obcego), a w `PRIMARY` jest tylko w parze z `id_kursanta`; „Null: Nie” — część klucza głównego nie może być pusta |
| `udzialy.id_kursanta` → `kursanci.id` | nie | nie | w Indeksach `id_kursanta` występuje tylko w `PRIMARY`, razem z `id_grupy` → unikalna jest **para** kolumn, a nie sama `id_kursanta`; „Null: Nie” — część klucza głównego nie może być pusta |

Razem **5 kluczy obcych** — tyle linii widać w Projektancie (w tym 2 z tabeli łączącej).

### B3 — Liczność

| Związek | Rodzaj | Uzasadnienie z kluczy |
|---|---|---|
| SALA — GRUPA | **1:1** | Klucz obcy `grupy.id_sali` ma `UNIQUE` → ten sam `id_sali` może wystąpić w tabeli `grupy` najwyżej raz → jedna grupa ma najwyżej jedną salę, a sala jest przypisana najwyżej jednej grupie. |
| LEKTOR — GRUPA | **1:N** | Klucz obcy `id_lektora` jest w tabeli `grupy` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden lektor może uczyć wiele grup. Strona „wiele” = GRUPA. |
| KURSANT — PŁATNOŚĆ | **1:N** | Klucz obcy `id_kursanta` jest w tabeli `platnosci` i nie ma `UNIQUE` → ta sama wartość może się powtarzać → jeden kursant może mieć wiele płatności. Strona „wiele” = PŁATNOŚĆ. |
| KURSANT — GRUPA | **N:M** | Tabela łącząca `udzialy`: dwa klucze obce razem tworzą klucz główny → unikalna jest tylko para, a każda z kolumn osobno może się powtarzać → jeden kursant może uczęszczać do wielu grup, a w jednej grupie może być wielu kursantów. To **jeden** związek, choć w Projektancie są dwie linie. |

Razem **4 związki**: 1:1, 1:N, 1:N i N:M.

### B4 — Opcjonalność po stronie klucza obcego

- `grupy.id_sali` jest **NULL** → Każda grupa **może** mieć salę (najwyżej jedną) — `NULL` oznacza grupę bez sali (np. zajęcia online). Na diagramie przy encji SALA: `o|`.
- `grupy.id_lektora` jest **NOT NULL** → Każda grupa **musi** mieć lektora (dokładnie jednego). Na diagramie przy encji LEKTOR: `||`.
- `platnosci.id_kursanta` jest **NOT NULL** → Każda płatność **musi** należeć do kursanta (dokładnie jednego). Na diagramie przy encji KURSANT: `||`.
- *(dodatkowo, do diagramu)* W tabeli łączącej oba klucze obce są `NOT NULL` → każdy wiersz `udzialy` wskazuje dokładnie jeden wiersz `kursanci` i dokładnie jeden wiersz `grupy` → przy encjach KURSANT i GRUPA (od strony encji asocjacyjnej) kreski `||`.

### B5 — Diagram Martina

Encje = tabele bez tabeli łączącej. W prostokątach **nie ma kluczy obcych** (`id_grupy`, `id_kursanta`, `id_lektora`, `id_sali`) — związek pokazuje linia. Tabela łącząca `udzialy` → encja asocjacyjna **UDZIAŁ** (jeden wiersz = udział jednego kursanta w jednej grupie) z atrybutami `data_zapisu`, `wynik_testu`. Nazwa encji asocjacyjnej może być inna — byle był to rzeczownik opisujący parę.

```mermaid
erDiagram
  LEKTOR ||--o{ GRUPA : "uczy"
  SALA |o--o| GRUPA : "ma zajęcia w"
  GRUPA ||--o{ UDZIAL : ""
  KURSANT ||--|{ UDZIAL : ""
  KURSANT ||--o{ PLATNOSC : "wpłaca"
  LEKTOR {
    int id PK
    varchar imie
    varchar nazwisko
    varchar telefon
    varchar jezyk
    decimal stawka
  }
  PLATNOSC["PŁATNOŚĆ"] {
    int id PK
    date data
    decimal kwota
    enum sposob
    char za_miesiac
  }
  SALA {
    int id PK
    smallint numer
    tinyint pietro
    tinyint liczba_miejsc
    tinyint tablica_interaktywna
  }
  GRUPA {
    int id PK
    varchar nazwa
    varchar jezyk
    enum poziom
    enum dzien_tygodnia
    time godzina
    decimal cena_miesiac
  }
  KURSANT {
    int id PK
    varchar imie
    varchar nazwisko
    date data_urodzenia
    varchar telefon
    varchar email
  }
  UDZIAL["UDZIAŁ"] {
    date data_zapisu
    tinyint wynik_testu
  }
```

**Jak czytać końce linii:**

| Linia | Znak przy „rodzicu” — z B4 (`NULL` / `NOT NULL`) | Znak przy „dziecku” — liczność z B3 + kreska/kółko **z danych** (sprawdzisz w B6) |
|---|---|---|
| LEKTOR — GRUPA | przy LEKTOR: `\|\|` dokładnie jeden (`grupy.id_lektora` NOT NULL) | przy GRUPA: `o<` zero albo wiele — w danych **jest** 1 wiersz `lektorzy` bez pary w `grupy` → kółko |
| SALA — GRUPA | przy SALA: `o\|` zero albo jeden (`grupy.id_sali` NULL) | przy GRUPA: `o\|` zero albo jeden — w danych **jest** 1 wiersz `sale` bez pary w `grupy` → kółko |
| GRUPA — UDZIAŁ | przy GRUPA: `\|\|` dokładnie jeden (`udzialy.id_grupy` NOT NULL) | przy UDZIAŁ: `o<` zero albo wiele — w danych **jest** 2 wiersze `grupy` bez pary w `udzialy` → kółko |
| KURSANT — UDZIAŁ | przy KURSANT: `\|\|` dokładnie jeden (`udzialy.id_kursanta` NOT NULL) | przy UDZIAŁ: `\|<` jeden albo wiele — w danych **nie ma** wiersza `kursanci` bez pary w `udzialy` → kreska |
| KURSANT — PŁATNOŚĆ | przy KURSANT: `\|\|` dokładnie jeden (`platnosci.id_kursanta` NOT NULL) | przy PŁATNOŚĆ: `o<` zero albo wiele — w danych **jest** 2 wiersze `kursanci` bez pary w `platnosci` → kółko |

Znak przy „rodzicu” wynika ze **struktury** (B4) i jest pewny. Znak przy „dziecku”: stopka albo kreska (liczność) wynika z `UNIQUE` (B3), a kółko/kreska obok niej — tylko **z danych**, czyli z zapytania w B6. Dane pokazują stan na dziś, a nie regułę firmy.
