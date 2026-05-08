This page contains practical examples for common Telegram Mini App flows.

For complete API details, see [Hooks Reference](Hooks-Reference).

## Checkout with MainButton

```tsx
import React from "react";
import {
    MainButton,
    useHaptic,
    useShowAlert,
} from "@iamlittleboring/tg-webapp-tools";

export const Checkout = () => {
    const [loading, setLoading] = React.useState(false);
    const haptic = useHaptic();
    const showAlert = useShowAlert();

    const handlePay = async () => {
        setLoading(true);
        haptic.impact.medium();

        try {
            await submitOrder();
            haptic.notification.success();
            showAlert("Order created");
        } catch {
            haptic.notification.error();
            showAlert("Could not create order");
        } finally {
            setLoading(false);
        }
    };

    return (
        <MainButton
            text={loading ? "Processing..." : "Pay"}
            isActive={!loading}
            isProgressVisible={loading}
            onClick={handlePay}
        />
    );
};
```

## Back Navigation

```tsx
import { BackButton } from "@iamlittleboring/tg-webapp-tools";
import { useNavigate } from "react-router-dom";

export const DetailsPage = () => {
    const navigate = useNavigate();

    return (
        <>
            <BackButton onClick={() => navigate(-1)} />
            <section>Details</section>
        </>
    );
};
```

## Confirm Before Delete

```tsx
import { useShowConfirm } from "@iamlittleboring/tg-webapp-tools";

export const DeleteButton = () => {
    const showConfirm = useShowConfirm();

    return (
        <button
            onClick={() => {
                showConfirm("Delete item?", (confirmed) => {
                    if (confirmed) {
                        deleteItem();
                    }
                });
            }}
        >
            Delete
        </button>
    );
};
```

## Popup with Multiple Actions

```tsx
import { useShowPopup } from "@iamlittleboring/tg-webapp-tools";

export const ActionPopup = () => {
    const showPopup = useShowPopup();

    const openActions = () => {
        showPopup(
            {
                title: "Choose action",
                message: "What do you want to do?",
                buttons: [
                    { id: "save", type: "default", text: "Save" },
                    { id: "delete", type: "destructive", text: "Delete" },
                    { id: "cancel", type: "cancel" },
                ],
            },
            (buttonId) => {
                if (buttonId === "save") {
                    saveItem();
                }

                if (buttonId === "delete") {
                    deleteItem();
                }
            }
        );
    };

    return <button onClick={openActions}>Actions</button>;
};
```

## Cloud Storage Preferences

```tsx
import React from "react";
import { useCloudStorage } from "@iamlittleboring/tg-webapp-tools";

const STORAGE_KEY = "settings.theme";

export const ThemePreference = () => {
    const cloudStorage = useCloudStorage();
    const [theme, setTheme] = React.useState("system");

    React.useEffect(() => {
        cloudStorage.getItem(STORAGE_KEY).then((result) => {
            if (!result.error && result.data) {
                setTheme(result.data);
            }
        });
    }, [cloudStorage]);

    const saveTheme = async (nextTheme: string) => {
        setTheme(nextTheme);

        const result = await cloudStorage.setItem(STORAGE_KEY, nextTheme);

        if (result.error) {
            console.error(result.error);
        }
    };

    return (
        <select value={theme} onChange={(event) => saveTheme(event.target.value)}>
            <option value="system">System</option>
            <option value="light">Light</option>
            <option value="dark">Dark</option>
        </select>
    );
};
```

## QR Scanner

```tsx
import { useScanQrPopup } from "@iamlittleboring/tg-webapp-tools";

export const QrScanner = () => {
    const qr = useScanQrPopup();

    const scan = () => {
        qr.show({ text: "Scan QR code" }, (text) => {
            console.log("QR text:", text);
            qr.close();
            return true;
        });
    };

    return <button onClick={scan}>Scan</button>;
};
```

## Biometric Authentication

```tsx
import React from "react";
import { useBiometricManager } from "@iamlittleboring/tg-webapp-tools";

export const BiometricLogin = () => {
    const biometrics = useBiometricManager();

    React.useEffect(() => {
        biometrics.init();
    }, [biometrics]);

    const login = () => {
        biometrics.requestAccess(
            { reason: "Login faster next time" },
            (isGranted) => {
                if (!isGranted) {
                    return;
                }

                biometrics.authenticate(
                    { reason: "Confirm login" },
                    (isAuthenticated) => {
                        console.log({ isAuthenticated });
                    }
                );
            }
        );
    };

    return <button onClick={login}>Login with biometrics</button>;
};
```

## Location

```tsx
import React from "react";
import { useLocationManager } from "@iamlittleboring/tg-webapp-tools";

export const LocationButton = () => {
    const location = useLocationManager();

    React.useEffect(() => {
        location.init();
    }, [location]);

    return (
        <button
            onClick={() => {
                location.getLocation((data) => {
                    console.log(data);
                });
            }}
        >
            Get location
        </button>
    );
};
```

## Share to Story

```tsx
import { useShareToStory } from "@iamlittleboring/tg-webapp-tools";

export const ShareStoryButton = () => {
    const shareToStory = useShareToStory();

    return (
        <button
            onClick={() => {
                shareToStory("https://example.com/story-cover.png", {
                    text: "Check this Mini App",
                });
            }}
        >
            Share
        </button>
    );
};
```

Next: [SSR and Compatibility](SSR-and-Compatibility)

