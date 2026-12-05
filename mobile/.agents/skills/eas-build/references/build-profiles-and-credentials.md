# Build Profiles & Credentials — EAS Build

## 1. Tre profili standard Fantascimmiapp

| Profilo | `distribution` | `channel` | `developmentClient` | Uso principale |
|---|---|---|---|---|
| `development` | `internal` | `development` | `true` | Dev build per Expo Go / dev client locale |
| `preview` | `internal` | `preview` | `false` | Build QA / TestFlight Internal / Play Internal |
| `production` | `store` | `production` | `false` | Build per App Store / Play Store |

### Esempio `eas.json` profili

```json
{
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
  }
}
```

---

## 2. Credenziali: Managed vs Local

### Managed (default, `credentialsSource: "remote"`)
- Expo genera e gestisce: **Android keystore** (`.jks`), **iOS provisioning profile** + **distribution certificate** (`.p12`).
- Zero config; credenziali salvate su server Expo (crittografate).
- `eas credentials` per visualizzare/ruotare.
- **Consigliato per**: team piccoli, avvio rapido, CI/CD standard.

### Local (`credentialsSource: "local"`)
- Tu fornisci: `keystore.jks` + `key.properties` (Android), `profile.mobileprovision` + `cert.p12` / `asc.p8` (iOS).
- File in `credentials/` (già in `.gitignore`).
- `eas credentials` → "Use local credentials" per configurare path.
- **Obbligatorio per**: enterprise distribution, policy sicurezza aziendale, build `--local`.

### Combinazione per-platform
```json
{
  "build": {
    "preview": {
      "android": { "credentialsSource": "local" },
      "ios": { "credentialsSource": "remote" }
    }
  }
}
```

---

## 3. Internal Distribution (`distribution: "internal"`)

| Piattaforma | Output | Installazione |
|---|---|---|
| Android | `.apk` (non `.aab`) | Direct install / ADB / URL Expo |
| iOS | Ad hoc `.ipa` (provisioning ad hoc) | URL Expo / TestFlight (se profile ad hoc) |

- Condivisibile via link Expo (scadenza 30gg) o Expo Orbit.
- Non richiede App Store Connect / Play Console.
- **Usa per**: preview QA, stakeholder, device farm.

---

## 4. Development Client (`developmentClient: true`)

- Build include `expo-dev-client` → "custom Expo Go" con tue native modules.
- Richiede `distribution: "internal"` (non `store`).
- `channel: "development"` per OTA su dev build.
- **Usa per**: sviluppo con native code custom, `expo run:ios|android` alternativo cloud.

---

## 5. Simulator Builds (`distribution: "simulator"`, `ios.simulator: true`)

- Output: `.app` per iOS Simulator (x86_64 / arm64).
- Solo macOS runner; non installabile su device fisico.
- Veloci per test CI / snapshot testing.
- `ios.image` per scegliere runner macOS (es. `macos-15` per Xcode 16).

---

## 6. Local Builds (`eas build --local`)

```bash
eas build --profile development --platform ios --local
eas build --profile preview --platform android --local
```

- Esegue build su **tua macchina** (richiede Xcode / Android SDK).
- Usa credenziali locali (`credentialsSource: "local"` obbligatorio).
- Utile per: debug build failures, policy "no cloud", air-gapped.
- **Non** usa infrastruttura Expo; log locale.

---

## 7. Auto-submit (`--auto-submit`)

```bash
eas build --profile production --platform all --auto-submit
```

- Dopo build riuscito, invia automaticamente a store via `submit` profile.
- Richiede `submit.production` configurato (vedi `submit-and-metadata.md`).
- Utile in CI / Workflows per release automatizzate.

---

## 8. Artifact Path

```json
{
  "build": {
    "production": {
      "artifactPath": "./builds/{{platform}}/{{profile}}/{{appVersion}}-{{buildNumber}}"
    }
  }
}
```

Variabili: `{{platform}}`, `{{profile}}`, `{{appVersion}}`, `{{buildNumber}}`, `{{channel}}`, `{{timestamp}}`.
Default: `./builds/{{platform}}/{{profile}}/`.

---

## 9. Monorepo / App Variants

Se `mobile/` è in monorepo con `package.json` root:

```json
{
  "build": {
    "production": {
      "workingDirectory": "./mobile"
    }
  }
}
```

Per varianti (es. `free` / `pro`): profili separati + `android.applicationId` / `ios.bundleIdentifier` per variant.

---

## 10. Comandi utili credenziali

```bash
npx eas-cli@latest credentials                    # UI interattiva gestione credenziali
npx eas-cli@latest credentials:configure --platform android --type keystore
npx eas-cli@latest credentials:configure --platform ios --type provisioning-profile
npx eas-cli@latest build:credentials --profile preview --platform android
```

---

## 11. Reference canonici

- `https://docs.expo.dev/build/eas-json.md#build-profiles` — profili build completi
- `https://docs.expo.dev/app-signing/app-credentials.md` — managed vs local credentials
- `https://docs.expo.dev/build/internal-distribution.md` — internal distribution
- `https://docs.expo.dev/build-reference/local-builds.md` — local builds
- `https://docs.expo.dev/build/automate-submissions.md` — auto-submit
- `https://docs.expo.dev/eas/json.md#build-profiles` — schema campi profilo