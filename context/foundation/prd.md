---
project: Studio Detailingowe — aplikacja webowa
version: 1
status: draft
created: 2026-06-03
context_type: greenfield
product_type: web-app
target_scale:
  users: small
  qps: low
  data_volume: small
timeline_budget:
  mvp_weeks: 10
  hard_deadline: null
  after_hours_only: true
---

## Vision & Problem Statement

Właściciel studia detailingowego zarządza rezerwacjami, przyjęciem aut i protokołami ręcznie — narzędzia są rozrzucone między kalendarzem, papierowymi protokołami i SMS-ami. Przy każdym przyjęciu auta detailer ustala termin telefonicznie, dokumentuje stan pojazdu na papierze, a klient pyta o status przez telefon nie mając żadnego wglądu w postęp pracy.

Dedykowane narzędzie dla jednego studia, które łączy rezerwacje, protokoły przyjęcia i wydania, checklistę realizacji oraz widok klienta w jednym miejscu, eliminuje papier i telefon z każdego etapu cyklu zlecenia — bez potrzeby budowania platformy SaaS dla wielu studiów.

## User & Persona

**Detailer (persona podstawowa):** Właściciel studia detailingowego, prowadzi studio solo. Zarządza całością operacji: przyjmuje rezerwacje, tworzy protokoły, realizuje usługi, wydaje auta. Korzysta z aplikacji przy każdym zleceniu — od potwierdzenia rezerwacji po protokół wydania.

**Klient (persona wtórna):** Właściciel auta oddający pojazd do studia. Nie zakłada konta — dostaje od detailera unikalny link do swojego zlecenia. Korzysta z aplikacji pasywnie: sprawdza etap realizacji, przegląda zdjęcia przed i po.

## Success Criteria

### Primary
Klient składa prośbę o rezerwację przez stronę studia → detailer potwierdza w panelu → event pojawia się w Google Calendar detailera automatycznie → detailer tworzy protokół przyjęcia auta ze zdjęciami → realizuje usługę odhaczając etapy checklisty → klient przez unikalny link widzi aktualny etap i zdjęcia → detailer tworzy protokół wydania → pełny cykl zlecenia przebiega bez papieru i SMS-ów.

### Secondary
Pełna strona publiczna studia (galeria, cennik, sekcje informacyjne, formularz kontaktowy) zintegrowana z formularzem rezerwacji.

### Guardrails
- Dane klienta i zdjęcia zlecenia nie mogą być dostępne dla osób niebędących właścicielem zlecenia ani detailerem.
- Dzień wyświetlany klientowi jako dostępny musi pozostawać dostępny do momentu złożenia prośby — brak podwójnych rezerwacji.

## User Stories

### US-01: Rezerwacja przez klienta

**Given** klient odwiedza stronę studia i chce zarezerwować usługę,
**When** wypełnia formularz (wybiera dostępny dzień, typ usługi, podaje imię i kontakt) i zatwierdza,
**Then** detailer widzi nową prośbę o rezerwację w panelu z wszystkimi danymi klienta.

### US-02: Podgląd zlecenia przez klienta

**Given** klient otrzymał unikalny link do swojego zlecenia,
**When** otwiera link w przeglądarce (bez logowania),
**Then** widzi aktualny etap usługi, zdjęcia z protokołu przyjęcia oraz zdjęcia dodane w trakcie realizacji.

## Functional Requirements

### Klient (publiczny)
- FR-001: Klient może przeglądać stronę studia (opis, usługi, cennik, galeria). Priority: must-have
  > Socrates: Kontrargument "social media zastępują stronę" — odrzucony. Pełna strona to profesjonalność i niezależność od platform.
- FR-002: Klient może złożyć prośbę o rezerwację — wybiera dzień z kalendarza (weekendy i zajęte dni zablokowane), typ usługi i podaje dane kontaktowe. Priority: must-have
  > Socrates: Kontrargument "klienci i tak dzwonią" — odrzucony. Formularz online to cel produktu, zastępuje telefon.
- FR-003: Klient może przez unikalny link (bez logowania) zobaczyć aktualny etap swojego zlecenia oraz zdjęcia (przed / w trakcie / po). Priority: must-have
  > Socrates: Kontrargument "SMS «gotowe» wystarczy" — odrzucony. Transparentność procesu to wyróżnik studia, klient widzi co dostaje zanim przyjedzie.

### Detailer (panel administracyjny)
- FR-004: Detailer może przeglądać listę próśb o rezerwację i potwierdzać lub odrzucać każdą z nich. Priority: must-have
  > Socrates: Kontrargument "auto-potwierdzenie byłoby prostsze" — odrzucony. Solo studio musi mieć kontrolę nad obciążeniem, nie każdy dzień jest taki sam.
- FR-005: Po potwierdzeniu rezerwacji przez detailera event tworzony jest automatycznie w Google Calendar detailera (bez żadnej ręcznej akcji). Priority: must-have
  > Socrates: Rozważano .ics export (ręczny) — odrzucone, wymagana automatyczność. Implementacja via n8n webhook (app → n8n → Google Calendar API) korzystając z istniejącego n8n na VPS.
- FR-006: Detailer może tworzyć protokół przyjęcia auta zawierający zdjęcia (wymagane), opis stanu pojazdu i notatki. Priority: must-have
  > Socrates: Kontrargument "zdjęcia mogą spowalniać przyjęcie" — odrzucony. Zdjęcia w przyjęciu to dowód stanu auta i ochrona prawna detailera.
- FR-007: Detailer może prowadzić checklistę kilku stałych etapów usługi — odhaczać kolejne kroki, dodawać uwagi tekstowe i zdjęcia (zdjęcia dozwolone, niewymagane). Priority: must-have
  > Socrates: Rozważano ryzyko porzucenia checklisty przez detailera. Zakres ograniczony świadomie do kilku stałych etapów w v1 — konfigurowalna checklista w v2.
- FR-008: Detailer może tworzyć protokół wydania auta zawierający zdjęcia i opis stanu końcowego. Priority: must-have
  > Socrates: Rozważano pominięcie protokołu wydania w v1. Stoi — symetria z przyjęciem daje pełną ochronę prawną detailera (stan przed i po).
- FR-009: Detailer może zarządzać ustawieniami kalendarza — określać dni robocze, godziny pracy i ręcznie blokować wybrane terminy. Priority: must-have
  > Socrates: Rozważano hardcodowany harmonogram w v1. Stoi — detailer musi móc zmieniać harmonogram bez dotykania kodu.

## Non-Functional Requirements

- **Bezpieczeństwo dostępu do zlecenia:** Token klienta powiązany ze zleceniem musi być nieprzewidywalny — posiadanie tokenu jednego zlecenia nie może pozwolić na odgadnięcie tokenów innych zleceń. Zdjęcia i dane zlecenia dostępne wyłącznie po walidacji prawidłowego tokenu.
- **Spójność kalendarza:** Dzień wyświetlany klientowi jako dostępny musi pozostawać dostępny do momentu złożenia prośby — aplikacja nie może zaakceptować rezerwacji na dzień, który stał się zajęty między wyświetleniem kalendarza a zatwierdzeniem formularza.
- **Trwałość zdjęć:** Zdjęcia dodane do protokołów i checklisty muszą być dostępne do wglądu przez klienta przez cały czas trwania zlecenia i po jego zakończeniu.
- **Powiadomienie po potwierdzeniu:** Klient otrzymuje email z unikalnym linkiem do zlecenia niezwłocznie po potwierdzeniu rezerwacji przez detailera.

## Business Logic

Aplikacja udostępnia klientowi do rezerwacji wyłącznie te dni, w których suma czasów trwania już potwierdzonych usług i konfigurowalnych buforów między nimi nie przekracza 7-godzinnego limitu dnia roboczego.

Detailer konfiguruje czas trwania każdej usługi w wielokrotnościach 20-minutowych slotów oraz wielkość bufora między zleceniami. Aplikacja oblicza na tej podstawie, które dni mają wystarczającą liczbę wolnych godzin dla wybranej przez klienta usługi i udostępnia je w kalendarzu rezerwacji. Dzień jest niedostępny gdy nie mieści wybranej usługi z buforem, gdy detailer ręcznie go zablokował, lub gdy przypada na weekend lub dzień poza skonfigurowanymi godzinami pracy.

## Access Control

- **Detailer:** Logowanie przez Google OAuth — jedno konto, jedno studio. Pełny dostęp do panelu administracyjnego: zarządzanie rezerwacjami, tworzenie i edycja protokołów, checklista, ustawienia kalendarza.
- **Klient:** Brak konta. Dostęp do pojedynczego zlecenia wyłącznie przez unikalny link z tokenem wygenerowanym per zlecenie. Token daje dostęp tylko do danych tego jednego zlecenia — statusu, zdjęć, etapu.
- **Rezerwacja:** Klient składa prośbę przez formularz publiczny bez logowania. Każda prośba wymaga ręcznego potwierdzenia przez detailera — brak automatycznego zatwierdzenia.
- **Model ról:** Flat — detailer i klient-bez-konta. Brak ról pracownik / recepcja / admin.

## Non-Goals

- **Brak płatności online:** Płatność odbywa się przy odbiorze auta. Integracja z procesorem płatności online to v2.
- **Brak natywnej aplikacji mobilnej:** Aplikacja działa w przeglądarce (responsywna na urządzeniach mobilnych). Natywna aplikacja mobilna to osobny projekt.
- **Brak systemu rabatów i lojalności:** Kody promocyjne, karty stałego klienta — poza zakresem v1.
- **Brak multi-tenant / SaaS:** Aplikacja jest dedykowana dla jednego studia. Obsługa wielu studiów lub franczyzy to inny produkt.

## Open Questions

1. **Maksymalny rozmiar pojedynczego zdjęcia:** Limit rozmiaru pliku dla zdjęć przesyłanych do protokołów i checklisty nie został określony. Właściciel: detailer. Blokuje: konfigurację uploadu przed wdrożeniem.
2. **Treść stałych etapów checklisty:** FR-007 zakłada kilka stałych etapów w v1, ale ich liczba i nazwy nie zostały zdefiniowane. Właściciel: detailer. Blokuje: implementację checklisty.
3. **Acceptance Criteria dla US-01 i US-02:** User stories nie zawierają formalnych kryteriów akceptacji. Do uzupełnienia przed implementacją. Właściciel: detailer.
