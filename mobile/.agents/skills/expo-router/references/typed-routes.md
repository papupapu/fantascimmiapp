# Typed Routes — Zod validation, parametri opzionali, array

## Abilitazione (già in `app.json`)

```json
{
  "expo": {
    "router": {
      "typedRoutes": true
    }
  }
}
```

Rigenera i tipi: `npx expo start --clear` o `npx expo install expo-router`.

## Uso base con `useLocalSearchParams`

```tsx
// app/league/[leagueId]/roster.tsx
import { useLocalSearchParams } from 'expo-router';
import { z } from 'zod';

const paramsSchema = z.object({
  leagueId: z.string().uuid(), // o cuid, o string().min(1)
});

export default function RosterScreen() {
  const raw = useLocalSearchParams();
  const { leagueId } = paramsSchema.parse(raw); // valida + tipa
  // leagueId: string
}
```

## Parametri opzionali

```tsx
// app/league/[leagueId]/standings.tsx?week=3
const paramsSchema = z.object({
  leagueId: z.string().uuid(),
  week: z.coerce.number().int().positive().optional(), // undefined se assente
});

// Nel componente
const { leagueId, week } = paramsSchema.parse(useLocalSearchParams());
// week: number | undefined
```

## Array / catch-all (raro)

```tsx
// app/settings/[...sections].tsx
const paramsSchema = z.object({
  sections: z.array(z.string()).optional(), // ['notifications', 'privacy']
});
```

## Query string (non nei parametri path)

```tsx
// URL: /league/123/auction?status=live&round=2
import { useLocalSearchParams } from 'expo-router';

const querySchema = z.object({
  status: z.enum(['live', 'paused', 'ended']).optional(),
  round: z.coerce.number().int().positive().optional(),
});

export default function AuctionScreen() {
  const { leagueId } = useLocalSearchParams<{ leagueId: string }>();
  const { status, round } = querySchema.parse(useLocalSearchParams());
  // NB: useLocalSearchParams include ANCHE query string in Expo Router
}
```

> **Nota**: in Expo Router `useLocalSearchParams()` restituisce **path params + query string** fusi. Per separarli, usa `useSearchParams()` da `expo-router` (restituisce `URLSearchParams`).

## Validazione stretta (strict)

```tsx
// Rifiuta chiavi extra
const strictSchema = z.object({
  leagueId: z.string().uuid(),
}).strict(); // o z.strictObject({...})
```

## Type inference per hook custom

```tsx
// hooks/useLeagueParams.ts
import { useLocalSearchParams } from 'expo-router';
import { z } from 'zod';

const leagueParamsSchema = z.object({
  leagueId: z.string().uuid(),
});

export function useLeagueParams() {
  return leagueParamsSchema.parse(useLocalSearchParams());
}

// Uso
const { leagueId } = useLeagueParams(); // string tipato
```

## Error handling

```tsx
import { router } from 'expo-router';

export default function RosterScreen() {
  const raw = useLocalSearchParams();
  const result = paramsSchema.safeParse(raw);
  
  if (!result.success) {
    // Parametri invalidi → 404 o redirect
    router.replace('/+not-found'); // o home
    return null;
  }
  
  const { leagueId } = result.data;
  // ...
}
```

## Generazione link tipati (con `Link`)

```tsx
import { Link } from 'expo-router';

// Path params interpolati
<Link href={`/league/${leagueId}/roster`} />

// Con query string
<Link href={{ pathname: `/league/${leagueId}/standings`, params: { week: 3 } }} />
```

## Tipi generati

Con `typedRoutes: true`, Expo genera `expo-router/entry` con tipi come:

```ts
// Tipo generato (esempio)
declare module 'expo-router' {
  interface Routes {
    '/league/[leagueId]/roster': { leagueId: string };
    '/league/[leagueId]/standings': { leagueId: string; week?: string };
    '/squad/lineup': undefined;
  }
}
```

Questi tipi alimentano l'autocompletamento in `Link href={...}` e `router.push({ pathname: ... })`.