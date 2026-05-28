# rcp-fe-lol-skins-picker

!!! info "Feature Plugin"
    **Skin selection** — champion skin picker during champ select.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-skins-picker` |
| **JS Size** | 75 KB |
| **CSS Size** | 7 KB |
| **Dependencies** | 5 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

Provides the skin selection interface during champion select. Supports skin filtering by skinline, chroma selection, and skin augments.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-ember-libs` | Ember.js framework |
| `rcp-fe-lol-l10n` | Localization |
| `rcp-fe-lol-uikit` | UI component library |

---

## SkinsPicker Class

The main public API class for the skins picker.

### Constructor

```javascript
new SkinsPicker()
```

No parameters. Creates a new skins picker instance.

### Methods

#### `initialise()`

Initializes the skins picker. Sets up data binding and login session observer.

**Returns:** `void`

```javascript
const picker = new SkinsPicker();
picker.initialise();
```

#### `destroy()`

Destroys the skins picker and cleans up resources.

**Returns:** `void`

```javascript
picker.destroy();
```

#### `removeCallbacks()`

Removes all registered callbacks without destroying the picker.

**Returns:** `void`

```javascript
picker.removeCallbacks();
```

#### `selectSkin(championId, skinId, chromaId)`

Selects a skin for the given champion.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `championId` | `number` | Yes | The champion ID |
| `skinId` | `number` | Yes | The skin ID to select |
| `chromaId` | `number` | No | The chroma ID to apply (optional) |

**Returns:** `void`

```javascript
// Select a skin
picker.selectSkin(1, 1001);

// Select a skin with chroma
picker.selectSkin(1, 1001, 2001);
```

---

## SkinsPickerImpl Class (Internal)

Internal implementation class that handles the actual skin picker logic.

### Constructor

```javascript
new SkinsPickerImpl(rootElement)
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `rootElement` | `Element` | Yes | Root DOM element for the picker |

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `_isObservingJmxToggle` | `boolean` | `false` | Whether observing JMX toggle state |
| `_rootElement` | `Element` | — | Root DOM element |
| `_isSkinsPickerEnabled` | `boolean` | `false` | Whether skins picker is enabled |
| `_hasOngoingSession` | `boolean` | `false` | Whether there is an ongoing session |
| `_hasInitialised` | `boolean` | `false` | Whether picker has been initialized |

### Methods

#### `initialise()`

Sets up data binding and login session callback.

**Returns:** `void`

#### `destroy()`

Cleans up all resources and listeners.

**Returns:** `void`

#### `removeCallbacks()`

Removes all registered callbacks.

**Returns:** `void`

#### `selectSkin(championId, skinId, chromaId)`

Selects a skin (internal implementation).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `championId` | `number` | Yes | Champion ID |
| `skinId` | `number` | Yes | Skin ID |
| `chromaId` | `number` | No | Chroma ID (optional) |

**Returns:** `void`

#### `_handleLoginSessionCallback(session)`

Internal handler for login session changes.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `session` | `object` | Yes | Login session data |

**Returns:** `void`

#### `_handleJmxToggle(enabled)`

Internal handler for JMX toggle state changes.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `enabled` | `boolean` | Yes | Whether JMX is enabled |

**Returns:** `void`

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-champions` | Champions data — champion definitions |
| `/lol-collections` | Collections — owned skins and champions |
| `/lol-game-data/assets/v1/champion-summary` | Champion summary — champion metadata |
| `/lol-inventory` | Inventory — owned items including skins |
| `/lol-platform-config/v1/namespaces` | Platform config — region-specific settings |
| `/lol-login/v1/session` | Login session — current login state |
| `/lol-skins-viewer` | Skins viewer — skin preview data |
| `/lol-store` | Store — skin pricing and availability |

---

## Skin-Related Properties

| Property | Description |
|----------|-------------|
| `chromaFilter` | Chroma filtering — filter displayed chromas |
| `chromaPath` | Chroma asset paths — file paths for chroma images |
| `skinAugmentInventory` | Skin augment inventory — available skin augments |
| `skinAugments` | Skin augments — augment definitions |
| `skinData` | Skin data — skin metadata and definitions |
| `skinFilter` | Skin filtering — filter displayed skins |
| `skinGridScrollElement` | Grid scrolling — scrollable skin grid element |
| `skinId` | Skin identifiers — unique skin IDs |
| `skinline` | Skin lines — skinline grouping |
| `skinLineId` | Skin line IDs — unique skinline identifiers |

---

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Skins Manager | Core skins management |
| Chroma Manager | Chroma handling |
| Grid Display | Skin grid UI |
| Filter System | Skin filtering |
| Login Session Handler | Session management |

---

## Events

| Event | Purpose |
|-------|---------|
| `click` | Skin clicked |
| `mouseenter` | Skin hovered |

---

## Code Example

```javascript
// Initialize skins picker
const picker = new SkinsPicker();
picker.initialise();

// Select a skin
picker.selectSkin(championId, skinId, chromaId);

// Destroy picker
picker.destroy();

// Remove callbacks without destroying
picker.removeCallbacks();
```
