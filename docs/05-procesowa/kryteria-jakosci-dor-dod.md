# Kryteria jakości SDD: Definition of Ready (DoR) i Definition of Done (DoD)

> Dokument definiuje bramki jakościowe dla projektu **SZPONT Carpooling** (`PT2026SZRS`) pracującego w cyklu **Spec-Driven Development**: `constitution.md → spec.md → plan.md → tasks.md → testy → kod → PR`.

---

## 1. Definition of Ready (DoR)

### 1.1 DoR dla specyfikacji (`spec.md` gotowe do `plan.md` / Spec Review)
Specyfikacja modułu lub funkcji (`specs/<moduł>/spec.md`) jest gotowa do przejścia w fazę planu technicznego, gdy:

1. **Kompletność szablonu:** Wypełnione są wszystkie wymagane sekcje `spec.md` (metadane, zakres, aktorzy, user stories `US-<nn>.<i>`, wymagania `FR`/EARS, reguły `BR`, NFR/RODO, kryteria akceptacji `AC`).
2. **Spójność z dokumentacją nadrzędną:** Zakres jest zgodny z `constitution.md`, katalogiem `FR`/`BR` oraz `NF-01`–`NF-12` (brak płatności rzeczywistych `F-47`, brak aplikacji desktopowej, logika decyzyjna wyłącznie po stronie serwera `NF-01.3`).
3. **Jednoznaczność i testowalność:**
   - Każde wymaganie `Must` ma przynajmniej jedną user story `US` i testowalne kryterium `Given / When / Then`.
   - Dla każdego błędu biznesowego lub walidacyjnego wskazano kod HTTP (`400`/`401`/`403`/`404`/`409`/`429`) i kod błędu (`Problem Details RFC 9457`).
   - Wszystkie kwoty zdefiniowano w groszach (`int`), a znaczniki czasu w `UTC` (`NF-02.3`, `NF-02.4`).
4. **Ochrona prywatności i bezpieczeństwo:** Określono maskowanie danych wrażliwych (`NF-06`), weryfikację własności zasobu (`NF-04.4`) oraz zachowanie przy usunięciu/blokadzie konta (`NF-05.2`).
5. **Brak otwartych blokerów:** W sekcji `Otwarte kwestie` nie pozostają nierozstrzygnięte pozycje `[NEEDS CLARIFICATION]` blokujące projektowanie API lub schematu bazy.
6. **Akceptacja zespołu (Spec Review):** Specyfikacja przeszła review na Pull Requeście (akceptacja PO lub właściciela epika + co najmniej 1 członka zespołu).

### 1.2 DoR dla zadania deweloperskiego w Sprincie (Jira → `W toku`)
Zadanie / Story w Jirze (`PT2026SZRS`) może trafić do realizacji w sprincie i na gałąź implementacyjną, gdy:

1. **Kompletny łańcuch SDD:** Istnieje zatwierdzone `spec.md`, powiązany `plan.md` (z zaliczonym `Constitution Check`) oraz rozpisane `tasks.md` (`T### [P] [US-nn.i] [Warstwa]`).
2. **Zdefiniowany kontrakt API i dane:** Zmiany w endpointach i schematach są opisane w `plan.md` i przygotowane do aktualizacji w `contracts/openapi.yaml` (oraz znane są wymagane migracje EF Core).
3. **Brak zależności blokujących:** Zadania poprzedzające (np. encje bazodanowe, interfejsy `IRoutingProvider`, `IFileStorage` lub zdarzenia innego modułu) są gotowe albo zamodelowane za ustalonym interfejsem/atrapą (`NF-09.1`).
4. **Gotowość w Jirze:** Zgłoszenie ma przypisanego właściciela, estymację, link do specyfikacji/PR oraz przypisanie do odpowiedniego epika i sprintu.

---

## 2. Definition of Done (DoD)

### 2.1 DoD dla artefaktu specyfikacji / dokumentacji
- [ ] Plik Markdown jest zgodny ze strukturą `specs/_szablony/` i przechodzi walidację lintera/CI (`sdd-pr-guard.yml`).
- [ ] Wszystkie linki pomiędzy Jirą, repozytorium GitHub i Confluence są aktualne.
- [ ] PR został zaakceptowany i zmergowany do gałęzi głównej.

### 2.2 DoD dla zadania implementacyjnego / Pull Requesta
Kod i zmiany zamykające zadanie z `tasks.md` uznajemy za **Gotowe**, gdy spełnione są **wszystkie** poniższe warunki:

1. **Zgodność ze specyfikacją i `constitution.md`:**
   - Zaimplementowano 100% kryteriów akceptacji (`AC`) przypisanych do danej user story `US` / zadania.
   - Cała logika biznesowa znajduje się w warstwie `Services` na backendzie (kontrolery bez logiki domenowej, aplikacja mobilna/web jako Thin Client — `NF-01.3`).
   - Brak komunikacji bezpośredniej do tabel innego modułu (wyłącznie przez serwis lub zdarzenie domenowe).
2. **Testy napisane przed kodem i przechodzące w CI (`NF-09`):**
   - Testy jednostkowe dla wszystkich reguł biznesowych `BR` i przejść stanów.
   - Testy integracyjne API dla ścieżek pozytywnych, błędów `RFC 9457`, uprawnień/IDOR (`HTTP 403`) oraz maskowania danych `NF-06`.
   - Dla operacji krytycznych współbieżnie (`Bookings`/`Wallet`) — test wielowątkowy/współbieżny potwierdzający `0` overbookingu i atomowość (`NF-10.1`–`NF-10.3`).
   - Dla zadań w tle — potwierdzona idempotentność (`NF-10.5`).
   - Zielony potok CI (build + wszystkie testy backendu i aplikacji mobilnej/webowej bez pominiętych asercji).
3. **Kontrakt API, baza i klient:**
   - Zaktualizowano `contracts/openapi.yaml` oraz wygenerowano klienta TypeScript w `mobile/src/api` (ADR-0006) w tym samym PR.
   - Jeśli zmieniono schemat bazy — dodano migrację EF Core i zaktualizowano dokumentację modelu danych.
4. **Bezpieczeństwo, prywatność, i18n i dostępność:**
   - Brak sekretów, haseł, tokenów oraz PII w kodzie i logach (`NF-04.5`).
   - Komunikaty UI i błędów w języku polskim (`pl-PL`), odseparowane do zasobów i18n (`NF-02.1`, `NF-02.2`).
   - Widoki mobilne wspierają tryb jasny/ciemny, skalowanie czcionek i czytniki ekranu (`NF-08.1`).
5. **Dokumentacja i proces w Jirze:**
   - Zaktualizowano dokumentację (jeśli implementacja wymusiła korektę w `spec.md`, `docs/` lub ADR).
   - Pull Request przeszedł Code Review (min. 1 akceptacja, a przy zmianie łamiącej kontrakt — zgoda osoby z frontu i backendu).
   - W Jirze podpięto link do PR, uzupełniono czas pracy (`Log Work`) i zmieniono status zadania na `Gotowe`.

### 2.3 DoD dla Inkrementu Sprintu (MVP / Wydanie)
- [ ] Wszystkie zaplanowane user stories sprintu spełniają DoD zadania (2.2) i są zmergowane na gałęzi głównej.
- [ ] Aplikacja mobilna (iOS/Android) oraz backend uruchamiają się na środowisku testowym/demo bez błędów krytycznych.
- [ ] Zaktualizowano macierz śledzenia wymagań (`04-testowa`) oraz Historię Zmian (`06-uzytkownika`).
- [ ] Inkrement został zaprezentowany na **Sprint Review** i omówiony na **Sprint Retrospective**.
