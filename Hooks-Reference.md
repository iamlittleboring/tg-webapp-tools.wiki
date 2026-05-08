This page documents hook return values and usage patterns.

For a shorter categorized list, see [Hooks Overview](Hooks-Overview).

## useWebApp

Returns the current Telegram WebApp instance or `null`.

```tsx
const webApp = useWebApp();
```

Use this for direct access to Telegram APIs.

## useWebAppEvent

Subscribes to a Telegram WebApp event and unsubscribes on cleanup.

```tsx
useWebAppEvent("viewportChanged", (event) => {
    console.log(event);
});
```

Signature:

```ts
useWebAppEvent<T extends EventNames>(
    eventName: T,
    callback?: (params: EventParams[T]) => unknown
): void
```

## Lifecycle Hooks

### useReady

```tsx
const ready = useReady();
ready();
```

Calls `webApp.ready()`.

### useClose

```tsx
const close = useClose();
close();
```

Calls `webApp.close()`.

### useExpand

```tsx
const expand = useExpand();
expand();
```

Calls `webApp.expand()`.

### useFullscreen

```tsx
const fullscreen = useFullscreen();

fullscreen.request();
fullscreen.exit();
```

Returns:

```ts
{
    request: () => void | undefined;
    exit: () => void | undefined;
}
```

### useOrientationLock

```tsx
const orientation = useOrientationLock();

orientation.lock();
orientation.unlock();
```

### useVerticalSwipes

```tsx
const swipes = useVerticalSwipes();

swipes.enable();
swipes.disable();
swipes.setEnabled(false);
```

### useClosingConfirmation

```tsx
const confirmation = useClosingConfirmation();

confirmation.enable();
confirmation.disable();
confirmation.setEnabled(true);
```

## Data Hooks

### useInitData

```tsx
const { raw, unsafe } = useInitData();
```

Returns:

```ts
{
    raw: string;
    unsafe: WebAppInitData | null;
}
```

Important: validate `raw` init data on the backend before trusting user identity.

### useViewport

```tsx
const viewport = useViewport();
```

Returns:

```ts
{
    isExpanded: boolean;
    height: number;
    stableHeight: number;
}
```

### useThemeParams

```tsx
const theme = useThemeParams();
```

Returns Telegram theme params or `null`.

### useSafeAreaInsets

```tsx
const { safeAreaInset, contentSafeAreaInset } = useSafeAreaInsets();
```

Returns:

```ts
{
    safeAreaInset: SafeAreaInset | null;
    contentSafeAreaInset: SafeAreaInset | null;
}
```

## UI Hooks

### useShowAlert

```tsx
const showAlert = useShowAlert();

showAlert("Saved");
```

Signature:

```ts
(message: string, callback?: () => unknown) => void | undefined
```

### useShowConfirm

```tsx
const showConfirm = useShowConfirm();

showConfirm("Delete item?", (confirmed) => {
    if (confirmed) {
        deleteItem();
    }
});
```

### useShowPopup

```tsx
const showPopup = useShowPopup();

showPopup(
    {
        title: "Choose action",
        message: "What do you want to do?",
        buttons: [
            { id: "save", type: "default", text: "Save" },
            { id: "cancel", type: "cancel" },
        ],
    },
    (buttonId) => {
        console.log(buttonId);
    }
);
```

### useScanQrPopup

```tsx
const qr = useScanQrPopup();

qr.show({ text: "Scan QR code" }, (text) => {
    console.log(text);
    qr.close();
    return true;
});
```

Returns:

```ts
{
    show: (params: ScanQrPopupParams, callback?: (text: string) => void | true) => void | undefined;
    close: () => void | undefined;
}
```

### useReadTextFromClipboard

```tsx
const readClipboard = useReadTextFromClipboard();

readClipboard((text) => {
    console.log(text);
});
```

## Navigation, Payments, and Sharing

### useOpenLink

```tsx
const openLink = useOpenLink();

openLink("https://example.com", true);
```

### useOpenTelegramLink

```tsx
const openTelegramLink = useOpenTelegramLink();

openTelegramLink("https://t.me/example");
```

### useOpenInvoice

```tsx
const openInvoice = useOpenInvoice();

openInvoice(invoiceUrl, (status) => {
    console.log(status);
});
```

### useSendData

```tsx
const sendData = useSendData();

sendData(JSON.stringify({ action: "checkout", orderId }));
```

Prefer strings or JSON-serialized payloads for predictable bot handling.

### useShareToStory

```tsx
const shareToStory = useShareToStory();

shareToStory("https://example.com/image.png", {
    text: "Check this Mini App",
});
```

### useShareMessage

```tsx
const shareMessage = useShareMessage();

shareMessage(messageId, (isSent) => {
    console.log(isSent);
});
```

### useSwitchInlineQuery

```tsx
const switchInlineQuery = useSwitchInlineQuery();

switchInlineQuery("hello", ["users", "groups"]);
```

Supported chat types:

- `users`
- `bots`
- `groups`
- `channels`

## Permissions and Home Screen

### useRequestContact

```tsx
const requestContact = useRequestContact();

requestContact((access, response) => {
    console.log({ access, response });
});
```

### useRequestWriteAccess

```tsx
const requestWriteAccess = useRequestWriteAccess();

requestWriteAccess((access) => {
    console.log(access);
});
```

### useRequestEmojiStatusAccess

```tsx
const requestEmojiStatusAccess = useRequestEmojiStatusAccess();

requestEmojiStatusAccess((isGranted) => {
    console.log(isGranted);
});
```

### useSetEmojiStatus

```tsx
const setEmojiStatus = useSetEmojiStatus();

setEmojiStatus("emoji-id", 3600, (isSet) => {
    console.log(isSet);
});
```

### useAddToHomeScreen

```tsx
const addToHomeScreen = useAddToHomeScreen();

addToHomeScreen();
```

### useHomeScreen

```tsx
const homeScreen = useHomeScreen();

homeScreen.add();
homeScreen.checkStatus((status) => {
    console.log(status);
});
```

## Haptic Feedback

```tsx
const haptic = useHaptic();

haptic.impact.light();
haptic.impact.medium();
haptic.impact.heavy();
haptic.impact.rigid();
haptic.impact.soft();

haptic.notification.success();
haptic.notification.warning();
haptic.notification.error();

haptic.selection();
```

## Cloud Storage

`useCloudStorage()` wraps Telegram Cloud Storage callbacks into promises.

```tsx
const cloudStorage = useCloudStorage();

const result = await cloudStorage.getItem("settings");

if (result.error) {
    console.error(result.error);
} else {
    console.log(result.data);
}
```

Methods:

| Method | Returns |
| --- | --- |
| `getItem(key)` | `Promise<{ data: string \| null; error: Error \| null }>` |
| `setItem(key, value)` | `Promise<{ data: boolean \| null; error: Error \| null }>` |
| `getKeys()` | `Promise<{ data: string[] \| null; error: Error \| null }>` |
| `getItems(keys)` | `Promise<{ data: Record<string, string> \| null; error: Error \| null }>` |
| `removeItem(key)` | `Promise<{ data: boolean \| null; error: Error \| null }>` |
| `removeItems(keys)` | `Promise<{ data: boolean \| null; error: Error \| null }>` |

If Cloud Storage is unavailable, methods resolve with `data: null` and an `Error`.

## Device Managers

### useBiometricManager

Returns:

- `biometricManager`
- `init(callback?)`
- `requestAccess(params, callback?)`
- `authenticate(params, callback?)`
- `updateToken(token, callback?)`
- `openSettings()`

### useLocationManager

Returns:

- `locationManager`
- `init(callback?)`
- `getLocation(callback)`
- `openSettings()`

### useAccelerometer

Returns:

- `accelerometer`
- `start(params, callback?)`
- `stop(callback?)`

### useDeviceOrientation

Returns:

- `deviceOrientation`
- `start(params, callback?)`
- `stop(callback?)`

### useGyroscope

Returns:

- `gyroscope`
- `start(params, callback?)`
- `stop(callback?)`

Next: [Examples](Examples)

