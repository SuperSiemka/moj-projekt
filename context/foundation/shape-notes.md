---
project: Studio Detailingowe — aplikacja webowa
context_type: greenfield
updated: 2026-06-03
quality_check: accepted
checkpoint:
  current_phase: 8
  phases_completed: [1, 2, 3, 4, 5, 6, 7]
  frs_drafted: 9
  quality_check_status: accepted
---

## Vision & Problem Statement

**Pain:** Właściciel studia detailingowego zarządza rezerwacjami, przyjęciem aut i protokołami ręcznie — narzędzia są rozrzucone (kalendarz, papier, SMS). Klient pyta telefonicznie o status i nie ma wglądu w postęp pracy.

**Person:** Jeden detailer (właściciel studia, solo).

**Moment:** Przy każdym przyjęciu auta — ustalanie terminu, dokumentowanie stanu pojazdu, komunikacja statusu do klienta, wydanie auta z protokołem.

**Cost today:** Brak jednego miejsca — kalendarz osobno, protokoły papierowe osobno, klient pyta o status przez telefon/SMS, brak dokumentacji zdjęciowej w jednym miejscu.

**Insight:** Studio solo nie potrzebuje platformy SaaS — potrzebuje dedykowanego narzędzia dla jednego studia, które łączy booking, protokoły i widok dla klienta w jednym miejscu.

## User & Persona

**Główny użytkownik (Detailer):** Właściciel studia, jedna osoba, zarządza wszystkim — kalendarzem, protokołami, checklistami, rezerwacjami. Loguje się przez panel administracyjny.

**Drugi aktor (Klient):** Nie zakłada konta. Dostaje od detailera unikalny link z tokenem — otwiera w przeglądarce i widzi stan swojej usługi (etap, zdjęcia przed/po, checklist postępu). Przy rezerwacji składa prośbę o termin — detailer potwierdza ręcznie.

## Access Control

- **Detailer:** Logowanie przez Google OAuth (to samo konto Google co integracja z Google Calendar). Jedno konto, brak podziału ról — MVP solo, jedna osoba.
- **Klient:** Brak konta. Dostęp przez unikalny link z tokenem (generowany przez detailera dla każdego zlecenia). Token daje dostęp tylko do konkretnego zlecenia — status, zdjęcia, etap.
- **Rezerwacja klienta:** Klient wybiera dostępny dzień z kalendarza (weekendy i zajęte dni zablokowane). Prośba o rezerwację wymaga ręcznego potwierdzenia przez detailera.
- **Google Calendar:** Po potwierdzeniu rezerwacji przez detailera — event tworzony automatycznie w Google Calendar detailera (synchronizacja jednostronna: app → Google Calendar).
- **Model:** Flat — detailer (Google OAuth) + klient bez konta (link z tokenem). Brak ról admin/pracownik.

## Functional Requirements

### Klient (publiczny)
- FR-001: Klient może przeglądać stronę studia (opis, usługi, cennik, galeria). Priority: must-have
  > Socrates: Kontrargument "social media zastępują stronę" — odrzucony. Pełna strona to profesjonalność i niezależność od platform.
- FR-002: Klient może złożyć prośbę o rezerwację — wybiera dzień z kalendarza (weekendy i zajęte dni zablokowane), typ usługi i podaje dane kontaktowe. Priority: must-have
  > Socrates: Kontrargument "klienci i tak dzwonią" — odrzucony. Formularz online to cel produktu, zastępuje telefon.
- FR-003: Klient może przez unikalny link (bez logowania) zobaczyć aktualny etap swojego zlecenia oraz zdjęcia (przed / w trakcie / po). Priority: must-have
  > Socrates: Kontrargument "SMS «gotowe» wystarczy" — odrzucony. Transparentność procesu to wyróżnik studia, klient widzi co dostaje zanim przyjedzie.

### Detailer (panel admina)
- FR-004: Detailer może przeglądać listę próśb o rezerwację i potwierdzać lub odrzucać każdą z nich. Priority: must-have
  > Socrates: Kontrargument "auto-potwierdzenie byłoby prostsze" — odrzucony. Solo studio musi mieć kontrolę nad obciążeniem, nie każdy dzień jest taki sam.
- FR-005: Po potwierdzeniu rezerwacji przez detailera event tworzony jest automatycznie w Google Calendar (bez żadnej ręcznej akcji). Priority: must-have
  > Socrates: Rozważano .ics export (ręczny) — odrzucone, wymagana automatyczność. Implementacja via n8n webhook (app → n8n → Google Calendar API).
  > Socrates: Rozważano .ics export (ręczny) — odrzucone, wymagana automatyczność. Implementacja via n8n webhook (app → n8n → Google Calendar API) korzystając z istniejącego n8n na VPS.
- FR-006: Detailer może tworzyć protokół przyjęcia auta zawierający zdjęcia (wymagane), opis stanu pojazdu i notatki. Priority: must-have
  > Socrates: Kontrargument "zdjęcia mogą spowalniać przyjęcie" — odrzucony. Zdjęcia w przyjęciu to dowód stanu auta i ochrona prawna detailera.
- FR-007: Detailer może prowadzić checklistę kilku stałych etapów usługi — odhaczać kolejne kroki, dodawać uwagi tekstowe i zdjęcia (zdjęcia dozwolone, niewymagane). Priority: must-have
  > Socrates: Rozważano ryzyko porzucenia checklisty przez detailera. Zakres ograniczony świadomie do kilku stałych etapów w v1 — konfigurowalna checklista w v2.
- FR-008: Detailer może tworzyć protokół wydania auta zawierający zdjęcia i opis stanu końcowego. Priority: must-have
  > Socrates: Rozważano pominięcie protokołu wydania w v1. Stoi — symetria z przyjęciem daje pełną ochronę prawną detailera (stan przed i po).
- FR-009: Detailer może zarządzać ustawieniami kalendarza — określać dni robocze, godziny pracy i ręcznie blokować wybrane terminy. Priority: must-have
  > Socrates: Rozważano hardcodowany harmonogram w v1. Stoi — detailer musi móc zmieniać harmonogram bez dotykania kodu.

## User Stories

### US-01: Rezerwacja przez klienta
**Given** klient odwiedza stronę studia i chce zarezerwować usługę,
**When** wypełnia formularz (wybiera dostępny dzień, typ usługi, podaje imię i kontakt) i zatwierdza,
**Then** detailer widzi nową prośbę o rezerwację w panelu z wszystkimi danymi klienta.

### US-02: Podgląd zlecenia przez klienta
**Given** klient otrzymał unikalny link do swojego zlecenia,
**When** otwiera link w przeglądarce (bez logowania),
**Then** widzi aktualny etap usługi, zdjęcia z protokołu przyjęcia oraz zdjęcia dodane w trakcie realizacji.

## Success Criteria

### Primary
Klient składa prośbę o rezerwację przez stronę → detailer potwierdza w panelu → event pojawia się w Google Calendar → detailer tworzy protokół przyjęcia ze zdjęciami → realizuje usługę odhaczając checklistę (z uwagami i zdjęciami) → klient przez unikalny link widzi etap i zdjęcia → detailer tworzy protokół wydania → pełny cykl bez papieru i SMS-ów.

### Secondary
Pełna strona publiczna studia (galeria, cennik, sekcje, formularz kontaktowy) zintegrowana z formularzem rezerwacji.

### Guardrails
- Dane klienta i zdjęcia nie mogą być dostępne dla niepowołanych osób. Tokeny klienckie muszą być kryptograficznie losowe i nieprzewidywalne. Zdjęcia serwowane tylko po walidacji tokenu.
- Kalendarz musi być spójny — dzień widoczny jako wolny musi być naprawdę wolny (brak podwójnych rezerwacji).

## Business Logic

Aplikacja udostępnia klientowi do rezerwacji wyłącznie te dni, w których suma czasów trwania już potwierdzonych usług i konfigurowalnych buforów między nimi nie przekracza 7-godzinnego limitu dnia roboczego.

**Szczegóły reguły:**
- Czas pracy: 7h dziennie (max). Detailer konfiguruje godziny startu/końca dnia.
- Slot = 20 minut (najmniejsza jednostka rezerwacji).
- Każda usługa ma skonfigurowany czas trwania (wielokrotność 20 min), ustawiany przy tworzeniu/edycji usługi.
- Bufor między zleceniami: konfigurowalny przez detailera (np. 20 min, 30 min).
- Aplikacja oblicza automatycznie ile zleceń mieści się w danym dniu na podstawie: skonfigurowanych usług + buforów + już potwierdzonych rezerwacji.
- Dzień blokowany (niedostępny dla klientów) gdy: brak wystarczającej liczby wolnych godzin na daną usługę LUB detailer ręcznie zablokował dzień LUB weekend.

## Non-Goals

- **Płatności online:** Stripe / PayU / Przelewy24 — płatność przy odbiorze. Integracja to v2.
- **Natywna aplikacja mobilna:** Tylko przeglądarka (responsywna). Native app = osobny projekt.
- **System rabatów / lojalności:** Kody promo, karty stałego klienta — nie w v1.
- **Multi-tenant / SaaS:** Dedykowane dla jednego studia. Wiele studiów / franczyza = inny produkt.

## Non-Functional Requirements

- **Prywatność danych:** Token klienta musi być kryptograficznie losowy (min. 128 bitów entropii) i unikalny per zlecenie. Zdjęcia i dane zlecenia serwowane wyłącznie po walidacji tokenu — brak dostępu bez prawidłowego tokenu.
- **Spójność kalendarza:** Dzień widoczny jako wolny w formularzu rezerwacji musi być faktycznie wolny w momencie składania prośby (brak podwójnych rezerwacji).
- **Upload zdjęć:** Aplikacja akceptuje zdjęcia do protokołów i checklisty; pliki przechowywane na VPS (20 GB storage). Limit rozmiaru pojedynczego zdjęcia do ustalenia downstream.
- **Powiadomienia email:** Po potwierdzeniu rezerwacji klient automatycznie otrzymuje email z unikalnym linkiem do swojego zlecenia.

## Forward: tech-stack
- Infrastruktura: VPS (n8n), domena na Hostido, 20 GB NVMe storage.
- n8n obsługuje integrację z Google Calendar API (webhook z app → n8n → Calendar).
- PWA (instalowalna strona): rozważana dla panelu detailera (admin), niekonieczna w v1 — do decyzji przy wyborze stacku.

## Timeline acknowledgment
Acknowledged on 2026-06-03: 8–12 tygodniowy MVP (pełny scope) wymaga systematycznej, wielomiesięcznej pracy po godzinach. Użytkownik zaakceptował świadomie.
