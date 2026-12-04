---
name: tanstack-query
description: Manage server state with TanStack Query v5 — fetching, caching, invalidation, optimistic mutations, pagination, and prefetching in this Expo/React Native app. Use when adding data fetching, implementing live updates (auctions), handling optimistic updates, or configuring cache behavior.
license: MIT
compatibility: TanStack Query v5 (5.108.x) · React 19.3 · Expo SDK 58
---

# TanStack Query — Fantascimmiapp conventions

> **Versione SDK**: Expo 58 (React Native 0.88, React 19.3). Le API cambiano ogni major release — consulta sempre `https://tanstack.com/query/latest/docs/framework/react/<pagina>.md` o `https://tanstack.com/query/latest/llms.txt` prima di scrivere codice.

## 1. Versioni e fonte di verità

| Pacchetto | Versione (Expo SDK 58) | Verifica |
|---|---|---|
| `@tanstack/react-query` | 5.108.x | `npx expo install @tanstack/react-query` |
| `@react-native-async-storage/async-storage` | 2.2.0 | `npx expo install @react-native-async-storage/async-storage` (incluso in Expo Go) |
| `@tanstack/query-async-storage-persister` | 5.108.x | `npm i @tanstack/query-async-storage-persister@5.108.4` |
| `@tanstack/react-query-persist-client` | 5.108.x | `npm i @tanstack/react-query-persist-client@5.108.4` |
| `@tanstack/eslint-plugin-query` | latest | `npm i -D @tanstack/eslint-plugin-query` |
| `@rozenite/tanstack-query-plugin` | latest | `npm i -D @rozenite/tanstack-query-plugin` (dev-only, richiede dev build) |

**Documentazione ufficiale (v5):**
- Index: `https://tanstack.com/query/latest/llms.txt`
- Guide chiave: `installation.md`, `react-native.md`, `guides/query-keys.md`, `guides/optimistic-updates.md`, `guides/pagination.md`, `guides/prefetching.md`, `guides/persistence.md`, `guides/retries.md`

**Regola**: non fidarti della memoria. Se non sei sicuro, cerca nel codice esistente o apri la pagina `.md` corrispondente.

## 2. Setup nel repo (non modificare a meno di buoni motivi)

### Installazione
```bash
cd mobile
npx expo install @tanstack/react-query @react-native-async-storage/async-storage
npm i @tanstack/query-async-storage-persister@5.108.4 @tanstack/react-query-persist-client@5.108.4
# Dev-only (task separato):
# npm i -D @tanstack/eslint-plugin-query @rozenite/tanstack-query-plugin
```

### Factory QueryClient (`src/lib/query-client.ts`)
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

### Providers (`src/lib/providers.tsx`)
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

## 3. Query Keys — factory centralizzata (`src/lib/query-keys.ts`)

```ts
export const qk = {
  leagues: () => ['leagues'] as const,
  league: (id: string) => ['leagues', id] as const,
  leagueMembers: (leagueId: string) => ['leagues', leagueId, 'members'] as const,
  leagueSettings: (leagueId: string) => ['leagues', leagueId, 'settings'] as const,
  roster: (leagueId: string, week?: number) =>
    ['rosters', leagueId, week ?? 'current'] as const,
  lineup: (leagueId: string, teamId: string, week: number) =>
    ['rosters', leagueId, 'lineup', teamId, week] as const,
  auction: (id: string) => ['auctions', id] as const,
  auctionBids: (auctionId: string) => ['auctions', auctionId, 'bids'] as const,
  auctionCurrentPlayer: (auctionId: string) => ['auctions', auctionId, 'current-player'] as const,
  standings: (leagueId: string) => ['standings', leagueId] as const,
  standingsWeek: (leagueId: string, week: number) => ['standings', leagueId, week] as const,
  fixtures: (leagueId: string, week?: number) =>
    ['fixtures', leagueId, week ?? 'all'] as const,
  match: (id: string) => ['matches', id] as const,
  players: (filters?: { role?: string; team?: string; search?: string }) =>
    ['players', filters ?? {}] as const,
  player: (id: string) => ['players', id] as const,
  me: () => ['me'] as const,
  myLeagues: () => ['me', 'leagues'] as const,
} as const;
```

**Regole keys:**
- Array top-level, valori serializzabili (`JSON.stringify`)
- Variabili che cambiano → dentro la key (es. `week`, `filters`)
- Ordine proprietà oggetti non conta (hash deterministico), **ordine array sì**
- Factory = unica source of truth → importata ovunque, niente stringhe hardcoded

## 4. Query pattern (useQuery)

```tsx
import { useQuery, useQueries, queryOptions } from '@tanstack/react-query';
import { qk } from '@/lib/query-keys';
import { api } from '@/lib/api-client';

function leagueOptions(leagueId: string) {
  return queryOptions({
    queryKey: qk.league(leagueId),
    queryFn: () => api.get<League>(`/leagues/${leagueId}`),
    enabled: !!leagueId,
    select: (data) => data.data,
  });
}

export function useLeague(leagueId: string) {
  return useQuery(leagueOptions(leagueId));
}

export function useRoster(leagueId: string, week: number) {
  return useQuery({
    queryKey: qk.roster(leagueId, week),

## 5. Mutations (useMutation)

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { qk } from '@/lib/query-keys';
import { api } from '@/lib/api-client';

export function usePlaceBid() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationKey: ['bid', 'place'],
    mutationFn: (bid: BidInput) => api.post<Bid>(`/auctions/${bid.auctionId}/bids`, bid),
    onSettled: (_data, _error, variables) => {
      queryClient.invalidateQueries({ queryKey: qk.auction(variables.auctionId) });
      queryClient.invalidateQueries({ queryKey: qk.auctionBids(variables.auctionId) });
      queryClient.invalidateQueries({ queryKey: qk.auctionCurrentPlayer(variables.auctionId) });
    },
  });
}
```

**Regole mutazioni:**
- `mutationKey` sempre (serve per `useMutationState` e debug)
- `onSettled` **sempre** per invalidazione
- Niente floating promises
- Errori 4xx → gestiti nel componente via `isError`/`error`

## 6. Optimistic updates — Aste (rilancio/offerta)

```tsx
export function useOptimisticBid() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationKey: ['bid', 'optimistic'],

## 7. Infinite query + Prefetch

```tsx
export function usePlayersInfinite(filters: PlayerFilters) {
  return useInfiniteQuery({
    queryKey: qk.players(filters),
    queryFn: ({ pageParam = 1 }) => api.get<Paginated<Player>>('/players', { page: pageParam, ...filters }),
    getNextPageParam: (lastPage) => lastPage.nextPage ?? undefined,
    initialPageParam: 1,
    staleTime: 60_000,
  });
}

function LeagueCard({ leagueId }: { leagueId: string }) {
  const queryClient = useQueryClient();
  const onPress = () => {
    queryClient.prefetchQuery({
      queryKey: qk.roster(leagueId),
      queryFn: () => api.get<Roster>(`/leagues/${leagueId}/roster`),
      staleTime: 30_000,
    });
    router.push(`/league/${leagueId}/roster`);
  };
}
```

## 8. Anti-pattern (❌/✅)

| ❌ Non fare | ✅ Invece |
|---|---|
| Query key senza variabili che cambiano (`['rosters', leagueId]` senza `week`) | `['rosters', leagueId, week]` — factory `qk` |
| `useQuery` per client state (toggle UI, form) | `useState`, Zustand |
| `invalidateQueries({ queryKey: ['leagues'] })` troppo largo | Invalida selettivo: `qk.league(id)`, `qk.leagueMembers(id)` |
| `console.log` in `queryFn`/`onMutate` | `logger` dev-only o niente |
| `retry: 3` su mutation | `retry: 0` (default) — mutation non idempotenti |
| `useEffect` + `fetch` manuale + `setState` | `useQuery` / `useMutation` |
| Disattivare `throwOnError` per nascondere errori | Gestisci `isError`/`error` nel componente |
| Persistere mutation / query con dati sensibili (token, auth) | `shouldDehydrateQuery: q => q.state.status === 'success'` + no auth keys |
| Dimenticare `enabled` quando manca auth/parametro | `enabled: !!user && !!leagueId` |

## 9. Reference files (progressive disclosure)

- `references/setup-and-config.md` — installazione, `createQueryClient`, `Providers`, `focusManager`/`onlineManager`, persistenza AsyncStorage, devtools opzionali, ESLint plugin, nota React Compiler
- `references/persistence-and-devtools.md` — `PersistQueryClientProvider`, `createAsyncStoragePersister`, hydration gate, `maxAge`, `dehydrateOptions`, upgrade path `expo-sqlite/kv-store`, Rozenite dev-only
- `references/query-keys-and-patterns.md` — factory `qk` completa, `queryOptions`, `select`, `placeholderData`, `enabled`, stati pending/error/empty, retry/backoff, skeleton patterns
- `references/mutations-and-optimistic.md` — mutazioni, invalidazione selettiva, esempio asta completo (bid + rilancio + rollback + concorrenza), `useMutationState`, `mutationKey`, errori 4xx/5xx
- `references/pagination-and-prefetch.md` — `useInfiniteQuery`, `getNextPageParam`, `FlatList` + `onEndReached`, prefetch al tap, polling asta live (`refetchInterval`), offline/online

## 10. Checklist prima di chiudere un task TanStack Query

- [ ] `cd mobile && npx expo lint` verde
- [ ] `cd mobile && npx tsc --noEmit` verde
- [ ] Nuovo codice usa `qk` factory (niente chiavi hardcoded)
- [ ] Query hanno `enabled` dove serve, `placeholderData` per transizioni, `select` se estrae subset
- [ ] Mutazioni hanno `mutationKey` + `onSettled` con invalidazione selettiva
- [ ] Optimistic updates: `onMutate` → `cancelQueries` + snapshot + `setQueryData`, `onError` rollback, `onSettled` invalidate
- [ ] Persistenza: solo query `status === 'success'`, `maxAge` sensato, niente auth/sensibili
- [ ] Niente `console.log`, codice commentato, TODO nel diff
- [ ] `PROJECT_LOG.md` aggiornato (file toccati, decisioni, rischi)
- [ ] Se installato `@tanstack/eslint-plugin-query`: `npx expo lint` passa senza warning query
- [ ] Se installato Rozenite: dev build testato, `useTanStackQueryDevTools` in `Providers`
    mutationFn: (bid: BidInput) => api.post<Bid>(`/auctions/${bid.auctionId}/bids`, bid),
    onMutate: async (newBid) => {
      const auctionKey = qk.auction(newBid.auctionId);
      const currentPlayerKey = qk.auctionCurrentPlayer(newBid.auctionId);

      await queryClient.cancelQueries({ queryKey: auctionKey });
      await queryClient.cancelQueries({ queryKey: currentPlayerKey });

      const previousAuction = queryClient.getQueryData(auctionKey);
      const previousPlayer = queryClient.getQueryData(currentPlayerKey);

      queryClient.setQueryData(currentPlayerKey, (old: AuctionPlayer | undefined) => {
        if (!old) return old;
        return { ...old, currentBid: newBid.amount, currentBidderId: newBid.userId };
      });
      queryClient.setQueryData(auctionKey, (old: Auction | undefined) => {
        if (!old) return old;
        return { ...old, lastBidAmount: newBid.amount, lastBidderId: newBid.userId };
      });

      return { previousAuction, previousPlayer };
    },
    onError: (_err, _newBid, context) => {
      if (context?.previousAuction) {
        queryClient.setQueryData(qk.auction(_newBid.auctionId), context.previousAuction);
      }
      if (context?.previousPlayer) {
        queryClient.setQueryData(qk.auctionCurrentPlayer(_newBid.auctionId), context.previousPlayer);
      }
    },
    onSettled: (_data, _error, variables) => {
      queryClient.invalidateQueries({ queryKey: qk.auction(variables.auctionId) });
      queryClient.invalidateQueries({ queryKey: qk.auctionCurrentPlayer(variables.auctionId) });
      queryClient.invalidateQueries({ queryKey: qk.auctionBids(variables.auctionId) });
    },
  });
}
```

**Concorrenza**: l'ultimo `onMutate` vince localmente; `onSettled` + `invalidateQueries` risincronizza col server.
    queryFn: () => api.get<Roster>(`/leagues/${leagueId}/roster?week=${week}`),
    placeholderData: (previousData) => previousData,
    enabled: !!leagueId && week > 0,
  });
}

function LeagueScreen({ leagueId }: { leagueId: string }) {
  const { data, isPending, isError, error, isEmpty } = useLeague(leagueId);
  if (isPending) return <Skeleton />;
  if (isError) return <ErrorMessage error={error} onRetry={() => queryClient.invalidateQueries({ queryKey: qk.league(leagueId) })} />;
  if (isEmpty) return <EmptyState />;
  return <LeagueView league={data} />;
}
```

**Opzioni chiave:**
| Opzione | Quando usare |
|---|---|
| `enabled` | Dipende da auth, parametri opzionali, guardie |
| `placeholderData` | Transizioni settimana/tab senza flicker |
| `select` | Estrai solo ciò che serve → evita re-render inutili |
| `staleTime` / `gcTime` | Override locale se diverso dai default (es. asta live: `staleTime: 0`, `refetchInterval: 2000`) |
| `throwOnError` | Solo errori 5xx → error boundary; 4xx gestiti in componente |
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

### Root layout aggiornato (`src/app/_layout.tsx`)
```tsx
import { Providers } from '@/lib/providers';

export default function RootLayout() {
  return (
    <Providers>
      {/* existing ThemeProvider, AnimatedSplashOverlay, AppTabs */}
    </Providers>
  );
}
```