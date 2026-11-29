# Drzewo dokumentacji projektu

```text
SZPONT-carpooling/
├── README.md
├── AGENTS.md
├── specs/
└── docs/
    ├── README.md
    ├── 01-produktowa/
    │   ├── dip-karta-projektu.md
    │   └── analiza-konkurencji.md
    ├── 02-funkcjonalna/
    │   ├── specyfikacja-wymagan.md
    │   └── szablon-specyfikacji.md
    ├── 03-architektoniczno-techniczna/
    │   ├── zalozenia-ogolne.md
    │   ├── wymagania-niefunkcjonalne.md
    │   ├── model-danych.md
    │   ├── kontrakty/
    │   │   └── kontrakt-api.md
    │   └── adr/
    │       └── 0001-wstepna-architektura.md
    ├── 04-testowa/
    │   ├── strategia-testow.md
    │   └── macierz-sledzenia.md
    ├── 05-procesowa/
    │   └── proces-sdd.md
    └── 06-uzytkownika/
        ├── przewodnik-uzytkownika.md
        └── historia-zmian.md

```

# Mapowanie dokumentacji na artefakty Spec-Driven Development (SDD)

| Obszar dokumentacji (SD) | Pliki w repozytorium | Artefakt SDD i rola w procesie |
| :--- | :--- | :--- |
| **Produktowa / biznesowa** | `docs/01-produktowa/dip-karta-projektu.md`, `docs/01-produktowa/analiza-konkurencji.md` | **Product Charter / Context** – definiuje problem, cele biznesowe, zakres projektu i kontekst rynkowy wyznaczający ramy dla wszystkich specyfikacji. |
| **Funkcjonalna** | `specs/` (epiki E1–E6, user stories), `docs/02-funkcjonalna/specyfikacja-wymagan.md`, `docs/02-funkcjonalna/szablon-specyfikacji.md` | **Feature Specs (*Source of Truth*)** – główne źródło prawdy o zachowaniu systemu i kryteriach akceptacji tworzone przed rozpoczęciem implementacji. |
| **Architektoniczno-techniczna** | `docs/03-architektoniczno-techniczna/zalozenia-ogolne.md`, `wymagania-niefunkcjonalne.md`, `model-danych.md`, `kontrakty/kontrakt-api.md`, `adr/0001-wstepna-architektura.md` | **Architecture Plan, Contracts & ADR** – plan techniczny, maszynowe/jawne kontrakty API, schemat danych oraz zapis decyzji architektonicznych wynikających ze specyfikacji. |
| **Testowa** | `docs/04-testowa/strategia-testow.md`, `docs/04-testowa/macierz-sledzenia.md` | **Verification & Acceptance Specs** – scenariusze testowe wyprowadzone bezpośrednio z kryteriów akceptacji specyfikacji oraz macierz pokrycia wymagań. |
| **Procesowa** | `docs/05-procesowa/proces-sdd.md`, `AGENTS.md` | **SDD Governance & AI Context** – zasady cyklu życia specyfikacji (specyfikacja → kontrakt → testy → kod), reguły pracy w repozytorium oraz wytyczne dla zespołu i narzędzi AI. |
| **Użytkownika** | `docs/06-uzytkownika/przewodnik-uzytkownika.md`, `docs/06-uzytkownika/historia-zmian.md` | **End-User Documentation & Release Notes** – instrukcje obsługi i dziennik zmian aktualizowane na podstawie zatwierdzonych i wdrożonych specyfikacji. |
