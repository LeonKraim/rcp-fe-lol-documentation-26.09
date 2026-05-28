# rcp-fe-lol-collections

!!! info "Feature Plugin"
    **Collections UI** — manages champions, skins, chromas, icons, wards, runes, emotes, and item sets.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-collections` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Translation Files** | 4 (main, item-sets, perks, emote-panel) |
| **Role** | Collections Management Interface |

## Purpose

Provides the client's collections interface where players can view and manage their champions, skins, chromas, summoner icons, ward skins, runes/perks, emotes, and custom item sets. Uses Web Components with Shadow DOM for encapsulation.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.dataBinding` | `Object` | DataBinding instance |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.webComponents` | `Object` | Web Components registry |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## Custom Element Registration System

### `getVarFromCSS(sheetName, varName)`

Extracts CSS variable values from a stylesheet.

| Parameter | Type | Description |
|-----------|------|-------------|
| `sheetName` | `string` | Stylesheet name |
| `varName` | `string` | CSS variable name (without `--` prefix) |

**Returns:** `string` — CSS variable value

```javascript
const bgColor = getVarFromCSS('main', 'background-color');
// Returns: "#1a1a2e"
```

### `populateShadow(element, template, stylesheet)`

Populates a shadow DOM element with template and styles.

| Parameter | Type | Description |
|-----------|------|-------------|
| `element` | `Element` | Shadow DOM host element |
| `template` | `HTMLTemplateElement` | Template to clone |
| `stylesheet` | `CSSStyleSheet` | Stylesheet to adopt |

```javascript
const host = document.createElement('my-component');
const template = document.querySelector('#my-template');
const stylesheet = new CSSStyleSheet();
stylesheet.replaceSync(`:host { display: block; }`);

populateShadow(host, template, stylesheet);
```

### `registerCustomElement(element)`

Registers a custom element with the browser.

| Parameter | Type | Description |
|-----------|------|-------------|
| `element` | `Object` | Element definition with `tag`, `class`, etc. |

```javascript
registerCustomElement({
    tag: 'my-component',
    class: MyComponentElement
});
```

### `registerCustomElementV1(element)`

Registers a V1 custom element (v1 spec).

| Parameter | Type | Description |
|-----------|------|-------------|
| `element` | `Object` | V1 element definition |

## SubDoc Class

Document context management for shadow DOM:

```javascript
class SubDoc {
    /**
     * @param {Document} doc - Parent document
     */
    constructor(doc) { /* ... */ }

    /**
     * Create an element in the sub-document context.
     * @param {string} tag - Element tag name
     * @returns {Element}
     */
    createElement(tag) { /* ... */ }

    /**
     * Query for elements within the sub-document.
     * @param {string} selector - CSS selector
     * @returns {Element[]}
     */
    querySelectorAll(selector) { /* ... */ }
}
```

## Translation Files

### Main (trans.json)

| Category | Keys | Description |
|----------|------|-------------|
| Champion Grid | mastery tooltips, ownership, roles, sorting | Champion collection view |
| Sub-navigation | champions, chromas, icons, wards, finishers, masteries, runes, emotes, items, skins, spells | Navigation tabs |

### Item Sets (trans-item-sets.json)

| Category | Description |
|----------|-------------|
| Item set management | UI for creating/editing custom item sets |

### Perks (trans-perks.json)

| Category | Description |
|----------|-------------|
| Rune page management | UI for creating/editing rune pages |

### Emote Panel (trans-emote-panel.json)

| Category | Description |
|----------|-------------|
| Emote wheel | UI for configuring emote wheel slots |

## Exported Registration Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `registerCustomElement` | `(config)` | Registers a single custom element with `document.registerElement` |
| `registerCustomElements` | `(configs)` | Registers multiple custom elements |
| `registerEmberApplication` | `(...)` | Registers an Ember application |
| `createEmberApplication` | `(...)` | Creates an Ember application |
| `getVarFromCSS` | `(cssText, varName)` | Extracts CSS variable from CSS text |
| `populateShadow` | `(element, template, css)` | Populates a shadow DOM |

## Exported Utility Classes

| Class | Description |
|-------|-------------|
| `SchemaContext` | Schema context for validation |
| `SchemaError` | Schema error class |
| `ValidationError` | Validation error class |
| `ValidatorResult` | Validator result class |
| `PerkValidationResult` | Perk validation result class |

## Exported Data Utility Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `addLootableProperty` | `(...)` | Adds lootable property to item |
| `addMasteryData` | `(...)` | Adds mastery data |
| `addPurchaseData` | `(...)` | Adds purchase data |
| `addSkinlineData` | `(...)` | Adds skinline data |
| `addSkinStaticData` | `(...)` | Adds skin static data |
| `addStoreData` | `(...)` | Adds store data |
| `buildEntity` | `(...)` | Builds an entity |
| `createMappingOfArrays` | `(...)` | Creates mapping of arrays |
| `orderMappingOfArrays` | `(...)` | Orders mapping of arrays |
| `deepCompareStrict` | `(a, b)` | Deep strict comparison |
| `flattenGroups` | `(groups)` | Flattens groups |

## Exported Sorting/Comparing Functions

| Function | Description |
|----------|-------------|
| `compareAcquisitionDate` | Compare by acquisition date |
| `compareAlphabeticalName` | Compare alphabetically by name |
| `compareChampionMastery` | Compare by champion mastery |
| `compareGroupAlphabetical` | Compare groups alphabetically |
| `compareGroupMostComplete` | Compare groups by most complete |
| `compareGroupMostRare` | Compare groups by rarest |
| `compareGroupTotalOwned` | Compare groups by total owned |
| `compareMilestonesPassed` | Compare by milestones passed |
| `compareOwnership` | Compare by ownership |
| `compareOwnershipNoTiebreaking` | Compare ownership without tiebreaking |
| `compareRecentlyPlayed` | Compare by recently played |
| `compareReleaseDate` | Compare by release date |
| `compareReleaseYear` | Compare by release year |
| `compareSeasonalChampionMastery` | Compare by seasonal mastery |
| `compareTier` | Compare by tier |

## Exported Grouping Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `groupAndSortByAcquisition` | `(...)` | Groups and sorts by acquisition |
| `groupAndSortByChampion` | `(...)` | Groups and sorts by champion |
| `groupAndSortByLetter` | `(...)` | Groups and sorts by letter |
| `groupAndSortByRelease` | `(...)` | Groups and sorts by release |
| `groupAndSortBySet` | `(...)` | Groups and sorts by set |
| `groupAndSortByTier` | `(...)` | Groups and sorts by tier |
| `groupByUniverse` | `(...)` | Groups by universe |
| `groupOwnership` | `(...)` | Groups ownership |
| `groupPositions` | `(...)` | Groups positions |
| `groupRoles` | `(...)` | Groups roles |
| `handleEsportsGroupAndSort` | `(...)` | Handles esports group and sort |
| `handleSetGroupAndSort` | `(...)` | Handles set group and sort |

## Exported Data Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `formatLocaleString` | `(...)` | Formats locale string |
| `getAllValues` | `(obj)` | Gets all values from object |
| `getDecimalPlaces` | `(num)` | Gets decimal places |
| `getIconPathFromSetReward` | `(...)` | Gets icon path from set reward |
| `getImagePathFromSetReward` | `(...)` | Gets image path from set reward |
| `getInventoryItemPurchaseDates` | `(...)` | Gets inventory item purchase dates |
| `getLastPurchaseDate` | `(...)` | Gets last purchase date |
| `getMasteryBannerBackgroundPath` | `(...)` | Gets mastery banner path |
| `getMasteryCrestAndBannerPath` | `(...)` | Gets mastery crest and banner path |
| `getNewItemSet` | `(...)` | Gets new item set |
| `getPerksPageResourceFromRecommendedPage` | `(...)` | Gets perks page resource |
| `getResourcePath` | `(...)` | Gets resource path |
| `getRuneRecommenderPagesData` | `(...)` | Gets rune recommender pages data |
| `getSkinAndChromaPurchaseDates` | `(...)` | Gets skin and chroma purchase dates |
| `getSkinRarity` | `(...)` | Gets skin rarity |
| `getUrfSpells` | `(...)` | Gets URF spells |
| `importSet` | `(...)` | Imports a set |
| `isBaseSkin` | `(skin)` | Checks if base skin |
| `isEligibleToUseSpells` | `(...)` | Checks if eligible to use spells |
| `isFlashOnF` | `(...)` | Checks if flash on F |
| `isPerkSelectionValid` | `(...)` | Checks if perk selection valid |
| `isPurchasable` | `(...)` | Checks if purchasable |
| `isValidStatModPerkSelection` | `(...)` | Checks if valid stat mod perk selection |
| `mergeBlocksAndItems` | `(...)` | Merges blocks and items |
| `normalizeKeybindingString` | `(...)` | Normalizes keybinding string |
| `normalizeSpellSelections` | `(...)` | Normalizes spell selections |
| `removeHoverEvents` | `(...)` | Removes hover events |
| `shouldActivateDeleteButton` | `(...)` | Checks if delete button should activate |
| `simpleFilter` | `(...)` | Simple filter function |
| `sortChampions` | `(...)` | Sorts champions |
| `sortStyles` | `(...)` | Sorts styles |
| `substituteSmite` | `(...)` | Substitutes smite |
| `suffixDuplicateName` | `(...)` | Suffixes duplicate name |
| `throwError` | `(message)` | Throws error |
| `ensureSmite` | `(...)` | Ensures smite |
| `ensureUltbookSpells` | `(...)` | Ensures ultimatebook spells |

## Key Constants

| Constant | Description |
|----------|-------------|
| `APP_NAME` | Application name |
| `EMBER_APP_NAME` | Ember application name |
| `CHAMPION_ITEM_HEIGHT` | Champion item height |
| `CHAMPION_ITEM_WIDTH` | Champion item width |
| `CHAMPION_OWNERSHIP_KEYS` | Champion ownership keys |
| `CHAMPION_POSITION_KEYS` | Champion position keys |
| `CHAMPION_ROLES` | Champion roles |
| `CHAMPIONS_ACCOUNT_SETTINGS_VERSION` | Champions account settings version |
| `CHROMA_ITEM_HEIGHT` | Chroma item height |
| `CHROMA_ITEM_WIDTH` | Chroma item width |
| `CHROMAS_ACCOUNT_SETTINGS_VERSION` | Chromas account settings version |
| `COLLECTION_VIEW_VIDEO_BASE_PATH` | Collection view video base path |
| `DEFAULT_ITEM_SLOTS` | Default item slots |
| `DEFAULT_SKINLINE_ID` | Default skin line ID |
| `DISABLED_ICONS` | Disabled icons |
| `EMOTE_SFX` | Emote SFX |
| `EMOTE_SLOTS` | Emote slots |
| `EMOTE_SLOTS_AS_LIST` | Emote slots as list |
| `EMPTY_AREA_SORTABLE_GROUP_NAME` | Empty area sortable group name |
| `EMPTY_EMOTE_SLOT_ITEM_ID` | Empty emote slot item ID |
| `ESPORTS_EVENT_GROUP_HEADING_HEIGHT` | Esports event group heading height |
| `FINISHER_ITEM_HEIGHT` | Finisher item height |
| `FINISHER_ITEM_WIDTH` | Finisher item width |
| `FINISHERS_ACCOUNT_SETTINGS_VERSION` | Finishers account settings version |
| `FIRST_PRIMARY_PERK_DRAWER_INDEX` | First primary perk drawer index |
| `FIRST_SECONDARY_PERK_DRAWER_INDEX` | First secondary perk drawer index |
| `GROUP_HEADING_HEIGHT` | Group heading height |
| `GROUP_HEADING_WIDTH` | Group heading width |
| `IMG_FOLDER` | Image folder |
| `IMPORT_FILE_SIZE_LIMIT` | Import file size limit |
| `INSPIRATION_STYLE_ID` | Inspiration style ID |
| `INVALID_CHAMPION_ID` | Invalid champion ID |
| `INVENTORY_OWNERSHIP_TYPE` | Inventory ownership type |
| `ITEM_BUILD_PATH_SORTABLE_GROUP_NAME` | Item build path group name |
| `ITEM_CATEGORY_FILTER_GROUPS` | Item category filter groups |
| `ITEM_EDITOR_BLOCKS_SORTABLE_GROUP_NAME` | Item editor blocks group name |
| `ITEM_GRID_SORTABLE_GROUP_NAME` | Item grid group name |
| `ITEM_MEDIA_TYPE` | Item media type |
| `ITEM_SET_JSON_SCHEMA` | Item set JSON schema |
| `ITEM_SET_RENAMING_DISABLED` | Item set renaming disabled |
| `ITEMS_PER_ROW` | Items per row |
| `LANE_TO_SMITE_REPLACEMENT_SPELL_ID` | Lane to smite replacement |
| `LCU_VIEWPORTS` | LCU viewports |
| `LOOT_ITEM_TYPES` | Loot item types |
| `MAX_BLOCKS_PER_ITEM_SET` | Max blocks per item set |
| `MAX_CHAMPION_ASSOCIATION_DISPLAY` | Max champion association display |
| `MAX_CHAMPION_SELECTOR_DISPLAY` | Max champion selector display |
| `MAX_ITEM_PER_BLOCK` | Max item per block |
| `MAX_ITEM_PER_PREFERRED_SLOT` | Max item per preferred slot |
| `MAX_ITEM_SETS_PER_PLAYER` | Max item sets per player |
| `MAX_THUMBNAILS_VISIBLE` | Max thumbnails visible |
| `NEXUS_FINISHER` | Nexus finisher |
| `POSITION_NONE` | Position none |
| `POSITION_SUPPORT` | Position support |
| `PREFERRED_SLOT_ID_MEDIA_TYPE` | Preferred slot ID media type |
| `PREFERRED_SLOTS_SORTABLE_GROUP_NAME` | Preferred slots group name |
| `PRIMARY_PERKS_INDEX` | Primary perks index |
| `PRIMARY_STYLE_DRAWER_INDEX` | Primary style drawer index |
| `RECENT_CHAMPION_NUM` | Recent champion number |
| `RENDER_EVENT_NAME` | Render event name |
| `RESTRICTED_PAGE_NAMES_ENABLED` | Restricted page names enabled |
| `SCROLLABLE_AUTO_SCROLL_SENSITIVITY` | Auto scroll sensitivity |
| `SCROLLABLE_AUTO_SCROLL_STEP` | Auto scroll step |
| `SCROLLABLE_ITEM_BLOCKS_RECT` | Scrollable item blocks rect |
| `SECONDARY_PERKS_INDEX` | Secondary perks index |
| `SECONDARY_STYLE_DRAWER_INDEX` | Secondary style drawer index |
| `SKIN_ITEM_HEIGHT` | Skin item height |
| `SKIN_ITEM_WIDTH` | Skin item width |
| `SKIN_TAGS` | Skin tags |
| `SKINS_ACCOUNT_SETTINGS_VERSION` | Skins account settings version |
| `SKINS_VIEWER_ASSET_BASE_PATH` | Skins viewer asset base path |
| `SKINS_VIEWER_PAW_SOURCE` | Skins viewer PAW source |
| `SLOT_TO_DISPLAY_MAP` | Slot to display map |
| `SLOT_TYPES` | Slot types |
| `SORT_OPTIONS` | Sort options |
| `SPELL_IDS` | Spell IDs |
| `SPELL_SFX` | Spell SFX |
| `SR_MAP_ID` | Summoner's Rift map ID |
| `STAT_MOD_PERK_DRAWER_INDEX` | Stat mod perk drawer index |
| `STAT_MOD_PERKS_INDEX` | Stat mod perks index |
| `STORE_INVENTORY_TYPE` | Store inventory type |
| `STORE_SUB_INVENTORY_TYPE` | Store sub inventory type |
| `STYLES_ORDER` | Styles order |
| `SUMMONER_ICON` | Summoner icon |
| `SUMMONER_ICON_ITEM_HEIGHT` | Summoner icon item height |
| `SUMMONER_ICON_ITEM_WIDTH` | Summoner icon item width |
| `SUMMONER_ICONS_ACCOUNT_SETTINGS_VERSION` | Summoner icons settings version |
| `TELEMETRY_EVENT_ID` | Telemetry event ID |
| `TELEMETRY_EVENT_ID_CLOSE` through `TELEMETRY_EVENT_ID_SET` | Telemetry event IDs |
| `TELEMETRY_EVENT_NAME` | Telemetry event name |
| `TELEMETRY_EVENT_SOURCE` | Telemetry event source |
| `TELEMETRY_EVENT_SOURCE_BROWSER` through `TELEMETRY_EVENT_SOURCE_SET` | Telemetry event sources |
| `TENCENT_REGION_NAME` | Tencent region name |
| `THUMBNAIL_ANIMATION_CACHE_SIZE` | Thumbnail animation cache size |
| `TITLE_LENGTH_LIMIT` | Title length limit |
| `TOTAL_PRIMARY_PERKS` | Total primary perks |
| `TOTAL_SECONDARY_PERKS` | Total secondary perks |
| `TOTAL_STAT_MOD_PERKS` | Total stat mod perks |
| `UNAVAILABLE_LOOT_ITEM_TAG` | Unavailable loot item tag |
| `UNIVERSE` | Universe |
| `UNIVERSE_GROUP_HEADING_HEIGHT` | Universe group heading height |
| `USER_ACTIVITIES` | User activities |
| `VALID_POSITIONS` | Valid positions |
| `WARD_ITEM_HEIGHT` | Ward item height |
| `WARD_ITEM_WIDTH` | Ward item width |
| `WARD_SKIN` | Ward skin |
| `WARDS_ACCOUNT_SETTINGS_VERSION` | Wards account settings version |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-champions/v1/inventories/{summonerId}/champions` | Owned champions |
| `/lol-champions/v1/inventories/{summonerId}/skins` | Owned skins |
| `/lol-perks/v1/pages` | Rune pages |
| `/lol-perks/v1/currentpage` | Current rune page |
| `/lol-emotes/v1/emote-grid` | Available emotes |
| `/lol-item-sets/v1/item-sets` | Custom item sets |
| `/lol-icons/v1/icons` | Summoner icons |
| `/lol-ward-skins/v1/list` | Ward skins |

## Integration Points

### With Web Components

Uses `webComponents.ShadowElement` as base class:

```javascript
class MyElement extends webComponents.ShadowElement {
    constructor() {
        super();
        // Shadow DOM setup
    }
}
```

### With Ember

Creates Ember application for complex UI:

```javascript
emberApplicationFactory.setFactoryDefinition({
    Application: Ember.Application.extend({
        rootElement: '#collections-root'
    })
});
```

## Usage Example

```javascript
// Access collections data
const champions = await dataBinding.get("/lol-champions/v1/inventories/12345/champions");

// Get rune pages
const runePages = await dataBinding.get("/lol-perks/v1/pages");

// Create custom item set
await fetch("/lol-item-sets/v1/item-sets", {
    method: 'POST',
    body: JSON.stringify({
        title: "My Build",
        blocks: [{
            items: [{ id: 3031, count: 1 }]
        }]
    })
});

// Update emote wheel
await fetch("/lol-emotes/v1/emote-wheel", {
    method: 'PUT',
    body: JSON.stringify({
        slots: [emoteId1, emoteId2, emoteId3, emoteId4]
    })
});
```

## Notes

- Collections is lazy-loaded (on-demand)
- Uses Shadow DOM for style encapsulation
- Supports multiple collection categories
- Integrates with Web Components system
- Custom item sets are synced to server
