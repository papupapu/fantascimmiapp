---
name: expo-router
description: Add or change routes, navigation patterns, deep links, and typed routes in an Expo Router application. Use when adding screens, modifying navigation structure, handling URL parameters, or configuring deep linking.
license: MIT
---

# Expo Router — Fantascimmiapp conventions

> **Versione SDK**: Expo 58 (React Native 0.88, React 19.3). Le API cambiano ogni major release — consulta sempre `https://docs.expo.dev/versions/v58.0.0/router/introduction/` o `https://docs.expo.dev/llms.txt` prima di scrivere codice router.

## 1. Struttura route (source of truth: `mobile/src/app/`)

```
mobile/src/app/
├── _layout.tsx           # Root layout (stack/tabs providers, providers globali)
├── (auth)/               # Route group — non appare nell'URL
│   ├── _layout.tsx       # Stack per auth (login, register, onboarding)
│   ├── login.tsx
│   └── register.tsx
├── (app)/                # Route group — app autenticata
│   ├── _layout.tsx       # Tabs layout (bottom tabs + header)
│   ├── index.tsx         # Dashboard / Home
│   ├── league/
│   │   ├── _layout.tsx   # Stack per league detail
│   │   ├── index.tsx     # League overview
│   │   ├── roster.tsx    # Rosa squadra
│   │   ├── auction.tsx   # Asta live
│   │   └── standings.tsx # Classifica
│   ├── squad/
│   │   ├── _layout.tsx
│   │   ├── index.tsx     # La mia squadra
│   │   └── lineup.tsx    # Formazione giornata
│   └── settings.tsx
├── +not-found.tsx        # 404 fallback
└── +html.tsx             # Web HTML export (se usato)
```

**Regole:**
- **Route groups** `(auth)`, `(app)` per separare logica auth vs app — non generano segmenti URL
- **File = screen** — ogni `.tsx` in `app/` è una route
- **`_layout.tsx`** definisce il navigator (Stack, Tabs, Drawer) per quel segmento
- **Componenti/hooks/utils** stanno **fuori** da `app/` (`src/components/`, `src/hooks/`, `src/lib/`)

## 2. Typed Routes (obbligatorio)

`app.json` ha `"expo.router": { "typedRoutes": true }` → genera `expo-router/entry` con tipi.

```tsx
// src/app/league/[leagueId]/roster.tsx
import { useLocalSearchParams } from 'expo-router';

export default function RosterScreen() {
  const { leagueId } = useLocalSearchParams<{ leagueId: string }>();
  // leagueId è string | string[] — valida con Zod se serve
}
```

**Pattern per parametri complessi:**
```tsx
// src/app/auction/[auctionId]/bid.tsx
const { auctionId, playerId } = useLocalSearchParams<{ auctionId: string; playerId: string }>();
```

## 3. Navigation programmatica

```tsx
import { router } from 'expo-router';
import { Link } from 'expo-router';

// Link dichiarativo (preferito)
<Link href={`/league/${leagueId}/roster`}>

// Push programmatico (dopo azione)
router.push(`/league/${leagueId}/auction`);

// Replace (per auth flow — non tornare al login)
router.replace('/(app)/');

// Back
router.back();

// Con parametri query
router.push({ pathname: '/league/[leagueId]/standings', params: { leagueId, week: 3 } });
```

**Deep link handling** — configurato in `app.json` → `scheme: "fantascimmiapp"`. Testa con:
```bash
npx uri-scheme open "fantascimmiapp://league/123/roster" --ios
npx uri-scheme open "fantascimmiapp://league/123/roster" --android
```

## 4. Layout annidati (pattern reale del progetto)

### Root layout (`app/_layout.tsx`)
```tsx
import { Stack } from 'expo-router';
import { Providers } from '@/lib/providers'; // QueryClient, Zustand, theme

export default function RootLayout() {
  return (
    <Stack screenOptions={{ headerShown: false }}>
      <Stack.Screen name="(auth)" options={{ presentation: 'modal' }} />
      <Stack.Screen name="(app)" />
      <Stack.Screen name="+not-found" />
    </Stack>
  );
}
```

### App layout con tabs (`app/(app)/_layout.tsx`)
```tsx
import { Tabs } from 'expo-router';
import { useAuth } from '@/hooks/useAuth';

export default function AppLayout() {
  const { isAuthenticated } = useAuth();
  
  if (!isAuthenticated) {
    return <Stack.Screen name="(auth)" options={{ presentation: 'modal' }} />;
  }

  return (
    <Tabs
      screenOptions={{
        headerShown: false,
        tabBarActiveTintColor: 'gold',
        tabBarInactiveTintColor: 'gray',
      }}
    >
      <Tabs.Screen name="index" title="Home" options={{ tabBarIcon: HomeIcon }} />
      <Tabs.Screen name="league" title="Lega" options={{ tabBarIcon: TrophyIcon }} />
      <Tabs.Screen name="squad" title="Rosa" options={{ tabBarIcon: UsersIcon }} />
      <Tabs.Screen name="settings" title="Impostazioni" options={{ tabBarIcon: SettingsIcon }} />
    </Tabs>
  );
}
```

## 5. Regole Fantascimmiapp (anti-pattern comuni)

| ❌ Non fare | ✅ Invece |
|-------------|-----------|
| Mettere componenti in `app/` | `src/components/`, `src/hooks/` |
| Usare `router.push` per tutto | `Link` per navigazione dichiarativa |
| Hardcode URL stringhe | Typed routes + `href` con template literal |
| Dimenticare `useLocalSearchParams` con tipi | Sempre tipare i parametri |
| Layout senza `screenOptions` coerenti | Definisci `headerShown`, `presentation` una volta per layout |
| Deep link non testati | Aggiungi test manuale in DoD (§5 AGENTS.md root) |

## 6. Reference files

- [references/route-structure.md](references/route-structure.md) — convenzioni naming, gruppi, layout annidati
- [references/typed-routes.md](references/typed-routes.md) — Zod validation, parametri opzionali, array
- [references/navigation-patterns.md](references/navigation-patterns.md) — push/replace/back, modal, deep links, auth guards
- [references/tabs-stack.md](references/tabs-stack.md) — Tabs + Stack combinati, header, icone, badge

## 7. Checklist prima di chiudere un task router

- [ ] `npx expo lint` verde
- [ ] `npx tsc --noEmit` verde (typed routes generano tipi)
- [ ] Deep link testato manualmente (iOS + Android se possibile)
- [ ] Nessun componente/hook in `app/` — tutto in `src/`
- [ ] Parametri URL tipati con `useLocalSearchParams<{...}>()`
- [ ] `PROJECT_LOG.md` aggiornato (nuove route, cambiamenti nav)