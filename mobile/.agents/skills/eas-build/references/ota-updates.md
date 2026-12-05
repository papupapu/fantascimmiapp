# OTA Updates — Expo Update (expo-updates)

## 1. Installazione & configurazione iniziale

```bash
cd mobile
npx expo install expo-updates
npx eas-cli@latest update:configure
```

`update:configure` fa:
- Aggiunge `runtimeVersion` in `app.json` (policy `appVersion` di default)
- Imposta `updates.url` = `https://u.expo.dev/<project-id>`
- Abilita `updates.enabled: true`
- Crea canale `production` su EAS

---

## 2. Concetti chiave

| Concetto | Descrizione |
|---|---|
| **Canale (`channel`)** | Stringa in `eas.json` build profile + `eas update --channel`. Mappa 1:1 con branch se non configurato diversamente. |
| **Branch** | Nome logico Git (es. `main`, `preview/pr-123`). `eas update --branch` pubblica su branch. |
| **Runtime Version** | Garantisce compatibilità native↔JS. Policy: `appVersion`, `fingerprint`, o custom. |
| **Update** | Bundle JS + asset pubblicato su canale/branch. Scaricato da app al lancio. |
| **Rollout** | Pubblicazione graduale (% utenti). Monitoraggio error rate su dashboard Expo. |
| **Rollback** | Ripristino update precedente su canale. |

---

## 3. Runtime Version Policies (da `eas-update/runtime-versions.md`)

| Policy | Config | Quando cambia runtime |
|---|---|---|
| `appVersion` | `"runtimeVersion": { "policy": "appVersion" }` | Quando `expo.version` cambia (es. `1.0.0` → `1.0.1`) |
| `fingerprint` | `"runtimeVersion": { "policy": "fingerprint" }` | Quando file nativi cambiano (gradle, podfile, config plugins, native code) |
| Custom | `"runtimeVersion": "1.0.0"` | Manuale — responsabilità sviluppatore |

**Platform-specific:**
```json
{
  "expo": {
    "runtimeVersion": { "policy": "appVersion" },
    "android": { "runtimeVersion": { "policy": "fingerprint" } }
  }
}
```
Android usa `fingerprint`, iOS usa `appVersion` (precedenza platform-specific).

---

## 4. Canali vs Branch

```
┌─────────────────────────────────────────────────────────────┐
│  Build Profile (eas.json)          │  Update Command        │
│  ─────────────────────             │  ───────────────       │
│  "channel": "production"           │  eas update --channel  │
│  "channel": "preview"              │    production          │
│  "channel": "development"          │  eas update --branch   │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Rollout & Rollback

### Rollout graduale
```bash
# 10% → monitora → 50% → 100%
npx eas-cli@latest update --channel production --message "v1.1.0" --rollout 10
npx eas-cli@latest update:rollout --channel production --rollout 50
npx eas-cli@latest update:rollout --channel production --rollout 100
```
- Dashboard Expo mostra error rate per rollout.
- Se error rate alto → `eas update:rollback`.

### Rollback
```bash
# Ripristina update precedente su canale
npx eas-cli@latest update:rollback --channel production

# Rollback a update specifico (da `eas update:list`)
npx eas-cli@latest update:rollback --channel production --update-id <update-id>
```

---

## 7. Preview per PR / commit

```bash
# GitHub Action per PR preview (usa GitHub Action Expo)
# .github/workflows/preview.yml
jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: expo/expo-github-action@v8
      - run: npx eas-cli@latest update --branch preview/pr-${{ github.event.pull_request.number }} --message "PR #${{ github.event.pull_request.number }} preview" --non-interactive
```
- Genera QR code per test su dev build con stesso runtime.
- Utile per review design / QA senza build store.

---

## 8. `useUpdates()` — JS API runtime (da `expo-updates` SDK 58)

```tsx
import { useUpdates } from 'expo-updates'

function UpdateBanner() {
  const { updateAvailable, isChecking, isDownloading, downloadProgress, checkForUpdate, fetchUpdate, reload } = useUpdates()

  useEffect(() => {
    checkForUpdate()
  }, [])

  if (updateAvailable) {
    return (
      <View>
        <Text>Nuova versione disponibile!</Text>
        <Button title="Aggiorna ora" onPress={async () => { await fetchUpdate(); reload() }} />
      </View>
    )
  }
  return null
}
```

**Metodi principali:**
- `checkForUpdate()` → verifica se c'è update su canale corrente
- `fetchUpdate()` → scarica update
- `reload()` → riavvia app con nuovo bundle
- `updateAvailable` / `isDownloading` / `downloadProgress` → stato UI

---

## 9. Strategia OTA Fantascimmiapp

| Ambiente | Canale | Runtime Policy | Frequenza update |
|---|---|---|---|
| Development | `development` | `appVersion` | Ad ogni commit (dev build) |
| Preview / QA | `preview` | `fingerprint` (Android) / `appVersion` (iOS) | Ad ogni PR merge / release candidate |
| Production | `production` | `fingerprint` | Solo patch bug fix / hotfix (no native change) |

**Regole:**
1. **Mai** pubblicare update su `production` se native code cambiato senza nuovo build (usa `fingerprint` per sicurezza).
2. Hotfix JS/CSS → `eas update --channel production` → utenti ricevono al prossimo avvio.
3. Feature nuove → build `preview` → test → build `production` → submit store.
4. Rollback immediato se crash/error rate > soglia.

---

## 10. Comandi utili

```bash
npx eas-cli@latest update:list --channel production --limit 10
npx eas-cli@latest update:view --channel production --update-id <id>
npx eas-cli@latest channel:list
npx eas-cli@latest channel:create --channel preview --branch preview
npx eas-cli@latest channel:delete --channel old-channel
```

---

## 11. Reference canonici

- `https://docs.expo.dev/eas-update/introduction.md` — overview
- `https://docs.expo.dev/eas-update/getting-started.md` — quick start
- `https://docs.expo.dev/eas-update/runtime-versions.md` — runtime version policies
- `https://docs.expo.dev/eas-update/eas-cli.md` — `eas update` / `channel` / `rollout` / `rollback`
- `https://docs.expo.dev/eas-update/deployment.md` — deployment guide (preview → production)
- `https://docs.expo.dev/eas-update/rollouts.md` — rollout graduali
- `https://docs.expo.dev/eas-update/rollbacks.md` — rollback
- `https://docs.expo.dev/versions/latest/sdk/updates.md` — `expo-updates` JS API (`useUpdates`)
- `https://docs.expo.dev/eas-update/github-actions.md` — GitHub Action per PR preview
- **Canale** = stringa fissa nel profilo build (es. `production`). App buildata con quel profilo ascolta **solo** quel canale.
- **Branch** = nome dinamico (es. `main`, `preview/pr-123`). `eas update --branch preview/pr-123` pubblica su branch; app con canale `preview` riceve se `channel` mappato a branch.
- **Mapping canale→branch**: configurabile su dashboard Expo o `eas channel:create --channel preview --branch preview`.

---

## 5. Pubblicare update

```bash
# Canale production (utenti finali)
npx eas-cli@latest update --channel production --message "Fix login button alignment"

# Branch preview (QA / PR)
npx eas-cli@latest update --branch preview/pr-123 --message "Preview PR #123"

# Con rollout graduale (10% utenti)
npx eas-cli@latest update --channel production --message "New feature" --rollout 10

# Specificare runtime version manualmente (se policy custom)
npx eas-cli@latest update --channel production --message "Fix" --runtime-version "1.0.1"
```

**Output**: URL update + QR code per test immediato.