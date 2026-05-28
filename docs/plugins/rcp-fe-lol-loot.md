# rcp-fe-lol-loot

!!! info "Feature Plugin"
    **Loot/crafting UI** — manages hextech crafting, loot boxes, disenchanting, upgrading, and rerolling.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-loot` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Translation Keys** | 2071 |
| **Role** | Loot/Crafting Interface |

## Purpose

Provides the complete hextech crafting experience including loot box opening, item disenchanting, upgrading, rerolling, and crafting. Manages loot inventory, recipes, and transaction processing.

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
| `deps.lodash` | `Object` | Lodash utilities |
| `deps sanitizeHtml` | `Function` | HTML sanitization |

## Exported Constants

### Plugin Identifiers

| Constant | Value | Description |
|----------|-------|-------------|
| `PLUGIN_NAMESPACE` | `"rcp-fe-lol-loot"` | Full plugin namespace |
| `PLUGIN_NAMESPACE_SHORT` | `"loot"` | Short namespace |

### Currency IDs

| Constant | Value | Description |
|----------|-------|-------------|
| `MYTHIC_ESSENCE_ID` | — | Mythic Essence currency |
| `ORANGE_ESSENCE_ID` | — | Orange Essence currency |
| `MATERIAL_KEY_ID` | — | Material key currency |
| `MATERIAL_RARE_ID` | — | Rare material currency |

### Loot Type Enums

| Constant | Value | Description |
|----------|-------|-------------|
| `LOOT_TYPE_SKIN` | — | Skin loot |
| `LOOT_TYPE_ORDER` | — | Loot ordering |
| `LOOT_REDEEMABLE_ORDER` | — | Redeemable loot order |
| `LOOT_RARITY_ORDER` | — | Rarity-based ordering |

### Sort Types

```javascript
const LootItemSortType = Object.freeze({
    NAME: 'name',
    RARITY: 'rarity',
    QUANTITY: 'quantity',
    TYPE: 'type'
});
```

### Ownable Items

| Constant | Description |
|----------|-------------|
| `OWNABLE_ITEM_TYPES` | Array of item types that can be owned |
| `OWNABLE_ITEMS_MAP` | Map of ownable items by type |

### Action Types

| Constant | Description |
|----------|-------------|
| `REDEEM_ACTION_TYPES` | Actions for redeeming items |
| `PURCHASE_CHAMPION_ACTION_TYPE` | Champion purchase action |

### Recipe Types

| Constant | Description |
|----------|-------------|
| `PREVIEW_RECIPE_TYPE` | Preview recipe |
| `OPEN_RECIPE_TYPE` | Open loot recipe |
| `OPEN_UI` | Open UI state |
| `FORGE_UI` | Forge UI state |
| `UPGRADE_UI` | Upgrade UI state |
| `REROLL_UI` | Reroll UI state |
| `FLEXIBLE_CRAFTER_RECIPE_TYPES` | Flexible crafter recipes |
| `FLEXIBLE_CRAFTER_OVERRIDES` | Flexible crafter overrides |
| `TOKEN_ESSENCE_RECIPE_TYPE` | Token essence recipe |

### Display Constants

| Constant | Description |
|----------|-------------|
| `PORTAL_PREFIX` | Portal URL prefix |
| `SHOW_QUERY_ITEMS_THRESHOLD` | Threshold for query items |
| `SINGLE_ONLY_RECIPE_SUBSTRINGS` | Single-only recipe patterns |
| `SPLASH_IMAGE_LOOT_TYPES` | Loot types with splash images |
| `SMALL_IMAGE_LOOT_TYPES` | Loot types with small images |

### Tag Constants

| Constant | Description |
|----------|-------------|
| `TAG_ICON_NAMES` | Icon names for tags |
| `TAGS_DELIMITER` | Delimiter for tags |
| `RARITY_TAG_NAMES` | Rarity tag names |
| `NO_DISENCHANT_TAG_NAMES` | Non-disenchantable tags |

### Item Type Constants

| Constant | Description |
|----------|-------------|
| `NON_REDEEMABLE_ITEM_TYPES` | Non-redeemable items |
| `NON_DISPLAY_REDEEM_CONFIRMATION_ITEMS` | Items without confirmation |

### Loot Markers

| Constant | Description |
|----------|-------------|
| `LM_REWARD_LOOT` | Reward loot marker |
| `LM_REWARD_CATALOG` | Reward catalog marker |

### Tencent-Specific

| Constant | Description |
|----------|-------------|
| `TENCENT_ANIMATED_REVEAL_LOOT_ITEMS` | Tencent animated reveal items |

### Regex Patterns

| Constant | Description |
|----------|-------------|
| `singleItemQueryRegex` | Regex for single item queries |
| `singleItemDirectRegex` | Regex for direct single items |

## Translation Categories

### Loot Categories

| Category | Description |
|----------|-------------|
| `ALL` | All loot |
| `COMPANION` | Companion loot |
| `CHAMPION` | Champion loot |
| `CHEST` | Chest loot |
| `OTHER` | Other loot |
| `SKIN` | Skin loot |
| `SUMMONERICON` | Summoner icon loot |
| `WARD_SKIN` | Ward skin loot |
| `BOUNDARY_UNLOCK` | Boundary unlock |

### Crafting Actions

| Action | Description |
|--------|-------------|
| `redeem` | Redeem item |
| `disenchant` | Disenchant item |
| `upgrade` | Upgrade item |
| `reroll` | Reroll item |
| `forge` | Forge item |
| `open` | Open loot box |

### Error Messages

| Key | Description |
|-----|-------------|
| `craft_failed` | Crafting failed |
| `craft_timeout` | Crafting timed out |
| `redeem_failed` | Redemption failed |
| `not_enough_currency` | Insufficient currency |
| `requires_champion` | Requires champion ownership |

## Data Files

| File | Description |
|------|-------------|
| `lottie/hextechegg.json` | Lottie animation data for hextech egg |
| `summonericon.json` | Default summoner icon data |
| `summonericon.json` (locale) | Locale-specific summoner icons |

## Dependencies

| Package | Purpose |
|---------|---------|
| `array-uniq` | Unique array elements |
| `dom-serializer` | DOM serialization |
| `domhandler` | DOM event handling |
| `domutils` | DOM utilities |
| `entities` | HTML entity encoding |
| `events` | Event emitter |
| `htmlparser2` | HTML parsing |
| `lodash` | Utility functions |
| `lodash.clonedeep` | Deep cloning |
| `lodash.escaperegexp` | Regex escaping |
| `lodash.isplainobject` | Object type checking |
| `lodash.isstring` | String type checking |
| `lodash.mergewith` | Object merging |
| `nanoid` | ID generation |
| `node-url` | URL parsing |
| `postcss` | CSS processing |
| `punycode` | Unicode handling |
| `querystring` | Query string parsing |
| `sanitize-html` | HTML sanitization |
| `srcset` | Srcset parsing |
| `xtend` | Object extension |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-loot/v1/player-loot` | Player's loot inventory |
| `/lol-loot/v1/player-loot/{lootId}` | Specific loot item |
| `/lol-loot/v1/recipes` | Available recipes |
| `/lol-loot/v1/recipes/operation` | Execute recipe |
| `/lol-loot/v1/notification` | Loot notifications |

## Usage Example

```javascript
// Get player's loot
const loot = await dataBinding.get("/lol-loot/v1/player-loot");

// Get available recipes
const recipes = await dataBinding.get("/lol-loot/v1/recipes");

// Open a chest
await fetch("/lol-loot/v1/recipes/operation", {
    method: 'POST',
    body: JSON.stringify({
        recipeName: "CHEST_123",
        lootIds: ["chest_123"]
    })
});

// Disenchant a skin shard
await fetch("/lol-loot/v1/recipes/operation", {
    method: 'POST',
    body: JSON.stringify({
        recipeName: "DISENCHANT_SKIN_123",
        lootIds: ["skin_shard_123"]
    })
});

// Upgrade skin shard to permanent
await fetch("/lol-loot/v1/recipes/operation", {
    method: 'POST',
    body: JSON.stringify({
        recipeName: "UPGRADE_SKIN_123",
        lootIds: ["skin_shard_123"]
    })
});
```

## Notes

- Loot is lazy-loaded (on-demand)
- Uses Lottie for animations
- Supports multiple currency types
- Recipe-based crafting system
- Integrates with store for purchases
