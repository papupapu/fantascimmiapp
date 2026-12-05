---
name: eas-build
description: Configure EAS Build, Submit, Update, and Metadata for this Expo/React Native app — build profiles, credentials, env/secrets, OTA updates, store submission, and app store metadata. Use when setting up CI/CD, creating builds, pushing over-the-air updates, or publishing to app stores.
license: MIT
compatibility: EAS CLI 28.1.x · Expo SDK 58 · React Native 0.88 · Node 22+
---

# EAS Build — Fantascimmiapp conventions

> **Versione SDK**: Expo 58 (React Native 0.88, React 19.3, Node 22+). Le API EAS cambiano spesso — consulta sempre `https://docs.expo.dev/eas/json.md`, `https://docs.expo.dev/eas/cli.md`, `https://docs.expo.dev/build/introduction.md`, `https://docs.expo.dev/eas-update/introduction.md` prima di scrivere configurazione.

## 1. Versioni e fonte di verità

| Pacchetto / Servizio | Versione / CLI | Verifica |
|---|---|---|
| `eas-cli` | 28.1.x | `npx eas-cli@latest --version` |
| Expo SDK | 58 | `package.json` → `expo` |
---

## 2. Setup nel repo (non eseguire in questa sessione — solo riferimento)

### Installazione CLI & login
```bash
# EAS CLI non si installa come dipendenza del progetto; si usa via npx
npx eas-cli@latest --version        # verifica
npx eas-cli@latest login            # login account Expo
npx eas-cli@latest init             # crea project su EAS, genera eas.json base
```

### Struttura cartelle rilevanti
```
mobile/
├── eas.json                 # configurazione profili build/submit/update
├── app.json / app.config.ts # config nativa (bundleIdentifier, package, runtimeVersion, updates)
├── .env*.local              # env locali (gitignored)
└── credentials/             # opzionale: keystore .jks, .p8, .mobileprovision (gitignored)
```

### Naming profili (convenzione Fantascimmiapp)
| Profilo | Canale Update | Distribuzione | Uso |
|---|---|---|---|
| `development` | `development` | `internal` / `dev-client` | Dev build per Expo Go / dev client |
| `preview` | `preview` | `internal` | Build interne per QA / TestFlight / Play Internal |
| `production` | `production` | `store` | Build per App Store / Play Store |

---

## 3. Panoramica servizi EAS (canonical URLs)

| Servizio | Cosa fa | Doc canonica |
|---|---|---|
| **Expo Build** | Compila e firma binari iOS/Android in cloud; gestisce credenziali | `https://docs.expo.dev/build/introduction.md` |
| **Expo Submit** | Carica build su App Store Connect / Google Play Console | `https://docs.expo.dev/deploy/submit-to-app-stores.md` |
| **Expo Update** | OTA per JS/asset (expo-updates); canali, branch, runtimeVersion | `https://docs.expo.dev/eas-update/introduction.md` |
| **Expo Metadata** | Configura store listing (screenshot, descrizioni, privacy) da repo | `https://docs.expo.dev/eas/metadata.md` |
| **Expo Workflows** | CI/CD YAML su infrastruttura Expo (build, update, submit jobs) | `https://docs.expo.dev/eas/workflows/introduction.md` |
| `expo-updates` | ~58.0.x | `npx expo install expo-updates` |
| EAS Build / Submit / Update / Metadata | Cloud | `eas build --platform all` ecc. |

---

## 4. `eas.json` — schema e profili (estratto chiave)

```json
{
  "cli": { "version": ">= 28.1.0", "requireCommit": true },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "channel": "development",
      "env": { "API_URL": "https://dev-api.fantascimmiapp.local" }
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview",
      "android": { "buildType": "apk", "credentialsSource": "local" },
      "ios": { "simulator": false, "credentialsSource": "local" },
      "env": { "API_URL": "https://preview-api.fantascimmiapp.com" }
    },
    "production": {
      "channel": "production",
      "autoIncrement": true,
      "env": { "API_URL": "https://api.fantascimmiapp.com" }
    }
  },
  "submit": {
    "production": {
      "android": { "serviceAccountKeyPath": "./credentials/google-play.json" },
      "ios": { "appleTeamId": "XXXXXXXXXX", "ascApiKeyPath": "./credentials/asc.p8", "ascApiKeyIssuerId": "...", "ascApiKeyId": "..." }
    }
  },
  "update": {
    "production": { "channel": "production" }
---

## 7. OTA Updates (`expo-updates`)

| Concetto | Descrizione |
|---|---|
| **Canale (`channel`)** | Stringa in `eas.json` build profile + `eas update --channel`; mappa 1:1 con branch se non configurato diversamente |
| **Branch** | Nome logico (es. `main`, `preview/pr-123`); `eas update --branch` pubblica su branch |
| **Runtime Version** | Policy: `appVersion` (da `expo.version`), `fingerprint` (hash nativo), o custom. Garantisce compatibilità native↔JS |
| **Rollback** | `eas update:rollback --channel production` → ripristina update precedente |
| **Preview** | `eas update --branch preview/pr-123` → QR per test su dev build stesso runtime |

**Flusso tipico:**
1. `npx expo install expo-updates`
2. `eas update:configure` (aggiunge `runtimeVersion`, `updates.url` in `app.json`)
3. Build con profilo che include `channel` (es. `production`)
4. `eas update --channel production --message "Fix login"`
5. Utenti ricevono update al prossimo avvio

---

## 8. Submit & Metadata

- **Submit**: `eas submit --platform all --profile production` (o `--auto-submit` in build). Richiede credenziali store (ASC API Key per iOS, Service Account per Android).
- **Metadata**: `eas metadata:pull` → modifica `store.config.json` / `store.config.ts` → `eas metadata:push`. Gestisce screenshot, descrizioni, privacy policy, age rating.

---

## 9. Anti-pattern (❌/✅)

| ❌ Non fare | ✅ Invece |
|---|---|
| Mettere secrets (API keys, keystore password) in `eas.json` / repo | `eas secret:create` / `eas env:create` (se non secret) / `credentials/` gitignored |
| Usare `distribution: "store"` per build di test/QA | `distribution: "internal"` per preview / QA |
| Dimenticare `channel` nel profilo build | `channel` obbligatorio per OTA; deve matchare `eas update --channel` |
---

## 10. Reference files (progressive disclosure)

- `references/setup-and-config.md` — CLI install, `eas init`, struttura `eas.json`, campi profilo build, config nativa `app.json` (`bundleIdentifier`, `package`, `runtimeVersion`, `updates`, `icon`, `scheme`), CNG
- `references/build-profiles-and-credentials.md` — 3 profili, managed vs local credentials, internal distribution, dev client, simulator, `--local`, `--auto-submit`, artifact path, monorepo
- `references/env-and-secrets.md` — `eas env` vs `eas secret`, `EXPO_PUBLIC_*`, scope project/account, CI/Workflows, `.env*.local`, no segreti in repo
- `references/ota-updates.md` — `expo-updates` install, `update:configure`, canali vs branch, runtimeVersion policies (`appVersion`/`fingerprint`/custom), `eas update`, rollout/rollback, preview, `useUpdates()`
- `references/submit-and-metadata.md` — `eas submit` (iOS ASC API Key, Android Service Account), `eas metadata` (store listing, screenshot, privacy), prerequisiti store, auto-submit
- `references/fantascimmiapp-eas.md` — `eas.json` proposto completo (3 profili + canali), env `API_URL` per ambiente, strategia OTA, bundle id/package placeholder, checklist pre-release

---

## 11. Checklist prima di chiudere un task EAS

- [ ] `cd mobile && npx expo lint` verde
- [ ] `cd mobile && npx tsc --noEmit` verde
- [ ] `eas.json` valido (schema CLI 28.x): profili `development`/`preview`/`production` con `channel`, `distribution`, `env`
- [ ] `app.json`/`app.config.ts` ha `bundleIdentifier`, `package`, `runtimeVersion` (policy), `updates.url`, `scheme`
- [ ] Credenziali: `credentialsSource` coerente (managed vs local); file sensibili in `.gitignore`
- [ ] Env/secrets: `API_URL` per ambiente in `eas.json` + `eas env` per override; secrets in `eas secret`
- [ ] OTA: `expo-updates` installato, `runtimeVersion` policy scelta, canale matcha profilo build
- [ ] Submit: profilo `submit.production` con `ascApiKeyPath` / `serviceAccountKeyPath` (path env var)
- [ ] Metadata: `store.config.json` presente se usato
- [ ] Niente `console.log`, codice commentato, TODO nel diff
- [ ] `PROJECT_LOG.md` aggiornato (file toccati, decisioni, rischi)
| Cambiare native code senza aggiornare `runtimeVersion` | Policy `fingerprint` o bump manuale `runtimeVersion` |
| `eas build` senza `--profile` (usa default) | Sempre `eas build --profile development|preview|production --platform all|android|ios` |
| `eas update` su canale senza build compatibile | Verifica `runtimeVersion` su build target prima di pubblicare |
| Credenziali locali committate | `credentials/` in `.gitignore`; `eas credentials` per setup |
  }
}
```

**Campi profilo build principali** (da `eas/json.md` + `build/eas-json.md`):
| Campo | Tipo | Descrizione |
|---|---|---|
| `distribution` | `store \| internal \| simulator` | `store` = App Store/Play; `internal` = ad hoc/APK; `simulator` = iOS Simulator |
| `channel` | string | Canale update per `expo-updates` (es. `development`, `preview`, `production`) |
| `developmentClient` | boolean | `true` = build con `expo-dev-client` (dev build nativo) |
| `android.buildType` | `apk \| aab` | `apk` per internal/distribuzione diretta; `aab` per Play Store |
| `android.credentialsSource` | `local \| remote` | `local` = keystore in repo/ci; `remote` = gestito da Expo |
| `ios.simulator` | boolean | `true` = build per Simulator (solo `distribution: simulator`) |
| `ios.image` | string | Immagine macOS runner (es. `latest`, `macos-15`) |
| `credentialsSource` | `local \| remote` | Dove prendere credenziali firma |
| `env` | object | Variabili d'ambiente iniettate nel build (anche `EXPO_PUBLIC_*`) |
| `autoIncrement` | boolean | Auto-bump `versionCode`/`buildNumber` (richiede `appVersionSource`) |
| `node` / `nodeVersion` | string | Versione Node per build server |
| `cache` | object | Cache custom (es. `node_modules`, `gradle`) |
| `artifactPath` | string | Percorso output artifact (default auto) |

---

## 5. Build & credentials

- **Managed credentials (default)**: Expo genera/gestisce keystore (Android) e provisioning/cert (iOS) — zero config, `credentialsSource: "remote"`.
- **Local credentials**: `credentialsSource: "local"` + file in `credentials/` (già in `.gitignore`): `keystore.jks`, `key.properties`, `profile.mobileprovision`, `cert.p12` o `asc.p8`. Usa `eas credentials` per configurare.
- **Internal distribution**: `distribution: "internal"` → APK (Android) / ad hoc IPA (iOS) condivisibili via URL.
- **Dev client**: `developmentClient: true` + `distribution: "internal"` → build con `expo-dev-client` per dev nativo.
- **Local builds**: `eas build --local` per debug / policy sicurezza (richiede Xcode/Android SDK locali).
- **Auto-submit**: `submit: { production: { ... } }` + `--auto-submit` su `eas build`.

---

## 6. Env & secrets

| Tipo | Comando | Uso |
|---|---|---|
| **Env variabili** | `eas env:create --scope project --environment production --name API_URL --value "https://..."` | Iniettate in build (`eas.json` → `env`) e runtime (via `process.env` / `expo-constants`) |
| **Secrets** | `eas secret:create --scope project --environment production --name SENTRY_DSN --value "..."` | Non inlined nel bundle; disponibili solo in build server / Workflows |
| **EXPO_PUBLIC_\*** | Prefisso per variabili che finiscono nel bundle JS (es. `EXPO_PUBLIC_API_URL`) | Accessibili lato client via `Constants.expoConfig.extra` |

**Best practice Fantascimmiapp:**
- `API_URL` per ambiente → `eas.json` profilo `env` (sovrascrivibile da `eas env`)
- Secrets (Sentry, API keys terze parti) → `eas secret`, **mai** in repo / `eas.json`
- `.env.local` / `.env.*.local` per dev locale (gitignored)
**Documentazione ufficiale (versionata per SDK 58):**
- Index: `https://docs.expo.dev/eas/index.md`
- Config `eas.json`: `https://docs.expo.dev/eas/json.md`
- CLI reference: `https://docs.expo.dev/eas/cli.md`
- Build: `https://docs.expo.dev/build/introduction.md` + `https://docs.expo.dev/build/eas-json.md`
- Submit: `https://docs.expo.dev/deploy/submit-to-app-stores.md`
- Update: `https://docs.expo.dev/eas-update/introduction.md` + `https://docs.expo.dev/eas-update/runtime-versions.md`
- Metadata: `https://docs.expo.dev/eas/metadata.md`
- Workflows: `https://docs.expo.dev/eas/workflows/introduction.md`

**Regola**: non fidarti della memoria. Se non sei sicuro, apri la pagina `.md` corrispondente o cerca nel codice esistente.