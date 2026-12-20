# Reguły generowania testów

Podstawa: `NF-09`, sekcja 8 konstytucji, C11 oraz [DoD](../kryteria-jakosci-dor-dod.md).

## Zasady

1. **Test powstaje przed kodem** i najpierw musi nie przechodzić z właściwego powodu (brak zachowania, a nie błąd kompilacji czy konfiguracji).
2. **Każde kryterium `GDY…` / `JEŻELI…` i każda reguła `BR` z zakresu** ma co najmniej jeden test automatyczny.
3. **Oczekiwany wynik bierz ze specyfikacji**, nie z tego, co zwraca kod.
4. Nie usuwaj, nie pomijaj (`Skip`, `.skip`) i nie osłabiaj testu, aby CI przeszło. Jeśli test jest sprzeczny ze specyfikacją, zatrzymaj się i zapytaj.
5. Testy są niezależne od kolejności, bieżącej daty i sieci. Czas i usługi zewnętrzne podstawiaj atrapą.
6. Dane testowe są fikcyjne.

## Poziomy

| Poziom | Narzędzie | Co sprawdza |
|---|---|---|
| Jednostkowe | xUnit | reguły `BR`, wyliczenia, przejścia statusów w `Services` |
| Integracyjne API | xUnit + prawdziwy PostgreSQL/PostGIS | kody odpowiedzi, kontrakt, uprawnienia, zapis w bazie |
| Komponentowe | Jest + React Native Testing Library | stany ekranu, mapowanie błędów na komunikaty |

Nie zastępuj PostgreSQL bazą w pamięci: nie sprawdzi zapytań przestrzennych, transakcji ani współbieżności.

## Obowiązkowe przypadki

| Gdy zmiana dotyczy | Sprawdź |
|---|---|
| dowolnego endpointu | sukces, `400`, `401` oraz `409` dla każdej reguły z zakresu |
| prywatnego zasobu | `403` dla obcego użytkownika |
| danych osobowych | brak pól wrażliwych przed `Confirmed` i ich obecność po `Confirmed` |
| puli miejsc lub portfela | równoległe żądania o ostatnie miejsce: dokładnie jedno kończy się sukcesem |
| portfela | pełne wycofanie transakcji po błędzie, brak ujemnego salda |
| zadania w tle lub klucza idempotentności | dwukrotne wykonanie daje ten sam wynik |
| reguły z limitem lub oknem czasu | wartość tuż przed granicą, na granicy i tuż za nią |

## Nazwy i śledzenie

- Backend: `Metoda_OczekiwanyWynik_Warunek`, np. `ConfirmAsync_ThrowsConflict_WhenNoSeats`.
- W teście wskaż wymaganie, np. `[Trait("Requirement", "BR-28")]`, a w Jest w nazwie: `US-30.1: …`.
- Nazwy testów muszą odpowiadać tabeli śledzenia w sekcji 11 planu. Gdy się zmieniają, zaktualizuj plan.
