# rcp-fe-lol-tft-troves

!!! info "Feature Plugin"
    **TFT Troves** — minimal plugin for TFT treasure trove feature assets and data.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-tft-troves` |
| **Type** | Feature |
| **Loading** | Non-lazy |
| **Aliases** | None |
| **Role** | TFT Troves Data Provider |

## Purpose

Minimal plugin that provides assets and data for the TFT Troves treasure feature. Registers with the plugin system but contains no substantial logic — primarily serves as a data/asset provider.

## Provider Pattern

### `init(registrar, deps)`

Standard provider initialization.

### Registration Handler

```javascript
// Empty handler - plugin only provides data/assets
function(e) {}
```

## Visual Assets

| Asset | Path | Description |
|-------|------|-------------|
| Filigree | `images/troves_hextech_filigree.png` | Hextech filigree decoration |
| Troves tokens | `images/tft_icon_trovestokens.png` | Troves token icon |
| Mythic tokens | `images/tft_icon_mythictokens.png` | Mythic token icon |
| More info | `images/tft_icon_moreinfo.png` | More info icon |
| Token holder | `images/tft_holder_trovestokens.png` | Token holder image |
| Currency | `images/tft_currency_treasuretoken_80x80.png` | Treasure token currency |
| Purchase loading | `images/purchase-loading.gif` | Purchase loading indicator |
| Purchase warning | `images/purchase-warning.png` | Purchase warning icon |

## Data Access

Assets are served as static files:

```
GET /fe/lol-tft-troves/assets/images/troves_hextech_filigree.png
GET /fe/lol-tft-troves/assets/images/tft_icon_trovestokens.png
GET /fe/lol-tft-troves/assets/images/tft_icon_mythictokens.png
```

## Integration Points

### With rcp-fe-lol-tft

Main TFT plugin consumes Troves assets and data.

## Usage Example

```javascript
// Access Troves assets
const trovesAssets = {
    filigree: "/fe/lol-tft-troves/assets/images/troves_hextech_filigree.png",
    trovesTokens: "/fe/lol-tft-troves/assets/images/tft_icon_trovestokens.png",
    mythicTokens: "/fe/lol-tft-troves/assets/images/tft_icon_mythictokens.png"
};

// Display in UI
const img = document.createElement('img');
img.src = trovesAssets.filigree;
```

## Notes

- Troves is non-lazy (loaded immediately)
- Minimal plugin — no substantial logic
- Primarily provides visual assets
- Data is consumed by main TFT plugin
- Registers with empty handler
