# Tabs + Stack — Combinazione, header, icone, badge

## Struttura base (progetto Fantascimmiapp)

```
app/(app)/_layout.tsx          # Tabs root
app/(app)/league/_layout.tsx   # Stack dentro tab "Lega"
app/(app)/squad/_layout.tsx    # Stack dentro tab "Rosa"
```

## Tabs root (`app/(app)/_layout.tsx`)

```tsx
import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';
import { useAuth } from '@/hooks/useAuth';

const TABS = [
  { name: 'index', label: 'Home', icon: 'home-outline', activeIcon: 'home' },
  { name: 'league', label: 'Lega', icon: 'trophy-outline', activeIcon: 'trophy' },
  { name: 'squad', label: 'Rosa', icon: 'people-outline', activeIcon: 'people' },
  { name: 'settings', label: 'Impostazioni', icon: 'settings-outline', activeIcon: 'settings' },
] as const;

export default function AppTabsLayout() {
  const { isAuthenticated } = useAuth();

  return (
    <Tabs
      screenOptions={{
        headerShown: false,
        tabBarActiveTintColor: '#FFD700',
        tabBarInactiveTintColor: '#888',
        tabBarStyle: {
          backgroundColor: '#1A1A1A',
          borderTopWidth: 0,
          elevation: 8,
          shadowColor: '#000',
          shadowOffset: { width: 0, height: -2 },
          shadowOpacity: 0.3,
          shadowRadius: 4,
        },
        tabBarItemStyle: { paddingVertical: 4 },
      }}
    >
      {TABS.map(({ name, label, icon, activeIcon }) => (
        <Tabs.Screen
          key={name}
          name={name}
          options={{
            title: label,
            tabBarIcon: ({ focused, color, size }) => (
              <Ionicons
                name={focused ? activeIcon : icon}
                size={size}
                color={color}
              />
            ),
          }}
        />
      ))}
    </Tabs>
  );
}

## Stack dentro tab (`app/(app)/league/_layout.tsx`)

```tsx
import { Stack } from 'expo-router';
import { LeagueHeader } from '@/components/LeagueHeader';

export default function LeagueStackLayout() {
  return (
    <Stack
      screenOptions={{
        headerShown: true,
        headerStyle: {
          backgroundColor: '#1A1A1A',
          borderBottomWidth: 0,
          elevation: 0,
        },
        headerTitleStyle: { color: '#FFD700', fontWeight: '600' },
        headerTintColor: '#FFD700',
        headerBackTitleVisible: false,
        cardStyleInterpolator: ({ current: { progress } }) => ({
          cardStyle: {
            opacity: progress.interpolate({
              inputRange: [0, 1],
              outputRange: [0, 1],
            }),
          },
        }),
      }}
    >
      <Stack.Screen
        name="index"
        options={{ title: 'Lega', headerRight: () => <LeagueActions /> }}
      />
      <Stack.Screen name="roster" options={{ title: 'Rosa' }} />
      <Stack.Screen name="auction" options={{ title: 'Asta Live' }} />
      <Stack.Screen name="standings" options={{ title: 'Classifica' }} />
    </Stack>
  );
}
```

## Icone — librerie consigliate

| Libreria | Import | Note |
|----------|--------|------|
| `@expo/vector-icons` | `import { Ionicons } from '@expo/vector-icons'` | **Già inclusa in Expo** — zero install |
| `lucide-react-native` | `import { Home, Trophy, Users } from 'lucide-react-native'` | Moderna, tree-shakable, serve install |
| `react-native-vector-icons` | `import Icon from 'react-native-vector-icons/Ionicons'` | Legacy, richiede linking nativo (evita con CNG) |

**Consiglio**: usa `@expo/vector-icons` (Ionicons, MaterialIcons, Feather, ecc.) — funziona out-of-the-box con CNG.

## Badge su tab (es. notifiche asta, messaggi)

```tsx
import { Tabs } from 'expo-router';
import { useUnreadCount } from '@/hooks/useUnreadCount';

export default function AppTabsLayout() {
  const auctionAlerts = useUnreadCount('auction');
  const messages = useUnreadCount('messages');

  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ tabBarBadge: messages > 0 ? messages : undefined }} />
      <Tabs.Screen name="league" options={{ tabBarBadge: auctionAlerts > 0 ? auctionAlerts : undefined }} />
      <Tabs.Screen name="squad" />
      <Tabs.Screen name="settings" />
    </Tabs>
  );

## Header custom per screen specifiche

```tsx
// app/(app)/league/auction.tsx
import { Stack } from 'expo-router';
import { AuctionTimer } from '@/components/AuctionTimer';

export default function AuctionScreen() {
  return (
    <Stack.Screen
      options={{
        title: 'Asta Live',
        headerRight: () => <AuctionTimer />,
        headerStyle: { backgroundColor: '#0D0D0D' },
      }}
    >
      <AuctionView />
    </Stack.Screen>
  );
}
```

## Navigazione cross-tab (da Home a Lega → auction)

```tsx
// Da Home (index tab) → apri auction in tab Lega
import { router } from 'expo-router';

function handleJoinAuction(leagueId: string) {
  router.push({ pathname: `/league/${leagueId}/auction` });
}
```

## Pattern: Tab che è anche Stack root (es. Settings con sottopagine)

```tsx
// app/(app)/settings/_layout.tsx
import { Stack } from 'expo-router';

export default function SettingsStackLayout() {
  return (
    <Stack screenOptions={{ headerShown: true }}>
      <Stack.Screen name="index" options={{ title: 'Impostazioni' }} />
      <Stack.Screen name="profile" options={{ title: 'Profilo' }} />
      <Stack.Screen name="notifications" options={{ title: 'Notifiche' }} />
      <Stack.Screen name="privacy" options={{ title: 'Privacy' }} />
    </Stack>
  );
}
```

Poi in `app/(app)/_layout.tsx`:
```tsx
<Tabs.Screen name="settings" options={{ title: 'Impostazioni', tabBarIcon: ... }} />
```

## HMR & TypeScript — rigenera tipi dopo cambiamenti layout

```bash
npx expo start --clear
# O forza rigenerazione
rm -rf .expo && npx expo start
```

I tipi TypeScript per `Link href` e `router.push` si aggiornano solo dopo restart del bundler.

## Checklist Tabs + Stack

- [ ] `headerShown: false` su Tabs root, `true` su Stack interni
- [ ] Colori brand (`#FFD700` gold, `#1A1A1A` dark) centralizzati in `screenOptions`
- [ ] Icone da `@expo/vector-icons` (zero config)
- [ ] `tabBarBadge` per notifiche real-time (asta, messaggi)
- [ ] `presentation: 'modal'` solo per auth/onboarding, non per tab content
- [ ] Test deep link su ogni tab entry point
- [ ] `npx expo lint && npx tsc --noEmit` verdi
}
```

`tabBarBadge` accetta `string | number | undefined` — `undefined` nasconde il badge.
```