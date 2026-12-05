# Fantascimmiapp Store Map — Proposta dominio

> **Stato**: proposta da ratificare. Non implementare finché non confermato.

## Mappa store

| Store | File | Contenuto | Persistenza | Note |
|---|---|---|---|---|
| `useSessionStore` | `use-session-store.ts` | `user: User \| null`, `status: 'unauthenticated' \| 'authenticated' \| 'loading'`, `login(user)`, `logout()` | **No** (token in `expo-secure-store`) | Reset globali al logout |
| `useLeagueStore` | `use-league-store.ts` | `activeLeagueId: string \| null`, `knownLeagues: string[]`, `setActiveLeague(id)`, `addKnownLeague(id)` | Sì (`partialize`: activeLeagueId, knownLeagues) | `skipHydration: true` |
| `useUiStore` | `use-ui-store.ts` | `themeMode: 'light' \| 'dark' \| 'system'`, `isDrawerOpen: boolean`, `toasts: Toast[]`, `setThemeMode`, `toggleDrawer`, `pushToast`, `dismissToast` | Sì (solo `themeMode`) | Toast ephemeral, non persistiti |
| `useAuctionDraftStore` | `use-auction-draft-store.ts` | `currentBid: number`, `selectedPlayerId: string \| null`, `bidError: string \| null`, `setBid`, `setPlayer`, `setError`, `clear` | **No** (ephemeral per asta) | Scartato a fine asta |
| `useLineupDraftStore` | `use-lineup-draft-store.ts` + Context | `players: string[]`, `captainId: string \| null`, `viceCaptainId: string \| null`, `setPlayers`, `setCaptain`, `setViceCaptain`, `clear` | Sì (per `leagueId+week`, `skipHydration: true`) | **Scoped**: `createStore` + Context per lega |

## Dettagli per store

### `useSessionStore`
- **Non persistere** token/auth in AsyncStorage.
- `expo-secure-store` per token (task separato: `npx expo install expo-secure-store`).
- Al `logout()`: chiama `resetAllStores()` + `clearStorage()` su store persistiti.

### `useLeagueStore`
- `activeLeagueId`: lega attualmente selezionata dall'utente.
- `knownLeagues`: cache leggera di leghe visitate (per prefetch/UX).
- Persiste solo questi due campi.

### `useUiStore`
- `themeMode`: sincronizzato con `nativewind` `useColorScheme().setColorScheme()`.
- `toasts`: array ephemeral, non persistito.
- Persiste solo `themeMode`.

### `useAuctionDraftStore`
- Stato UI per asta live: importo bid corrente, giocatore selezionato, errori validazione.
- **Non persistito** — vita legata alla sessione asta.
- Se utente chiude app durante asta → perde draft (accettabile, asta live richiede presenza).

### `useLineupDraftStore` (scoped)
- Formazione bozza per `leagueId+week`.
- Isolato per lega: `createStore` factory + `React.createContext` + `LineupDraftProvider(leagueId, week)`.
- Persiste `players`, `captainId`, `viceCaptainId` con chiave `fantascimmiapp:lineup-draft:${leagueId}:${week}`.
- `version` + `migrate` per evoluzione schema formazione.
- `skipHydration: true` + gate in `Providers`.

## Dipendenze cross-store

| Da | A | Trigger |
|---|---|---|
| `useSessionStore.logout()` | Tutti persistiti | `resetAllStores()` + `clearStorage()` |
| `useLeagueStore.setActiveLeague()` | `useLineupDraftStore` | Nuovo provider per lega/week (mount) |
| `useAuctionDraftStore` | TanStack Query | `onSettled` → `queryClient.invalidateQueries(qk.auction(...))` |

## Prossimi passi

1. Ratificare mappa (conferma/aggiustamenti).
2. Implementare `expo-secure-store` per token (task separato).
3. Creare store in `src/stores/` seguendo pattern `references/store-patterns.md`.
4. Integrare hydration gate in `src/lib/providers.tsx` (coerente con skill tanstack-query).