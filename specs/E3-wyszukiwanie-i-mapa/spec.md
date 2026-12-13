# Specyfikacja modułu E3: Wyszukiwanie i mapa

## 1. Metadane

| Pole | Wartość |
| --- | --- |
| **ID modułu** | `E3` (`F-20`–`F-26`) |
| **Epik w Jirze** | Do podpięcia po utworzeniu epików `E1`–`E6` |
| **Zadanie źródłowe** | [PT2026SZRS-12](https://devtools.wi.pb.edu.pl/jira/browse/PT2026SZRS-12) |
| **Priorytet (MoSCoW)** | MVP: `F-20`, `F-21`, `F-22` (`Must`) · Kolejne etapy: `F-23`, `F-24`, `F-25` (`Should`), `F-26` (`Could`) |
| **Status SDD** | Szkic wstępny |
| **Moduły backendu** | `Search` (zależy od `Rides`, `Moderation`, `Admin`) |
| **Powiązane wymagania FR** | `FR-20.1`–`FR-26.2` (21 wymagań, w tym 10 `Must`) |
| **Powiązane reguły BR** | `BR-14`, `BR-23`–`BR-25`, `BR-27`, `BR-33`, `BR-40` |
| **Powiązane wymagania NF** | `NF-03.1`, `NF-03.2`, `NF-03.3`, `NF-06.2`, `NF-07.1`, `NF-08.2`, `NF-08.3` |

---

## 2. Kontekst, cel i granice zakresu

### 2.1 Problem i wartość biznesowa
Umożliwienie pasażerowi (np. Kinga, Tomasz) szybkiego znalezienia pasującego przejazdu, oceny szczegółów oferty oraz przeglądania wyników na liście i na mapie — bez ujawniania dokładnych prywatnych adresów kierowcy przed potwierdzeniem rezerwacji.

### 2.2 Aktorzy i role
| Aktor / Rola | Uprawnienie kontekstowe / rola globalna | Główne akcje |
| --- | --- | --- |
| Pasażer | `User` | Wyszukiwanie przejazdów, sortowanie, filtrowanie, podgląd mapy, zapisywanie alertów |
| System | Zadanie po `RidePublished` | Dopasowywanie nowych ofert do zapisanych alertów |

### 2.3 W zakresie (In Scope)
- **MVP (`Must`):** `F-20` Wyszukiwanie w promieniu 1 km (skąd, dokąd, data), `F-21` Lista wyników (karty, sortowanie po godzinie/cenie/ocenie, widok mapy), `F-22` Szczegóły przejazdu z mapą trasy i przyciskiem „Zarezerwuj”.
- **Po MVP:** `F-23` Filtry (`Should`), `F-24` Dopasowanie „po drodze” w korytarzu ≤ 500 m (`Should`), `F-25` Lokalizacja GPS i wybór punktu na mapie (`Should`), `F-26` Alerty wyszukiwania (`Could`).

### 2.4 Poza zakresem (Out of Scope)
- Ujawnianie dokładnych współrzędnych prywatnych kierowcy przed potwierdzeniem rezerwacji (`NF-06.2`), ciągłe śledzenie GPS w tle.

---

## 3. User stories

- **`US-03.1` (`F-20`, `F-21`, `F-22`, `Must`):** Jako pasażer chcę wyszukać przejazdy (skąd, dokąd, data), przełączać widok listy i mapy, sortować oferty oraz obejrzeć szczegóły trasy i kierowcy, aby wybrać odpowiedni kurs w ≤ 4 krokach (≤ 60 s).
- **`US-03.2` (`F-23`, `Should`):** Jako pasażer chcę filtrować wyniki (maks. cena, przedział godzin, preferencje, min. ocena, tylko zweryfikowani) i widzieć aktywne filtry, aby szybko zawęzić listę.
- **`US-03.3` (`F-24`, `Should`):** Jako pasażer chcę znajdować przejazdy „po drodze” (≤ 500 m od trasy, wsiadanie przed wysiadaniem) z podglądem odległości dojścia pieszo i proporcjonalną ceną, aby mieć większy wybór ofert.
- **`US-03.4` (`F-25`, `Should`):** Jako użytkownik chcę użyć bieżącej lokalizacji lub wskazać punkt na mapie, z zachowaniem pełnej ręcznej obsługi przy odmowie zgody GPS.
- **`US-03.5` (`F-26`, `Could`):** Jako pasażer chcę zapisać do 5 alertów wyszukiwania i otrzymać powiadomienie po pojawieniu się pasującego przejazdu.

---

## 4. Wymagania funkcjonalne (FR) i specyfikacja EARS

- **Kryteria wyszukiwania (`FR-20.1`–`FR-20.5`, `BR-23`, `BR-24`, `BR-27`, `BR-40`):**
  - *Gdy* pasażer wysyła zapytanie ze „skąd”, „dokąd” i datą, system zwraca wyłącznie przejazdy `Scheduled`, z `seatsAvailable > 0`, w wybranym dniu od bieżącej godziny, z wyłączeniem własnych przejazdów wyszukującego, blokad z `user_blocks` oraz ogłoszeń ukrytych moderacyjnie (`NF-11.5`).
  - *Gdy* w MVP zapytanie używa wyszukiwania bazowego, system dopasowuje oferty o starcie i celu w promieniu `search_radius_m` (domyślnie 1 km).
- **Dopasowanie „po drodze” i alerty (`FR-24.1`–`FR-26.2`, `BR-25`, `BR-33`):**
  - *Gdy* aktywne jest dopasowanie „po drodze”, system dopasowuje trasy w odległości ≤ `route_match_radius_m` (500 m), gdzie `pickup_fraction < dropoff_fraction`, i wylicza cenę proporcjonalnie do odcinka.
  - *Jeśli* użytkownik ma już 5 aktywnych alertów i próbuje dodać kolejny, to system odrzuca żądanie (`409`).

---

## 5. Reguły biznesowe, walidacja i przypadki brzegowe

| Scenariusz brzegowy / błąd | Reguła | Kod HTTP | Kod biznesowy (`code`) |
| --- | --- | --- | --- |
| Punkty wyszukiwania poza obszarem miasta | `NF-07.1` | `409` | `OUTSIDE_SERVICE_AREA` |
| Próba utworzenia > 5 aktywnych alertów | `BR-33` | `409` | `ALERT_LIMIT_EXCEEDED` |
| Odmowa uprawnień lokalizacji GPS po stronie klienta | `FR-25.2` | `—` | Ręczne wpisanie adresu lub wskazanie na mapie działa bez błędu |

---

## 6. Wymagania niefunkcjonalne, bezpieczeństwo i prywatność (NFR / RODO)

- **Wydajność przestrzenna (`NF-03.1`–`NF-03.3`):** WGS 84 + indeksy GiST w PostGIS; p95 ≤ 250 ms, p99 ≤ 500 ms przy 500 RPS i ≥ 100 000 przejazdów; cache geokodowania ≥ 80% (TTL 24 h); dopasowanie alertów ≤ 5 s (p99).
- **Prywatność trasy (`NF-06.2`):** przed potwierdzeniem rezerwacji zwracany jest wyłącznie ogólny obszar (promień ≥ 300 m) lub sugerowany punkt wsiadania/wysiadania z odległością pieszą.
- **UX (`NF-08.2`, `NF-08.3`):** ścieżka wyszukania do rezerwacji ≤ 4 kroki (≤ 60 s); reakcja UI na filtry i mapę ≤ 150 ms.

---

## 7. Powiązania z architekturą, modelem danych i kontraktem API

- **Encje bazodanowe:** `rides` (indeksy GiST i B-tree), `search_alerts`, `user_blocks`, `system_settings`.
- **Zdarzenia domenowe:** subskrybuje `RidePublished` (sprawdzenie `search_alerts`).
- **Endpointy REST:** `GET /rides/search`, `GET /geocoding/search?q=`, `GET /geocoding/reverse?lat&lng`, `GET /me/alerts`, `POST /me/alerts`, `DELETE /me/alerts/{id}`.

---

## 8. Kryteria akceptacji (Given / When / Then)

- **`AC-03.1`:** Given przejazd A w promieniu 1 km oraz własny przejazd B wyszukującego, When `GET /rides/search`, Then wynik zawiera przejazd A (bez prywatnych współrzędnych i telefonu), a pomija przejazd B.
- **`AC-03.2`:** Given trasa A→C i zapytanie pasażera od C→A, When wyszukiwanie „po drodze”, Then przejazd nie pasuje (`pickup_fraction >= dropoff_fraction`).
- **`AC-03.3`:** Given użytkownik posiada 5 aktywnych alertów, When `POST /me/alerts`, Then `409 Conflict`.

---

## 9. Otwarte kwestie (`[NEEDS CLARIFICATION]`)

- `[NEEDS CLARIFICATION]` Sposób informowania użytkownika o dopasowaniach do zapisanych alertów (`F-26`), jeśli powiadomienia push (`F-34`) są na etapie `Should` lub wyłączone (z `PT2026SZRS-11`).

---

## 10. Bramka jakościowa specyfikacji (Checklista DoR przed `plan.md`)

- [ ] Wszystkie `FR` i `BR` modułu `E3` mają pokrycie w `US` oraz `AC`.
- [ ] Potwierdzono maskowanie dokładnych punktów krańcowych (`NF-06.2`) w odpowiedzi `GET /rides/search`.
- [ ] Specyfikacja przeszła `Spec Review` na Pull Requeście.
