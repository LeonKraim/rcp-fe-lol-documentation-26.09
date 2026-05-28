# rcp-fe-lol-kickout

!!! info "Feature Plugin"
    **Kickout and anti-addiction** — handles forced disconnection notifications and anti-addiction compliance.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-kickout` |
| **Type** | Feature |
| **Loading** | Non-lazy |
| **Aliases** | None |
| **Role** | Kickout Notification / Anti-Addiction |

## Purpose

Handles two critical system functions:

1. **Kickout Notifications** — Displays forced disconnection messages when the server requires the player to log out
2. **Anti-Addiction Compliance** — Enforces play time restrictions required by certain regional laws (e.g., China)

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.dataBinding` | `Function` | DataBinding constructor |
| `deps.UiKitPlugin` | `Object` | UI component library |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## Classes

### `KickoutDialog`

Handles kickout notification display.

```javascript
class KickoutDialog {
    /**
     * Show kickout notification.
     * @param {Object} notification - Kickout notification data
     */
    show(notification) { /* ... */ }

    /**
     * Close kickout dialog.
     */
    close() { /* ... */ }
}
```

### `AntiAddiction`

Handles anti-addiction compliance.

```javascript
class AntiAddiction {
    /**
     * Show anti-addiction warning.
     * @param {Object} data - Anti-addiction data
     */
    show(data) { /* ... */ }

    /**
     * Force logout due to play time limit.
     */
    forceLogout() { /* ... */ }
}
```

### `KickoutController`

Main controller class that orchestrates kickout and anti-addiction functionality.

```javascript
class KickoutController {
    /**
     * Initialize after login succeeds.
     * Waits for login session state = "SUCCEEDED".
     */
    initAfterLogin() { /* ... */ }

    /**
     * Bind to kickout notification endpoint.
     * Observes /lol-kickout/v1/notification.
     */
    _bindingKickout() { /* ... */ }

    /**
     * Bind to anti-addiction system.
     * Monitors play time and enforces restrictions.
     */
    _bindingAntiAddiction() { /* ... */ }
}
```

## Initialization Flow

```mermaid
graph TD
    A[init called] --> B[Wait for Login]
    B --> C[Login Succeeded]
    C --> D[Bind Kickout Endpoint]
    D --> E[Bind Anti-Addiction]
    E --> F[Monitor Notifications]
```

### `initAfterLogin()`

Waits for successful login before binding:

```javascript
initAfterLogin() {
    const loginBinding = dataBinding("/lol-login", socket);
    
    loginBinding.observe((session) => {
        if (session && session.state === "SUCCEEDED") {
            this._bindingKickout();
            this._bindingAntiAddiction();
        }
    });
}
```

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-login/v1/session` | Login session state |
| `/lol-kickout/v1/notification` | Kickout notifications |
| `/lol-anti-addiction/v1/status` | Anti-addiction status |

## Kickout Notification Flow

```mermaid
sequenceDiagram
    participant Server
    participant KickoutController
    participant KickoutDialog
    
    Server->>KickoutController: Kickout notification
    KickoutController->>KickoutDialog: show(notification)
    KickoutDialog->>KickoutDialog: Display message
    KickoutDialog->>KickoutDialog: Auto-logout after timeout
```

## Anti-Addiction Flow

```mermaid
sequenceDiagram
    participant Server
    participant KickoutController
    participant AntiAddiction
    
    Server->>KickoutController: Anti-addiction status
    KickoutController->>AntiAddiction: show(data)
    AntiAddiction->>AntiAddiction: Display warning
    alt Play time limit reached
        AntiAddiction->>AntiAddiction: forceLogout()
    end
```

## Integration Points

### With rcp-fe-lol-login

Monitors login state for initialization:

```javascript
const loginBinding = dataBinding("/lol-login", socket);
loginBinding.observe((session) => {
    if (session.state === "SUCCEEDED") {
        this.initAfterLogin();
    }
});
```

### With rcp-fe-lol-uikit

Uses modal manager for kickout dialogs:

```javascript
const modalManager = UiKitPlugin.getModalManager();
modalManager.show(KickoutDialog, { notification });
```

## Usage Example

```javascript
// Plugin initializes automatically after login
// Manual kickout check:

const kickout = await dataBinding.get("/lol-kickout/v1/notification");
if (kickout) {
    // Display kickout message
    console.log(kickout.message);
}

// Check anti-addiction status
const antiAddiction = await dataBinding.get("/lol-anti-addiction/v1/status");
if (antiAddiction.playtimeLimitReached) {
    // Force logout
    await fetch("/lol-login/v1/session", { method: 'DELETE' });
}
```

## Notes

- Kickout is non-lazy (loaded immediately)
- Critical for compliance in certain regions
- Auto-logout on kickout notification
- Anti-addiction enforces play time limits
- Monitors login state for initialization
