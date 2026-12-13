# Specyfikacja funkcji / modułu: [<ID> – <Nazwa funkcji lub modułu>]

> **Cel dokumentu (Source of Truth):** Ten plik definiuje **CO** system ma robić i **DLACZEGO**, zanim powstanie plan techniczny (`plan.md`), lista zadań (`tasks.md`) i kod. Specyfikacja nie narzuca szczegółów implementacyjnych poza ograniczeniami wynikającymi z `constitution.md`, kontraktu API oraz wymagań niefunkcjonalnych (`NF-01`–`NF-12`).

---

## 1. Metadane

| Pole | Wartość |
| --- | --- |
| **ID modułu / funkcji** | `<E# / F-nn>` |
| **Epik w Jirze** | [PT2026SZRS-XX](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-XX) |
| **Zadanie w Jirze** | [PT2026SZRS-YY](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-YY) |
| **Właściciel (Owner)** | `<Imię i nazwisko>` |
| **Priorytet (MoSCoW)** | `<Must (MVP) / Should / Could / Won't>` |
| **Status SDD** | `<Szkic / W przeglądzie / Zatwierdzona (DoR OK) / Zaimplementowana>` |
| **Moduły backendu** | `<Identity / Profiles / Rides / Search / Bookings / Messaging / Wallet / Rewards / Ratings / Moderation / Admin>` |
| **Powiązane wymagania FR** | `<FR-nn.1, FR-nn.2, ...>` |
| **Powiązane reguły BR** | `<BR-nn, ...>` |
| **Powiązane wymagania NF** | `<NF-nn, ...>` |
| **Powiązane artefakty** | `plan.md`, `tasks.md`, `contracts/openapi.yaml` |

---

## 2. Kontekst, cel i granice zakresu

### 2.1 Problem i wartość biznesowa
*Opisz krótko, jaki problem użytkownika rozwiązuje ta funkcja/moduł i jaką wartość dostarcza (odwołaj się do person: Karol, Kinga, Tomasz, Anna).*

### 2.2 Aktorzy i role
| Aktor / Rola | Uprawnienie kontekstowe / rola globalna | Główne akcje |
| --- | --- | --- |
| `<np. Pasażer / Kierowca / Admin / CityRepresentative / System>` | `<User / Admin / CityRepresentative / rola w przejeździe>` | `<Akcje>` |

### 2.3 W zakresie (In Scope)
- `<Punkt 1>`
- `<Punkt 2>`

### 2.4 Poza zakresem (Out of Scope)
- `<Jawnie wykluczone elementy, np. płatności rzeczywiste F-47, aplikacja desktopowa, ciągłe śledzenie GPS>`

---

## 3. User stories

> Każda user story ma jednoznaczne ID `US-<nn>.<i>` używane później w `tasks.md` oraz testach akceptacyjnych, a user stories `Must` muszą dać się przetestować niezależnie w ramach MVP.

### `US-<nn>.1` — `<Tytuł user story>` `[Priorytet: Must | Should | Could]`
- **Jako** `<rola / persona>`
- **Chcę** `<akcja / funkcjonalność>`
- **Aby** `<wartość biznesowa / rezultat>`
- **Niezależna weryfikacja (MVP slice):** `<Jak można przetestować tę user story samodzielnie>`

---

## 4. Wymagania funkcjonalne (FR) i specyfikacja EARS

### 4.1 Zestawienie wymagań FR
| ID | Opis wymagania | Aktor | Priorytet | Powiązane BR | Powiązane US |
| --- | --- | --- | --- | --- | --- |
| `FR-nn.1` | `<Treść wymagania z tabeli FR>` | `<Aktor>` | `<Must/Should/Could>` | `<BR-nn>` | `US-<nn>.1` |

### 4.2 Wymagania szczegółowe w formacie EARS
> Stosuj jednoznaczne wzorce EARS (wszystkie reguły decyzyjne wykonywane po stronie serwera — `NF-01.3`):
> - **Ubiquitous:** *System zawsze `<zachowanie>`.*
> - **Event-driven:** *Gdy `<zdarzenie>`, system `<reakcja>`.*
> - **State-driven:** *Dopóki `<stan>`, system `<zachowanie>`.*
> - **Unwanted behavior (If/Then):** *Jeśli `<warunek błędu / naruszenie BR>`, to system `<odmowa + kod błędu>`.*

- `REQ-<nn>.1` *(Event-driven)*: Gdy `<zdarzenie>`, system `<akcja>`.
- `REQ-<nn>.2` *(Unwanted)*: Jeśli `<naruszenie reguły BR-nn>`, to system zwraca `HTTP <400/403/409/429>` z kodem `<ERROR_CODE>` w formacie Problem Details (`RFC 9457`).

---

## 5. Reguły biznesowe, walidacja i przypadki brzegowe

### 5.1 Obowiązujące reguły biznesowe (`BR`)
| ID | Reguła | Parametr konfigurowalny? | Wartość domyślna |
| --- | --- | --- | --- |
| `BR-nn` | `<Opis reguły>` | `<Tak (system_settings) / Nie>` | `<np. 1000 m / 500 m / +20%>` |

### 5.2 Przypadki brzegowe i obsługa błędów (RFC 9457)
| Scenariusz brzegowy / błąd | Reguła | Kod HTTP | Kod biznesowy (`code`) | Komunikat PL (`detail`) |
| --- | --- | --- | --- | --- |
| `<np. Próba rezerwacji własnego przejazdu>` | `BR-27` | `409` | `OWN_RIDE` | `<Komunikat po polsku>` |

### 5.3 Przejścia stanów (jeśli dotyczy)
```mermaid
stateDiagram-v2
    [*] --> StanPoczatkowy
    StanPoczatkowy --> StanKolejny : Akcja / Warunek
```

---

## 6. Wymagania niefunkcjonalne, bezpieczeństwo i prywatność (NFR / RODO)

| Obszar | Wymaganie z katalogu NFR | Sposób spełnienia w tym module |
| --- | --- | --- |
| **Bezpieczeństwo / RBAC** | `NF-04` | `<np. Weryfikacja właściciela zasobu (0 luk IDOR), JWT, brak PII w logach>` |
| **Prywatność / RODO** | `NF-05`, `NF-06` | `<np. Maskowanie telefonu/rejestracji przed Confirmed, anonimizacja>` |
| **Wydajność / Czas rzeczywisty** | `NF-03` | `<np. p95 ≤ 250 ms, SignalR p95 ≤ 1 s>` |
| **Spójność / Transakcyjność** | `NF-10` | `<np. Transakcja ACID, row_version, klucz idempotentności 24 h>` |
| **Anti-Fraud** | `NF-11` | `<np. Limity / brak ciągłego GPS>` |
| **Formaty / UX / Offline** | `NF-02`, `NF-08`, `NF-12` | `<np. Kwoty w groszach (int), daty w UTC, WCAG 2.1 AA, bufor offline>` |

---

## 7. Powiązania z architekturą, modelem danych i kontraktem API

- **Zależności między modułami:** `<Jakie serwisy innych modułów są wywoływane bezpośrednio>`
- **Zdarzenia domenowe (wewnętrzne / SignalR):**
  - Publikowane: `<np. RidePublished, BookingConfirmed>`
  - Subskrybowane: `<np. RatingSubmitted>`
- **Encje bazodanowe:** `<np. rides, ride_stops, bookings>` *(zgodnie z modelem danych)*
- **Endpointy REST / Huby SignalR:** `<np. POST /api/v1/rides, /hubs/realtime>` *(zgodnie z `contracts/openapi.yaml`)*

---

## 8. Kryteria akceptacji (Given / When / Then)

> Każde kryterium powinno bezpośrednio mapować się na test automatyczny (jednostkowy w `Services` lub integracyjny API) pisany **przed** implementacją.

### `AC-<nn>.1` — `<Scenariusz pozytywny>` (`US-<nn>.1`, `FR-nn.1`)
- **Zakładając (Given):** `<stan początkowy i dane testowe>`
- **Kiedy (When):** `<akcja użytkownika / żądanie API>`
- **Wtedy (Then):** `<oczekiwany wynik, kod HTTP, stan w bazie, zdarzenie>`

### `AC-<nn>.2` — `<Scenariusz negatywny / współbieżny / RODO>` (`BR-nn`, `NF-nn`)
- **Zakładając (Given):** `<stan początkowy>`
- **Kiedy (When):** `<akcja naruszająca regułę / brak uprawnień>`
- **Wtedy (Then):** `<odmowa, kod HTTP + Problem Details code, brak zmian w stanie>`

---

## 9. Otwarte kwestie (`[NEEDS CLARIFICATION]`)

- `[NEEDS CLARIFICATION]` `<Pytanie wymagające decyzji zespołu przed zatwierdzeniem specyfikacji (DoR)>`

---

## 10. Bramka jakościowa specyfikacji (Checklista DoR przed `plan.md`)

- [ ] Wszystkie `FR` i `BR` dla modułu/funkcji mają pokrycie w `US` oraz kryteriach `AC` (`Given / When / Then`).
- [ ] Określono jawnie zakres MVP (`Must`) i elementy poza zakresem.
- [ ] Uwzględniono reguły prywatności (`NF-06`), RODO (`NF-05`), formaty (`grosze`, `UTC`) oraz kody błędów (`RFC 9457`).
- [ ] Brak otwartych blokerów `[NEEDS CLARIFICATION]` krytycznych dla startu `plan.md`.
- [ ] Specyfikacja przeszła przegląd (`Spec Review`) na Pull Requeście.
