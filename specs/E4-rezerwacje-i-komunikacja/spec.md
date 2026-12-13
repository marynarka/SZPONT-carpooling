# Specyfikacja modułu E4: Rezerwacje i komunikacja

## 1. Metadane

| Pole | Wartość |
| --- | --- |
| **ID modułu** | `E4` (`F-30`–`F-36`) |
| **Epik w Jirze** | Do podpięcia po utworzeniu epików `E1`–`E6` |
| **Zadanie źródłowe** | [PT2026SZRS-12](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-12) |
| **Priorytet (MoSCoW)** | MVP: `F-30`, `F-31`, `F-32`, `F-33` (`Must`) · Kolejne etapy: `F-34` (`Should`), `F-35`, `F-36` (`Could`) |
| **Status SDD** | Szkic wstępny |
| **Moduły backendu** | `Bookings`, `Messaging` (zależy od `Rides`, `Wallet`) |
| **Powiązane wymagania FR** | `FR-30.1`–`FR-36.3` (23 wymagania, w tym 14 `Must`) |
| **Powiązane reguły BR** | `BR-08`, `BR-16`, `BR-21`, `BR-22`, `BR-26`–`BR-32`, `BR-34` |
| **Powiązane wymagania NF** | `NF-03.4`, `NF-05.4`, `NF-06.1`, `NF-10.1`–`NF-10.3`, `NF-10.5`, `NF-11.4`, `NF-12.3` |

---

## 2. Kontekst, cel i granice zakresu

### 2.1 Problem i wartość biznesowa
Zarządzanie cyklem życia rezerwacji (1–2 miejsca), zagwarantowanie braku podwójnych rezerwacji (overbookingu), kontrola ujawniania danych kontaktowych po potwierdzeniu oraz komunikacja w czasie rzeczywistym między kierowcą a pasażerem.

### 2.2 Aktorzy i role
| Aktor / Rola | Uprawnienie kontekstowe / rola globalna | Główne akcje |
| --- | --- | --- |
| Pasażer | `User` (uczestnik rezerwacji) | Rezerwacja 1–2 miejsc, anulowanie, czat, podgląd moich rezerwacji |
| Kierowca | `User` (kierowca przejazdu) | Akceptacja, odrzucenie, anulowanie z powodem, auto-akceptacja, czat |
| System | Zadanie w tle + SignalR | Wygaszanie `Pending` 1 h przed odjazdem, rozsyłanie zdarzeń na żywo |

### 2.3 W zakresie (In Scope)
- **MVP (`Must`):** `F-30` Rezerwacja miejsca, `F-31` Akceptacja/odrzucenie + wygasanie 1 h przed odjazdem, `F-32` Anulowanie (z powodem po stronie kierowcy i zliczaniem późnych anulowań < 2 h), `F-33` Moje rezerwacje (Nadchodzące/Historia + tryb offline po potwierdzeniu).
- **Po MVP:** `F-34` Powiadomienia push z kategoriami (`Should`), `F-35` Auto-akceptacja (`Could`), `F-36` Czat w czasie rzeczywistym (`Could`).

### 2.4 Poza zakresem (Out of Scope)
- Rezerwacje segmentowe na niezależnych odcinkach trasy (obowiązuje jedna wspólna pula miejsc przejazdu — `NF-10.1`).

---

## 3. User stories

- **`US-04.1` (`F-30`, `F-33`, `Must`):** Jako pasażer chcę zarezerwować 1–2 miejsca w przejeździe i widzieć moje rezerwacje (Nadchodzące/Historia), a po potwierdzeniu mieć dostęp offline do telefonu kierowcy i numeru rejestracyjnego pojazdu.
- **`US-04.2` (`F-31`, `Must`):** Jako kierowca chcę akceptować lub odrzucać oczekujące rezerwacje z gwarancją atomowego przydziału miejsca i blokady środków w portfelu pasażera, aby uniknąć nadkompletu w aucie.
- **`US-04.3` (`F-32`, `Must`):** Jako pasażer lub kierowca chcę móc anulować rezerwację (kierowca z podaniem powodu), aby zwolnić miejsce i środki przy zachowaniu rejestru późnych anulowań (< 2 h).
- **`US-04.4` (`F-34`, `Should`):** Jako użytkownik chcę otrzymywać powiadomienia o zdarzeniach rezerwacji, przypomnienie 1 h przed odjazdem oraz prośbę o ocenę i zarządzać ich kategoriami.
- **`US-04.5` (`F-35`, `Could`):** Jako kierowca chcę włączyć auto-akceptację (domyślnie lub per przejazd), aby potwierdzenia działy się automatycznie (o ile nie została wyłączona przez wysoki odsetek anulowań).
- **`US-04.6` (`F-36`, `Could`):** Jako kierowca lub pasażer z potwierdzoną rezerwacją chcę pisać na czacie na żywo od potwierdzenia do 24 h po zakończeniu przejazdu, aby ustalić szczegóły spotkania.

---

## 4. Wymagania funkcjonalne (FR) i specyfikacja EARS

- **Tworzenie rezerwacji (`FR-30.1`–`FR-30.5`, `BR-26`, `BR-27`, `NF-10.3`, `NF-11.4`):**
  - *Gdy* pasażer rezerwuje 1–2 miejsca (z kluczem idempotentności), system sprawdza saldo pasażera (bez blokowania środków) i tworzy rezerwację `Pending`.
  - *Jeśli* pasażer próbuje zarezerwować miejsce we własnym przejeździe, ma już aktywną rezerwację w tym przejeździe lub ≥ 2 równoległe `Pending` (±60 min), to system zwraca `409`.
- **Akceptacja, wygasanie i anulowanie (`FR-31.1`–`FR-32.3`, `BR-28`–`BR-31`, `NF-10.1`–`NF-10.3`):**
  - *Gdy* kierowca (lub auto-akceptacja) potwierdza rezerwację, system w jednej transakcji ACID (z `row_version`) zmniejsza `seats_available` i blokuje środki w `Wallet`.
  - *Jeśli* brakuje miejsc lub środków, to transakcja zawraca (`409 NO_SEATS_AVAILABLE` lub `INSUFFICIENT_FUNDS`).
  - *Jeśli* kierowca nie odpowie do 1 h przed odjazdem, zadanie w tle (co 5 min) zmienia status na `Expired`.
  - *Jeśli* kierowca anuluje rezerwację bez podania `reason`, to system odrzuca żądanie (`400`).

---

## 5. Reguły biznesowe, walidacja i przypadki brzegowe

| Scenariusz brzegowy / błąd | Reguła | Kod HTTP | Kod biznesowy (`code`) |
| --- | --- | --- | --- |
| Brak wystarczającej liczby wolnych miejsc | `BR-28` | `409` | `NO_SEATS_AVAILABLE` |
| Rezerwacja we własnym przejeździe | `BR-27` | `409` | `OWN_RIDE` |
| Druga aktywna rezerwacja w tym samym przejeździe | `BR-27` | `409` | `DUPLICATE_BOOKING` |
| Brak środków przy potwierdzeniu | `NF-10.3` | `409` | `INSUFFICIENT_FUNDS` |
| Niepoprawne przejście statusu rezerwacji | `BR-22` | `409` | `INVALID_STATUS_TRANSITION` |

```mermaid
stateDiagram-v2
    [*] --> Pending : POST /rides/{id}/bookings
    Pending --> Confirmed : Akceptacja / Auto-akceptacja (blokada środków)
    Pending --> Rejected : Odrzucenie przez kierowcę
    Pending --> Cancelled : Anulowanie
    Pending --> Expired : Brak decyzji ≤ 1 h przed odjazdem
    Confirmed --> Cancelled : Anulowanie (zwrot blokady + miejsca)
    Confirmed --> Completed : Zakończenie przejazdu (rozliczenie)
```

---

## 6. Wymagania niefunkcjonalne, bezpieczeństwo i prywatność (NFR / RODO)

- **Transakcyjność i współbieżność (`NF-10.1`–`NF-10.3`, `NF-10.5`):** `0` incydentów overbookingu; klucz idempotentności 24 h dla tworzenia rezerwacji; idempotentne wygaszanie co 5 min.
- **Czas rzeczywisty i offline (`NF-03.4`, `NF-12.3`):** SignalR p95 ≤ 1 s; bufor offline szczegółów potwierdzonej rezerwacji ≤ 500 ms.
- **Prywatność i retencja (`NF-05.4`, `NF-06.1`):** ujawnienie telefonu i numeru rejestracyjnego wyłącznie przy `Confirmed`; czat usuwany po 90 dniach (chyba że trwa postępowanie ze zgłoszenia `F-52`).
- **Anti-Fraud (`NF-11.4`):** > 40% anulowań w ciągu 7 dni (przy ≥ 5 rezerwacjach) tymczasowo wyłącza auto-akceptację.

---

## 7. Powiązania z architekturą, modelem danych i kontraktem API

- **Encje bazodanowe:** `bookings` (unikalny indeks częściowy `(ride_id, passenger_id) WHERE status IN ('Pending','Confirmed')`), `chat_messages`.
- **Zdarzenia i wywołania:** bezpośrednie wywołanie `Wallet` w transakcji przy `Confirmed`; zdarzenia `BookingConfirmed` (→ `Messaging`), `BookingCancelled`/`Rejected`/`Expired` (→ `Wallet`); SignalR `/hubs/realtime` (`bookingUpdated`, `messageReceived`).
- **Endpointy REST:** `POST/GET /rides/{id}/bookings`, `GET /me/bookings?scope=upcoming|history`, `GET /bookings/{id}`, `POST /bookings/{id}/confirm|reject|cancel`, `GET/POST /bookings/{id}/messages`.

---

## 8. Kryteria akceptacji (Given / When / Then)

- **`AC-04.1` (współbieżność):** Given przejazd z `seatsAvailable = 1` i 2 równoległe rezerwacje `Pending`, When przychodzą 2 jednoczesne żądania `confirm`, Then dokładnie jedno przechodzi do `Confirmed`, a drugie dostaje `409 NO_SEATS_AVAILABLE` (`0` overbookingu).
- **`AC-04.2`:** Given pasażer bez wystarczającego salda, When `POST /bookings/{id}/confirm`, Then `409 INSUFFICIENT_FUNDS`, status pozostaje `Pending`, a `seatsAvailable` się nie zmienia.
- **`AC-04.3`:** Given rezerwacja `Pending` na ≤ 1 h przed odjazdem, When zadanie wygaszania uruchomi się dwukrotnie, Then status zmienia się na `Expired` dokładnie raz.

---

## 9. Otwarte kwestie (`[NEEDS CLARIFICATION]`)

- `[NEEDS CLARIFICATION]` Czy wskaźnik późnych anulowań (`BR-30`) powinien być publicznie widoczny na profilu użytkownika, czy wyłącznie wewnętrznie dla blokady auto-akceptacji (`NF-11.4`) — z `PT2026SZRS-13`.

---

## 10. Bramka jakościowa specyfikacji (Checklista DoR przed `plan.md`)

- [ ] Wszystkie `FR` i `BR` modułu `E4` mają pokrycie w `US` oraz `AC`.
- [ ] Zdefiniowano testy współbieżności i idempotentności dla `Bookings`.
- [ ] Specyfikacja przeszła `Spec Review` na Pull Requeście.
