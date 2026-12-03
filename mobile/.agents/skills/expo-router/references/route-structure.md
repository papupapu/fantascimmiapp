# Route Structure — Convenzioni naming, gruppi, layout annidati

## File system = Route tree

```
app/
├── _layout.tsx           # Root — Stack principale
├── +not-found.tsx        # 404 (obbligatorio per typedRoutes)
├── +html.tsx             # Web export (opzionale)
├── (auth)/               # Route GROUP — no URL segment
│   ├── _layout.tsx       # Stack auth (modal)
│   ├── login.tsx
│   ├── register.tsx
│   └── onboarding.tsx
├── (app)/                # Route GROUP — app autenticata
│   ├── _layout.tsx       # Tabs root
│   ├── index.tsx         # "/" → Dashboard
│   ├── league/
│   │   ├── _layout.tsx   # Stack league detail
│   │   ├── index.tsx     # "/league/:leagueId"
│   │   ├── roster.tsx    # "/league/:leagueId/roster"
│   │   ├── auction.tsx   # "/league/:leagueId/auction"
│   │   └── standings.tsx # "/league/:leagueId/standings"
│   ├── squad/
│   │   ├── _layout.tsx
│   │   ├── index.tsx     # "/squad"
│   │   └── lineup.tsx    # "/squad/lineup"
│   └── settings.tsx      # "/settings"
└── _error.tsx            # Error boundary (opzionale)
```

## Naming conventions

| Tipo | Pattern | Esempio |
|------|---------|---------|
| Route group | `(nome)` | `(auth)`, `(app)`, `(onboarding)` |
| Dynamic segment | `[param]` | `[leagueId]`, `[playerId]` |
| Catch-all | `[...slug]` | `[...path]` (raro) |
| Layout | `_layout.tsx` | Sempre lowercase underscore |
| Not found | `+not-found.tsx` | Prefisso `+` |
| HTML export | `+html.tsx` | Prefisso `+` |

## Layout annidati — come comporre

```
Root Stack (app/_layout.tsx)
├── (auth) Stack — modal presentation
└── (app) Tabs
    ├── index (Home)
    ├── league Stack
    │   ├── index (League overview)
    │   ├── roster
    │   ├── auction
    │   └── standings
    ├── squad Stack
    │   ├── index (My squad)
    │   └── lineup
    └── settings
```

**Regola**: ogni `_layout.tsx` definisce **un solo navigator** (Stack, Tabs, Drawer). Non mischiare.

## Route groups — quando usarli

| Gruppo | Scopo | Presentation |
|--------|-------|--------------|
| `(auth)` | Login, register, onboarding | `modal` (non torna indietro) |
| `(app)` | App autenticata con tabs | `default` (tabs persistenti) |
| `(onboarding)` | Primi passi post-login | `modal` o `push` |

Non apparire nell'URL: `(auth)/login` → `/login`, non `/(auth)/login`.

## File speciali

| File | Quando serve |
|------|--------------|
| `+not-found.tsx` | **Sempre** con `typedRoutes: true` — fallback 404 |
| `+html.tsx` | Solo se servi web statico (`npx expo export`) |
| `_error.tsx` | Error boundary per subtree (opzionale) |
| `route.ts` | Route middleware (advanced, raro) |

## Import path aliases (da `tsconfig.json`)

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@/components/*": ["src/components/*"],
      "@/hooks/*": ["src/hooks/*"],
      "@/lib/*": ["src/lib/*"]
    }
  }
}
```

Usa `@/` per import non-route — evita `../../../`.