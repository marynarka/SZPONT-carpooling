# Mapowanie SDD na Jirę i Confluence

> Dokument ustala, jak artefakty Spec-Driven Development (`constitution` → `spec` → `plan` → `tasks` → `kod`) w repozytorium GitHub (`SZPONT-carpooling`) łączą się ze zgłoszeniami w Jirze (projekt **PT2026SZRS**) oraz stronami w Confluence (przestrzeń **PT2026SZRS**).
>
> Uzupełnia dokument „Struktura dokumentacji i mapowanie SDD” (`docs/README.md`, PT2026SZRS-7) oraz zasady pracy z Git w `CONTRIBUTING.md`.
>
> Zadanie w Jirze: [PT2026SZRS-17](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-17)

---

## 1. Zasady ogólne

| # | Zasada |
| --- | --- |
| Z1 | **Repozytorium GitHub jest źródłem prawdy.** Treść specyfikacji (`specs/E<n>/F-<nn>.md`), planów (`*.plan.md`) i zadań (`*.tasks.md`) żyje wyłącznie w repozytorium. Confluence służy do przeglądania i prezentacji, Jira do śledzenia pracy. |
| Z2 | **Spójne identyfikatory wszędzie.** Identyfikatory z `specs/README.md` (`E<n>`, `F-<nn>`, `US-<nn>.<i>`, `FR-nn.m`, `BR-nn`, `NF-nn`) oraz klucze Jiry (`PT2026SZRS-<nr>`) łączą wszystkie trzy narzędzia. |
| Z3 | **Linki w obie strony.** Każdy plik specyfikacji, planu i zadań wskazuje klucz w Jirze i stronę w Confluence; zgłoszenia w Jirze i strony w Confluence linkują z powrotem do plików w repozytorium. |
| Z4 | **Nie kopiujemy całych specyfikacji.** W Jirze i Confluence umieszczamy krótkie podsumowanie i link do pliku w repozytorium – unikamy rozjazdu wersji. |
| Z5 | **Najpierw dokument, potem kod.** Zmiana wymagań wymaga osobnego PR na gałęzi `spec/` (i w razie potrzeby `plan/`) przed zmianami w `src/` (`CONTRIBUTING.md`). |

---

## 2. Hierarchia i odpowiedniki

Każdy poziom to jeden „wiersz”: od lewej **Repozytorium GitHub**, **Jira**, **Confluence**. Strzałki w dół pokazują zawieranie (epik zawiera funkcjonalności, funkcjonalność zawiera historyjki…), linie poziome – wzajemne linkowanie elementów w tym samym wierszu. Przykład dla `E4` / `F-30` / `US-30.1`.

```mermaid
flowchart TB
  subgraph L1["1 · EPIK / OBSZAR FUNKCJONALNY (E1–E6)"]
    direction LR
    R1["GitHub: specs/E4-rezerwacje-i-komunikacja/<br/>README.md"]:::repo
    J1["Jira: Epika (Epic)<br/>E4 Rezerwacje i komunikacja"]:::jira
    C1["Confluence: strona epiku<br/>E4 Rezerwacje i komunikacja"]:::conf
    R1 --- J1 --- C1
  end

  subgraph L2["2 · FUNKCJONALNOŚĆ (F-nn)"]
    direction LR
    R2["GitHub: F-30-rezerwacja-miejsca.md<br/>+ .plan.md + .tasks.md"]:::repo
    J2["Jira: grupa Story<br/>etykieta F-30 pod epikiem E4"]:::jira
    C2["Confluence: strona funkcji<br/>F-30 Rezerwacja miejsca"]:::conf
    R2 --- J2 --- C2
  end

  subgraph L3["3 · USER STORY (US-nn.i)"]
    direction LR
    R3["GitHub: sekcja US-30.1 w F-30.md<br/>+ faza US-30.1 w F-30.tasks.md"]:::repo
    J3["Jira: Historia (Story)<br/>[F-30][US-30.1] Rezerwacja"]:::jira
    C3["Confluence<br/>wiersz w tabeli historyjek na stronie F-30"]:::conf
    R3 --- J3 --- C3
  end

  subgraph L4["4 · ZADANIA TECHNICZNE I KOD (T###)"]
    direction LR
    R4["GitHub: T011–T018 w F-30.tasks.md<br/>gałąź feat/..., commity i PR"]:::repo
    J4["Jira: Pod-zadanie (Sub-task)<br/>np. [F-30][US-30.1] Backend i testy<br/>+ panel Development"]:::jira
    C4["Confluence<br/>nie publikujemy"]:::none
    R4 --- J4 ~~~ C4
  end

  L1 ==> L2 ==> L3 ==> L4

  classDef repo fill:#eceff1,stroke:#455a64,color:#263238
  classDef jira fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  classDef conf fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  classDef none fill:#ffffff,stroke:#bdbdbd,color:#9e9e9e,stroke-dasharray:4 3
```

**Legenda:** szary – repozytorium GitHub (źródło prawdy) · niebieski – Jira (śledzenie pracy) · zielony – Confluence (publikacja) · przerywana ramka – element nie występuje w tym narzędziu.

Zasady przekrojowe obowiązujące wszystkie poziomy: `constitution.md` (etap PT2026SZRS-8) i `CONTRIBUTING.md` (Confluence: `05-procesowa`), wymagania `NF-xx` (`specs/wymagania-niefunkcjonalne.md`), słownik (`specs/slownik.md`) oraz decyzje ADR (`docs/adr/XXXX-*.md`, Confluence: `03-architektoniczno-techniczna → ADR`).

### Tabela odpowiedników (spójna z `specs/README.md`)

| Poziom SDD | Repozytorium GitHub | Jira (`PT2026SZRS`) | Confluence (`PT2026SZRS`) |
| --- | --- | --- | --- |
| Zasady projektu | `constitution.md` (PT2026SZRS-8), `CONTRIBUTING.md`, `AGENTS.md` | Zadania w epiku `PT2026SZRS-5` | `Dokumentacja → 05-procesowa → Proces SDD` |
| Epik (`E1–E6`) | `specs/E<n>-<epik>/README.md` | **Epika (Epic)** | Strona epiku |
| Funkcjonalność (`F-<nn>`) | `specs/E<n>-<epik>/F-<nn>-<nazwa>.md` | Grupa Story (etykieta `F-<nn>`) | Strona funkcji `F-<nn>` |
| Plan techniczny | `specs/E<n>-<epik>/F-<nn>-<nazwa>.plan.md` | Link w Story (lub Zadanie planistyczne) | Sekcja „Plan techniczny” na stronie `F-<nn>` |
| User Story (`US-<nn>.<i>`) | Sekcja `### US-<nn>.<i>` w `F-<nn>.md` i faza w `F-<nn>.tasks.md` | **Historia (Story)** pod Epikiem | Wiersz w tabeli historyjek na stronie `F-<nn>` |
| Zadanie techniczne | Grupa zadań `T###` z `F-<nn>.tasks.md` (np. Backend, Mobile, Testy) | **Pod-zadanie (Sub-task)** pod Story | – |
| Pojedynczy krok `T###` | Checkbox `- [ ] T###` w `F-<nn>.tasks.md` | – *(nie tworzymy mikro-zgłoszeń 1:1)* | – |
| Kod i testy | Gałąź `feat/...`, commity, PR (`implementation.md`) | Panel **Development** w Story / Sub-tasku | – |
| Decyzja architektoniczna | `docs/adr/XXXX-<nazwa>.md` (MADR) | Zadanie (jeśli wymaga pracy) | `03-architektoniczno-techniczna → ADR` |
| Praca przekrojowa (CI, infra, spotkania) | Dowolne | **Zadanie (Task)** w `PT2026SZRS-1` lub `PT2026SZRS-5` | Wg potrzeby |
| Błąd | Test odtwarzający + poprawka (`fix/...`) | **Błąd (Bug)** powiązany ze Story | – |

### 2.1 Mapa epików funkcjonalnych

| Epik | Katalog w `specs/` | Funkcjonalności | Moduły backendu |
| --- | --- | --- | --- |
| `E1` Konta i profile | `specs/E1-konta-i-profile/` | `F-01` – `F-06` | `Identity`, `Profiles` |
| `E2` Publikacja przejazdów | `specs/E2-publikacja-przejazdow/` | `F-10` – `F-16` | `Rides` |
| `E3` Wyszukiwanie i mapa | `specs/E3-wyszukiwanie-i-mapa/` | `F-20` – `F-26` | `Search` |
| `E4` Rezerwacje i komunikacja | `specs/E4-rezerwacje-i-komunikacja/` | `F-30` – `F-36` | `Bookings`, `Messaging` |
| `E5` Rozliczenia i benefity miejskie | `specs/E5-rozliczenia-i-benefity-miejskie/` | `F-40` – `F-47` | `Wallet`, `Rewards` |
| `E6` Oceny i bezpieczeństwo | `specs/E6-oceny-i-bezpieczenstwo/` | `F-50` – `F-54` | `Ratings`, `Moderation` |

Epiki organizacyjne (`PT2026SZRS-1` „Organizacja projektu”, `PT2026SZRS-5` „Struktura dokumentacji…”) pozostają bez zmian.

---

## 3. Konwencje nazw i identyfikatorów (spójne z `CONTRIBUTING.md` i CI)

| Element | Konwencja | Przykład |
| --- | --- | --- |
| Plik specyfikacji | `specs/E<n>-<epik>/F-<nn>-<nazwa>.md` | `specs/E4-rezerwacje-i-komunikacja/F-30-rezerwacja-miejsca.md` |
| Plik planu technicznego | `specs/E<n>-<epik>/F-<nn>-<nazwa>.plan.md` | `specs/E4-rezerwacje-i-komunikacja/F-30-rezerwacja-miejsca.plan.md` |
| Plik listy zadań | `specs/E<n>-<epik>/F-<nn>-<nazwa>.tasks.md` | `specs/E4-rezerwacje-i-komunikacja/F-30-rezerwacja-miejsca.tasks.md` |
| Gałąź (`CONTRIBUTING.md`) | `<typ>/PT2026SZRS-<nr>-<opis-kebab-case>` | `plan/PT2026SZRS-41-f30-plan-techniczny`, `feat/PT2026SZRS-42-us30-1-rezerwacja` |
| Commit i tytuł PR *(wymuszane przez CI `sdd-pr-guard.yml`)* | `<typ>(<zakres>): PT2026SZRS-<nr> <opis>` | `feat(bookings): PT2026SZRS-42 T013 utworzenie rezerwacji F-30` |
| Historia (Story) w Jirze | `[F-<nn>][US-<nn>.<i>] <Tytuł>` + etykieta `F-<nn>` | `[F-30][US-30.1] Rezerwacja` (label `F-30`) |
| Pod-zadanie (Sub-task) | `[F-<nn>][US-<nn>.<i>] <Zakres / warstwa>` | `[F-30][US-30.1] Backend i testy` |
| Strona funkcji w Confluence | `F-<nn> <Nazwa funkcjonalności>` | `F-30 Rezerwacja miejsca` |
| Otwarte pytania | `[?]` *(blokowane przez CI w zatwierdzonych specach)* | `- [?] Czy kierowca może zmienić limit miejsc?` |
| Kryteria akceptacji | Notacja EARS: `GDY … WTEDY …` / `JEŻELI … TO …` | `JEŻELI brak wolnych miejsc, TO przycisk „Zarezerwuj” jest nieaktywny.` |

---

## 4. Co i gdzie linkujemy (dwukierunkowa śledzalność)

| Artefakt | Wymagane linki / odwołania |
| --- | --- |
| `F-<nn>-<nazwa>.md` (tabela nagłówkowa) | Link do `README.md` epiku, klucze Story `PT2026SZRS-…` w polu `Jira`, właściciel |
| `F-<nn>-<nazwa>.plan.md` (tabela nagłówkowa) | Link do `F-<nn>.md`, Epik i Story w Jirze, strona funkcji w Confluence |
| `F-<nn>-<nazwa>.tasks.md` (nagłówek i fazy) | Link do `F-<nn>.md` i `F-<nn>.plan.md`, klucze Story i Sub-tasków przy każdej fazie |
| **Story** w Jirze | Pole **Epic Link** (`E<n>`), **Sprint**, etykieta `F-<nn>`. W opisie: 1–2 zdania celu, lista `FR-nn.m`, linki (Web Link / Confluence Page) do `F-<nn>.md`, `F-<nn>.plan.md` na GitHubie i strony w Confluence |
| **Sub-task** w Jirze | Zakres zadań `T###–T###` z `F-<nn>.tasks.md` i link do pliku `tasks.md` |
| **Strona funkcji** w Confluence | Makro Jira z listą Story dla `F-<nn>`, linki do plików w repozytorium (`F-<nn>.md`, `.plan.md`, `.tasks.md`), tabela historyjek `US-<nn>.<i>` |
| **Pull Request** na GitHubie | Klucz `PT2026SZRS-<nr>` w tytule (sprawdzane przez `sdd-pr-guard.yml`) oraz wypełniona sekcja „Powiązanie z Jirą i SDD” z szablonu (`spec-review.md`, `tech-plan.md`, `implementation.md`) |

---

## 5. Cykl życia i synchronizacja statusów

| Etap SDD | Pliki i PR w GitHubie | Status `F-<nn>.md` | Status Story w Jirze | Status strony w Confluence | Bramka wyjścia |
| --- | --- | --- | --- | --- | --- |
| 1. Specyfikacja | `F-<nn>.md` na gałęzi `spec/...` | `Szkic` → `Do review` | *(jeszcze nieutworzone lub `Do zrobienia`)* | `Szkic` | PR `spec-review.md` (min. 1 osoba + PO), brak `[?]` (**DoR**) |
| 2. Zatwierdzenie spec | Merge `spec/...` → `main` | `Zatwierdzona` | Utworzone Story `US-<nn>.<i>` (`Do zrobienia`) | `Zatwierdzona` | Checklista DoR w `spec-review.md` |
| 3. Plan i zadania | `F-<nn>.plan.md` + `F-<nn>.tasks.md` na gałęzi `plan/...` | `Zatwierdzona` | `W toku` + utworzone Sub-taski | Dodana sekcja „Plan techniczny” | PR `tech-plan.md`, Constitution Check, kompletność `tasks.md` |
| 4. Implementacja | Kod + testy na gałęzi `feat/...` | `W realizacji` | `W toku` (Sub-taski kolejno → `Gotowe`) | – | Zielone CI, PR `implementation.md` |
| 5. Zakończenie | Ostatni PR funkcji zmergowany | `Zrealizowana` | **Gotowe** (wszystkie Sub-taski `Gotowe`) | `Zrealizowana` (zaktualizowana) | Checklista **DoD** w `implementation.md` |

Zasady:
- Czas pracy (**Log Work**) rejestrujemy na Sub-tasku, którego dotyczy praca; pracę nad specyfikacją i planem – na Story (lub zadaniu dokumentacyjnym).
- Story przechodzi do `Gotowe` dopiero, gdy wszystkie jego Sub-taski są `Gotowe`, a odpowiadające im kroki `T###` w `F-<nn>.tasks.md` są odhaczone.

---

## 6. Struktura w Confluence

Rozszerzenie drzewa z `docs/README.md` (PT2026SZRS-7) o strony epików i funkcji:

```text
Dokumentacja/
  ├── 01-produktowa/
  ├── 02-funkcjonalna/
  │   ├── Specyfikacja wymagań funkcjonalnych (FR) i reguł biznesowych (BR)
  │   └── Specyfikacje funkcji (SDD)/
  │       ├── E1 Konta i profile/
  │       │   ├── F-01 Rejestracja i logowanie
  │       │   └── …
  │       ├── …
  │       └── E6 Oceny i bezpieczeństwo/
  ├── 03-architektoniczno-techniczna/
  ├── 04-testowa/
  ├── 05-procesowa/
  │   ├── Proces SDD
  │   └── Mapowanie SDD na Jirę i Confluence
  └── 06-uzytkownika/
```

**Stały układ strony funkcji `F-<nn>` w Confluence:**
1. **Metryczka:** epik, status, właściciel, linki do `F-<nn>.md`, `F-<nn>.plan.md`, `F-<nn>.tasks.md` na GitHubie.
2. **Cel i zakres** (streszczenie 3–5 zdań).
3. **Historyjki (`US-<nn>.<i>`)** – tabela lub makro Jira (`project = PT2026SZRS AND labels = F-nn`).
4. **Wymagania:** lista ID `FR-nn.m`, `BR-nn`, `NF-nn` (bez kopiowania pełnych treści).
5. **Plan techniczny (streszczenie):** dotknięte moduły, główne zmiany w bazie i API, linki do ADR.
6. **Historia zmian.**

**Etykiety w Confluence:** `sdd`, `e1`…`e6`, `f-nn`, `status-szkic` / `status-zatwierdzona` / `status-zrealizowana`.

---

## 7. Odpowiedzialność za synchronizację

| Zdarzenie | Kto | Co aktualizuje |
| --- | --- | --- |
| Utworzenie / aktualizacja specyfikacji | Właściciel epiku | PR na gałęzi `spec/...` z szablonem `spec-review.md` |
| Zatwierdzenie `F-<nn>.md` (DoR) | Właściciel epiku + PO | Tworzy Story `US-<nn>.<i>` w Jirze pod epikiem `E<n>`, uzupełnia kolumnę `Jira` w `F-<nn>.md`, tworzy/aktualizuje stronę `F-<nn>` w Confluence |
| Zatwierdzenie `F-<nn>.plan.md` i `F-<nn>.tasks.md` | Autor planu | Tworzy Sub-taski w Jirze pod Story, linkuje je w `F-<nn>.tasks.md`, dopisuje streszczenie planu w Confluence |
| Zmiana wymagań po zatwierdzeniu | Autor zmiany | Najpierw PR na gałęzi `spec/...`, komentarz w powiązanych Story w Jirze, wpis w historii zmian w Confluence |
| Domknięcie ostatniego Sub-taska funkcji | Właściciel funkcji | Zmienia status `F-<nn>.md` na `Zrealizowana`, zamyka Story w Jirze, aktualizuje stronę w Confluence i `docs/04-testowa/macierz-sledzenia.md` |

Automatyczna walidacja tytułów PR i otwartych pytań `[?]` działa już w `.github/workflows/sdd-pr-guard.yml`; dalsze rozszerzenia linterów i sprawdzania linków – w ramach `PT2026SZRS-20`.

---

## 8. Przykład end-to-end – `F-30 Rezerwacja miejsca`

| Narzędzie | Konkretny artefakt |
| --- | --- |
| **GitHub (pliki)** | `specs/E4-rezerwacje-i-komunikacja/F-30-rezerwacja-miejsca.md`, `F-30-rezerwacja-miejsca.plan.md`, `F-30-rezerwacja-miejsca.tasks.md` |
| **GitHub (gałąź / PR)** | Gałąź `feat/PT2026SZRS-42-us30-1-rezerwacja`, tytuł PR: `feat(bookings): PT2026SZRS-42 rezerwacja miejsca US-30.1` |
| **Jira** | Epik **E4 Rezerwacje i komunikacja** → Story **[F-30][US-30.1] Rezerwacja** (`PT2026SZRS-42`, etykieta `F-30`) → Sub-taski: `[F-30] Przygotowanie i fundamenty`, `[F-30][US-30.1] Backend i testy`, `[F-30][US-30.1] Aplikacja mobilna`, `[F-30] Dopracowanie i dokumentacja` |
| **Confluence** | `Dokumentacja → 02-funkcjonalna → Specyfikacje funkcji (SDD) → E4 Rezerwacje i komunikacja → F-30 Rezerwacja miejsca` |
| **Śledzenie** | `FR-30.1–30.5`, `BR-22`, `BR-26`, `BR-27`, `BR-28` → testy z sekcji 11 `F-30.plan.md` → `docs/04-testowa/macierz-sledzenia.md` |

---

## 9. Kwestie do potwierdzenia przez zespół

1. **Epiki E1–E6 w Jirze:** obecnie w projekcie `PT2026SZRS` istnieją tylko epiki organizacyjne (`PT2026SZRS-1`, `PT2026SZRS-5`). Przed startem implementacji należy założyć 6 epików funkcjonalnych `E1`–`E6`.
2. **Typy zgłoszeń w Jirze:** potwierdzić, że w schemacie projektu `PT2026SZRS` są włączone typy **Historia (Story)** i **Pod-zadanie (Sub-task)** (obecnie wszystkie zgłoszenia to Epika lub Zadanie).
3. **Integracja GitHub ↔ Jira:** potwierdzić, czy uczelniana Jira ma skonfigurowane połączenie z GitHubem (panel „Development”); jeśli nie – linki do PR wklejamy w komentarzu / Web Linku zgłoszenia.
4. **Synchronizacja z `constitution.md` (`PT2026SZRS-8`):** po opublikowaniu `constitution.md` zsynchronizować tabelę „Constitution Check” (sekcja 3 w `specs/_szablony/plan-techniczny.md`) oraz podpiąć szablony pod `.specify/templates/`, jeśli zespół uruchomi CLI SpecKit.
5. **Drobna poprawka w repo:** plik ` CONTRIBUTING.md` w katalogu głównym ma wiodącą spację w nazwie – warto ją usunąć osobnym commitem `chore`.
