# Specyfikacja modułu E5: Rozliczenia i benefity miejskie

## 1. Metadane

| Pole | Wartość |
| --- | --- |
| **ID modułu** | `E5` (`F-40`–`F-47`) |
| **Epik w Jirze** | Do podpięcia po utworzeniu epików `E1`–`E6` |
| **Zadanie źródłowe** | [PT2026SZRS-12](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-12) |
| **Priorytet (MoSCoW)** | MVP: `F-40` (`Must`) · Kolejne etapy: `F-41`–`F-44` (`Should`), `F-45`, `F-46` (`Could`) · Poza zakresem: `F-47` (`Won't`) |
| **Status SDD** | Szkic wstępny |
| **Moduły backendu** | `Wallet`, `Rewards`, `Admin` |
| **Powiązane wymagania FR** | `FR-40.1`–`FR-47.1` (23 wymagania, w tym 5 `Must`) |
| **Powiązane reguły BR** | `BR-14`, `BR-35`–`BR-37` |
| **Powiązane wymagania NF** | `NF-01.2`, `NF-02.3`, `NF-05.1`, `NF-10.3`–`NF-10.5`, `NF-11.1`–`NF-11.3` |

---

## 2. Kontekst, cel i granice zakresu

### 2.1 Problem i wartość biznesowa
Realizacja niezarobkowego podziału kosztów w wirtualnej walucie (grosze) oraz programu miejskich benefitów dla kierowców (punkty za podwożenie, katalog nagród, panel statystyk dla Urzędu Miasta — persona Anna).

### 2.2 Aktorzy i role
| Aktor / Rola | Uprawnienie kontekstowe / rola globalna | Główne akcje |
| --- | --- | --- |
| Pasażer / Kierowca | `User` | Podgląd kosztu, portfel (doładowanie symulowane, historia), zdobywanie i wymiana punktów |
| Przedstawiciel miasta | `CityRepresentative` (panel web) | Zarządzanie katalogiem nagród, weryfikacja kodów QR, podgląd statystyk zbiorczych |
| Administrator | `Admin` (panel web) | Konfiguracja stawki za km, zarządzanie katalogiem nagród |

### 2.3 W zakresie (In Scope)
- **MVP (`Must`):** `F-40` Wyliczenie kosztu (wzór z `BR-14`, stawka za km konfigurowalna przez administratora, komunikat o dzieleniu kosztów).
- **Po MVP:** `F-41` Portfel wirtualny, `F-42` Automatyczne rozliczenie, `F-43` Historia transakcji, `F-44` Punkty za podwożenie (`Should`), `F-45` Nagrody miejskie i kody QR (`Could`), `F-46` Panel miasta ze statystykami zbiorczymi (`Could`).

### 2.4 Poza zakresem (Out of Scope)
- `F-47` Płatności rzeczywiste (Stripe/karty/BLIK) oraz wypłaty na rachunek bankowy (`Won't`).

---

## 3. User stories

- **`US-05.1` (`F-40`, `Must`):** Jako system i kierowca chcę automatycznie wyliczać sugerowaną cenę za miejsce (`dystans * stawka / (miejsca + 1)` zaokrąglone do 0,50 zł, proporcjonalnie przy dopasowaniu „po drodze”) z jasną informacją, że to podział kosztów, aby zachować niezarobkowy charakter przejazdów.
- **`US-05.2` (`F-41`, `F-42`, `F-43`, `Should`):** Jako pasażer i kierowca chcę doładowywać wirtualny portfel (symulacja), mieć atomowo blokowane/przekazywane/zwalniane środki oraz przeglądać historię transakcji po miesiącu.
- **`US-05.3` (`F-44`, `F-45`, `Should`/`Could`):** Jako zweryfikowany kierowca chcę otrzymywać punkty za zakończone i ocenione przejazdy i wymieniać je na kody QR nagród miejskich (np. BKM, SPP, P+R).
- **`US-05.4` (`F-45`, `F-46`, `Could`):** Jako przedstawiciel miasta chcę w panelu web zarządzać katalogiem nagród, weryfikować/zużywać kody QR oraz oglądać zagregowane statystyki (z `k-anonimowością` `k ≥ 10`) bez danych osobowych.

---

## 4. Wymagania funkcjonalne (FR) i specyfikacja EARS

- **Wyliczenie kosztu i portfel (`FR-40.1`–`FR-43.2`, `BR-14`, `BR-35`, `NF-02.3`, `NF-10.3`):**
  - *System zawsze* przechowuje i przesyła kwoty jako liczby całkowite w groszach (`int`) oraz wymusza `balance_minor >= 0`, `blocked_minor >= 0`, `blocked_minor <= balance_minor`.
  - *Gdy* rezerwacja przechodzi w `Confirmed`, system blokuje kwotę w portfelu pasażera; przy `Cancelled`/`Rejected`/`Expired` zwalnia blokadę; przy `RideCompleted` przekazuje kwotę kierowcy i dopisuje wpisy w `wallet_transactions` w jednej transakcji ACID.
- **Punkty i panel miasta (`FR-44.1`–`FR-46.2`, `BR-36`, `BR-37`, `NF-05.1`, `NF-10.4`, `NF-11.2`, `NF-11.3`):**
  - *Gdy* przejazd ma status `Completed` i otrzyma pierwszą ocenę pasażera w ciągu 14 dni, system atomowo nalicza kierowcy `km × liczba_pasażerów` z uwzględnieniem limitów anty-fraud (≤ 4/dobę; ≤ 2/dobę i ≤ 10/tydzień w tej samej parze).
  - *Jeśli* kierowca nie jest zweryfikowany (`F-05`), to system odmawia wymiany punktów na nagrodę (`403`).
  - *System zawsze* zwraca w panelu miasta wyłącznie dane zagregowane spełniające `k ≥ 10`.

---

## 5. Reguły biznesowe, walidacja i przypadki brzegowe

| Scenariusz brzegowy / błąd | Reguła | Kod HTTP | Kod biznesowy (`code`) |
| --- | --- | --- | --- |
| Niewystarczające saldo w portfelu | `BR-35` | `409` | `INSUFFICIENT_FUNDS` |
| Ponowne użycie kodu nagrody miejskiej | `F-45` | `409` | `REDEMPTION_ALREADY_USED` |
| Próba odbioru nagrody przez niezweryfikowane konto | `NF-11.3` | `403` | `VERIFICATION_REQUIRED` |

---

## 6. Wymagania niefunkcjonalne, bezpieczeństwo i prywatność (NFR / RODO)

- **ACID i idempotentność (`NF-10.3`–`NF-10.5`):** append-only dziennik `wallet_transactions`; klucze idempotentności (TTL 24 h) dla `top-ups` i `redemptions`.
- **RODO (`NF-05.1`):** `k-anonimowość` (`k ≥ 10`) w raportach panelu miasta; brak danych osobowych w `GET /city/stats`.
- **Anti-Fraud (`NF-11.1`–`NF-11.3`):** naliczanie punktów bez ciągłego GPS wyłącznie po ocenie; dzienne/tygodniowe limity par kierowca–pasażer.

---

## 7. Powiązania z architekturą, modelem danych i kontraktem API

- **Encje bazodanowe:** `wallets`, `wallet_transactions`, `points_entries`, `rewards`, `reward_redemptions`, `system_settings`.
- **Zdarzenia domenowe:** subskrybuje `RideCompleted` (rozliczenie), `BookingCancelled`/`Rejected`/`Expired` (zwolnienie blokady), `RatingSubmitted` (naliczenie punktów).
- **Endpointy REST:** `GET /me/wallet`, `POST /me/wallet/top-ups`, `GET /me/wallet/transactions`, `GET /me/points`, `GET /rewards`, `POST /rewards/{id}/redemptions`, `GET /me/redemptions`, `POST/PUT /admin/rewards`, `GET/POST /city/redemptions/{code}/use`, `GET /city/stats`, `GET/PUT /admin/settings`.

---

## 8. Kryteria akceptacji (Given / When / Then)

- **`AC-05.1`:** Given trasa 12 km, 3 wolne miejsca i stawka 70 gr/km, When `POST /routes/preview`, Then cena sugerowana wynosi `200` gr (`2,00 zł`), a maks. dozwolona `+20%` wynosi `240` gr.
- **`AC-05.2`:** Given przejazd `Completed` bez oceny pasażera, When sprawdzany jest stan punktów, Then punkty nie są jeszcze naliczone aż do wystawienia pierwszej oceny w ciągu 14 dni.
- **`AC-05.3`:** Given kod nagrody z `used_at != null`, When `POST /city/redemptions/{code}/use`, Then `409 REDEMPTION_ALREADY_USED`.
- **`AC-05.4`:** Given korytarz z < 10 przejazdami w okresie, When `GET /city/stats`, Then dane są łączone w szersze agregaty spełniające `k ≥ 10` bez PII.

---

## 9. Otwarte kwestie (`[NEEDS CLARIFICATION]`)

- `[NEEDS CLARIFICATION]` Czy saldo punktów i średnią ocen przechowujemy jako cache w `users`, czy liczymy z tabel źródłowych (z `Model danych` sekcja 4).
- `[NEEDS CLARIFICATION]` Docelowy zestaw przykładowych benefitów miejskich dla Białegostoku w wersji demo panelu miasta (z `PT2026SZRS-13`).

---

## 10. Bramka jakościowa specyfikacji (Checklista DoR przed `plan.md`)

- [ ] Wszystkie `FR` i `BR` modułu `E5` mają pokrycie w `US` oraz `AC`.
- [ ] Potwierdzono brak rzeczywistych płatności (`F-47 Won't`) oraz operacje na groszach (`int`).
- [ ] Specyfikacja przeszła `Spec Review` na Pull Requeście.
