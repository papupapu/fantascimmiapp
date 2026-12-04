# Setup & Config — TanStack Query v5

## 1. Installazione

```bash
cd mobile
npx expo install @tanstack/react-query @react-native-async-storage/async-storage
npm i @tanstack/query-async-storage-persister@5.108.4 @tanstack/react-query-persist-client@5.108.4
# Dev-only (task separato):
# npm i -D @tanstack/eslint-plugin-query @rozenite/tanstack-query-plugin
```

## 2. QueryClient factory (`src/lib/query-client.ts`)

```ts
import { QueryClient } from '@tanstack/react-query';

export function createQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 30_000,
        gcTime: 300_000,
        retry: 2,
        retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30_000),
        networkMode: 'online',
        refetchOnWindowFocus: false,
        refetchOnReconnect: true,
        throwOnError: (error) => error instanceof ApiError && error.status >= 500,
      },
      mutations: {
        retry: 0,
        networkMode: 'online',
      },
    },
  });
}
```

**Perché questi default:**
| Opzione | Valore | Rationale |
|---|---|---|
| `staleTime: 30s` | 30_000 | Bilancia freshness e rete |
| `gcTime: 5min` | 300_000 | Abbastanza per navigazione back/forth |

## 3. Providers (`src/lib/providers.tsx`)

```tsx
'use client';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { PersistQueryClientProvider } from '@tanstack/react-query-persist-client';
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { useEffect, useState } from 'react';
import { AppState, Platform } from 'react-native';
import { focusManager, onlineManager } from '@tanstack/react-query';
import * as Network from 'expo-network';
import { createQueryClient } from './query-client';

const persister = createAsyncStoragePersister({
  storage: AsyncStorage,
  key: 'fantascimmiapp-qc',
  throttleTime: 1_000,
  maxAge: 24 * 60 * 60 * 1_000,
  dehydrateOptions: {
    shouldDehydrateQuery: (query) => query.state.status === 'success',
  },
});

let queryClient: QueryClient | null = null;
export function getQueryClient() {
  if (!queryClient) queryClient = createQueryClient();
  return queryClient;
}

function setupFocusManager() {
  if (Platform.OS !== 'web') {
    const onAppStateChange = (status: string) => {
      focusManager.setFocused(status === 'active');
    };
    const subscription = AppState.addEventListener('change', onAppStateChange);
    return () => subscription.remove();
  }
  return () => {};
}

function setupOnlineManager() {
  let initialized = false;
  const eventSubscription = Network.addNetworkStateListener((state) => {
    initialized = true;
    onlineManager.setOnline(!!state.isConnected);
  });
  Network.getNetworkStateAsync()
    .then((state) => {
      if (!initialized) onlineManager.setOnline(!!state.isConnected);
    })
    .catch(() => {});
  return () => eventSubscription.remove();
}

export function Providers({ children }: { children: React.ReactNode }) {
  const [client] = useState(() => getQueryClient());

  useEffect(() => {
    const cleanupFocus = setupFocusManager();
    const cleanupOnline = setupOnlineManager();
    return () => { cleanupFocus(); cleanupOnline(); };
  }, []);

  return (
    <QueryClientProvider client={client}>
      <PersistQueryClientProvider
        client={client}
        persister={persister}
      >
        {children}
      </PersistQueryClientProvider>
    </QueryClientProvider>
  );
}
```

## 4. Focus Manager (AppState)

- Su native: `AppState.addEventListener('change', ...)` → `focusManager.setFocused(status === 'active')`
- Su web: `focusManager` usa già `window.focus`/`blur` nativo
- **Non** usare `refetchOnWindowFocus: true` — conflitto

## 5. Online Manager (expo-network)

```ts
import { onlineManager } from '@tanstack/react-query';
import * as Network from 'expo-network';

onlineManager.setEventListener((setOnline) => {
  let initialized = false;
  const sub = Network.addNetworkStateListener((state) => {
    initialized = true;
    setOnline(!!state.isConnected);
  });
  Network.getNetworkStateAsync()
    .then((state) => { if (!initialized) setOnline(!!state.isConnected); })
    .catch(() => {});
  return () => sub.remove();
});
```

- `expo-network` è in Expo SDK → `npx expo install expo-network` se non presente
- Alternativa: `@react-native-community/netinfo` (anche in Expo Go)

## 6. Persistenza AsyncStorage

```ts
const persister = createAsyncStoragePersister({
  storage: AsyncStorage,
  key: 'fantascimmiapp-qc',
  throttleTime: 1_000,
  maxAge: 24 * 60 * 60 * 1_000,
  dehydrateOptions: {
    shouldDehydrateQuery: (query) => query.state.status === 'success',
  },
});
```

**Cosa NON persistere:**
- Mutation (non hanno cache query)
- Query con dati sensibili (token, auth, pagamenti)
- Query con `staleTime: 0` (asta live) — inutile

## 7. DevTools opzionali

| Tool | Installazione | Note |
|---|---|---|
| `@rozenite/tanstack-query-plugin` | `npm i -D @rozenite/tanstack-query-plugin` | Richiede Rozenite setup + dev build; `useTanStackQueryDevTools(client)` in `Providers` |
| `rn-better-dev-tools` | `npm i -D rn-better-dev-tools` | App macOS standalone |
| Flipper plugin | `npm i -D react-query-native-devtools` | Legacy Flipper |

## 8. ESLint Plugin

```bash
npm i -D @tanstack/eslint-plugin-query
```

```js
// eslint.config.js
import pluginQuery from '@tanstack/eslint-plugin-query';

export default [
  // ...existing
  {
    plugins: { '@tanstack/query': pluginQuery },
    rules: {
      ...pluginQuery.configs.recommended.rules,
      '@tanstack/query/no-rest-destructuring': 'off',
    },
  },
];
```

Regole utili: `exhaustive-deps` per query keys, `prefer-query-object-syntax`, `no-unnecessary-fetch`.

## 9. React Compiler (attivo in `app.json`)

- `reactCompiler: true` → niente `useMemo`/`useCallback` manuali
- `queryOptions` e factory `qk` sono già stabili
- `queryFn` inline vanno bene; se estrai funzioni, non serve `useCallback`

## 10. File creati dal setup

```
mobile/src/
├── lib/
│   ├── query-client.ts       # createQueryClient()
│   ├── query-keys.ts         # factory qk
│   ├── providers.tsx         # Providers + persistenza + focus/online
│   └── api-client.ts         # fetch wrapper + ApiError (vedi reference)
├── app/_layout.tsx           # importa Providers
```
| `retry: 2` | 2 | Backoff esponenziale |
| `networkMode: 'online'` | — | Delega a `onlineManager` |
| `refetchOnWindowFocus: false` | — | Usa `focusManager` + `AppState` |
| `throwOnError` | solo 5xx | 4xx gestiti in UI |