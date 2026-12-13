## Powiązanie z Jirą i SDD
- **Zadanie Jira (Epic / Story):** `PT2026SZRS-`
- **Modyfikowane pliki w `specs/`:** 
- **Docelowy status specyfikacji po merge:** `Do review` / `Zatwierdzona`
- **Recenzenci (min. 1 osoba z zespołu + PO):** @ , @

## Opis wprowadzonych zmian
- 

---

## Checklista Spec Review (zgodność z `specs/README.md`)
- [ ] **Format i hierarchia:** zachowano strukturę szablonu (`epik.md` / `funkcjonalnosc.md`), poprawne ID (`E<n>`, `F-<nn>`, `US-<nn>.<i>`) oraz priorytet MoSCoW (`Must` / `Should` / `Could` / `Won't`).
- [ ] **Format EARS i testowalność (`NF-09`):** każde kryterium akceptacji ma format `GDY … WTEDY …` lub `JEŻELI … TO …` i odpowiada co najmniej jednemu mierzalnemu testowi.
- [ ] **Czystość warstwy specyfikacji:** brak szczegółów implementacyjnych w `specs/` (brak nazw tabel, endpointów REST, frameworków czy bibliotek — trafiają do `*.plan.md` lub `docs/adr/`).
- [ ] **Spójność ze słownikiem i wymaganiami niefunkcjonalnymi:** użyto pojęć ze `specs/slownik.md` oraz poprawnych odwołań do `NF-xx` (m.in. Mobile-First `NF-01`, prywatność danych przed potwierdzeniem rezerwacji `NF-06`, obszar aglomeracji `NF-07`).
- [ ] **Zakres:** wypełniono sekcje `Zależności` oraz `Poza zakresem`.

## Checklista Definition of Ready (DoR — wymagana przed przejściem do planu i kodowania)
*Wypełnić przed zmianą statusu specyfikacji na `Zatwierdzona`:*
- [ ] **Zero otwartych pytań `[?]`:** wszystkie pytania `[?]` w pliku zostały wyjaśnione i usunięte (sekcja `## Otwarte pytania` zawiera `- brak`).
- [ ] **Brak kolizji między funkcjonalnościami:** zweryfikowano spójność z plikami zależnymi.
- [ ] **Uzupełnione metadane:** pola `Epik`, `Priorytet`, `Jira` (`PT2026SZRS-...`) i `Właściciel` są wypełnione.
- [ ] **Gotowość w Jirze:** po akceptacji PO historyjki `US-<nn>.<i>` mogą zostać utworzone jako Story pod odpowiednim Epikiem.