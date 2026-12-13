# ADR-0000: Przyjęcie formatu MADR dla decyzji architektonicznych

- **Status:** Zaakceptowana
- **Data:** 2026-12-12
- **Powiązane specyfikacje:** `specs/README.md`

## Kontekst i problem
Warstwa `specs/` w podejściu Spec-Driven Development zabrania wpisywania szczegółów technologicznych. Potrzebujemy ustandaryzowanego miejsca do dokumentowania wyborów technologicznych (np. dostawcy map, autoryzacji czy magazynu plików).

## Podjęta decyzja
Decyzje architektoniczne zapisujemy w katalogu `docs/adr/` w plikach o nazwach `XXXX-tytul-kebab-case.md` zgodnie ze szablonem `_template.md`.

## Konsekwencje
- Każda decyzja przekrojowa ma swoje uzasadnienie wersjonowane razem z kodem.
- Specyfikacje w `specs/` pozostają wolne od nazw bibliotek i dostawców.