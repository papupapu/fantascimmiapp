# Persistence & DevTools — TanStack Query v5

## 1. Persistenza con AsyncStorage

### Architettura
```
PersistQueryClientProvider
  └── createAsyncStoragePersister (AsyncStorage)
        ├── throttleTime: 1000ms (batch writes)
        ├── maxAge: 24h (TTL)
        └── dehydrateOptions.shouldDehydrateQuery: solo status === 'success'
```

### Codice completo (`src/lib/providers.tsx`)

```tsx
import { PersistQueryClientProvider } from '@tanstack/react-query-persist-client';
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister';
import AsyncStorage from '@react-native-async-storage/async-storage';

const persister = createAsyncStoragePersister({
  storage: AsyncStorage,
  key: 'fantascimmiapp-qc',
  throttleTime: 1_000,
  maxAge: 24 * 60 * 60 * 1_000,
  dehydrateOptions: {
    shouldDehydrateQuery: (query) => query.state.status === 'success',
  },
});

export function Providers({ children }) {
  const [client] = useState(() => getQueryClient());

  return (
    <QueryClientProvider client={client}>
      <PersistQueryClientProvider
        client={client}
        persister={persister}
        // hydrationBoundary: <HydrationGate /> // vedi sotto
      >
        {children}
      </PersistQueryClientProvider>
    </QueryClientProvider>
  );
}
```

### Hydration gate (evita flicker SSR/client)

```tsx
import { useIsHydrated } from '@tanstack/react-query-persist-client';

export function HydrationGate({ children }: { children: React.ReactNode }) {
  const isHydrated = useIsHydrated();
  if (!isHydrated) return <AppLoadingSkeleton />; // o null
  return <>{children}</>;
}
```

Poi in `Providers`:
```tsx
<PersistQueryClientProvider
  client={client}
  persister={persister}
  hydrationBoundary: <HydrationGate />
>
  {children}
</PersistQueryClientProvider>
```

### Cosa persistere / non persistere

| Tipo | Persistere? | Perché |
|---|---|---|
| Query `status === 'success'` | ✅ | Dati già validati, UX istantanea al reload |
| Query `status === 'error'` | ❌ | Ritenta al mount (retry logic) |
| Query `status === 'pending'` | ❌ | Incomplete, stale by definition |
| Mutation | ❌ | Non hanno cache query; side-effect già eseguito |
| Query auth/token | ❌ | Sicurezza + `maxAge` breve non basta |
| Asta live (`staleTime: 0`) | ❌ | Dati vecchi inutili; refetch immediato meglio |

### Upgrade path: `expo-sqlite/kv-store`

Se AsyncStorage non basta (volume > 6MB, query complesse, transazioni):

```ts
import { SQLiteStorage } from 'expo-sqlite/kv-store';

const sqlitePersister = createAsyncStoragePersister({
  storage: new SQLiteStorage('fantascimmiapp-query-cache'),
  // stesso resto...
});
```

Nota: su web richiede `wasm` + header COEP/COOP in `metro.config.js` (vedi docs `expo-sqlite`).

## 2. DevTools

### Rozenite (consigliato per team)

```bash
npm i -D @rozenite/tanstack-query-plugin
# Seguire Rozenite getting-started (config Metro, dev build)
```

```tsx
// in Providers.tsx
import { useTanStackQueryDevTools } from '@rozenite/tanstack-query-plugin';

export function Providers({ children }) {
  const [client] = useState(() => getQueryClient());
  useTanStackQueryDevTools(client); // solo dev
  // ...
}
```

**Requisiti:**
- Dev build (`npx expo run:ios|android` o `eas build --profile development`)
- Rozenite Metro plugin configurato
- Appare in React Native DevTools sidebar → "TanStack Query"

### Alternative

| Tool | Install | Piattaforma | Note |
|---|---|---|---|
| `rn-better-dev-tools` | `npm i -D rn-better-dev-tools` | macOS app | Standalone, bello |
| Flipper plugin | `npm i -D react-query-native-devtools` | Flipper | Legacy, deprecato |
| Reactotron plugin | `npm i -D reactotron-react-query` | Reactotron | Se già usi Reactotron |

## 3. Testing persistenza (manuale)

1. Avvia app, naviga a schermate con query (lega, roster, asta)
2. Chiudi app completamente (swipe up / task killer)
3. Riapri app → dati visibili **istantaneamente** (prima di refetch)
4. Log: `console.log('hydrated', queryClient.getQueryCache().findAll())` in `useEffect` mount

## 4. Troubleshooting

| Sintomo | Causa probabile | Fix |
|---|---|---|
| Cache non ripristinata | `shouldDehydrateQuery` troppo restrittivo | Verifica `query.state.status === 'success'` |
| Dati vecchi in asta live | Persistenza attiva su query `staleTime: 0` | Escludi chiavi asta da persistenza o `maxAge: 0` |
| Errore `AsyncStorage not found` | Package non installato / non in Expo Go | `npx expo install @react-native-async-storage/async-storage` (v2.2.0) |
| DevTools non appaiono | Rozenite non configurato / non dev build | Seguire getting-started Rozenite + `npx expo run:ios` |