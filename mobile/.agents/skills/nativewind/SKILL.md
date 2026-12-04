---
name: nativewind
description: Style screens and components with NativeWind v4 / Tailwind classes in this Expo app — className, design tokens, dark mode, platform & responsive variants, and migrating off StyleSheet. Use when writing or restyling UI, adding theme colors, or wiring dark mode.
license: MIT
compatibility: NativeWind 4.2.7 (Tailwind CSS 3.4) on Expo SDK 58 / React Native 0.88.
---

# NativeWind — Fantascimmiapp conventions

> **Versione SDK**: Expo 58 (React Native 0.88, React 19.3). Le API cambiano ogni major release — consulta sempre `https://www.nativewind.dev/llms.txt` (index) o le singole pagine `.mdx` su `https://www.nativewind.dev/docs/...` prima di scrivere codice.

## 1. Versioni e fonte di verità

| Pacchetto | Versione | Verifica |
|---|---|---|
| `nativewind` | 4.2.7 | `npm ls nativewind` |
| `tailwindcss` | 3.4.17 | `npm ls tailwindcss` |
| Expo / RN | 58 / 0.88.1 | `package.json` |

**Documentazione ufficiale** (v4.2.7):
- Index: `https://www.nativewind.dev/llms.txt`
- Guide chiave: `themes.mdx`, `dark-mode.mdx`, `quirks.mdx`, `differences.mdx`, `style-specificity.mdx`, `custom-components.mdx`, `third-party-components.mdx`, `use-color-scheme.mdx`, `configuration.mdx`, `colors.mdx`, `responsive-design.mdx`, `typescript.mdx`, `troubleshooting.mdx`

**Regola**: non fidarti della memoria. Se non sei sicuro, cerca nel codice esistente o apri la pagina `.mdx` corrispondente.

## 2. Setup verificato nel repo (non modificare a meno di buoni motivi)

I seguenti file sono **già corretti** per Expo 58 + NativeWind 4.2.7:

| File | Contenuto chiave |
|---|---|
| `babel.config.js` | `presets: [['babel-preset-expo', { jsxImportSource: 'nativewind' }], 'nativewind/babel']` |
| `metro.config.js` | `withNativeWind(config, { input: './src/global.css' })` |
| `nativewind-env.d.ts` | `/// <reference types="nativewind/types" />` |
| `tailwind.config.js` | `content: ['./src/**/*.{js,jsx,ts,tsx}']`, `presets: [require('nativewind/preset')]`, `theme: { extend: {} }` |
| `app.json` | `"userInterfaceStyle": "automatic"` — **richiesto** per dark mode automatico |

**Verifica rapida build-time**:
```bash
npx tailwindcss --input ./src/global.css --output /tmp/out.css
# Se genera CSS senza errori, Tailwind compila correttamente
```

**Verifica runtime** (utile per debug):
```tsx
import { verifyInstallation } from 'nativewind';
export default function App() { verifyInstallation(); return <Root />; }
```
Oppure: `DEBUG=nativewind npx expo start --clear`

## 3. Convenzione di stile target (per il nuovo codice)

| Aspetto | Regola |
|---|---|
| **API** | `className` su componenti React Native core (`View`, `Text`, `ScrollView`, `FlatList`, `Image`, `Pressable`, `SafeAreaView`, ecc.) |
| **Design token** | CSS variables in `:root` (`--color-*`, `--spacing-*`, `--radius-*`, `--font-*`) mappate in `tailwind.config.js` via `rgb(var(--x) / <alpha-value>)` — consente opacità `/10.. /100`, runtime theming via `vars()`, palette premium centralizzata |
| **Palette premium** | Dark-first: `#0D0D0D` (base), `#1A1A1A` (elevated), `#FFD700` (accent gold), `#B0B4BA` (muted), `#FFFFFF`/`#000000` (testo on dark/light) |
| **Flex** | Sempre `flex-1` + `flex-row`/`flex-col` espliciti (React Native default ≠ web) |
| **Colore su Text** | `text-*` su `<Text>`, **mai** su `<View>` (non cascada su native) |
| **Unità** | `px` nei valori numerici (NativeWind normalizza dp↔px); `rem` = 16 web / 14 native |
| **Modificatori platform** | `ios:`, `android:`, `web:`, `native:` (es. `ios:rounded-full android:rounded-lg`) |
| **Responsive** | Breakpoint Tailwind standard (caveat: default non pensato per mobile — vedi `references/setup-and-config.md#breakpoints`) |
| **Specificità** | `className` < `style` prop < `!important` — per coerenza cross-platform usa `!` quando serve prevalere su inline style (es. third-party) |

**Non usare** `StyleSheet.create` nel nuovo codice, eccetto: animazioni `useAnimatedStyle` (Reanimated), calcoli layout dinamici, o interop con librerie che non accettano `className`.

## 4. Dark mode — strategia scelta

**Config**: `darkMode: 'class'` in `tailwind.config.js` (default `media` **non** consente toggle manuale).

**Perché `class`**: 
- In assenza di `colorScheme.set()`, segue il sistema (identico a `media` perché `app.json` ha `userInterfaceStyle: automatic`)
- Abilita `useColorScheme().setColorScheme('light'|'dark'|'system')` per toggle utente futuro senza toccare la config
- Reversibile: una riga in `tailwind.config.js`, `git revert` secco

**API NativeWind** (import da `nativewind`, **non** `react-native`):
```tsx
import { useColorScheme } from 'nativewind';
// { colorScheme: 'light'|'dark', setColorScheme, toggleColorScheme }
```

⚠️ **Collisione nomi**: `src/hooks/use-color-scheme.ts` ri-esporta `useColorScheme` da `react-native` (restituisce stringa). **Non** importare da lì per il toggle — usa `nativewind`.

**StatusBar**: aggiorna `style` in base a `colorScheme` (light→dark-content, dark→light-content).

Vedi `references/theming-darkmode.md` per implementazione completa (CSS variables, `vars()`, persistenza, convivenza con `ThemeProvider` expo-router).

## 5. Pattern rapidi (senza librerie esterne)

```tsx
// Varianti via record + template literal
const variants = {
  primary: 'bg-amber-500 text-black',
  ghost: 'bg-transparent border border-amber-500 text-amber-500',
};
<Pressable className={`${variants[variant]} px-4 py-2 rounded-lg`} />

// contentContainerClassName per FlatList/ScrollView/SectionList
<FlatList contentContainerClassName="p-4 gap-3" ... />

// Platform modifiers
<View className="ios:shadow-lg android:elevation-4 native:rounded-xl web:rounded-md" />
```

**Quando installare helper** (`clsx` + `tailwind-merge` o `cva`): se le varianti superano 3-4 combinazioni o servono override condizionali complessi.
```bash
npx expo install clsx tailwind-merge
# oppure
npx expo install cva
```

## 6. Anti-pattern (tabella ❌/✅)

| ❌ Non fare | ✅ Invece |
|---|---|
| `text-red-500` su `<View>` | Sposta su `<Text>` o usa `bg-red-500` per sfondo |
| Solo `dark:text-white` (senza light) | Sempre coppia: `text-black dark:text-white` (evita flicker/transition issues) |
| `flex` senza direction | `flex-1 flex-col` o `flex-1 flex-row` esplicito |
| `className` su componenti che non lo passano (`style` prop picked) | `remapProps`/`cssInterop` (vedi `references/migration-and-thirdparty.md`) |
| `useColorScheme` da `react-native` per `setColorScheme` | `useColorScheme` da `nativewind` |
| Hardcode colori in `className` (`bg-[#1A1A1A]`) | Token: `bg-background-elevated` via CSS variable |
| Assumere `rem` = 16 ovunque | `rem` = 14 su native — usa `px` o token spacing per precisione |
| Dimenticare `flex-1` su container scrollabili | `flex-1` + `flex-col` su parent, `min-h-0` se serve |

## 7. Reference files (progressive disclosure)

- `references/setup-and-config.md` — installazione, verifica, `darkMode`, breakpoints, helper theme (`platformSelect`, `platformColor`, `hairlineWidth`, `pixelRatio`, `fontScale`, `roundToNearestPixel`), opzioni Metro, note web
- `references/styling-patterns.md` — `className` core, varianti, specificità/`!important`, rem units, flex defaults, `contentContainerClassName`, `gap`, Reanimated caveat, platform modifiers
- `references/theming-darkmode.md` — palette premium → CSS variables, `rgb(var(--x) / <alpha-value>)`, `vars()` runtime theming, `colorScheme.set()` + persistenza, `StatusBar`, convivenza `ThemeProvider`, colori runtime
- `references/migration-and-thirdparty.md` — mappa legacy (`constants/theme.ts`, `use-theme.ts`, `ThemedText`, `ThemedView`) → target, strategia incrementale, `cssInterop`/`remapProps` per `@expo/ui`, `expo-image`, `FlatList`, typing `custom-components-env.d.ts`, gotcha `use-color-scheme.ts`

## 8. Checklist prima di chiudere un task NativeWind

- [ ] `cd mobile && npx expo lint` verde
- [ ] `cd mobile && npx tsc --noEmit` verde
- [ ] Nuovo codice usa `className` + token (niente `StyleSheet.create` hardcoded)
- [ ] Dark mode: `darkMode: 'class'` in `tailwind.config.js` se modificato, testato toggle manuale + system
- [ ] Niente `console.log`, codice commentato, TODO nel diff
- [ ] `PROJECT_LOG.md` aggiornato (file toccati, decisioni, rischi)
- [ ] Se aggiunto `cssInterop`/`remapProps`: typing in `custom-components-env.d.ts`
- [ ] Se installato `clsx`/`cva`/`tailwind-merge`: `npx expo install` (non npm/yarn)