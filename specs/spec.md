# Specyfikacja modułu E2: Publikacja przejazdów

## 1. Metadane

| Pole | Wartość |
| --- | --- |
| **ID modułu** | `E2` (`F-10`–`F-16`) |
| **Epik w Jirze** | Do podpięcia po utworzeniu epików `E1`–`E6` |
| **Zadanie źródłowe** | [PT2026SZRS-12](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-12) |
| **Priorytet (MoSCoW)** | MVP: `F-10`, `F-11`, `F-12`, `F-16` (`Must`) · Kolejne etapy: `F-13`, `F-14`, `F-15` (`Should`) |
| **Status SDD** | Szkic wstępny |
| **Moduły backendu** | `Rides` (zależy od `Profiles`, `Admin`, zewnętrznego `IRoutingProvider`) |
| **Powiązane wymagania FR** | `FR-10.1`–`FR-16.7` (26 wymagań, w tym 17 `Must`) |
| **Powiązane reguły BR** | `BR-11`, `BR-13`–`BR-22` |
| **Powiązane wymagania NF** | `NF-02.3`, `NF-02.4`, `NF-03.2`, `NF-07.1`, `NF-07.2`, `NF-08.2`, `NF-10.5`, `NF-11.1` |

---

## 2. Kontekst, cel i granice zakresu

### 2.1 Problem i wartość biznesowa
Umożliwienie kierowcy (np. Karol, Tomasz) szybkiego udostępnienia wolnych miejsc na trasie pokonywanej po mieście — jednorazowo lub cyklicznie — wraz z wyznaczeniem trasy na mapie, wyliczeniem uczciwej ceny podziału kosztów i pełnym zarządzaniem cyklem życia przejazdu.

### 2.2 Aktorzy i role
| Aktor / Rola | Uprawnienie kontekstowe / rola globalna | Główne akcje |
| --- | --- | --- |
| Kierowca | `User` (z dodanym pojazdem `F-04`) | Publikacja przejazdu i serii, edycja, anulowanie, oznaczanie startu i końca |
| System | Zadania w tle | Automatyczne zamykanie przejazdów po 12 h, generowanie wystąpień serii |

### 2.3 W zakresie (In Scope)
- **MVP (`Must`):** `F-10` Utworzenie przejazdu, `F-11` Trasa na mapie (wyznaczanie i zapis polilinii po stronie serwera), `F-12` Koszt na miejsce (sugerowana cena + limit `+20%`), `F-16` Moje przejazdy (Nadchodzące/Historia, edycja, anulowanie, start/koniec, auto-zamykanie po 12 h).
- **Po MVP (`Should`):** `F-13` Preferencje przejazdu, `F-14` Przystanki pośrednie (maks. 3), `F-15` Przejazdy cykliczne.

### 2.4 Poza zakresem (Out of Scope)
- Przejazdy międzymiastowe (`NF-07.1`), stawki zarobkowe powyżej `+20%` (`BR-15`), ciągłe śledzenie GPS na żywo (`NF-11.1`).

---

## 3. User stories

- **`US-02.1` (`F-10`, `F-11`, `F-12`, `Must`):** Jako kierowca chcę w maksymalnie 3 krokach (≤ 90 s) opublikować przejazd z trasą wyznaczoną na mapie i sugerowaną ceną (edytowalną od `0` do `+20%`), aby szybko udostępnić wolne miejsca w granicach aglomeracji.
- **`US-02.2` (`F-16`, `Must`):** Jako kierowca chcę przeglądać moje przejazdy (Nadchodzące / Historia), edytować je (z ograniczeniami przy potwierdzonych rezerwacjach), anulować oraz oznaczać start i zakończenie kursu, aby zarządzać swoimi przejazdami.
- **`US-02.3` (`F-13`, `Should`):** Jako kierowca chcę ustawić domyślne preferencje (palenie, zwierzęta, bagaż, muzyka, rozmowa) w profilu i nadpisywać je na pojedynczy przejazd, aby unikać nieporozumień w aucie.
- **`US-02.4` (`F-14`, `Should`):** Jako kierowca chcę dodać do 3 przystanków pośrednich i zmieniać ich kolejność z przeliczeniem trasy, aby dopasować trasę do typowych punktów odbioru.
- **`US-02.5` (`F-15`, `Should`):** Jako kierowca dojeżdżający regularnie chcę utworzyć serię przejazdów cyklicznych (dni tygodnia, koniec maks. za 3 mies., generowanie na 14 dni naprzód), aby nie publikować tej samej trasy codziennie.

---

## 4. Wymagania funkcjonalne (FR) i specyfikacja EARS

- **Publikacja i trasa (`FR-10.1`–`FR-11.3`, `BR-11`, `BR-13`):**
  - *Jeśli* kierowca nie posiada pojazdu, to system blokuje publikację (`409 VEHICLE_REQUIRED`) i kieruje do dodania pojazdu.
  - *Jeśli* odjazd jest wcześniej niż za 30 min albo liczba miejsc przekracza pojemność pojazdu albo punkt leży poza wielokątem `service_area`, to system odrzuca przejazd (`DEPARTURE_TOO_SOON` / `400` / `OUTSIDE_SERVICE_AREA`).
  - *Gdy* kierowca zatwierdza start i cel (oraz opcjonalne przystanki), backend wyznacza trasę przez `IRoutingProvider` i zapisuje geometrię (`LineString`), dystans oraz czas.
- **Cena i cykl życia (`FR-12.1`–`FR-12.3`, `FR-16.1`–`FR-16.7`, `BR-14`–`BR-22`):**
  - *Jeśli* cena ustalona przez kierowcę przekracza `cena_sugerowana + 20%`, to system zwraca `409 PRICE_OUT_OF_RANGE` i pokazuje dopuszczalny zakres.
  - *Dopóki* przejazd ma potwierdzone rezerwacje, kierowca może zmienić wyłącznie godzinę (±30 min) i liczbę miejsc (≥ już zarezerwowane), a pasażerowie dostają powiadomienie.
  - *Gdy* kierowca nie zamknie przejazdu w ciągu 12 h od planowanej godziny, zadanie w tle zamyka go automatycznie w sposób idempotentny.

---

## 5. Reguły biznesowe, walidacja i przypadki brzegowe

| Scenariusz brzegowy / błąd | Reguła | Kod HTTP | Kod biznesowy (`code`) |
| --- | --- | --- | --- |
| Brak pojazdu u kierowcy | `BR-11` | `409` | `VEHICLE_REQUIRED` |
| Odjazd wcześniej niż za 30 min | `BR-13` | `409` | `DEPARTURE_TOO_SOON` |
| Start, cel lub przystanek poza obszarem aglomeracji | `NF-07.1` | `409` | `OUTSIDE_SERVICE_AREA` |
| Cena poza zakresem `0` – `sugerowana + 20%` | `BR-15` | `409` | `PRICE_OUT_OF_RANGE` |
| Niedostępny zewnętrzny serwis tras | `FR-11.3` | `503` | `ROUTING_UNAVAILABLE` |

```mermaid
stateDiagram-v2
    [*] --> Scheduled : POST /rides
    Scheduled --> InProgress : Start (od 15 min przed odjazdem)
    Scheduled --> Cancelled : Anulowanie przez kierowcę / Admina
    Scheduled --> Completed : Auto-zamknięcie po 12 h
    InProgress --> Completed : Zakończenie przez kierowcę lub po 12 h
    InProgress --> Cancelled : Anulowanie wyjątkowe
```

---

## 6. Wymagania niefunkcjonalne, bezpieczeństwo i prywatność (NFR / RODO)

- **Formaty (`NF-02.3`, `NF-02.4`):** kwoty w groszach (`int`), daty w UTC (ISO 8601).
- **Wydajność i granice (`NF-03.2`, `NF-07.1`):** wyznaczenie trasy p95 ≤ 400 ms; walidacja wielokąta obszaru ≤ 50 ms.
- **UX i zadania w tle (`NF-08.2`, `NF-10.5`):** publikacja ≤ 3 kroki i ≤ 90 s; idempotentność zadań zamykania (co 15 min) i generowania serii (raz dziennie).

---

## 7. Powiązania z architekturą, modelem danych i kontraktem API

- **Encje bazodanowe:** `rides`, `ride_stops`, `ride_series`, `system_settings`.
- **Zdarzenia domenowe:** publikuje `RidePublished` (→ `Search`), `RideCancelled` / `RideTimeChanged` (→ `Bookings`), `RideCompleted` (→ `Bookings`, `Wallet`, `Ratings`); SignalR `rideUpdated`.
- **Endpointy REST:** `POST /routes/preview`, `POST /rides`, `GET /rides/{id}`, `PUT /rides/{id}`, `POST /rides/{id}/cancel`, `POST /rides/{id}/start`, `POST /rides/{id}/complete`, `GET /me/rides?scope=upcoming|history`, `POST /ride-series`, `GET /ride-series/{id}`, `POST /ride-series/{id}/cancel`.

---

## 8. Kryteria akceptacji (Given / When / Then)

- **`AC-02.1`:** Given kierowca z pojazdem 4-miejscowym, When `POST /rides` z punktem startu poza wielokątem `service_area`, Then `409 Conflict` z kodem `OUTSIDE_SERVICE_AREA`.
- **`AC-02.2`:** Given przejazd z potwierdzoną rezerwacją na 2 miejsca, When kierowca próbuje zmienić trasę lub zmniejszyć `seatsTotal` do 1, Then `409 Conflict`.
- **`AC-02.3`:** Given przejazd po upływie 12 h od `departureAt`, When zadanie w tle uruchamia się wielokrotnie, Then przejazd zostaje zamknięty dokładnie raz i wyzwala jedno rozliczenie.

---

## 9. Otwarte kwestie (`[NEEDS CLARIFICATION]`)

- `[NEEDS CLARIFICATION]` Rozstrzygnięcie `ADR-0002`: wybór podstawowego dostawcy `IRoutingProvider` (OpenRouteService vs Google) oraz polityka limitów zapytań.

---

## 10. Bramka jakościowa specyfikacji (Checklista DoR przed `plan.md`)

- [ ] Wszystkie `FR` i `BR` modułu `E2` mają pokrycie w `US` oraz `AC`.
- [ ] Potwierdzono wymagania idempotentności zadań w tle i kody błędów `RFC 9457`.
- [ ] Specyfikacja przeszła `Spec Review` na Pull Requeście.
