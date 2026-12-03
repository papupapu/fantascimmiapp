# Navigation Patterns — push/replace/back, modal, deep links, auth guards

## Navigazione dichiarativa (preferita)

```tsx
import { Link } from 'expo-router';

// Semplice
<Link href="/league/123/roster">Rosa</Link>

// Con parametri dinamici
<Link href={`/league/${leagueId}/auction`}>Asta</Link>

// Con query string (oggetto pathname + params)
<Link
  href={{
    pathname: `/league/${leagueId}/standings`,
    params: { week: currentWeek },
  }}
>
  Classifica giornata {currentWeek}
</Link>

// Sostituisce nella history (no back)
<Link href="/login" replace>Login</Link>
```

## Navigazione programmatica (`router`)

```tsx
import { router } from 'expo-router';

// Push — aggiunge alla stack
router.push('/league/123/roster');
router.push({ pathname: '/league/123/auction', params: { playerId: '456' } });

// Replace — sostituisce current (auth flow, onboarding)
router.replace('/(app)/');
router.replace('/login');

// Back — torna indietro
router.back();
router.back({ count: 2 }); // due livelli

// Navigazione relativa (dentro stack)
router.navigate('../standings'); // relativo alla route corrente
```

## Modal presentation (auth, onboarding, dettagli)

```tsx
// In _layout.tsx del gruppo (auth)
<Stack.Screen
  name="login"
  options={{
    presentation: 'modal',        // iOS: sheet, Android: fullscreen
    gestureEnabled: false,        // no swipe-to-dismiss per auth
    headerShown: false,
  }}
/>

// Per dettagli che vanno in modal (es. profilo giocatore)
<Stack.Screen
  name="player/[playerId]"
  options={{ presentation: 'modal', detachPreviousScreen: false }}
/>
```

## Deep linking — configurazione e test

### `app.json` (già configurato)
```json
{
  "expo": {
    "scheme": "fantascimmiapp",
    "ios": { "bundleIdentifier": "com.tuonome.fantascimmiapp" },
    "android": { "package": "com.tuonome.fantascimmiapp" }
  }
}
```

### Test manuale (obbligatorio in DoD)
```bash
# iOS Simulator
npx uri-scheme open "fantascimmiapp://league/123/roster" --ios

# Android Emulator
npx uri-scheme open "fantascimmiapp://league/123/roster" --android

# Web (funziona out of the box)
# http://localhost:8081/league/123/roster
```

### Handling deep link all'avvio
```tsx
// app/_layout.tsx o hook custom
import { useEffect } from 'react';
import { usePathname, useRouter } from 'expo-router';

export function useDeepLinkGuard() {
  const pathname = usePathname();
  const router = useRouter();

  useEffect(() => {
    // Se deep link atterra su route protetta senza auth
    const protectedRoutes = ['/(app)/', '/league/', '/squad/'];
    const isProtected = protectedRoutes.some(r => pathname.startsWith(r));
    
    if (isProtected && !isAuthenticated()) {
      router.replace('/login');
    }
  }, [pathname]);
}
```

## Auth Guards — pattern reale per Fantascimmiapp

### Opzione A: Layout-level guard (consigliata)

```tsx// app/(app)/_layout.tsx
import { Stack, Tabs } from 'expo-router';
import { useAuth } from '@/hooks/useAuth';
import { useEffect } from 'react';
import { router } from 'expo-router';

export default function AppLayout() {
  const { isAuthenticated, isLoading } = useAuth();

  useEffect(() => {
    if (!isLoading && !isAuthenticated) {
      router.replace('/login');
    }
  }, [isAuthenticated, isLoading]);

  if (isLoading) return <LoadingScreen />; // o null con skeleton
  if (!isAuthenticated) return null; // redirect gestito da effect

  return (
    <Tabs screenOptions={{ headerShown: false }}>
      <Tabs.Screen name="index" title="Home" />
      <Tabs.Screen name="league" title="Lega" />
      <Tabs.Screen name="squad" title="Rosa" />
      <Tabs.Screen name="settings" title="Impostazioni" />
    </Tabs>
  );
}
```

### Opzione B: Route-level guard (per route singole)

```tsx
// app/(app)/league/[leagueId]/auction.tsx
import { useEffect } from 'react';
import { useLocalSearchParams, router } from 'expo-router';
import { useAuth } from '@/hooks/useAuth';

export default function AuctionScreen() {
  const { leagueId } = useLocalSearchParams<{ leagueId: string }>();
  const { isAuthenticated, hasLeagueAccess } = useAuth();

  useEffect(() => {
    if (!isAuthenticated) {
      router.replace('/login');
      return;
    }
    if (!hasLeagueAccess(leagueId)) {
      router.replace('/(app)/'); // o 403 screen
    }
  }, [isAuthenticated, leagueId]);

  if (!isAuthenticated || !hasLeagueAccess(leagueId)) return null;

  return <AuctionView leagueId={leagueId} />;
}
```

## Navigazione post-mutation (es. dopo offerta asta)

```tsx
import { useMutation } from '@tanstack/react-query';
import { router } from 'expo-router';

function usePlaceBid() {
  return useMutation({
    mutationFn: (bid: BidInput) => api.auctions.placeBid(bid),
    onSuccess: (data, variables) => {
      // Invalida cache + naviga
      queryClient.invalidateQueries({ queryKey: ['auction', variables.auctionId] });
      router.push(`/league/${variables.leagueId}/auction`);
    },
  });
}
```

## Reset navigation (logout, switch account)

```tsx
import { router } from 'expo-router';
import { useAuthStore } from '@/stores/authStore';

function logout() {
  useAuthStore.getState().clear();
  // Reset completo: torna a root auth
  router.replace('/login', { reset: true }); // Expo Router 4+
  // Oppure: router.dismissAll(); router.replace('/login');
}
```

## Pattern da evitare

| ❌ Anti-pattern | ✅ Corretto |
|-----------------|-------------|
| `router.push` in `useEffect` senza guard | `replace` per auth, `push` solo per user action |
| Hardcode `/league/123` in 10 posti | Costanti `ROUTES.LEAGUE_ROSTER(leagueId)` o hook `useLeagueRoute()` |
| Deep link non testato | Test manuale iOS + Android in DoD |
| `gestureEnabled: true` su auth screens | `false` — sicurezza |
| `headerShown: true` ovunque | Centralizza in `_layout.tsx` con `screenOptions` |