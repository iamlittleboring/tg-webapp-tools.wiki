Welcome to the `tg-webapp-tools` wiki.

`tg-webapp-tools` is a React and TypeScript helper library for Telegram Mini Apps. It wraps the Telegram WebApp API in React context, hooks, and native button components, so Mini App code can stay compact, typed, and React-friendly.

## What This Package Provides

- `WebAppProvider` for exposing the Telegram WebApp instance through React context.
- Native Telegram button components: `MainButton`, `SecondaryButton`, `BackButton`, and `SettingsButton`.
- Hooks for common Telegram WebApp actions such as `ready`, `close`, `expand`, popups, haptics, links, invoices, sharing, and QR scanning.
- Hooks for Telegram state such as init data, viewport, theme params, and safe area insets.
- Hooks for optional native capabilities such as Cloud Storage, biometrics, location, accelerometer, gyroscope, and device orientation.
- SSR-safe behavior when Telegram WebApp is not available.

## Repository

- GitHub repository: [@iamlittleboring/tg-webapp-tools](https://github.com/iamlittleboring/tg-webapp-tools)
- npm package: [@iamlittleboring/tg-webapp-tools](https://www.npmjs.com/package/@iamlittleboring/tg-webapp-tools)

## Wiki Pages

- [Getting Started](Getting-Started)
- [Provider and Setup](Provider-and-Setup)
- [Components](Components)
- [Hooks Overview](Hooks-Overview)
- [Hooks Reference](Hooks-Reference)
- [Examples](Examples)
- [SSR and Compatibility](SSR-and-Compatibility)
- [Development](Development)
- [Release Checklist](Release-Checklist)

## Minimal Example

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import {
    SetupWebApp,
    WebAppProvider,
    useReady,
} from "@iamlittleboring/tg-webapp-tools";

const App = () => {
    const ready = useReady();

    React.useEffect(() => {
        ready();
    }, [ready]);

    return (
        <>
            <SetupWebApp
                backgroundColor="bg_color"
                headerColor="bg_color"
                bottomBarColor="secondary_bg_color"
            />
            <main>Telegram Mini App</main>
        </>
    );
};

ReactDOM.createRoot(document.getElementById("root")!).render(
    <WebAppProvider>
        <App />
    </WebAppProvider>
);
```

Next: [Getting Started](Getting-Started)

