# Middleware & DevTools — devtools, immer, subscribeWithSelector, Ordine Mutator

## 1. `devtools` — Redux DevTools

```ts
import { create } from 'zustand'
import { devtools } from 'zustand/middleware'

export const useStore = create<State>()(
  devtools(
    (set) => ({
      count: 0,
      inc: () => set((s) => ({ count: s.count + 1 }), undefined, 'counter/inc'),
      dec: () => set((s) => ({ count: s.count - 1 }), undefined, 'counter/dec'),
    }),
    { name: 'CounterStore', enabled: process.env.NODE_ENV === 'development' }
  )
)
```

### Opzioni `devtools`

| Opzione | Tipo | Default | Descrizione |
|---|---|---|---|
| `name` | `string` | anonymous | Nome store in DevTools |
| `enabled` | `boolean` | `dev` mode | Abilita/disabilita |
| `anonymousActionType` | `string` | `'anonymous'` | Tipo per azioni senza nome |
| `store` | `string` | name | Identificatore store (per multiple stores) |
| `actionsDenylist` | `string \| string[]` | undefined | Regex azioni da nascondere (es. `['secret.*']`) |
| `actionCreators` | `object` | undefined | Funzioni esposte nel dropdown azioni |

### Terzo argomento `set` — naming azioni

```ts
set((state) => ({ count: state.count + 1 }), undefined, 'counter/inc')
//                      ↑          ↑
//                  replace?   actionType (string)
```

- `replace: undefined` → usa merge default (shallow).
- `actionType` → appare in DevTools timeline. **Sempre specificare** per debug.

### Cleanup

```ts
useStore.devtools.cleanup() // Chiude connessione DevTools
```

Utile per store dinamici o scoped. In `useLeagueStore` con Context, chiama cleanup in `useEffect` return.

### ⚠️ Nota: Redux DevTools su React Native

L'estensione browser Redux DevTools **non funziona** su native (nessun bridge). Opzioni:
- `rn-better-dev-tools` (app macOS standalone)
- `@rozenite/tanstack-query-plugin` (per TanStack Query)
- `react-native-debugger` (legacy)
- Remote debugging via `console.log` + custom logger

**In questa skill**: documentiamo l'API `devtools` per completezza; l'integrazione native reale è task separato (valutare bridge/community app). Non installare `@redux-devtools/extension` alla cieca.

## 2. `immer` — update mutativi su draft

```bash
npx expo install immer
```

```ts
import { create } from 'zustand'
import { immer } from 'zustand/middleware/immer'

interface State {
  user: { profile: { name: string; avatar: string } }
  updateName: (name: string) => void
}

export const useStore = create<State>()(
  immer((set) => ({
    user: { profile: { name: '', avatar: '' } },
    updateName: (name) => set((state) => {
      state.user.profile.name = name // mutazione diretta → Immer produce immutable update
    }),
  }))
)
```

### Tipi con Immer + middleware multipli

```ts
import 'zustand/middleware/immer' // bare import per .d.ts portabili
import { create, type Mutate, type StoreApi, type UseBoundStore } from 'zustand'
import { devtools } from 'zustand/middleware'
import { immer } from 'zustand/middleware/immer'

type State = { count: number; inc: () => void }

export type UseStore = UseBoundStore<
  Mutate<StoreApi<State>, [['zustand/devtools', never], ['zustand/immer', never]]>
>

export const useStore: UseStore = create<State>()(
  devtools(
    immer((set) => ({
      count: 0,
      inc: () => set((state) => { state.count++ }, undefined, 'counter/inc'),
    })),
    { name: 'CounterStore' }
  )
)
```

**Gotcha TS2742/TS4023/TS7056**: senza annotazione esplicita + bare import, TypeScript non riesce a serializzare `WritableDraft` nei `.d.ts`.

### Mutator Immer: `['zustand/immer', never]`

Ordine in `StateCreator`: **dentro** `persist` (persist vede stato post-Immer).

## 3. `subscribeWithSelector` — subscribe granulare

```ts
import { createStore } from 'zustand/vanilla'
import { subscribeWithSelector } from 'zustand/middleware'
import { shallow } from 'zustand/vanilla/shallow'

const store = createStore<State>()(
  subscribeWithSelector((set) => ({
    x: 0, y: 0,
    move: (x, y) => set({ x, y }),
  }))
)

// Subscribe a selettore con equalityFn
store.subscribe(
  (state) => ({ x: state.x, y: state.y }),
  (pos) => console.log('position changed', pos),
  { equalityFn: shallow, fireImmediately: true }
)
```

### Con `useStore` (React)

```tsx
import { useStore } from 'zustand'
import { useShallow } from 'zustand/react/shallow'

function Component() {
  const pos = useStore(store, useShallow(s => ({ x: s.x, y: s.y })))
  // ...
}
```

### Mutator: `['zustand/subscribeWithSelector', never]`

### Combinazione completa

```ts
create<State>()(
  devtools(
    persist(
      immer(
        subscribeWithSelector((set, get) => ({ ... }))
      ),
      { name: 'fantascimmiapp:app', storage: createJSONStorage(() => AsyncStorage), partialize: ... }
    ),
    { name: 'AppStore' }
  )
)
```

**Ordine mutator (esterno → interno):**
1. `['zustand/devtools', never]`
2. `['zustand/persist', PersistedState]`
3. `['zustand/immer', never]`
4. `['zustand/subscribeWithSelector', never]`

## 4. `combine` — middleware senza mutator

`combine` non aggiunge mutator → usa quando non serve `devtools`/`persist`/`immer`/`subscribeWithSelector` complessi.

## 5. `redux` — azioni/reducer (opzionale)

```ts
import { redux } from 'zustand/middleware'

type Action = { type: 'inc' } | { type: 'dec' }

const reducer = (state: State, action: Action) => {
  switch (action.type) {
    case 'inc': return { count: state.count + 1 }
    case 'dec': return { count: state.count - 1 }
  }
}

create<State>()(
  redux(reducer, { count: 0 }),
  // ...
)
```

Mutator: `['zustand/redux', Action]`. Non usato in Fantascimmiapp (pattern azioni colocate preferito).