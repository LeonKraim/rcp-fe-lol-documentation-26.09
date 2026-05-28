# rcp-fe-lol-champion-details

!!! info "Feature Plugin"
    **Champion details panel** — shows champion info, mastery, and skins.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-champion-details` |
| **JS Size** | 330 KB |
| **CSS Size** | 140 KB |
| **Dependencies** | 8 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

Provides the champion details panel that shows champion information, abilities, skins, mastery, and statstones (Eternals). Used in the collection screen and champion select.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-ember-libs` | Ember.js framework |
| `rcp-fe-lol-navigation` | Client navigation |
| `rcp-fe-lol-objectives` | Missions/objectives |
| `rcp-fe-lol-paw` | In-client purchases |
| `rcp-fe-lol-shared-components` | Shared UI components |
| `rcp-fe-lol-uikit` | UI component library |

---

## ChampionDetailsApi Class

The core API class for creating and managing champion detail components.

### Constructor

```javascript
new ChampionDetailsApi()
```

No parameters. Creates a new API instance.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `enabled` | `boolean` | Whether the champion details feature is currently enabled |
| `pluginName` | `string` | The plugin identifier (`"rcp-fe-lol-champion-details"`) |

### Methods

#### `createChampionDetailsComponent(championId)`

Creates a champion details component for the specified champion.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `championId` | `number` | Yes | The champion ID to create the component for |

**Returns:** The created champion details component instance.

```javascript
const component = championDetailsApi.createChampionDetailsComponent(1);
// Creates details panel for Annie (championId: 1)
```

#### `destroyChampionDetailsComponent()`

Destroys the currently active champion details component. No parameters. No return value.

```javascript
championDetailsApi.destroyChampionDetailsComponent();
// Cleans up the current details panel
```

#### `addPlatformConfigListener(callback)`

Registers a callback to observe platform configuration changes.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `callback` | `Function` | Yes | Function called when platform config changes |

**Returns:** `void`

```javascript
championDetailsApi.addPlatformConfigListener((config) => {
    console.log("Platform config updated:", config);
});
```

#### `removePlatformConfigListener(callback)`

Unregisters a previously registered platform configuration callback.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `callback` | `Function` | Yes | The callback function to remove |

**Returns:** `void`

```javascript
championDetailsApi.removePlatformConfigListener(myCallback);
```

#### `traService()`

Returns the translation service instance for localized strings.

**Returns:** `TraService` — the translation/localization service.

```javascript
const tra = championDetailsApi.traService();
const translated = tra.get("someTranslationKey");
```

---

## ChampionDetailsProxy Class

Proxy wrapper around `ChampionDetailsApi` that adds enabled-checking and observer pattern.

### Constructor

```javascript
new ChampionDetailsProxy(api)
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `api` | `ChampionDetailsApi` | Yes | The API instance to proxy |

### Methods

#### `show(championId)`

Displays the champion details panel. Checks `enabled()` before showing.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `championId` | `number` | Yes | The champion ID to display details for |

**Returns:** `void`

```javascript
proxy.show(1);
// Shows details for Annie if enabled
```

#### `hide()`

Hides the champion details panel. No parameters. No return value.

```javascript
proxy.hide();
// Hides the current champion details
```

#### `enabled()`

Returns whether the champion details feature is currently enabled.

**Returns:** `boolean`

```javascript
if (proxy.enabled()) {
    proxy.show(championId);
}
```

#### `addConfigObserver(callback)`

Registers a callback to be notified when platform config changes.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `callback` | `Function` | Yes | Observer callback |

**Returns:** `void`

```javascript
proxy.addConfigObserver((config) => {
    console.log("Config changed:", config);
});
```

#### `removeConfigObserver(callback)`

Removes a previously registered config observer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `callback` | `Function` | Yes | The observer callback to remove |

**Returns:** `void`

```javascript
proxy.removeConfigObserver(myObserver);
```

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-champions/v1/inventories` | Champion inventories — owned champions, shards, shards |
| `/lol-champion-mastery` | Champion mastery — mastery levels and points per champion |
| `/lol-collections` | Collections — rune pages, item sets, summoner spells |
| `/lol-game-data/assets/v1/champions` | Champion assets — ability icons, splash art, skins |
| `/lol-game-data/assets/v1/statstones` | Statstones data — Eternals tracking stats |
| `/lol-inventory/v2/inventory` | Inventory — all owned items including champions |
| `/lol-client-config/v3/client-config/lol` | Client config — runtime client configuration |
| `/lol-platform-config/v1/namespaces` | Platform config — region-specific platform settings |
| `/lol-event-hub` | Event hub — active events and promotions |
| `/lol-champion-details/series-ticket` | Series tickets — event series ticket data |

---

## Web Components

| Tag | Description |
|-----|-------------|
| `lol-uikit-dialog-frame` | Details frame — modal/dialog container for champion panel |
| `lol-uikit-navigation-item` | Tab items — navigation tabs within the details panel |
| `lol-uikit-section` | Content sections — collapsible content sections |
| `lol-uikit-tooltip` | Tooltips — hover tooltips for abilities and stats |

---

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Champion Details API | Creates/destroys detail components |
| Platform Config Observer | Watches config changes |
| Client Config Binding | Client configuration data |
| Event Hub Binding | Event hub integration |
| Mastery Service | Champion mastery calculations |

---

## Events

| Event | Purpose |
|-------|---------|
| `close` | Panel closed by user |
| `deselected` | Tab deselected |
| `selected` | Tab selected |
| `elementHide` | Element hidden |
| `elementWillShow` | Element about to show |
| `progress` | Loading progress update |

---

## Code Example

```javascript
// Show champion details
championDetails.show(championId);

// Hide champion details
championDetails.hide();

// Listen for config changes
championDetails.addConfigObserver((config) => {
    console.log("Config changed:", config);
});

// Using the API directly
const api = new ChampionDetailsApi();
const component = api.createChampionDetailsComponent(1);
api.addPlatformConfigListener((config) => {
    console.log("Platform config:", config);
});

// Destroy when done
api.destroyChampionDetailsComponent();
```
