# Store Patterns — Slices, Selettori, Reset, Scoped Stores

## 1. Slices pattern (tipizzato con mutator)

Quando lo store cresce, splitta in funzioni `StateCreator` per dominio. Ogni slice dichiara i mutator dei middleware esterni.

```ts
// src/stores/slices/league-slice.ts
import { StateCreator } from 'zustand'
import { devtools, persist, immer, subscribeWithSelector } from 'zustand/middleware'

type Mutators = [
  ['zustand/devtools', never],
  ['zustand/persist', { activeLeagueId: string | null }],
  ['zustand/immer', never],
  ['zustand/subscribeWithSelector', never]
]

export interface LeagueSlice {
  activeLeagueId: string | null
  knownLeagues: string[]
  setActiveLeague: (id: string) => void
  addKnownLeague: (id: string) => void
}

export const createLeagueSlice: StateCreator<
  LeagueSlice,
  Mutators,
  [],
  LeagueSlice
> = immer(
  subscribeWithSelector((set, get) => ({
    activeLeagueId: null,
    knownLeagues: [],
    setActiveLeague: (id) => set({ activeLeagueId: id }),
    addKnownLeague: (id) => set((state) => {
      if (!state.knownLeagues.includes(id)) state.knownLeagues.push(id)
    }),
  }))
)
```

```ts
// src/stores/slices/ui-slice.ts
export interface UiSlice {
  themeMode: 'light' | 'dark' | 'system'
  isDrawerOpen: boolean
  setThemeMode: (mode: UiSlice['themeMode']) => void
  toggleDrawer: () => void
}

export const createUiSlice: StateCreator<UiSlice, Mutators, [], UiSlice> = (set, get) => ({
  themeMode: 'system',
  isDrawerOpen: false,
  setThemeMode: (mode) => set({ themeMode: mode }),
  toggleDrawer: () => set({ isDrawerOpen: !get().isDrawerOpen }),
})
```

```ts
// src/stores/use-app-store.ts — store combinato
import { create } from 'zustand'
import { devtools, persist, immer, subscribeWithSelector } from 'zustand/middleware'
import { createLeagueSlice, type LeagueSlice } from './slices/league-slice'
import { createUiSlice, type UiSlice } from './slices/ui-slice'

type AppState = LeagueSlice & UiSlice

export const useAppStore = create<AppState>()(
  devtools(
    persist(
      immer(
        subscribeWithSelector((...a) => ({
          ...createLeagueSlice(...a),
          ...createUiSlice(...a),
        }))
      ),
      {
        name: 'fantascimmiapp:app',
        storage: createJSONStorage(() => AsyncStorage),
        partialize: (s) => ({
          activeLeagueId: s.activeLeagueId,
          knownLeagues: s.knownLeagues,
          themeMode: s.themeMode,
        }),
        version: 1,
        skipHydration: true,
      }
    ),
    { name: 'AppStore' }
  )
)
```

**Regole mutator:**
- Ordine: esterno → interno (devtools → persist → immer → subscribeWithSelector).
- `StateCreator<Whole, Mutators, [], Slice>`: `Whole` = union di tutte le slice; `Mutators` = array dei mutator esterni.
- `immer` e `subscribeWithSelector` vanno **dentro** `persist` (persist deve vedere lo stato "finale" dopo Immer).

## 2. `combine` — quando usare

```ts
import { create } from 'zustand'
import { combine } from 'zustand/middleware'

export const useSimpleStore = create(
  combine({ flag: false, count: 0 }, (set) => ({
    toggleFlag: () => set(s => ({ flag: !s.flag })),
    inc: () => set(s => ({ count: s.count + 1 })),
  }))
)
```

- ✅ Inferenza automatica tipi.
- ❌ `get()` non vede le azioni; workaround con funzioni locali.
- ❌ Niente mutator personalizzati (serve `create<T>()(...)`).

Usa per store semplici (< 3-4 campi, niente persist/devtools complessi).

## 3. Selettori stabili — `useShallow` vs selettori separati

**Problema v5**: `Object.is` su nuovo riferimento → loop infinito (`Maximum update depth exceeded`).

```tsx
// ❌ Loop infinito: nuovo oggetto ogni render
const { themeMode, setThemeMode } = useUiStore(s => ({ themeMode: s.themeMode, setThemeMode: s.setThemeMode }))

// ✅ Opzione A: useShallow (da 'zustand/react/shallow')
import { useShallow } from 'zustand/react/shallow'
const { themeMode, setThemeMode } = useUiStore(useShallow(s => ({ themeMode: s.themeMode, setThemeMode: s.setThemeMode })))

// ✅ Opzione B: selettori separati (consigliato per primitive/funzioni)
const themeMode = useUiStore(s => s.themeMode)
const setThemeMode = useUiStore(s => s.setThemeMode)

// ✅ Opzione C: useStoreWithEqualityFn da 'zustand/traditional' (v4 behavior, richiede use-sync-external-store)
```

**Quando `useShallow`**: selettore che ritorna oggetto/array con proprietà **solo primitive/funzioni**.
**Quando selettori separati**: sempre preferibile per performance e chiarezza.

## 4. Reset stato

### Singolo store

## 5. Map / Set / Date in Zustand

- **Map/Set**: crea **nuova istanza** ad ogni update per triggerare re-render.
  ```ts
  set({ myMap: new Map(state.myMap).set(key, value) })
  set({ mySet: new Set(state.mySet).add(value) })
  ```
- **Date**: salva come `number` (timestamp) o stringa ISO. Per persistenza, `createJSONStorage` non revive Date → usa `migrate` o salva timestamp.

## 6. Store scoped per lega — `createStore` + Context

Per isolare draft formazioni per `leagueId` (non globali), usa vanilla store + React Context.

```ts
// src/stores/lineup-draft-store.ts
import { createStore } from 'zustand/vanilla'
import { persist, createJSONStorage } from 'zustand/middleware'
import AsyncStorage from '@react-native-async-storage/async-storage'

export interface LineupDraftState {
  players: string[]
  captainId: string | null
  viceCaptainId: string | null
  setPlayers: (ids: string[]) => void
  setCaptain: (id: string) => void
  setViceCaptain: (id: string) => void
  clear: () => void
}

export const createLineupDraftStore = (leagueId: string, week: number) =>
  createStore<LineupDraftState>()(
    persist(
      (set) => ({
        players: [],
        captainId: null,
        viceCaptainId: null,
        setPlayers: (players) => set({ players }),
        setCaptain: (captainId) => set({ captainId }),
        setViceCaptain: (viceCaptainId) => set({ viceCaptainId }),
        clear: () => set({ players: [], captainId: null, viceCaptainId: null }),
      }),
      {
        name: `fantascimmiapp:lineup-draft:${leagueId}:${week}`,
        storage: createJSONStorage(() => AsyncStorage),
        partialize: (s) => ({ players: s.players, captainId: s.captainId, viceCaptainId: s.viceCaptainId }),
        version: 1,
        skipHydration: true,
      }
    )
  )
```

```ts
// src/stores/lineup-draft-context.tsx
import { createContext, useContext, useState, PropsWithChildren } from 'react'
import { useStore } from 'zustand'
import { createLineupDraftStore, type LineupDraftState } from './lineup-draft-store'

const LineupDraftContext = createContext<ReturnType<typeof createLineupDraftStore> | null>(null)

interface ProviderProps {
  children: React.ReactNode
  leagueId: string
  week: number
}

export function LineupDraftProvider({ children, leagueId, week }: ProviderProps) {
  const [store] = useState(() => createLineupDraftStore(leagueId, week))
  return <LineupDraftContext.Provider value={store}>{children}</LineupDraftContext.Provider>
}

export function useLineupDraft<T>(selector: (state: LineupDraftState) => T): T {
  const store = useContext(LineupDraftContext)
  if (!store) throw new Error('Missing LineupDraftProvider')
  return useStore(store, selector)
}

// Usage:
// const { players, setPlayers } = useLineupDraft(useShallow(s => ({ players: s.players, setPlayers: s.setPlayers })))
```

**Vantaggi**: store separati per `leagueId+week`, persistenza isolata, niente conflitti tra leghe, tipi stretti per consumer.

## 7. "No store actions" — azioni a livello modulo (opzionale)

Pattern Flux/Redux: azioni fuori dallo store, usano `store.setState`/`store.getState`.

```ts
// src/stores/auction-draft-actions.ts
import { useAuctionDraftStore } from './use-auction-draft-store'

export const placeBid = (amount: number, playerId: string) => {
  useAuctionDraftStore.setState({ currentBid: amount, selectedPlayerId: playerId })
}

export const clearBid = () => {
  useAuctionDraftStore.setState({ currentBid: 0, selectedPlayerId: null })
}
```

Utile per logica complessa che chiama più store o side-effect. In Fantascimmiapp: preferisci azioni **dentro** lo store (colocate) salvo casi cross-store.
```ts
interface State { count: number; inc: () => void; reset: () => void }

const useStore = create<State>()((set, get, store) => ({
  count: 0,
  inc: () => set(s => ({ count: s.count + 1 })),
  reset: () => set(store.getInitialState()),
}))
```

### Multi-store (logout, reset globale)
```ts
// src/stores/reset-registry.ts
import type { StateCreator, StoreApi } from 'zustand'

const resetFns = new Set<() => void>()

export const registerReset = (fn: () => void) => {
  resetFns.add(fn)
  return () => resetFns.delete(fn)
}

export const resetAllStores = () => {
  resetFns.forEach(fn => fn())
}

// In ogni store:
const useSessionStore = create<SessionState>()((set, get, store) => {
  const cleanup = registerReset(() => set(store.getInitialState(), true))
  return { ... }
})
```

Chiamare `resetAllStores()` al logout.