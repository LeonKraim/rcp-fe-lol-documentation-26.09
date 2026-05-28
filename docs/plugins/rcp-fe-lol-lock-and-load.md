# rcp-fe-lol-lock-and-load

!!! info "Infrastructure Plugin"
    **Startup gating** — ensures plugins load before the UI renders.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-lock-and-load` |
| **JS Size** | 7 KB |
| **CSS Size** | — |
| **Dependencies** | `rcp-fe-common-libs` |
| **Role** | Infrastructure |
| **WAD Size** | — |

## Purpose

Manages the startup sequence by tracking which plugins and home hubs have loaded. Prevents the UI from showing until critical dependencies are ready.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-common-libs` | Core utilities |

---

## Functions

### `initializeStartupLocks()`

Sets up the startup lock system. Creates locks for all startup dependencies.

**Returns:** `void`

```javascript
initializeStartupLocks();
```

### `lockAndLoad(callback, options?)`

Registers a callback to execute when all locks are released.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `callback` | `Function` | Yes | Function to call when all locks released |
| `options` | `object` | No | Configuration options |

**Options:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `options.additionalWait` | `number` | `0` | Extra wait time (ms) after locks released |
| `options.initialWait` | `number` | `0` | Maximum wait time (ms) before timeout |

**Returns:** `void`

```javascript
// Basic usage
lockAndLoad(() => {
    console.log("All plugins loaded, showing UI");
    document.body.classList.add('ready');
});

// With timeout options
lockAndLoad(callback, {
    additionalWait: 5000,
    initialWait: 10000
});
```

### `addEventListener(event, handler)`

Registers an event listener.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `event` | `string` | Yes | Event name to listen for |
| `handler` | `Function` | Yes | Event handler function |

**Returns:** `void`

```javascript
addEventListener("unlock", (event) => {
    console.log("Lock released:", event.detail.lockName);
});
```

### `removeEventListener(event, handler)`

Removes an event listener.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `event` | `string` | Yes | Event name |
| `handler` | `Function` | Yes | Handler to remove |

**Returns:** `void`

```javascript
removeEventListener("unlock", myHandler);
```

### `hasEventListener(event, handler)`

Checks if a specific event listener exists.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `event` | `string` | Yes | Event name |
| `handler` | `Function` | Yes | Handler to check |

**Returns:** `boolean` — `true` if listener exists.

```javascript
const exists = hasEventListener("unlock", myHandler);
```

### `getLockState()`

Returns the current lock state.

**Returns:** `Object` — Current lock state information.

```javascript
const state = getLockState();
console.log(state);
```

---

## Property

### `isLocked`

Whether the system is currently locked.

| Property | Type | Description |
|----------|------|-------------|
| `isLocked` | `boolean` | `true` if system is locked, `false` otherwise |

```javascript
if (isLocked) {
    console.log("System is still loading...");
}
```

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-gameflow/v1/session` | Gameflow session — current game phase |
| `/lol-lock-and-load/v1/home-hubs-waits` | Home hubs wait status — which home hubs are still loading |
| `/lol-lock-and-load/v1/should-wait-for-home-hubs` | Home hubs wait config — whether to wait for home hubs |

---

## Startup Sequence

```
1. initializeStartupLocks()
   └── Creates locks for startup dependencies
   
2. Plugins register locks
   └── lock() → Plugin is loading
   
3. Plugins unlock when ready
   └── unlock() → Plugin loaded
   
4. lockAndLoad(callback)
   └── Register work for when unlocked
   
5. All locks released
   └── Callbacks execute
   └── UI becomes visible
```

---

## Events

### Emitted

| Event | Purpose |
|-------|---------|
| `lock` | Lock acquired |
| `unlock` | Lock released |
| `homeHubsAreLoaded` | Home hubs finished loading |
| `homeHubsAreLoading` | Home hubs started loading |
| `rcp-fe-lol-lock-and-load:allPluginsLoaded` | All plugins loaded |
| `rcp-fe-lol-lock-and-load:homeHubsLoaded` | Home hubs loaded |
| `riotPlugin.allPluginsLoaded` | Riot plugin system all-loaded |

### Listened To

| Event | Purpose |
|-------|---------|
| `homeHubsAreLoaded` | Home hubs finished |
| `riotPlugin.allPluginsLoaded` | All plugins loaded |
| `lock` | Lock acquired |
| `unlock` | Lock released |

---

## Log Messages

```
[startup] Lock unlocked: {lockName} ({elapsedTimeMs}ms)
[startup] Plugins are loaded
[startup] Waiting for plugins to load
[startup] Home hubs timed out.
[startup] Home Hubs are loaded
[startup] Waiting for Home Hubs to load
[startup] Lock loader promise rejected. Possible timeout?
```

---

## Code Example

```javascript
// Initialize the lock system
initializeStartupLocks();

// Register a plugin lock
document.dispatchEvent(new CustomEvent("lock", { 
    detail: { lockName: "rcp-fe-lol-settings" } 
}));

// When plugin is ready, unlock
document.dispatchEvent(new CustomEvent("unlock", { 
    detail: { lockName: "rcp-fe-lol-settings" } 
}));

// Execute code when all locks are released
lockAndLoad(() => {
    console.log("All plugins loaded, showing UI");
    document.body.classList.add('ready');
});

// With timeout options
lockAndLoad(callback, {
    additionalWait: 5000,  // Extra wait time after locks released
    initialWait: 10000     // Maximum wait time
});
```
