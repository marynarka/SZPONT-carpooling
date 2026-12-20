# Etap 3: Tasks

**Wejście:** numer funkcji `F-<nn>`.
**Wynik:** `specs/E<n>-<epik>/F-<nn>-<nazwa>.tasks.md` według `specs/_szablony/zadania.md`.

## Bramka wejścia

Musi istnieć zatwierdzona specyfikacja i kompletny `F-<nn>-<nazwa>.plan.md` bez otwartych pytań `[?]`. W przeciwnym razie **zatrzymaj się** i wypisz braki.

## Kroki

1. Przeczytaj specyfikację, plan i [reguły testów](reguly-testow.md).
2. Podziel pracę na fazy: przygotowanie, fundamenty, po jednej fazie na `US-<nn>.<i>`, dopracowanie.
3. Zapisz zadania w formacie `- [ ] T### [P] [US-<nn>.<i>] [Warstwa] Opis – ścieżka (Wymagania)`.
4. W każdej historyjce testy umieść przed implementacją.
5. Zmianę `contracts/openapi.yaml` umieść przed zadaniami `[MOB]` i `[WEB]`.
6. `[P]` dawaj tylko zadaniom na różnych plikach i bez wzajemnych zależności.
7. Usuń przykładowe zadania i komentarze z szablonu.

## Koniec

- [ ] każde `FR` z zakresu ma zadanie, a każde kryterium i `BR` ma zadanie testowe
- [ ] każde zadanie ma ścieżkę pliku, warstwę i wymaganie (poza przygotowaniem)
- [ ] nie ma zadań spoza planu

Zaproponuj podział na Sub-taski w Jirze, ale ich nie twórz. Zatrzymaj się: dalej jest PR z szablonem `tech-plan.md`.
