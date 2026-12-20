# Reguły generowania kodu

Praktyczne rozwinięcie konstytucji (`.specify/memory/constitution.md`). W nawiasach podano jej zasady i punkty bramki Constitution Check.

## Backend (`src/backend/`)

- **Moduły (K-03, C2):** `Identity`, `Profiles`, `Rides`, `Search`, `Bookings`, `Messaging`, `Wallet`, `Rewards`, `Ratings`, `Moderation`, `Admin`. Do tabel zapisuje tylko moduł właścicielski. Inne moduły korzystają z jego serwisu lub zdarzenia. Wyjątki odczytowe wymienia K-03.
- **Warstwy (K-04, C3):** kontroler przyjmuje żądanie i wywołuje serwis, serwis zawiera reguły, repozytorium / EF Core sięga do bazy. Kontroler nie zwraca encji, tylko DTO.
- **Usługi zewnętrzne (K-04, C12):** mapy, pliki, Google, push, e-mail i SMS tylko za interfejsem z atrapą.
- **Transakcje (K-05, C8):** pula miejsc i portfel zmieniają się w jednej transakcji z kontrolą `row_version`. Przed wdrożeniem `Wallet` akceptacja rezerwacji używa abstrakcyjnego portu.
- **Idempotentność (C8, C9):** tworzenie rezerwacji, zasilenie portfela i wymiana punktów wymagają klucza idempotentności. Zadanie w tle uruchomione dwa razy daje ten sam wynik.
- **Parametry (C10):** stawki, promienie, limity nagród i obszar działania pochodzą z `system_settings`, nie ze stałych w kodzie.
- **Baza:** tabele i kolumny w `snake_case`, enumy jako tekst, kolumny `id`, `created_at`, `updated_at`. Zmiana schematu tylko migracją EF Core, w tym samym PR co kod.

## Kontrakt API (C4, C5)

- Ścieżki `/api/v1`, zasoby w liczbie mnogiej, akcje jako `POST /bookings/{id}/confirm`, pola w `camelCase`.
- Najpierw zmiana w `contracts/openapi.yaml`, potem kod, potem wygenerowanie klienta.
- Błędy w formacie Problem Details (RFC 9457): `code` po angielsku, `title` i `detail` po polsku, bez śladów stosu.
- Kody: `400` walidacja, `401` brak tokena, `403` brak uprawnień, `404` brak lub ukryty zasób, `409` reguła biznesowa, `429` limit. Nie używamy `422`.
- Kwoty: `{ "amountMinor": 1250, "currency": "PLN" }`, nigdy `float`, `double` ani kwota w złotych.
- Daty w UTC (ISO 8601), punkty jako `{ "lat", "lng" }`.

## Aplikacja (`src/mobile/`)

- Klient tylko prezentuje dane i zbiera wejście (K-02, C1). Ukrycie przycisku nie zastępuje kontroli w backendzie.
- Typy i wywołania API pochodzą z klienta generowanego z `openapi.yaml`. Nie dubluj ich ręcznie.
- Teksty w zasobach i18n, nie w komponentach. Błędy mapuj po polu `code`.
- Każdy ekran obsługuje ładowanie, brak danych, błąd, tryb jasny i ciemny oraz czytnik ekranu. Cel dotykowy co najmniej 44 × 44 (C13).
- Tokeny tylko w `expo-secure-store`.

## Bezpieczeństwo i RODO (C6, C7)

- Każda operacja na prywatnym zasobie sprawdza w serwisie, czy użytkownik jest właścicielem lub uczestnikiem. W przeciwnym razie `403`.
- Przed `Confirmed` backend nie zwraca telefonu, e-maila, numeru rejestracyjnego ani dokładnych adresów i współrzędnych. Dopuszczalny jest obszar o promieniu co najmniej 300 m.
- Logi bez danych osobowych, haseł i tokenów. Loguj identyfikatory UUID.
- Nowe pole z danymi osobowymi wymaga w planie opisu: po co jest, kto je widzi, kiedy znika i jak jest anonimizowane.
- Usunięcie konta to anonimizacja, nie skasowanie historii przejazdów i rozliczeń.
- Statystyki dla miasta tylko zbiorcze, z progiem `k ≥ 10`.
- Komunikaty logowania i resetu hasła nie zdradzają, czy e-mail istnieje.
- Dane w testach, przykładach i seedach są fikcyjne.

## Styl

- Kod ma być prosty i czytelny bez komentarzy opisujących oczywiste linie.
- Zmieniaj tylko to, czego wymaga zadanie. Nie refaktoruj przy okazji.
- Nowa zależność wymaga uzasadnienia w PR, a kluczowa technologia – ADR (C14).
