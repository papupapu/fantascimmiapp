# Query Keys & Patterns — TanStack Query v5

## 1. Factory completa (`src/lib/query-keys.ts`)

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

## 2. Regole keys (recap)

| Regola | Esempio corretto | Esempio sbagliato |
|---|---|---|
| Array top-level | `['leagues', id]` | `'leagues-' + id` |
| Variabili che cambiano → nella key | `['rosters', leagueId, week]` | `['rosters', leagueId]` + closure |
| Ordine oggetti non conta (hash) | `{ status, page }` ≡ `{ page, status }` | — |
| Ordine array **conta** | `['a', 'b']` ≠ `['b', 'a']` | — |
| Factory = source of truth | `qk.league(id)` ovunque | `['leagues', id]` hardcoded |

## 3. queryOptions pattern (riutilizzabile + prefetch)

```ts
import { queryOptions } from '@tanstack/react-query';
import { qk } from '@/lib/query-keys';
import { api } from '@/lib/api-client';

export const leagueQueryOptions = (leagueId: string) =>
  queryOptions({
    queryKey: qk.league(leagueId),
    queryFn: () => api.get<League>(`/leagues/${leagueId}`),
    enabled: !!leagueId,
    select: (data) => data.data,
    staleTime: 30_000,
  });

export const rosterQueryOptions = (leagueId: string, week: number) =>
  queryOptions({
    queryKey: qk.roster(leagueId, week),
    queryFn: () => api.get<Roster>(`/leagues/${leagueId}/roster?week=${week}`),
    placeholderData: (previousData) => previousData,
    enabled: !!leagueId && week > 0,
    staleTime: 60_000,
  });
```

**Uso:**
```tsx
export function useLeague(leagueId: string) {
  return useQuery(leagueQueryOptions(leagueId));
}

queryClient.prefetchQuery(leagueQueryOptions(leagueId));

const [leagueQuery, rosterQuery] = useQueries({
  queries: [leagueQueryOptions(leagueId), rosterQueryOptions(leagueId, week)],
});
```

## 4. Select (estrazione subset, memoizzazione automatica)

```tsx
const playerNamesOptions = (search: string) =>
  queryOptions({
    queryKey: qk.players({ search }),
    queryFn: () => api.get<Player[]>('/players', { search }),
    select: (data) => data.data.map(p => ({ id: p.id, name: p.name, role: p.role })),
    enabled: search.length >= 2,
    staleTime: 60_000,
  });
```

- `select` esegue **dopo** fetch, prima di tornare al componente
- React Query memoizza risultato → stesso input = stessa referenza
- Evita re-render se component usa solo subset

## 5. PlaceholderData (transizioni fluide)

```tsx
useQuery({
  queryKey: qk.roster(leagueId, week),
  queryFn: () => api.get<Roster>(`/leagues/${leagueId}/roster?week=${week}`),
  placeholderData: (previousData) => previousData,
  enabled: !!leagueId && week > 0,
});
```

- `placeholderData` (v5) sostituisce `keepPreviousData` (v4 deprecato)
- Funzione `(previousData) => previousData` = "mantieni dati vecchi"
- Posso trasformare: `placeholderData: (old) => old?.map(p => ({...p, stale: true }))`

## 6. Enabled (guardie auth/parametri)

```tsx
useQuery({
  queryKey: qk.leagueMembers(leagueId),
  queryFn: () => api.get<Member[]>(`/leagues/${leagueId}/members`),
  enabled: !!user && !!leagueId,
});

useQuery({
  queryKey: qk.players({ role: 'PORTIERE' }),
  queryFn: () => api.get<Player[]>('/players', { role: 'PORTIERE' }),
  enabled: !!role,
});
```

- `enabled: false` → query **non parte**, `isPending: false`, `data: undefined`
- Evita fetch prematuri (auth non pronto, parametri mancanti)

## 7. Stati UI (isPending, isError, isEmpty, isLoading)

```tsx
function LeagueScreen({ leagueId }: { leagueId: string }) {
  const { data, isPending, isError, error, isEmpty, refetch } = useLeague(leagueId);

  if (isPending) return <SkeletonLeague />;
  if (isError) return <ErrorView error={error} onRetry={refetch} />;
  if (isEmpty) return <EmptyLeague />;
  return <LeagueView league={data} />;
}
```

| Stato | Quando | UI suggerita |
|---|---|---|
| `isPending` | Fetch in corso, **nessun** dato cached | Skeleton / Spinner |
| `isLoading` | Fetch in corso, **nessun** dato (alias `isPending && !data`) | Spinner full-screen |
| `isError` | Errore (4xx/5xx/network) | ErrorView + retry button |
| `isEmpty` | Risolto, `data === undefined` o `[]` | EmptyState illustrato |
| `isSuccess` | Risolto con dati | Contenuto |

## 8. Retry / Backoff (configurazione)

```tsx
useQuery({
  queryKey: qk.auction(id),
  queryFn: () => api.get<Auction>(`/auctions/${id}`),
  retry: 3,
  retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 10_000),
  refetchInterval: 2_000,
  refetchIntervalInBackground: false,
});
```

## 9. Skeleton patterns (con NativeWind)

```tsx
// components/SkeletonLeague.tsx
export function SkeletonLeague() {
  return (
    <View className="p-4 space-y-3">
      <View className="h-6 w-3/4 bg-gray-700 rounded animate-pulse" />
      <View className="h-4 w-1/2 bg-gray-700 rounded animate-pulse" />
      <View className="h-4 w-1/3 bg-gray-700 rounded animate-pulse" />
      {[...Array(5)].map((_, i) => (
        <View key={i} className="flex-row items-center gap-3 p-3 bg-gray-800/50 rounded-lg animate-pulse">
          <View className="h-10 w-10 bg-gray-700 rounded-full" />
          <View className="flex-1 space-y-2">
            <View className="h-4 w-1/2 bg-gray-700 rounded" />
            <View className="h-3 w-1/4 bg-gray-700 rounded" />
          </View>
        </View>
      ))}
    </View>
  );
}
```

## 10. Error boundary integration (throwOnError)

```tsx
// QueryClient default: throwOnError: error => error instanceof ApiError && error.status >= 500
// Solo 5xx rompono il boundary; 4xx gestiti in componente

import { ErrorBoundary } from 'react-error-boundary';

export default function App() {
  return (
    <ErrorBoundary fallback={<GlobalErrorFallback />}>
      <Providers>
        <RootLayout />
      </Providers>
    </ErrorBoundary>
  );
}
```