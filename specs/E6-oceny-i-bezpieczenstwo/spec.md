# Specyfikacja modułu E6: Oceny i bezpieczeństwo

## 1. Metadane

| Pole | Wartość |
| --- | --- |
| **ID modułu** | `E6` (`F-50`–`F-54`) |
| **Epik w Jirze** | Do podpięcia po utworzeniu epików `E1`–`E6` |
| **Zadanie źródłowe** | [PT2026SZRS-12](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-12) |
| **Priorytet (MoSCoW)** | MVP: `F-50`, `F-51` (`Must`) · Kolejne etapy: `F-52` (`Should`), `F-53`, `F-54` (`Could`) |
| **Status SDD** | Szkic wstępny |
| **Moduły backendu** | `Ratings`, `Moderation` (zależy od `Bookings`, `Profiles`) |
| **Powiązane wymagania FR** | `FR-50.1`–`FR-54.2` (15 wymagań, w tym 7 `Must`) |
| **Powiązane reguły BR** | `BR-10`, `BR-38`–`BR-41` |
| **Powiązane wymagania NF** | `NF-01.2`, `NF-04.4`, `NF-05.4`, `NF-06.3`, `NF-10.4`, `NF-11.1`, `NF-11.5`, `NF-12.4` |

---

## 2. Kontekst, cel i granice zakresu

### 2.1 Problem i wartość biznesowa
Budowanie wzajemnego zaufania i bezpieczeństwa użytkowników poprzez dwustronne oceny po zakończonych przejazdach, rozdzielenie reputacji kierowcy i pasażera, zgłaszanie nadużyć, blokowanie użytkowników, moderację oraz udostępnianie szczegółów kursu zaufanej osobie (szczególnie ważne dla persony Kingi).

### 2.2 Aktorzy i role
| Aktor / Rola | Uprawnienie kontekstowe / rola globalna | Główne akcje |
| --- | --- | --- |
| Pasażer / Kierowca | `User` (uczestnik przejazdu `Completed`) | Wystawianie/edycja oceny, zgłaszanie nadużyć, blokowanie innych osób, udostępnianie przejazdu |
| Administrator | `Admin` (panel web) | Przegląd zgłoszeń, ukrywanie opinii, ostrzeżenia, blokowanie kont |

### 2.3 W zakresie (In Scope)
- **MVP (`Must`):** `F-50` Ocena po przejeździe (14 dni na wystawienie, 24 h na edycję, komentarz ≤ 500 znaków), `F-51` Reputacja na profilu (osobno kierowca i pasażer, oznaczenie „Nowy użytkownik” przy braku ocen).
- **Po MVP:** `F-52` Zgłaszanie nadużyć i blokowanie użytkownika (`Should`), `F-53` Moderacja w panelu web (`Could`), `F-54` Udostępnianie przejazdu zaufanej osobie (`Could`).

### 2.4 Poza zakresem (Out of Scope)
- Śledzenie GPS na żywo w linku udostępniania przejazdu (`NF-06.3`).

---

## 3. User stories

- **`US-06.1` (`F-50`, `F-51`, `Must`):** Jako kierowca i pasażer chcę wystawić ocenę (1–5 + opcjonalny komentarz do 500 znaków) po zrealizowanym przejeździe oraz widzieć na profilu rozdzieloną reputację kierowcy i pasażera, aby podejmować bezpieczne decyzje.
- **`US-06.2` (`F-52`, `Should`):** Jako użytkownik chcę zgłosić nadużycie oraz zablokować inną osobę (tak, aby nie widziała moich przejazdów), aby chronić swój komfort i bezpieczeństwo.
- **`US-06.3` (`F-53`, `Could`):** Jako administrator chcę przeglądać zgłoszenia (`Nowe`, `W trakcie`, `Zamknięte`), ukrywać obraźliwe opinie, wysyłać ostrzeżenia i blokować konta z pełnym rejestrem audytowym.
- **`US-06.4` (`F-54`, `Could`):** Jako pasażer chcę wygenerować jednorazowy link ze szczegółami mojego przejazdu (kierowca, pojazd, trasa, ETA) wygasający po jego zakończeniu, aby poinformować bliską osobę.

---

## 4. Wymagania funkcjonalne (FR) i specyfikacja EARS

- **Oceny i reputacja (`FR-50.1`–`FR-51.3`, `BR-38`, `BR-39`):**
  - *Jeśli* rezerwacja nie ma statusu `Completed` lub minęło ponad 14 dni od zakończenia przejazdu, to system blokuje wystawienie oceny (`409 RATING_WINDOW_CLOSED`).
  - *Gdy* użytkownik edytuje ocenę w ciągu 24 h od wystawienia, system zapisuje zmianę; po 24 h odrzuca edycję (`409`).
  - *System zawsze* wylicza średnią z dokładnością do 1 miejsca po przecinku osobno dla roli kierowcy i pasażera (brak ocen → „Nowy użytkownik”).
- **Zgłoszenia, blokady i udostępnianie (`FR-52.1`–`FR-54.2`, `BR-10`, `BR-40`, `BR-41`, `NF-11.5`):**
  - *Gdy* użytkownik lub oferta otrzyma ≥ 3 niezależne zgłoszenia w oknie 24 h, system automatycznie ukrywa ogłoszenie z wyszukiwania i przekazuje sprawę do priorytetowej kolejki moderacji.
  - *Gdy* przejazd kończy się lub zostaje anulowany, system unieważnia powiązane `share_links` (≤ 15 min).

---

## 5. Reguły biznesowe, walidacja i przypadki brzegowe

| Scenariusz brzegowy / błąd | Reguła | Kod HTTP | Kod biznesowy (`code`) |
| --- | --- | --- | --- |
| Próba oceny po upływie 14 dni lub przed zakończeniem przejazdu | `BR-38` | `409` | `RATING_WINDOW_CLOSED` |
| Druga ocena tej samej osoby za ten sam przejazd | `BR-38` | `409` | `DUPLICATE_RATING` |
| Próba edycji oceny po 24 h | `BR-38` | `409` | `RATING_EDIT_WINDOW_CLOSED` |
| Wygasły token udostępniania przejazdu | `BR-41` | `404` / `410` | `SHARE_LINK_EXPIRED` |

---

## 6. Wymagania niefunkcjonalne, bezpieczeństwo i prywatność (NFR / RODO)

- **Bezpieczeństwo i prywatność (`NF-06.3`, `NF-12.4`):** token `share_links` o entropii ≥ 128 bitów bez GPS live; niemodyfikowalny dziennik audytowy akcji moderacyjnych przechowywany przez 12 miesięcy.
- **Retencja (`NF-05.4`):** konwersacje czatu powiązane ze zgłoszeniem są zabezpieczane przed automatycznym usunięciem po 90 dniach do czasu zamknięcia sprawy.

---

## 7. Powiązania z architekturą, modelem danych i kontraktem API

- **Encje bazodanowe:** `ratings`, `reports`, `user_blocks`, `share_links`.
- **Zdarzenia domenowe:** publikuje `RatingSubmitted` (→ `Rewards`), `UserBlocked` (→ `Rides`, `Bookings`).
- **Endpointy REST:** `POST /bookings/{id}/ratings`, `PUT /ratings/{id}`, `GET /users/{id}/ratings`, `POST /reports`, `POST /me/blocks`, `DELETE /me/blocks/{userId}`, `POST /bookings/{id}/share-links`, `GET /share/{token}` (publiczny), `GET /admin/reports`, `POST /admin/reports/{id}/resolve`, `POST /admin/ratings/{id}/hide`.

---

## 8. Kryteria akceptacji (Given / When / Then)

- **`AC-06.1`:** Given rezerwacja `Completed` sprzed 15 dni, When `POST /bookings/{id}/ratings`, Then `409 RATING_WINDOW_CLOSED`.
- **`AC-06.2`:** Given wystawiona ocena, When autor wywołuje `PUT /ratings/{id}` po 25 h, Then `409 Conflict`.
- **`AC-06.3`:** Given oferta otrzymuje 3 niezależne zgłoszenia w ciągu 24 h, When zapisuje się 3. zgłoszenie, Then oferta znika z `GET /rides/search`, a sprawa trafia do priorytetowej kolejki moderacji.
- **`AC-06.4`:** Given przejazd o statusie `Completed`, When odpytano `GET /share/{token}` po wygaszeniu tokenu, Then odpowiedź odmawia dostępu bez ujawniania danych trasy.

---

## 9. Otwarte kwestie (`[NEEDS CLARIFICATION]`)

- `[NEEDS CLARIFICATION]` Potwierdzenie, czy opinia ukryta przez moderatora (`hidden_at != null`) jest wyłączana z wyliczania średniej oceny na profilu użytkownika.

---

## 10. Bramka jakościowa specyfikacji (Checklista DoR przed `plan.md`)

- [ ] Wszystkie `FR` i `BR` modułu `E6` mają pokrycie w `US` oraz `AC`.
- [ ] Potwierdzono reguły bezpieczeństwa tokena `share_links` i dziennika audytowego.
- [ ] Specyfikacja przeszła `Spec Review` na Pull Requeście.
