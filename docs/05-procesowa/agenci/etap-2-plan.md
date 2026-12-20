# Etap 2: Plan

**Wejście:** numer funkcji `F-<nn>`.
**Wynik:** `specs/E<n>-<epik>/F-<nn>-<nazwa>.plan.md` według `specs/_szablony/plan-techniczny.md`.

## Bramka wejścia

Sprawdź plik `F-<nn>-<nazwa>.md`. Jeżeli status jest inny niż `Zatwierdzona` (lub `W realizacji` przy zmianie planu) albo są w nim otwarte pytania `[?]`, **zatrzymaj się** i wypisz, czego brakuje. Nie zmieniaj statusu samodzielnie.

## Kroki

1. Przeczytaj pliki z sekcji 2 `AGENTS.md`, [reguły kodu](reguly-kodu.md), [reguły testów](reguly-testow.md), ADR-y w `docs/adr/` oraz istniejący kod modułów, których dotyczy funkcja.
2. Wypełnij wszystkie sekcje `[WYMAGANE]`. Zbędne `[OPCJONALNE]` i komentarze HTML usuń.
3. Odwołuj się do `US`, `FR`, `BR` i `NF`. Nie kopiuj ich treści.
4. W Constitution Check odpowiedz na `C1`–`C12` z szablonu i dopisz `C13` oraz `C14` z sekcji 10 konstytucji. Każde „Tak” uzasadnij jednym zdaniem, każde „Nie” opisz w sekcji 12.
5. Zmiany API opisz tak, aby dało się je przenieść do `contracts/openapi.yaml`. Samego kontraktu na tym etapie nie zmieniaj.
6. W sekcji 11 przypisz test do każdego kryterium akceptacji i reguły `BR`.
7. Decyzję o zasięgu całego systemu zaproponuj jako ADR. Nie przyjmuj jej samodzielnie.

## Koniec

- [ ] plan nie zmienia wymagań ze specyfikacji
- [ ] brak `[?]` lub jawna lista pytań do zespołu
- [ ] każde nowe pole z danymi osobowymi ma opisaną widoczność i anonimizację

Nie pisz kodu. Po tym etapie wykonaj etap 3 na tej samej gałęzi `plan/…`.
