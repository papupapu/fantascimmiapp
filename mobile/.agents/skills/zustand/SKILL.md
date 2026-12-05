---
name: zustand
description: Manage global/client UI state with Zustand v5 — store patterns, persistence, devtools, slices, and React Native AsyncStorage hydration. Use when adding client state (session, active league, UI flags, draft forms), wiring persistence, or debugging with Redux DevTools.
license: MIT
compatibility: Zustand v5.1.0 · React 19.3 · Expo SDK 58 · @react-native-async-storage/async-storage 2.2.0
---

# Zustand — Fantascimmiapp conventions

> **Versione SDK**: Expo 58 (React Native 0.88, React 19.3). Le API cambiano ogni major release — consulta sempre `https://zustand.docs.pmnd.rs/llms.txt` o le singole pagine `.md` su `https://zustand.docs.pmnd.rs/...` prima di scrivere codice.

## 1. Versioni e fonte di verità

| Pacchetto | Versione (Expo SDK 58) | Verifica |
|---|---|---|
| `zustand` | 5.1.0 | `npx expo install zustand` |
| `@react-native-async-storage/async-storage` | 2.2.0 | `npx expo install @react-native-async-storage/async-storage` (incluso in Expo Go) |
| `immer` | >=9.0.6 | `npx expo install immer` (opzionale, peer) |
| `use-sync-external-store` | >=1.2.0 | `npx expo install use-sync-external-store` (peer, per `createWithEqualityFn`/`useStoreWithEqualityFn`) |

**Documentazione ufficiale (v5):**
- Index: `https://zustand.docs.pmnd.rs/llms.txt`
- Guide chiave: `getting-started/introduction.md`, `learn/guides/beginner-typescript.md`, `learn/guides/advanced-typescript.md`, `learn/guides/slices-pattern.md`, `learn/guides/immutable-state-and-merging.md`, `reference/middlewares/persist.md`, `reference/middlewares/devtools.md`, `reference/middlewares/immer.md`, `reference/middlewares/subscribe-with-selector.md`, `reference/hooks/use-shallow.md`, `reference/integrations/persisting-store-data.md`, `reference/migrations/migrating-to-v5.md`

**Regola**: non fidarti della memoria. Se non sei sicuro, cerca nel codice esistente o apri la pagina `.md` corrispondente.
---

## 2. Setup nel repo (non modificare a meno di buoni motivi)

### Installazione
```bash
cd mobile
npx expo install zustand @react-native-async-storage/async-storage
# Opzionale (task separato):
# npx expo install immer use-sync-external-store
```

### Struttura cartelle
```
mobile/src/
├── stores/
│   ├── index.ts
│   ├── use-session-store.ts
│   ├── use-league-store.ts
│   ├── use-ui-store.ts
│   ├── use-auction-draft-store.ts
│   └── use-lineup-draft-store.ts
```

### Naming
- File: `use-<domain>-store.ts` (kebab-case)
- Hook: `use<Domain>Store` (PascalCase, es. `useSessionStore`)
- Stato/Azioni colocate (Flux-inspired)

### Niente Provider
Store = moduli globali (singleton). Niente `<Provider>`. Per store *scoped* (es. lega attiva): `createStore` + `React.createContext` (vedi `references/store-patterns.md#store-scoped-per-lega-con-context`).

## 3. Boundary Zustand vs TanStack Query

| Cosa | Dove | Perché |
|---|---|---|
| Leghe, rose, aste, partite, classifiche, calciatori | **TanStack Query** | Server state, caching, invalidazione, polling |
| Sessione, lega attiva, tema, drawer, toast, flag UI | **Zustand** | Client state, sincrono |
| Formazione bozza `leagueId+week` | **Zustand** (persistito) | Draft locale, salvato tra riavvii |
| Bid corrente, giocatore selezionato in asta | **Zustand** (ephemeral) | UI locale, scartato a fine asta |

**Regola**: **mai duplicare** dati server in Zustand. Snapshot per UI ottimistica → `useQueryClient().setQueryData(qk..., snapshot)`.

## 4. Store pattern base

```ts
import { create } from 'zustand'

interface UiState {
  themeMode: 'light' | 'dark' | 'system'
  isDrawerOpen: boolean
  setThemeMode: (mode: UiState['themeMode']) => void
  toggleDrawer: () => void
}

export const useUiStore = create<UiState>()((set, get) => ({
  themeMode: 'system',
  isDrawerOpen: false,
  setThemeMode: (mode) => set({ themeMode: mode }),
  toggleDrawer: () => set({ isDrawerOpen: !get().isDrawerOpen }),
}))
```

**Convenzioni:**
- `create<T>()((set, get, store) => ({ ... }))` — forma **curried** obbligatoria (invarianza di `T`).
- Selettori **per valore**: `const theme = useUiStore(s => s.themeMode)`.
- Azioni: `set` (shallow merge) o `set(state => ...)` per update basati su stato precedente.
- Immutabilità: niente `state.arr.push(x)` → `set({ arr: [...state.arr, x] })` o Immer.

## 5. Slices + `combine`

Splitta in slice tipizzate (`StateCreator<Whole, Mutators, [], Slice>`), combina con spread. Vedi `references/store-patterns.md`.
`combine` infersce tipi ma `get()` non vede azioni — per store complessi usa `create<T>()(...)` con slice esplicite.

## 6. Persistenza (AsyncStorage)

```ts
import { create } from 'zustand'
import { persist, createJSONStorage } from 'zustand/middleware'
import AsyncStorage from '@react-native-async-storage/async-storage'

export const useLeagueStore = create<LeagueState>()(
  persist(
    (set, get) => ({ activeLeagueId: null, ... }),
    {
      name: 'fantascimmiapp:league',
      storage: createJSONStorage(() => AsyncStorage),
      partialize: (s) => ({ activeLeagueId: s.activeLeagueId }),
      version: 1,
      migrate: (persisted, version) => { ... },
      skipHydration: true,
    }
  )
)
```
Dettagli: `references/persistence-and-hydration.md`.

## 7. Middleware

| Middleware | Uso | Mutator (esterno→interno) |
|---|---|---|
| `devtools` | Redux DevTools | `['zustand/devtools', never]` |
| `persist` | AsyncStorage | `['zustand/persist', PersistedState]` |
| `immer` | Update mutativi su draft | `['zustand/immer', never]` |
| `subscribeWithSelector` | Subscribe granulare | `['zustand/subscribeWithSelector', never]` |

**Combinazione tipica** (esterno→interno):
```ts
create<T>()(
  devtools(
    persist(
      immer(subscribeWithSelector((set, get) => ({ ... }))),
      { name: 'fantascimmiapp:ui', storage: createJSONStorage(() => AsyncStorage), partialize: ... }
    ),
    { name: 'UiStore' }
  )
)
```
Vedi `references/middleware-and-devtools.md`.

## 8. Anti-pattern (❌/✅)

| ❌ Non fare | ✅ Invece |
|---|---|
| `create(...)` senza `<T>()()` | `create<State>()((set,get)=>({...}))` |
| Selettore che ritorna nuovo oggetto `{a,b}` | `useShallow(s => ({a: s.a, b: s.b}))` o selettori separati |
| `useStore(s => s)` (tutto lo store) | Selettori per campo; `useShallow` se serve oggetto |
| `set({ nested: { x: 1 }}, true)` (replace parziale) | `set(state => ({ nested: { ...state.nested, x: 1 }}))` o Immer |
| Mutare `state.arr.push(x)` | `set({ arr: [...state.arr, x] })` o Immer `state.arr.push(x)` |
| Persistere token/auth in AsyncStorage | Token in `expo-secure-store`; solo UI client state in AsyncStorage |
| Duplicare dati server (rose, aste) in Zustand | TanStack Query; snapshot via `queryClient.setQueryData` |
| `console.log` in store | DevTools + `logger` dev-only se serve |
| Store scoped senza `createStore` + Context | `createStore` + `createContext` + hook tipizzato |

## 9. Reference files (progressive disclosure)

- `references/setup-and-config.md` — install, exports map, `create<T>()()`, `combine`, breaking changes v5, React Compiler, ESLint
- `references/store-patterns.md` — slices, `StateCreator` con mutator, `combine`, reset multi-store, `useShallow`/`shallow`, Map/Set, store scoped + Context
- `references/persistence-and-hydration.md` — `persist` + AsyncStorage, `partialize`, `version`/`migrate`, `skipHydration` + gate, `onRehydrateStorage`, `merge`, upgrade path, cosa non persistere
- `references/middleware-and-devtools.md` — `devtools`, `immer`, `subscribeWithSelector`, ordine mutator, esempi combinati, nota Redux DevTools su native
- `references/fantascimmiapp-stores.md` — mappa store proposta per il dominio (session, league, ui, aste, formazioni)

## 10. Checklist prima di chiudere un task Zustand

- [ ] `cd mobile && npx expo lint` verde
- [ ] `cd mobile && npx tsc --noEmit` verde
- [ ] `create<T>()(...)` curried (niente default export, niente `create(...)` nudo)
- [ ] Selettori: per valore primitivo, o `useShallow` per oggetti/array; niente `useStore(s => s)`
- [ ] Store persistiti: `partialize` **senza** auth/token/sensibili; `version` + `migrate` se forma cambia
- [ ] Hydration gate: `skipHydration: true` + hook `useHydrated` in `Providers`/layout
- [ ] Immer: `import 'zustand/middleware/immer'` bare per `.d.ts`; mutator `['zustand/immer', never]`
- [ ] DevTools: `name` per store, terzo argomento `set(..., undefined, 'domain/action')`
- [ ] Niente `console.log`, codice commentato, TODO nel diff
- [ ] `PROJECT_LOG.md` aggiornato (file toccati, decisioni, rischi)
- [ ] Se installato `zustand`/`immer`/`use-sync-external-store`: gate lint+tsc passano