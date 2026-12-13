## Powiązanie z Jirą i SDD
- **Zadanie Jira (Story / Sub-task):** `PT2026SZRS-`
- **Specyfikacja (źródło prawdy):** `specs/E.../F-xx-....md`
- **Plan techniczny:** `specs/E.../F-xx-....plan.md`

## Opis zmian w kodzie
- 

## Jak przetestować zmianę
1. 
2. 

---

## Checklista Definition of Done (DoD)
- [ ] **Zgodność ze specyfikacją (SDD):** implementacja opiera się na zatwierdzonej specyfikacji i realizuje 100% kryteriów `GDY … WTEDY …` / `JEŻELI … TO …`; w razie zmiany wymagań najpierw zaktualizowano `specs/` osobnym PR-em.
- [ ] **Testy automatyczne (`NF-09`):** dodano testy jednostkowe i integracyjne pokrywające kryteria akceptacji; wszystkie testy przechodzą lokalnie oraz w CI.
- [ ] **Wymagania niefunkcjonalne:** zweryfikowano autoryzację ról, walidację po stronie serwera, brak wycieku danych wrażliwych (`NF-06`) oraz poprawny tryb ciemny w zmianach UI (`NF-08`).
- [ ] **Czystość kodu i Git:** brak sekretów w kodzie/logach; tytuł PR i commity spełniają Conventional Commits i zawierają klucz `PT2026SZRS-...`.
- [ ] **Aktualizacja statusu SDD:** jeśli to ostatni sub-task funkcjonalności, zaktualizowano jej status w `specs/` na `Zrealizowana`.