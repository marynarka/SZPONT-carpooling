# Konstytucja projektu – SZPONT Carpooling

Wersja: 1.0.0
Status: Szkic – do zatwierdzenia (`PT2026SZRS-8`)
Data aktualizacji: 2026-12-13
Projekt: 2026PT Szpont - ridesharing | Jira: PT2026SZRS
Repozytorium główne: https://github.com/marynarka/SZPONT-carpooling
Przedmiot: Projekt zespołowy 1, semestr 5, rok akademicki 2026/27

Dokument stanowi nadrzędną konstytucję inżynierską dla zespołu oraz wszystkich agentów AI pracujących w podejściu Spec-Driven Development z wykorzystaniem narzędzia **GitHub SpecKit**. Określa nienaruszalne zasady zakresu, architektury, kontraktu API, modelu danych, bezpieczeństwa, prywatności, testowalności oraz procesu wytwórczego. Żadna specyfikacja funkcji, plan techniczny, lista zadań ani Pull Request nie mogą naruszać zapisanych tu reguł bez formalnej aktualizacji konstytucji lub zatwierdzonej decyzji architektonicznej ADR w formacie MADR.

---

## 1. Hierarchia źródeł prawdy

W przypadku wykrycia sprzeczności pomiędzy dokumentami lub kodem obowiązuje następująca kolejność nadrzędności:

1. Konstytucja projektu w pliku `.specify/memory/constitution.md` – zasady nadrzędne i niezmienniki systemowe.
2. Zatwierdzone specyfikacje wymagań w repozytorium GitHub (`specs/E<n>-<epik>/F-<nn>-<nazwa>.md`, `specs/wymagania-niefunkcjonalne.md`, `specs/slownik.md`) – główne źródło prawdy (*Source of Truth*) o zachowaniu systemu i kryteriach akceptacji.
3. Zatwierdzone decyzje architektoniczne w `docs/adr/` (format MADR wg `ADR-0000`) oraz maszynowy kontrakt API `contracts/openapi.yaml` – wiążąca umowa struktur żądań, odpowiedzi i błędów między klientem a backendem (nadrzędna wobec opisów API w planach i Confluence).
4. Plany techniczne (`specs/E<n>-<epik>/F-<nn>-<nazwa>.plan.md`) oraz listy zadań (`F-<nn>-<nazwa>.tasks.md`).
5. Dokumentacja produktowo-biznesowa i przeglądowa w Confluence (`DIP`, analizy rynkowe i biznesowe, architektura, model danych) – źródło kontekstu biznesowego i warstwa prezentacyjna.
6. Kod źródłowy i testy w repozytorium (`src/`) – kod zawsze dopasowuje się do specyfikacji i kontraktu, nigdy odwrotnie.

Dla artefaktów SDD wyłącznym źródłem prawdy jest repozytorium GitHub; Confluence publikuje streszczenia i linki dwukierunkowe zamiast duplikowania pełnych treści specyfikacji.

---

## 2. Cel systemu, zakres MVP i elementy poza zakresem

### 2.1 Cel biznesowy i dydaktyczny

SZPONT Carpooling jest niezarobkową platformą codziennego carpoolingu miejskiego i aglomeracyjnego działającą w trójstronnym modelu **B2G2C** (kierowcy, pasażerowie, Urząd Miasta / pracodawcy) dla obszaru pilotażowego **Białegostoku oraz gmin ościennych** (Wasilków, Choroszcz, Supraśl, Juchnowiec, Kleosin, Grabówka). Łączy kierowców jadących stałymi trasami z pasażerami podróżującymi w tym samym kierunku, zapewniając bezgotówkowy podział kosztów paliwa w wirtualnej walucie oraz program korzyści miejskich. Celem dydaktycznym jest zespołowa realizacja projektu w metodyce Scrum z rygorystycznym stosowaniem Spec-Driven Development (GitHub SpecKit) oraz programowania wspomaganego agentami AI.

### 2.2 Zakres MVP i etapowość Fazy 1

* **Rdzeń MVP (`Must` wg FR/BR):** 17 funkcji (68 ze 131 wymagań FR): konto i profil (`F-01`, `F-03`), pojazdy (`F-04`), publikacja przejazdu z trasą i wyliczeniem sugerowanej ceny (`F-10`, `F-11`, `F-12`, `F-16`, `F-40`), wyszukiwanie promieniowe `1 km` z listą i szczegółami (`F-20`, `F-21`, `F-22`), rezerwacja z akceptacją lub anulowaniem (`F-30`, `F-31`, `F-32`, `F-33`) oraz wzajemna ocena i reputacja (`F-50`, `F-51`).
* **Faza 1 akademicka – moduł rozliczeń (`Should`) i benefity miejskie (`Should`/`Could`):** moduł wirtualnego portfela i rozliczeń (`F-41`–`F-43`) jest obowiązkowym elementem Fazy 1 akademickiej (spójnie z `FN-02` i `PT2026SZRS-8`), realizowanym etapowo jako kolejny kamień milowy o priorytecie `Should`, przed lub równolegle z warstwą punktów i nagród miejskich (`F-44` `Should`, `F-45`–`F-46` `Could`).
* **Kontrakt przejściowy dla `F-31`:** do czasu pełnego wdrożenia modułu `Wallet` operacja akceptacji rezerwacji (`F-31`) korzysta z abstrakcyjnego portu domenowego. Od momentu aktywacji `Wallet` wszystkie operacje na saldzie i blokadach przy `Confirmed`, `Cancelled`, `Rejected`, `Expired` i `Completed` wykonują się atomowo w jednej transakcji ACID zgodnie z `NF-10.3`.

### 2.3 Lista rzeczy poza zakresem bieżącego projektu (semestr 5 / MVP i pilotaż) i zakazanych dla agentów AI

Agent AI oraz członkowie zespołu nie mogą projektować ani implementować następujących rozwiązań:

* Przejazdów międzymiastowych ani tras wykraczających poza skonfigurowany wielokąt aglomeracji miejskiej (`NF-07.1`).
* Modelu przewozu zarobkowego na zlecenie typu taxi, Uber lub Bolt.
* Rzeczywistych płatności kartowych, BLIK, przelewów bankowych oraz integracji z bramkami płatniczymi typu Stripe lub Przelewy24 – wymaganie `F-47` ma status `Won't` w projekcie semestralnym (przewidziane dopiero dla przyszłej komercjalizacji poza zakresem tego projektu).
* Wypłat środków z wirtualnego portfela na rachunek bankowy – zamknięty obieg portfela zwalnia prototyp i pilotaż z regulacji PSD2/KNF (`EW-02.4`).
* Wersji desktopowej lub webowej aplikacji przeznaczonej dla pasażerów i kierowców (`NF-01.2`).
* Ciągłego śledzenia lokalizacji GPS w tle ani przekazywania pozycji pojazdu na żywo w linku udostępniania przejazdu `F-54` (`NF-06.3`, `NF-11.1`).
* Realnej integracji z zewnętrznymi systemami IT Urzędu Miasta – warstwa miejska oraz katalog nagród działają w sposób symulowany wewnątrz systemu SZPONT.
* Reklam displayowych, opłat abonamentowych dla kierowców (`MB-02.4`) oraz przywileju korzystania z buspasów w katalogu nagród miejskich (ograniczenie prawne art. 148a PoRD, `EP-01.3`).
* Architektury mikroserwisowej zamiast modularnego monolitu.

---

## 3. Zasady architektoniczne

### K-01: Mobile-First oraz dedykowany panel webowy

* **Status:** Obowiązkowa.
* **Reguła:** Jedynym kanałem dostępu dla pasażerów i kierowców są natywne aplikacje mobilne dla systemów iOS (2 najnowsze wydania) i Android (od wersji 10 wzwyż) budowane ze wspólnej bazy klienckiej React Native z Expo i TypeScriptem. Panel webowy służy wyłącznie rolom `Admin` oraz `CityRepresentative` do obsługi użytkowników, moderacji, konfiguracji parametrów, katalogu nagród i statystyk zbiorczych. Widoki administracyjne są ukrywane po stronie UI, ale uprawnienia zawsze egzekwuje backend.
* **Uzasadnienie:** Użytkownicy korzystają z przejazdów w drodze, a administracja i miasto pracują na komputerach. Wspólna baza kodu zmniejsza nakład pracy 6-osobowego zespołu.

### K-02: Zasada Thin Client i pełna decyzyjność serwera

* **Status:** Obowiązkowa.
* **Reguła:** Aplikacja mobilna i panel webowy pełnią wyłącznie funkcję warstwy prezentacji i zbierania danych wejściowych. Cała logika biznesowa, wyliczanie cen, walidacja granic miasta, kontrola puli miejsc, weryfikacja uprawnień oraz wycinanie danych wrażliwych wykonują się wyłącznie po stronie backendu `.NET 9.0 (ASP.NET Core 9)`.
* **Uzasadnienie:** Uniemożliwia obejście reguł biznesowych i ograniczeń prywatności przez zmodyfikowanego klienta oraz eliminuje duplikację logiki.

### K-03: Modularny monolit z twardymi granicami domen

* **Status:** Obowiązkowa.
* **Reguła:** Backend jest pojedynczym projektem `.NET 9.0 (ASP.NET Core 9)` podzielonym na 11 modułów domenowych: `Identity`, `Profiles`, `Rides`, `Search`, `Bookings`, `Messaging`, `Wallet`, `Rewards`, `Ratings`, `Moderation` oraz `Admin`. Zapisy do tabel bazy danych wykonuje wyłącznie moduł właścicielski; komunikacja między modułami odbywa się przez publiczne interfejsy serwisów lub wewnętrzne zdarzenia domenowe.
* **Wyjątki odczytowe i współdzielenie encji:** dla zachowania wymogów wydajnościowych (`NF-03.1`) dopuszcza się kontrolowane odczyty/projekcje przekrojowe dla `Search` (pojedyncze zapytanie przestrzenne PostGIS na `rides` z filtrowaniem `user_blocks`) oraz dla zagregowanych statystyk miasta w `Rewards` (na `rides` i `bookings`) poprzez zdefiniowane kontrakty odczytowe. Moduły `Identity` i `Profiles` mogą współdzielić tabelę `users` przy wyraźnym rozdziale odpowiedzialności za pola w kodzie.
* **Uzasadnienie:** Zapewnia prostotę wdrożenia i niską liczbę konfliktów w 6-osobowym zespole bez rezygnacji z wydajności zapytań przestrzennych.

### K-04: Czysty podział warstw i izolacja dostawców zewnętrznych

* **Status:** Obowiązkowa.
* **Reguła:** Każdy moduł zachowuje rozdział na `Controllers`, `Services`, warstwę DTO z walidacją oraz `Repositories` oparte o Entity Framework Core. Kontrolery nie zawierają logiki biznesowej ani nie zwracają bezpośrednio encji bazodanowych. Wszyscy zewnętrzni dostawcy usług — wyznaczanie tras i geokodowanie, magazyn plików, weryfikacja Google, powiadomienia push (`F-34`), wysyłka e-mail (`F-01`, `F-05`) oraz bramka SMS (`F-05`) — są ukryci za interfejsami domenowymi.
* **Uzasadnienie:** Gwarantuje pełną testowalność reguł biznesowych w izolowanych testach jednostkowych oraz podmianę usług zewnętrznych na atrapy lokalnie i w CI.

### K-05: Komunikacja zdarzeniowa i atomowość transakcyjna portfela

* **Status:** Obowiązkowa.
* **Reguła:** Efekty uboczne niewymagające tej samej transakcji bazodanowej (dopasowanie alertów po `RidePublished`, otwarcie czatu po `BookingConfirmed`, wysyłka powiadomień push, naliczenie punktów po ocenie `RatingSubmitted`) realizowane są przez wewnętrzne zdarzenia domenowe. Operacje zmieniające stan portfela stanowią obowiązkowy wyjątek transakcyjny: do czasu pełnego wdrożenia modułu `Wallet` operacja akceptacji rezerwacji `F-31` korzysta z abstrakcyjnego portu domenowego, natomiast od momentu aktywacji `Wallet` wszystkie operacje na saldzie i blokadach — blokada przy `Confirmed`, zwolnienie blokady przy `Cancelled`, `Rejected` i `Expired` oraz rozliczenie przy `Completed` — muszą wykonywać się atomowo w jednej transakcji ACID z operacją biznesową (bezpośrednie wywołanie serwisu lub zdarzenie wewnątrztransakcyjne przed `COMMIT` z pełnym `ROLLBACK` w razie błędu, zgodnie z `NF-10.3`).
* **Uzasadnienie:** Zapobiega niespójności między statusem rezerwacji/przejazdu a saldem portfela i umożliwia etapowe dostarczenie `F-31` przed pełnym uruchomieniem `Wallet`.

### K-06: Komunikacja na żywo i zapisy przez REST

* **Status:** Obowiązkowa.
* **Reguła:** Zmiany statusów rezerwacji i przejazdów oraz nowe wiadomości czatu są rozsyłane do aktywnych klientów przez hub SignalR `/hubs/realtime` z opóźnieniem `p95 ≤ 1 s`. Połączenie huba wymaga tokena JWT (`access_token`) i izoluje zdarzenia wyłącznie do uczestników danego przejazdu lub rezerwacji. Wszystkie operacje zapisu, w tym wysyłanie wiadomości czatu (`POST /bookings/{id}/messages`), przechodzą wyłącznie przez REST API.
* **Uzasadnienie:** Utrzymuje jedną spójną ścieżkę walidacji, autoryzacji i zapisu danych przy jednoczesnym odświeżaniu widoku na żywo.

---

## 4. Stos technologiczny i status decyzji ADR

Wszystkie istotne decyzje architektoniczne i wybory zewnętrznych dostawców są dokumentowane w katalogu `docs/adr/` w zatwierdzonym formacie **MADR** (`ADR-0000`, plik `docs/adr/0000-use-madr.md`). Dodanie nowej kluczowej technologii, frameworka lub dostawcy spoza poniższej tabeli wymaga akceptacji zespołu i zapisu ADR (standardowe pakiety pomocnicze ekosystemu, np. sterowniki czy narzędzia testowe, nie wymagają osobnego ADR).

| Warstwa | Technologia bazowa | Status i powiązane ADR | Ograniczenia |
| --- | --- | --- | --- |
| Format ADR | MADR (`docs/adr/_template.md`) | Zatwierdzony – `ADR-0000` | Każde odstępstwo i decyzja przekrojowa w `docs/adr/` |
| Backend | .NET 9.0 (ASP.NET Core 9), C#, EF Core, Npgsql, NetTopologySuite, SignalR, Swagger UI (dev) | Zatwierdzony w konstytucji / `PT2026SZRS-8` – do spisania jako `ADR-0001` | Zakaz logiki biznesowej w kontrolerach i bazie danych |
| Baza danych | PostgreSQL z rozszerzeniem PostGIS | Zatwierdzony w konstytucji – do spisania jako `ADR-0001` | Indeksy przestrzenne GiST, migracje wyłącznie przez EF Core |
| Aplikacja mobilna | React Native, Expo, TypeScript, `expo-secure-store` | Zatwierdzony w konstytucji / `PT2026SZRS-8` – do spisania jako `ADR-0001` | Wsparcie iOS (2 najnowsze wydania) oraz Android od wersji 10 |
| Panel webowy | Expo Web ze wspólnego projektu klienckiego | Planowana decyzja – `ADR-0003` | Osobna aplikacja React wyłącznie po zmianie `ADR-0003` |
| Serwis map i tras | OpenRouteService (lub własna instancja OSRM/OSM) za `IRoutingProvider`, Google jako zapas | Planowana decyzja – `ADR-0002` | Klucz API wyłącznie po stronie backendu, cache geokodowania TTL 24 h |
| Zdarzenia w backendzie | MediatR lub własny lekki dispatcher zdarzeń | Planowana decyzja – `ADR-0004` | Wyłącznie komunikacja wewnątrzprocesowa |
| Magazyn plików | Dysk lokalny serwera z migracją do magazynu obiektów (np. MinIO) | Planowana decyzja – `ADR-0005` | Obsługa wyłącznie za interfejsem `IFileStorage` |
| Klient API | Generowany z `contracts/openapi.yaml` (`openapi-typescript` + `openapi-fetch`) | Planowana decyzja – `ADR-0006` | Zakaz ręcznego duplikowania typów API na froncie |
| Testy automatyczne | Backend: xUnit + testy integracyjne API (PostgreSQL/PostGIS); Klient: Jest + React Native Testing Library | Standard bazowy (`plan-techniczny.md`) | Atrapowanie usług zewnętrznych lokalnie i w CI |
| Hosting demo i CI | Docker Compose lokalnie, GitHub Actions dla CI, hosting demo do ustalenia | Planowana decyzja – `ADR-0007` | Na koniec semestru eksport repozytorium z pełną historią do uczelnianego Bitbucketa |

---

## 5. Kontrakt API i standardy reprezentacji danych

1. Bazowa ścieżka REST API to `/api/v1` (dokumentacja Swagger UI pod `/swagger` w środowisku dev). Zmiany łamiące kompatybilność wymagają nowej wersji ścieżki oraz zgody frontendu i backendu w review.
2. Format danych to JSON (UTF-8) z polami `camelCase`. Zasoby stosują rzeczowniki w liczbie mnogiej, akcje zmieniające stan wykorzystują jawne podzasoby czasownikowe (np. `POST /bookings/{id}/confirm`), uwierzytelnianie używa nagłówka `Authorization: Bearer <token>`, a `201 Created` zwraca nagłówek `Location`.
3. Nazwy tabel i kolumn w PostgreSQL stosują `snake_case`, a wartości wyliczeniowe enum zapisujemy jako czytelny tekst. Każda tabela domenowa zawiera kolumny systemowe `id` (UUID), `created_at` i `updated_at` (UTC). Migracje powstają wyłącznie przez EF Core Migrations w tym samym PR wraz z aktualizacją dokumentu „Model danych”.
4. Wszystkie identyfikatory encji to UUID przekazywane w API jako ciągi znaków.
5. Kwoty finansowe przechowujemy i przesyłamy wyłącznie jako liczby całkowite w groszach w strukturze `amountMinor` i `currency: "PLN"` (1 jednostka wirtualnej waluty = 1 PLN; formatowanie na złote wyłącznie w UI). Użycie typów zmiennoprzecinkowych do pieniędzy jest bezwzględnie zabronione.
6. Wszystkie daty i znaczniki czasu w bazie, API i zadaniach w tle są przechowywane wyłącznie w UTC (ISO 8601). Konwersja do strefy `Europe/Warsaw` (format 24 h) zachodzi wyłącznie w kliencie.
7. Punkty geograficzne korzystają z WGS 84 w formacie obiektu `{ "lat", "lng" }`. Geometria trasy jest wyznaczana jednorazowo przy publikacji, zapisywana jako `geography(LineString)` z indeksem GiST i zwracana jako zakodowana polilinia wraz z `distanceM` i `durationS`.
8. Paginacja list przyjmuje `page` i `pageSize` (domyślnie 20, maks. 50) i zwraca strukturę `{ "items", "page", "pageSize", "totalCount" }`; sortowanie używa parametru `sort` ze znakiem `-` dla kolejności malejącej.
9. Błędy API zwracane są wyłącznie w formacie **Problem Details (RFC 9457)** z angielskim polem maszynowym `code` i polskimi komunikatami `title`/`detail`, bez ujawniania śladów stosu i szczegółów infrastruktury (`NF-04.5`). Kody błędów: `400` z mapą `errors` (walidacja), `401` (brak/nieważny token), `403` (brak uprawnień), `404` (brak lub ukryty zasób), `409` (reguły biznesowe/statusy), `429` (limity). Kod `HTTP 422` nie jest stosowany.
10. Plik `contracts/openapi.yaml` musi być aktualizowany w tym samym PR co zmiana implementacji endpointu wraz z regeneracją typowanego klienta TypeScript.

---

## 6. Niezmienniki domenowe, transakcyjność i integralność danych

1. **Zerowa tolerancja dla nadrezerwacji i atomowy cykl rozliczeń:** liczba potwierdzonych rezerwacji nigdy nie przekracza liczby miejsc w przejeździe, a przejazd ma jedną wspólną pulę miejsc na całą trasę (`NF-10.1`). Utworzenie rezerwacji (`Pending`) weryfikuje saldo bez blokowania środków; akceptacja (`Confirmed`) atomowo zmniejsza `seats_available` i blokuje środki z optymistyczną kontrolą współbieżności `row_version` (odmowa `409 INSUFFICIENT_FUNDS` przy braku salda; do wdrożenia `Wallet` wywołanie przez abstrakcyjny port domenowy). Przejścia `Cancelled`, `Rejected` i `Expired` natychmiast zwalniają blokadę, a `Completed` atomowo pobiera zablokowaną kwotę, uznaje portfel kierowcy i dopisuje wpisy historii z pełnym `ROLLBACK` w razie błędu (`NF-10.3`).
2. **System dwuwalutowy, brak ujemnych sald i dziennik append-only:** wirtualna waluta w portfelu (PLN w groszach, zamknięty obieg bez wypłat na rachunek bankowy) oraz punkty miejskie (`km × liczba pasażerów`) są ściśle rozdzielone (`EW-01.1`, `EW-02.4`). Salda dostępne, zablokowane i punktowe nigdy nie spadają poniżej zera (`blocked_minor ≤ balance_minor`), a każda zmiana w `wallets` dopisuje w tej samej transakcji niezmienny rekord w `wallet_transactions`.
3. **Wycena niezarobkowa, proporcjonalność i zamrażanie ceny:** cena sugerowana wynosi `dystans [km] × stawka_za_km / (miejsca + 1)` z zaokrągleniem do 50 gr (rekomendowana domyślna stawka `0,70 zł/km`, konfigurowalna przez administratora); kierowca może ustawić cenę wyłącznie w przedziale `0` do `cena sugerowana + 20%` (`BR-14`, `BR-15`). Przy dopasowaniu „po drodze” (`F-24`) opłata jest proporcjonalna do przejechanego odcinka pasażera (`FR-40.2`). Cena rezerwacji zostaje zamrożona w chwili jej utworzenia, a aplikacja musi jawnie informować, że przejazd jest dzieleniem kosztów, a nie usługą przewozową (`FR-40.5`).
4. **Przekrojowe niezmienniki cyklu życia i granic domenowych:**
   * Przejścia statusów przejazdów i rezerwacji podlegają sztywnej maszynie stanów (`BR-22`); użytkownik nie rezerwuje we własnym przejeździe i ma maks. jedną aktywną rezerwację na przejazd (`BR-27`, 1–2 miejsca w rezerwacji `BR-26`), nie może usunąć pojazdu z nadchodzącymi przejazdami (`BR-12`) ani konta podczas przejazdu `InProgress` (`BR-09`), a wyniki wyszukiwania pomijają zablokowanych użytkowników (`BR-40`).
   * Kluczowe okna czasowe i operacyjne: publikacja ≥ 30 min przed odjazdem (`BR-13`), edycja przejazdu z potwierdzonymi rezerwacjami ograniczona wyłącznie do godziny (`± 30 min`) i liczby miejsc nie mniejszej niż zarezerwowane (`BR-19`), start od 15 min przed odjazdem i automatyczne zamknięcie po 12 h (`BR-20`), maks. 3 przystanki pośrednie (`BR-17`), seria cykliczna do 3 mies. generowana na 14 dni naprzód (`BR-18`), wygasanie `Pending` 1 h przed odjazdem (`BR-29`), rejestracja późnych anulowań `< 2 h` (`BR-30`) i wymagany powód anulowania przez kierowcę (`BR-31`), czat aktywny od `Confirmed` do 24 h po `Completed` (`BR-32`), ocena w oknie 14 dni z 24 h na edycję i osobną reputacją kierowcy/pasażera (`BR-38`, `BR-39`; brak oceny w 14 dni wygasza naliczenie punktów — `NF-10.4`), maks. 5 aktywnych alertów (`BR-33`), link udostępniania `F-54` o entropii ≥ 128 bitów wygasający po zakończeniu lub anulowaniu przejazdu (`BR-41`, `NF-06.3`).
   * Szczegółowe limity walidacji pól i formatów (np. reguły haseł, plików zdjęć, długości opisów i ważności linków jednorazowych) definiują dokumenty `FR/BR` (`BR-01`–`BR-41`) oraz `specs/wymagania-niefunkcjonalne.md`.
5. **Parametryzacja dynamiczna i sterowanie benefitami:** `price_per_km_minor`, `price_tolerance_percent`, `search_radius_m` (domyślnie 1 km), `route_match_radius_m` (domyślnie 500 m) oraz `service_area` (wielokąt) przechowywane są w `system_settings` i edytowane przez administratora bez ponownego wdrożenia (`NF-07.2`). Limity pul nagród (`F-45`) oraz ewentualna retencja i wygasanie punktów (`F-44`) również muszą być sterowane przez `system_settings`, a ich docelowe reguły zostaną ustalone w specyfikacjach `F-44`, `F-45` oraz w dokumencie „Model danych”.
6. **Zakaz fizycznego usuwania rekordów z historią:** pojazdy używają znacznika `deleted_at`, przejazdy przechodzą w `Cancelled`, a usunięcie konta uruchamia nieodwracalną anonimizację bez naruszania historycznych przejazdów, rozliczeń i ocen.
7. **Idempotentność operacji mutujących i zadań w tle:** tworzenie rezerwacji, zasilanie portfela i wymiana punktów na nagrody wymagają klucza idempotentności (TTL 24 h). Wszystkie zadania cykliczne — wygaszanie rezerwacji (co 5 min), zamykanie przejazdów (co 15 min), wygaszanie linków `F-54` (≤ 15 min), generowanie serii (raz dziennie) oraz zadania retencyjne RODO — muszą być w pełni idempotentne (`NF-10.5`).

---

## 7. Bezpieczeństwo, prywatność, RODO i przeciwdziałanie nadużyciom

1. **JWT i rotacja tokenów odświeżających (`NF-04.1`, `NF-04.2`):** tokeny dostępu JWT podpisywane są kryptograficznie algorytmem asymetrycznym (TTL ≤ 15 min, rotacja kluczy co ≤ 90 dni, bezwzględne odrzucanie `alg: none` kodem `401`). Tokeny odświeżające są rotowane i przechowywane w bazie wyłącznie jako hash (TTL maks. 7 dni lub do 30 dni przy ciągłej aktywności); ponowne użycie zużytego tokena unieważnia całą sesję. W mobile tokeny trafiają wyłącznie do sprzętowo izolowanego magazynu (`expo-secure-store`), a w panelu webowym token odświeżający przekazywany jest w ciasteczku `HttpOnly`, `Secure`, `SameSite=Strict`.
2. **Logowanie Google i unieważnianie sesji (`NF-04.1`, `NF-04.3`):** poświadczenie Google jest weryfikowane po stronie backendu przed wydaniem własnej pary tokenów. Wylogowanie, zmiana hasła lub blokada konta unieważniają aktywne sesje w czasie `≤ 2 s`.
3. **Hasła i ochrona przed atakami siłowymi (`NF-04.5`, `BR-04`):** hasła są przechowywane wyłącznie jako nieodwracalne skróty z unikalną solą odporne na łamanie sprzętowe. Przekroczenie 5 nieudanych prób logowania w oknie 15 min blokuje kolejne próby dla konta lub adresu źródłowego na 15 min (`HTTP 429`). Komunikaty logowania i resetu hasła nigdy nie ujawniają, czy adres e-mail istnieje w systemie.
4. **Role i kontrola dostępu (`NF-04.4`):** jedyne role globalne to `User`, `Admin` i `CityRepresentative`. Uprawnienia kierowcy i pasażera są weryfikowane kontekstowo w serwisach dla każdego zasobu prywatnego z odpowiedzią `HTTP 403` przy braku uprawnień (zero luk IDOR).
5. **Szyfrowanie w tranzycie i w spoczynku (`NF-04.5`, `NF-05.4`):** 100% komunikacji sieciowej (REST API oraz SignalR) jest szyfrowane protokołem TLS w wersji min. `1.2` (zalecane `1.3`). Dane w bazie, kopiach zapasowych i magazynie plików są szyfrowane w spoczynku algorytmem symetrycznym o kluczu min. `256` bitów.
6. **Ochrona danych wrażliwych przed potwierdzeniem (`NF-06.1`, `NF-06.2`, `BR-08`):** numer telefonu, e-mail, numer rejestracyjny pojazdu oraz dokładne adresy/współrzędne startu i celu są wycinane po stronie serwera aż do statusu rezerwacji `Confirmed`. W wynikach wyszukiwania zwracany jest wyłącznie obszar przybliżony o promieniu `≥ 300 m`, a przy dopasowaniu „po drodze” (`F-24`) wyłącznie sugerowany punkt wsiadania/wysiadania i dokładna odległość piesza — bez ujawniania punktów krańcowych kierowcy.
7. **Zgodność z RODO (`NF-05.2`–`NF-05.4`):** zgody (regulamin, RODO) rejestrujemy z wersją dokumentu i czasem UTC. Usunięcie konta natychmiast unieważnia sesje i anuluje nadchodzące przejazdy/rezerwacje (z blokadą przy `InProgress`), a w czasie `≤ 72 h` nieodwracalnie anonimizuje dane osobowe, dane i numer rejestracyjny pojazdu, usuwa zdjęcie profilowe z magazynu plików i anonimizuje wiadomości czatu. Pełny eksport danych osobowych (Art. 15 RODO) udostępniany jest administracyjnie w czasie `≤ 72 h`. Zwykłe wiadomości czatu usuwamy po 90 dniach od przejazdu (poza otwartymi sprawami moderacyjnymi), a ewentualne dokumenty lub zdjęcia weryfikacyjne — jeśli zostaną objęte procesem `F-05` — w czasie `≤ 24 h` od decyzji.
8. **Panel miasta i k-anonimowość (`NF-05.1`):** panel `CityRepresentative` prezentuje wyłącznie dane zagregowane bez PII z zachowaniem zasady k-anonimowości dla progu `k ≥ 10` przejazdów.
9. **Przeciwdziałanie nadużyciom (Anti-Fraud) i kontrola kosztów SMS (`NF-11`, `FN-01.3`):**
   * Punkty naliczane są wyłącznie po `Completed` i ocenie co najmniej jednego pasażera, z limitami: `≤ 4` punktowane przejazdy/dobę na kierowcę oraz `≤ 2`/dobę i `≤ 10`/tydzień dla tej samej pary kierowca–pasażer; wymiana punktów na nagrody wymaga zweryfikowanego konta kierowcy (`NF-11.1`–`NF-11.3`).
   * Ochrona przed multi-kontami i blokowaniem miejsc (`NF-11.4`): jeden numer telefonu i jeden numer rejestracyjny mogą być aktywnie przypisane wyłącznie do 1 konta; limit rejestracji wynosi `≤ 3` konta/24 h na urządzenie lub IP; pasażer może mieć maks. 2 równoległe rezerwacje `Pending` w pokrywającym się oknie `± 60 min`; przekroczenie 40% anulowań w ostatnich 7 dniach (przy min. 5 rezerwacjach) czasowo wyłącza auto-akceptację (`F-35`).
   * Otrzymanie `≥ 3` niezależnych zgłoszeń w ciągu 24 h wobec użytkownika lub oferty automatycznie ukrywa ogłoszenie i kieruje sprawę do priorytetowej moderacji (cel podjęcia `≤ 4 h`, `NF-11.5`).
   * Wysyłka SMS podlega limitowi maks. 3 prób/h (`BR-06`), a wymóg weryfikacji SMS wiąże się dopiero z publikacją przejazdu lub odbiorem nagrody miejskiej, bez obciążania podstawowej rejestracji pasażera (`FN-01.3`).
10. **Higiena logów, sekretów i audyt (`NF-04.5`, `NF-12.4`):** logi systemowe nigdy nie zawierają PII, haseł ani tokenów. Wszystkie klucze API i hasła pochodzą wyłącznie ze zmiennych środowiskowych lub `.env` wykluczonego z Gita. Każda akcja administracyjna i moderacyjna trafia do niemodyfikowalnego dziennika audytowego przechowywanego przez 12 miesięcy.

---

## 8. Jakość kodu, wydajność, dostępność i testowalność

1. **Język i lokalizacja (`NF-02.1`, `NF-02.2`):** domyślnym językiem UI, powiadomień i błędów jest język polski `pl-PL` (UTF-8), z pełną separacją tekstów w zasobach lokalizacyjnych (i18n).
2. **Dostępność i ergonomia (`NF-08`):** aplikacja mobilna wspiera Light Mode i Dark Mode oraz spełnia WCAG 2.1 AA (kontrast `≥ 4.5:1` dla tekstu standardowego i `≥ 3.0:1` dla dużych elementów, cel dotykowy `≥ 44 × 44 px` z odstępem `≥ 8 px`, skalowanie czcionek do 200%, VoiceOver/TalkBack, komunikacja statusów i preferencji jednocześnie tekstem, ikoną i kolorem). Ścieżki krytyczne: publikacja przejazdu `≤ 3` kroki (`≤ 90 s`), wyszukanie i rezerwacja `≤ 4` kroki (`≤ 60 s`). Cele responsywności: mobile Cold Start `≤ 2.0 s`, Warm Start `≤ 800 ms`, interakcja z mapą/filtrami `≤ 150 ms`, crash-free `≥ 99.8%`; web LCP `≤ 2.5 s`, INP `≤ 200 ms`, CLS `≤ 0.05`.
3. **Tryb offline (`NF-12.3`):** szczegóły potwierdzonej rezerwacji (punkt spotkania, godzina, telefon kierowcy, marka/model i numer rejestracyjny pojazdu) są buforowane lokalnie na urządzeniu mobilnym i dostępne bez sieci w czasie `≤ 500 ms`.
4. **Wydajność i niezawodność SLO (`NF-03`, `NF-07`, `NF-12`):** zapytania przestrzenne wyszukiwarki `p95 ≤ 250 ms` i `p99 ≤ 500 ms` przy 100 tys. aktywnych przejazdów i 500 RPS (nadrzędnie wobec ogólnego `< 2 s` w `FR-20.5`), walidacja granic miasta `≤ 50 ms`, wyznaczanie trasy `p95 ≤ 400 ms` przy trafieniach cache geokodowania `≥ 80%` (TTL 24 h), dopasowanie alertów `p99 ≤ 5 s`, dostępność głównych usług `≥ 99.9%/mies.`, `RPO ≤ 5 min`, `RTO ≤ 30 min`.
5. **Testowalność i brama CI (`NF-09`):** każde kryterium akceptacji w notacji EARS (`GDY … WTEDY …` / `JEŻELI … TO …`) oraz każda reguła biznesowa `BR` w warstwie `Services` musi mieć co najmniej jeden test automatyczny. Przepływy współbieżne (akceptacja ostatniego miejsca, blokada i rozliczenie w portfelu) wymagają testów integracyjnych. Każdy PR musi przejść zielony potok CI (budowanie, testy oraz strażnik SDD `.github/workflows/sdd-pr-guard.yml`).
6. **Czystość kodu:** kod ma być zwięzły, samodokumentujący się i pozbawiony zbędnych komentarzy opisujących oczywiste linijki.

---

## 9. Przepływ Spec-Driven Development, GitHub SpecKit i zasady pracy agentów AI

1. **Sztywny cykl SDD (GitHub SpecKit):** obowiązuje kolejność `constitution.md` → specyfikacja funkcjonalna `specs/E<n>-<epik>/F-<nn>-<nazwa>.md` (wyłącznie *co* i *po co*, bez nazw bibliotek, tabel i endpointów, z kryteriami akceptacji w notacji **EARS**) → plan techniczny `F-<nn>-<nazwa>.plan.md` → lista zadań `F-<nn>-<nazwa>.tasks.md` → implementacja i testy w `src/`. Zmiana wymagań wymaga najpierw osobnego PR na gałęzi `spec/...` przed zmianami w `src/`.
2. **Obowiązkowy kontekst startowy:** przed wygenerowaniem planu, zadań lub kodu agent AI musi wczytać `.specify/memory/constitution.md`, właściwe pliki funkcji `specs/E<n>-<epik>/F-<nn>-<nazwa>.md` (wraz z `.plan.md` i `.tasks.md`), przekrojowe `specs/wymagania-niefunkcjonalne.md` i `specs/slownik.md` oraz `contracts/openapi.yaml` (gdy istnieje).
3. **Struktura repozytorium i mapowanie narzędzi:** kod źródłowy trafia do `src/backend/` i `src/mobile/`, kontrakt API do `contracts/openapi.yaml`, decyzje ADR do `docs/adr/`, a artefakty SDD do `specs/E<n>-<epik>/`. GitHub przechowuje źródłowe artefakty SDD, kod, testy, kontrakty i ADR; Jira (`PT2026SZRS`) śledzi epiki, user stories, podzadania i Log Work; Confluence publikuje dokumentację produktową, architektoniczną, procesową oraz streszczenia linkujące do repozytorium.
4. **Małe PR-y i strażnik CI (`sdd-pr-guard.yml`):** zmiany dzielimy na małe, atomowe Pull Requesty. Tytuły PR i commitów muszą spełniać konwencję `<typ>(<zakres>): PT2026SZRS-<nr> <opis>` weryfikowaną automatycznie przez `.github/workflows/sdd-pr-guard.yml`.
5. **Zakaz rozszerzania zakresu i otwartych pytań `[?]`:** agent AI realizuje wyłącznie wymagania z zatwierdzonej specyfikacji bieżącego zadania, a wykryte luki oznacza jako `[?]`. Zatwierdzona specyfikacja (`Zatwierdzona` / `W realizacji` / `Zrealizowana`) ani plan techniczny nie mogą zawierać otwartych pytań `[?]` (blokowane w CI).
6. **Współpraca wielu agentów AI:** zespół korzysta z różnych narzędzi AI (m.in. Gemini, Claude, Antigravity, Copilot) zintegrowanych przez GitHub SpecKit; wszystkie konfiguracje i komendy muszą odwoływać się do `.specify/memory/constitution.md` jako jedynego nadrzędnego źródła zasad.

---

## 10. Bramka kontrolna Constitution Check

Przed zatwierdzeniem każdego planu `F-<nn>-<nazwa>.plan.md` oraz przed mergem kodu do gałęzi głównej agent AI i recenzent weryfikują poniższą checklistę (numery `C1`–`C12` są w pełni zsynchronizowane z szablonem `specs/_szablony/plan-techniczny.md`):

* **C1:** Czy cała logika biznesowa, wyliczanie cen, statusy, uprawnienia i maskowanie danych pozostają wyłącznie po stronie backendu, a klient pełni rolę Thin Client (`K-02`, `NF-01`)?
* **C2:** Czy zmiany respektują granice 11 modułów (zapisy wyłącznie przez moduł właścicielski, komunikacja przez serwisy/zdarzenia, dopuszczalne wyłącznie kontrolowane wyjątki odczytowe z `K-03`)?
* **C3:** Czy zachowano warstwy `Controller` (bez logiki) → `Service` (reguły) → `Repository / EF Core` (`K-04`)?
* **C4:** Czy zaktualizowano `contracts/openapi.yaml` i wygenerowano na nowo klienta TypeScript w tym samym PR oraz czy błędy używają Problem Details (RFC 9457) z polem `code` bez `HTTP 422`?
* **C5:** Czy kwoty są liczbami całkowitymi w groszach (`*_minor` / `amountMinor`, PLN), daty w UTC (ISO 8601), identyfikatory jako UUID, a punkty w WGS 84 `{lat, lng}` (`NF-02`)?
* **C6:** Czy dane wrażliwe (telefon, e-mail, numer rejestracyjny, dokładne adresy/współrzędne `≥ 300 m`) pozostają ukryte przed `Confirmed` (`BR-08`, `NF-06`), a logi są wolne od PII i tokenów?
* **C7:** Czy zachowano zgodność z RODO: usunięcie konta = nieodwracalna anonimizacja (w tym pojazdu), a statystyki miasta są wyłącznie zagregowane z k-anonimowością `k ≥ 10` (`NF-05`)?
* **C8:** Czy operacje na puli miejsc oraz (od aktywacji `Wallet`, wcześniej przez abstrakcyjny port) wszystkie operacje na saldzie i blokadach (`Confirmed`, `Cancelled`, `Rejected`, `Expired`, `Completed`) są objęte jedną transakcją ACID z `row_version` oraz kluczami idempotentności 24 h (`K-05`, `NF-10`)?
* **C9:** Czy wszystkie zadania w tle są w pełni idempotentne (`NF-10.5`)?
* **C10:** Czy parametry biznesowe oraz limity pul nagród i ewentualna retencja punktów są sterowane przez `system_settings`, a nie wpisywane na sztywno w kodzie (`NF-07`)?
* **C11:** Czy każde kryterium EARS i reguła `BR` z zakresu ma co najmniej jeden test automatyczny, a kluczowe przepływy współbieżne — testy integracyjne (`NF-09`)?
* **C12:** Czy usługi zewnętrzne (mapy/routing, magazyn plików, Google, push, e-mail, SMS) są ukryte za interfejsami z atrapami do testów i pracy lokalnej (`K-04`, `NF-09`)?
* **C13:** Czy funkcjonalność mieści się w zakresie projektu (brak elementów zakazanych z sekcji 2.3), nie zawiera otwartych pytań `[?]` oraz spełnia reguły Anti-Fraud (`NF-11`) i WCAG 2.1 AA / Dark Mode (`NF-08`)?
* **C14:** Czy nie wprowadzono nowej kluczowej technologii ani zewnętrznego dostawcy spoza sekcji 4 bez otwartej lub zatwierdzonej decyzji ADR w formacie MADR?

---

## 11. Zarządzanie zmianami i wersjonowanie konstytucji

1. Konstytucja stosuje wersjonowanie semantyczne `MAJOR.MINOR.PATCH`:
   * **MAJOR** – zmiana nadrzędnej architektury, usunięcie zasady lub zmiana zakresu projektu; wymaga zgody całego zespołu oraz Product Ownera.
   * **MINOR** – dodanie nowej zasady, zamknięcie decyzji ADR lub rozszerzenie bramki kontrolnej; wymaga przeglądu co najmniej dwóch członków zespołu.
   * **PATCH** – doprecyzowanie sformułowań, poprawki redakcyjne lub aktualizacja odnośników bez zmiany sensu reguł.
2. Każda zmiana w `.specify/memory/constitution.md` trafia do repozytorium przez osobny Pull Request, a po zmergowaniu wymaga aktualizacji podsumowania i linku na stronie konstytucji w uczelnianym Confluence (`Dokumentacja → 05-procesowa → Proces SDD`).
3. Jednorazowe lub trwałe odstępstwo od dowolnej zasady konstytucji jest dopuszczalne wyłącznie po utworzeniu i zatwierdzeniu dokumentu ADR w katalogu `docs/adr/` w formacie MADR (`docs/adr/0000-use-madr.md`, szablon `docs/adr/_template.md`), opisującego kontekst, rozważone alternatywy i konsekwencje decyzji.
