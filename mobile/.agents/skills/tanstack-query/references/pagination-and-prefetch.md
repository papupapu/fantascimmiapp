# Pagination & Prefetch — TanStack Query v5

## 1. Infinite Query (paginazione giocatori, rose, calendario)

### Hook base

```tsx
import { useInfiniteQuery } from '@tanstack/react-query';
import { qk } from '@/lib/query-keys';
import { api } from '@/lib/api-client';

interface Paginated<T> {
  data: T[];
  nextPage: number | null;
  total: number;
}

export function usePlayersInfinite(filters: PlayerFilters = {}) {
  return useInfiniteQuery({
    queryKey: qk.players(filters),
    queryFn: ({ pageParam = 1 }) =>
      api.get<Paginated<Player>>('/players', { page: pageParam, ...filters }),
    getNextPageParam: (lastPage) => lastPage.nextPage ?? undefined,
    initialPageParam: 1,
    staleTime: 60_000,
  });
}
```

### FlatList con infinite scroll

```tsx
import { FlatList, View, Text } from 'react-native';

function PlayersList({ filters }: { filters: PlayerFilters }) {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isPending,
    isError,
  } = usePlayersInfinite(filters);

  const players = data?.pages.flatMap((page) => page.data) ?? [];

  const renderItem = ({ item }: { item: Player }) => (
    <View className="flex-row items-center gap-3 p-3 bg-gray-800/50 rounded-lg">
      <Text className="font-medium text-white">{item.name}</Text>
      <Text className="text-amber-500 text-sm">{item.role}</Text>
      <Text className="text-gray-400 text-sm ml-auto">{item.team}</Text>
    </View>
  );

  return (
    <FlatList
      data={players}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      contentContainerStyle={{ paddingBottom: 100 }}
      onEndReached={() => {
        if (hasNextPage && !isFetchingNextPage) fetchNextPage();
      }}
      onEndReachedThreshold={0.5}
      ListFooterComponent={
        isFetchingNextPage ? (
          <View className="py-4 align-center">
            <Text className="text-amber-500">Caricamento...</Text>
          </View>
        ) : hasNextPage ? null : (
          <View className="py-4 align-center">
            <Text className="text-gray-500">Fine lista</Text>
          </View>
        )
      }
      refreshing={isPending}
      onRefresh={() => queryClient.invalidateQueries({ queryKey: qk.players(filters) })}
    />
  );
}
```

**Punti chiave:**
- `data.pages` = array di pagine → `flatMap` per lista piatta
- `onEndReachedThreshold: 0.5` = trigger a metà scroll
- `ListFooterComponent` per loading/empty state
- `refreshing` + `onRefresh` per pull-to-refresh

## 2. Prefetch (anticipa fetch al tap)

### Prefetch al tap su card lega

```tsx
import { useQueryClient } from '@tanstack/react-query';
import { qk } from '@/lib/query-keys';
import { api } from '@/lib/api-client';
import { router } from 'expo-router';

function LeagueCard({ leagueId, name }: { leagueId: string; name: string }) {
  const queryClient = useQueryClient();

  const onPress = () => {
    queryClient.prefetchQuery({
      queryKey: qk.roster(leagueId),
      queryFn: () => api.get<Roster>(`/leagues/${leagueId}/roster`),
      staleTime: 30_000,
    });
    queryClient.prefetchQuery({
      queryKey: qk.standings(leagueId),
      queryFn: () => api.get<Standings>(`/leagues/${leagueId}/standings`),
      staleTime: 30_000,
    });
    router.push(`/league/${leagueId}/roster`);
  };

  return (
    <Pressable onPress={onPress} className="p-4 bg-gray-800/50 rounded-lg border border-gray-700">
      <Text className="text-white font-medium">{name}</Text>
    </Pressable>
  );
}
```

## 3. Polling per asta live

### Configurazione query asta live

```tsx
export function useAuctionLive(auctionId: string) {
  return useQuery({
    queryKey: qk.auction(auctionId),
    queryFn: () => api.get<Auction>(`/auctions/${auctionId}`),
    enabled: !!auctionId,
    staleTime: 0,
    refetchInterval: 2_000,
    refetchIntervalInBackground: false,
    refetchOnWindowFocus: false,
    refetchOnReconnect: true,
  });
}
```

### Current player con polling dedicato

```tsx
export function useAuctionCurrentPlayer(auctionId: string) {
  return useQuery({
    queryKey: qk.auctionCurrentPlayer(auctionId),
    queryFn: () => api.get<AuctionPlayer>(`/auctions/${auctionId}/current-player`),
    enabled: !!auctionId,
    staleTime: 0,
    refetchInterval: 1_000,
    refetchIntervalInBackground: false,
  });
}
```

**Nota su performance:** polling aggressivo (1-2s) va bene per asta live (pochi utenti, dati piccoli). Per altre feature usa `staleTime` + `focusManager`/`onlineManager`.

## 4. Offline / Online handling

### Stato rete in UI

```tsx
import { onlineManager } from '@tanstack/react-query';
import { useEffect, useState } from 'react';

export function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(onlineManager.isOnline());

  useEffect(() => {
    const unsubscribe = onlineManager.subscribe(setIsOnline);
    return unsubscribe;
  }, []);

  return isOnline;
}

function OfflineBanner() {
  const isOnline = useOnlineStatus();
  if (isOnline) return null;

  return (
    <View className="bg-amber-900/30 border-b border-amber-500 px-4 py-2 flex-row items-center gap-2">
      <Text className="text-amber-400 text-sm">Offline — i dati potrebbero non essere aggiornati</Text>
    </View>
  );
}
```

### Comportamento automatico (già configurato in `providers.tsx`)

| Evento | Azione automatica |
|---|---|
| App va in background | `focusManager.setFocused(false)` → niente refetch |
| App torna in foreground | `focusManager.setFocused(true)` → refetch query stale |
| Rete persa | `onlineManager.setOnline(false)` → queue mutation, pausa refetch |
| Rete tornata | `onlineManager.setOnline(true)` → flush queue, refetch stale |

## 5. keepPreviousData su cambio settimana (roster/classifica)

```tsx
export function useRosterWeek(leagueId: string, week: number) {
  return useQuery({
    queryKey: qk.roster(leagueId, week),
    queryFn: () => api.get<Roster>(`/leagues/${leagueId}/roster?week=${week}`),
    placeholderData: (previousData) => previousData,
    enabled: !!leagueId && week > 0,
    staleTime: 60_000,
  });
}

export function useStandingsWeek(leagueId: string, week: number) {
  return useQuery({
    queryKey: qk.standingsWeek(leagueId, week),
    queryFn: () => api.get<Standings>(`/leagues/${leagueId}/standings?week=${week}`),
    placeholderData: (previousData) => previousData,
    enabled: !!leagueId && week > 0,
  });
}
```

**UX:** utente cambia settimana → vede subito dati settimana precedente → si aggiorna quando pronti.

## 6. Cache priming (preload iniziale)

```tsx
export async function primeInitialCache(queryClient: QueryClient, userId: string) {
  await Promise.all([
    queryClient.prefetchQuery({
      queryKey: qk.me(),
      queryFn: () => api.get<User>('/me'),
      staleTime: 5 * 60_000,
    }),
    queryClient.prefetchQuery({
      queryKey: qk.myLeagues(),
      queryFn: () => api.get<League[]>('/me/leagues'),
      staleTime: 2 * 60_000,
    }),
  ]);
}
```

## 7. Checklist pagination/prefetch

- [ ] `useInfiniteQuery` con `getNextPageParam` corretto (`lastPage.nextPage ?? undefined`)
- [ ] `FlatList` con `onEndReached` + `hasNextPage` + `isFetchingNextPage` guard
- [ ] `prefetchQuery` al tap su navigazione (card, link, tab)
- [ ] Polling asta live: `staleTime: 0`, `refetchInterval: 1000-2000`, `refetchIntervalInBackground: false`
- [ ] `placeholderData` per transizioni settimana/tab
- [ ] `OfflineBanner` con `onlineManager.subscribe`
- [ ] `primeInitialCache` dopo login per UX istantanea