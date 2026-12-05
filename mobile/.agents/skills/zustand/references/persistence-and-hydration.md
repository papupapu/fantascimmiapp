# Persistence & Hydration — AsyncStorage, partialize, version/migrate, Hydration Gate

## 1. Setup base con `persist` + AsyncStorage

```ts
import { create } from 'zustand'
import { persist, createJSONStorage } from 'zustand/middleware'
import AsyncStorage from '@react-native-async-storage/async-storage'

interface LeagueState {
  activeLeagueId: string | null
  knownLeagues: string[]
  setActiveLeague: (id: string) => void
  addKnownLeague: (id: string) => void
}

export const useLeagueStore = create<LeagueState>()(
  persist(
    (set, get) => ({
      activeLeagueId: null,
      knownLeagues: [],
      setActiveLeague: (id) => set({ activeLeagueId: id }),
      addKnownLeague: (id) => set((state) => {
        if (!state.knownLeagues.includes(id)) state.knownLeagues.push(id)
      }),
    }),
    {
      name: 'fantascimmiapp:league',
      storage: createJSONStorage(() => AsyncStorage),
      partialize: (s) => ({ activeLeagueId: s.activeLeagueId, knownLeagues: s.knownLeagues }),
      version: 1,
      migrate: (persistedState, version) => {
        if (version === 0) {
          return {
            activeLeagueId: persistedState as string | null,
            knownLeagues: persistedState ? [persistedState as string] : [],
          }
        }
        return persistedState as LeagueState
      },
      skipHydration: true,
    }
  )
)

## 3. `partialize` — cosa salvare (e cosa NO)

**Salva solo UI/client state:**
```ts
partialize: (s) => ({
  themeMode: s.themeMode,
  activeLeagueId: s.activeLeagueId,
  knownLeagues: s.knownLeagues,
})
```

**NON salvare mai:**
- Token JWT, refresh token → `expo-secure-store` (task separato)
- Dati sensibili (pagamenti, PII)
- Query TanStack Query (`staleTime: 0`, aste live) — inutile
- Stato ephemeral (bid corrente, toast, flag UI transitori)
- Dati server duplicati (rose, classifiche) → TanStack Query

## 4. `version` + `migrate` — esempio completo

```ts
// v0: { activeLeagueId: string }
// v1: { activeLeagueId: string | null, knownLeagues: string[] }
// v2: aggiunto themeMode

version: 2,
migrate: (persisted: any, version: number) => {
  if (version === 0) {
    return { activeLeagueId: persisted.activeLeagueId ?? null, knownLeagues: [], themeMode: 'system' as const }
  }
  if (version === 1) {
    return { ...persisted, themeMode: 'system' as const }
  }
  return persisted
}
```

**Regola**: quando cambi default o forma, **bump `version`** e scrivi `migrate`. Senza migrate, lo stato vecchio viene ignorato e sovrascritto al prossimo cambio.

## 5. `skipHydration: true` + Hydration Gate

Su React Native (AsyncStorage async), l'idratazione avviene **dopo** il primo render. Se leggi lo store prima, vedi valori iniziali → flicker.

### Pattern consigliato

```ts
// src/stores/use-hydrated.ts
import { useEffect, useState } from 'react'
import { useStore } from 'zustand'

## 6. `onRehydrateStorage` — errori e validazione

```ts
onRehydrateStorage: (state) => {
  return (hydratedState, error) => {
    if (error) {
      console.error('[Zustand] Rehydration failed:', error)
      // Opzionale: clear storage corrotto
      // AsyncStorage.removeItem('fantascimmiapp:league')
    }
    if (hydratedState) {
      // Validazione runtime (es. con Zod) se serve
      // if (!zodSchema.safeParse(hydratedState).success) { ... }
    }
  }
}
```

**Nota**: `createJSONStorage` non valida JSON → dati corrotti/manomessi passano through. In produzione, valida in `onRehydrateStorage` o `migrate` con Zod.

## 7. `merge` — default annidati

```ts
merge: (persisted, current) => ({
  ...current,
  ...persisted,
  nested: { ...current.nested, ...persisted.nested },
})
```

Usa quando `partialize` salva un oggetto annidato e vuoi che i campi **non salvati** mantengano i default correnti (non quelli vecchi dello storage).

## 8. Upgrade path — `expo-sqlite` / `kv-store`

Per dataset grandi o query complesse su storage:
- `@tanstack/query-expo-sqlite` (coerente con skill tanstack-query)
- `@shopify/kv-store` (synchronous, fast)
- `zustand/middleware` supporta custom `PersistStorage` → implementa `getItem`/`setItem`/`removeItem` su SQLite.

Task separato — non bloccante per MVP.

## 9. Clear su logout

```ts
// src/stores/use-session-store.ts
import { create } from 'zustand'
import { persist, createJSONStorage } from 'zustand/middleware'
import AsyncStorage from '@react-native-async-storage/async-storage'

export const useSessionStore = create<SessionState>()(
  persist(
    (set) => ({
      user: null,
      status: 'unauthenticated' as const,
      login: (user) => set({ user, status: 'authenticated' }),
      logout: () => {
        set({ user: null, status: 'unauthenticated' })
        useLeagueStore.persist.clearStorage()
        useUiStore.persist.clearStorage()
        useLineupDraftStore.persist.clearStorage()
      },
    }),
    {
      name: 'fantascimmiapp:session',
      storage: createJSONStorage(() => AsyncStorage),
      partialize: (s) => ({}), // NON persistere sessione (token in secure-store)
      skipHydration: true,
    }
  )
)
```

`store.persist.clearStorage()` rimuove la chiave da AsyncStorage.

export function useHydrated<T>(store: ReturnType<typeof import('zustand/vanilla').createStore<T>>) {
  const [hydrated, setHydrated] = useState(false)
  useEffect(() => {
    const unsub = store.persist.onFinishHydration(() => setHydrated(true))
    return () => unsub()
  }, [store])
  return hydrated
}
```

```tsx
// src/app/_layout.tsx (o Providers)
import { useHydrated } from '@/stores/use-hydrated'
import { useLeagueStore } from '@/stores/use-league-store'

export function Providers({ children }) {
  const hydrated = useHydrated(useLeagueStore)
  if (!hydrated) return <AppLoadingSkeleton />
  return <>{children}</>
}
```

**Alternativa più semplice** (store con `skipHydration: true`):
```tsx
// In ogni store persistito:
skipHydration: true,

// Hook generico:
import { useEffect, useState } from 'react'
export function useStoreHydrated(store: any) {
  const [hydrated, setHydrated] = useState(false)
  useEffect(() => {
    store.persist.rehydrate().then(() => setHydrated(true))
  }, [store])
  return hydrated
}
```

Chiama `store.persist.rehydrate()` una volta al bootstrap (es. in `Providers`).
```

## 2. Opzioni `persist` chiave

| Opzione | Tipo | Default | Descrizione |
|---|---|---|---|
| `name` | `string` | **required** | Chiave storage (usa namespace `fantascimmiapp:<domain>`) |
| `storage` | `PersistStorage` | `localStorage` (web) | `createJSONStorage(() => AsyncStorage)` per RN |
| `partialize` | `(state) => PersistedState` | identity | **Sempre specificare** — cosa salvare |
| `version` | `number` | 0 | Bump quando cambi forma dati |
| `migrate` | `(persisted, version) => State` | undefined | Trasforma vecchie versioni → forma attuale |
| `merge` | `(persisted, current) => State` | shallow merge | Per default annidati che non vuoi perdere |
| `skipHydration` | `boolean` | false | **`true` per RN** — idrata manualmente |
| `onRehydrateStorage` | `(state) => (state, error?) => void` | undefined | Callback pre/post idratazione |