# Setup & Config — NativeWind v4

## Installazione verificata (già presente nel repo)

```bash
npx expo install nativewind@4.2.7 tailwindcss@3.4.17
# Configura babel, metro, global.css, tailwind.config.js, nativewind-env.d.ts
```

File generati/modificati (vedi `SKILL.md` §2 per contenuto atteso):
- `babel.config.js` → `nativewind/babel` + `jsxImportSource: 'nativewind'`
- `metro.config.js` → `withNativeWind(config, { input: './src/global.css' })`
- `src/global.css` → `@tailwind base; @tailwind components; @tailwind utilities;`
- `tailwind.config.js` → `content`, `presets: [require('nativewind/preset')]`, `theme.extend`
- `nativewind-env.d.ts` → `/// <reference types="nativewind/types" />`
- `app.json` → `"userInterfaceStyle": "automatic"`

## Verifica installazione

**Build-time** (Tailwind CLI):
```bash
npx tailwindcss --input ./src/global.css --output /tmp/out.css
# Nessun errore = compilazione OK
```

**Runtime** (NativeWind):
```tsx
import { verifyInstallation } from 'nativewind';
export default function App() {
  verifyInstallation(); // Solo dentro componente, non global scope
  return <Root />;
}
```

**Debug mode**:
```bash
DEBUG=nativewind npx expo start --clear
# Output verboso su risoluzione classi, cache, metro
```

## `darkMode` — scelta progettuale

| Valore | Comportamento | Quando usare |
|---|---|---|
| `'media'` (default) | Solo `prefers-color-scheme` / `Appearance` — **niente toggle manuale** | App che non offrirà mai Light/Dark/System nell'UI |
| `'class'` | Cerca `.dark` su ancestor (o `html`/`body` web). **Abilita `setColorScheme()`** | **Scelta Fantascimmiapp** — default = sistema, toggle disponibile quando serve |

**Nel repo**: `tailwind.config.js` **non ha** `darkMode` → default `media`. Per abilitare il toggle:
```js
// tailwind.config.js
module.exports = {
  darkMode: 'class',
  // ...
};
```
Test dopo modifica: `npx expo start --clear` → toggle manuale + system preference.

## Breakpoints / Responsive (caveat importante)

> **CAUTION** (doc ufficiale): *Nativewind's default theme is not yet designed for native devices and still uses breakpoints that were mostly designed for web.*

Default Tailwind (rimappati su `width` device):
- `sm`: 640px, `md`: 768px, `lg`: 1024px, `xl`: 1280px, `2xl`: 1536px

Su mobile questi breakpoint **quasi mai si attivano** (width < 640). Per design responsive reale:
1. Usa `useWindowDimensions` hook + logica custom, oppure
2. Definisci breakpoint custom in `tailwind.config.js`:
```js
theme: {
  extend: {
    screens: {
      xs: '320px',
      sm: '375px',
      md: '428px',  // iPhone 14 Pro width
      lg: '768px',  // tablet
    },
  },
}
```
3. Oppure: `native:` / `web:` modifiers per differenziare piattaforma.

## Helper theme (da `nativewind/theme`)

Importa in `tailwind.config.js` (CommonJS):
```js
const { platformSelect, platformColor, hairlineWidth, pixelRatio, pixelRatioSelect, fontScale, fontScaleSelect, getPixelSizeForLayoutSize, roundToNearestPixel } = require('nativewind/theme');
```

| Helper | Uso | Esempio |
|---|---|---|
| `platformSelect({ios, android, default, web})` | Valori per piattaforma | `color: platformSelect({ios: 'red', android: 'blue', default: 'green'})` |
| `platformColor('systemRed')` | System color nativo (iOS/Android) | `platformSelect({ios: platformColor('systemRed'), android: platformColor('?android:colorError')})` |
| `hairlineWidth()` | `StyleSheet.hairlineWidth` | `borderWidth: { hairline: hairlineWidth() }` |
| `pixelRatio(n?)` | `PixelRatio.get() * n` | `borderWidth: { '2': pixelRatio(2) }` |
| `pixelRatioSelect({2: 1, default: hairlineWidth()})` | Condizionale su pixel ratio | `borderWidth: pixelRatioSelect({2: 1, default: hairlineWidth()})` |
| `fontScale(n?)` | `PixelRatio.getFontScale() * n` | `fontSize: { custom: fontScale(2) }` |
| `fontScaleSelect({2: 14, default: 16})` | Condizionale su font scale | `fontSize: fontScaleSelect({2: 14, default: 16})` |
| `getPixelSizeForLayoutSize(n)` | `PixelRatio.getPixelSizeForLayoutSize()` | `size: { custom: getPixelSizeForLayoutSize(2) }` |
| `roundToNearestPixel(n)` | `PixelRatio.roundToNearestPixel()` | `size: { custom: roundToNearestPixel(8.4) }` |

## Opzioni Metro (`metro.config.js`)

```js
withNativeWind(config, {
  input: './src/global.css',        // required: entry CSS
  projectRoot: process.cwd(),       // default
  outputDir: 'node_modules/.cache/nativewind', // default
  configFile: 'tailwind.config.js', // default
  cliCommand: 'node node_modules/tailwind/lib/cli.js', // default
  browserslist: 'last 1 versions',  // default
  browserslistEnv: 'native',        // default: 'native' per RN, 'web' per web
  hotServerOptions: { port: <next-available> }, // default
});
```

## Note Web

- `browserslistEnv: 'web'` per build web (auto con `expo export:web`)
- `rem` = 16px su web, 14 su native (già gestito da NativeWind)
- `prefers-color-scheme` media query usata per `darkMode: 'media'`
- `global.css` processato da Tailwind CLI + autoprefixer (browserslist)

## Troubleshooting rapido

| Sintomo | Controllo |
|---|---|
| Classi non applicate | `npx tailwindcss --input ./src/global.css --output /tmp/out.css` → cerca classe in output |
| Cache stale | `npx expo start --clear` / `rm -rf .expo node_modules/.cache/nativewind` |
| `verifyInstallation` fallisce | Babel/metro config, `jsxImportSource`, `global.css` path |
| TypeScript error `className` | `nativewind-env.d.ts` presente? `/// <reference types="nativewind/types" />` |
| Dark mode non toggle | `darkMode: 'class'` in tailwind.config? `useColorScheme` da `nativewind`? |