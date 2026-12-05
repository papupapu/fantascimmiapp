# CODEMAP — Fantascimmiapp

Paths relative to repo root. **Hint, not proof**: open the file before stating values or that something is missing. Rules and constraints: `AGENTS.md`. Feature folders are documented by their own `CLAUDE.md` (to be added when a feature grows).

---

## mobile/ — Expo 58 (React Native 0.88, React 19.3)

### Entry points

| Path | Role |
|------|------|
| `mobile/app.json` | Expo config (name, scheme, plugins, updates) |
| `mobile/src/app/_layout.tsx` | Root layout (providers, stack, tabs) |
| `mobile/src/app/index.tsx` | Home screen (route `/`) |
| `mobile/src/app/explore.tsx` | Explore screen (route `/explore`) |
| `mobile/src/components/app-tabs.tsx` | Bottom tabs navigator (native) |
| `mobile/src/components/app-tabs.web.tsx` | Bottom tabs navigator (web fallback) |

### UI primitives & theming

| Path | Role |
|------|------|
| `mobile/src/components/themed-text.tsx` | Text with theme-aware colors (legacy, to migrate to NativeWind) |
| `mobile/src/components/themed-view.tsx` | View with theme-aware background (legacy, to migrate) |
| `mobile/src/components/hint-row.tsx` | Hint row component |
| `mobile/src/components/external-link.tsx` | External link opener |
| `mobile/src/components/animated-icon.tsx` | Animated icon (native) |
| `mobile/src/components/animated-icon.web.tsx` | Animated icon (web) |
| `mobile/src/components/animated-icon.module.css` | CSS module for web animated icon |
| `mobile/src/components/web-badge.tsx` | Web-only badge |
| `mobile/src/components/ui/collapsible.tsx` | Collapsible section |
| `mobile/src/global.css` | Global CSS, Tailwind `@import`, CSS variables for design tokens |
| `mobile/src/constants/theme.ts` | Legacy theme constants (colors, spacing) — **to deprecate** |
| `mobile/src/hooks/use-theme.ts` | Legacy theme hook — **to deprecate** |
| `mobile/src/hooks/use-color-scheme.ts` | Legacy color scheme hook (collision with NativeWind) — **rename** |
| `mobile/src/hooks/use-color-scheme.web.ts` | Web fallback for legacy hook |

### Skills (read these before touching the area)

| Skill | Path | Trigger |
|-------|------|---------|
| expo-router | `mobile/.agents/skills/expo-router/` | Routes, navigation, typed routes, tabs/stack |
| nativewind | `mobile/.agents/skills/nativewind/` | Styling, theme, dark mode, CSS variables, migration |
| tanstack-query | `mobile/.agents/skills/tanstack-query/` | Server state, query keys, mutations, optimistic updates |
| zustand | `mobile/.agents/skills/zustand/` | Client state, store patterns, persistence, devtools |
| eas-build | `mobile/.agents/skills/eas-build/` | Build profiles, credentials, OTA, store submit |

---

## api/ — NestJS 12 (TypeScript, Node 22+)

### Entry points

| Path | Role |
|------|------|
| `api/src/main.ts` | Bootstrap, `NestFactory.create(AppModule)`, global pipes/guards, port 3000 |
| `api/src/app.module.ts` | Root module (imports feature modules) |
| `api/src/app.controller.ts` | Root controller (`GET /` → `Hello World!`) |
| `api/src/app.service.ts` | Root service |
| `api/src/app.controller.spec.ts` | Root controller test |

### Structure (to grow)

Feature modules go under `api/src/` — one folder per feature with `controller`, `service`, `module`, `dto`, `entity`, `*.spec.ts`. Prisma schema & migrations will live at `api/prisma/` when configured.

### Skills (read these before touching the area)

| Skill | Path | Trigger |
|-------|------|---------|
| nestjs-base | `api/.agents/skills/nestjs-base/` | NestJS fundamentals, DI, modules |
| nestjs-feature | `api/.agents/skills/nestjs-feature/` | Creating a feature module |
| nestjs-auth | `api/.agents/skills/nestjs-auth/` | JWT, guards, refresh tokens |
| nestjs-data | `api/.agents/skills/nestjs-data/` | Prisma, repositories, transactions |
| nestjs-testing | `api/.agents/skills/nestjs-testing/` | Unit + e2e tests |
| nestjs-production | `api/.agents/skills/nestjs-production/` | Build, logging, observability, deploy |

---

## Shared / Root

| Path | Role |
|------|------|
| `AGENTS.md` | Root agent rules (this file auto-loaded) |
| `PROJECT_LOG.md` | Session diary, roadmap, ADR, risks (§9 update protocol) |
| `CODEMAP.md` | This file — spatial index of the codebase |
| `.editorconfig` | 2 spaces, LF, UTF-8 |
| `.gitignore` | Standard ignores (node_modules, dist, .env.local, etc.) |