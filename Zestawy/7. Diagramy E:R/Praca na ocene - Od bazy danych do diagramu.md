# Praca na ocenę — od bazy do diagramu

Tym razem jest **odwrotnie** niż zwykle. Nie dostajesz opisu klienta — dostajesz **gotową bazę danych** jakiejś firmy: tabele i dane. Jak detektyw odtwarzasz z niej **diagram ER w notacji Martina** i sprawdzasz zapytaniami, co z bazy wiemy **na pewno**, a co dane tylko **podpowiadają**.

To dokładnie ta umiejętność, której potrzebujesz na egzaminie INF.03: tam baza jest pokazana jako rysunek tabel (jak w Projektancie phpMyAdmin), a Ty musisz zrozumieć, co z czym jest połączone.

Numer bazy dostajesz od nauczyciela. Plik: `Bazy/tematy/tematN_….sql` (N = Twój numer).

---

## Zasady

- Pracujesz **samodzielnie** przy komputerze (phpMyAdmin) i na **czystych kartkach A4**: kartka 1 — odpowiedzi B1–B4, B6, B7; kartka 2 — diagram (B5). Na górze każdej kartki: **imię i nazwisko, numer bazy, data**.
- Możesz korzystać ze ściągi `Sciaga - diagramy ER.html`, ściągi z JOIN-ów, karty pracy z diagramów ER i swoich notatek.
- Masz **rozumieć każdą linijkę i każdy symbol**. Nie przepisuj od kolegi ani z czatu.
- Nie wiesz, jak ruszyć dalej? Pytaj nauczyciela — dostaniesz wskazówkę, nie odpowiedź.
- **Telefon schowany.** Kto w trakcie pracy siedzi w telefonie, kończy pracę i oddaje kartki w takim stanie, w jakim są.
- Praca powstaje **tylko na lekcjach**: na koniec każdej lekcji oddajesz kartki, na następnej dostajesz je z powrotem.
- Ocena jest **cząstkowa**, według progów podanych niżej.

**Start:** phpMyAdmin → **Import** → wybierz plik swojej bazy → **Import**. Plik sam tworzy bazę (np. `autorent`). Potem: baza → **Więcej** → **Projektant**.

---

## Zadanie

| Nr | Co zrobić |
|---|---|
| **B1** | **Tabele.** Wypisz wszystkie tabele. Przy każdej: liczba wierszy (moc) i klucz główny. Wskaż **tabelę łączącą** i napisz, po czym ją poznałeś/poznałaś. |
| **B2** | **Klucze obce.** Wypisz wszystkie w postaci `tabela.kolumna → tabela.kolumna` (Projektant albo Struktura → Widok relacyjny). Przy każdym zapisz: czy ma `UNIQUE` (Struktura → Indeksy) i czy może być `NULL` (Struktura, kolumna „Null”). |
| **B3** | **Liczność.** Dla każdego związku podaj **1:1 / 1:N / N:M** i uzasadnij jednym zdaniem **z kluczy** (np. „klucz obcy jest w tabeli `wypozyczenia`, nie ma `UNIQUE` → jeden klient, wiele wypożyczeń”). Tabela łącząca to **jeden** związek N:M. |
| **B4** | **Opcjonalność po stronie klucza obcego.** Dla każdego związku 1:1 i 1:N napisz zdanie „Każdy/Każda … **musi / może** mieć …” wynikające z `NULL` / `NOT NULL`. |
| **B5** | **Diagram Martina** (kartka 2). Encje = tabele (bez tabel łączących), w prostokącie kolumny **bez kluczy obcych**, klucz oznaczony PK. Tabela łącząca → **encja asocjacyjna** z jej własnymi kolumnami (też bez kluczy obcych). Linie z licznością na obu końcach (kreska / stopka) i opcjonalnością **po stronie klucza obcego** (z B4). |
| **B6** | **Druga strona — sprawdź danymi.** Dla każdego związku napisz zapytanie z `LEFT JOIN … IS NULL`, które sprawdzi, czy jest „rodzic” bez żadnego „dziecka” (np. samochód, którego nikt nie wypożyczył). Zapisz zapytanie i wynik. Na diagramie dorysuj brakujący znak opcjonalności: **jest** taki wiersz → kółko; **nie ma** → kreska. |
| **B7** | **Dane a reguła.** a) Wybierz jeden związek, w którym w B6 wyszła **kreska**, i napisz, dlaczego to **nie jest dowód**, że w tej firmie tak musi być. b) Zapisz 4 zdania kontrolne z gotowego diagramu: dwa związki, każdy w obie strony. |

---

## Progi ocen

Ocena za **najwyższy próg**, na którym jest zrobione **wszystko** — razem z wymaganiami z niższych progów. Pojedyncza drobna pomyłka nie obniża oceny.

| Ocena | Musi być zrobione |
|---|---|
| **dopuszczająca (2)** | B1, B2 |
| **dostateczna (3)** | to, co na 2 **+** B3, B4 |
| **dobra (4)** | to, co na 3 **+** B5 |
| **bardzo dobra (5)** | to, co na 4 **+** B6, B7 |

Najwyższa ocena z tej pracy to **bardzo dobra** — ocenę celującą zdobywa się osobnym projektem indywidualnym (zgodnie z wymaganiami edukacyjnymi).

---

## Przykład — baza `szkola` (ten sam tok rozumowania)

**B2:** `uczniowie.id_klasy → klasy.id` — `UNIQUE`: nie, `NULL`: nie.

**B3:** klucz obcy jest w tabeli `uczniowie` i nie ma `UNIQUE` → jedna klasa ma wielu uczniów → **1:N**.
`klasy.id_wychowawcy → nauczyciele.id` ma `UNIQUE` → nauczyciel jest wychowawcą najwyżej jednej klasy → **1:1**.
`uczniowie_kola` — dwa klucze obce, razem klucz główny → tabela łącząca → **N:M** uczeń–koło.

**B4:** `id_klasy` jest `NOT NULL` → **każdy uczeń musi należeć do klasy** → na diagramie przy KLASIE kreska: `||`.

**B5:** prostokąt UCZEŃ: `PK id, pesel, imie, nazwisko, data_urodzenia, email, srednia` — bez `id_klasy` (związek pokazuje linia). Tabela `uczniowie_kola` → encja asocjacyjna ZAPIS z atrybutem `data_zapisu`.

**B6:**
```sql
SELECT k.id, k.nazwa
FROM kola k LEFT JOIN uczniowie_kola uk ON uk.id_kola = k.id
WHERE uk.id_kola IS NULL;
```
Wynik: `6, Koło szachowe` → jest koło bez zapisów → przy ZAPISIE od strony KOŁA **kółko**: `o<`.

**B7 a):** zapytanie pokazało, że nie ma klasy bez uczniów (kreska). Ale baza by takiej klasy **nie odrzuciła** — dane pokazują, jak jest dziś, a nie jaka jest reguła. Po wakacjach może powstać nowa klasa, do której jeszcze nikt nie jest zapisany.

Wzór diagramu: `Sciaga - diagramy ER.html`, część 4.
