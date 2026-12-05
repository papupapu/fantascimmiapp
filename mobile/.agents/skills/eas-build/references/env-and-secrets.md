# Env & Secrets — EAS Build

## 1. Differenza: Env vs Secrets

| Caratteristica | `eas env` (Environment Variables) | `eas secret` (Secrets) |
|---|---|---|
| **Visibilità build** | Iniettate come `process.env` / `import.meta.env` nel build server | Iniettate come `process.env` solo nel build server |
| **Nel bundle JS** | `EXPO_PUBLIC_*` → inlined nel bundle (accessibili client-side) | **Mai** inlined nel bundle |
| **Runtime app** | Via `expo-constants` (`Constants.expoConfig.extra`) | Non disponibili runtime app |
| **Caso d'uso** | `API_URL`, feature flags, config per ambiente | API keys terze parti, Sentry DSN, DB password, keystore password |
| **Scope** | `project` / `account` / `branch` | `project` / `account` / `branch` |
| **CLI** | `eas env:create/list/get/delete` | `eas secret:create/list/get/delete` |

---

## 2. `eas env` — Environment Variables

### Creazione
```bash
# Project-scoped (per questo progetto EAS)
npx eas-cli@latest env:create --scope project --environment production --name API_URL --value "https://api.fantascimmiapp.com"
npx eas-cli@latest env:create --scope project --environment preview --name API_URL --value "https://preview-api.fantascimmiapp.com"
npx eas-cli@latest env:create --scope project --environment development --name API_URL --value "https://dev-api.fantascimmiapp.local"

# Account-scoped (condivise tra progetti)
npx eas-cli@latest env:create --scope account --environment production --name SENTRY_ORG --value "fantascimmiapp"

# Branch-scoped (per preview branch)
npx eas-cli@latest env:create --scope branch --branch preview/pr-123 --name API_URL --value "https://pr-123-api.fantascimmiapp.com"
```

### In `eas.json` (build profile `env`)
```json
{
  "build": {
    "production": {
      "env": { "API_URL": "https://api.fantascimmiapp.com" }
    },
    "preview": {
      "env": { "API_URL": "https://preview-api.fantascimmiapp.com" }
    }
  }
}
```
> I valori in `eas.json` hanno **priorità più bassa** rispetto a `eas env` (project/account/branch scope). Ordine precedenza: branch > project > account > eas.json.

### `EXPO_PUBLIC_*` — Client-side
```bash
npx eas-cli@latest env:create --scope project --environment production --name EXPO_PUBLIC_API_URL --value "https://api.fantascimmiapp.com"
```
- Prefisso `EXPO_PUBLIC_` → variabile inlined nel **bundle JS** (come Vite/Next.js).
- Accessibile in app: `Constants.expoConfig.extra.EXPO_PUBLIC_API_URL` o `process.env.EXPO_PUBLIC_API_URL` (con `expo-constants`).
- **Non usare per secrets** — chiunque può estrarle dal bundle.

### Liste / Lettura / Cancellazione
```bash
npx eas-cli@latest env:list --scope project --environment production
npx eas-cli@latest env:get --scope project --environment production --name API_URL
npx eas-cli@latest env:delete --scope project --environment production --name OLD_VAR
```
---

## 3. `eas secret` — Secrets

### Creazione
```bash
# Project-scoped
npx eas-cli@latest secret:create --scope project --environment production --name SENTRY_DSN --value "https://xxx@sentry.io/123"
npx eas-cli@latest secret:create --scope project --environment production --name GOOGLE_MAPS_API_KEY --value "AIza..."
npx eas-cli@latest secret:create --scope project --environment production --name KEYSTORE_PASSWORD --value "supersecret"

# Branch-scoped (es. preview PR)
npx eas-cli@latest secret:create --scope branch --branch preview/pr-123 --name STRIPE_SECRET_KEY --value "sk_test_..."
```

### Utilizzo in build / Workflows
- Disponibili come `process.env.SECRET_NAME` **solo nel build server** (non nel bundle).
- In Workflows (`.eas/workflows/*.yaml`): `${{ secrets.SECRET_NAME }}`.
- **Non** accessibili via `Constants.expoConfig.extra` / `expo-constants` a runtime.

### Liste / Lettura / Cancellazione
```bash
npx eas-cli@latest secret:list --scope project --environment production
npx eas-cli@latest secret:get --scope project --environment production --name SENTRY_DSN
npx eas-cli@latest secret:delete --scope project --environment production --name OLD_SECRET
```

---

## 4. Scope: project / account / branch

| Scope | Visibilità | Uso tipico |
|---|---|---|
| `project` | Solo questo progetto EAS | `API_URL`, `SENTRY_DSN` specifici app |
| `account` | Tutti i progetti dell'account Expo | `SENTRY_ORG`, `APPLE_TEAM_ID` condivisi |
| `branch` | Solo build da quel branch Git | `API_URL` per preview PR, feature flags temporanee |

**Precedenza** (più alto vince): `branch` > `project` > `account` > `eas.json`.

---

## 5. `.env*.local` — Sviluppo locale

```bash
# mobile/.env.local (gitignored)
API_URL=https://dev-api.fantascimmiapp.local
EXPO_PUBLIC_API_URL=https://dev-api.fantascimmiapp.local
```

- Usate da `expo start` / `npx expo run:ios|android` (Metro).
- **Non** usate da `eas build` (cloud) — lì servono `eas env` / `eas secret`.
- Già in `.gitignore`: `.env*.local`.

---

## 6. `app.config.ts` per config dinamica

```ts
// mobile/app.config.ts
import { ConfigContext, ExpoConfig } from 'expo/config'

export default ({ config }: ConfigContext): ExpoConfig => ({
  ...config,
  extra: {
    apiUrl: process.env.API_URL ?? 'https://api.fantascimmiapp.com',
    env: process.env.APP_ENV ?? 'development',
  },
  // runtimeVersion policy dinamica
  runtimeVersion: process.env.RUNTIME_VERSION_POLICY === 'fingerprint'
    ? { policy: 'fingerprint' }
    : { policy: 'appVersion' },
})
```

- `app.config.ts` viene valutato **sia in locale che su EAS Build**.
- `process.env` include `eas env` / `eas secret` iniettati.
- Permette config condizionale per ambiente senza duplicare `app.json`.

---

## 7. CI / Workflows integration

### GitHub Actions (esempio)
```yaml
# .github/workflows/build-preview.yml
env:
  API_URL: ${{ secrets.PREVIEW_API_URL }}
  SENTRY_DSN: ${{ secrets.SENTRY_DSN }}
steps:
  - uses: actions/checkout@v4
  - uses: expo/expo-github-action@v8
    with:
      eas-version: latest
      token: ${{ secrets.EXPO_TOKEN }}
  - run: npx eas-cli@latest build --profile preview --platform all --non-interactive
```

### Expo Workflows (`.eas/workflows/build.yaml`)
```yaml
jobs:
  build_preview:
    type: build
    params:
      platform: all
      profile: preview
    env:
      API_URL: ${{ vars.PREVIEW_API_URL }}
    secrets:
      - SENTRY_DSN
```

---

## 8. Best practice Fantascimmiapp

| Variabile | Tipo | Scope | Dove |
|---|---|---|---|
| `API_URL` | `env` (con `EXPO_PUBLIC_` per client) | `project` per ambiente | `eas.json` build profile `env` + `eas env` override |
| `SENTRY_DSN` | `secret` | `project` | `eas secret` |
| `GOOGLE_MAPS_API_KEY` | `secret` | `project` | `eas secret` |
| `KEYSTORE_PASSWORD` | `secret` | `project` | `eas secret` (se local credentials) |
| `APPLE_TEAM_ID` | `env` | `account` | `eas env --scope account` |
| `ASC_API_KEY_*` | `secret` | `project` | `eas secret` (per submit) |
| `GOOGLE_SERVICE_ACCOUNT_KEY` | `secret` | `project` | `eas secret` (per submit) |

---

## 9. Anti-pattern

| ❌ Non fare | ✅ Invece |
|---|---|
| Mettere `SENTRY_DSN` in `eas.json` o `.env` committato | `eas secret:create --scope project` |
| Usare `EXPO_PUBLIC_` per API keys private | Solo per config pubbliche (URL pubblici, feature flags) |
| Dimenticare `eas env` per `preview` / `development` | Crea env per **ogni** ambiente build |
| Hardcodare `API_URL` in `app.json` | `app.config.ts` + `process.env.API_URL` |
| Condividere secrets tra progetti senza `account` scope | `eas env/secret --scope account` per valori comuni |

---

## 10. Reference canonici

- `https://docs.expo.dev/eas/json.md#environment-variables` — `eas env` schema
- `https://docs.expo.dev/eas/environment-variables.md` — env variables guide
- `https://docs.expo.dev/eas/secrets.md` — secrets guide
- `https://docs.expo.dev/build-reference/variables.md` — variabili build server
- `https://docs.expo.dev/workflow/configuration.md#dynamic-configuration` — `app.config.ts`