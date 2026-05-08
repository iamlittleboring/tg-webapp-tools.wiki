This page describes the project structure and contribution workflow.

## Project Structure

```text
src/
  buttons/      React components for Telegram native buttons
  context/      React context for the WebApp instance
  hooks/        Telegram WebApp hooks
  lib/          Setup helpers
  provider/     WebAppProvider
  utils/        Internal WebApp utilities
dist/           Build output
```

## Package Entry

The package root exports:

- `WebAppProvider`
- all public hooks from `src/hooks`
- button components from `src/buttons`
- `SetupWebApp`

The published package points to:

- `dist/index.js`
- `dist/index.d.ts`

## Scripts

Build the package:

```bash
npm run build
```

Run type checking:

```bash
npm run typecheck
```

Before publishing, `prepublishOnly` runs:

```bash
npm run build
```

## TypeScript

Important TypeScript settings:

- `target`: `ES2018`
- `module`: `ESNext`
- `jsx`: `react-jsx`
- `strict`: `true`
- `declaration`: `true`
- `outDir`: `dist`
- `include`: `src`

## Adding a Hook

1. Create a file in `src/hooks`.
2. Use `useWebApp()` to access Telegram.
3. Use optional chaining for APIs that may not exist in every Telegram client.
4. Wrap returned functions with `useCallback`.
5. Export the hook from `src/hooks/index.ts`.
6. Export it from `src/index.ts` if it should be public.
7. Run `npm run typecheck`.
8. Run `npm run build`.

Example:

```tsx
import { useCallback } from "react";
import useWebApp from "./useWebApp";

const useExampleFeature = () => {
    const webApp = useWebApp();

    return useCallback(() => {
        return webApp?.exampleMethod?.();
    }, [webApp]);
};

export default useExampleFeature;
```

## Adding a Native Button Component

1. Create the component in `src/buttons`.
2. Read the Telegram button through `useWebApp()`.
3. Configure button params in an effect.
4. Register click handlers in a separate effect.
5. Clean up on unmount with `hide()` and `offClick()`.
6. Export from `src/buttons/index.ts`.
7. Export from `src/index.ts`.

## Documentation Updates

When public API changes:

- update `README.md`;
- update the relevant wiki page;
- update examples if the usage pattern changed;
- mention compatibility or SSR behavior when it matters.

Next: [Release Checklist](Release-Checklist)

