# Setup & Config — EAS CLI & eas.json

## 1. Installazione EAS CLI

```bash
# EAS CLI non è una dipendenza del progetto; si usa via npx (npm/yarn/pnpm/bun)
npx eas-cli@latest --version          # verifica versione (target: 28.1.x)
npx eas-cli@latest login              # login account Expo (browser o CLI)
npx eas-cli@latest whoami             # verifica account loggato
npx eas-cli@latest init               # crea progetto su EAS, genera eas.json base
```

> **Nota**: `bun.lock` non presente → usa `npx eas-cli@latest`, non `bunx`.

**Requisiti**: Node.js 20.18.3+ o 22+ (LTS). EAS CLI 28.x stampa warning su Node 20.

---

## 2. Struttura `eas.json` generata da `eas init`

```json
{
  "cli": {
    "version": ">= 28.1.0",
    "requireCommit": true,
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "channel": "development"
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview"
    },
    "production": {
      "channel": "production",
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {}
---

## 3. Campi profilo `build` (da `eas/json.md` + `build/eas-json.md`)

### Comuni (tutte le piattaforme)

| Campo | Tipo | Descrizione |
|---|---|---|
| `distribution` | `store \| internal \| simulator` | `store` = App Store/Play; `internal` = ad hoc/APK; `simulator` = iOS Simulator |
| `channel` | string | Canale update per `expo-updates` (es. `development`, `preview`, `production`) |
| `developmentClient` | boolean | `true` = build con `expo-dev-client` (dev build nativo) |
| `env` | object | Variabili d'ambiente iniettate nel build (anche `EXPO_PUBLIC_*`) |
| `autoIncrement` | boolean | Auto-bump `versionCode` (Android) / `buildNumber` (iOS) |
| `node` | string | Versione Node per build server (es. `22.x`) |
| `nodeVersion` | string | Alias di `node` |
| `cache` | object | Config cache custom (`key`, `paths`) |
| `artifactPath` | string | Percorso output artifact (default auto) |
| `credentialsSource` | `local \| remote` | Dove prendere credenziali firma (override per-platform) |

### Android-specifici

| Campo | Tipo | Descrizione |
|---|---|---|
| `android.buildType` | `apk \| aab` | `apk` per internal/distribuzione diretta; `aab` per Play Store |
| `android.gradleCommand` | string | Comando Gradle custom (es. `:app:assembleRelease`) |
| `android.ndkVersion` | string | Versione NDK |
| `android.credentialsSource` | `local \| remote` | Override per Android |
| `android.image` | string | Immagine runner Linux (default `ubuntu-22.04`) |
| `android.withoutCredentials` | boolean | Build senza firma (solo `distribution: internal`) |

### iOS-specifici

| Campo | Tipo | Descrizione |
|---|---|---|
| `ios.simulator` | boolean | `true` = build per iOS Simulator (`distribution: simulator`) |
| `ios.image` | string | Immagine macOS runner (es. `latest`, `macos-15`, `macos-14`) |
| `ios.credentialsSource` | `local \| remote` | Override per iOS |
| `ios.cocoapods` | string | Versione CocoaPods (es. `1.15.2`) |
| `ios.scheme` | string | Xcode scheme (default da `expo.scheme` / `app.json`) |
| `ios.buildConfiguration` | string | `Release` / `Debug` |
| `ios.withoutCredentials` | boolean | Build senza firma (solo `distribution: internal/simulator`) |
  }
}
```

---

## 4. Config nativa in `app.json` / `app.config.ts` (CNG)

> **Regola CNG**: non modificare `ios/` / `android/` a mano (gitignored). Configura tutto in `app.json` / `app.config.ts` + config plugins.

### Campi obbligatori per EAS Build / Submit / Update

```json
{
  "expo": {
    "name": "Fantascimmiapp",
    "slug": "fantascimmiapp",
    "version": "1.0.0",
    "scheme": "fantascimmiapp",
    "bundleIdentifier": "com.fantascimmiapp.app",     // iOS — DA DEFINIRE (ADR separato)
    "package": "com.fantascimmiapp.app",              // Android — DA DEFINIRE (ADR separato)
    "runtimeVersion": { "policy": "appVersion" },     // O "fingerprint" / custom
    "updates": {
      "url": "https://u.expo.dev/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "enabled": true
    },
    "icon": "./assets/images/icon.png",
    "ios": {
      "bundleIdentifier": "com.fantascimmiapp.app",
      "buildNumber": "1",
      "supportsTablet": true
    },
    "android": {
      "package": "com.fantascimmiapp.app",
      "versionCode": 1,
      "adaptiveIcon": { ... },
      "permissions": []
    }
  }
}
```

### `runtimeVersion` policies (da `eas-update/runtime-versions.md`)

| Policy | Comportamento | Quando usare |
|---|---|---|
| `"appVersion"` | Deriva da `expo.version` (es. `1.0.0` → runtime `1.0.0`) | Semplice; bump version quando cambia native |
| `"fingerprint"` | Hash dei file che impattano native runtime (gradle, podfile, config plugins) | Sicuro; runtime cambia auto quando serve |
| Custom string | `"1.0.0"` manuale | Controllo totale; responsabilità sviluppatore |

**Platform-specific**: `"android": { "runtimeVersion": { "policy": "fingerprint" } }` ha precedenza su top-level.

### `updates.url`
Generata da `eas update:configure` → punta a `https://u.expo.dev/<project-id>`. Non modificare a mano.

---

## 5. Config plugins per native code

Se aggiungi librerie con native code (es. `expo-camera`, `expo-secure-store`, `react-native-ble-plx`):

```bash
npx expo install expo-camera
# plugin auto-aggiunto in app.json se supportato (CNG)
```

Per librerie non-Expo: config plugin custom o `mods` in `app.config.ts`.

---

## 6. Verifica configurazione

```bash
npx eas-cli@latest build:configure    # verifica e aggiorna eas.json / app.json
npx eas-cli@latest credentials        # gestisci credenziali (managed/local)
npx eas-cli@latest inspect:build --profile production --platform ios
```

---

## 7. Reference canonici

- `https://docs.expo.dev/eas/json.md` — schema completo `eas.json`
- `https://docs.expo.dev/build/eas-json.md` — profili build dettagliati
- `https://docs.expo.dev/eas/cli.md#eas-init` — `eas init`
- `https://docs.expo.dev/workflow/configuration.md` — `app.json` / `app.config.ts`
- `https://docs.expo.dev/eas-update/runtime-versions.md` — runtime version policies
### Sezione `cli` (da `eas/json.md`)

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `version` | string (semver range) | — | Range versioni CLI supportate; errore se fuori range |
| `requireCommit` | boolean | `false` | Richiede working tree pulito per `eas build`/`update` |
| `appVersionSource` | `local \| remote` | `local` (con warning) | Fonte `versionCode`/`buildNumber`: `remote` = server Expo |
| `promptToConfigurePushNotifications` | boolean | `true` | Prompt per push notifications setup |