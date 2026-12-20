# AGENTS.md – instrukcje dla agentów AI

Wspólne instrukcje dla wszystkich narzędzi AI w repozytorium SZPONT Carpooling (Claude, Gemini, Antigravity, Copilot i inne).
To jest skrót roboczy. Nadrzędna jest konstytucja: [`.specify/memory/constitution.md`](.specify/memory/constitution.md). Przy każdej sprzeczności wygrywa konstytucja.

## 1. Projekt w skrócie

Miejski carpooling dla Białegostoku i gmin ościennych: kierowcy i pasażerowie dzielą koszty przejazdu w wirtualnej walucie, a miasto nagradza kierowców punktami.

- **Backend:** .NET 9 (ASP.NET Core 9), modularny monolit, EF Core, PostgreSQL + PostGIS, SignalR – `src/backend/`
- **Aplikacja mobilna:** React Native + Expo + TypeScript – `src/mobile/`
- **Panel web:** tylko dla ról `Admin` i `CityRepresentative`
- **Jira / Confluence:** projekt i przestrzeń `PT2026SZRS`

Katalogi, których jeszcze nie ma (np. `src/backend/`, `contracts/`), powstają dopiero w ramach zatwierdzonego planu.

## 2. Co przeczytać przed pracą

Zawsze:
1. `.specify/memory/constitution.md`
2. plik funkcji `specs/E<n>-<epik>/F-<nn>-<nazwa>.md` oraz jego `.plan.md` i `.tasks.md`, jeśli istnieją
3. `specs/wymagania-niefunkcjonalne.md` i `specs/slownik.md`
4. `contracts/openapi.yaml`, jeśli istnieje

Przed pisaniem kodu dodatkowo: [reguły kodu](docs/05-procesowa/agenci/reguly-kodu.md) i [reguły testów](docs/05-procesowa/agenci/reguly-testow.md).

Uwagi do źródeł:
- **`F-<nn>-<nazwa>.md` jest źródłem prawdy o funkcji.** Plik `spec.md` w katalogu epiku to pomocniczy szkic całego modułu i ma inną numerację historyjek. Identyfikatory `US-<nn>.<i>` bierz z pliku `F-<nn>`.
- Pełny katalog `FR-nn.m` i `BR-nn` oraz szczegółowe `NF-nn.m` (w tym `NF-10`–`NF-12`) są dziś tylko w Confluence. Jeżeli nie masz do niego dostępu, korzystaj z treści przytoczonej w konstytucji, a o resztę zapytaj. **Nie odtwarzaj treści wymagania z samego numeru.**
- Dopóki nie ma `contracts/openapi.yaml`, zasady API określa sekcja 5 konstytucji, a mapę zasobów strona „Kontrakt API” w Confluence.

## 3. Etapy pracy i komendy

Każda funkcja przechodzi kolejno przez cztery etapy. Nie pomijaj etapu i nie wykonuj dwóch naraz. Między etapami człowiek zatwierdza Pull Request.

| Etap | Claude / Antigravity | Gemini | Wynik | Warunek startu | Gałąź |
|---|---|---|---|---|---|
| [Spec](docs/05-procesowa/agenci/etap-1-spec.md) | `/szpont-spec F-30` | `/szpont.spec F-30` | `F-<nn>-<nazwa>.md` | zadanie w Jirze | `spec/…` |
| [Plan](docs/05-procesowa/agenci/etap-2-plan.md) | `/szpont-plan F-30` | `/szpont.plan F-30` | `….plan.md` | spec `Zatwierdzona`, bez `[?]` | `plan/…` |
| [Tasks](docs/05-procesowa/agenci/etap-3-tasks.md) | `/szpont-tasks F-30` | `/szpont.tasks F-30` | `….tasks.md` | kompletny plan, bez `[?]` | `plan/…` |
| [Implement](docs/05-procesowa/agenci/etap-4-implement.md) | `/szpont-implement F-30 US-30.1` | `/szpont.implement F-30 US-30.1` | kod i testy w `src/` | zatwierdzone plan i tasks | `feat/…` |

W narzędziu bez komend (np. Copilot) napisz: „Wykonaj `docs/05-procesowa/agenci/etap-2-plan.md` dla F-30”.

**Nie używaj do tych etapów standardowych komend `speckit-specify`, `speckit-plan`, `speckit-tasks` i `speckit-implement`.** Ich skrypty zakładają układ `specs/<nr>-<nazwa>/spec.md`, `plan.md`, `tasks.md`, niezgodny z sekcją 9 konstytucji.

## 4. Zasady bezwzględne

1. **Bez specyfikacji nie ma kodu.** Zmiana wymagań to najpierw osobny PR do `specs/`.
2. **Nie zgaduj.** Lukę lub sprzeczność oznacz `[?]`, opisz i zapytaj. Nie dopisuj funkcji spoza zakresu.
3. **Logika tylko w backendzie.** Ceny, statusy, uprawnienia i maskowanie danych nigdy nie powstają w kliencie.
4. **Kontrakt API jest umową.** Zmiana endpointu = zmiana `contracts/openapi.yaml` i ponowne wygenerowanie klienta w tym samym PR.
5. **Dane osobowe są chronione.** Telefon, e-mail, numer rejestracyjny i dokładne adresy są wycinane po stronie serwera do czasu rezerwacji `Confirmed`. Nie trafiają do logów, testów ani promptów.
6. **Pieniądze w groszach (liczby całkowite), czas w UTC, identyfikatory UUID.**
7. **Żadnych sekretów** w kodzie, testach, dokumentacji i historii Gita.
8. **Test przed kodem.** Każde kryterium akceptacji i reguła `BR` z zakresu ma test automatyczny. Nie usuwaj, nie pomijaj i nie osłabiaj testów po to, by przeszły.
9. **Nowa kluczowa technologia lub dostawca wymaga ADR** w `docs/adr/`.
10. **Poza zakresem projektu** (sekcja 2.3 konstytucji): m.in. prawdziwe płatności, wypłaty na konto, śledzenie GPS na żywo, web dla pasażerów i kierowców, mikroserwisy.

## 5. Czego agent nie robi bez wyraźnego polecenia

- nie zmienia konstytucji, zatwierdzonych specyfikacji, cudzych epików ani workflow CI
- nie ustawia statusu `Zatwierdzona` – robi to człowiek po review
- nie wykonuje `commit`, `push`, merge ani nie otwiera PR
- nie tworzy i nie zmienia zgłoszeń w Jirze ani stron w Confluence, nie loguje czasu pracy
- nie edytuje ręcznie kodu generowanego (`src/mobile/src/api/`)

Autorem PR jest człowiek: odpowiada za zmianę i musi umieć ją wyjaśnić.

## 6. Git

- Gałąź: `<typ>/PT2026SZRS-<nr>-<opis-kebab-case>`, typy: `spec`, `plan`, `feat`, `fix`, `refactor`, `test`, `chore`
- Commit i tytuł PR: `<typ>(<zakres>): PT2026SZRS-<nr> <opis>`, typy: `docs`, `feat`, `fix`, `test`, `refactor`, `perf`, `chore`, `style`
- Numer zadania podaje człowiek. Nie wymyślaj go.
- PR według szablonu z `.github/PULL_REQUEST_TEMPLATE/`: `spec-review.md`, `tech-plan.md` lub `implementation.md`

## 7. Język

Dokumentacja i teksty interfejsu po polsku. Nazwy w kodzie, endpointy i kody błędów po angielsku. Pojęcia domenowe według `specs/slownik.md`.

## 8. Na koniec pracy podaj

1. co zostało zrobione i w jakich plikach
2. jakie testy uruchomiono i z jakim wynikiem (jeśli nie uruchomiono – napisz to wprost)
3. otwarte pytania `[?]` i odstępstwa od Constitution Check
4. co człowiek powinien sprawdzić w review
