# Submit & Metadata — Expo Submit / Expo Metadata

## 1. Expo Submit — Pubblicazione su App Store

### Prerequisiti
- **iOS**: App Store Connect API Key (`.p8`) + `appleTeamId` + `ascAppId` (opzionale, per skip creazione app)
- **Android**: Google Play Service Account Key (`.json`) con permessi `Release Manager` + `App Access`

### Configurazione `eas.json` → `submit`

```json
{
  "submit": {
    "production": {
      "android": {
        "serviceAccountKeyPath": "./credentials/google-play.json",
        "track": "production",
        "releaseStatus": "completed",
        "rollout": 1.0
      },
      "ios": {
        "appleTeamId": "XXXXXXXXXX",
        "ascApiKeyPath": "./credentials/asc.p8",
        "ascApiKeyIssuerId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "ascApiKeyId": "ABCDE12345",
        "ascAppId": "1234567890",
        "sku": "fantascimmiapp",
        "companyName": "Fantascimmiapp SRL",
        "language": "it-IT",
        "bundleIdentifier": "com.fantascimmiapp.app"
      }
    }
  }
}
```

> **Nota**: path credenziali (`.p8`, `.json`) possono usare env var: `$ASC_API_KEY_PATH`, `$GOOGLE_SERVICE_ACCOUNT_KEY_PATH`. I file vanno in `credentials/` (gitignored) o scaricati da secret in CI.

### Comandi Submit

```bash
# Submit manuale post-build
npx eas-cli@latest submit --platform all --profile production
npx eas-cli@latest submit --platform ios --profile production
npx eas-cli@latest submit --platform android --profile production

# Auto-submit (dopo build riuscito)
npx eas-cli@latest build --profile production --platform all --auto-submit

# Submit specifico build (da build ID)
npx eas-cli@latest submit --platform ios --profile production --build-id <build-id>
```

### Track Android / Release Status

| Track | Uso |
|---|---|
| `production` | Rilascio pubblico (richiede review Google) |
| `beta` | Closed/Open testing |
---

## 2. Expo Metadata — Store Listing da Repo

### Cos'è
Gestisce **tutto** lo store listing (screenshot, descrizioni, privacy policy, age rating, categorie, prezzi) come file nel repo → `eas metadata:push` pubblica su App Store Connect / Play Console.

### Setup

```bash
npx eas-cli@latest metadata:pull      # Scarica config attuale da store → store.config.json
npx eas-cli@latest metadata:push      # Pubblica config locale → store
npx eas-cli@latest metadata:validate  # Valida config locale
```

### Struttura `store.config.json` (esempio)

```json
{
  "apple": {
    "appName": "Fantascimmiapp",
    "subtitle": "Il tuo fantacalcio premium",
    "description": "Gestisci leghe, aste, formazioni e classifiche...",
    "keywords": "fantacalcio,leghe,aste,formazioni,classifiche",
    "supportUrl": "https://fantascimmiapp.com/support",
    "marketingUrl": "https://fantascimmiapp.com",
    "privacyPolicyUrl": "https://fantascimmiapp.com/privacy",
    "primaryCategory": "SPORTS",
    "secondaryCategory": "GAMES",
    "ageRating": "4+",
    "version": "1.0.0",
    "whatsNew": "Prima release",
    "screenshots": {
      "iphone6_7": ["./store/screenshots/iphone6_7/1.png", "..."],
      "iphone6_5": [...],
      "ipadPro3": [...]
    },
    "appClip": { ... }
  },
  "google": {
    "title": "Fantascimmiapp",
    "shortDescription": "Il tuo fantacalcio premium",
    "fullDescription": "Gestisci leghe, aste, formazioni e classifiche...",
    "locale": "it-IT",
    "category": "SPORTS",
    "tags": ["fantacalcio", "leghe", "aste"],
    "contentRating": "Everyone",
    "privacyPolicyUrl": "https://fantascimmiapp.com/privacy",
    "supportEmail": "support@fantascimmiapp.com",
    "screenshots": {
      "phone": ["./store/screenshots/phone/1.png", "..."],
      "sevenInch": [...],
      "tenInch": [...],
      "tv": [...]
    },
    "featureGraphic": "./store/graphics/feature.png",
    "icon": "./store/graphics/icon.png",
    "promoVideoUrl": "https://youtube.com/watch?v=..."
  }
}
```

### `store.config.ts` (TypeScript, raccomandato)

```ts
// mobile/store.config.ts
import { defineAppStoreConfig, definePlayStoreConfig } from 'eas/metadata'

export default {
  apple: defineAppStoreConfig({
    appName: 'Fantascimmiapp',
    subtitle: 'Il tuo fantacalcio premium',
    // ...
    screenshots: {
      iphone6_7: ['./store/screenshots/iphone6_7/1.png', './store/screenshots/iphone6_7/2.png'],
    },
  }),
  google: definePlayStoreConfig({
    title: 'Fantascimmiapp',
    shortDescription: 'Il tuo fantacalcio premium',
    // ...
    screenshots: {
      phone: ['./store/screenshots/phone/1.png', './store/screenshots/phone/2.png'],
    },
  }),
}
```

### Workflow consigliato
1. `eas metadata:pull` → ottieni config attuale
2. Modifica `store.config.ts` (commit in repo)
3. `eas metadata:validate` → controlla errori
4. `eas metadata:push` → pubblica su store
5. In CI: step `metadata:push` dopo build/submit

---

## 3. Prerequisiti Store (checklist pre-release)

### iOS (App Store Connect)
- [ ] App creata su App Store Connect (o `ascAppId` noto)
- [ ] Bundle ID registrato (`com.fantascimmiapp.app`)
- [ ] Certificato distribuzione + provisioning profile (managed o local)
- [ ] Privacy Policy URL pubblico
- [ ] Screenshot obbligatori: iPhone 6.7", 6.5", iPad Pro 3a gen (se supportato)
- [ ] Age rating completato (questionario)
- [ ] Informazioni versione (`whatsNew`, copyright, contatti)

### Android (Google Play Console)
- [ ] App creata su Play Console
- [ ] Package name registrato (`com.fantascimmiapp.app`)
- [ ] Keystore upload (o managed da Expo)
- [ ] Privacy Policy URL pubblico
- [ ] Target API level >= 34 (Android 14)
- [ ] Screenshot: phone, 7", 10", TV (se supportato)
- [ ] Feature graphic (1024x500), icon (512x512)
- [ ] Content rating (questionario IARC)
- [ ] Target audience / news app declaration (se applicabile)

---

## 4. Integrazione `eas.json` build ↔ submit ↔ metadata

```json
{
  "build": {
    "production": {
      "channel": "production",
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "android": { "serviceAccountKeyPath": "$GOOGLE_SERVICE_ACCOUNT_KEY_PATH" },
      "ios": {
        "appleTeamId": "$APPLE_TEAM_ID",
        "ascApiKeyPath": "$ASC_API_KEY_PATH",
        "ascApiKeyIssuerId": "$ASC_API_KEY_ISSUER_ID",
        "ascApiKeyId": "$ASC_API_KEY_ID"
      }
    }
  },
  "update": {
    "production": { "channel": "production" }
  }
}
```

- `autoIncrement: true` → `appVersionSource: "remote"` in `cli` (gestito da Expo).
- Credenziali submit via env var (non committate).
- `update.production.channel` = canale OTA per build production.

---

## 5. Comandi utili

```bash
# Submit
npx eas-cli@latest submit:list --platform ios --profile production
npx eas-cli@latest submit:status --platform ios --submission-id <id>

# Metadata
npx eas-cli@latest metadata:pull --platform all
npx eas-cli@latest metadata:push --platform ios
npx eas-cli@latest metadata:validate --platform android
npx eas-cli@latest metadata:schema --platform ios  # schema JSON per IDE
```

---

## 6. Reference canonici

- `https://docs.expo.dev/deploy/submit-to-app-stores.md` — Submit overview
- `https://docs.expo.dev/submit/eas-json.md` — `submit` schema in `eas.json`
- `https://docs.expo.dev/submit/ios.md` — iOS submit dettagliato
- `https://docs.expo.dev/submit/android.md` — Android submit dettagliato
- `https://docs.expo.dev/eas/metadata.md` — Metadata overview
- `https://docs.expo.dev/eas/metadata/config.md` — `store.config.json` / `.ts` schema
- `https://docs.expo.dev/eas/metadata/schema.md` — Schema completo per IDE
- `https://docs.expo.dev/build/automate-submissions.md` — Auto-submit
| `alpha` | Alpha testing |
| `internal` | Internal testing (veloce, no review) |

| Release Status | Descrizione |
|---|---|
| `completed` | Pubblicato subito (dopo review) |
| `draft` | Bozza su Play Console |
| `halted` | Rilascio interrotto |
| `inProgress` | Rollout graduale (con `rollout`: 0.1 = 10%) |