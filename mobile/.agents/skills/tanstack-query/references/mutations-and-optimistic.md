# Mutations & Optimistic Updates — TanStack Query v5

## 1. Mutazione base (useMutation)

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
- `mutationKey` **sempre** (serve per `useMutationState`, debug, deduplicazione)
- `onSettled` **sempre** per invalidazione — niente `onSuccess`/`onError` separati se fanno la stessa cosa
- Niente floating promises: ritorna la promise da `onSettled` se serve attendere
- Errori 4xx (400, 401, 409, 422) → gestiti nel componente via `isError`/`error`, non in `onError`

## 2. Componente che usa la mutazione

```tsx
function BidForm({ auctionId, playerId }: { auctionId: string; playerId: string }) {
  const [amount, setAmount] = useState('');
  const { mutate, isPending, isError, error, reset } = usePlaceBid();

  const onSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    mutate({ auctionId, playerId, amount: Number(amount) });
    setAmount('');
  };

  return (
    <View className="p-4 gap-3">
      <TextInput
        value={amount}
        onChangeText={setAmount}
        placeholder="Importo rilancio"
        keyboardType="numeric"
        disabled={isPending}
        className="border border-amber-500 rounded-lg p-3 text-white"
      />
      <Pressable onPress={onSubmit} disabled={isPending || !amount} className="bg-amber-500 px-4 py-2 rounded-lg">
        <Text className="text-black font-medium text-center">{isPending ? 'Invio...' : 'Rilancia'}</Text>
      </Pressable>
      {isError && (
        <View className="bg-red-900/30 border border-red-500 p-3 rounded-lg">
          <Text className="text-red-400">Errore: {error instanceof ApiError ? error.message : 'Riprova'}</Text>
          <Pressable onPress={reset} className="mt-2 text-amber-500">Chiudi</Pressable>
        </View>
      )}
    </View>
  );
}
```

## 3. useMutationState (stato mutazioni cross-component)

```tsx
import { useMutationState } from '@tanstack/react-query';

function AuctionHeader({ auctionId }: { auctionId: string }) {
  const pendingBids = useMutationState({
    filters: { mutationKey: ['bid', 'place'], status: 'pending' },
    select: (mutation) => mutation.state.variables as BidInput,
  });

  const myPendingBid = pendingBids.find(b => b.auctionId === auctionId);

  return myPendingBid ? (
    <View className="bg-amber-500/20 border border-amber-500 p-2 rounded">
      <Text className="text-amber-500 text-sm">Tuo rilancio in corso: €{myPendingBid.amount}</Text>
    </View>
  ) : null;
}
```

- `filters.mutationKey` deve matchare esattamente la `mutationKey` definita
- `status: 'pending' | 'success' | 'error' | 'idle'`
- `select` trasforma lo stato per UI

## 4. Optimistic update — Asta (rilancio/offerta)

### Pattern completo

```tsx
export function useOptimisticBid() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationKey: ['bid', 'optimistic'],
    mutationFn: (bid: BidInput) => api.post<Bid>(`/auctions/${bid.auctionId}/bids`, bid),
    onMutate: async (newBid) => {
      const auctionKey = qk.auction(newBid.auctionId);
      const currentPlayerKey = qk.auctionCurrentPlayer(newBid.auctionId);

      // 1. Cancella fetch in corso che sovrascriverebbero l'update
      await queryClient.cancelQueries({ queryKey: auctionKey });
      await queryClient.cancelQueries({ queryKey: currentPlayerKey });

      // 2. Snapshot per rollback
      const previousAuction = queryClient.getQueryData(auctionKey);
      const previousPlayer = queryClient.getQueryData(currentPlayerKey);

      // 3. Update ottimistico: aggiorna offerta corrente + bidder
      queryClient.setQueryData(currentPlayerKey, (old: AuctionPlayer | undefined) => {
        if (!old) return old;
        return { ...old, currentBid: newBid.amount, currentBidderId: newBid.userId };
      });
      queryClient.setQueryData(auctionKey, (old: Auction | undefined) => {
        if (!old) return old;
        return { ...old, lastBidAmount: newBid.amount, lastBidderId: newBid.userId };
      });

      // 4. Ritorna context per rollback
      return { previousAuction, previousPlayer };
    },
    onError: (_err, _newBid, context) => {
      // Rollback istantaneo
      if (context?.previousAuction) {
        queryClient.setQueryData(qk.auction(_newBid.auctionId), context.previousAuction);
      }
      if (context?.previousPlayer) {
        queryClient.setQueryData(qk.auctionCurrentPlayer(_newBid.auctionId), context.previousPlayer);
      }
    },
    onSettled: (_data, _error, variables) => {
      // Sempre refetch per verità server
      queryClient.invalidateQueries({ queryKey: qk.auction(variables.auctionId) });
      queryClient.invalidateQueries({ queryKey: qk.auctionCurrentPlayer(variables.auctionId) });
      queryClient.invalidateQueries({ queryKey: qk.auctionBids(variables.auctionId) });
    },
  });
}
```

### Flusso step-by-step

| Step | Azione | API |
|---|---|---|
| 1. `mutate(bid)` | Chiamata mutazione | — |
| 2. `onMutate` | `cancelQueries` → snapshot → `setQueryData` | `queryClient.cancelQueries`, `getQueryData`, `setQueryData` |
| 3a. Successo | `onSettled` → `invalidateQueries` | `queryClient.invalidateQueries` |
| 3b. Errore | `onError` → `setQueryData` (rollback) + `onSettled` → `invalidateQueries` | `setQueryData`, `invalidateQueries` |

### Concorrenza (più utenti rilanciano)

- L'ultimo `onMutate` vince localmente (ultimo `setQueryData`)
- `onSettled` + `invalidateQueries` risincronizza **tutti** col server
- `useMutationState` mostra tutti i bid pending (anche altrui se condivisi via WebSocket)

## 5. Optimistic update — Lista (aggiunta/rimozione)

```tsx
export function useAddPlayerToRoster() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationKey: ['roster', 'add'],
    mutationFn: (input: { leagueId: string; playerId: string }) =>
      api.post(`/leagues/${input.leagueId}/roster`, { playerId: input.playerId }),
    onMutate: async (input) => {
      const rosterKey = qk.roster(input.leagueId);

      await queryClient.cancelQueries({ queryKey: rosterKey });
      const previousRoster = queryClient.getQueryData(rosterKey);

      queryClient.setQueryData(rosterKey, (old: Roster | undefined) => {
        if (!old) return old;
        return { ...old, players: [...old.players, { id: input.playerId, ... }] };
      });

      return { previousRoster };
    },
    onError: (_err, _input, context) => {
      if (context?.previousRoster) {
        queryClient.setQueryData(qk.roster(_input.leagueId), context.previousRoster);
      }
    },
    onSettled: (_data, _error, variables) => {
      queryClient.invalidateQueries({ queryKey: qk.roster(variables.leagueId) });
    },
  });
}
```

## 6. Gestione errori 4xx vs 5xx

| Errore | Codice | Gestione |
|---|---|---|
| Validation | 400 | `isError` + `error.details` → form field errors |
| Unauthorized | 401 | `isError` → logout/redirect login (interceptor API) |
| Conflict (bid troppo basso) | 409 | `isError` + `error.message` → toast "Rilancio minimo €X" |
| Not found | 404 | `isError` → "Asta non trovata" |
| Server error | 5xx | `throwOnError` → ErrorBoundary globale |

```tsx
// In api-client.ts intercettore
if (res.status === 401) {
  authStore.getState().logout();
  router.replace('/(auth)/login');
}
```

## 7. Checklist mutazioni

- [ ] `mutationKey` definita (array, es. `['bid', 'place']`)
- [ ] `onSettled` con invalidazione **selettiva** (non `['auctions']` largo)
- [ ] Nessun floating promise in `onSettled`/`onError`
- [ ] Errori 4xx gestiti in componente (`isError`, `error`)
- [ ] Optimistic: `onMutate` → `cancelQueries` + snapshot + `setQueryData`
- [ ] Optimistic: `onError` → rollback con context
- [ ] Optimistic: `onSettled` → `invalidateQueries` sempre
- [ ] `useMutationState` per UI cross-component se serve