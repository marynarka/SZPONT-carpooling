# Specyfikacja modułu E1: Konta i profile

## 1. Metadane

| Pole | Wartość |
| --- | --- |
| **ID modułu** | `E1` (`F-01`–`F-06`) |
| **Epik w Jirze** | Do podpięcia po utworzeniu epików `E1`–`E6` |
| **Zadanie źródłowe** | [PT2026SZRS-12](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-12) |
| **Priorytet (MoSCoW)** | MVP: `F-01`, `F-03`, `F-04` (`Must`) · Kolejne etapy: `F-02`, `F-05` (`Should`), `F-06` (`Could`) |
| **Status SDD** | Szkic wstępny |
| **Moduły backendu** | `Identity`, `Profiles` (+ `Admin` dla `F-06`) |
| **Powiązane wymagania FR** | `FR-01.1`–`FR-06.3` (23 wymagania, w tym 15 `Must`) |
| **Powiązane reguły BR** | `BR-01`–`BR-12`, `BR-21` |
| **Powiązane wymagania NF** | `NF-01`, `NF-02`, `NF-04`, `NF-05.2`–`NF-05.4`, `NF-06.1`, `NF-11.3`, `NF-11.4` |

---

## 2. Kontekst, cel i granice zakresu

### 2.1 Problem i wartość biznesowa
Zapewnienie bezpiecznego zakładania konta, uwierzytelniania (jedno konto dla roli kierowcy i pasażera), zarządzania profilem i pojazdami oraz mechanizmów weryfikacji i administracji budujących zaufanie między nieznajomymi (persony: Karol, Kinga, Tomasz).

### 2.2 Aktorzy i role
| Aktor / Rola | Uprawnienie kontekstowe / rola globalna | Główne akcje |
| --- | --- | --- |
| Niezalogowany użytkownik | Brak sesji | Rejestracja, logowanie, reset hasła, logowanie Google |
| Użytkownik | `User` | Edycja profilu, podgląd cudzego profilu, weryfikacja, usunięcie konta |
| Kierowca | `User` (właściciel pojazdu) | Dodawanie, edycja i usuwanie własnych pojazdów |
| Administrator | `Admin` | Wyszukiwanie użytkowników, blokowanie i odblokowywanie kont (`F-06`) |

### 2.3 W zakresie (In Scope)
- **MVP (`Must`):** `F-01` Rejestracja i logowanie (e-mail + hasło, reset hasła), `F-03` Profil użytkownika (edycja, walidacja zdjęcia, podgląd cudzego profilu z ukrywaniem kontaktu, usunięcie/anonimizacja konta), `F-04` Pojazdy kierowcy (1–8 miejsc, blokada usunięcia przy nadchodzących przejazdach).
- **Po MVP:** `F-02` Logowanie przez Google (`Should`), `F-05` Weryfikacja konta e-mail/SMS (`Should`), `F-06` Administracja użytkownikami w panelu web (`Could`).

### 2.4 Poza zakresem (Out of Scope)
- Oddzielne konta dla kierowcy i pasażera, weryfikacja dokumentów tożsamości/prawa jazdy w rejestrach państwowych.

---

## 3. User stories

- **`US-01.1` (`F-01`, `Must`):** Jako niezalogowany użytkownik chcę zarejestrować konto (imię, e-mail, hasło, akceptacja regulaminu i RODO), zalogować się, wylogować oraz zresetować hasło, aby bezpiecznie korzystać z aplikacji.
- **`US-01.2` (`F-03`, `Must`):** Jako użytkownik chcę uzupełnić profil (zdjęcie, opis, telefon) i przeglądać profile innych bez ujawniania wrażliwych danych kontaktowych przed potwierdzeniem rezerwacji, aby budować zaufanie przy zachowaniu prywatności.
- **`US-01.3` (`F-03`, `Must`):** Jako użytkownik chcę trwale usunąć konto (anonimizacja danych osobowych i anulowanie nadchodzących aktywności, o ile żaden przejazd nie trwa), aby realizować prawo do bycia zapomnianym (Art. 17 RODO).
- **`US-01.4` (`F-04`, `Must`):** Jako kierowca chcę zarządzać moimi pojazdami (1–8 miejsc), z blokadą usunięcia pojazdu przypisanego do nadchodzących przejazdów, aby móc publikować przejazdy.
- **`US-01.5` (`F-02`, `Should`):** Jako niezalogowany użytkownik chcę zalogować się kontem Google, aby szybciej rozpocząć korzystanie z aplikacji.
- **`US-01.6` (`F-05`, `Should`):** Jako użytkownik chcę potwierdzić e-mail i numer telefonu, aby uzyskać oznaczenie „zweryfikowany” i móc odbierać nagrody miejskie.
- **`US-01.7` (`F-06`, `Could`):** Jako administrator chcę wyszukiwać użytkowników oraz blokować/odblokowywać konta w panelu web, aby dbać o bezpieczeństwo platformy.

---

## 4. Wymagania funkcjonalne (FR) i specyfikacja EARS

- **Rejestracja i sesje (`FR-01.1`–`FR-01.6`, `FR-02.1`–`FR-02.3`, `BR-01`–`BR-05`):**
  - *Gdy* niezalogowany użytkownik przesyła poprawne imię, unikalny e-mail, hasło (min. 8 znaków, w tym cyfra) oraz zgody `Terms` i `Gdpr`, system tworzy konto, zapisuje zgody z wersją i czasem UTC oraz wydaje parę tokenów JWT + refresh.
  - *Jeśli* e-mail już istnieje, to system zwraca `409 EMAIL_TAKEN` i nie tworzy konta.
  - *Jeśli* podano niepoprawne dane logowania, to system zwraca ogólny komunikat `401 INVALID_CREDENTIALS` bez wskazywania błędnego pola; po 5 błędnych próbach w ciągu 15 min zwraca `429 Too Many Requests`.
  - *Gdy* użytkownik żąda resetu hasła, system wysyła link ważny 1 h i zwraca `204` niezależnie od tego, czy konto istnieje.
- **Profil i usunięcie konta (`FR-03.1`–`FR-03.6`, `BR-07`–`BR-09`):**
  - *Gdy* użytkownik aktualizuje profil, system waliduje zdjęcie (JPG/PNG, maks. 5 MB) oraz opis (maks. 300 znaków).
  - *Dopóki* między użytkownikami nie istnieje rezerwacja w statusie `Confirmed`, system wycina numer telefonu i adres e-mail z odpowiedzi profilu.
  - *Jeśli* użytkownik ma przejazd w statusie `InProgress`, to system blokuje usunięcie konta (`409`); w przeciwnym razie anuluje nadchodzące przejazdy/rezerwacje, publikuje `AccountDeleted` i anonimizuje dane w ≤ 72 h.
- **Pojazdy i weryfikacja (`FR-04.1`–`FR-06.3`, `BR-06`, `BR-10`–`BR-12`, `BR-21`):**
  - *Jeśli* kierowca próbuje usunąć pojazd przypisany do nadchodzących przejazdów, to system blokuje operację (`409`) i zwraca listę tych przejazdów.
  - *Gdy* administrator blokuje konto (`FR-06.2`), system unieważnia aktywne sesje w ≤ 2 s i anuluje nadchodzące przejazdy/rezerwacje z powiadomieniem drugiej strony.

---

## 5. Reguły biznesowe, walidacja i przypadki brzegowe

| Scenariusz brzegowy / błąd | Reguła | Kod HTTP | Kod biznesowy (`code`) |
| --- | --- | --- | --- |
| Rejestracja na istniejący e-mail | `BR-02` | `409` | `EMAIL_TAKEN` |
| Błędny e-mail lub hasło | `BR-04` | `401` | `INVALID_CREDENTIALS` |
| Logowanie na zablokowane konto | `BR-10` | `403` | `ACCOUNT_BLOCKED` |
| Przekroczenie 5 prób logowania / 15 min lub 3 kodów SMS / 1 h | `NF-04.5`, `BR-06` | `429` | `RATE_LIMIT_EXCEEDED` |
| Usunięcie pojazdu przypisanego do nadchodzącego przejazdu | `BR-12` | `409` | `VEHICLE_IN_USE` |

---

## 6. Wymagania niefunkcjonalne, bezpieczeństwo i prywatność (NFR / RODO)

- **Bezpieczeństwo (`NF-04`):** JWT (TTL ≤ 15 min, podpis asymetryczny), rotacja `refresh_tokens` (hash w bazie, wykrycie ponownego użycia unieważnia sesję), bezpieczny magazyn w mobile (`expo-secure-store`) i `HttpOnly`/`Secure`/`SameSite=Strict` w panelu web; natychmiastowe unieważnienie sesji ≤ 2 s.
- **RODO (`NF-05.2`–`NF-05.4`):** nieodwracalna anonimizacja przy usunięciu konta (≤ 72 h), rejestr zgód z wersją i UTC, usuwanie zdjęć weryfikacyjnych w ≤ 24 h od zakończenia weryfikacji.
- **Anti-Fraud (`NF-11.4`):** 1 numer telefonu i 1 numer rejestracyjny aktywnie przypisane maks. do 1 konta; limit ≤ 3 rejestracje kont z urządzenia/IP w 24 h.

---

## 7. Powiązania z architekturą, modelem danych i kontraktem API

- **Encje bazodanowe:** `users`, `refresh_tokens`, `consents`, `one_time_tokens`, `vehicles`.
- **Zdarzenia domenowe:** publikuje `AccountDeleted`, `UserBlocked` (subskrybują `Rides`, `Bookings`).
- **Endpointy REST:** `/auth/register`, `/auth/login`, `/auth/google`, `/auth/refresh`, `/auth/logout`, `/auth/password/forgot`, `/auth/password/reset`, `/auth/email/verify`, `/auth/email/resend`, `GET/PUT /me`, `PUT /me/photo`, `DELETE /me`, `GET /users/{id}`, `GET/POST/PUT/DELETE /me/vehicles`, `PUT /me/settings`, `GET /admin/users`, `POST /admin/users/{id}/block|unblock`.

---

## 8. Kryteria akceptacji (Given / When / Then)

- **`AC-01.1`:** Given brak konta dla `jan@example.com`, When `POST /auth/register` z poprawnym hasłem i zgodami `Terms`/`Gdpr`, Then `201 Created`, para tokenów i zapis w `consents`.
- **`AC-01.2`:** Given brak potwierdzonej rezerwacji między użytkownikami A i B, When A wywołuje `GET /users/{B}`, Then odpowiedź nie zawiera `phone`, `email` ani `plateNumber`.
- **`AC-01.3`:** Given pojazd przypisany do przejazdu `Scheduled`, When kierowca wywołuje `DELETE /me/vehicles/{id}`, Then `409 Conflict` wraz z listą blokujących przejazdów.

---

## 9. Otwarte kwestie (`[NEEDS CLARIFICATION]`)

- `[NEEDS CLARIFICATION]` Wybór dostawcy i sposobu wysyłki e-maili (reset hasła, potwierdzenie adresu — z `PT2026SZRS-11`).
- `[NEEDS CLARIFICATION]` Czy weryfikacja numeru telefonu przez SMS (`FR-05.2`) pozostaje w zakresie wdrożenia i od jakiego zdarzenia jest wymagana (np. pierwsza publikacja przejazdu lub odbiór nagrody — z `PT2026SZRS-11` i `Model biznesowy FN-01.3`).
- `[NEEDS CLARIFICATION]` Czy wprowadzamy opcjonalną weryfikację domen uczelnianych/firmowych na starcie projektu (z `PT2026SZRS-13`).

---

## 10. Bramka jakościowa specyfikacji (Checklista DoR przed `plan.md`)

- [ ] Wszystkie `FR` i `BR` modułu `E1` mają pokrycie w `US` oraz `AC`.
- [ ] Rozstrzygnięto otwarte kwestie krytyczne dla schematu bazy i API.
- [ ] Specyfikacja przeszła `Spec Review` na Pull Requeście.
