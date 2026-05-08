`tg-webapp-tools` provides React components for Telegram native buttons.

These components render `null`. They do not create DOM buttons. Instead, they configure native Telegram UI and clean it up on unmount.

## MainButton

Configures Telegram `MainButton`.

```tsx
import { MainButton } from "@iamlittleboring/tg-webapp-tools";

export const CheckoutButton = ({ loading }: { loading: boolean }) => (
    <MainButton
        text={loading ? "Processing..." : "Pay"}
        isActive={!loading}
        isVisible
        isProgressVisible={loading}
        onClick={() => {
            console.log("Pay clicked");
        }}
    />
);
```

Props:

| Prop | Type | Default |
| --- | --- | --- |
| `text` | `string` | required |
| `color` | `#${string}` | `undefined` |
| `textColor` | `#${string}` | `undefined` |
| `isActive` | `boolean` | `true` |
| `isVisible` | `boolean` | `true` |
| `isProgressVisible` | `boolean` | `false` |
| `hasShineEffect` | `boolean` | `false` |
| `onClick` | `VoidFunction` | required |

When `isProgressVisible` is true, the component calls `showProgress()` and disables the button.

On unmount, the button is hidden.

## SecondaryButton

Configures Telegram `SecondaryButton`.

```tsx
import { SecondaryButton } from "@iamlittleboring/tg-webapp-tools";

<SecondaryButton
    text="Back"
    position="left"
    isActive
    onClick={handleBack}
/>;
```

Props:

| Prop | Type | Default |
| --- | --- | --- |
| `text` | `string` | required |
| `color` | `#${string}` | `undefined` |
| `textColor` | `#${string}` | `undefined` |
| `position` | `"top" \| "left" \| "bottom" \| "right"` | `undefined` |
| `isActive` | `boolean` | `true` |
| `isVisible` | `boolean` | `true` |
| `isProgressVisible` | `boolean` | `false` |
| `hasShineEffect` | `boolean` | `false` |
| `onClick` | `VoidFunction` | required |

## BackButton

Configures Telegram `BackButton`.

```tsx
import { BackButton } from "@iamlittleboring/tg-webapp-tools";

<BackButton
    isVisible
    onClick={() => {
        navigate(-1);
    }}
/>;
```

Props:

| Prop | Type | Default |
| --- | --- | --- |
| `onClick` | `VoidFunction` | required |
| `isVisible` | `boolean` | `true` |

## SettingsButton

Configures Telegram `SettingsButton`.

```tsx
import { SettingsButton } from "@iamlittleboring/tg-webapp-tools";

<SettingsButton
    isVisible
    onClick={() => {
        openSettings();
    }}
/>;
```

Props:

| Prop | Type | Default |
| --- | --- | --- |
| `onClick` | `VoidFunction` | required |
| `isVisible` | `boolean` | `true` |

## Usage Notes

- Keep `onClick` handlers stable with `useCallback` if the parent component re-renders often.
- Use `isProgressVisible` for async operations.
- Hide native buttons when the current screen should not expose that action.
- Button components are safe outside Telegram because all WebApp access is guarded.

Next: [Hooks Overview](Hooks-Overview)

