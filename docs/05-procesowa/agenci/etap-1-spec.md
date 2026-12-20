# Etap 1: Spec

**Wejście:** numer funkcji `F-<nn>` i opis zmiany.
**Wynik:** `specs/E<n>-<epik>/F-<nn>-<nazwa>.md` według `specs/_szablony/funkcjonalnosc.md`.

## Przed startem

1. Przeczytaj pliki z sekcji 2 `AGENTS.md`, `README.md` epiku i specyfikacje wymienione w „Zależności”.
2. Jeżeli plik funkcji istnieje, uzupełniaj go. Nie twórz drugiego.
3. Jeżeli ma status `Zatwierdzona` lub dalszy, powiedz o tym i poproś o potwierdzenie, że chodzi o zmianę wymagań.
4. Jeżeli funkcji nie ma na liście w `specs/README.md`, zapytaj o epik i numer.

## Kroki

1. Opisz **co** i **po co**. Bez tabel, endpointów, bibliotek i nazw klas.
2. Zapisz historyjki `US-<nn>.<i>` i kryteria w formie `GDY …, WTEDY …` lub `JEŻELI …, TO …`. Jedno kryterium to jedno sprawdzalne zachowanie.
3. Uwzględnij błędy, brak uprawnień, wartości graniczne, prywatność danych i współbieżność, jeśli dotyczą funkcji.
4. Powołuj się na istniejące `FR`, `BR` i `NF`. Nie twórz nowych numerów bez zgody.
5. Wypełnij „Zależności” i „Poza zakresem”.
6. Porównaj wynik ze `spec.md` modułu. Sprzeczności wypisz jako `[?]` zamiast wybierać wersję samodzielnie.
7. Nieznane pola `Jira` i `Właściciel` zostaw jako `—`.

## Koniec

- [ ] każde kryterium da się sprawdzić testem
- [ ] zakres zgodny z sekcją 2.3 konstytucji
- [ ] pojęcia zgodne ze słownikiem
- [ ] pytania oznaczone `[?]`, a gdy ich nie ma: `- brak`

Status zostaje `Szkic`. Zatrzymaj się: dalej jest PR z szablonem `spec-review.md`.
