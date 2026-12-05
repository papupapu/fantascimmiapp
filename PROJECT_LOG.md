# Fantascimmiapp — Diario di sviluppo

**Versione documento:** 0.11.0  
**Ultimo aggiornamento:** 5 dicembre 2026  
**Stato progetto:** AGENTS.md aggiornati con protocollo skill (§2-bis); mobile/AGENTS.md allineato; skill expo-router, nativewind, tanstack-query, zustand e **eas-build completate**; **tutte le skill core mobile pronte**; **CODEMAP.md + Growth Gates adottati** (§2-ter, §2-quater); **dipendenze prodotto installate (TanStack Query 5.108.5, Zustand 5.1.0, Immer 11.2.14, AsyncStorage 2.2.0)**; prossimi passi: tailwind.config.js darkMode + token, Prisma/DB, ADR regolamento/asta, configurazione EAS reale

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
    │       ├── expo-router/     # NEW: skill completa con 4 reference
    │       └── nativewind/      # NEW: skill completa con 4 reference
    ├── src/
    └── assets/
```

Nota: la struttura sopra riassume i file tracciati; `api/.agents/` contiene le skill e i riferimenti NestJS generati/presenti nello scaffold; `mobile/.agents/skills/expo-router/` e `mobile/.agents/skills/nativewind/` sono le skill mobile create. Non risultano ancora verificati `docker-compose.yml`, una cartella `packages/` o un `README.md` nella root.

## 5. Registro sessioni

### Sessione 06 — 4 dicembre 2026

**Stato:** Skill `nativewind` creata (styling, theme, dark mode, responsive, third-party interop); AGENTS.md root e mobile allineati; PROJECT_LOG.md versione 0.6.0; ADR-013 aggiunto.

Attività completate e verificate:
- Creata skill `mobile/.agents/skills/nativewind/` con 4 reference file:
  - `setup-and-config.md` — installazione, verifica, `darkMode: 'class'`, breakpoints, helper theme (`platformSelect`, `platformColor`, `hairlineWidth`, `pixelRatio`, `fontScale`, `roundToNearestPixel`), opzioni Metro, note web
  - `styling-patterns.md` — `className` core, varianti (record, `clsx`+`tailwind-merge`, `cva`), specificità/`!important`, units (`rem`/`px`/`dp`), flex defaults, `contentContainerClassName`, `gap`, platform modifiers, Reanimated caveat, card pattern premium
  - `theming-darkmode.md` — palette premium (antracite `#0D0D0D`/`#1A1A1A`, oro `#FFD700`) → CSS variables, `rgb(var(--x) / <alpha-value>)` in `tailwind.config.js`, `vars()` runtime theming, `useColorScheme().setColorScheme()` + persistenza AsyncStorage, StatusBar sync, convivenza `ThemeProvider` expo-router, colori runtime via `color-tokens.ts`
  - `migration-and-thirdparty.md` — mappa legacy (`constants/theme.ts`, `use-theme.ts`, `ThemedText`, `ThemedView`) → target, strategia incrementale, `remapProps`/`cssInterop` per `FlatList`/`ScrollView`/`StatusBar`/`@expo/ui`, typing globale `custom-components-env.d.ts`, gotcha `use-color-scheme.ts` collisione nomi
- Aggiornato `AGENTS.md` root: §2 riga Expo/RN + skill nativewind, §8 riferimenti `mobile/.agents/skills/nativewind/`
- Aggiornato `mobile/AGENTS.md`: sezione Skills con nativewind, mancanti ridotte a `tanstack-query`, `zustand`, `eas-build`
- Verificati gate: `npx expo lint` ✅, `npx tsc --noEmit` ✅

File creati/modificati:
- `mobile/.agents/skills/nativewind/SKILL.md` (nuovo)
- `mobile/.agents/skills/nativewind/references/setup-and-config.md` (nuovo)
- `mobile/.agents/skills/nativewind/references/styling-patterns.md` (nuovo)
- `mobile/.agents/skills/nativewind/references/theming-darkmode.md` (nuovo)
- `mobile/.agents/skills/nativewind/references/migration-and-thirdparty.md` (nuovo)
- `AGENTS.md` (root, §2 riga, §8 esteso)
- `mobile/AGENTS.md` (sezione Skills aggiornata)
- `PROJECT_LOG.md` (versione 0.6.0, Sessione 06, ADR-013)

Decisioni:
- ADR-013: Skill `nativewind` completa — convenzioni `className` + CSS variables design token, dark mode `class` + `colorScheme.set()` per toggle futuro, palette premium dark-first (antracite/oro), migrazione incrementale da `StyleSheet`/`ThemedText`/`ThemedView`, `remapProps`/`cssInterop` per third-party, collisione `useColorScheme` documentata
- Dark mode: `darkMode: 'class'` in `tailwind.config.js` (abilita toggle manuale mantenendo default system), reversibile in 1 riga, testato comportamento system preference + toggle manuale

Problemi e rischi aperti (aggiornati):
- Skill mobile rimanenti da creare prima di scrivere feature code: `tanstack-query`, `zustand`, `eas-build`
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)
- `tailwind.config.js` richiede modifica per `darkMode: 'class'` + mapping colori/spacing/radius/font (task separato)
- `src/hooks/use-color-scheme.ts` legacy da rinominare/deprecazione (collisione con `nativewind`)

Prossimi passi (prima di codice prodotto):
1. Creare skill `tanstack-query` (query keys, invalidation, optimistic mutations per aste)
2. Creare skill `zustand` (store pattern, persistence, devtools)
3. Creare skill `eas-build` (profili, env, OTA, submit)
4. Applicare `darkMode: 'class'` + mapping token in `tailwind.config.js` + `global.css` CSS variables
5. Configurare PostgreSQL + Prisma (Docker, prima migrazione)
6. Definire ADR per regolamento fantacalcio e modalità asta

### Sessione 07 — 4 dicembre 2026

**Stato:** Skill `tanstack-query` creata (server state, fetching, caching, invalidation, optimistic mutations, pagination, prefetch); AGENTS.md root e mobile allineati; PROJECT_LOG.md versione 0.7.0; ADR-014 aggiunto.

Attività completate e verificate:
- Creata skill `mobile/.agents/skills/tanstack-query/` con 5 reference file:
  - `setup-and-config.md` — installazione (`npx expo install @tanstack/react-query @react-native-async-storage/async-storage` + persister npm), `createQueryClient` defaults, `Providers` con `focusManager` (AppState) + `onlineManager` (expo-network), persistenza AsyncStorage (in Expo Go, no dev build), devtools opzionali (Rozenite), ESLint plugin, nota React Compiler
  - `persistence-and-devtools.md` — `PersistQueryClientProvider`, `createAsyncStoragePersister`, hydration gate, `maxAge`/`dehydrateOptions`, upgrade path `expo-sqlite/kv-store`, Rozenite dev-only
  - `query-keys-and-patterns.md` — factory `qk` completa, `queryOptions`, `select`, `placeholderData`, `enabled`, stati pending/error/empty, retry/backoff, skeleton patterns, error boundary integration
  - `mutations-and-optimistic.md` — mutazioni, invalidazione selettiva, esempio asta completo (bid + rilancio + rollback + concorrenza), `useMutationState`, `mutationKey`, errori 4xx/5xx
  - `pagination-and-prefetch.md` — `useInfiniteQuery`, `getNextPageParam`, `FlatList` + `onEndReached`, prefetch al tap, polling asta live (`refetchInterval`), offline/online, `keepPreviousData` su cambio settimana
- Aggiornato `AGENTS.md` root: §2 riga Expo/RN + skill tanstack-query, §8 riferimenti `mobile/.agents/skills/tanstack-query/`
- Aggiornato `mobile/AGENTS.md`: sezione Skills con tanstack-query, mancanti ridotte a `zustand`, `eas-build`
- Verificati gate: `npx expo lint` ✅, `npx tsc --noEmit` ✅

File creati/modificati:
- `mobile/.agents/skills/tanstack-query/SKILL.md` (nuovo)
- `mobile/.agents/skills/tanstack-query/references/setup-and-config.md` (nuovo)
- `mobile/.agents/skills/tanstack-query/references/persistence-and-devtools.md` (nuovo)
- `mobile/.agents/skills/tanstack-query/references/query-keys-and-patterns.md` (nuovo)
- `mobile/.agents/skills/tanstack-query/references/mutations-and-optimistic.md` (nuovo)
- `mobile/.agents/skills/tanstack-query/references/pagination-and-prefetch.md` (nuovo)
- `AGENTS.md` (root, §2 riga, §8 esteso)
- `mobile/AGENTS.md` (sezione Skills aggiornata)
- `PROJECT_LOG.md` (versione 0.7.0, Sessione 07, ADR-014)

Decisioni:
- ADR-014: Skill `tanstack-query` completa — convenzioni TanStack Query v5 (5.108.x) su React 19.3/Expo 58, factory `qk` query keys, `queryOptions` per riutilizzo/prefetch, `placeholderData` per transizioni, optimistic updates per aste (rilancio: `cancelQueries` + snapshot + `setQueryData`, rollback `onError`, invalidate `onSettled`), persistenza AsyncStorage 2.2.0 (in Expo Go, **no dev build**), polling asta live 1-2s, prefetch al tap, `useMutationState` cross-component. Decisioni implementative: A) `fetch` nativo + `src/lib/api-client.ts` (envelope provvisorio), niente axios; B) persistenza attiva da subito con AsyncStorage; C) Rozenite dev-only, task separato; D) test runner rinviato (gate = lint+tsc+manuale). Rischio: envelope API `{ data, error }` da ratificare quando API esce da scaffold.

Problemi e rischi aperti (aggiornati):
- Skill mobile rimanenti da creare prima di scrivere feature code: `zustand`, `eas-build`
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)
- `tailwind.config.js` richiede modifica per `darkMode: 'class'` + mapping colori/spacing/radius/font (task separato)
- `src/hooks/use-color-scheme.ts` legacy da rinominare/deprecazione (collisione con `nativewind`)
- Envelope API `{ data, error }` provvisorio — da confermare con API reale
- Nessun test runner mobile (Jest/Vitest) — gate solo lint+tsc

Prossimi passi (prima di codice prodotto):
1. Creare skill `eas-build` (profili, env, OTA, submit)
2. Applicare `darkMode: 'class'` + mapping token in `tailwind.config.js` + `global.css` CSS variables
3. Configurare PostgreSQL + Prisma (Docker, prima migrazione)
4. Definire ADR per regolamento fantacalcio e modalità asta
5. Installare dipendenze TanStack Query + AsyncStorage + persister (task separato post-skill)
6. Installare `zustand` + `immer` + `use-sync-external-store` (task separato post-skill)

### Sessione 08 — 5 dicembre 2026

**Stato:** Skill `zustand` creata (client state, store patterns, persistence, devtools, slices, scoped stores, hydration gate); AGENTS.md root e mobile allineati; PROJECT_LOG.md versione 0.8.0; ADR-015 aggiunto.

Attività completate e verificate:
- Creata skill `mobile/.agents/skills/zustand/` con 5 reference file:
  - `setup-and-config.md` — installazione (`npx expo install zustand @react-native-async-storage/async-storage`), exports map, `create<T>()()` curried, `combine`, breaking changes v5, React Compiler, ESLint
  - `store-patterns.md` — slices con `StateCreator` + mutator, `combine`, selettori stabili `useShallow`/`shallow`, reset multi-store, Map/Set/Date, store scoped per lega con `createStore` + Context
  - `persistence-and-hydration.md` — `persist` + AsyncStorage, `partialize`, `version`/`migrate`, `skipHydration: true` + hydration gate, `onRehydrateStorage`, `merge`, upgrade path `expo-sqlite/kv-store`, clear su logout
  - `middleware-and-devtools.md` — `devtools` (opzioni, naming azioni, nota Redux DevTools su native), `immer` (tipi, bare import, mutator), `subscribeWithSelector`, ordine mutator (devtools→persist→immer→subscribeWithSelector), esempi combinati
  - `fantascimmiapp-stores.md` — mappa store proposta per il dominio: `useSessionStore` (no persist, token in expo-secure-store), `useLeagueStore` (activeLeagueId, knownLeagues), `useUiStore` (themeMode, toasts), `useAuctionDraftStore` (ephemeral), `useLineupDraftStore` (scoped per leagueId+week)
- Aggiornato `AGENTS.md` root: §2 riga Expo/RN + skill zustand, §8 riferimenti `mobile/.agents/skills/zustand/`
- Aggiornato `mobile/AGENTS.md`: sezione Skills con zustand, mancanti ridotta a `eas-build`
- Verificati gate: `npx expo lint` ✅, `npx tsc --noEmit` ✅

File creati/modificati:
- `mobile/.agents/skills/zustand/SKILL.md` (nuovo)
- `mobile/.agents/skills/zustand/references/setup-and-config.md` (nuovo)
- `mobile/.agents/skills/zustand/references/store-patterns.md` (nuovo)
- `mobile/.agents/skills/zustand/references/persistence-and-hydration.md` (nuovo)
- `mobile/.agents/skills/zustand/references/middleware-and-devtools.md` (nuovo)
- `mobile/.agents/skills/zustand/references/fantascimmiapp-stores.md` (nuovo)
- `AGENTS.md` (root, §2 riga, §8 esteso)
- `mobile/AGENTS.md` (sezione Skills aggiornata)
- `PROJECT_LOG.md` (versione 0.8.0, Sessione 08, ADR-015)

Decisioni:
- ADR-015: Skill `zustand` completa (v5.1.0) — convenzioni `create<T>()()` curried, selettori stabili obbligatori (`useShallow` da `zustand/react/shallow`), persistenza AsyncStorage selettiva (`partialize` senza auth/token), hydration gate (`skipHydration: true` + `useHydrated` hook), slices tipizzate con mutator ordinati (devtools→persist→immer→subscribeWithSelector), store scoped per lega via `createStore` + Context. Boundary netto: **server state → TanStack Query**, **client/UI state → Zustand**, niente duplicazione. Token JWT in `expo-secure-store` (task separato), non in AsyncStorage. Redux DevTools su native: API documentata ma integrazione reale task separato (bridge/community app).
- `expo-secure-store` per token: decisionale separata, non installato in questa sessione.

Problemi e rischi aperti (aggiornati):
- Skill mobile rimanente da creare prima di scrivere feature code: `eas-build`
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)
- `tailwind.config.js` richiede modifica per `darkMode: 'class'` + mapping colori/spacing/radius/font (task separato)
- `src/hooks/use-color-scheme.ts` legacy da rinominare/deprecazione (collisione con `nativewind`)
- Envelope API `{ data, error }` provvisorio — da confermare con API reale
- Nessun test runner mobile (Jest/Vitest) — gate solo lint+tsc
- Installazione `zustand`/`immer`/`use-sync-external-store` rinviata a task separato post-skill

Prossimi passi (prima di codice prodotto):
1. Creare skill `eas-build` (profili, env, OTA, submit)
2. Applicare `darkMode: 'class'` + mapping token in `tailwind.config.js` + `global.css` CSS variables
3. Configurare PostgreSQL + Prisma (Docker, prima migrazione)
4. Definire ADR per regolamento fantacalcio e modalità asta
5. Installare dipendenze TanStack Query + AsyncStorage + persister (task separato post-skill)
6. Installare `zustand` + `immer` + `use-sync-external-store` (task separato post-skill)

### Sessione 10 — 5 dicembre 2026

**Stato:** `CODEMAP.md` root creato (indice spaziale leggero mobile+api); `AGENTS.md` aggiornato con §2-ter (CODEMAP: consultazione + manutenzione a fine task) e §2-quater (Growth Gates G1–G5, soglie misurabili, trigger automatici); `PROJECT_LOG.md` versione 0.10.0; ADR-017 aggiunto. **Documentazione agenti completa con evoluzione automatica.**

Attività completate e verificate:
- Creato `CODEMAP.md` root (~60 righe): entry point mobile (Expo Router, componenti, hook, skill ref), entry point API (NestJS bootstrap, moduli feature, skill ref), shared/root files
- Aggiunto §2-ter in `AGENTS.md`: regola "leggi CODEMAP prima per 'dove sta X'", manutenzione a fine task solo su add/rename/delete file
- Aggiunto §2-quater in `AGENTS.md`: 5 Growth Gates (G1 split per file count, G2 split per dimensioni CODEMAP, G3 CLAUDE.md per feature >10 file, G4 buco nel CODEMAP da ricerche ripetute, G5 staleness → checker deterministico)
- Aggiornato DoD §5: `CODEMAP.md` aggiornato su add/rename/delete + verifica G1–G3 a inizio task se tocca codice
- Aggiornati riferimenti §8: `CODEMAP.md`, §2-ter, §2-quater
- Verificati gate: `npx expo lint` ✅, `npx tsc --noEmit` ✅, `npm run build && npm run lint && npm test` (API) ✅

File creati/modificati:
- `CODEMAP.md` (nuovo)
- `AGENTS.md` (root, §2-ter nuovo, §2-quater nuovo, §5 DoD esteso, §8 riferimenti estesi)
- `PROJECT_LOG.md` (versione 0.10.0, Sessione 10, ADR-017)

Decisioni:
- ADR-017: CODEMAP leggero + Growth Gates automatici — niente aggiornamento a ogni commit (costo/beneficio), soglie scritte nel file che l'agente legge sempre (AGENTS.md), checker `check-docs.mjs` rinviato a G5 (2 falsi positivi), code-locator subagente rinviato a G1. Guadagno: lookup O(1) per "dove sta X", staleness mitigata da aggiornamento-a-fine-task + clausola "hint not proof".

Problemi e rischi aperti (invariati):
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)
- `tailwind.config.js` richiede modifica per `darkMode: 'class'` + mapping colori/spacing/radius/font (task separato)
- `src/hooks/use-color-scheme.ts` legacy da rinominare/deprecazione (collisione con `nativewind`)
- Envelope API `{ data, error }` provvisorio — da confermare con API reale
- Nessun test runner mobile (Jest/Vitest) — gate solo lint+tsc
- Installazione `zustand`/`immer`/`use-sync-external-store` rinviata a task separato post-skill
- Installazione `expo-updates` + `expo-secure-store` + configurazione EAS reale rinviata a task separato post-skill

Prossimi passi (prima di codice prodotto):
1. Applicare `darkMode: 'class'` + mapping token in `tailwind.config.js` + `global.css` CSS variables
2. Configurare PostgreSQL + Prisma (Docker, prima migrazione)
3. Definire ADR per regolamento fantacalcio e modalità asta
4. Installare dipendenze TanStack Query + AsyncStorage + persister (task separato post-skill)
5. Installare `zustand` + `immer` + `use-sync-external-store` (task separato post-skill)
6. Installare `expo-updates` + `expo-secure-store` + configurazione EAS reale (credenziali, env, secrets, canali)

**Finding Growth Gates (verifica automatica inizio task):**
- G1: OK (mobile 19/40, api 5/25)
- G2: OK (CODEMAP 87 righe, 8 KB < 150/8 KB)
- G3: **TRIGGER** `mobile/src/components/` = 11 file > soglia 10 → valutare `CLAUDE.md` per shared UI (non feature vera, ma il gate ha funzionato)

---

### Sessione 11 — 5 dicembre 2026

**Stato:** Dipendenze prodotto mobile installate e verificate (TanStack Query + Zustand + Immer + AsyncStorage); AGENTS.md root e mobile allineati; PROJECT_LOG.md versione 0.11.0; ADR-018 aggiunto. **Foundation sbloccata per codice prodotto.**

Attività completate e verificate:
- **Batch A — Server state** (skill `tanstack-query` §1):
  - `npx expo install @tanstack/react-query @react-native-async-storage/async-storage` → `@tanstack/react-query@^5.108.5`, `@react-native-async-storage/async-storage@2.2.0`
  - `npm i @tanstack/query-async-storage-persister@5.108.5 @tanstack/react-query-persist-client@5.108.5` (peer `@tanstack/react-query: ^5.108.5` soddisfatto)
- **Batch B — Client state** (skill `zustand` §1):
  - `npx expo install zustand immer use-sync-external-store` → `zustand@^5.1.0`, `immer@^11.2.14`, `use-sync-external-store@^1.7.0`
- **Verifiche gate** (tutti verdi):
  - `npx expo-doctor` → 20/20 checks passed, no issues detected
  - `npx expo lint` → 0 problemi
  - `npx tsc --noEmit` → 0 errori
- **Nota versioni**: skill citavano 5.108.4 per i persister; npm registry riporta 5.108.5 come latest → allineato a 5.108.5. `immer` v11 (skill ≥9.0.6). `use-sync-external-store` v1.7.0 (peer React 19 OK). Nessuna deviazione da `expo install` necessaria.

File creati/modificati:
- `mobile/package.json` (dipendenze aggiunte)
- `mobile/package-lock.json` (aggiornato)
- `AGENTS.md` (root, §2 riga Expo/RN: dipendenze ora installate)
- `PROJECT_LOG.md` (versione 0.11.0, Sessione 11, ADR-018)

Decisioni:
- ADR-018: Installazione dipendenze prodotto mobile (Batch A+B) — versioni pin allineate al registry npm corrente; Expo SDK 58 compatibile; persistenza AsyncStorage attiva per TanStack Query (in Expo Go, no dev build); boundary server/client state confermato (TanStack Query ↔ Zustand). `expo-updates`/`expo-secure-store`/`expo-dev-client` **rinviati** (Batch C) per mantenere Expo Go; `tailwind.config.js` token (Batch D) e Prisma/Postgres (Batch E) prossimi step.

Problemi e rischi aperti (aggiornati):
- ~~Installazione dipendenze TanStack Query + AsyncStorage + persister (task separato post-skill)~~ ✅ **RISOLTO**
- ~~Installazione `zustand` + `immer` + `use-sync-external-store` (task separato post-skill)~~ ✅ **RISOLTO**
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)
- `tailwind.config.js` richiede modifica per `darkMode: 'class'` + mapping colori/spacing/radius/font (task separato)
- `src/hooks/use-color-scheme.ts` legacy da rinominare/deprecazione (collisione con `nativewind`)
- Envelope API `{ data, error }` provvisorio — da confermare con API reale
- Nessun test runner mobile (Jest/Vitest) — gate solo lint+tsc
- Installazione `expo-updates` + `expo-secure-store` + configurazione EAS reale rinviata a task separato post-skill

Prossimi passi (prima di codice prodotto):
1. Applicare `darkMode: 'class'` + mapping token in `tailwind.config.js` + `global.css` CSS variables
2. Configurare PostgreSQL + Prisma (Docker, prima migrazione)
3. Definire ADR per regolamento fantacalcio e modalità asta
4. Installare `expo-updates` + `expo-secure-store` + configurazione EAS reale (credenziali, env, secrets, canali)

---

### Sessione 09 — 5 dicembre 2026

**Stato:** Skill `eas-build` creata (build profiles, credentials, env/secrets, OTA updates, store submit, metadata); AGENTS.md root e mobile allineati; PROJECT_LOG.md versione 0.9.0; ADR-016 aggiunto. **Tutte le skill core mobile completate.**

Attività completate e verificate:
- Creata skill `mobile/.agents/skills/eas-build/` con 6 reference file:
  - `setup-and-config.md` — CLI install, `eas init`, struttura `eas.json`, campi profilo build, config nativa `app.json` (`bundleIdentifier`, `package`, `runtimeVersion`, `updates`, `icon`, `scheme`), CNG
  - `build-profiles-and-credentials.md` — 3 profili (development/preview/production), managed vs local credentials, internal distribution, dev client, simulator, `--local`, `--auto-submit`, artifact path, monorepo
  - `env-and-secrets.md` — `eas env` vs `eas secret`, `EXPO_PUBLIC_*`, scope project/account/branch, CI/Workflows, `.env*.local`, no segreti in repo
  - `ota-updates.md` — `expo-updates` install, `update:configure`, canali vs branch, runtimeVersion policies (`appVersion`/`fingerprint`/custom), `eas update`, rollout/rollback, preview, `useUpdates()`
  - `submit-and-metadata.md` — `eas submit` (iOS ASC API Key, Android Service Account), `eas metadata` (store listing, screenshot, privacy), prerequisiti store, auto-submit
  - `fantascimmiapp-eas.md` — `eas.json` proposto completo (3 profili + canali), env `API_URL` per ambiente, strategia OTA, bundle id/package placeholder, checklist pre-release
- Aggiornato `AGENTS.md` root: §2 riga Expo/RN + skill eas-build, §8 riferimenti `mobile/.agents/skills/eas-build/`
- Aggiornato `mobile/AGENTS.md`: sezione Skills con eas-build, **nessuna skill mancante**
- Verificati gate: `npx expo lint` ✅, `npx tsc --noEmit` ✅

File creati/modificati:
- `mobile/.agents/skills/eas-build/SKILL.md` (nuovo)
- `mobile/.agents/skills/eas-build/references/setup-and-config.md` (nuovo)
- `mobile/.agents/skills/eas-build/references/build-profiles-and-credentials.md` (nuovo)
- `mobile/.agents/skills/eas-build/references/env-and-secrets.md` (nuovo)
- `mobile/.agents/skills/eas-build/references/ota-updates.md` (nuovo)
- `mobile/.agents/skills/eas-build/references/submit-and-metadata.md` (nuovo)
- `mobile/.agents/skills/eas-build/references/fantascimmiapp-eas.md` (nuovo)
- `AGENTS.md` (root, §2 riga, §8 esteso)
- `mobile/AGENTS.md` (sezione Skills aggiornata, rimossa "Skill mancanti")
- `PROJECT_LOG.md` (versione 0.9.0, Sessione 09, ADR-016)

Decisioni:
- ADR-016: Skill `eas-build` completa (EAS CLI 28.1.x, Expo SDK 58) — convenzioni 3 profili build (development/preview/production) con canali OTA dedicati, `runtimeVersion: { "policy": "fingerprint" }` per sicurezza native↔JS, managed credentials per dev/preview, local per production, `EXPO_PUBLIC_API_URL` per client-side config, secrets (Sentry, Maps, keystore) in `eas secret`, `store.config.ts` per metadata, `autoIncrement: true` + `appVersionSource: "remote"` per versioning automatico. Placeholder `bundleIdentifier`/`package` da definire in ADR separato.
- Nessuna installazione/credenziale EAS eseguita in questa sessione (skill = documentazione target); configurazione reale = task separato post-skill.

Problemi e rischi aperti (aggiornati):
- ~~Skill mobile rimanente da creare prima di scrivere feature code: `eas-build`~~ ✅ **RISOLTO**
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)
- `tailwind.config.js` richiede modifica per `darkMode: 'class'` + mapping colori/spacing/radius/font (task separato)
- `src/hooks/use-color-scheme.ts` legacy da rinominare/deprecazione (collisione con `nativewind`)
- Envelope API `{ data, error }` provvisorio — da confermare con API reale
- Nessun test runner mobile (Jest/Vitest) — gate solo lint+tsc
- Installazione `zustand`/`immer`/`use-sync-external-store` rinviata a task separato post-skill
- Installazione `expo-updates` + configurazione EAS reale rinviata a task separato post-skill

Prossimi passi (prima di codice prodotto):
1. Applicare `darkMode: 'class'` + mapping token in `tailwind.config.js` + `global.css` CSS variables
2. Configurare PostgreSQL + Prisma (Docker, prima migrazione)
3. Definire ADR per regolamento fantacalcio e modalità asta
4. Installare dipendenze TanStack Query + AsyncStorage + persister (task separato post-skill)
5. Installare `zustand` + `immer` + `use-sync-external-store` (task separato post-skill)
6. Installare `expo-updates` + `expo-secure-store` + configurazione EAS reale (credenziali, env, secrets, canali)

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
- [x] Installazione dipendenze prodotto: TanStack Query, Zustand, Immer, AsyncStorage, persister.
- [ ] Installazione dipendenze prodotto: React Hook Form, Zod, librerie auth/realtime.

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
- [ ] Configurare NativeWind secondo le versioni effettivamente installate (darkMode: 'class' + token).
- [ ] Preparare PostgreSQL in ambiente locale, preferibilmente con Docker.
- [ ] Configurare Prisma e creare la prima migrazione.
- [ ] Verificare comunicazione e configurazione base tra app e API.
- [x] Installare dipendenze prodotto mobile: TanStack Query, Zustand, Immer, AsyncStorage, persister.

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
| ADR-011 | Non scrivere codice prodotto finché skill core mobile non pronte | Scelta; **tutte le skill core completate** (expo-router, nativewind, tanstack-query, zustand, eas-build) |
| ADR-012 | Protocollo invocazione skill (auto via AGENTS.md + esplicita su richiesta) | Scelta; §2-bis aggiunto, mobile/AGENTS.md allineato |
| ADR-013 | Skill `nativewind` completa (className, CSS variables, darkMode class, palette premium, migration, third-party) | Scelta; 4 reference, AGENTS.md allineati, darkMode: 'class' per toggle futuro |
| ADR-014 | Skill `tanstack-query` completa (v5, factory qk, queryOptions, optimistic aste, persistenza AsyncStorage in Expo Go, polling live, prefetch) | Scelta; 5 reference, AGENTS.md allineati, decisioni A-D implementative, envelope API provvisorio |
| ADR-015 | Skill `zustand` completa (v5, curried create, stable selectors/useShallow, selective persist, hydration gate, slices, scoped stores) | Scelta; 5 reference, AGENTS.md allineati, boundary server/client state, token in expo-secure-store |
| ADR-016 | Skill `eas-build` completa (EAS CLI 28.x, SDK 58, 3 profili, fingerprints, OTA, submit, metadata) | Scelta; 6 reference, AGENTS.md allineati, **tutte le skill core mobile pronte** |
| ADR-017 | `CODEMAP.md` leggero + Growth Gates automatici (G1–G5) | Scelta; §2-ter + §2-quater in AGENTS.md, DoD esteso, checker rinviato a G5, code-locator a G1 |
| ADR-018 | Installazione dipendenze prodotto mobile (TanStack Query 5.108.5, Zustand 5.1.0, Immer 11.2.14, AsyncStorage 2.2.0) | Scelta; expo-doctor/lint/tsc verdi; Expo Go mantenuto; boundary server/client state confermato |

## 8. Problemi e rischi aperti

- Verificare disponibilità, licenze, costi e condizioni d'uso del provider di dati sportivi prima di basare il prodotto sui suoi dati.
- Definire con precisione il regolamento e le regole di calcolo dei punteggi.
- Progettare operazioni d'asta atomiche e sicure, evitando doppie assegnazioni o crediti spesi oltre il budget.
- Applicare autorizzazioni lato backend per ogni risorsa e operazione di lega.
- Definire privacy policy, termini di servizio, gestione account e requisiti degli store prima della pubblicazione.
- Verificare l'avvio effettivo di mobile e API prima di considerare conclusa la Foundation.
- Prisma/DB non ancora configurato — blocca modelli dati e API reali
- Provider dati calciatori/voti ancora da decidere (impatta schema Prisma)
- `tailwind.config.js` richiede modifica per `darkMode: 'class'` + mapping colori/spacing/radius/font (task separato)
- `src/hooks/use-color-scheme.ts` legacy da rinominare/deprecazione (collisione con `nativewind`)
- Envelope API `{ data, error }` provvisorio — da confermare con API reale
- Nessun test runner mobile (Jest/Vitest) — gate solo lint+tsc
- Installazione `expo-updates` + `expo-secure-store` + configurazione EAS reale rinviata a task separato post-skill

## 9. Come aggiornare questo diario

All'inizio di ogni nuova sessione, allegare l'ultima versione di questo file e chiedere di riprendere Fantascimmiapp dal diario.

Al termine della sessione, chiedere di:
1. Aggiornare data e numero della sessione.
2. Registrare attività realmente completate e verifiche effettuate.
3. Elencare file e componenti creati o modificati.
4. Aggiornare decisioni, problemi aperti e roadmap.
5. Generare una nuova versione scaricabile di `PROJECT_LOG.md`.

**Regola:** non segnare un'attività come completata solo perché è stata pianificata o descritta. Deve essere stata eseguita e, quando possibile, verificata.
