# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start            # start Expo dev server (scan QR for Expo Go, or press a/i/w)
npm run android      # start with Android emulator
npm run ios          # start with iOS simulator
npm run web          # start web build
npm run lint         # run ESLint via expo lint
npm run reset-project  # move starter code to app-example/, reset app/ to blank
```

There is no test runner configured yet.

## Architecture

This is a React Native / Expo app using **Expo Router** (file-based routing, entry point `expo-router/entry`). React 19 + React Native New Architecture are enabled, as is the experimental React Compiler.

### Routing

- `app/_layout.tsx` — root Stack navigator; wraps everything in React Navigation's `ThemeProvider` and wires dark/light mode
- `app/(tabs)/` — tab group; `_layout.tsx` defines the `<Tabs>` navigator with `HapticTab` as the tab button component
- `app/modal.tsx` — modal screen accessible from the root stack

### Theming

Color tokens live in `constants/theme.ts` (`Colors` for light/dark palettes, `Fonts` for per-platform font stacks). Components consume them via the `useThemeColor` hook (`hooks/use-theme-color.ts`), which reads the active color scheme from `hooks/use-color-scheme.ts` (with a `.web.ts` platform override).

### Path alias

`@/` maps to the repo root (configured in `tsconfig.json`). Use `@/components/...`, `@/hooks/...`, `@/constants/...` throughout.

### Platform-specific files

Expo resolves `.ios.tsx` / `.web.ts` variants automatically. Example: `components/ui/icon-symbol.ios.tsx` overrides `icon-symbol.tsx` on iOS to use native SF Symbols.
