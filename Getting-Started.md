This page explains how to install `tg-webapp-tools` and connect it to a React Telegram Mini App.

## Installation

Install the package and Telegram SDK:

```bash
npm install @iamlittleboring/tg-webapp-tools @twa-dev/sdk
```

## Telegram Environment
Add this to your HTML file

```
<script src="https://telegram.org/js/telegram-web-app.js?62"></script>
```

## Root Setup

Wrap the application with `WebAppProvider` near the React root:

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { WebAppProvider } from "@iamlittleboring/tg-webapp-tools";
import { App } from "./App";

ReactDOM.createRoot(document.getElementById("root")!).render(
    <WebAppProvider>
        <App />
    </WebAppProvider>
);
```

## Mark the App as Ready

Telegram recommends calling `ready()` after the first meaningful UI render.

```tsx
import React from "react";
import { useReady } from "@iamlittleboring/tg-webapp-tools";

export const App = () => {
    const ready = useReady();

    React.useEffect(() => {
        ready();
    }, [ready]);

    return <main>Loaded</main>;
};
```

## Configure Telegram UI Colors

Use `SetupWebApp` to set Telegram background, header, and bottom bar colors:

```tsx
import { SetupWebApp } from "@iamlittleboring/tg-webapp-tools";

export const TelegramChrome = () => (
    <SetupWebApp
        backgroundColor="bg_color"
        headerColor="bg_color"
        bottomBarColor="secondary_bg_color"
    />
);
```

Supported values:

- `bg_color`
- `secondary_bg_color`
- any hex color such as `#ffffff`

## Recommended Bootstrap

```tsx
import React from "react";
import {
    SetupWebApp,
    WebAppProvider,
    useExpand,
    useReady,
} from "@iamlittleboring/tg-webapp-tools";

const AppContent = () => {
    const ready = useReady();
    const expand = useExpand();

    React.useEffect(() => {
        ready();
        expand();
    }, [expand, ready]);

    return (
        <>
            <SetupWebApp
                backgroundColor="bg_color"
                headerColor="bg_color"
                bottomBarColor="secondary_bg_color"
            />
            <main>Your Mini App</main>
        </>
    );
};

export const App = () => (
    <WebAppProvider>
        <AppContent />
    </WebAppProvider>
);
```

Continue with [Provider and Setup](Provider-and-Setup), or jump to [Examples](Examples).

