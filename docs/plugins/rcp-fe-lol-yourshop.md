# rcp-fe-lol-yourshop

!!! info "Feature Plugin"
    **Your Shop UI** — displays personalized shop offers with discounts for players.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-yourshop` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Translation Keys** | 48 |
| **Role** | Personalized Shop Interface |

## Purpose

Provides the "Your Shop" personalized store experience where players receive discounted offers on champions, skins, and other content based on their play history. Manages offer display, purchase flow, and telemetry.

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

## YourShopProxy Class

Wrapper for the Your Shop API:

```javascript
class YourShopProxy {
    /**
     * @param {YourShopApi} api - Your Shop API instance
     */
    constructor(api) {
        this.api = api;
    }

    /**
     * Show Your Shop.
     */
    show() {
        this.api.show();
    }

    /**
     * Hide Your Shop.
     */
    hide() {
        this.api.hide();
    }
}
```

## YourShopApi Class

Main API class for Your Shop:

```javascript
class YourShopApi {
    /**
     * DataBinding for settings.
     * @type {Object}
     */
    settingsBinding;

    /**
     * DataBinding for telemetry.
     * @type {Object}
     */
    telemetryBinding;

    /**
     * Viewport screen root.
     * @type {Object}
     */
    screenRoot;

    /**
     * Initialize translation overlays.
     */
    initializeTra() {
        tra()
            .overlay("/fe/lol-l10n/trans.json")
            .overlay("/fe/ember-libs/trans-icon-rarity.json")
            .overlay("/fe/lol-yourshop/trans.json")
            .overlay("/fe/lol-shared-components/trans-digital-goods-disclaimer.json");
    }

    /**
     * Show Your Shop.
     * Creates Ember application and bumps screen root.
     */
    show() { /* ... */ }

    /**
     * Hide Your Shop.
     * Destroys application and shows home.
     */
    hide() { /* ... */ }
}
```

## Translation Keys

| Key | Description |
|-----|-------------|
| `original_price` | Original price label |
| `rp_display` | RP display format |
| `details_notice` | Details notice |
| `discount_percentage` | Discount percentage |
| `end_date_format` | End date format |
| `error_general` | General error |
| `error_disabled` | Shop disabled |
| `error_external` | External error |
| `error_not_active` | Not active |
| `error_not_enough_rp` | Insufficient RP |
| `error_all_owned` | All items owned |
| `purchase_confirmation` | Purchase confirmation |
| `data_usage_authorization` | Data usage authorization (Tencent) |
| `terms_of_use` | Terms of use (Tencent) |

## Image Assets

| Asset | Path | Description |
|-------|------|-------------|
| External link mask | `images/external-link-mask.png` | External link mask |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-yourshop/v1/offers` | Your Shop offers |
| `/lol-yourshop/v1/status` | Your Shop status |
| `/lol-settings/v1/player` | Player settings |
| `/lol-telemetry/v1/yourshop` | Telemetry data |

## Integration Points

### With Viewport System

Uses viewport screen for display:

```javascript
const screenRoot = Viewport.main()
    .getScreenRoot("rcp-fe-lol-yourshop");
screenRoot.bump();
```

### With rcp-fe-lol-store

Links to store for purchases.

### With rcp-fe-lol-uikit

Uses modal manager for purchase dialogs.

## Usage Example

```javascript
// Access Your Shop API
const yourShopApi = getProvider("rcp-fe-lol-yourshop").api;
const yourShopProxy = new YourShopProxy(yourShopApi);

// Show Your Shop
yourShopProxy.show();

// Hide Your Shop
yourShopProxy.hide();

// Get offers
const offers = await dataBinding.get("/lol-yourshop/v1/offers");

// Purchase an offer
await fetch("/lol-yourshop/v1/purchase", {
    method: 'POST',
    body: JSON.stringify({ offerId: offerId })
});
```

## Notes

- Your Shop is lazy-loaded (on-demand)
- Personalized offers based on play history
- Supports RP and Blue Essence purchases
- Includes Tencent-specific authorization
- Integrates with store system
