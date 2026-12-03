# Fantascimmiapp — Diario di sviluppo

**Versione documento:** 0.2.0  
**Ultimo aggiornamento:** 3 dicembre 2026  
**Stato progetto:** repository e scaffold iniziali creati; avvio dei progetti e configurazione ambiente ancora da verificare

## 1. Panoramica

Fantascimmiapp è un gestionale di fantacalcio pensato per iOS e Android, con interfaccia premium e backend proprietario.

### Obiettivi iniziali

- Gestione di più leghe e partecipanti.
- Gestione delle squadre e delle rose.
- Aste e assegnazione dei calciatori.
- Formazioni, giornate, voti, bonus e malus.
- Calendario, risultati e classifiche.
- Preparazione alla pubblicazione su Apple App Store e Google Play.

## 2. Stack tecnologico proposto

| Area | Tecnologia |
|---|---|
| App mobile | React Native + Expo |
| Linguaggio | TypeScript |
| Styling | NativeWind |
| Navigazione | Expo Router |
| Server state | TanStack Query |
| Stato globale | Zustand |
| Form e validazione | React Hook Form + Zod |
| Backend | NestJS |
| Database | PostgreSQL |
| ORM | Prisma |
| Autenticazione | JWT + refresh token |
| Realtime | WebSocket |
| Cache | Redis (da valutare in base alle necessità) |
| Build e distribuzione | EAS Build / EAS Submit |

Lo stack è l'architettura di riferimento; le librerie non ancora installate o configurate non sono da considerarsi completate.

## 3. Decisioni e requisiti ancora da confermare

- **Fonte dati calciatori e voti:** da scegliere (provider API, inserimento manuale o importazione CSV/Excel).
- **Regolamento:** da definire (classico o personalizzabile).
- **Aste:** da definire (live, manuali o entrambe).
- **Identità grafica:** direzione premium dark, con antracite e accenti oro; palette e design system definitivi da realizzare.
- **Nome e identificativi store:** Fantascimmiapp è il nome di progetto; bundle ID e package Android sono ancora da definire.

## 4. Stato repository e struttura attuale

Repository Git locale `fantascimmiapp`, branch `main`.

- **Commit iniziale registrato:** `5631c95` — `add project log`.
- **Stato Git verificato:** working tree pulito, nessuna modifica in sospeso.
- **File tracciati:** `.editorconfig`, `.gitignore`, `PROJECT_LOG.md` e scaffold dei progetti `api/` e `mobile/`.

Struttura verificata tramite `git ls-files`:

```text
fantascimmiapp/
├── .git/
├── .editorconfig
├── .gitignore
├── PROJECT_LOG.md
├── api/
│   ├── .agents/...
│   ├── .gitattributes
│   ├── .gitignore
│   ├── package.json
│   ├── package-lock.json
│   ├── nest-cli.json
│   ├── tsconfig.json
│   ├── src/
│   └── test/
└── mobile/
    ├── app.json
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    ├── src/
    └── assets/
```

Nota: la struttura sopra riassume i file tracciati; `api/.agents/` contiene le skill e i riferimenti NestJS generati/presenti nello scaffold. Non risultano ancora verificati `docker-compose.yml`, una cartella `packages/` o un `README.md` nella root.

## 5. Registro sessioni

### Sessione 01 — 3 dicembre 2026

**Stato:** pianificazione completata.

Attività e decisioni:
- Scelto il nome di progetto: Fantascimmiapp.
- Definite le piattaforme target: iOS e Android.
- Scelto React Native con Expo e TypeScript.
- Scelto NativeWind per lo styling.
- Proposto Expo Router per la navigazione.
- Proposti TanStack Query e Zustand per la gestione dello stato.
- Proposti NestJS, PostgreSQL e Prisma per il backend.
- Definita una prima architettura modulare per mobile e API.
- Abbozzato un primo modello dati Prisma con utenti, leghe, membri, squadre, calciatori, rose, giornate, formazioni e transazioni.
- Identificate le aree funzionali: dashboard, squadre, aste, campionato e classifiche.

Nota: lo schema Prisma discusso è un punto di partenza e richiede revisione prima di essere usato in produzione. In particolare andranno modellati correttamente offerte d'asta, partite reali, voti, bonus/malus, vincoli di formazione, trasferimenti e autorizzazioni.

### Sessione 02 — 3 dicembre 2026

**Stato:** repository e scaffold iniziali creati; esecuzione dei servizi non ancora verificata.

Attività completate e verificate:
- Creato il repository Git locale `fantascimmiapp`.
- Creati gli scaffold iniziali per l'app Expo nella cartella `mobile/` e per il backend NestJS nella cartella `api/`.
- Inserito `PROJECT_LOG.md` nella root del repository.
- Risolto il problema Git relativo alla cartella `api/` annidata; il contenuto di `api/` risulta ora tracciato dal repository principale.
- Eseguito il primo commit: `5631c95 add project log`.
- Verificato `git status`: branch `main`, working tree pulito.
- Verificato `git ls-files`: presenti i file di configurazione e gli scaffold di `api/` e `mobile/`.

Non ancora verificato:
- Avvio in sviluppo del backend NestJS (`npm run start:dev`).
- Avvio del bundler Expo (`npx expo start`).
- Compatibilità e configurazione NativeWind con la versione Expo installata.
- PostgreSQL locale tramite Docker.
- Installazione e configurazione Prisma e prima migrazione.

## 6. Roadmap

### Foundation

- [x] Repository Git inizializzato.
- [x] Struttura monorepo iniziale creata (`api/` e `mobile/`).
- [x] App Expo generata.
- [x] Backend NestJS generato.
- [x] Diario inserito nel repository.
- [x] Primo commit effettuato.
- [ ] Verificare avvio del backend NestJS.
- [ ] Verificare avvio dell'app Expo.
- [ ] Configurare NativeWind secondo le versioni effettivamente installate.
- [ ] Preparare PostgreSQL in ambiente locale, preferibilmente con Docker.
- [ ] Configurare Prisma e creare la prima migrazione.
- [ ] Verificare comunicazione e configurazione base tra app e API.

### Funzionalità prodotto

- [ ] Autenticazione e profilo utente.
- [ ] Creazione e gestione delle leghe.
- [ ] Gestione squadre e rose.
- [ ] Anagrafica calciatori e fonte dati.
- [ ] Aste e transazioni.
- [ ] Formazioni e gestione delle giornate.
- [ ] Motore voti, bonus e malus.
- [ ] Calendario, risultati e classifiche.
- [ ] Test, sicurezza, osservabilità e ottimizzazione.
- [ ] Build, beta testing e pubblicazione sugli store.

## 7. Registro decisioni tecniche

| ID | Decisione | Stato |
|---|---|---|
| ADR-001 | React Native + Expo per iOS e Android | Scelta |
| ADR-002 | TypeScript | Scelta |
| ADR-003 | NativeWind | Scelta |
| ADR-004 | NestJS per il backend | Proposta accettata; scaffold creato |
| ADR-005 | PostgreSQL + Prisma | Proposta accettata; da configurare |
| ADR-006 | Redis per cache/realtime support | Da valutare |
| ADR-007 | Provider per voti e statistiche | Da decidere |
| ADR-008 | Regolamento fantacalcio | Da decidere |
| ADR-009 | Modalità asta | Da decidere |

## 8. Problemi e rischi aperti

- Verificare disponibilità, licenze, costi e condizioni d'uso del provider di dati sportivi prima di basare il prodotto sui suoi dati.
- Definire con precisione il regolamento e le regole di calcolo dei punteggi.
- Progettare operazioni d'asta atomiche e sicure, evitando doppie assegnazioni o crediti spesi oltre il budget.
- Applicare autorizzazioni lato backend per ogni risorsa e operazione di lega.
- Definire privacy policy, termini di servizio, gestione account e requisiti degli store prima della pubblicazione.
- Verificare l'avvio effettivo di mobile e API prima di considerare conclusa la Foundation.

## 9. Come aggiornare questo diario

All'inizio di ogni nuova sessione, allegare l'ultima versione di questo file e chiedere di riprendere Fantascimmiapp dal diario.

Al termine della sessione, chiedere di:
1. Aggiornare data e numero della sessione.
2. Registrare attività realmente completate e verifiche effettuate.
3. Elencare file e componenti creati o modificati.
4. Aggiornare decisioni, problemi aperti e roadmap.
5. Generare una nuova versione scaricabile di `PROJECT_LOG.md`.

**Regola:** non segnare un'attività come completata solo perché è stata pianificata o descritta. Deve essere stata eseguita e, quando possibile, verificata.
