# rcp-fe-lol-store

!!! info "Feature Plugin"
    **Store UI** — manages the in-game store, RP purchases, and storefront navigation.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-store` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Role** | Store Interface |

## Purpose

Provides the in-game store interface for purchasing champions, skins, and other content with RP (Riot Points) or Blue Essence. Manages store URL construction, region-specific storefronts, and purchase flows.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.dataBinding` | `Object` | DataBinding instance |
| `deps.Ember` | `Object` | Ember.js framework |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |
| `deps.RegionLocale` | `Object` | Region/locale helper |

## StoreUrlBuilder Class

Constructs store URLs for the web-based storefront:

```javascript
class StoreUrlBuilder {
    /**
     * Initialize with configuration.
     * @param {Object} config
     * @param {string} config.storeBaseUrl - Base URL for the store
     * @param {string} config.regionLocale - Region/locale string (e.g., "en_US")
     */
    init({ storeBaseUrl, regionLocale }) { /* ... */ }

    /**
     * Build a store URL.
     * @param {Object} options
     * @param {string} options.page - Store page (e.g., "champions", "skins")
     * @param {Array} options.items - Items to pre-select
     * @param {number} options.recipientSummonerId - Recipient summoner ID
     * @returns {string} Complete store URL
     */
    getStoreUrl({ page, items, recipientSummonerId }) { /* ... */ }
}
```

### `buildSelectedItemsParam(items)`

Formats items as URL parameter:

| Parameter | Type | Description |
|-----------|------|-------------|
| `items` | `Array<{inventoryType: string, itemId: number}>` | Items to format |

**Returns:** `string` — Comma-separated `inventoryType-itemId` pairs

```javascript
const param = buildSelectedItemsParam([
    { inventoryType: "champion", itemId: 103 },
    { inventoryType: "skin", itemId: 103001 }
]);
// Returns: "champion-103,skin-103001"
```

### `buildStoreUrlTemplate(options)`

Builds a URL template:

| Parameter | Type | Description |
|-----------|------|-------------|
| `options.storeBaseUrl` | `string` | Store base URL |
| `options.regionLocale` | `string` | Region/locale |

**Returns:** `string` — URL template with placeholders

## Storefront Addon Images

| Asset | Path | Description |
|-------|------|-------------|
| Close button | `storefront/addon/public/img/close.png` | Close button |
| Dropdown | `storefront/addon/public/img/dropdown.png` | Dropdown indicator |
| Navigation | `storefront/addon/public/img/nav-*.png` | Navigation elements |
| Loading | `storefront/addon/public/img/loading.gif` | Loading indicator |
| Riot logo | `storefront/addon/public/img/riot-logo.png` | Riot Games logo |
| LoL icon | `storefront/addon/public/img/lol-icon.png` | League of Legends icon |
| Border | `storefront/addon/public/img/border.png` | Border/separator |
| Purchase loading | `storefront/addon/public/img/purchase-loading.gif` | Purchase loading |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-store/v1/getStore` | Store configuration |
| `/lol-store/v1/cart` | Shopping cart |
| `/lol-store/v1/purchase` | Purchase history |
| `/lol-inventory/v1/inventory` | Player inventory |

## Integration Points

### With rcp-fe-lol-navigation

Registers store as a navigation destination.

### With rcp-fe-lol-uikit

Uses modal manager for purchase dialogs.

### With rcp-fe-lol-loot

Links to loot system for crafting.

## Usage Example

```javascript
// Build store URL
const storeUrlBuilder = getProvider("rcp-fe-lol-store").storeUrlBuilder;

// Build URL for champions page
const url = storeUrlBuilder.getStoreUrl({
    page: "champions",
    items: [],
    recipientSummonerId: null
});

// Build URL with pre-selected items
const url = storeUrlBuilder.getStoreUrl({
    page: "skins",
    items: [
        { inventoryType: "skin", itemId: 103001 }
    ],
    recipientSummonerId: 12345
});

// Open store
window.open(url);
```

## Notes

- Store is lazy-loaded (on-demand)
- Uses web-based storefront (URL construction)
- Supports region-specific store URLs
- Manages RP and Blue Essence purchases
- Integrates with loot system for crafting
