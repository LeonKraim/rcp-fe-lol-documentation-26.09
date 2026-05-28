# rcp-fe-lol-paw

!!! info "Feature Plugin"
    **Purchase Anywhere Widget** — in-client store purchases.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-paw` |
| **JS Size** | 261 KB |
| **CSS Size** | 75 KB |
| **Dependencies** | 5 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

PAW (Purchase Anywhere Widget) provides the in-client purchase system. It handles offer templates, purchase components, currency management, and inventory validation.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-ember-libs` | Ember.js framework |
| `rcp-fe-lol-shared-components` | Shared UI components |
| `rcp-fe-lol-uikit` | UI component library |

---

## Functions

### `createPawTemplate(offerId, template, source)`

Creates a PAW template for displaying purchase offers.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offerId` | `string` | Yes | Unique identifier for the offer |
| `template` | `object` | Yes | Template configuration object |
| `source` | `string` | Yes | Source identifier (e.g., `"champion-details"`) |

**Returns:** `PawTemplate | null` — the created template, or `null` if validation fails.

**Validation rules:**

- `offerId` is required and must be a non-empty string
- `source` is required and must be a non-empty string
- `template` is required and must be an object
- `templateType` is required within the template object
- For `PURCHASE` components: `itemId` (number) and `inventoryType` (string) are required

```javascript
const template = createPawTemplate(
    "offer-123",
    {
        type: "PURCHASE",
        currency: "RP",
        price: 975
    },
    "champion-details"
);
```

### `validatePurchaseItem(item)`

Validates a purchase item object.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `item` | `object` | Yes | Purchase item to validate |

**Returns:** `boolean` — `true` if valid, `false` otherwise.

**Validation rules:**

- `item.itemId` must be a number
- `item.inventoryType` must be a string

```javascript
const isValid = validatePurchaseItem({
    itemId: 1001,
    inventoryType: "CHAMPION"
});
// Returns: true
```

### `validateSource(source)`

Validates a source identifier.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `source` | `string` | Yes | Source to validate |

**Returns:** `boolean` — `true` if valid (string), `false` otherwise.

```javascript
const isValid = validateSource("champion-details");
// Returns: true
```

---

## PurchaseAnywhereWidget Class

The main widget class for rendering purchase UI.

### Constructor

```javascript
new PurchaseAnywhereWidget()
```

No parameters. Creates a new widget instance.

---

## Constants

### `COMPONENT_TYPES`

Types of components available in the PAW system.

| Constant | Value | Description |
|----------|-------|-------------|
| `PAW.COMPONENT_TYPES.PURCHASE` | `"PURCHASE"` | Purchase button component |
| `PAW.COMPONENT_TYPES.IMAGE_CAROUSEL` | `"IMAGE_CAROUSEL"` | Image carousel display |
| `PAW.COMPONENT_TYPES.MEDIA` | `"MEDIA"` | Media element (video/audio) |
| `PAW.COMPONENT_TYPES.SCROLL_LIST` | `"SCROLL_LIST"` | Scrollable list component |
| `PAW.COMPONENT_TYPES.TEXT` | `"TEXT"` | Text display component |
| `PAW.COMPONENT_TYPES.TITLE_SUBTITLE` | `"TITLE_SUBTITLE"` | Title and subtitle layout |
| `PAW.COMPONENT_TYPES.VERTICAL_LIST` | `"VERTICAL_LIST"` | Vertical list layout |

### `CURRENCY_TYPES`

Supported currency types for purchases.

| Constant | Value | Description |
|----------|-------|-------------|
| `PAW.CURRENCY_TYPES.BE` | `"BE"` | Blue Essence |
| `PAW.CURRENCY_TYPES.RP` | `"RP"` | Riot Points |
| `PAW.CURRENCY_TYPES.IP` | `"IP"` | Influence Points (legacy) |
| `PAW.CURRENCY_TYPES.CUSTOM` | `"CUSTOM"` | Custom currency |

### `INVENTORY_TYPES`

Inventory types for item categorization.

| Constant | Value | Description |
|----------|-------|-------------|
| `PAW.INVENTORY_TYPES.CHAMPION` | `"CHAMPION"` | Champions |
| `PAW.INVENTORY_TYPES.CHAMPION_SKIN` | `"CHAMPION_SKIN"` | Champion skins |
| `PAW.INVENTORY_TYPES.BUNDLES` | `"BUNDLES"` | Item bundles |
| `PAW.INVENTORY_TYPES.STATSTONE` | `"STATSTONE"` | Statstones (Eternals) |

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-purchase-widget/v1/order-notifications` | Order notifications — pending and completed purchase orders |
| `/lol-game-data-inventory/v1/items/item` | Item data — item definitions and metadata |
| `/lol-game-data/assets/v1/lolcurrency` | Currency data — currency icons and formatting |
| `/lol-inventory/v2/inventory` | Inventory — player's owned items |
| `/lol-client-config/v3/client-config/lol` | Client config — client runtime configuration |
| `/lol-settings/v2/local/lol-user-experience` | UX settings — user experience preferences |
| `/lol-static-assets/images` | Static images — static image assets |

---

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| PAW Template Builder | Creates purchase templates |
| Validation Engine | Validates purchase items |
| Currency Manager | Handles multiple currency types |
| Error Handler | Error messages for purchases |

---

## Code Example

```javascript
// Create a purchase template
const template = createPawTemplate(
    "offer-123",
    {
        type: "PURCHASE",
        currency: "RP",
        price: 975
    },
    "champion-details"
);

// Validate a purchase item
const isValid = validatePurchaseItem({
    itemId: 1001,
    inventoryType: "CHAMPION"
});

// Check if source is valid
const sourceValid = validateSource("champion-details");

// Use component types
const purchaseConfig = {
    componentType: PAW.COMPONENT_TYPES.PURCHASE,
    currency: PAW.CURRENCY_TYPES.RP,
    inventoryType: PAW.INVENTORY_TYPES.CHAMPION
};

// Create widget instance
const widget = new PurchaseAnywhereWidget();
```
