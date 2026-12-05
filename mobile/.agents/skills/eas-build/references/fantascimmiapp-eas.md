# Fantascimmiapp — EAS Configuration Target

Questo file documenta la configurazione **target** per Fantascimmiapp. Non è ancora applicata (task separato post-skill).

---

## 1. `eas.json` completo proposto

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
      "channel": "development",
      "env": {
        "API_URL": "https://dev-api.fantascimmiapp.local",
        "EXPO_PUBLIC_API_URL": "https://dev-api.fantascimmiapp.local",
        "APP_ENV": "development"
      },
      "ios": {
        "simulator": false,
        "credentialsSource": "remote"
      },
      "android": {
        "credentialsSource": "remote",
        "buildType": "apk"
      }
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview",
      "env": {
        "API_URL": "https://preview-api.fantascimmiapp.com",
        "EXPO_PUBLIC_API_URL": "https://preview-api.fantascimmiapp.com",
        "APP_ENV": "preview"
      },
      "ios": {
        "simulator": false,
        "credentialsSource": "local",
        "image": "latest"
      },
      "android": {
        "buildType": "apk",
        "credentialsSource": "local",
        "image": "ubuntu-22.04"
      }
    },
    "production": {
      "channel": "production",
      "autoIncrement": true,
      "env": {
        "API_URL": "https://api.fantascimmiapp.com",
        "EXPO_PUBLIC_API_URL": "https://api.fantascimmiapp.com",
        "APP_ENV": "production"
      },
      "ios": {
        "credentialsSource": "local",
        "image": "latest"
      },
      "android": {
        "buildType": "aab",
        "credentialsSource": "local",
        "image": "ubuntu-22.04"
      }
    }
  },
  "submit": {
    "production": {
      "android": {
        "serviceAccountKeyPath": "$GOOGLE_SERVICE_ACCOUNT_KEY_PATH",
        "track": "production",
        "releaseStatus": "completed"
      },
      "ios": {
        "appleTeamId": "$APPLE_TEAM_ID",
        "ascApiKeyPath": "$ASC_API_KEY_PATH",
        "ascApiKeyIssuerId": "$ASC_API_KEY_ISSUER_ID",
        "ascApiKeyId": "$ASC_API_KEY_ID",
        "ascAppId": "$ASC_APP_ID",
        "sku": "fantascimmiapp",
        "companyName": "Fantascimmiapp SRL",
        "language": "it-IT"
      }
    }
  },
  "update": {
    "production": { "channel": "production" },
    "preview": { "channel": "preview" },
    "development": { "channel": "development" }
  }
}
```

---

## 2. `app.json` / `app.config.ts` target

```json
---

## 4. Strategia OTA per Fantascimmiapp

| Scenario | Azione |
|---|---|
| **Bug fix JS/CSS** (no native change) | `eas update --channel production --message "Fix: ..."` |
| **Hotfix critico** | `eas update --channel production --message "Hotfix" --rollout 10` → monitora → 100% |
| **Nuova feature** | Build `preview` → test QA → build `production` → `eas submit` |
| **Native change** (nuova lib, config plugin) | Nuovo build `production` (runtimeVersion `fingerprint` auto-incrementa) → submit |
| **Rollback emergenza** | `eas update:rollback --channel production` |

**Regola d'oro**: `runtimeVersion: { "policy": "fingerprint" }` → sicurezza automatica. Se dimentichi di bumpare versione su native change, `fingerprint` cambia e update non viene applicato a build vecchie.

---

## 5. Checklist Pre-Release (prima di primo `eas build --profile production`)

### Identità app
- [ ] `bundleIdentifier` / `package` definiti e registrati su App Store Connect / Play Console (ADR)
- [ ] `scheme` definito (`fantascimmiapp`) per deep link
- [ ] Icone: `icon.png` (1024x1024), adaptive icon Android, splash screen (light/dark)
- [ ] `version` / `buildNumber` / `versionCode` iniziali sensati

### Credenziali & Firma
- [ ] Deciso: **managed** vs **local** credentials (per production → local consigliato per controllo)
- [ ] Se local: `keystore.jks` + `key.properties` generati e sicuri; `profile.mobileprovision` + `cert.p12` / `asc.p8` configurati
- [ ] `eas credentials` verificato per entrambi i platform

### Env & Secrets
- [ ] `eas env:create` per `API_URL` / `EXPO_PUBLIC_API_URL` / `APP_ENV` (3 ambienti)
- [ ] `eas secret:create` per `SENTRY_DSN`, `GOOGLE_MAPS_API_KEY`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`
- [ ] `eas env:create --scope account` per `APPLE_TEAM_ID`, `ASC_API_KEY_ISSUER_ID`, `ASC_API_KEY_ID`, `ASC_APP_ID`

### Store Listing (Metadata)
- [ ] `store.config.ts` creato con: nome, descrizione, keyword, privacy policy URL, support URL, categorie, age rating
- [ ] Screenshot: iPhone 6.7", 6.5", iPad Pro 3a gen; Android phone, 7", 10"
- [ ] Feature graphic (1024x500), icon (512x512), promo video (opzionale)
- [ ] `eas metadata:validate` passa

### OTA
- [ ] `npx expo install expo-updates` eseguito
- [ ] `eas update:configure` eseguito
- [ ] `runtimeVersion` policy = `fingerprint` impostata
- [ ] Canali `development`/`preview`/`production` creati su EAS

### Build & Submit
- [ ] `eas build --profile development --platform all` testato (dev build funziona)
- [ ] `eas build --profile preview --platform all` testato (internal distribution funziona)
- [ ] `eas build --profile production --platform all --auto-submit` pronto (credenziali submit configurate)
- [ ] `eas metadata:push` testato (store listing aggiornato)

---

## 6. Comandi rapidi reference

```bash
# Setup iniziale (una volta)
cd mobile
npx eas-cli@latest login
npx eas-cli@latest init
npx expo install expo-updates expo-secure-store
npx eas-cli@latest update:configure

# Build development (dev client)
npx eas-cli@latest build --profile development --platform all

# Build preview (QA)
npx eas-cli@latest build --profile preview --platform all

# Build production + submit
npx eas-cli@latest build --profile production --platform all --auto-submit

# OTA hotfix
npx eas-cli@latest update --channel production --message "Fix: descrizione"

# Rollback
npx eas-cli@latest update:rollback --channel production

# Metadata
npx eas-cli@latest metadata:pull
npx eas-cli@latest metadata:push

# Credenziali
npx eas-cli@latest credentials
```

---

## 7. Rischi & Decisioni aperte (da risolvere pre-production)

| Rischio | Decisione necessaria |
|---|---|
| Bundle ID / Package name | ADR: scegliere `com.fantascimmiapp.app` o variante; verificare disponibilità store |
| Credenziali: managed vs local | Production → local (controllo), Preview → managed (velocità)? |
| `runtimeVersion` policy | `fingerprint` (sicuro) vs `appVersion` (semplice) — attualmente `fingerprint` |
| Sentry / Error tracking | Integrare `sentry-expo` + `SENTRY_DSN` secret? |
| Push notifications | `expo-push-notifications` + `promptToConfigurePushNotifications` in `eas.json`? |
| App variant (free/pro) | Monorepo con varianti? Al momento no — single app. |
| EAS Workflows vs GitHub Actions | Valutare `.eas/workflows/` per CI/CD nativo Expo. |

---

## 8. Reference canonici per implementazione

- `eas.json` schema: `https://docs.expo.dev/eas/json.md`
- Build profiles: `https://docs.expo.dev/build/eas-json.md`
- Submit config: `https://docs.expo.dev/submit/eas-json.md`
- Update config: `https://docs.expo.dev/eas-update/getting-started.md`
- Metadata config: `https://docs.expo.dev/eas/metadata/config.md`
- Credentials: `https://docs.expo.dev/app-signing/app-credentials.md`
- Env/Secrets: `https://docs.expo.dev/eas/environment-variables.md` + `https://docs.expo.dev/eas/secrets.md`
{
  "expo": {
    "name": "Fantascimmiapp",
    "slug": "fantascimmiapp",
    "version": "1.0.0",
    "scheme": "fantascimmiapp",
    "bundleIdentifier": "com.fantascimmiapp.app",   // DA DEFINIRE (ADR separato)
    "package": "com.fantascimmiapp.app",            // DA DEFINIRE (ADR separato)
    "runtimeVersion": {
      "policy": "fingerprint"
    },
    "updates": {
      "url": "https://u.expo.dev/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "enabled": true
    },
    "icon": "./assets/images/icon.png",
    "userInterfaceStyle": "automatic",
    "ios": {
      "bundleIdentifier": "com.fantascimmiapp.app",
      "buildNumber": "1",
      "supportsTablet": true,
      "infoPlist": {
        "NSAppTransportSecurity": { "NSAllowsArbitraryLoads": false },
        "NSCameraUsageDescription": "Per scannerizzare QR code inviti lega",
        "NSPhotoLibraryUsageDescription": "Per selezionare avatar profilo"
      }
    },
    "android": {
      "package": "com.fantascimmiapp.app",
      "versionCode": 1,
      "adaptiveIcon": {
        "backgroundColor": "#0D0D0D",
        "foregroundImage": "./assets/images/android-icon-foreground.png",
        "backgroundImage": "./assets/images/android-icon-background.png",
        "monochromeImage": "./assets/images/android-icon-monochrome.png"
      },
      "permissions": ["INTERNET", "CAMERA", "READ_MEDIA_IMAGES"],
      "edgeToEdgeEnabled": true
    },
    "plugins": [
      "expo-router",
      "expo-secure-store",
      [
        "expo-splash-screen",
        {
          "backgroundColor": "#0D0D0D",
          "image": "./assets/images/splash-icon.png",
          "imageWidth": 76,
          "dark": {
            "backgroundColor": "#0D0D0D",
            "image": "./assets/images/splash-icon-dark.png"
          }
        }
      ],
      [
        "expo-updates",
        {
          "username": "fantascimmiapp"
        }
      ]
    ],
    "experiments": {
      "typedRoutes": true,
      "reactCompiler": true
    }
  }
}
```

> **Nota**: `bundleIdentifier` / `package` sono **placeholder**. Vanno definiti in ADR separato prima di primo build production. Devono essere univoci su App Store Connect / Play Console.

---

## 3. Env & Secrets target

### `eas env` (project-scoped per ambiente)
| Nome | Development | Preview | Production |
|---|---|---|---|
| `API_URL` | `https://dev-api.fantascimmiapp.local` | `https://preview-api.fantascimmiapp.com` | `https://api.fantascimmiapp.com` |
| `EXPO_PUBLIC_API_URL` | (stesso `API_URL`) | (stesso `API_URL`) | (stesso `API_URL`) |
| `APP_ENV` | `development` | `preview` | `production` |

### `eas secret` (project-scoped)
| Nome | Descrizione |
|---|---|
| `SENTRY_DSN` | Sentry error tracking |
| `GOOGLE_MAPS_API_KEY` | Mappe (se usato) |
| `KEYSTORE_PASSWORD` | Password keystore Android (se local credentials) |
| `KEY_PASSWORD` | Password key Android |
| `ASC_API_KEY_PATH` | Path file `.p8` (già in `submit` via `$ASC_API_KEY_PATH`) |
| `GOOGLE_SERVICE_ACCOUNT_KEY_PATH` | Path file `.json` (già in `submit` via `$...`) |

### Account-scoped (condivisi)
| Nome | Descrizione |
|---|---|
| `APPLE_TEAM_ID` | Team ID Apple Developer |
| `ASC_API_KEY_ISSUER_ID` | Issuer ID ASC API Key |
| `ASC_API_KEY_ID` | Key ID ASC API Key |
| `ASC_APP_ID` | App Store Connect App ID |