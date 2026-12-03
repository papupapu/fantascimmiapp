# Fantascimmiapp --- Diario di sviluppo

**Versione documento:** 0.1.0\
**Ultimo aggiornamento:** 3 dicembre 2026\
**Stato progetto:** definizione e pianificazione --- implementazione non
ancora verificata

## 1. Panoramica

Fantascimmiapp è un gestionale di fantacalcio pensato per iOS e Android,
con interfaccia premium e backend proprietario.

### Obiettivi iniziali

-   Gestione di più leghe e partecipanti.
-   Gestione delle squadre e delle rose.
-   Aste e assegnazione dei calciatori.
-   Formazioni, giornate, voti, bonus e malus.
-   Calendario, risultati e classifiche.
-   Preparazione alla pubblicazione su Apple App Store e Google Play.

## 2. Stack tecnologico proposto

  Area                    Tecnologia
  ----------------------- --------------------------------------------
  App mobile              React Native + Expo
  Linguaggio              TypeScript
  Styling                 NativeWind
  Navigazione             Expo Router
  Server state            TanStack Query
  Stato globale           Zustand
  Form e validazione      React Hook Form + Zod
  Backend                 NestJS
  Database                PostgreSQL
  ORM                     Prisma
  Autenticazione          JWT + refresh token
  Realtime                WebSocket
  Cache                   Redis (da valutare in base alle necessità)
  Build e distribuzione   EAS Build / EAS Submit

## 3. Decisioni e requisiti ancora da confermare

-   **Fonte dati calciatori e voti:** da scegliere (provider API,
    inserimento manuale o importazione CSV/Excel).
-   **Regolamento:** da definire (classico o personalizzabile).
-   **Aste:** da definire (live, manuali o entrambe).
-   **Identità grafica:** direzione premium dark, con antracite e
    accenti oro; palette e design system definitivi da realizzare.
-   **Nome e identificativi store:** Fantascimmiapp è il nome di
    progetto; bundle ID e package Android sono ancora da definire.

## 4. Registro sessioni

### Sessione 01 --- 3 dicembre 2026

**Stato:** pianificazione completata; nessuna implementazione tecnica
verificata.

Attività e decisioni: - Scelto il nome di progetto: Fantascimmiapp. -
Definite le piattaforme target: iOS e Android. - Scelto React Native con
Expo e TypeScript. - Scelto NativeWind per lo styling. - Proposto Expo
Router per la navigazione. - Proposti TanStack Query e Zustand per la
gestione dello stato. - Proposti NestJS, PostgreSQL e Prisma per il
backend. - Definita una prima architettura modulare per mobile e API. -
Abbozzato un primo modello dati Prisma con utenti, leghe, membri,
squadre, calciatori, rose, giornate, formazioni e transazioni. -
Identificate le aree funzionali: dashboard, squadre, aste, campionato e
classifiche.

Nota: lo schema Prisma discusso è un punto di partenza e richiede
revisione prima di essere usato in produzione. In particolare andranno
modellati correttamente offerte d'asta, partite reali, voti,
bonus/malus, vincoli di formazione, trasferimenti e autorizzazioni.

### Sessione 02 --- Da svolgere

Obiettivo: creare materialmente il repository e configurare l'ambiente
di sviluppo.

Attività previste: - \[ \] Creare repository Git `fantascimmiapp`. - \[
\] Creare app mobile Expo. - \[ \] Configurare TypeScript. - \[ \]
Configurare NativeWind secondo la versione compatibile con Expo e React
Native installati. - \[ \] Creare backend NestJS. - \[ \] Avviare
PostgreSQL in ambiente locale, preferibilmente con Docker. - \[ \]
Configurare Prisma e creare la prima migrazione. - \[ \] Verificare che
app mobile e backend si avviino correttamente.

## 5. Roadmap

-   [ ] Foundation: repository, ambiente, mobile, backend e database.
-   [ ] Autenticazione e profilo utente.
-   [ ] Creazione e gestione delle leghe.
-   [ ] Gestione squadre e rose.
-   [ ] Anagrafica calciatori e fonte dati.
-   [ ] Aste e transazioni.
-   [ ] Formazioni e gestione delle giornate.
-   [ ] Motore voti, bonus e malus.
-   [ ] Calendario, risultati e classifiche.
-   [ ] Test, sicurezza, osservabilità e ottimizzazione.
-   [ ] Build, beta testing e pubblicazione sugli store.

## 6. Registro decisioni tecniche

  ID        Decisione                               Stato
  --------- --------------------------------------- --------------------
  ADR-001   React Native + Expo per iOS e Android   Scelta
  ADR-002   TypeScript                              Scelta
  ADR-003   NativeWind                              Scelta
  ADR-004   NestJS per il backend                   Proposta accettata
  ADR-005   PostgreSQL + Prisma                     Proposta accettata
  ADR-006   Redis per cache/realtime support        Da valutare
  ADR-007   Provider per voti e statistiche         Da decidere
  ADR-008   Regolamento fantacalcio                 Da decidere
  ADR-009   Modalità asta                           Da decidere

## 7. Problemi e rischi aperti

-   Verificare disponibilità, licenze, costi e condizioni d'uso del
    provider di dati sportivi prima di basare il prodotto sui suoi dati.
-   Definire con precisione il regolamento e le regole di calcolo dei
    punteggi.
-   Progettare operazioni d'asta atomiche e sicure, evitando doppie
    assegnazioni o crediti spesi oltre il budget.
-   Applicare autorizzazioni lato backend per ogni risorsa e operazione
    di lega.
-   Definire privacy policy, termini di servizio, gestione account e
    requisiti degli store prima della pubblicazione.

## 8. Come aggiornare questo diario

All'inizio di ogni nuova sessione, allegare questo file e chiedere di
riprendere Fantascimmiapp dal diario.

Al termine della sessione, chiedere di: 1. aggiornare la data e il
numero della sessione; 2. registrare attività realmente completate e
verifiche effettuate; 3. elencare file e componenti creati o modificati;
4. aggiornare decisioni, problemi aperti e roadmap; 5. generare una
nuova versione scaricabile di `PROJECT_LOG.md`.

**Regola:** non segnare un'attività come completata solo perché è stata
pianificata o descritta. Deve essere stata eseguita e, quando possibile,
verificata.
