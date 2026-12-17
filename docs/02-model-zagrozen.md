# 02. Model zagrożeń — Zielona Trasa

> **Zasada czytania:** `[STAN OBECNY]` opisuje wyłącznie zachowanie widoczne w repozytorium. `[PROJEKT DOCELOWY BAW]` jest planem i nie oznacza wdrożonej ochrony.

## 1. Zakres, aktywa i granice zaufania

### [STAN OBECNY]

Zakres analizy obejmuje kod API, logikę rezerwacji, dostęp do PostgreSQL, integrację z zewnętrznym API i komunikację przeglądarki z backendem:

- [backend/src/app.ts](../backend/src/app.ts) — trasy HTTP, CORS, JSON, lokalna obsługa błędów.
- [backend/src/reservations.ts](../backend/src/reservations.ts) — parsowanie wejścia i reguły tworzenia rezerwacji.
- [backend/src/reservationStore.ts](../backend/src/reservationStore.ts) — Prisma, transakcja, blokada advisory i zapytanie o kolizję.
- [backend/src/carbonIntensity.ts](../backend/src/carbonIntensity.ts) — żądania i parsowanie danych UK Carbon Intensity API.
- [frontend/src/App.tsx](../frontend/src/App.tsx) — `fetch`, stan interfejsu, formularze i `localStorage` dla motywu.

Aktywa obecne: dostępność i poprawność rezerwacji, dane o czasie i ładowarce, dostępność API i bazy, integralność danych prognozy oraz konfiguracja połączenia z bazą. W obecnym schemacie nie ma danych kont użytkowników ani tokenów.

### [PROJEKT DOCELOWY BAW]

Dodatkowe aktywa: dane identyfikacyjne kont, hashe haseł, role i statusy kont, relacja właściciela rezerwacji, tokeny/sesje, wpisy audytowe i ich integralność. Każdy punkt przekroczenia granicy zaufania powinien mieć zdefiniowaną walidację, autoryzację i obsługę błędu.

| Granica | [STAN OBECNY] | [PROJEKT DOCELOWY BAW] |
|---|---|---|
| Przeglądarka ↔ REST API | Dane przesyłane przez `fetch`; CORS ogranicza origin, ale trasy nie wymagają logowania. | HTTPS, uwierzytelnienie tras prywatnych i walidacja po stronie serwera; token przesyłany zgodnie z decyzją architektoniczną. |
| REST API ↔ PostgreSQL | Prisma i `DATABASE_URL`; brak danych kont w schemacie. | Minimalne uprawnienia DB, ochrona sekretu połączenia, kontrola dostępu do danych według roli i właściciela. |
| REST API ↔ UK Carbon Intensity API | Żądanie HTTPS z timeoutem; zewnętrzna odpowiedź jest parsowana i częściowo walidowana. | Nadal traktować upstream jako niezaufany; ograniczać zakres, zasoby, ufać tylko zweryfikowanym polom i jawnie obsługiwać awarie/stare dane. |
| Środowisko uruchomieniowe ↔ konfiguracja | Backend korzysta ze zmiennych środowiskowych; przykłady konfiguracji są w `.env.example`. | Sekrety dostarczać z bezpiecznego magazynu środowiska; rotować i nie umieszczać ich w logach, artefaktach ani frontendzie. |

## 2. Rejestr zagrożeń

Oceny prawdopodobieństwa i skutków są wstępne, jakościowe: **N** — niskie, **Ś** — średnie, **W** — wysokie. Poziom ryzyka jest priorytetem do potwierdzenia podczas analizy i testów, nie wynikiem pomiaru. Status `zrealizowane` dotyczy tylko istniejącego mechanizmu, `do implementacji` oznacza brakującą pracę, a `poza kodem` — analizę lub decyzję wymagającą artefaktu/procesu poza implementacją.

| # | Zagrożenie | Granica / komponent | Konsekwencje | Prawd. | Skutki | Ryzyko | Proponowany mechanizm ochrony | Status |
|---:|---|---|---|:---:|:---:|:---:|---|---|
| 1 | Brak uwierzytelniania pozwala anonimowo wywoływać trasy rezerwacji. | Przeglądarka ↔ [app.ts](../backend/src/app.ts) | Tworzenie, odczyt lub anulowanie rezerwacji przez niezidentyfikowanego klienta; brak możliwości przypisania odpowiedzialności. | W | W | W | **[PROJEKT DOCELOWY BAW]** Uwierzytelnianie tras prywatnych, JWT/sesje zgodnie z zatwierdzonym projektem, publiczny dostęp tylko do jawnie publicznych danych. | **[STAN OBECNY]** Brak auth. **[PROJEKT DOCELOWY BAW]** Do implementacji. |
| 2 | BOLA/IDOR: manipulowanie ID rezerwacji, zwłaszcza przy `DELETE /api/reservations/:id`. | Klient ↔ [app.ts](../backend/src/app.ts), [reservationStore.ts](../backend/src/reservationStore.ts) | Anulowanie cudzej rezerwacji; ujawnienie szczegółów przez listę wszystkich rezerwacji. | W | W | W | **[PROJEKT DOCELOWY BAW]** Sprawdzać właściciela lub uprawnienie ADMIN dla każdego obiektu; właściciela brać z tożsamości uwierzytelnionej, nie z body ani parametru. | **[STAN OBECNY]** Brak kontroli właściciela. **[PROJEKT DOCELOWY BAW]** Do implementacji. |
| 3 | Brute force i enumeracja kont na planowanym logowaniu. | Klient ↔ przyszłe endpointy auth | Przejęcie konta, ujawnienie istnienia adresów e-mail lub przeciążenie procesu logowania. | Ś | W | W | **[PROJEKT DOCELOWY BAW]** Ograniczenia prób i tempo żądań, odpowiedzi nieujawniające istnienia konta, bezpieczne hashowanie haseł, monitoring i procedura odzyskiwania. | **[STAN OBECNY]** Poza kodem — endpoint logowania nie istnieje. **[PROJEKT DOCELOWY BAW]** Do implementacji. |
| 4 | Wyciek, słaby podpis lub niewłaściwe przechowywanie JWT; ryzyko XSS/CSRF zależne od transportu tokena. | Przeglądarka ↔ API; przyszły mechanizm auth | Podszycie się pod użytkownika lub administratora; dostęp do prywatnych rezerwacji i operacji administracyjnych. | Ś | W | W | **[PROJEKT DOCELOWY BAW]** Stosować zatwierdzony transport i rotację, mocny sekret/klucz, krótkie ważności, weryfikację `iss`/`aud`/`exp`, unieważnianie sesji oraz ochronę przed XSS/CSRF adekwatną do modelu. Access token w pamięci ogranicza trwałe przechowywanie, ale nadal wymaga ochrony przed XSS; cookie refresh wymaga polityki CSRF. | **[STAN OBECNY]** Poza kodem — JWT nie istnieje. **[PROJEKT DOCELOWY BAW]** Decyzja zatwierdzona; implementacja do wykonania. |
| 5 | Eskalacja roli lub mass assignment przy tworzeniu/edycji profilu. | Klient ↔ przyszłe endpointy profilu/admina | Eskalacja `USER` → `ADMIN`, blokowanie innych kont lub obejście reguł dostępu. | Ś | W | W | **[PROJEKT DOCELOWY BAW]** Whitelistować pola wejściowe; roli nie przyjmować z publicznej rejestracji/profilu; zmiany ról i blokady kont ograniczyć do ADMIN i audytować. | **[STAN OBECNY]** Poza kodem — brak kont i ról. **[PROJEKT DOCELOWY BAW]** Do implementacji. |
| 6 | Publiczne `GET /api/reservations` ujawnia szczegóły rezerwacji; model może później dodać PII. | API ↔ przeglądarka; [app.ts](../backend/src/app.ts) | Obecnie ujawnienie terminów i lokalizacji ładowarek; po rozbudowie ryzyko ujawnienia właściciela lub danych konta. | W | Ś | W | **[PROJEKT DOCELOWY BAW]** Rozdzielić publiczny harmonogram anonimowych slotów od listy własnych rezerwacji; nie zwracać PII w danych publicznych; dostęp admina jawnie ograniczyć. | **[STAN OBECNY]** Ekspozycja istnieje. **[PROJEKT DOCELOWY BAW]** Rozdzielenie do implementacji. |
| 7 | Manipulacja, błędna odpowiedź lub niedostępność UK Carbon Intensity API. | Integracja zewnętrzna ↔ [carbonIntensity.ts](../backend/src/carbonIntensity.ts) | Błędne rekomendacje, brak prognozy, nadmierne zużycie zasobów lub pozorna pewność przy niekompletnych danych. | Ś | Ś | Ś | **[STAN OBECNY]** HTTPS, timeout 10 s, kontrola kształtu, zakresu procentów i wyrównania slotów; trasy zwracają `503` przy awarii/braku pełnego okna. **[PROJEKT DOCELOWY BAW]** Dodać limity rozmiaru/zakresu, monitorowanie świeżości, jawne oznaczenie danych niekompletnych i testy kontraktu upstream. | **[STAN OBECNY]** Częściowo zrealizowane. **[PROJEKT DOCELOWY BAW]** Dalsza weryfikacja do wykonania. |
| 8 | Wyścig przy równoległych rezerwacjach albo niepoprawne założenie o blokadzie. | API ↔ PostgreSQL; [reservations.ts](../backend/src/reservations.ts), [reservationStore.ts](../backend/src/reservationStore.ts) | Podwójne zajęcie slotu, jeśli blokada lub sprawdzenie nakładania nie zadziała w rzeczywistej bazie. `hashtext` zwraca 32-bitowy hash, więc kolizja może zserializować różne ładowarki (spadek współbieżności); sama kolizja nie rozróżnia dwóch żądań tej samej ładowarki i nie zastępuje testu gwarancji transakcji. | Ś | W | W | **[STAN OBECNY]** Blokada transakcyjna `pg_advisory_xact_lock(hashtext(chargerId))` i zapytanie o nakładanie; testy jednostkowe używają pustej blokady. **[PROJEKT DOCELOWY BAW]** Dodać test współbieżności na PostgreSQL i ocenić klucz blokady oraz dodatkowe ograniczenie integralności. | **[STAN OBECNY]** Mechanizm zrealizowany. **[PROJEKT DOCELOWY BAW]** Test DB do implementacji/weryfikacji. |
| 9 | Niepełna walidacja wejścia lub niekontrolowana treść błędów/logów. | Klient ↔ [app.ts](../backend/src/app.ts), [reservations.ts](../backend/src/reservations.ts) | Odrzucenie nietypowego payloadu może być niespójne; nadmiarowe dane mogą zwiększyć koszty, a szczegóły w logach ułatwić rozpoznanie środowiska. | Ś | Ś | Ś | **[STAN OBECNY]** Rezerwacje walidują obiekt, ID, datę i godziny; trasy zwracają generyczne błędy 500, szczegół błędu trafia do `console.error`. **[PROJEKT DOCELOWY BAW]** Użyć jawnych schematów, limitu body i paginacji; utrzymywać odpowiedzi generyczne oraz logi ustrukturyzowane, ograniczone i bez sekretów. | **[STAN OBECNY]** Walidacja częściowo zrealizowana; stack trace nie jest zwracany w JSON. **[PROJEKT DOCELOWY BAW]** Uzupełnić i zweryfikować. |
| 10 | Podatność lub kompromitacja zależności, także `devDependencies`. | Łańcuch budowania i uruchomienia; manifesty i lockfile | Wykonanie kodu w procesie budowania/serwera, wyciek danych albo przerwa w działaniu; zależności deweloperskie mogą wpływać na pipeline i artefakty. | Ś | W | W | **[PROJEKT DOCELOWY BAW]** Wykonać i udokumentować `npm audit`/weryfikację CVE dla zależności produkcyjnych i deweloperskich, ocenić wersje lockfile i użycie, ustalić proces aktualizacji. | **[STAN OBECNY]** Poza kodem — manifesty i lockfile istnieją, ale audyt nie jest udokumentowany. **[PROJEKT DOCELOWY BAW]** Analiza do wykonania. |
| 11 | Ujawnienie sekretów lub błędna konfiguracja CORS. | Środowisko ↔ backend; przeglądarka ↔ [app.ts](../backend/src/app.ts) | Przejęcie bazy przy wycieku `DATABASE_URL`; błędny origin zwiększa możliwość odczytu odpowiedzi przez niepożądane strony. CORS sam nie blokuje bezpośrednich żądań ani nie zastępuje auth. | Ś | W | W | **[STAN OBECNY]** Konfiguracja przez env; CORS używa `FRONTEND_URL` albo localhost. **[PROJEKT DOCELOWY BAW]** Sekrety z vaulta/środowiska, rotacja, lista originów bez wildcardu produkcyjnego, osobna walidacja auth i ograniczenie uprawnień DB. | **[STAN OBECNY]** Konfiguracja CORS zrealizowana; ustawień produkcyjnych nie potwierdzono. **[PROJEKT DOCELOWY BAW]** Utwardzenie poza kodem i w konfiguracji. |
| 12 | Brak dziennika zdarzeń bezpieczeństwa i rozliczalności operacji. | Backend ↔ baza/logowanie | Trudność wykrycia i odtworzenia zmian ról, dostępu administracyjnego, nieudanych logowań i anulowania rezerwacji; słabsza obsługa incydentu. | Ś | W | W | **[PROJEKT DOCELOWY BAW]** Dodać append-only `AuditLog`, rejestrować istotne sukcesy i odmowy, actor/target/outcome/czas; ograniczyć dostęp, retencję i metadata, bez haseł/tokenów. | **[STAN OBECNY]** Brak audit logu. **[PROJEKT DOCELOWY BAW]** Do implementacji. |

## 3. Zatwierdzone decyzje architektoniczne (MVP)

### [STAN OBECNY]

JWT, hashowanie haseł, biblioteka walidacji i role nie są obecnie zaimplementowane.

### [PROJEKT DOCELOWY BAW]

1. **JWT i sesje:** krótki `accessToken` (~15 min) przechowywany w pamięci React i wysyłany jako `Authorization: Bearer`; `refreshToken` (~7 dni) w ciasteczku `HttpOnly`, `SameSite=Lax`, `Secure` w produkcji. W bazie przechowywany jest hash SHA-256 refresh tokena z rotacją i unieważnieniem w `RefreshToken`.
2. **Hashowanie haseł:** `bcryptjs`, cost factor 12 dla MVP. Migracja do `argon2` (Argon2id) jest przyszłym ulepszeniem i elementem Security Debt do ponownej oceny.
3. **Walidacja:** `zod` dla wejścia API i odpowiedzi zewnętrznego API, w tym `generationmix`.
4. **Role:** trzy kategorie: `GUEST`, `USER`, `ADMIN`. `GUEST` oznacza niezalogowanego; docelowy enum `Role` w bazie przechowuje wyłącznie `USER` i `ADMIN`.

## 4. Miejsce na analizę OWASP Top 10:2025

### [STAN OBECNY]

Ten dokument nie przypisuje zagrożeń do kategorii OWASP Top 10:2025, ponieważ oficjalna lista nie została tu zweryfikowana.

### [PROJEKT DOCELOWY BAW]

Uzupełnić poniższą analizę dopiero po sprawdzeniu oficjalnej listy OWASP Top 10:2025. Nie kopiować nazw ani numeracji z wcześniejszych edycji. Dla każdej zweryfikowanej kategorii opisać kontekst Zielonej Trasy, dowody w kodzie/konfiguracji, ryzyko i rozdzielone zabezpieczenia obecne oraz planowane.

| Kategoria — do wprowadzenia po oficjalnej weryfikacji | Dotyczy? i uzasadnienie | Dowody / lokalizacja | Ryzyko | [STAN OBECNY] | [PROJEKT DOCELOWY BAW] |
|---|---|---|---|---|---|
| Do uzupełnienia | Do analizy | Do wskazania | Do oceny | Do oceny | Do zaplanowania |
