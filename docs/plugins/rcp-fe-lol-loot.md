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

## Exported Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `createApplication` | `(options)` | Creates the loot Ember application |
| `setEmberFactoryDefinition` | `(name, factory)` | Registers the Ember factory definition |
| `createDropTableRewards` | `(...)` | Creates drop table reward data |
| `generateRewardTableDisplay` | `(...)` | Generates reward table display data |
| `getCurrencyName` | `(currencyId)` | Gets display name for a currency |
| `processRollResults` | `(...)` | Processes roll/open results |
| `showErrorModal` | `(message)` | Displays an error modal |
| `formatPercentage` | `(value)` | Formats a percentage string |
| `playSfx` | `(path)` | Plays a sound effect |
| `playVo` | `(path, locale)` | Plays a voice-over |
| `stopSfx` | `()` | Stops current sound effect |
| `emitPurchaseTimeout` | `(...)` | Emits purchase timeout event |
| `emitRollPurchaseError` | `(...)` | Emits roll purchase error |
| `emitRollPurchaseSuccess` | `(...)` | Emits roll purchase success |
| `emitTokenPurchaseError` | `(...)` | Emits token purchase error |
| `emitTokenPurchaseSuccess` | `(...)` | Emits token purchase success |

## Exported Enums

| Enum | Values | Description |
|------|--------|-------------|
| `ErrorType` | — | Error type enum |
| `BindingState` | — | Binding state enum |
| `CrafterState` | — | Crafter state enum |
| `CrafterRelation` | — | Crafter relationship enum |
| `LootItemSortType` | `NAME`, `RARITY`, `QUANTITY`, `TYPE` | Loot item sort type |
| `REWARD_TYPE` | — | Reward type constants |

## Additional Constants

| Constant | Description |
|----------|-------------|
| `DISENCHANT_RECIPE_TYPE` | Disenchant recipe type |
| `UPGRADE_RECIPE_TYPE` | Upgrade recipe type |
| `LOOT_TELEMETRY_TABLE` | Telemetry table name |
| `GAME_CONTEXT_KEYS` | Game context keys |
| `ANIMATED_REVEAL_LOOT_ITEMS` | Animated reveal loot items |
| `ACTION_TYPES_DISABLED_WHILE_SLOTTED` | Actions disabled when slotted |
| `ANCIENT_SPARK_CURRENCY_TYPE_KEY` | Ancient spark currency key |
| `CAP_CURRENCY_IDS` | Cap currency IDs |
| `CHAMPION_TOKEN_6` | Champion token 6 |
| `CHAMPION_TOKEN_7` | Champion token 7 |
| `CHAMPION_TOKEN_RECIPE_TYPES` | Champion token recipe types |
| `CHASE_PITY_THRESHOLD` | Chase pity threshold |
| `CHEST_GENERIC_ID` | Generic chest ID |
| `CHEST_NAMES` | Chest name map |
| `COLOR_TAG_PREFIX` | Color tag prefix |
| `COMPANION_EGG_EMBLEM_PATHS` | Companion egg emblem paths |
| `CONTEXT_MENU_POLL_INTERVAL` | Context menu poll interval (ms) |
| `CRAFT_ANIMATION_MAX_WAIT_TIME` | Craft animation max wait time |
| `CRAFT_TIMEOUT_DURATION` | Craft timeout duration |
| `CRAFTER_OPEN_ASSETS` | Crafter open assets |
| `CURRENCY_CHAMPION_ID` | Champion currency ID |
| `CURRENCY_ID_TO_LOC_KEY` | Currency ID to localization key |
| `CURRENCY_TYPE_TO_LOC_KEY` | Currency type to localization key |
| `CURRENCY_TYPES` | Currency types list |
| `DEFAULT_VO_CHANNEL` | Default voice-over channel |
| `DEFAULT_VO_LOCALE` | Default voice-over locale |
| `DISPLAY_CATEGORY_CHEST` | Display category chest |
| `DROP_TABLE_APP_NAME` | Drop table app name |
| `ETERNALS_TAGS` | Eternals tags |
| `ETERNALS_TYPE` | Eternals type |
| `EVENT_EXECUTE_MASS_DISENCHANT` | Mass disenchant event |
| `EVENT_OPEN_MASS_DISENCHANT` | Open mass disenchant event |
| `EVENT_ERROR_EXECUTE_MASS_DISENCHANT` | Error mass disenchant event |
| `EVENT_LOOT_FILTER_CICK` | Loot filter click event |
| `EVENT_LOOT_SEARCH_CLICK` | Loot search click event |
| `EVENT_LOOT_SORT_CLICK` | Loot sort click event |
| `EVENT_LOOT_TO_STORE_CLICK` | Loot to store click event |
| `FLEXIBLE_CRAFTER_OUTPUT_IMAGES` | Flexible crafter output images |
| `GAME_DATA_ASSET_PATHS` | Game data asset paths |
| `GAME_DATA_CONTENT_IDS_PATH` | Game data content IDs path |
| `IMAGES` | Images map |
| `LOL_INVENTORY_PATHS` | LOL inventory paths |
| `LOL_SETTINGS_PATHS` | LOL settings paths |
| `MAX_REWARD_CARDS_PER_ROW` | Max reward cards per row |
| `MYTHIC_ESSENCE_ASSET_DELIMITER` | Mythic essence asset delimiter |
| `MYTHIC_ESSENCE_LARGE_REWARD_ASSET` | Mythic essence large reward asset |
| `MYTHIC_ESSENCE_SMALL_REWARD_ASSET` | Mythic essence small reward asset |
| `NO_CONTEXT_MENU_LOOT_ITEMS` | Loot items with no context menu |
| `OWNABLE_INVENTORY_TYPES` | Ownable inventory types |
| `PLATFORM_CONFIG_PATHS` | Platform config paths |
| `REGION_LOCALE_PATH` | Region locale path |
| `REWARD_CARD_REVEAL_DELAY_MS` | Reward card reveal delay |
| `REWARDS_ROW_REVEAL_DELAY_MS` | Rewards row reveal delay |
| `ROUTES` | Route definitions |
| `RUM_ACTION_NAMES` | RUM action names |
| `RUM_EVENT_NAMES` | RUM event names |
| `RUM_VITAL_NAMES` | RUM vital names |
| `SANCTUM_API_PATHS` | Sanctum API paths |
| `SANCTUM_B_TIER_BONUS_ME_QUANTITY` | Sanctum B-tier bonus ME quantity |
| `SANCTUM_B_TIER_BONUS_ME_REWARD_TYPES` | Sanctum B-tier bonus ME reward types |
| `SANCTUM_DEFAULT_DAILY_PURCHASE_LIMIT` | Sanctum daily purchase limit |
| `SANCTUM_DEFAULT_PRICE_PER_TOKEN` | Sanctum price per token |
| `SFX` | Sound effects paths |
| `SHOPPEFRONT_API_PATHS` | Shoppefront API paths |
| `SKIN_PREVIEW_APP_NAME` | Skin preview app name |
| `TELEMETRY_EVENT_NAMES` | Telemetry event names |
| `TELEMETRY_EVENT_ORIGINS` | Telemetry event origins |
| `TELEMETRY_EVENT_TYPES` | Telemetry event types |
| `TELEMETRY_EVENTS` | Telemetry events map |
| `TIER_PRIORITY` | Tier priority |
| `UX_SETTINGS_PATH` | UX settings path |
| `VIDEOS` | Video paths |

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
