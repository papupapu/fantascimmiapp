# Fantascimmiapp — Diario di sviluppo

**Versione documento:** 0.5.0  
**Ultimo aggiornamento:** 4 dicembre 2026  
**Stato progetto:** AGENTS.md aggiornati con protocollo skill (§2-bis); mobile/AGENTS.md allineato; skill expo-router unica skill mobile presente; prossime skill: nativewind, tanstack-query, zustand, eas-build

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
├── AGENTS.md                    # NEW: root guidelines per agenti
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
    ├── AGENTS.md                # UPDATED: conventions Fantascimmiapp
    ├── .agents/
    │   └── skills/
    │       └── expo-router/     # NEW: skill completa con 4 reference
    ├── src/
    └── assets/
```

Nota: la struttura sopra riassume i file tracciati; `api/.agents/` contiene le skill e i riferimenti NestJS generati/presenti nello scaffold; `mobile/.agents/skills/expo-router/` è la prima skill mobile creata. Non risultano ancora verificati `docker-compose.yml`, una cartella `packages/` o un `README.md` nella root.

## 5. Registro sessioni

### Sessione 05 — 4 dicembre 2026

**Stato:** Protocollo invocazione skill formalizzato in AGENTS.md (§2-bis) + mobile/AGENTS.md allineato; PROJECT_LOG.md versione 0.5.0; ADR-012 aggiunto.

Attività completate e verificate:
- Aggiunto §2-bis "Come usare le skill (protocollo)" in `AGENTS.md` root — ordine di lettura, trigger automatico/esplicito, regole
- Aggiornato rimando tabella §2 (riga Expo/RN) con skill expo-router
- Aggiornati riferimenti §8: `mobile/.agents/skills/`, §2-bis
- Esteso `mobile/AGENTS.md` con sezione "Skills" (expo-router + elenco skill mancanti)
- Aggiornato `PROJECT_LOG.md`: versione 0.5.0, data 4 dicembre 2026, stato, Sessione 05, ADR-012

File creati/modificati:
- `AGENTS.md` (root, §2 riga, §2-bis nuovo, §8 esteso)
- `mobile/AGENTS.md` (nuova sezione Skills)
- `PROJECT_LOG.md` (versione, data, stato, Sessione 05, ADR-012)

Decisioni:
- ADR-012: Protocollo invocazione skill (auto via AGENTS.md + esplicita su richiesta) — le skill sono file Markdown, non plugin; `description` con "Use when…" è il trigger; §2-bis è l'autorità per agenti e umani

Problemi e rischi aperti (invariati):
- Skill mobile rimanenti da creare prima di scrivere feature code
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)

Prossimi passi (prima di codice prodotto):
1. Creare skill `nativewind` (styling, theme, dark mode, responsive)
2. Creare skill `tanstack-query` (query keys, invalidation, optimistic mutations per aste)
3. Creare skill `zustand` (store pattern, persistence, devtools)
4. Creare skill `eas-build` (profili, env, OTA, submit)
5. Configurare PostgreSQL + Prisma (Docker, prima migrazione)
6. Definire ADR per regolamento fantacalcio e modalità asta

### Sessione 04 — 3 dicembre 2026

**Stato:** Guidelines agenti create; skill expo-router strutturata; prossime skill da completare prima di partire col codice prodotto.

Attività completate e verificate:
- Creato `AGENTS.md` in root — guida operativa unica per agenti (100 righe, 8 sezioni: contesto, regola anti-allucinazione, comandi gate, convenzioni, DoD, RCT, workflow, riferimenti)
- Esteso `mobile/AGENTS.md` — aggiunta sezione "Fantascimmiapp conventions" che rimanda al root
- Creata skill `mobile/.agents/skills/expo-router/` con 4 reference file:
  - `route-structure.md` — naming, route groups `(auth)/(app)`, dynamic segments `[leagueId]`, layout annidati
  - `typed-routes.md` — `useLocalSearchParams` + Zod parse, parametri opzionali, query string, strict validation
  - `navigation-patterns.md` — `Link` vs `router.push/replace/back`, modal presentation, deep link test, auth guards (layout-level + route-level)
  - `tabs-stack.md` — Tabs root + Stack per tab, icone `@expo/vector-icons`, `tabBarBadge` notifiche, header custom, cross-tab navigation
- Verificati gate: `npm run lint` (API) ✅, `npx expo lint` (mobile) ✅, `npx tsc --noEmit` (mobile) ✅

File creati/modificati:
- `AGENTS.md` (root, nuovo)
- `mobile/AGENTS.md` (esteso)
- `mobile/.agents/skills/expo-router/SKILL.md` (nuovo)
- `mobile/.agents/skills/expo-router/references/route-structure.md` (nuovo)
- `mobile/.agents/skills/expo-router/references/typed-routes.md` (nuovo)
- `mobile/.agents/skills/expo-router/references/navigation-patterns.md` (nuovo)
- `mobile/.agents/skills/expo-router/references/tabs-stack.md` (nuovo)

Decisioni:
- Pattern skill: seguire struttura NestJS (`SKILL.md` + `references/`) per coerenza
- Una skill per area mobile: router, nativewind, tanstack-query, zustand, eas-build
- Non partire col codice prodotto finché le skill core non sono pronte (riduce allucinazioni e ri-lavoro)

Problemi e rischi aperti (aggiornati):
- Skill mobile rimanenti da creare prima di scrivere feature code
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)

Prossimi passi (prima di codice prodotto):
1. Creare skill `nativewind` (styling, theme, dark mode, responsive)
2. Creare skill `tanstack-query` (query keys, invalidation, optimistic mutations per aste)
3. Creare skill `zustand` (store pattern, persistence, devtools)
4. Creare skill `eas-build` (profili, env, OTA, submit)
5. Configurare PostgreSQL + Prisma (Docker, prima migrazione)
6. Definire ADR per regolamento fantacalcio e modalità asta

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

### Sessione 03 — 3 dicembre 2026

**Stato:** scaffold verificati; API e mobile avviati con successo; Foundation parzialmente completata.

Attività completate e verificate:
- **Typecheck**: `tsc --noEmit` ✅ 0 errori su entrambi i progetti (`api/`, `mobile/`).
- **Lint**: `oxlint --type-aware` (API) 0 warning/errori; `expo lint` (mobile) 0 problemi.
- **Build produzione API**: `npm run build` ✅ completato senza errori (output in `dist/`).
- **Avvio backend NestJS**: `npm run start:dev` ✅ server attivo su `http://localhost:3000`, endpoint `GET /` risponde `Hello World!`.
- **Avvio app Expo**: `npx expo start` ✅ Metro bundler attivo su porta 8081, web bundle servito correttamente (Expo Router, typedRoutes, reactCompiler attivi).
- **Compatibilità NativeWind**: confermata — Tailwind 3.4 + NativeWind 4.2.7 con Expo SDK 58, babel/metro config presenti e funzionanti.

Non ancora verificato / prossimi passi:
- PostgreSQL locale tramite Docker.
- Installazione e configurazione Prisma e prima migrazione.
- Verificare comunicazione e configurazione base tra app e API (client HTTP, auth, env).
- Installazione dipendenze prodotto: TanStack Query, Zustand, React Hook Form, Zod, librerie auth/realtime.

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
| ADR-010 | AGENTS.md root + skill pattern per agenti | Scelta; `AGENTS.md` root creato, `expo-router` skill creata |
| ADR-011 | Non scrivere codice prodotto finché skill core mobile non pronte | Scelta; prossime: nativewind, tanstack-query, zustand, eas-build |
| ADR-012 | Protocollo invocazione skill (auto via AGENTS.md + esplicita su richiesta) | Scelta; §2-bis aggiunto, mobile/AGENTS.md allineato |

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
