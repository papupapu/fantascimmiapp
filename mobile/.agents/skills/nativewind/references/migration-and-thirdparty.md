# Migration & Third-Party — NativeWind v4

## Mappa legacy → target (codice attuale nel repo)

| File legacy | Pattern attuale | Target NativeWind | Priorità |
|---|---|---|---|
| `src/constants/theme.ts` | `Colors.light/dark` + `Spacing` + `Fonts` | CSS variables in `global.css` + `tailwind.config.js` mapping | **Alta** — single source of truth |
| `src/hooks/use-theme.ts` | `useColorScheme` (RN) → `Colors[theme]` | `useColorScheme` (NativeWind) + `className` `dark:` | **Alta** — collisione nomi |
| `src/hooks/use-color-scheme.ts` | Re-exporta `useColorScheme` da `react-native` | **Rimuovere o rinominare** — usa `nativewind` per toggle | **Alta** — breaking se importato per `setColorScheme` |
| `src/components/themed-text.tsx` | `ThemedText` con `type` + `themeColor` + `StyleSheet` | `Text` con `className="text-text-primary font-medium text-16px"` + varianti via `cva`/`clsx` | Media — migrare quando toccato |
| `src/components/themed-view.tsx` | `ThemedView` con `type`/`lightColor`/`darkColor` + `StyleSheet` | `View` con `className="bg-bg-elevated dark:bg-bg-base"` | Media — migrare quando toccato |
| `src/app/index.tsx` | `ThemedView`, `ThemedText`, `StyleSheet.create` | `className` + token | Bassa — demo screen |
| `src/components/app-tabs.tsx` | `StyleSheet` + `ThemedView`/`ThemedText` | `className` + token (già usa `@expo/vector-icons`) | Media — core navigation |

## Strategia incrementale (no big bang)

1. **Nuovo codice** = sempre `className` + token (questa skill)
2. **File legacy** = migrare **solo quando li tocchi** per feature/bugfix
3. **Non riscrivere** `themed-text.tsx`/`themed-view.tsx` proattivamente — deprecali con commento `@deprecated` e usa `className` nei nuovi componenti
4. **Costanti** (`theme.ts`, `use-theme.ts`) = migrare a CSS variables + `tailwind.config.js` in un unico PR (single source of truth)

## `cssInterop` / `remapProps` per librerie terze

### Quando serve
- Componente non passa `className` / `...props` (prop "picked")
- Componente ha multiple style prop (`style`, `contentContainerStyle`, `indicatorStyle`, ecc.)
- Componente usa style prop per logica interna (es. `backgroundColor` da `style.color`)

### `remapProps` — casi semplici (FlatList, ScrollView, SectionList)

```tsx
import { remapProps } from 'nativewind';

// Una volta all'entry point (es. src/lib/nativewind-interop.ts)
remapProps(FlatList, {
  className: 'style',
  contentContainerClassName: 'contentContainerStyle',
  indicatorClassName: 'indicatorStyle',
  ListHeaderComponentClassName: 'ListHeaderComponent',
  ListFooterComponentClassName: 'ListFooterComponent',
});

remapProps(ScrollView, {
  className: 'style',
  contentContainerClassName: 'contentContainerStyle',
});

remapProps(SectionList, {
  className: 'style',
  contentContainerClassName: 'contentContainerStyle',
});

// Uso
<FlatList className="flex-1" contentContainerClassName="p-4px gap-3px" ... />
<ScrollView className="flex-1" contentContainerClassName="flex-1 flex-col p-4px" ... />
```

### `cssInterop` — casi complessi (componenti con style prop per logica)

```tsx
import { cssInterop } from 'nativewind';

// Esempio: componente custom che legge style.backgroundColor
cssInterop(CustomComponent, {
  className: 'style',  // className → style prop
  // Se il componente ha prop 'backgroundColor' che vuole color:
  backgroundColorClassName: {
    target: false,  // non passare come prop
    nativeStyleToProps: { backgroundColor: 'backgroundColor' },  // style.backgroundColor → prop.backgroundColor
  },
});

// Uso
<CustomComponent className="bg-bg-elevated" backgroundColorClassName="bg-accent-gold/10" />
```

**Performance**: `cssInterop` ha costo runtime (risolve classi, inietta context, aggiunge handler). Usa solo se `remapProps` non basta.

### Componenti Expo/React Native comuni che servono interop

| Componente | Prop style multiple | Soluzione |
|---|---|---|
| `FlatList` / `SectionList` | `style`, `contentContainerStyle`, `indicatorStyle`, `ListHeaderComponent`, `ListFooterComponent` | `remapProps` |
| `ScrollView` | `style`, `contentContainerStyle` | `remapProps` |
| `StatusBar` | `backgroundColor`, `barStyle` (non style) | `cssInterop` con `nativeStyleToProps` |
| `@expo/ui` components | Variano — controlla source | `remapProps`/`cssInterop` case-by-case |
| `expo-image` | `style`, `contentFit` (non style) | `className` funziona nativamente (passa `...props`) |
| `react-native-reanimated` `Animated.View` | `style` + `animatedProps` | `className` su wrapper, `animatedStyle` su `style` |

### `@expo/ui` — verifica per componente

`@expo/ui` (v58) è basato su React Native core + `pressable`. La maggior parte passa `...props` → `className` funziona out-of-the-box. Se trovi uno che non lo fa, apri issue/PR upstream o `remapProps` locale.

## Typing globale per third-party (`custom-components-env.d.ts`)

Crea `src/custom-components-env.d.ts` (o `nativewind-env.d.ts` esteso):

```ts
/// <reference types="nativewind/types" />

// React Native core extensions
declare module 'react-native' {
  interface ViewProps {
    contentContainerClassName?: string;
    indicatorClassName?: string;
  }
  interface FlatListProps<ItemT> {
    contentContainerClassName?: string;
    indicatorClassName?: string;
    ListHeaderComponentClassName?: string;
    ListFooterComponentClassName?: string;
    columnWrapperClassName?: string;
  }
  interface ScrollViewProps {
    contentContainerClassName?: string;
    indicatorClassName?: string;
  }
  interface SectionListProps<ItemT> {
    contentContainerClassName?: string;
    indicatorClassName?: string;
  }
  interface StatusBarProps {
    backgroundColorClassName?: string;
    barStyleClassName?: string;
  }
}

// Expo Router / Navigation (se migri)
declare module '@react-navigation/native' {
  interface Theme {
    colors: {
      background: string;
      text: string;
      // ... altri colori Navigation
    };
  }
}
```

**Regola**: l'interfaccia deve **matchare esattamente** la dichiarazione originale (incluso `extends`, generics). Copia da `@types/react-native` o source package.

## Gotcha: `src/hooks/use-color-scheme.ts`

Attualmente:
```ts
// src/hooks/use-color-scheme.ts
export { useColorScheme } from 'react-native';  // Ritorna string: 'light' | 'dark' | null
```

**Problema**: `nativewind` esporta `useColorScheme()` che ritorna **oggetto** `{ colorScheme, setColorScheme, toggleColorScheme }`.

**Soluzioni**:
1. **Rinomina** il file legacy → `use-rn-color-scheme.ts` (chiarisce che è RN nativo)
2. **Non usare** `src/hooks/use-color-scheme.ts` per `setColorScheme` — importa da `nativewind`
3. **Deprecare** con commento:
```ts
/**
 * @deprecated Usa `useColorScheme` da 'nativewind' per toggle manuale.
 * Questo hook espone solo la preferenza sistema (stringa) da React Native.
 */
export { useColorScheme } from 'react-native';
```

## Checklist migrazione per task

- [ ] Nuovo componente: `className` + token, niente `StyleSheet.create`
- [ ] Se tocci file legacy: migra a `className` + token, deprecazione commentata
- [ ] Se usi `FlatList`/`ScrollView`/`SectionList`: `remapProps` in `src/lib/nativewind-interop.ts`
- [ ] Se third-party non accetta `className`: `cssInterop` + typing in `custom-components-env.d.ts`
- [ ] `useColorScheme` per toggle → import da `nativewind` (non `src/hooks/use-color-scheme.ts`)
- [ ] `PROJECT_LOG.md` aggiornato con file migrati
- [ ] `npx expo lint && npx tsc --noEmit` verdi