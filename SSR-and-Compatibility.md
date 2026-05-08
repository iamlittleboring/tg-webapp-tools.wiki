This package is designed to be safe in environments where Telegram WebApp does not exist.

## Outside Telegram

If the app is opened in a regular browser, `window.Telegram.WebApp` may be missing.

In that case:

- `WebAppProvider` provides `null`;
- `useWebApp()` returns `null`;
- most hooks return functions that safely call Telegram APIs only when available;
- native button components render `null` and do not crash.

Example:

```tsx
const close = useClose();

close(); // safe outside Telegram
```

## SSR

The internal WebApp lookup checks whether `window` exists before accessing it.

That means the package can be imported in SSR environments without immediately failing because `window` is undefined.

Recommended SSR-friendly setup:

```tsx
<WebAppProvider>
    <App />
</WebAppProvider>
```

Feature-specific UI should still check capability availability.

## Telegram Client Versions

Telegram WebApp APIs depend on:

- Telegram client version;
- platform;
- user settings;
- feature availability;
- whether the app is actually opened inside Telegram.

Do not assume every API is always available.

## Capability Checks

Use `useWebApp()` for direct checks:

```tsx
const webApp = useWebApp();

if (!webApp?.BiometricManager) {
    return <FallbackLogin />;
}
```

Manager hooks expose raw manager objects:

```tsx
const { locationManager, getLocation } = useLocationManager();

if (!locationManager) {
    return null;
}
```

## Cloud Storage Errors

`useCloudStorage()` resolves with an error when Cloud Storage is unavailable:

```tsx
const result = await cloudStorage.getItem("key");

if (result.error) {
    console.error(result.error.message);
}
```

This allows UI to handle unavailable storage without `try/catch`.

## Download File Errors

`useDownloadFile()` throws a descriptive error if `downloadFile` is unavailable:

```tsx
const downloadFile = useDownloadFile();

try {
    downloadFile("https://example.com/report.pdf", "report.pdf");
} catch (error) {
    console.error(error);
}
```

Show download actions only after checking that the current Telegram client supports them.

## Init Data Security

`useInitData()` exposes:

- `raw` init data;
- `unsafe` parsed init data.

The `unsafe` value is convenient for UI, but it should not be trusted for permissions, payments, or user identity.

Always validate Telegram init data on the backend.

## Best Practices

- Call `useReady()` after the first meaningful render.
- Use `useExpand()` when your Mini App should occupy more vertical space.
- Treat optional Telegram APIs as capabilities.
- Keep native button handlers stable when possible.
- Disable or hide native buttons during loading states.
- Store only small preference-like values in Cloud Storage.
- Validate all security-sensitive Telegram data on the backend.

Next: [Development](Development)

