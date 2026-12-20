# Etap 4: Implement

**Wejście:** numer funkcji `F-<nn>` i zakres: jedna historyjka `US-<nn>.<i>` lub zadania `T###`.
**Wynik:** kod i testy w `src/`, w razie potrzeby zmiana `contracts/openapi.yaml`.

## Bramka wejścia

1. Specyfikacja ma status `Zatwierdzona` lub `W realizacji` i nie zawiera `[?]`.
2. Plan i lista zadań są zatwierdzone i są na `main`.
3. Zadania, od których zależy zakres, są odhaczone.
4. Bieżąca gałąź to `feat/…` lub `fix/…`, nie `main`.

Jeżeli coś się nie zgadza, **zatrzymaj się** i wypisz braki. Jeżeli nie podano zakresu, zaproponuj pierwszą niezrobioną historyjkę i zapytaj.

## Kroki

1. Przeczytaj pliki z sekcji 2 `AGENTS.md`, [reguły kodu](reguly-kodu.md) i [reguły testów](reguly-testow.md).
2. Wykonuj zadania `T###` po kolei, tylko z podanego zakresu.
3. Najpierw testy. Uruchom je i potwierdź, że nie przechodzą z właściwego powodu.
4. Napisz najprostszy kod, który spełnia kryteria. Uruchom testy ponownie.
5. Przy zmianie API: `contracts/openapi.yaml`, kod, wygenerowany klient – razem.
6. Odhacz `T###` w `….tasks.md` dopiero po przejściu testów.
7. Gdy kod wymaga innej specyfikacji lub planu, **przerwij** i opisz różnicę. Nie dopasowuj wymagań do kodu.

## Koniec

- [ ] build i wszystkie testy przechodzą (podaj polecenia i wynik)
- [ ] Constitution Check `C1`–`C14` sprawdzony na gotowym kodzie
- [ ] brak sekretów i danych osobowych w kodzie, testach i logach
- [ ] w zmianach nie ma plików spoza zakresu

Zakończ raportem z sekcji 8 `AGENTS.md`. Dalej jest PR z szablonem `implementation.md`.
