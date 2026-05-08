This page describes the context provider and setup helpers.

## WebAppProvider

`WebAppProvider` exposes the Telegram WebApp instance through React context.

```tsx
import { WebAppProvider } from "@iamlittleboring/tg-webapp-tools";

export const Root = () => (
    <WebAppProvider>
        <App />
    </WebAppProvider>
);
```

By default, the provider reads:

```ts
window.Telegram.WebApp
```

If Telegram is unavailable, the context value is `null`.

## Custom WebApp Instance

You can pass a custom instance:

```tsx
<WebAppProvider webApp={mockWebApp}>
    <App />
</WebAppProvider>
```

This is useful for:

- tests;
- Storybook;
- local previews;
- custom Telegram WebApp mocks;
- environments where `window.Telegram.WebApp` is injected manually.

## useWebApp

`useWebApp()` returns the current WebApp instance or `null`.

```tsx
import { useWebApp } from "@iamlittleboring/tg-webapp-tools";

const Debug = () => {
    const webApp = useWebApp();

    return <pre>{JSON.stringify(webApp?.version, null, 2)}</pre>;
};
```

Use `useWebApp()` when you need direct access to a Telegram method that is not wrapped by this package yet.

## SetupWebApp

`SetupWebApp` synchronizes Telegram UI colors:

```tsx
import { SetupWebApp } from "@iamlittleboring/tg-webapp-tools";

<SetupWebApp
    backgroundColor="bg_color"
    headerColor="bg_color"
    bottomBarColor="secondary_bg_color"
/>;
```

Props:

| Prop | Type |
| --- | --- |
| `backgroundColor` | `"bg_color" \| "secondary_bg_color" \| #hex` |
| `headerColor` | `"bg_color" \| "secondary_bg_color" \| #hex` |
| `bottomBarColor` | `"bg_color" \| "secondary_bg_color" \| #hex` |

## Recommended Layout

Keep provider setup near the application root and Telegram UI setup near the main app shell:

```tsx
const AppShell = () => (
    <>
        <SetupWebApp
            backgroundColor="bg_color"
            headerColor="bg_color"
            bottomBarColor="secondary_bg_color"
        />
        <Routes />
    </>
);
```

Next: [Components](Components)

