# 01. Projekt systemu — Zielona Trasa

**Projekt/zespół:** Zielona Trasa (`zielona-trasa-baw`)  
**Skład:** Michał Zając (188961), Marcin Wąsik (173733)

> **Zasada czytania:** `[STAN OBECNY]` opisuje wyłącznie rozwiązania widoczne w repozytorium. `[PROJEKT DOCELOWY BAW]` opisuje plan, a nie funkcjonalność już zaimplementowaną.

## 1. Przeznaczenie i funkcjonalności

### [STAN OBECNY]

„Zielona Trasa” pomaga zaplanować ładowanie samochodu elektrycznego w okresie, gdy brytyjski miks energetyczny zawiera większy udział czystej energii. Frontend pokazuje miks dla trzech dni, znajduje najczystsze ciągłe okno ładowania o długości od 1 do 6 godzin oraz umożliwia tworzenie, przeglądanie i anulowanie rezerwacji ładowarek. Rezerwacje są przechowywane w PostgreSQL. Prognoza pochodzi z UK Carbon Intensity API.

Architektura implementacji znajduje się w [backend/src/app.ts](../backend/src/app.ts), [backend/src/carbonIntensity.ts](../backend/src/carbonIntensity.ts), [backend/src/reservations.ts](../backend/src/reservations.ts), [backend/src/reservationStore.ts](../backend/src/reservationStore.ts) i [frontend/src/App.tsx](../frontend/src/App.tsx). Obecny schemat bazy nie zawiera kont użytkowników ani ról: [backend/prisma/schema.prisma](../backend/prisma/schema.prisma).

### [PROJEKT DOCELOWY BAW]

Utrzymać funkcje planowania energii i rezerwacji, dodając uwierzytelnianie i autoryzację dla trzech kategorii: `GUEST` (niezalogowany), `USER` (kierowca EV) oraz `ADMIN` (administrator). `USER` dziedziczy publiczne uprawnienia `GUEST` i może zarządzać własnymi rezerwacjami. `ADMIN` ma pełny zakres administracyjny, w tym zarządzanie ładowarkami, użytkownikami i logami bezpieczeństwa. Goście widzą wyłącznie dane publiczne, w tym oś zajętości bez danych osobowych.

## 2. Architektura i granice zaufania

### [STAN OBECNY]

```mermaid
flowchart LR
  subgraph TB1["Granica 1 — klient niezaufany"]
    User["Użytkownik"]
    SPA["SPA — React / TypeScript / Vite"]
    User <-->|"Interakcja UI"| SPA
  end

  subgraph TB2["Granica 2 — backend REST API"]
    API["Express 5 / TypeScript"]
    Reservations["Rezerwacje — reservations.ts / reservationStore.ts"]
    Energy["Miks energii — carbonIntensity.ts"]
    Prisma["Prisma Client"]
    API --> Reservations
    API --> Energy
    Reservations --> Prisma
  end

  subgraph TB3["Granica 3 — PostgreSQL"]
    DB[("Charger<br/>Reservation")]
  end

  subgraph TB4["Granica 4 — zewnętrzne API"]
    Carbon["UK Carbon Intensity API"]
  end

  SPA -->|"HTTP / JSON; VITE_API_URL"| API
  Prisma -->|"SQL; DATABASE_URL"| DB
  Energy -->|"/generation/{from}/{to}"| Carbon
  Carbon -->|"generationmix"| Energy

  style TB1 stroke-dasharray: 6 4
  style TB2 stroke-dasharray: 6 4
  style TB3 stroke-dasharray: 6 4
  style TB4 stroke-dasharray: 6 4
```

### [PROJEKT DOCELOWY BAW]

```mermaid
flowchart LR
  subgraph TB1["Granica 1 — klient niezaufany"]
    User["GUEST / USER / ADMIN"]
    SPA["SPA — React / TypeScript / Vite"]
    User <-->|"Interakcja UI"| SPA
  end

  subgraph TB2["Granica 2 — backend REST API"]
    API["Express 5 / TypeScript<br/>CORS + Helmet* + rate limiting* + zod*"]
    Auth["Auth / RBAC*<br/>JWT + bcryptjs + 3 role"]
    Reservations["Moduł rezerwacji<br/>reservations.ts / reservationStore.ts"]
    Energy["Moduł miksu energii<br/>carbonIntensity.ts<br/>bez zapisu do DB"]
    Audit["AuditLog*"]
    Prisma["Prisma 6"]
    API --> Auth
    Auth --> Reservations
    Auth --> Audit
    API --> Energy
    Reservations --> Prisma
    Audit --> Prisma
  end

  subgraph TB3["Granica 3 — PostgreSQL"]
    DB[("Charger / Reservation<br/>User* / RefreshToken* / AuditLog*")]
  end

  subgraph TB4["Granica 4 — zewnętrzne API"]
    Carbon["UK Carbon Intensity API<br/>/generation/{from}/{to}<br/>generationmix · 3 dni · sloty 30 min"]
  end

  SPA -->|"HTTPS / CORS / JSON + JWT* / HttpOnly cookie*"| API
  Prisma -->|"SQL / TLS (Prisma Client)"| DB
  Energy -->|"HTTPS; timeout 10 s"| Carbon
  Carbon -->|"Odpowiedź walidowana zod*"| Energy

  classDef planned fill:#fff3e0,stroke:#b26a00,stroke-width:2px
  class Auth,Audit planned
  style TB1 stroke-dasharray: 6 4
  style TB2 stroke-dasharray: 6 4
  style TB3 stroke-dasharray: 6 4
  style TB4 stroke-dasharray: 6 4
```

Elementy oznaczone `*` są **[PROJEKT DOCELOWY BAW]**, a nie stan obecny. Moduł miksu energetycznego nie zapisuje prognoz w bazie.

## 3. Przypadki użycia — UML w Mermaid

Diagram jest zapisem UML use case w Mermaid. Linie aktor–przypadek użycia są zwykłymi asocjacjami bez grotów; generalizacja `USER` → `GUEST` i relacja `<<extend>>` są oznaczone osobno.

```mermaid
flowchart LR
  GUEST["GUEST — niezalogowany"]
  USER["USER — kierowca EV"]
  ADMIN["ADMIN — administrator"]

  subgraph PUBLIC["Publiczne przypadki użycia"]
    UC_ENERGY(["Przeglądanie miksu energetycznego<br/>[STAN OBECNY]"])
    UC_WINDOW(["Wyznaczanie najlepszego okna ładowania (1–6 h)<br/>[STAN OBECNY]"])
    UC_CHARGERS(["Przeglądanie listy ładowarek<br/>[STAN OBECNY]"])
    UC_SLOTS(["Przeglądanie osi zajętości ładowarek (bez PII)<br/>[PROJEKT DOCELOWY BAW]"])
    UC_REGISTER(["Rejestracja<br/>[PROJEKT DOCELOWY BAW]"])
    UC_LOGIN(["Logowanie<br/>[PROJEKT DOCELOWY BAW]"])
  end

  subgraph AUTH["Przypadki użycia po uwierzytelnieniu — [PROJEKT DOCELOWY BAW]"]
    UC_CREATE_OWN(["Tworzenie własnej rezerwacji"])
    UC_BROWSE_OWN(["Przeglądanie własnych rezerwacji"])
    UC_CANCEL_OWN(["Anulowanie własnej rezerwacji"])
    UC_PROFILE(["Zarządzać własnym profilem"])
    UC_LOGOUT(["Wylogowanie"])
    UC_ALL_RES(["Przeglądanie i anulowanie wszystkich rezerwacji"])
    UC_CHARGER_MGMT(["Zarządzanie ładowarkami (CRUD + status)"])
    UC_USERS(["Zarządzanie użytkownikami (role, blokada konta)"])
    UC_AUDIT(["Przeglądanie logów bezpieczeństwa (AuditLog)"])
  end

  USER --|> GUEST

  GUEST --- UC_ENERGY
  GUEST --- UC_WINDOW
  GUEST --- UC_CHARGERS
  GUEST --- UC_SLOTS
  GUEST --- UC_REGISTER
  GUEST --- UC_LOGIN

  USER --- UC_CREATE_OWN
  USER --- UC_BROWSE_OWN
  USER --- UC_PROFILE
  USER --- UC_LOGIN
  USER --- UC_LOGOUT
  UC_CANCEL_OWN -.->|"<<extend>>"| UC_BROWSE_OWN

  ADMIN --- UC_ENERGY
  ADMIN --- UC_WINDOW
  ADMIN --- UC_CHARGERS
  ADMIN --- UC_SLOTS
  ADMIN --- UC_LOGIN
  ADMIN --- UC_LOGOUT
  ADMIN --- UC_ALL_RES
  ADMIN --- UC_CHARGER_MGMT
  ADMIN --- UC_USERS
  ADMIN --- UC_AUDIT
```

### [STAN OBECNY]

Istnieją widoki Start, Energia, Najlepszy czas i Rezerwacje. Aplikacja nie rozróżnia kont ani ról; obecne trasy rezerwacji są dostępne bez uwierzytelnienia.

### [PROJEKT DOCELOWY BAW]

Granice uprawnień wynikają z tabeli RBAC poniżej. `GUEST` jest niezalogowany, a role przechowywane w bazie to `USER` i `ADMIN`.

## 4. Model RBAC

### [STAN OBECNY]

W obecnym kodzie nie ma RBAC. `GET /api/reservations`, `POST /api/reservations` i `DELETE /api/reservations/:id` nie wymagają tożsamości; lista zwraca rezerwacje wraz z ładowarką, a usuwanie przyjmuje dowolne ID.

### [PROJEKT DOCELOWY BAW]

`—` oznacza brak uprawnienia. Reguła właściciela jest sprawdzana po stronie backendu na podstawie uwierzytelnionej tożsamości, a nie `userId` z żądania.

| Zasób / akcja | GUEST | USER | ADMIN |
|---|---|---|---|
| Miks energii i najlepsze okno — odczyt | Publiczny odczyt | Dziedziczy publiczny odczyt | Publiczny odczyt |
| Katalog ładowarek i publiczna oś zajętości bez PII — odczyt | Odczyt | Dziedziczy publiczny odczyt | Odczyt |
| Rejestracja / logowanie | Rejestracja i logowanie | Logowanie | Logowanie |
| Wylogowanie / unieważnienie bieżącej sesji | — | Własna sesja | Własna sesja |
| Własne rezerwacje — utworzenie / odczyt / anulowanie | — | Własne; anulowanie wyłącznie przez właściciela | Wszystkie |
| Wszystkie rezerwacje — odczyt / anulowanie | — | — | Tak; dostęp audytowany |
| Ładowarki — odczyt | Publiczny katalog | Dziedziczy publiczny odczyt | Wszystkie |
| Ładowarki — utworzenie / odczyt / edycja / usunięcie (CRUD) | — | — | Tak; usunięcie preferencyjnie jako wyłączenie |
| Ładowarki — zmiana statusu | — | — | Tak |
| Własny profil — odczyt / edycja dozwolonych pól | — | Własny | Własny |
| Użytkownicy — odczyt / blokada konta | — | — | Tak |
| Role — odczyt / zmiana | — | — | Tak; nie może usunąć ani zablokować ostatniego administratora |
| AuditLog — zapis | —; wyłącznie systemowy zapis | —; wyłącznie systemowy zapis | —; wyłącznie systemowy zapis |
| AuditLog — odczyt / modyfikacja | — | — | Odczyt; bez edycji i usuwania |
| RefreshToken — użycie / unieważnienie | — | Własna sesja | Własna sesja; unieważnianie sesji w ramach obsługi incydentu |

`USER` dziedziczy uprawnienia publiczne `GUEST`. `ADMIN` ma pełny zakres administracyjny. Publiczna oś zajętości zawiera tylko anonimowe sloty, bez identyfikatora rezerwacji, konta ani danych kontaktowych.

## 5. Docelowy model relacyjny

### [STAN OBECNY]

Istnieją `Charger` i `Reservation`. `Charger` nie ma statusu, a `Reservation` nie ma właściciela. Rezerwacja jest powiązana z ładowarką; usunięcie ładowarki usuwa jej rezerwacje kaskadowo.

### [PROJEKT DOCELOWY BAW]

Diagram pokazuje projekt docelowy. `RefreshToken` jest opcjonalny i zależy od decyzji o sposobie utrzymywania sesji.

```mermaid
erDiagram
  USER ||--o{ RESERVATION : owns
  CHARGER ||--o{ RESERVATION : hosts
  USER o|--o{ AUDIT_LOG : acts
  USER ||--o{ REFRESH_TOKEN : has

  USER {
    String id PK
    String email UK "PII"
    String passwordHash "HASH"
    Role role
    Boolean isActive
    DateTime createdAt
    DateTime updatedAt
  }

  CHARGER {
    String id PK
    String name UK
    String location
    ChargerStatus status "planned"
    DateTime createdAt
    DateTime updatedAt
  }

  RESERVATION {
    String id PK
    String chargerId FK
    String userId FK "planned; PII*"
    DateTime startTime "UTC"
    DateTime endTime "UTC"
    DateTime createdAt
  }

  AUDIT_LOG {
    String id PK
    String actorUserId FK "nullable; PII*"
    String action
    String targetType
    String targetId "nullable"
    String outcome
    String ipAddress "nullable; PII"
    Json metadata "nullable; sanitized, no secrets"
    DateTime createdAt
  }

  REFRESH_TOKEN {
    String id PK
    String userId FK
    String tokenHash UK "SHA-256; HASH"
    DateTime expiresAt
    DateTime revokedAt "nullable"
    String replacedByTokenId FK "nullable; self-reference"
    DateTime createdAt
  }

  REFRESH_TOKEN o|--o| REFRESH_TOKEN : replaces
```

Planowane enumy:

```prisma
enum Role {
  USER
  ADMIN
}

enum ChargerStatus {
  AVAILABLE
  MAINTENANCE
  DISABLED
}
```

W docelowym schemacie `Role` obejmuje wyłącznie zalogowane konta. `GUEST` jest niezalogowanym podmiotem, nie wartością zapisywaną w `User.role`.

### Dane wymagające szczególnej ochrony

| Dane | [STAN OBECNY] | [PROJEKT DOCELOWY BAW] — zasady ochrony i przechowywania |
|---|---|---|
| `DATABASE_URL` i inne sekrety | Backend wczytuje konfigurację z environment; `.env.example` zawiera przykładową wartość. | Przechowywać poza repozytorium i frontendem; ograniczyć dostęp, rotować, nie logować. |
| E-mail użytkownika i pola profilu | Brak modelu konta. | `email` jest PII; minimalizować dane i nie dodawać zbędnych pól, takich jak imię, nazwisko, numer telefonu czy adres. Ograniczyć dostęp, ustalić retencję i procedurę usunięcia. |
| `passwordHash` | Brak. | Nigdy nie przechowywać hasła jawnego; użyć zatwierdzonego, odpornego hashowania haseł; ograniczyć odczyt do procesu uwierzytelniania. |
| Rezerwacja, `userId`, czas i ładowarka | Rezerwacja zawiera ładowarkę i przedział czasu; `userId` nie istnieje. | `userId` i terminy są danymi wrażliwymi (`PII*`); szczegóły widoczne wyłącznie dla właściciela i ADMIN. Publicznie udostępniać tylko minimalne sloty zajętości. |
| IP w AuditLog | Brak AuditLog. | `ipAddress` jest PII; zbierać tylko w uzasadnionym zakresie, ograniczyć dostęp i ustalić retencję. |
| `AuditLog.metadata` | Brak. | Sanityzować i whitelistować pola; nigdy nie zapisywać haseł, tokenów, sekretów ani całych payloadów żądań. |
| Refresh token | Brak. | Przechowywać unikalny hash SHA-256, nie token jawny; ustalić wygaśnięcie, rotację i unieważnienie. |

## 6. Projekt REST API

### [STAN OBECNY]

Poniższe trasy istnieją w [backend/src/app.ts](../backend/src/app.ts). Wymagania roli nie są obecnie egzekwowane; obecne API nie ma uwierzytelniania.

### [PROJEKT DOCELOWY BAW]

Wiersze oznaczone „nowy” są propozycją kontraktu do zatwierdzenia. Kody błędów dla nowych tras są kontraktem projektowym, nie aktualnym zachowaniem.

| Metoda | Ścieżka | Status | Wejście → wyjście | Kody HTTP | Rola / reguła właściciela |
|---|---|---|---|---|---|
| `GET` | `/health` | [STAN OBECNY] | Bez wejścia → `{status}` | `200` | Publiczny; nie ujawnia konfiguracji ani sekretów |
| `GET` | `/api/chargers` | [STAN OBECNY] → [PROJEKT DOCELOWY BAW] | Bez wejścia → katalog ładowarek | Obecnie `200`, `500`; docelowo także `503` w razie niedostępności | Publiczny odczyt; bez danych użytkownika |
| `GET` | `/api/chargers/:id/availability?from=&to=` | [PROJEKT DOCELOWY BAW] — nowy | Zakres czasu → przedziały zajętości bez ID rezerwacji i PII | `200`, `400`, `404`, `503` | Publiczny; walidowany zakres, tylko zanonimizowane sloty |
| `GET` | `/api/reservations` | [STAN OBECNY] → [PROJEKT DOCELOWY BAW] | Obecnie bez wejścia → wszystkie rezerwacje z ładowarką; docelowo → własne rezerwacje USER albo wszystkie ADMIN | Obecnie `200`, `500`; docelowo `200`, `401`, `500` | `USER`: wyłącznie własne (`userId` z JWT); `ADMIN`: wszystkie |
| `POST` | `/api/reservations` | [STAN OBECNY] → [PROJEKT DOCELOWY BAW] | JSON `{chargerId,startTime,hours}` → utworzona rezerwacja | Obecnie `201`, `400`, `404`, `409`, `500`; docelowo także `401`, `403` | Docelowo `USER`; `userId` wyłącznie z tożsamości serwerowej, nigdy z body |
| `DELETE` | `/api/reservations/:id` | [STAN OBECNY] → [PROJEKT DOCELOWY BAW] | ID w ścieżce → brak treści | Obecnie `204`, `404`, `500`; docelowo także `401`, `403` | Docelowo `USER` tylko właściciel albo `ADMIN`; sprawdzić dostęp do obiektu przed operacją |
| `GET` | `/api/energy-mix` | [STAN OBECNY] → [PROJEKT DOCELOWY BAW] | Bez wejścia → trzy dni miksu i pokrycie prognozy | Obecnie `200`, `503`; docelowo bez zmiany kontraktu | Publiczny |
| `GET` | `/api/best-charging-window?hours=1..6` | [STAN OBECNY] → [PROJEKT DOCELOWY BAW] | `hours` → okno i pokrycie | Obecnie `200`, `400`, `503`; docelowo bez zmiany kontraktu | Publiczny |
| `POST` | `/api/auth/register` | [PROJEKT DOCELOWY BAW] — nowy | JSON `{email,password}` → bezpieczny profil, bez `passwordHash` | `201`, `400`, `409`, `429` | Publiczny; nadaje wyłącznie rolę `USER` |
| `POST` | `/api/auth/login` | [PROJEKT DOCELOWY BAW] — nowy | JSON `{email,password}` → access token i/lub sesja zgodnie z decyzją | `200`, `400`, `401`, `429` | Publiczny; ograniczenie prób i jednolite błędy logowania |
| `POST` | `/api/auth/refresh` | [PROJEKT DOCELOWY BAW] — nowy, zależny od decyzji | Token refresh zgodnie z wybranym transportem → nowy access token/sesja | `200`, `401`, `403`, `429` | Własna ważna sesja; rotacja i unieważnianie |
| `POST` | `/api/auth/logout` | [PROJEKT DOCELOWY BAW] — nowy | Unieważnienie bieżącej sesji → potwierdzenie | `204`, `401` | Uwierzytelniony użytkownik; tylko własna sesja |
| `GET` | `/api/me` | [PROJEKT DOCELOWY BAW] — nowy | Bez wejścia → dozwolone pola profilu | `200`, `401` | `USER` lub `ADMIN`; wyłącznie własny profil |
| `PATCH` | `/api/me` | [PROJEKT DOCELOWY BAW] — nowy | Whitelist pól profilu → zaktualizowany profil | `200`, `400`, `401`, `409` | Własny profil; bez pola `role`, `isActive` i `passwordHash` |
| `POST` | `/api/chargers` | [PROJEKT DOCELOWY BAW] — nowy | JSON danych ładowarki → utworzona ładowarka | `201`, `400`, `401`, `403`, `409` | Wyłącznie `ADMIN` |
| `PATCH` | `/api/chargers/:id` | [PROJEKT DOCELOWY BAW] — nowy | Whitelist edytowalnych pól → ładowarka | `200`, `400`, `401`, `403`, `404` | Wyłącznie `ADMIN` |
| `DELETE` | `/api/chargers/:id` | [PROJEKT DOCELOWY BAW] — nowy | ID w ścieżce → potwierdzenie; preferowane wyłączenie zamiast fizycznego kasowania | `204`, `401`, `403`, `404`, `409` | Wyłącznie `ADMIN` |
| `GET` | `/api/admin/users` | [PROJEKT DOCELOWY BAW] — nowy | Paginacja/filtry → minimalne pola kont | `200`, `400`, `401`, `403` | Wyłącznie `ADMIN`; bez `passwordHash` i tokenów |
| `PATCH` | `/api/admin/users/:id` | [PROJEKT DOCELOWY BAW] — nowy | Whitelist `role`, `isActive` → bezpieczny profil | `200`, `400`, `401`, `403`, `404` | Wyłącznie `ADMIN`; zmiana roli/blokada konta audytowana |
| `GET` | `/api/admin/audit-logs` | [PROJEKT DOCELOWY BAW] — nowy | Paginacja/filtry → wpisy audytowe | `200`, `400`, `401`, `403` | Wyłącznie `ADMIN`; tylko odczyt, dostęp audytowany |

## 7. Wymagania bezpieczeństwa według komponentów

### [STAN OBECNY]

- **Frontend:** komunikuje się z API przez `fetch`; motyw zapisuje w `localStorage`. Nie przechowuje tokenów, bo uwierzytelnianie nie istnieje.
- **Backend:** ma lokalną walidację rezerwacji i transakcyjną blokadę ładowarki, ale nie ma uwierzytelniania, RBAC ani audit logu.
- **Baza:** PostgreSQL przez Prisma; schemat nie zawiera kont, ról ani tokenów.
- **Integracja:** Carbon Intensity API jest odpytywane przez HTTPS z limitem czasu i kontrolą kształtu danych.
- **Konfiguracja:** wartości środowiskowe są wczytywane po stronie backendu; CORS ogranicza origin do `FRONTEND_URL` lub domyślnego localhost. CORS nie jest kontrolą autoryzacji.

### [PROJEKT DOCELOWY BAW]

- **Frontend:** nie traktować ukrywania elementów UI jako kontroli dostępu; przechowywać krótki `accessToken` (~15 min) w pamięci React, a `refreshToken` (~7 dni) przesyłać ciasteczkiem `HttpOnly`, `SameSite=Lax`, `Secure` w produkcji; obsłużyć wygaśnięcie sesji.
- **Backend:** uwierzytelniać każdą trasę prywatną, egzekwować RBAC i właściciela po stronie serwera, walidować wejście i zewnętrzne `generationmix` przez zod, stosować Helmet i rate limiting oraz ograniczać rozmiar żądań i tempo prób logowania.
- **Baza:** stosować minimalne uprawnienia, ochronę połączenia i kopii zapasowych; ograniczyć retencję PII; nie zapisywać jawnych haseł ani tokenów.
- **Integracja zewnętrzna:** traktować dane jako niezaufane, ograniczać timeout/zakres, kontrolować schemat i obsługiwać niedostępność bez ujawniania szczegółów wewnętrznych.
- **Konfiguracja i operacje:** przechowywać sekrety poza repozytorium, stosować produkcyjny origin CORS, TLS, aktualizacje zależności, monitorowanie, procedurę incydentu i retencję logów.

## 8. Analiza OWASP Top 10:2025

### [STAN OBECNY]

W repozytorium nie przedstawiono w tej dokumentacji zweryfikowanej analizy kategorii OWASP Top 10:2025.

### [PROJEKT DOCELOWY BAW]

Miejsce na osobną analizę po sprawdzeniu oficjalnej listy OWASP Top 10:2025. Nie przypisano tu nazw ani numerów kategorii.

| Kategoria z oficjalnej listy — do uzupełnienia po weryfikacji | Znaczenie dla Zielonej Trasy | Dowody w kodzie/konfiguracji | Ocena ryzyka i uzasadnienie | Zabezpieczenia obecne / planowane |
|---|---|---|---|---|
| Do uzupełnienia | Do analizy | Do wskazania | Do analizy | Do rozdzielenia na stan obecny i projekt docelowy |
