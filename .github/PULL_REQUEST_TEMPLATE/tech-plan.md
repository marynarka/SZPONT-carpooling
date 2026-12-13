## Powiązanie z Jirą i SDD
- **Zadanie Jira:** `PT2026SZRS-`
- **Zatwierdzona specyfikacja bazowa:** `specs/E.../F-xx-....md` (status: `Zatwierdzona`)
- **Plik planu / ADR:** `specs/E.../F-xx-....plan.md` / `docs/adr/XXXX-....md`

## Podsumowanie decyzji technicznych
- 

---

## Checklista przeglądu planu (bramka przed implementacją)
- [ ] **Zgodność z zatwierdzoną specyfikacją:** plan nie zmienia wymagań biznesowych bez wcześniejszego PR-a aktualizującego `F-xx.md`.
- [ ] **Konwencje danych:** kwoty przewidziano jako liczby całkowite w groszach (`*_minor`), a czas w UTC (ISO 8601).
- [ ] **Kontrakt API i bezpieczeństwo:** zaplanowano aktualizację OpenAPI, obsługę błędów w standardzie Problem Details (RFC 9457), weryfikację ról oraz ukrywanie danych wrażliwych przed potwierdzeniem rezerwacji (`NF-06`).
- [ ] **Transakcyjność i testowalność (`NF-09`):** przewidziano atomowe aktualizacje puli miejsc/portfela oraz izolację zależności zewnętrznych na potrzeby testów automatycznych.
- [ ] **Sub-taski w Jirze:** rozpisano zadania techniczne w projekcie `PT2026SZRS` pod powiązanym Story.