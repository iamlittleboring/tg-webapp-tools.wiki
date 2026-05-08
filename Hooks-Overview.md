This page gives a high-level map of all hooks exported by `tg-webapp-tools`.

For method signatures and details, see [Hooks Reference](Hooks-Reference).

## Base Hooks

| Hook | Purpose |
| --- | --- |
| `useWebApp()` | Returns the Telegram WebApp instance or `null`. |
| `useWebAppEvent()` | Subscribes to Telegram WebApp events. |

## Lifecycle and Window

| Hook | Purpose |
| --- | --- |
| `useReady()` | Calls `webApp.ready()`. |
| `useClose()` | Closes the Mini App. |
| `useExpand()` | Expands the Mini App viewport. |
| `useFullscreen()` | Requests or exits fullscreen mode. |
| `useOrientationLock()` | Locks or unlocks screen orientation. |
| `useVerticalSwipes()` | Enables or disables vertical swipes. |
| `useClosingConfirmation()` | Enables or disables closing confirmation. |

## Data and Layout

| Hook | Purpose |
| --- | --- |
| `useInitData()` | Reads raw and unsafe Telegram init data. |
| `useViewport()` | Reads viewport height and expanded state. |
| `useThemeParams()` | Reads Telegram theme params. |
| `useSafeAreaInsets()` | Reads safe area and content safe area insets. |

## User Interface

| Hook | Purpose |
| --- | --- |
| `useShowAlert()` | Shows a Telegram alert. |
| `useShowConfirm()` | Shows a Telegram confirmation dialog. |
| `useShowPopup()` | Shows a Telegram popup with custom buttons. |
| `useScanQrPopup()` | Opens and closes the QR scanner popup. |
| `useReadTextFromClipboard()` | Reads text from clipboard via Telegram. |

## Navigation, Payments, and Sharing

| Hook | Purpose |
| --- | --- |
| `useOpenLink()` | Opens an external link. |
| `useOpenTelegramLink()` | Opens a Telegram link. |
| `useOpenInvoice()` | Opens a Telegram invoice. |
| `useSendData()` | Sends data back to the bot. |
| `useShareToStory()` | Shares media to a Telegram story. |
| `useShareMessage()` | Shares a prepared Telegram message. |
| `useSwitchInlineQuery()` | Switches to inline query mode. |

## Permissions and Home Screen

| Hook | Purpose |
| --- | --- |
| `useRequestContact()` | Requests user contact. |
| `useRequestWriteAccess()` | Requests bot write access. |
| `useRequestEmojiStatusAccess()` | Requests emoji status access. |
| `useSetEmojiStatus()` | Sets emoji status. |
| `useAddToHomeScreen()` | Adds Mini App to home screen. |
| `useHomeScreen()` | Adds to home screen and checks home screen status. |

## Device Managers

| Hook | Purpose |
| --- | --- |
| `useCloudStorage()` | Reads and writes Telegram Cloud Storage. |
| `useBiometricManager()` | Uses Telegram biometric authentication APIs. |
| `useLocationManager()` | Uses Telegram location APIs. |
| `useAccelerometer()` | Starts and stops accelerometer tracking. |
| `useDeviceOrientation()` | Starts and stops device orientation tracking. |
| `useGyroscope()` | Starts and stops gyroscope tracking. |

Next: [Hooks Reference](Hooks-Reference)

