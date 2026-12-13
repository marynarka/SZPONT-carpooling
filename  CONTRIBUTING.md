# Zasady pracy w repozytorium SZPONT (Spec-Driven Development)

Nadrzędna zasada projektu: **zmiana wymagań = najpierw zmiana specyfikacji (`specs/`), potem plan techniczny (`*.plan.md`), a dopiero na końcu kod (`src/`)**.

---

## 1. Konwencja nazewnictwa gałęzi (Branch Naming)

Format obowiązkowy:
`<typ>/PT2026SZRS-<numer>-<krotki-opis-kebab-case>`

| Prefiks | Przeznaczenie | Przykład |
|---|---|---|
| `spec/` | Tworzenie lub aktualizacja specyfikacji w `specs/` | `spec/PT2026SZRS-12-f01-rejestracja-i-logowanie` |
| `plan/` | Plan techniczny (`*.plan.md`) lub decyzja architektoniczna (`docs/adr/`) | `plan/PT2026SZRS-15-f01-plan-techniczny` |
| `feat/` | Implementacja zatwierdzonej funkcjonalności / User Story | `feat/PT2026SZRS-21-us01-1-rejestracja-konta` |
| `fix/` | Poprawka błędu w kodzie lub sprzeczności w `specs/` | `fix/PT2026SZRS-31-blokada-salda-f42` |
| `refactor/` | Przebudowa kodu bez zmiany kontraktu ani kryteriów akceptacji | `refactor/PT2026SZRS-45-walidator-tras` |
| `test/` | Testy jednostkowe, integracyjne lub współbieżne | `test/PT2026SZRS-34-wspolbiezne-rezerwacje` |
| `chore/` | Konfiguracja repozytorium, CI/CD, szablony `.github/` | `chore/PT2026SZRS-7-struktura-sdd-i-szablony-pr` |

### Reguły pracy z gałęziami:
1. Gałąź `main` jest chroniona — zabronione jest bezpośrednie wypychanie zmian (`push`) na `main`.
2. Każdą gałąź tworzymy z aktualnego `main` i usuwamy po zmergowaniu PR.
3. Nie łączymy w jednym Pull Requeście zmian w `specs/` z kodem implementującym tę samą niezatwierdzoną funkcję.

---

## 2. Konwencja commitów i tytułów PR (Conventional Commits)

Format obowiązkowy nagłówka commita oraz tytułu Pull Requestu:
`<typ>(<zakres>): PT2026SZRS-<numer> <opis w trybie rozkazującym>`

- **Dozwolone typy:** `docs` (zmiany w `specs/`, `*.plan.md`, `docs/`, `CONTRIBUTING.md`), `feat` (nowa funkcja), `fix` (poprawka), `test` (testy), `refactor` (refaktoryzacja), `perf` (wydajność), `chore` (CI, `.github/`, narzędzia), `style` (formatowanie).
- **Zakres (`scope`):** np. `specs`, `E1`–`E6`, `F-01`–`F-54`, `adr`, `backend`, `mobile`, `github`.
- **Zmiany łamiące kompatybilność (Breaking Changes):** oznaczamy znakiem `!` po zakresie (np. `feat(api)!: PT2026SZRS-40 zmiana kwot na grosze`) oraz opisem `BREAKING CHANGE: ...` w stopce commita.

Przykłady:
- `docs(specs): PT2026SZRS-7 utworzenie struktury SDD i szablonów PR`
- `docs(E1/F-01): PT2026SZRS-12 doprecyzowanie potwierdzenia e-maila`
- `feat(bookings): PT2026SZRS-33 atomowa akceptacja rezerwacji F-31`
- `test(bookings): PT2026SZRS-34 testy współbieżne ostatniego miejsca`

---

## 3. Cykl życia specyfikacji i bramki jakości

1. **Szkic** → Właściciel epiku tworzy/edytuje plik `F-<nn>-<nazwa>.md` na gałęzi `spec/...`.
2. **Do review (Spec Review)** → Autor otwiera PR z szablonem `spec-review.md`. Wymagana akceptacja min. 1 osoby z zespołu oraz PO.
3. **Zatwierdzona (DoR)** → Wszystkie pytania `[?]` są usunięte, pola `Jira` i `Właściciel` uzupełnione, a historyjki `US-<nn>.<i>` utworzone w Jirze.
4. **Plan techniczny** → Na gałęzi `plan/...` powstaje `F-<nn>-<nazwa>.plan.md` (wg `specs/_szablony/plan-techniczny.md`) oraz Sub-taski w Jirze.
5. **W realizacji → Zrealizowana (DoD)** → Kod i testy trafiają na gałąź `feat/...` przez PR z szablonem `implementation.md`.