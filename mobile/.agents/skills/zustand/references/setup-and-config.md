# Setup & Config — Zustand v5

## 1. Installazione

```bash
cd mobile
npx expo install zustand @react-native-async-storage/async-storage
# Opzionale (task separato):
# npx expo install immer use-sync-external-store
```

**Perché `npx expo install`**: risolve versioni compatibili con Expo SDK 58. `zustand@5.1.0` richiede `react>=18` (React 19.3 OK), `immer>=9.0.6` e `use-sync-external-store>=1.2.0` come peer opzionali.

## 2. Exports map (package.json `exports`)

| Import path | Contenuto |
|---|---|
| `zustand` | `create`, `createStore`, `useStore`, `useStoreWithEqualityFn`, `useShallow`, `shallow`, `ExtractState`, `StateCreator`, `StoreApi`, `UseBoundStore`, `Mutate` |
| `zustand/middleware` | `persist`, `devtools`, `immer`, `subscribeWithSelector`, `redux`, `combine`, `createJSONStorage`, `PersistOptions`, `PersistStorage`, `StateStorage` |
| `zustand/middleware/immer` | `immer` (middleware Immer tipizzato) |
| `zustand/react/shallow` | `useShallow` (hook React per selettori stabili) |
| `zustand/shallow` | `shallow` (funzione uguaglianza shallow per `subscribeWithSelector` vanilla) |
| `zustand/vanilla` | `createStore`, `useStore`, `useStoreWithEqualityFn`, `shallow` (vanilla), `StoreApi`, `Mutate` |
| `zustand/vanilla/shallow` | `shallow` (vanilla, per `subscribeWithSelector` su `createStore`) |
| `zustand/traditional` | `createWithEqualityFn`, `useStoreWithEqualityFn` (v4 behavior, richiede `use-sync-external-store`) |

## 3. Perché `create<T>()(...)` curried

`create` ha signature `<T>()(StateCreator<T, [], []>)`. Il tipo `T` è **invariante** (appare sia in posizione covariante che contravariante in `StateCreator`). TypeScript non può inferirlo → senza `<T>()` infersce `unknown`.

```ts
// ✅ Corretto
import { create } from 'zustand'
interface State { count: number; inc: () => void }
const useStore = create<State>()((set) => ({ count: 0, inc: () => set(s => ({ count: s.count + 1 })) }))

// ❌ Errato: inferred unknown
const useStore = create((set) => ({ count: 0, inc: () => set(s => ({ count: s.count + 1 })) }))
```

Con middleware, i mutator vanno dichiarati nell'ordine **esterno→interno**:
```ts
create<State>()(
  devtools(
    persist(
      immer(
        subscribeWithSelector((set, get) => ({ ... }))
      ),
      { name: 'fantascimmiapp:ui', storage: createJSONStorage(() => AsyncStorage), partialize: ... }
    ),
    { name: 'UiStore' }
  )
)
```

## 4. `combine` — inferenza tipi senza curried

```ts
import { create } from 'zustand'
import { combine } from 'zustand/middleware'

const useStore = create(
  combine({ count: 0 }, (set) => ({
    inc: () => set(s => ({ count: s.count + 1 })),
  }))
)
// Tipi inferiti automaticamente
```

**Gotcha**: dentro `combine`, `get()` è tipato solo sullo stato iniziale → non vede le azioni. Workaround: dichiara azioni come funzioni locali e riusale.

```ts
combine({ count: 0 }, (set) => {
  const inc = () => set(s => ({ count: s.count + 1 }))
  return { inc, incTwice: () => { inc(); inc() } }
})
```

Se le azioni si chiamano molto tra loro, preferisci `create<T>()(...)` con slice esplicite.

## 5. Breaking changes v5 (da v4)

| Cambiamento | Impatto | Migrazione |
|---|---|---|
| **No default export** | `import { create } from 'zustand'` | Già allineato |
| **React 18 min** | Peer `react>=18` | React 19.3 OK |
| **Selettori stabili richiesti** | `Object.is` su nuovo riferimento → loop infinito | Usa `useShallow(s => ({a: s.a, b: s.b}))` o selettori separati |
| **`setState` replace strict** | `set(partial, true)` richiede stato completo | Non usare `replace: true` parziale; usa merge o Immer |
| **Persist non scrive alla creazione** | Stato iniziale non scritto in storage | Chiama `setState` esplicitamente se serve seed |
| **TypeScript 4.5 min** | Tipi più stretti | TS 6.0 OK |
| **`createWithEqualityFn` spostato** | In `zustand/traditional` | Usa `useShallow` + `create` standard |

## 6. React Compiler (attivo in `app.json`)

- `reactCompiler: true` → niente `useMemo`/`useCallback` manuali.
- `create<T>()(...)` e selettori sono già stabili.
- `useShallow` funziona correttamente con il compiler.

## 7. ESLint

```bash
npm i -D @typescript-eslint/eslint-plugin @typescript-eslint/parser
```

Regole utili (da valutare in task separato):
- `@typescript-eslint/no-floating-promises: error` (già in root)
- Evita `any` esplicito (oxlint `typescript/no-explicit-any: off` ma evitalo)

## 8. File creati dal setup (da creare quando serve)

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