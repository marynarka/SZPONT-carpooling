# Zadania techniczne: F-<nn> <Nazwa funkcjonalności>

<!--
  Szablon listy zadań SZPONT (`specs/_szablony/zadania.md`).
  Docelowa ścieżka dla funkcji: `specs/E<n>-<epik>/F-<nn>-<nazwa>.tasks.md`.
  Wejście: zatwierdzona specyfikacja `F-<nn>-<nazwa>.md` oraz plan techniczny `F-<nn>-<nazwa>.plan.md`.
  Zgodność ze SpecKit: ten szablon pełni też rolę `tasks-template.md` dla etapu `/speckit.tasks`.
  Zasady:
  - Zadania pogrupowane według historyjek `US-<nn>.<i>` z `F-<nn>.md`, aby każde Story dało się zaimplementować, przetestować i zademonstrować niezależnie.
  - Każde zadanie `T###` = atomowa zmiana z dokładną ścieżką pliku.
  - Testy piszemy PRZED implementacją i muszą najpierw nie przechodzić (reguły `BR` i kryteria EARS są obowiązkowo testowane – `NF-09`).
  - Mapowanie na Jirę: nie kopiujemy `T###` 1:1 do Jiry – w Jirze tworzymy Sub-taski pod odpowiednim Story `US-<nn>.<i>` (np. po fazie/warstwie: Backend, Mobile/Web, Testy), zgodnie z `docs/05-procesowa/mapowanie-sdd-jira-confluence.md`.
-->

| Pole | Wartość |
| --- | --- |
| **Funkcjonalność** | [F-\<nn\> \<Nazwa\>](F-<nn>-<nazwa>.md) |
| **Plan techniczny** | [F-\<nn\>-\<nazwa\>.plan.md](F-<nn>-<nazwa>.plan.md) |
| **Jira (Stories)** | `PT2026SZRS-YY` (`US-<nn>.1`), … |
| **Status** | Szkic · Zatwierdzony · W realizacji · Zakończony |

## Format zadania

`- [ ] T### [P] [US-<nn>.<i>] [Warstwa] Opis – ścieżka/pliku (Wymagania)`

| Znacznik | Znaczenie |
| --- | --- |
| `T###` | Kolejny numer zadania w obrębie funkcji (`T001`, `T002`…) |
| `[P]` | Można wykonać równolegle (inne pliki, brak zależności od niedokończonych zadań) |
| `[US-<nn>.<i>]` | User Story z `F-<nn>.md`; brak dla faz Przygotowanie, Fundamenty i Dopracowanie |
| `[Warstwa]` | `[DB]` baza/migracje · `[API]` backend · `[CTR]` `contracts/openapi.yaml` · `[MOB]` aplikacja mobilna · `[WEB]` panel web · `[TEST]` testy · `[DOC]` dokumentacja · `[OPS]` CI / Docker |
| `(Wymagania)` | ID ze specyfikacji i katalogu: `FR-nn.m`, `BR-nn`, `NF-nn` |

**Konwencja Git (`CONTRIBUTING.md` + CI `sdd-pr-guard.yml`):**
- Gałąź implementacyjna: `feat/PT2026SZRS-<nr>-us<nn>-<i>-<opis>`
- Commit / tytuł PR: `feat(<zakres>): PT2026SZRS-<nr> T013 <opis w trybie rozkazującym>`
- Szablon PR: `.github/PULL_REQUEST_TEMPLATE/implementation.md`

---

## Faza 1: Przygotowanie (Setup)

**Cel:** przygotowanie struktury pod kod funkcji. **Jira (Sub-task):** `[F-<nn>] Przygotowanie i fundamenty` (wspólny z fazą 2, pod pierwszym Story `US-<nn>.1`).

- [ ] T001 [OPS] Utworzenie struktury katalogów modułu wg `F-<nn>.plan.md` sekcja 13 – `src/backend/Modules/[Moduł]/`
- [ ] T002 [P] [OPS] Rejestracja modułu w DI / konfiguracji – `src/backend/Program.cs`
- [ ] T003 [P] [MOB] Utworzenie katalogu funkcji w aplikacji – `src/mobile/src/features/[obszar]/`

---

## Faza 2: Fundamenty (Foundational)

**Cel:** elementy wspólne dla wszystkich historyjek funkcji. **⚠️ Żadna historyjka nie startuje przed zakończeniem tej fazy.**

- [ ] T004 [DB] Encje i konfiguracja EF Core – `src/backend/Modules/[Moduł]/Domain/[Encja].cs`
- [ ] T005 [DB] Migracja EF Core `[RRRRMMDDhhmm_Nazwa]` (indeksy, w tym GiST dla PostGIS) – `src/backend/Migrations/`
- [ ] T006 [CTR] Dodanie endpointów i schematów do `contracts/openapi.yaml`
- [ ] T007 [MOB] Wygenerowanie klienta API z `openapi.yaml` – `src/mobile/src/api/` (`ADR-0006`)
- [ ] T008 [P] [API] Nowe kody błędów Problem Details (RFC 9457) – `src/backend/Errors/[Moduł]Errors.cs`
- [ ] T009 [P] [API] Parametry biznesowe w `system_settings` (jeśli dotyczy, `NF-07`)
- [ ] T010 [P] [TEST] Atrapy usług zewnętrznych / dane testowe – `src/backend/tests/Fakes/` (`NF-09`)

**Punkt kontrolny:** rozwiązanie się buduje, migracja przechodzi na czystej bazie PostgreSQL+PostGIS, wygenerowany klient API się kompiluje.

---

## Faza 3: `US-<nn>.1` – [tytuł] (Priorytet: Must 🎯 MVP)

**Cel:** [co użytkownik może zrobić po tej fazie]
**Weryfikacja:** wszystkie kryteria `GDY… WTEDY…` / `JEŻELI… TO…` dla `US-<nn>.1` przechodzą testami.
**Jira:** Story `PT2026SZRS-YY` → Sub-taski: `[F-<nn>][US-<nn>.1] Backend i testy`, `[F-<nn>][US-<nn>.1] Aplikacja mobilna`

### Testy `US-<nn>.1` (najpierw – muszą nie przechodzić)

- [ ] T011 [P] [US-<nn>.1] [TEST] Testy jednostkowe reguł `BR-xx` – `src/backend/tests/[Moduł].UnitTests/[Serwis]Tests.cs` (`BR-xx`)
- [ ] T012 [P] [US-<nn>.1] [TEST] Test integracyjny `POST /api/v1/[...]` (201, 400, 403, 409) – `src/backend/tests/[Moduł].IntegrationTests/[...]Tests.cs` (`FR-nn.1`)

### Implementacja `US-<nn>.1`

- [ ] T013 [US-<nn>.1] [API] Logika w serwisie (reguły, statusy, transakcja ACID) – `src/backend/Modules/[Moduł]/Application/[Serwis].cs` (`FR-nn.1`, `BR-xx`, `NF-10`)
- [ ] T014 [US-<nn>.1] [API] Kontroler, walidacja DTO i autoryzacja roli/zasobu – `src/backend/Modules/[Moduł]/Api/[...]Controller.cs` (`FR-nn.1`, `NF-04`)
- [ ] T015 [US-<nn>.1] [API] Publikacja / obsługa zdarzenia domenowego `[Zdarzenie]` – `src/backend/Modules/[Moduł]/Application/Events/`
- [ ] T016 [P] [US-<nn>.1] [MOB] Ekran `[NazwaScreen]` ze stanami ładowania, pustym, błędu i Dark Mode – `src/mobile/src/features/[obszar]/[NazwaScreen].tsx` (`FR-nn.2`, `NF-08`)
- [ ] T017 [US-<nn>.1] [MOB] Mapowanie kodów błędów API (`code`) na komunikaty po polsku – `src/mobile/src/features/[obszar]/errors.ts` (`NF-02`)
- [ ] T018 [P] [US-<nn>.1] [TEST] Test komponentu ekranu – `src/mobile/__tests__/[obszar]/[NazwaScreen].test.tsx`

**Punkt kontrolny:** `US-<nn>.1` działa samodzielnie, testy przechodzą w CI → gotowe do demo / PR (`implementation.md`).

---

## Faza 4: `US-<nn>.2` – [tytuł] (Priorytet: Should)

**Cel:** [...] · **Jira:** Story `PT2026SZRS-ZZ` → Sub-taski: `[F-<nn>][US-<nn>.2] ...`

### Testy `US-<nn>.2`

- [ ] T019 [P] [US-<nn>.2] [TEST] [...] (`FR-nn.3`)

### Implementacja `US-<nn>.2`

- [ ] T020 [US-<nn>.2] [API] [...] (`FR-nn.3`)
- [ ] T021 [P] [US-<nn>.2] [WEB] Ekran panelu web `[...]` – `src/mobile/src/admin/[...].tsx` (jeśli dotyczy)

**Punkt kontrolny:** `US-<nn>.1` i `US-<nn>.2` działają niezależnie.

---

<!-- Kolejne historyjki: powtórz schemat fazy (Testy → Implementacja → Punkt kontrolny). -->

## Faza N: Dopracowanie i domknięcie (DoD)

**Jira (Sub-task):** `[F-<nn>] Dopracowanie, NF i dokumentacja`

- [ ] T0xx [P] [TEST] Weryfikacja wymagań NF (np. wydajność `NF-03`, brak IDOR `NF-04`, prywatność `NF-06`)
- [ ] T0xx [P] [MOB] Dostępność WCAG 2.1 AA i Dark Mode (`NF-08`)
- [ ] T0xx [API] Przegląd logów pod kątem braku danych osobowych i tokenów (`NF-05`)
- [ ] T0xx [DOC] Aktualizacja `docs/03-architektoniczno-techniczna/` (model danych, kontrakt API), jeśli funkcja je zmieniła
- [ ] T0xx [DOC] Aktualizacja `docs/04-testowa/macierz-sledzenia.md` i strony funkcji w Confluence
- [ ] T0xx [DOC] Zmiana statusu `F-<nn>-<nazwa>.md` na `Zrealizowana` (ostatni PR funkcji) oraz wpis do `docs/06-uzytkownika/historia-zmian.md`

---

## Zależności i praca równoległa

- **Faza 1 → Faza 2 → historyjki.** Fundamenty blokują start historyjek.
- **Kontrakt przed klientem:** zmiana `contracts/openapi.yaml` (`CTR`) przed zadaniami `MOB`/`WEB`.
- **W obrębie historyjki:** testy → domena/encje → serwisy → kontrolery → UI.
- **Stop przy zmianie wymagań:** gdy zadanie wymaga zmiany `F-<nn>.md` lub `F-<nn>.plan.md` – najpierw osobny PR na gałęzi `spec/` lub `plan/` (`CONTRIBUTING.md`).

| Zadanie | Zależy od | Uwagi |
| --- | --- | --- |
| T013 | T004, T005, T011 | |

```text
Przykład pracy równoległej po Fazie 2:
  Osoba A (backend):  T011, T012 → T013 → T014 → T015
  Osoba B (mobile):   T016, T018 (na wygenerowanym kliencie i atrapie API) → T017
```

---

## Kontrola kompletności (przed zatwierdzeniem `tasks.md`)

- [ ] Każde `FR-nn.m` z zakresu planu (`F-<nn>.plan.md` sekcja 1) występuje w co najmniej jednym zadaniu
- [ ] Każda reguła `BR-nn` i kryterium EARS z `F-<nn>.md` ma zadanie testowe
- [ ] Każde zadanie ma ścieżkę pliku i znacznik warstwy
- [ ] Sub-taski w Jirze utworzone pod odpowiednimi Story `US-<nn>.<i>` i podlinkowane w nagłówkach faz
