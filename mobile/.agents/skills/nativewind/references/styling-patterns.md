# Styling Patterns — NativeWind v4

## `className` core (componenti supportati out-of-the-box)

Tutti i componenti React Native core accettano `className`:
`View`, `Text`, `ScrollView`, `FlatList`, `SectionList`, `Image`, `Pressable`, `TouchableOpacity`, `TouchableHighlight`, `SafeAreaView`, `KeyboardAvoidingView`, `Modal`, `ActivityIndicator`, `Switch`, `Slider`, `ProgressView`, `Picker`, `TextInput`, `RefreshControl`, `StatusBar` (via `remapProps`), `ImageBackground`.

**Non supportati nativamente** (vedi `third-party-components.md`): componenti custom che "pickano" props, librerie terze.

## Varianti senza librerie esterne

### Record + template literal (semplice)
```tsx
const buttonVariants = {
  primary: 'bg-amber-500 text-black hover:bg-amber-400',
  secondary: 'bg-gray-800 text-amber-500 border border-amber-500',
  ghost: 'bg-transparent text-amber-500',
} as const;

type ButtonVariant = keyof typeof buttonVariants;

interface ButtonProps {
  variant?: ButtonVariant;
  className?: string;
  children: React.ReactNode;
  onPress: () => void;
}

export function Button({ variant = 'primary', className, children, onPress }: ButtonProps) {
  return (
    <Pressable
      className={`${buttonVariants[variant]} px-4 py-2 rounded-lg flex-1 ${className ?? ''}`}
      onPress={onPress}
    >
      <Text className="font-medium text-center">{children}</Text>
    </Pressable>
  );
}
```

## `clsx` + `tailwind-merge` (quando serve)
```bash
npx expo install clsx tailwind-merge
```
```tsx
import { clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

const cn = (...inputs: Parameters<typeof clsx>) => twMerge(clsx(inputs));

<Pressable className={cn(buttonVariants[variant], 'px-4 py-2 rounded-lg', className, isDisabled && 'opacity-50')} />
```

## `cva` (Class Variance Authority) — pattern più strutturato
```bash
npx expo install cva
```
```tsx
import { cva, type VariantProps } from 'cva';

const button = cva('px-4 py-2 rounded-lg font-medium flex-1', {
  variants: {
    variant: {
      primary: 'bg-amber-500 text-black',
      secondary: 'bg-gray-800 text-amber-500 border border-amber-500',
      ghost: 'bg-transparent text-amber-500',
    },
    size: {
      sm: 'px-3 py-1.5 text-sm',
      md: 'px-4 py-2 text-base',
      lg: 'px-6 py-3 text-lg',
    },
  },
  defaultVariants: { variant: 'primary', size: 'md' },
});

type ButtonProps = VariantProps<typeof button> & { children: React.ReactNode; onPress: () => void };

export function Button({ variant, size, className, children, onPress }: ButtonProps) {
  return (
    <Pressable className={button({ variant, size, className })} onPress={onPress}>
      <Text className="text-center">{children}</Text>
    </Pressable>
  );
}
```

**Scegli**: record+template per <4 varianti; `clsx`+`tailwind-merge` per override condizionali; `cva` per design system con API tipata.

## Specificità & `!important`

Ordine (più alto vince):
1. `!utility` (es. `!text-red-500`)
2. Inline `style` prop / remapped styles (right-to-left)
3. `className` (CSS specificity standard)

```tsx
// Native: red, Web: black (inline style vince su web)
<Text className="text-red-500" style={{ color: 'black' }} />

// Entrambi red (!important forza specificità CSS)
<Text className="!text-red-500" style={{ color: 'black' }} />
```

**Regola**: usa `!` solo per:
- Prevalere su inline style di third-party (`cssInterop`/`remapProps`)
- Override temporanei durante migrazione
- Mai come default — indica conflitto di architettura

## Flex defaults — sempre espliciti

| Proprietà | Web default | Native default | Fix |
|---|---|---|---|
| `flexDirection` | `row` | `column` | `flex-row` / `flex-col` sempre |
| `alignContent` | `stretch` | `flex-start` | `content-stretch` / `content-start` se serve |
| `flexShrink` | `1` | `0` | `shrink` / `shrink-0` esplicito |
| `flex` shorthand | `0 1 auto` | solo number | Usa `flex-1` = `flex: 1 1 0%` (cross-platform) |

```tsx
// Container scrollabile tipico
<View className="flex-1 flex-col">
  <ScrollView className="flex-1" contentContainerClassName="flex-1 flex-col p-4px gap-4px">
    {/* content */}
  </ScrollView>
</View>
```

## `contentContainerClassName` (FlatList, ScrollView, SectionList)

Questi componenti hanno **due** style prop: `style` (container) e `contentContainerStyle` (contenuto interno).

```tsx
// ScrollView
<ScrollView className="flex-1" contentContainerClassName="flex-1 flex-col p-4px gap-4px pb-20px">
  {items.map(item => <Item key={item.id} {...item} />)}
</ScrollView>

// FlatList
<FlatList
  className="flex-1"
  contentContainerClassName="flex-1 flex-col p-4px gap-3px pb-16px"
  data={data}
  renderItem={({ item }) => <Item {...item} />}
  keyExtractor={item => item.id}
  ListHeaderComponent={<Header />}
  ListFooterComponent={<Footer />}
/>

// SectionList
<SectionList
  contentContainerClassName="p-4px gap-4px"
  sections={sections}
  renderItem={({ item }) => <Item {...item} />}
  renderSectionHeader={({ section }) => <Text className="font-bold text-amber-500">{section.title}</Text>}
/>
```

**Nota**: `ListHeaderComponent`/`ListFooterComponent` ricevono `style` prop — per className serve `remapProps` o wrapper.

## `gap` — funziona su flex/grid

```tsx
<View className="flex-row gap-4px">        // horizontal gap
<View className="flex-col gap-3px">        // vertical gap
<View className="flex-row gap-x-4px gap-y-2px"> // directional (Tailwind 3.4+)
```

## Platform modifiers

```tsx
// Per piattaforma specifica
<View className="ios:shadow-lg android:elevation-4" />
<Text className="ios:font-medium android:font-normal web:font-sans" />

// Native (iOS + Android + altri non-web)
<View className="native:rounded-xl web:rounded-md" />

// Web only
<View className="web:hover:bg-amber-500/10" />

// Combinati
<View className="ios:rounded-t-xl android:rounded-t-lg web:rounded-t-md native:shadow-md" />
```

**Modificatori supportati**: `ios:`, `android:`, `web:`, `windows:`, `osx:`, `native:` (tutto tranne web).

## Reanimated caveat

`useAnimatedStyle` **non accetta `className`** — restituisce oggetto style per `animatedProps` o `style` prop.

```tsx
import { useAnimatedStyle, withTiming } from 'react-native-reanimated';

const animatedStyle = useAnimatedStyle(() => ({
  opacity: withTiming(1),
  transform: [{ translateY: withTiming(0) }],
}));

// ❌ Non funziona: <Animated.View className="..." />
// ✅ Funziona:
<Animated.View style={animatedStyle} className="flex-1 bg-black" />
// Ma: className applicato PRIMA, animatedStyle DOPO (specificità: animatedStyle > className)
```

Per animare valori Tailwind: usa CSS variables + `vars()` + anima la variable, o calcola valori in JS.

## Pattern comune: Card premium dark

```tsx
const card = 'bg-background-elevated border border-border-muted rounded-xl p-4px';

<View className={card}>
  <Text className="text-text-primary font-medium text-18px">Titolo</Text>
  <Text className="text-text-secondary text-14px mt-2px">Descrizione</Text>
</View>
```

Token mappati in `tailwind.config.js` via CSS variables (vedi `theming-darkmode.md`).

## Units: `rem`, `px`, `dp`

| Unità | Web | Native | Note |
|---|---|---|---|
| `rem` | 16px | 14px | Base font size diversa — evita per spacing/layout |
| `px` | 1px | 1dp | NativeWind normalizza — **usa `px` per spacing, sizing, border** |
| Numerico (senza unità) | ❌ | ❌ | Tailwind richiede unità — `4` → errore, `4px` → ok |

```tsx
// Spacing
className="p-4px"        // 4dp native, 4px web
className="gap-2px"      // gap funziona su flex/grid
className="w-320px"      // width esplicita

// Border
className="border-2px border-amber-500"
className="rounded-8px"  // border-radius

// Font size (se non usi token)
className="text-16px"    // 16px entrambi (non rem)
```