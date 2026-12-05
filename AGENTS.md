# AGENTS.md — Fantascimmiapp

> **Leggi questo file per primo.** Contiene le regole operative per lavorare su questo repo in modo veloce, corretto ed economico.

---

## 1. Contesto rapido
- **Progetto**: gestionale fantacalcio iOS/Android — React Native (Expo 58) + NestJS 12 + PostgreSQL/Prisma
- **Stato aggiornato**: `PROJECT_LOG.md` (fonte di verità per roadmap, decisioni, sessioni)
- **Stack versionato** (non fidarti della memoria — vedi §2):
  - Expo SDK 58 · React Native 0.88 · React 19.3
  - NestJS 12 · TypeScript 6 · Node 22+
  - NativeWind 4 (Tailwind 3.4) · Expo Router · TanStack Query · Zustand

---

## 2. Regola #1 — Non allucinare: usa skill e docs versionati
Lo stack è **giovane e in rapida evoluzione**. Le API che ricordi sono probabilmente obsolete.

| Area | Cosa fare |
|------|-----------|
| **NestJS** | Usa le skill in `api/.agents/skills/` (`nestjs-feature`, `nestjs-auth`, `nestjs-data`, `nestjs-testing`, `nestjs-production`). Leggi `api/AGENTS.md`. |
| **Expo / RN** | Leggi `mobile/AGENTS.md` e le skill `mobile/.agents/skills/expo-router/`, `mobile/.agents/skills/nativewind/`, `mobile/.agents/skills/tanstack-query/`, `mobile/.agents/skills/zustand/`, `mobile/.agents/skills/eas-build/`. Prima di toccare un'API Expo: `npx expo install <pkg>` (risolve versioni compatibili), consulta `https://docs.expo.dev/versions/v58.0.0/` o `https://docs.expo.dev/llms.txt`. |
| **Prisma / DB** | Non ancora configurato — quando lo sarà, usa `npx prisma` e le migration generate. |
| **Generale** | Se non sei sicuro, **cerca nel codice esistente** o **chiedi** — non inventare. |

---

## 2-bis. Come usare le skill (protocollo)

Le skill sono file Markdown in `.agents/skills/<skill>/SKILL.md` + `references/`. Non sono plugin: vanno **lette** con i tool file.

**Ordine di lettura obbligatorio**
1. `AGENTS.md` (root) → `api/AGENTS.md` / `mobile/AGENTS.md`
2. `SKILL.md` della skill dell'area (il campo `description` è il trigger)
3. Solo i `references/*.md` citati dal `SKILL.md` che servono al task (progressive disclosure)

**Chi le apre**
- **Automatico**: l'agente le apre da solo quando il task rientra nel trigger `Use when…` della `description`.
- **Esplicito**: su richiesta dell'utente ("usa la skill X") l'agente le apre sempre.

**Regole**
- Se il task tocca un'area con skill, la skill si legge **prima** di scrivere codice.
- Se la skill manca: non inventare — cerca nel codice esistente o chiedi, e proponi di crearla.
- Ogni nuova skill va aggiunta alla tabella §2 e ai riferimenti §8.
- `SKILL.md` breve (≤ ~150 righe); i dettagli in `references/`.

---

## 2-ter. CODEMAP — Indice spaziale del codice

`CODEMAP.md` (root) è il **lookup veloce** per "dove sta X": entry point, export principali, skill di riferimento. Percorsi relativi alla root del repo.

**Regola**: per qualsiasi domanda "dove si tocca per…" / "dove è definito…", leggi **prima** `CODEMAP.md`. È un hint, non una prova: apri il file prima di affermare valori o che qualcosa manca.

**Manutenzione**: aggiorna `CODEMAP.md` **a fine task** (incluso nel DoD §5) **solo se** hai aggiunto, rinominato o cancellato file. Non serve aggiornarlo per modifiche interne a file esistenti.

---

## 2-quater. Growth Gates — Soglie automatiche per far evolvere la documentazione

Non devi ricordarle: le controllo io a inizio sessione (comandi `find`/`wc` banali). Se scattano, eseguo l'azione e la annoto in `PROJECT_LOG.md`.

| Gate | Trigger (misurabile) | Azione automatica |
|------|----------------------|-------------------|
| **G1** | `mobile/src` > **40 file** *oppure* `api/src` > **25 file** | Split in `mobile/CODEMAP.md` + `api/CODEMAP.md` (root diventa indice) |
| **G2** | `CODEMAP.md` > **150 righe / 8 KB** | Split per sotto-progetto + indice in root |
| **G3** | Un singolo modulo/feature > **10 file** | Aggiungi `CLAUDE.md` di feature (pattern casa.it) |
| **G4** | In una sessione faccio **> 3 ricerche "dove sta X"** sullo stesso tema | Il CODEMAP ha un buco → lo aggiorno (segno nel log) |
| **G5** | Un path citato nel CODEMAP **non esiste** (staleness) → **2 volte** | Introduco checker deterministico `check-docs.mjs` (zero token, zero dep) |

Le soglie G1–G3 le verifico con comandi a inizio task se il task tocca codice. G4–G5 emergono mentre lavoro. Il checker (G5) si aggiunge **solo quando serve davvero**.

---

## 3. Comandi verificati (gate obbligatori)

### API (`api/`)
```bash
npm run build          # build produzione (dist/)
npm run lint           # oxlint --type-aware
npm test               # jest (unit + e2e)
npm run start:dev      # dev server con watch
```
**Gate**: `npm run build && npm run lint && npm test` **devono essere verdi** prima di dichiarare un task completato.

### Mobile (`mobile/`)
```bash
npx expo lint          # eslint (expo-config)
npx tsc --noEmit       # typecheck
npx expo start         # dev bundler
npx expo install <pkg> # SEMPRE invece di npm/yarn/pnpm/bun add
```
**Gate**: `npx expo lint && npx tsc --noEmit` **devono essere puliti** prima di dichiarare un task completato.

> ⚠️ Se usi bun (`bun.lock` presente), sostituisci `npx` con `bunx`.

---

## 4. Convenzioni di codice (reali, estratte dal repo)

| Regola | Dettaglio |
|--------|-----------|
| **TypeScript** | `strict: true`, no `any` esplicito (oxlint `typescript/no-explicit-any: off` ma evitalo), `no-floating-promises: error` |
| **Formatting** | 2 spazi, LF, UTF-8 (`.editorconfig`), Prettier su `api/`, ESLint Expo su `mobile/` |
| **Naming** | `camelCase` variabili/funzioni, `PascalCase` componenti/tipi, `kebab-case` file (es. `league-service.ts`, `PlayerCard.tsx`) |
| **Struttura mobile** | Route in `mobile/src/app/` (Expo Router), componenti/hooks/utils **fuori** da `app/` |
| **Struttura API** | Moduli NestJS in `api/src/` — controller/service/module per feature; test `*.spec.ts` accanto al codice |
| **Dipendenze** | `expo install` per mobile; per API valuta prima `@nestjs/*` first-party packages (vedi `api/AGENTS.md` §1) |

---

## 5. Definition of Done (DoD)
Un task è **completato** solo se:
- [ ] Build/typecheck/lint verdi (comandi §3)
- [ ] Test coprono il comportamento **cambiato** (non serve e2e broad)
- [ ] `PROJECT_LOG.md` aggiornato (§9 del log: sessione, file toccati, decisioni, roadmap, rischi)
- [ ] `CODEMAP.md` aggiornato se file aggiunti/rinominati/cancellati (§2-ter)
- [ ] Growth Gates G1–G3 verificati se il task tocca codice (§2-quater)
- [ ] Nessun `console.log` / codice commentato / TODO lasciati nel diff

---

## 6. RCT — Cosa NON fare (Red Flag)

| ❌ Non fare | ✅ Invece |
|-------------|-----------|
| Modificare `ios/` o `android/` (generate da CNG) | Configura in `app.json` / config plugins |
| `npm add <pkg>` in mobile | `npx expo install <pkg>` |
| Aggiungere librerie senza controllare skill/modules first-party | `api/AGENTS.md` elenco pacchetti NestJS; Expo modules推荐 |
| Inventare API / parametri / nomi campi | Leggi codice esistente / schema / chiedi |
| Dichiarare "fatto" senza gate §3 | Esegui i comandi, allega output se serve |
| Lasciare `PROJECT_LOG.md` stale | Aggiorna a fine sessione (protocollo §9) |

---

## 7. Come lavorare con me (agente)
1. **Leggi questo file** + `PROJECT_LOG.md` all'inizio.
2. **Pianifica** se il task è >1 passo (usa `plan_mode`).
3. **Esegui** in Act mode: comandi veri, file veri, verifica gate.
4. **A fine sessione**: aggiorna `PROJECT_LOG.md` (data, attività verificate, file, decisioni, rischi).

---

## 8. Riferimenti veloci
- `PROJECT_LOG.md` — diario, roadmap, ADR, rischi
- `CODEMAP.md` — indice spaziale del codice (entry point, export, skill ref)
- `api/AGENTS.md` — NestJS specifico, skill, Observe
- `mobile/AGENTS.md` — Expo/Router/EAS specifico
- `api/.agents/skills/` — 6 skill NestJS (auth, data, feature, testing, production, base)
- `mobile/.agents/skills/` — 5 skill mobile (`expo-router` con 4 reference, `nativewind` con 4 reference, `tanstack-query` con 5 reference, `zustand` con 5 reference, `eas-build` con 6 reference)
- `api/.oxlintrc.json`, `mobile/eslint.config.js`, `tailwind.config.js` — config lint/style
- §2-bis — protocollo invocazione skill
- §2-ter — CODEMAP (consultazione e manutenzione)
- §2-quater — Growth Gates (soglie automatiche)