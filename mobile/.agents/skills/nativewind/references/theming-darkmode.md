# Theming & Dark Mode — NativeWind v4

## Palette premium (Fantascimmiapp) → CSS variables

Definisci in `src/global.css` (o file dedicato importato da `global.css`):

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  /* Fonts (già presenti) */
  --font-display: Spline Sans, Inter, ui-sans-serif, system-ui, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  --font-rounded: 'SF Pro Rounded', 'Hiragino Maru Gothic ProN', Meiryo, sans-serif;
  --font-serif: Georgia, 'Times New Roman', serif;

  /* Colors — Dark-first (valori default = dark mode) */
  --color-bg-base: 13 13 13;           /* #0D0D0D */
  --color-bg-elevated: 26 26 26;       /* #1A1A1A */
  --color-bg-selected: 46 49 53;       /* #2E3135 */
  --color-border-muted: 52 55 59;      /* #34373B */
  --color-accent-gold: 255 215 0;      /* #FFD700 */
  --color-accent-gold-muted: 176 180 186; /* #B0B4BA */
  --color-text-primary: 255 255 255;   /* #FFFFFF */
  --color-text-secondary: 176 180 186; /* #B0B4BA */
  --color-text-muted: 96 100 108;      /* #60646C */

  /* Spacing scale (matcha Constants/Spacing.ts) */
  --spacing-half: 2px;
  --spacing-one: 4px;
  --spacing-two: 8px;
  --spacing-three: 16px;
  --spacing-four: 24px;
  --spacing-five: 32px;
  --spacing-six: 64px;

  /* Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-full: 9999px;
}

/* Light mode override (attivato da .dark ancestor o darkMode: 'media') */
.light {
  --color-bg-base: 255 255 255;        /* #FFFFFF */
  --color-bg-elevated: 240 240 243;    /* #F0F0F3 */
  --color-bg-selected: 224 225 230;    /* #E0E1E6 */
  --color-border-muted: 200 200 205;   /* #C8C8CD */
  --color-accent-gold: 180 150 0;      /* #B49600 — oro più scuro su light */
  --color-accent-gold-muted: 96 100 108; /* #60646C */
  --color-text-primary: 0 0 0;         /* #000000 */
  --color-text-secondary: 96 100 108;  /* #60646C */
  --color-text-muted: 140 140 145;     /* #8C8C91 */
}
```

**Nota**: i valori RGB **senza unità** (es. `13 13 13`) servono per `rgb(var(--x) / <alpha-value>)`.

## Mapping in `tailwind.config.js`

```js
const { platformSelect } = require('nativewind/theme');

module.exports = {
  darkMode: 'class',
  content: ['./src/**/*.{js,jsx,ts,tsx}'],
  presets: [require('nativewind/preset')],
  theme: {
    extend: {
      colors: {
        'bg-base': 'rgb(var(--color-bg-base) / <alpha-value>)',
        'bg-elevated': 'rgb(var(--color-bg-elevated) / <alpha-value>)',
        'bg-selected': 'rgb(var(--color-bg-selected) / <alpha-value>)',
        'border-muted': 'rgb(var(--color-border-muted) / <alpha-value>)',
        'accent-gold': 'rgb(var(--color-accent-gold) / <alpha-value>)',
        'accent-gold-muted': 'rgb(var(--color-accent-gold-muted) / <alpha-value>)',
        'text-primary': 'rgb(var(--color-text-primary) / <alpha-value>)',
        'text-secondary': 'rgb(var(--color-text-secondary) / <alpha-value>)',
        'text-muted': 'rgb(var(--color-text-muted) / <alpha-value>)',
        'platform-bg': platformSelect({
          ios: 'rgb(var(--color-bg-base))',
          android: 'rgb(var(--color-bg-base))',
          default: 'rgb(var(--color-bg-base))',
        }),
      },
      spacing: {
        half: 'var(--spacing-half)',
        one: 'var(--spacing-one)',
        two: 'var(--spacing-two)',
        three: 'var(--spacing-three)',
        four: 'var(--spacing-four)',
        five: 'var(--spacing-five)',
        six: 'var(--spacing-six)',
      },
      borderRadius: {
        sm: 'var(--radius-sm)',
        md: 'var(--radius-md)',
        lg: 'var(--radius-lg)',
        xl: 'var(--radius-xl)',
        full: 'var(--radius-full)',
      },
      fontFamily: {
        display: 'var(--font-display)',
        mono: 'var(--font-mono)',
        rounded: 'var(--font-rounded)',
        serif: 'var(--font-serif)',
      },
    },
  },
  plugins: [],

## Dark mode toggle — `useColorScheme` da `nativewind`

```tsx
import { useColorScheme } from 'nativewind';
import { StatusBar } from 'expo-status-bar';
import { useEffect } from 'react';

export function ThemeToggle() {
  const { colorScheme, setColorScheme } = useColorScheme();

  useEffect(() => {
    StatusBar.setBarStyle(colorScheme === 'dark' ? 'light-content' : 'dark-content');
  }, [colorScheme]);

  return (
    <View className="flex-row gap-3px p-4px">
      <Pressable className={`px-3px py-2px rounded-lg border ${colorScheme === 'light' ? 'bg-accent-gold text-black border-accent-gold' : 'bg-bg-selected border-border-muted'}`} onPress={() => setColorScheme('light')}>
        <Text className="text-sm font-medium">Light</Text>
      </Pressable>
      <Pressable className={`px-3px py-2px rounded-lg border ${colorScheme === 'dark' ? 'bg-accent-gold text-black border-accent-gold' : 'bg-bg-selected border-border-muted'}`} onPress={() => setColorScheme('dark')}>
        <Text className="text-sm font-medium">Dark</Text>
      </Pressable>
      <Pressable className={`px-3px py-2px rounded-lg border ${colorScheme === 'system' ? 'bg-accent-gold text-black border-accent-gold' : 'bg-bg-selected border-border-muted'}`} onPress={() => setColorScheme('system')}>
        <Text className="text-sm font-medium">System</Text>
      </Pressable>
    </View>
  );
}
```

**Valori `setColorScheme`**: `'light'`, `'dark'`, `'system'`.

## Persistenza preferenza utente

```bash
npx expo install @react-native-async-storage/async-storage
```

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';
import { useColorScheme } from 'nativewind';
import { useEffect, useState } from 'react';

const THEME_KEY = 'user-theme-preference';

export function usePersistedTheme() {
  const { colorScheme, setColorScheme } = useColorScheme();
  const [hydrated, setHydrated] = useState(false);

  useEffect(() => {
    AsyncStorage.getItem(THEME_KEY).then(saved => {
      if (saved) setColorScheme(saved as 'light' | 'dark' | 'system');
      setHydrated(true);
    });
  }, [setColorScheme]);

  const setTheme = (theme: 'light' | 'dark' | 'system') => {
    setColorScheme(theme);
    AsyncStorage.setItem(THEME_KEY, theme);
  };

  return { colorScheme, setTheme, hydrated };
}
```

## Convivenza con `ThemeProvider` di expo-router

`app/_layout.tsx` usa `ThemeProvider` di expo-router per Navigation. Non conflitta con NativeWind:
- Expo Router: colori `colors.background`, `colors.text` per Navigation components
- NativeWind: `darkMode: 'class'` + `useColorScheme()` per `className` `dark:` e `colorScheme.set()`

**Best practice**: lascia entrambi. Se migri componenti Navigation a `className`, puoi rimuovere `ThemeProvider` expo-router.

## Colori a runtime (senza className)

```tsx
import { colorTokens } from '@/constants/color-tokens';

<ActivityIndicator size="large" color={colorTokens.accentGold} />
<StatusBar backgroundColor={colorTokens.bgBase} barStyle={isDark ? 'light-content' : 'dark-content'} />
```

`src/constants/color-tokens.ts` (shared con tailwind.config.js):
```ts
export const colorTokens = {
  bgBase: '#0D0D0D', bgElevated: '#1A1A1A', accentGold: '#FFD700',
  textPrimary: '#FFFFFF', textSecondary: '#B0B4BA', borderMuted: '#34373B',
} as const;
```

## Checklist theming

- [ ] `darkMode: 'class'` in `tailwind.config.js`
- [ ] CSS variables in `:root` (dark-first) + `.light` override in `global.css`
- [ ] `theme.extend.colors` mappa `rgb(var(--x) / <alpha-value>)`
- [ ] `useColorScheme` importato da `nativewind` per toggle
- [ ] StatusBar sincronizzato con `colorScheme`
- [ ] Token spacing/radius/font mappati se usati
- [ ] File `color-tokens.ts` shared per runtime non-className
- [ ] Test: toggle Light/Dark/System + restart app (persistenza) + system preference change
};
```

**Uso nei componenti**:
```tsx
<View className="bg-bg-base flex-1" />
<View className="bg-bg-elevated/50 border border-border-muted rounded-xl p-4px" />
<Text className="text-text-primary font-display text-20px" />
<Text className="text-text-secondary text-14px" />
<Pressable className="bg-accent-gold text-black px-4px py-2px rounded-lg" />
<View className="bg-accent-gold/10 border border-accent-gold/20" />
```

## Runtime theming con `vars()`

```tsx
import { vars } from 'nativewind';

const leagueThemes = {
  classic: vars({ '--color-accent-gold': '255 215 0', '--color-accent-gold-muted': '176 180 186' }),
  darkRed: vars({ '--color-accent-gold': '220 20 60', '--color-accent-gold-muted': '180 100 120' }),
  ocean: vars({ '--color-accent-gold': '0 180 216', '--color-accent-gold-muted': '100 180 190' }),
};

function ThemeProvider({ children, theme = 'classic' }) {
  return <View style={leagueThemes[theme]}>{children}</View>;
}

<ThemeProvider theme="darkRed"><LeagueScreen /></ThemeProvider>
```

`vars()` restituisce un oggetto style applicabile a qualsiasi `View`. Le classi Tailwind che usano `rgb(var(--x) / ...)` reagiscono automaticamente.