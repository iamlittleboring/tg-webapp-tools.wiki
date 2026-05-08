# Hooks Reference

This page is a compact reference for hooks exported by `tg-webapp-tools`.

For the full Telegram WebApp API, parameters, callback shapes, event names, and platform behavior, check:

- [Telegram Mini Apps documentation](https://core.telegram.org/bots/webapps#initializing-mini-apps)
- [`@twa-dev/types`](https://github.com/twa-dev/types)

The package uses Telegram WebApp types from `@twa-dev/types`, so the most accurate source for exact TypeScript shapes is that repository.

For a categorized list of hooks, see [Hooks Overview](Hooks-Overview). For practical usage, see [Examples](Examples).

## Base

### useWebApp

Returns the current Telegram WebApp instance or `null`.

```tsx
const webApp = useWebApp();
```

Use this when you need direct access to the Telegram API.

### useWebAppEvent

Subscribes to a Telegram WebApp event and unsubscribes automatically.

```tsx
useWebAppEvent("viewportChanged", (event) => {
    console.log(event);
});
```

Event names and payload types come from `@twa-dev/types`.

## Lifecycle and Window

### useReady

Calls `webApp.ready()`.

```tsx
const ready = useReady();
ready();
```

### useClose

Closes the Mini App.

```tsx
const close = useClose();
close();
```

### useExpand

Expands the Mini App viewport.

```tsx
const expand = useExpand();
expand();
```

### useFullscreen

Requests or exits fullscreen mode.

```tsx
const { request, exit } = useFullscreen();

request();
exit();
```

### useOrientationLock

Locks or unlocks screen orientation.

```tsx
const { lock, unlock } = useOrientationLock();

lock();
unlock();
```

### useVerticalSwipes

Controls Telegram vertical swipes.

```tsx
const { enable, disable, setEnabled } = useVerticalSwipes();

enable();
disable();
setEnabled(false);
```

### useClosingConfirmation

Controls Telegram closing confirmation.

```tsx
const { enable, disable, setEnabled } = useClosingConfirmation();

enable();
disable();
setEnabled(true);
```

## Data and Layout

### useInitData

Returns raw and parsed Telegram init data.

```tsx
const { raw, unsafe } = useInitData();
```

Validate `raw` init data on the backend before trusting user identity or permissions.

### useViewport

Returns viewport state.

```tsx
const { isExpanded, height, stableHeight } = useViewport();
```

### useThemeParams

Returns Telegram theme params or `null`.

```tsx
const theme = useThemeParams();
```

### useSafeAreaInsets

Returns safe area and content safe area insets.

```tsx
const { safeAreaInset, contentSafeAreaInset } = useSafeAreaInsets();
```

## UI

### useShowAlert

Shows a Telegram alert.

```tsx
const showAlert = useShowAlert();
showAlert("Saved");
```

### useShowConfirm

Shows a Telegram confirmation dialog.

```tsx
const showConfirm = useShowConfirm();

showConfirm("Delete item?", (confirmed) => {
    if (confirmed) {
        deleteItem();
    }
});
```

### useShowPopup

Shows a Telegram popup with custom buttons.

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

Popup params and button types are defined by Telegram and `@twa-dev/types`.

### useScanQrPopup

Opens or closes the Telegram QR scanner popup.

```tsx
const qr = useScanQrPopup();

qr.show({ text: "Scan QR code" }, (text) => {
    console.log(text);
    qr.close();
    return true;
});
```

### useReadTextFromClipboard

Reads text from the clipboard through Telegram.

```tsx
const readClipboard = useReadTextFromClipboard();

readClipboard((text) => {
    console.log(text);
});
```

## Navigation, Payments, and Sharing

### useOpenLink

Opens an external link.

```tsx
const openLink = useOpenLink();
openLink("https://example.com", true);
```

### useOpenTelegramLink

Opens a Telegram link.

```tsx
const openTelegramLink = useOpenTelegramLink();
openTelegramLink("https://t.me/example");
```

### useOpenInvoice

Opens a Telegram invoice.

```tsx
const openInvoice = useOpenInvoice();

openInvoice(invoiceUrl, (status) => {
    console.log(status);
});
```

### useSendData

Sends data back to the bot.

```tsx
const sendData = useSendData();
sendData(JSON.stringify({ action: "checkout", orderId }));
```

Prefer strings or JSON-serialized payloads for predictable bot handling.

### useShareToStory

Shares media to a Telegram story.

```tsx
const shareToStory = useShareToStory();

shareToStory("https://example.com/image.png", {
    text: "Check this Mini App",
});
```

### useShareMessage

Shares a prepared Telegram message.

```tsx
const shareMessage = useShareMessage();

shareMessage(messageId, (isSent) => {
    console.log(isSent);
});
```

### useSwitchInlineQuery

Switches to inline query mode.

```tsx
const switchInlineQuery = useSwitchInlineQuery();
switchInlineQuery("hello", ["users", "groups"]);
```

Supported chat type strings are defined by this package as:

- `users`
- `bots`
- `groups`
- `channels`

## Permissions and Home Screen

### useRequestContact

Requests the user's contact.

```tsx
const requestContact = useRequestContact();

requestContact((access, response) => {
    console.log({ access, response });
});
```

### useRequestWriteAccess

Requests write access for the bot.

```tsx
const requestWriteAccess = useRequestWriteAccess();

requestWriteAccess((access) => {
    console.log(access);
});
```

### useRequestEmojiStatusAccess

Requests access to set emoji status.

```tsx
const requestEmojiStatusAccess = useRequestEmojiStatusAccess();

requestEmojiStatusAccess((isGranted) => {
    console.log(isGranted);
});
```

### useSetEmojiStatus

Sets the user's emoji status.

```tsx
const setEmojiStatus = useSetEmojiStatus();

setEmojiStatus("emoji-id", 3600, (isSet) => {
    console.log(isSet);
});
```

### useAddToHomeScreen

Adds the Mini App to the home screen.

```tsx
const addToHomeScreen = useAddToHomeScreen();
addToHomeScreen();
```

### useHomeScreen

Adds the Mini App to the home screen or checks home screen status.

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

Available methods:

- `getItem(key)`
- `setItem(key, value)`
- `getKeys()`
- `getItems(keys)`
- `removeItem(key)`
- `removeItems(keys)`

Each method resolves to an object with `data` and `error`.

If Cloud Storage is unavailable, methods resolve with `data: null` and an `Error`.

## Device Managers

Device manager hooks expose the raw Telegram manager object and small wrappers around common manager methods.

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

Exact params and callback types are available in [`@twa-dev/types`](https://github.com/twa-dev/types).

Next: [Examples](Examples)

