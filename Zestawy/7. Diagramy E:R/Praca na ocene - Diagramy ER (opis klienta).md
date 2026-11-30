# Praca na ocenę — diagramy ER (Chen i Martin)

Na lekcjach **samodzielnie rysujesz dwa diagramy ER** dla dwóch klientów: jeden w **notacji Chena**, drugi w **notacji Martina** (kurza stopka). Korzystasz ze wszystkiego, co było na zajęciach o diagramach ER, i ze ściągi `Sciaga - diagramy ER.html`.

Numery tematów dostajesz od nauczyciela: **temat A** (rysujesz w notacji Chena) i **temat B** (rysujesz w notacji Martina). Każdy ma inne tematy, ale wszyscy mają **te same wymagania i te same progi ocen**.

---

## Zasady

- Pracujesz **samodzielnie**, ręcznie, na **czystych kartkach A4**: kartka 1 — diagram Chena, kartka 2 — diagram Martina (jak zabraknie miejsca, weź kolejną). Na górze każdej kartki: **imię i nazwisko, numer tematu, data**. Ołówek i gumka są jak najbardziej w porządku.
- Możesz korzystać ze ściągi `Sciaga - diagramy ER.html`, karty pracy z diagramów ER i swoich notatek.
- Masz **rozumieć każdy symbol, który narysujesz**. Nie przerysowuj od kolegi ani z czatu.
- Nie wiesz, jak ruszyć dalej? Pytaj nauczyciela — nie dostaniesz gotowej odpowiedzi, ale dostaniesz wskazówkę.
- **Telefon schowany.** Kto w trakcie pracy siedzi w telefonie, kończy pracę i oddaje kartki w takim stanie, w jakim są.
- Jeśli przez całą lekcję nie pracujesz, nauczyciel może zakończyć Twoją pracę — wtedy ocenia to, co jest na kartkach.
- Praca powstaje **tylko na lekcjach**: na koniec każdej lekcji oddajesz kartki, na następnej dostajesz je z powrotem.
- Ocena jest **cząstkowa**, wystawiana według progów podanych niżej.

---

## Zadanie

Przeczytaj opisy swoich tematów (na końcu tej karty) — to słowa klientów. Narysuj diagram, z którego da się odczytać **wszystko**, o czym mówi klient: co jest w jego firmie, jak to się ze sobą łączy, ile czego może być i co jest obowiązkowe.

### Część C — diagram Chena *(temat A)*

| Nr | Co zrobić |
|---|---|
| **C1** | Wszystkie **encje** z opisu — prostokąty, nazwy w liczbie pojedynczej (np. KLIENT, nie KLIENCI). |
| **C2** | Przy każdej encji **klucz** (podkreślony) i **co najmniej 3 inne atrybuty** z opisu — elipsy. |
| **C3** | Wszystkie **związki** z opisu — romby z czasownikiem, połączone liniami z encjami. Bez kluczy obcych i bez tabel łączących. |
| **C4** | **Liczność** przy każdym związku: 1 / N / M na obu końcach. |
| **C5** | **Opcjonalność**: podwójna linia wszędzie tam, gdzie „musi”. |
| **C6** | **Atrybuty związku N:M** — elipsy przy rombie. |

### Część M — diagram Martina *(temat B)*

| Nr | Co zrobić |
|---|---|
| **M1** | Wszystkie **encje** z opisu — prostokąty z **pełną listą atrybutów**, klucz oznaczony **PK**. Bez kluczy obcych. |
| **M2** | Wszystkie **związki** — linie z czasownikiem. Związek N:M z atrybutami jako **encja asocjacyjna** (rzeczownik, np. ZAPIS) z tymi atrybutami. |
| **M3** | **Liczność** na obu końcach każdej linii: kreska albo stopka. |
| **M4** | **Opcjonalność** na obu końcach każdej linii: kółko albo kreska. |

### Część Z — zdania kontrolne *(pod diagramem Martina)*

| Nr | Co zrobić |
|---|---|
| **Z1** | Wybierz **3 związki** z diagramu Martina i każdy przeczytaj **w obie strony** pełnym zdaniem: „Każdy/Każda … musi/może … jednego/wielu …” (razem 6 zdań). Co najmniej jeden z wybranych związków ma mieć „może”. |

---

## Progi ocen

Dostajesz ocenę za **najwyższy próg**, na którym jest zrobione **wszystko** — razem z wymaganiami z niższych progów. Wymaganie się liczy, jeśli jest zrobione sensownie i w większości poprawnie; pojedyncza drobna pomyłka nie obniża oceny.

| Ocena | Musi być zrobione |
|---|---|
| **dopuszczająca (2)** | C1, C2, C3 |
| **dostateczna (3)** | to, co na 2 **+** C4, C5, C6 |
| **dobra (4)** | to, co na 3 **+** M1, M2, M3 |
| **bardzo dobra (5)** | to, co na 4 **+** M4, Z1 |

Najwyższa ocena z tej pracy to **bardzo dobra** — ocenę celującą zdobywa się osobnym projektem indywidualnym (zgodnie z wymaganiami edukacyjnymi).

---

## Wzór

Wzorem są rysunki bazy `szkola` na ściądze: **część 3** (Chen) i **część 4** (Martin). Rób tak samo — ale dla swojego klienta. Zanim zaczniesz rysować, przejdź **7 kroków** z części 7 ściągi.

> Słowa-klucze w opisach: **każdy, zawsze, musi, dokładnie** → „musi”; **może, czasem, nie każdy, część, jeszcze nie, najwyżej** → „może”.

---

## Tematy

### Temat 1 — Wypożyczalnia samochodów „AutoRent”

> Prowadzę wypożyczalnię samochodów i mam dość zeszytu z wpisami. O każdym aucie muszę wiedzieć: markę, model, numer rejestracyjny, numer VIN (17 znaków — każdy samochód ma inny), rok produkcji, rodzaj paliwa (benzyna, diesel, hybryda albo elektryczny), aktualny przebieg, czy ma klimatyzację i ile kosztuje doba wynajmu. Nowe auto, którego jeszcze nikt nie wypożyczył, też musi być w bazie.
>
> Klient podaje imię, nazwisko, PESEL, numer prawa jazdy i telefon, a e-mail — tylko jeśli chce. Klienta wpisujemy do bazy dopiero przy jego pierwszym wypożyczeniu. Klienci wracają do nas wiele razy, czasem biorą to samo auto co ostatnio.
>
> Przy każdym wypożyczeniu zapisujemy, kto wziął które auto (zawsze jeden klient i jedno auto), datę wydania, planowaną datę zwrotu, faktyczną datę zwrotu (dopóki auto nie wróci, nie da się jej wpisać) i kwotę do zapłaty.
>
> Do wypożyczenia można dobrać wyposażenie z naszego cennika: fotelik dziecięcy, nawigację, bagażnik rowerowy, łańcuchy śniegowe. Każda pozycja cennika ma nazwę, cenę za dobę i liczbę sztuk, które mamy na stanie. Klient może wziąć kilka sztuk tej samej rzeczy — np. dwa foteliki — więc przy każdym wypożyczeniu trzeba wiedzieć, ile sztuk czego dobrał. Większość wypożyczeń jest bez żadnego wyposażenia, a niektórych pozycji cennika (np. łańcuchów latem) długo nikt nie bierze.
>
> Stali klienci mogą założyć kartę stałego klienta — najwyżej jedną na osobę, większość klientów jej nie ma. Karta ma 10-cyfrowy numer, datę wydania i liczbę zebranych punktów, i zawsze należy do jednej osoby.

### Temat 2 — Klub fitness „PowerGym”

> Otwieramy siłownię i chcemy prowadzić ewidencję klubowiczów. Od każdego zbieramy imię, nazwisko, datę urodzenia, telefon i e-mail (e-mail jest loginem do aplikacji, więc nie może się powtórzyć). Klubowicz dostaje kartę wejściową z 8-cyfrowym numerem — numery się nie powtarzają i często zaczynają się od zera, np. 00412377. Zapisujemy też rodzaj karnetu (open, poranny albo studencki), do kiedy karnet jest ważny i czy klubowicz zgodził się na newsletter.
>
> Bramka zapisuje każde wejście: kto wszedł oraz datę i godzinę wejścia. Godzinę wyjścia wpisujemy dopiero, gdy klubowicz wychodzi. Większość osób bywa u nas kilka razy w tygodniu, ale świeżo zapisany klubowicz może jeszcze nie mieć żadnego wejścia.
>
> Zatrudniamy trenerów — zapisujemy imię, nazwisko, telefon, specjalizację (np. crossfit, joga) i stawkę za godzinę. Prowadzimy zajęcia grupowe: każde zajęcia mają nazwę, dzień tygodnia, godzinę rozpoczęcia, limit miejsc i dokładnie jednego trenera prowadzącego. Trener prowadzi zwykle kilka różnych zajęć, a niektórzy trenerzy robią tylko treningi personalne i nie prowadzą żadnych zajęć grupowych.
>
> Klubowicz może zapisać się na dowolnie wiele zajęć grupowych (albo na żadne), a na każde zajęcia zapisuje się wiele osób — nowe zajęcia mogą nie mieć jeszcze nikogo. Chcemy wiedzieć, kiedy kto się zapisał.
>
> W szatni są szafki wynajmowane na stałe. Szafka ma numer, strefę (męska albo damska) i cenę za miesiąc. Klubowicz może wynająć najwyżej jedną szafkę, a szafkę wynajmuje najwyżej jedna osoba — część szafek stoi wolna, a większość klubowiczów żadnej nie wynajmuje.

### Temat 3 — Schronisko dla zwierząt „Przytulisko”

> Prowadzimy schronisko i chcemy wiedzieć wszystko o naszych podopiecznych. O każdym zwierzęciu zapisujemy: imię nadane w schronisku, gatunek (pies, kot, królik albo inny), płeć, rasę (często nie wiadomo — wtedy zostaje puste), przybliżoną datę urodzenia (też nie zawsze znana), datę przyjęcia do schroniska, aktualną wagę w kilogramach z dokładnością do 0,1 kg, czy jest wykastrowane i dłuższy opis charakteru do ogłoszenia adopcyjnego. Część zwierząt ma czip z 15-cyfrowym numerem — każdy numer jest inny, ale nie wszystkie zwierzęta są zaczipowane.
>
> Zwierzęta mieszkają w boksach. Boks ma numer, nazwę budynku i maksymalną liczbę zwierząt. W jednym boksie mieszka kilka zwierząt, ale każde zwierzę ma w danej chwili dokładnie jeden boks. Zdarza się, że boks stoi pusty.
>
> Pomagają nam wolontariusze — zapisujemy imię, nazwisko, telefon, e-mail i datę dołączenia. Każdy boks ma jednego wolontariusza-opiekuna, a wolontariusz opiekuje się najwyżej jednym boksem — część wolontariuszy pomaga tylko przy spacerach i nie ma swojego boksu.
>
> Regularnie przyjeżdża weterynarz. Przy każdej wizycie zapisujemy, które zwierzę badał (zawsze jedno), datę, opis zabiegu i koszt. Jedno zwierzę ma w swojej historii wiele wizyt, a świeżo przyjęte — jeszcze żadnej.
>
> Kupujemy kilka rodzajów karmy — każda ma nazwę, producenta i cenę za kilogram. Każde zwierzę ma przypisaną co najmniej jedną karmę, zwykle kilka, a ta sama karma trafia do wielu zwierząt. Trzymamy też karmy zapasowe, których akurat nikt nie je. Dla każdego zwierzęcia i każdej karmy, którą je, trzeba zapisać dzienną porcję w gramach.

### Temat 4 — Szkoła jazdy „Zielone Światło”

> Prowadzę ośrodek szkolenia kierowców. O każdym kursancie zapisujemy: imię, nazwisko, PESEL, telefon, e-mail (nie każdy podaje), kategorię prawa jazdy, na którą się szkoli (A, B albo C), datę rozpoczęcia kursu, numer PKK — profilu kandydata na kierowcę (20 cyfr, każdy kursant ma inny) — i czy zdał już wewnętrzny egzamin z teorii.
>
> O instruktorze wiemy: imię, nazwisko, telefon, numer legitymacji instruktora i stawkę za godzinę jazdy. Każdy instruktor ma przydzielony na stałe dokładnie jeden samochód szkoleniowy i tylko on nim jeździ. W ośrodku stoi też samochód zapasowy, którego nikt nie ma przydzielonego. O samochodzie zapisujemy numer rejestracyjny, markę, model, rok produkcji i rodzaj skrzyni biegów (manualna albo automatyczna).
>
> Najważniejsze są jazdy. Kursant jeździ wiele razy, często z różnymi instruktorami — i wiele razy z tym samym. Każda jazda to jeden kursant i jeden instruktor. Przy każdej jeździe zapisujemy datę, godzinę rozpoczęcia, liczbę godzin i uwagi instruktora (nie zawsze je wpisuje). Nowy kursant zaczyna od teorii i może nie mieć jeszcze żadnej jazdy; nowy instruktor też może jeszcze nikogo nie wozić.
>
> Zajęcia teoretyczne są podzielone na tematy, np. „Pierwsza pomoc” albo „Znaki ostrzegawcze”. Temat ma numer, tytuł i czas trwania w godzinach. Kursant w trakcie kursu chodzi po kolei na wiele tematów (nowy nie był jeszcze na żadnym), a na jeden temat przychodzi wielu kursantów (nowo dodany temat może nie mieć jeszcze nikogo). Zapisujemy, kiedy kursant był na danym temacie.

### Temat 5 — Przychodnia „Zdrowie+”

> W naszej przychodni przyjmuje kilku lekarzy. O lekarzu zapisujemy: imię, nazwisko, numer prawa wykonywania zawodu (7 cyfr, każdy lekarz ma inny), specjalizację (internista, pediatra, kardiolog albo dermatolog) i telefon. Każdy lekarz ma dokładnie jeden swój stały gabinet i nie dzieli go z nikim. Gabinet ma numer, piętro i 3-cyfrowy telefon wewnętrzny. Jeden gabinet stoi wolny i czeka na nowego lekarza.
>
> Pacjent podaje imię, nazwisko, PESEL, datę urodzenia, telefon i — jeśli chce — e-mail. Pacjent może być zapisany w kartotece, zanim umówi pierwszą wizytę.
>
> Pacjenci umawiają się na wizyty — wiele razy i do różnych lekarzy. Każda wizyta to jeden pacjent i jeden lekarz (nowo zatrudniony lekarz może nie mieć jeszcze żadnej wizyty). Przy wizycie zapisujemy datę i godzinę, status (zaplanowana, odbyta albo odwołana), czy wizyta jest prywatna, czy na NFZ, oraz opłatę (wizyta na NFZ kosztuje pacjenta 0 zł). Lekarz wpisuje też rozpoznanie — ale dopiero po badaniu, więc przy zaplanowanych wizytach go nie ma.
>
> Mamy bazę leków: nazwa, dawka (np. „500 mg”), cena za opakowanie i czy lek jest na receptę. Na jednej wizycie lekarz może przepisać kilka leków albo żadnego, a ten sam lek jest przepisywany na wielu wizytach (niektórych leków z bazy jeszcze nikt nie przepisał). Dla każdego przepisanego leku zapisujemy dawkowanie (np. „2 razy dziennie”) i liczbę opakowań.

### Temat 6 — Hotel „Pod Lipami”

> Mamy hotel z 40 pokojami. Pokój ma numer, piętro, typ (jednoosobowy, dwuosobowy albo apartament), cenę za noc i informację, czy ma balkon.
>
> Gość podaje imię, nazwisko, numer dowodu osobistego albo paszportu (litery i cyfry — każdy dokument ma inny numer), kraj (dwuliterowy kod, np. PL, DE), telefon i — opcjonalnie — e-mail. Gościa zapisujemy w bazie dopiero razem z jego pierwszą rezerwacją.
>
> Goście robią rezerwacje, a stali goście wracają co roku, często do tego samego pokoju. Rezerwacja to zawsze jeden gość i jeden pokój. Zapisujemy datę przyjazdu, datę wyjazdu, liczbę osób i uwagi gościa (np. „łóżeczko dla dziecka”) — o ile jakieś ma. Pokój, który właśnie wyremontowaliśmy, może nie mieć jeszcze żadnej rezerwacji.
>
> Do rezerwacji można dokupić usługi z cennika: śniadanie, parking, SPA, późne wymeldowanie. Usługa ma nazwę, cenę i sposób naliczania (za dobę albo jednorazowo). Do jednej rezerwacji można dokupić kilka usług albo żadnej, a każda usługa jest dokupowana do wielu rezerwacji (nowa usługa — jeszcze do żadnej). Zapisujemy, ile razy daną usługę dokupiono (np. 4 śniadania).
>
> Po wyjeździe gość może wystawić opinię o pobycie — najwyżej jedną do danej rezerwacji; większość gości opinii nie wystawia. Opinia zawsze dotyczy jednej rezerwacji. Ma ocenę od 1 do 10, komentarz (czasem długi, czasem żaden) i datę wystawienia.

### Temat 7 — Sklep internetowy „BitByte” z częściami komputerowymi

> Sprzedajemy przez internet części komputerowe. Każdy produkt ma nazwę, producenta, kod kreskowy EAN (13 cyfr, może zaczynać się od zera; każdy produkt ma inny), cenę, liczbę sztuk w magazynie, okres gwarancji w miesiącach i długi opis techniczny. Produkt należy do dokładnie jednej kategorii (karty graficzne, procesory, pamięci RAM, dyski…). Kategoria ma nazwę, krótki opis i informację, czy jest widoczna w menu sklepu — i obejmuje wiele produktów; nowa kategoria może być jeszcze pusta.
>
> Klient zakłada konto: imię, nazwisko, e-mail (służy do logowania, więc nie może się powtórzyć), telefon, adres i kod pocztowy. Zapisujemy też, czy kupuje jako firma — wtedy podaje NIP (10 cyfr). Osoby prywatne NIP-u nie mają.
>
> Klienci składają zamówienia — wielu kupuje u nas regularnie, ale część założyła konto i jeszcze nic nie kupiła. Każde zamówienie składa jeden klient. Zamówienie ma datę i godzinę złożenia, status (nowe, opłacone, wysłane, dostarczone albo anulowane) i sposób płatności (BLIK, przelew albo za pobraniem). W zamówieniu jest co najmniej jeden produkt, zwykle kilka, a ten sam produkt trafia do wielu zamówień (niektórych produktów jeszcze nikt nie kupił). Dla każdego produktu w zamówieniu zapisujemy liczbę sztuk i cenę z chwili zakupu — ceny w sklepie się zmieniają, a zamówienie musi pamiętać tę, po której klient kupił.
>
> Każde zamówienie wysyłamy jedną paczką, a paczka zawiera dokładnie jedno zamówienie. Paczkę zakładamy dopiero, gdy zamówienie jest pakowane — nowe i anulowane zamówienia paczki nie mają. Paczka ma numer przesyłki nadany przez kuriera, firmę kurierską (InPost, DPD albo DHL), datę nadania i datę doręczenia — obie daty uzupełniamy dopiero wtedy, gdy to nastąpi.

### Temat 8 — Serwis komputerowy i GSM „FixIT”

> Naprawiamy laptopy, komputery, telefony, tablety i konsole. Klient zostawia nam imię, nazwisko, telefon i — jeśli chce — e-mail. Klienta zapisujemy dopiero wtedy, gdy przynosi pierwsze urządzenie.
>
> O każdym urządzeniu zapisujemy: rodzaj (laptop, komputer, telefon, tablet albo konsola), markę, model i numer seryjny (litery i cyfry — każde urządzenie ma inny). Telefony i część tabletów mają też 15-cyfrowy numer IMEI — każdy jest inny, ale laptopy, komputery i konsole go nie mają. Każde urządzenie należy do dokładnie jednego klienta, a klient często przynosi kilka swoich urządzeń. Urządzenie trafia do bazy tylko razem ze zleceniem naprawy.
>
> Przy każdym przyjęciu do naprawy zakładamy zlecenie (zawsze dla jednego urządzenia): data przyjęcia, opis usterki (czasem bardzo długi), status (przyjęte, w naprawie, gotowe albo odebrane), czy naprawa jest na gwarancji, koszt naprawy i data odbioru. Koszt ustalamy dopiero po diagnozie, a datę odbioru wpisujemy, gdy klient zabierze sprzęt. To samo urządzenie trafia do nas czasem kilka razy.
>
> Zatrudniamy serwisantów — zapisujemy imię, nazwisko, telefon, datę zatrudnienia i stawkę za godzinę pracy. Przy jednym zleceniu może pracować kilku serwisantów (świeżo przyjęte zlecenie — jeszcze nikt), a każdy serwisant pracuje przy wielu zleceniach (nowy serwisant — jeszcze przy żadnym). Dla każdego serwisanta przy danym zleceniu zapisujemy, ile godzin przepracował (np. 1,5 h).
>
> Każdy serwisant ma dokładnie jedno swoje stałe stanowisko i nikt inny przy nim nie pracuje. Stanowisko ma numer, strefę (komputery, telefony albo konsole) i informację, czy ma stację lutowniczą. Jedno stanowisko jest zapasowe — nikt przy nim na stałe nie siedzi.

### Temat 9 — Biblioteka miejska „Zakładka”

> Prowadzimy miejską bibliotekę. Czytelnik przy zapisie podaje imię, nazwisko, PESEL, telefon i — jeśli chce — e-mail. Każdy czytelnik od razu dostaje dokładnie jedną kartę biblioteczną, a karta zawsze należy do jednego czytelnika. Karta ma numer (np. ZK104233 — każda ma inny), datę wydania i datę ważności.
>
> W katalogu mamy książki: tytuł, numer ISBN (13 cyfr — każda książka ma inny), rok wydania, gatunek (np. kryminał, fantastyka) i liczbę egzemplarzy na półce. Każda książka ma co najmniej jednego autora, czasem kilku (np. dwóch współautorów albo autora i tłumacza). Autora (imię, nazwisko, kraj pochodzenia) wpisujemy do bazy tylko razem z jego książką, a jeden autor napisał często wiele naszych książek. Przy każdej parze autor–książka zapisujemy rolę: autor, współautor, przedmowa albo tłumacz.
>
> Czytelnicy wypożyczają książki. Każde wypożyczenie to jeden czytelnik i jedna książka. Zapisujemy datę wypożyczenia, termin zwrotu, faktyczną datę zwrotu (dopóki książka nie wróci, nie da się jej wpisać) i naliczoną karę za spóźnienie. Czytelnik wypożycza wiele razy, ale świeżo zapisany może jeszcze nic nie mieć; są też książki, których nikt jeszcze nie wypożyczył.

### Temat 10 — Szkoła językowa „Lingwista”

> Prowadzimy szkołę językową. Lektor ma imię, nazwisko, telefon, język, którego uczy, i stawkę za godzinę. Zajęcia odbywają się w grupach: grupa ma nazwę (np. „ANG-B1 wtorek”), język, poziom (A1, A2, B1, B2, C1 albo C2), dzień tygodnia, godzinę i cenę za miesiąc. Każdą grupę prowadzi dokładnie jeden lektor; lektor zwykle prowadzi kilka grup, a nowo zatrudniony — jeszcze żadnej.
>
> Mamy kilka sal: numer, piętro, liczba miejsc i informacja, czy jest tablica interaktywna. Grupa stacjonarna ma swoją stałą salę i nie dzieli jej z żadną inną grupą. Grupy online nie mają sali wcale, a jedna sala stoi wolna.
>
> Kursant podaje imię, nazwisko, datę urodzenia, telefon i — jeśli chce — e-mail. Do bazy wpisujemy go dopiero wtedy, gdy zapisze się do pierwszej grupy; może chodzić do kilku grup naraz (np. na angielski i hiszpański). W grupie uczy się wielu kursantów, ale nowo otwarta grupa może nie mieć jeszcze nikogo. Przy każdym zapisie kursanta do grupy zapisujemy datę zapisu i wynik testu poziomującego (jeśli kursant go pisał).
>
> Kursanci płacą co miesiąc. Każda płatność dotyczy jednego kursanta: data, kwota, sposób (przelew, BLIK albo gotówka) i miesiąc, za który płaci (np. 2026-10). Kursant ma w historii wiele płatności — nowy jeszcze żadnej.
