# Plan techniczny: F-<nn> <Nazwa funkcjonalności>

<!--
  Szablon planu technicznego SZPONT (`specs/_szablony/plan-techniczny.md`).
  Docelowa ścieżka dla funkcji: `specs/E<n>-<epik>/F-<nn>-<nazwa>.plan.md`.
  Wejście: zatwierdzona specyfikacja `specs/E<n>-<epik>/F-<nn>-<nazwa>.md` (status `Zatwierdzona`, spełniony DoR, brak `[?]`).
  Praca na gałęzi: `plan/PT2026SZRS-<nr>-f<nn>-plan-techniczny`, PR wg szablonu `.github/PULL_REQUEST_TEMPLATE/tech-plan.md`.
  Zgodność ze SpecKit: ten szablon pełni też rolę `plan-template.md` dla etapu `/speckit.plan`.
  Zasady:
  - Plan opisuje JAK. Nie powtarzamy treści `F-<nn>.md` – odwołujemy się do ID (`US-<nn>.<i>`, `FR-nn.m`, `BR-nn`, `NF-nn`).
  - Każda sekcja oznaczona [WYMAGANE] musi być wypełniona. Sekcje [OPCJONALNE] usuń, jeśli nie dotyczą.
  - Niejasności oznaczaj jako `[?]` – plan z otwartymi pytaniami `[?]` nie może przejść do implementacji.
  - Usuń komentarze HTML przed oddaniem do review.
-->

| Pole | Wartość |
| --- | --- |
| **Funkcjonalność** | [F-\<nn\> \<Nazwa\>](F-<nn>-<nazwa>.md) |
| **Epik** | [E\<n\> \<Nazwa epiku\>](README.md) – `PT2026SZRS-XX` |
| **Jira (Story / Stories)** | `PT2026SZRS-YY` (`US-<nn>.1`), … |
| **Strona w Confluence** | [F-\<nn\> \<Nazwa\>](https://devtools.wi.pb.edu.pl/confluence/...) |
| **Gałąź** | `plan/PT2026SZRS-<nr>-f<nn>-plan-techniczny` |
| **Autor / recenzenci** | @autor / @backend, @frontend |
| **Status** | Szkic · Do review · Zatwierdzony |
| **Data** | RRRR-MM-DD |

---

## 1. Podsumowanie [WYMAGANE]

<!-- 3–5 zdań: jaki problem z `F-<nn>.md` rozwiązujemy i jakie jest główne podejście techniczne. -->

[Opis podejścia]

**Zakres planu** – realizowane historyjki i wymagania:

| User Story (`F-<nn>.md`) | Priorytet (MoSCoW) | Story w Jirze | Wymagania FR | Reguły BR | NF |
| --- | --- | --- | --- | --- | --- |
| `US-<nn>.1` – [tytuł] | Must (MVP) | `PT2026SZRS-YY` | FR-nn.1, FR-nn.2 | BR-xx | NF-xx |
| `US-<nn>.2` – [tytuł] | Should | `PT2026SZRS-ZZ` | FR-nn.3 | BR-yy | – |

**Poza zakresem:** [co świadomie pomijamy i dlaczego – spójnie z sekcją „Poza zakresem” w `F-<nn>.md`]

---

## 2. Kontekst techniczny [WYMAGANE]

<!-- Wartości domyślne wynikają z „Architektura – założenia ogólne”. Zmień tylko, jeśli funkcja wymaga odstępstwa – i uzasadnij w sekcji 12. -->

| Obszar | Ustalenie dla tej funkcji |
| --- | --- |
| **Backend** | ASP.NET Core 9 (C#), modularny monolit; moduł(y): `[Rides / Bookings / …]` |
| **Dostęp do danych** | EF Core + Npgsql, NetTopologySuite (dane geograficzne) |
| **Baza danych** | PostgreSQL + PostGIS, migracje EF Core |
| **Aplikacja mobilna** | React Native + Expo (TypeScript) |
| **Panel web** | Expo Web (ten sam projekt) – dotyczy: Tak / Nie |
| **Klient API** | generowany z `contracts/openapi.yaml` (`openapi-typescript` + `openapi-fetch`, ADR-0006) |
| **Czas rzeczywisty** | SignalR `/hubs/realtime` – dotyczy: Tak / Nie |
| **Zadania w tle** | dotyczy: Tak / Nie (jeśli tak – sekcja 7) |
| **Usługi zewnętrzne** | [np. `IRoutingProvider` – OpenRouteService, atrapa `FakeRoutingProvider`] |
| **Testy** | backend: xUnit + testy integracyjne API (PostgreSQL/PostGIS); aplikacja: Jest + React Native Testing Library |
| **Cele wydajnościowe** | [np. NF-03: p95 ≤ 250 ms dla wyszukiwania] |
| **Ograniczenia** | [np. darmowe limity serwisu map, brak budżetu] |

---

## 3. Zgodność z konstytucją i architekturą (Constitution Check) [WYMAGANE]

<!--
  Bramka spójna z checklistą w `.github/PULL_REQUEST_TEMPLATE/tech-plan.md` i `constitution.md` (PT2026SZRS-8).
  Każde „Nie” wymaga uzasadnienia w sekcji 12.
-->

| # | Zasada | Spełniona? | Komentarz |
| --- | --- | --- | --- |
| C1 | Decyzje biznesowe (ceny, statusy, uprawnienia, widoczność danych) wyłącznie w backendzie; klient tylko prezentuje (`NF-01`) | Tak / Nie | |
| C2 | Granice modułów: moduł nie sięga do tabel innego modułu – tylko przez jego serwis lub zdarzenie | Tak / Nie | |
| C3 | Warstwy: Controller (bez logiki) → Service (reguły) → Repository / EF Core | Tak / Nie | |
| C4 | Kontrakt API: zmiana w `contracts/openapi.yaml` w tym samym PR co kod; błędy w Problem Details (RFC 9457) z polem `code` | Tak / Nie | |
| C5 | Kwoty jako liczby całkowite w groszach (`*_minor` / `amountMinor`), czas w UTC (ISO 8601), punkty WGS 84 `{lat,lng}` (`NF-02`) | Tak / Nie | |
| C6 | Prywatność: telefon, e-mail, nr rejestracyjny tylko przy potwierdzonej rezerwacji (`BR-08`, `NF-06`); logi bez danych osobowych | Tak / Nie | |
| C7 | RODO: usunięcie konta = anonimizacja; statystyki miasta tylko zbiorcze (`NF-05`) | Tak / Nie / N/D | |
| C8 | Spójność ACID: operacje na puli miejsc i portfelu w jednej transakcji z kontrolą współbieżności (`NF-10`) | Tak / Nie / N/D | |
| C9 | Zadania w tle idempotentne (`NF-10`) | Tak / Nie / N/D | |
| C10 | Parametry biznesowe w `system_settings`, nie na sztywno w kodzie (`NF-07`) | Tak / Nie / N/D | |
| C11 | Każde kryterium EARS (`GDY… WTEDY…` / `JEŻELI… TO…`) i reguła `BR` z zakresu ma test automatyczny (`NF-09`) | Tak / Nie | |
| C12 | Usługi zewnętrzne za interfejsem z atrapą do testów i pracy lokalnej (`NF-09`) | Tak / Nie / N/D | |

---

## 4. Wpływ na moduły backendu [WYMAGANE]

| Moduł | Zmiana | Nowe / zmienione klasy (orientacyjnie) |
| --- | --- | --- |
| `[Bookings]` | [np. przypadek użycia „potwierdź rezerwację”] | `BookingService.ConfirmAsync`, `BookingsController` |

**Zdarzenia domenowe:**

| Zdarzenie | Publikuje | Reagują | Nowe / istniejące |
| --- | --- | --- | --- |
| `[BookingConfirmed]` | Bookings | Messaging | istniejące |

**Wywołania synchroniczne między modułami** (tylko gdy wymagana jedna transakcja – uzasadnij): [np. `Bookings` → `Wallet` przy blokadzie środków w ramach akceptacji rezerwacji]

---

## 5. Model danych [WYMAGANE, jeśli funkcja zmienia schemat]

<!-- Podsumowanie zmian względem dokumentu „Model danych”. -->

| Encja / tabela | Zmiana | Reguły integralności / indeksy |
| --- | --- | --- |
| `[bookings]` | [nowa kolumna / nowa tabela] | [np. częściowy indeks unikalny `(ride_id, passenger_id)` dla aktywnych – `BR-27`] |

- Migracja EF Core: `[RRRRMMDDhhmm_NazwaMigracji]`
- Dane geograficzne: [typ `geography(Point,4326)` / `LineString`, indeks GiST]
- Dane osobowe w nowych polach: Tak / Nie → jeśli tak, opisz anonimizację (`C7`, `NF-05`)

---

## 6. Kontrakt API [WYMAGANE, jeśli funkcja zmienia API]

<!-- Zasady z dokumentu „Kontrakt API”: `/api/v1`, `camelCase`, UUID, akcje jako `POST /zasob/{id}/czasownik`. -->

| Metoda i ścieżka | Kto | Żądanie → odpowiedź | Wymagania |
| --- | --- | --- | --- |
| `POST /api/v1/[...]` | 👤 / 🚗 / 🧍 / 🛡 / 🏛 | `[Request]` → `201 [Response]` | FR-nn.m |

**Kody błędów biznesowych (RFC 9457 Problem Details)** – nowe oznacz ★:

| Status | `code` | Kiedy | Reguła |
| --- | --- | --- | --- |
| 409 | `[NO_SEATS_AVAILABLE]` | [brak wolnych miejsc] | BR-28 |

**SignalR** (jeśli dotyczy): zdarzenie `[bookingUpdated]` – payload `{ … }`, odbiorcy: [kto].

**Zmiana łamiąca kompatybilność (Breaking Change):** Tak / Nie *(jeśli tak – oznacz `!` w commicie/PR i uzyskaj zgodę frontu i backendu w review)*.

---

## 7. Zadania w tle [OPCJONALNE]

| Zadanie | Częstotliwość | Warunek | Idempotentność – jak zapewniona | Reguła |
| --- | --- | --- | --- | --- |
| [Wygaszanie rezerwacji] | co 5 min | [Pending i < 1 h do odjazdu] | [warunkowy UPDATE po statusie] | BR-29 |

---

## 8. Aplikacja mobilna i panel web [WYMAGANE, jeśli funkcja ma UI]

| Ekran / komponent | Kanał | Nowy / zmieniony | User Story | Uwagi (stany: ładowanie, pusty, błąd, offline) |
| --- | --- | --- | --- | --- |
| `[BookingDetailsScreen]` | mobile / web | nowy | `US-<nn>.1` | |

- Nawigacja: [skąd użytkownik trafia na ekran]
- Obsługa błędów: mapowanie `code` → komunikat po polsku (`NF-02`)
- Dostępność i wygląd: kontrast WCAG 2.1 AA, etykiety dla czytników ekranu, **Dark Mode** (`NF-08`)
- Uprawnienia urządzenia: [lokalizacja / aparat / brak]

---

## 9. Bezpieczeństwo, prywatność i RODO [WYMAGANE]

| Zagadnienie | Rozwiązanie |
| --- | --- |
| Uwierzytelnianie / role | [`User` / `Admin` / `CityRepresentative`] |
| Uprawnienia do zasobu (IDOR, `NF-04`) | [np. weryfikacja w serwisie, że użytkownik jest kierowcą przejazdu] |
| Ujawniane dane osobowe (`NF-06`) | [jakie pola, komu, od jakiego statusu] |
| Walidacja wejścia | [limity, formaty po stronie backendu] |
| Nadużycia / limity (`NF-11`, `429`) | [jeśli dotyczy] |

---

## 10. Wymagania niefunkcjonalne [WYMAGANE]

| NF | Jak plan je realizuje | Jak zweryfikujemy |
| --- | --- | --- |
| `NF-[xx]` | [rozwiązanie] | [test / pomiar / przegląd] |

---

## 11. Strategia testów i śledzenie wymagań [WYMAGANE]

<!-- Każde kryterium EARS z `F-<nn>.md` musi mieć co najmniej jeden test. Tabela zasila `docs/04-testowa/macierz-sledzenia.md`. -->

| User Story / kryterium EARS / reguła | Poziom testu | Planowana nazwa testu |
| --- | --- | --- |
| `US-<nn>.1` – GDY…, WTEDY… (`FR-nn.1`) | integracyjny API | `[CreateBooking_ReturnsCreated_WhenSeatsAvailable]` |
| `BR-xx` | jednostkowy (serwis) | `[ConfirmAsync_ThrowsConflict_WhenNoSeats]` |
| `US-<nn>.1` (ścieżka UI) | komponentowy / ręczny | `[BookingScreen.test.tsx]` |

---

## 12. Decyzje, ryzyka i odstępstwa [WYMAGANE]

**Decyzje techniczne** *(decyzje o zasięgu całego systemu zapisujemy jako ADR w `docs/adr/XXXX-<nazwa>.md` wg `docs/adr/_template.md`)*:

| Decyzja | Uzasadnienie | Odrzucone alternatywy | ADR |
| --- | --- | --- | --- |
| [decyzja] | [dlaczego] | [co i dlaczego nie] | `ADR-XXXX` / – |

**Odstępstwa od sekcji 3 (Constitution Check)** *(wypełnij tylko przy „Nie”)*:

| Naruszona zasada | Dlaczego potrzebne | Dlaczego prostsza alternatywa nie wystarcza |
| --- | --- | --- |

**Ryzyka:**

| Ryzyko | Skutek | Działanie mitygujące |
| --- | --- | --- |

---

## 13. Planowana struktura plików [WYMAGANE]

### Artefakty SDD funkcji

```text
specs/E<n>-<epik>/
├── F-<nn>-<nazwa>.md        # zatwierdzona specyfikacja (etap Spec)
├── F-<nn>-<nazwa>.plan.md   # ten plik (etap Plan)
└── F-<nn>-<nazwa>.tasks.md  # lista zadań technicznych (etap Tasks)
```

### Kod źródłowy (tylko katalogi, których dotyczy funkcja)

```text
src/
├── backend/
│   ├── Modules/[Moduł]/
│   │   ├── Api/              # kontrolery, DTO, walidatory
│   │   ├── Application/      # serwisy, reguły biznesowe, handlery zdarzeń
│   │   ├── Domain/           # encje, statusy, zdarzenia
│   │   └── Infrastructure/   # EF Core, repozytoria, integracje
│   └── tests/
│       ├── [Moduł].UnitTests/
│       └── [Moduł].IntegrationTests/
└── mobile/
    ├── src/
    │   ├── api/              # klient generowany z openapi.yaml (nie edytować ręcznie)
    │   ├── features/[obszar]/ # ekrany, komponenty, hooki
    │   └── admin/            # ekrany panelu web (Admin / CityRepresentative)
    └── __tests__/
contracts/
└── openapi.yaml
```

---

## 14. Gotowość do podziału na zadania (bramka wyjścia)

- [ ] Brak otwartych pytań `[?]` w planie i specyfikacji
- [ ] Constitution Check (sekcja 3) bez nieuzasadnionych naruszeń
- [ ] Linki w metryczce (Jira, Confluence) uzupełnione
- [ ] PR z szablonem `.github/PULL_REQUEST_TEMPLATE/tech-plan.md` zatwierdzony (backend + frontend, jeśli funkcja ma UI)
- [ ] Utworzony plik `F-<nn>-<nazwa>.tasks.md` i powiązane Sub-taski w Jirze pod Story `US-<nn>.<i>`

---

## Historia zmian

| Data | Autor | Zmiana |
| --- | --- | --- |
| RRRR-MM-DD | @autor | Pierwsza wersja planu |
