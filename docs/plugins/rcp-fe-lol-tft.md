# rcp-fe-lol-tft

!!! info "Feature Plugin"
    **TFT main UI** — handles Teamfight Tactics home, navigation, battle pass, ranked, and event integration.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-tft` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Translation Files** | 4 (main, troves, skill-tree, rotational-shop) |
| **Role** | TFT Main Interface |

## Purpose

Provides the main Teamfight Tactics interface including home screen, navigation, battle pass, ranked play, event hubs, and all TFT-specific features. This is the primary plugin for the TFT game mode.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.DataBinding` | `Function` | DataBinding constructor |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.audioPlugin` | `Object` | Audio plugin for sounds |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## Exported Constants

### Binding Paths

| Constant | Value | Description |
|----------|-------|-------------|
| `TFT_BINDING_PATH` | — | TFT data binding path |

### Game Mode

| Constant | Value | Description |
|----------|-------|-------------|
| `TFT_GAME_MODE` | — | TFT game mode identifier |
| `TFT_GAME_SELECT_CATEGORY` | — | Game select category |
| `TFT_GAME_SELECT_MODE_GROUP` | — | Mode group identifier |

### Map and Queue

| Constant | Value | Description |
|----------|-------|-------------|
| `TFT_MAP_ID` | — | TFT map identifier |
| `TFT_RANKED_QUEUE_TYPE` | — | Ranked queue type |
| `TFT_NORMAL_QUEUE_TYPE` | — | Normal queue type |
| `TFT_PROMETHIUM_QUEUE_ID` | — | Promethium queue ID |

### Routes

| Constant | Value | Description |
|----------|-------|-------------|
| `TFT_HOME_ROUTE` | — | Home route |
| `TFT_INDEX_ROUTE` | — | Index route |
| `TFT_NEWS_ROUTE` | — | News route |
| `TFT_MATCH_HISTORY_ROUTE` | — | Match history route |
| `TFT_EVENT_ROUTE` | — | Event route |
| `TFT_ROTATIONAL_SHOP_ROUTE` | — | Rotational shop route |
| `TFT_TROVES_ROUTE` | — | Troves route |
| `TFT_TEST_ROUTE` | — | Test route |
| `TFT_WEBLINK_SUBNAV_ROUTE` | — | Web link subnav route |

### Navigation

| Constant | Value | Description |
|----------|-------|-------------|
| `TFT_MENU_ENTRY_SOURCES` | — | Navigation entry sources |

### Event Hub

| Constant | Value | Description |
|----------|-------|-------------|
| `TFT_EVENT_HUB_DEFAULT_ID` | — | Default event hub ID |
| `TFT_EVENT_HUB_ASSETS_DEFAULT_KEY` | — | Default assets key |

### Telemetry

| Constant | Value | Description |
|----------|-------|-------------|
| `TFT_TELEMETRY_EVENT` | — | Telemetry event name |

### Sound Effects

| Constant | Value | Description |
|----------|-------|-------------|
| `TFT_BUTTON_CLICK_SFX_PATH` | — | Button click sound |
| `TFT_BUTTON_HOVER_SFX_PATH` | — | Button hover sound |
| `TFT_TACTICIAN_HOVER_SFX_PATH` | — | Tactician hover sound |
| `TFT_TACTICIAN_HOVER_LOOP_SFX_PATH` | — | Tactician hover loop |
| `TFT_STORE_PROMO_HOVER_SFX_PATH` | — | Store promo hover |
| `TFT_STORE_PROMO_CLICK_SFX_PATH` | — | Store promo click |
| `TFT_TEAM_PLANNER_BUTTON_HOVER_SFX_PATH` | — | Team planner hover |
| `TFT_TEAM_PLANNER_BUTTON_DOWN_SFX_PATH` | — | Team planner click |

### XP

| Constant | Value | Description |
|----------|-------|-------------|
| `XP_GAIN_STR` | — | XP gain string |
| `XP_GAIN_SFX_PATH` | — | XP gain sound |
| `XP_BAR_IMAGES_PATH` | — | XP bar images path |

### Other

| Constant | Value | Description |
|----------|-------|-------------|
| `soundsRoot` | — | Sound asset root path |

### Functions

```javascript
/**
 * Get Spine animation names for TFT event hub background.
 * @returns {Object} Animation name mappings
 */
function getTftEventHubSpineBackgroundAnimationNames() { /* ... */ }
```

## Translation Files

### Main (trans.json)

| Category | Description |
|----------|-------------|
| Navigation | TFT menu navigation |
| Battle pass | Battle pass progression |
| Set revivals | Set revival features |
| Event tabs | Event tab labels |
| Rank system | Ranked TFT |
| Tactical emote wheel | Emote wheel |

### Troves (trans-troves.json)

| Category | Description |
|----------|-------------|
| Treasure trove | Troves UI |

### Skill Tree (trans-skill-tree.json)

| Category | Description |
|----------|-------------|
| Skill tree | Skill tree progression |

### Rotational Shop (trans-rotational-shop.json)

| Category | Description |
|----------|-------------|
| Rotational shop | Rotating item shop |

## Exported Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `autoClaimRewards` | `(...)` | Auto-claims available rewards |
| `filterStoreItems` | `(...)` | Filters store items |
| `findCatalogEntry` | `(...)` | Finds a catalog entry |
| `getCurrencyQuantityTraKey` | `(...)` | Gets currency quantity translation key |
| `getCurrencyTraKey` | `(...)` | Gets currency translation key |
| `getDiscountedCostForCurrency` | `(...)` | Calculates discounted cost |
| `getGameKeyFromGameMode` | `(gameMode)` | Gets game key from game mode |
| `getInsufficentCurrencyTraKey` | `(...)` | Gets insufficient currency tra key |
| `getItemID` | `(...)` | Gets item ID |
| `getPaymentDetails` | `(...)` | Gets payment details |
| `getTftEventHubSpineBackgroundAnimationNames` | `(...)` | Gets TFT event hub spine animation names |
| `sortGroupedItems` | `(...)` | Sorts grouped items |
| `trackButtonClicked` | `(...)` | Telemetry: button clicked |
| `trackButtonClickedGeneric` | `(...)` | Telemetry: generic button clicked |
| `trackClickRotationalShopCategory` | `(...)` | Telemetry: rotation shop category click |
| `trackClickRotationalShopEntry` | `(...)` | Telemetry: rotation shop entry click |
| `trackClosedModal` | `(...)` | Telemetry: modal closed |
| `trackClosedPage` | `(...)` | Telemetry: page closed |
| `trackCloseRotationalShop` | `(...)` | Telemetry: rotation shop close |
| `trackCloseTroves` | `(...)` | Telemetry: troves close |
| `trackCurrencyGained` | `(...)` | Telemetry: currency gained |
| `trackCurrencySpent` | `(...)` | Telemetry: currency spent |
| `trackErrorRedeem` | `(...)` | Telemetry: redeem error |
| `trackEventHubClose` | `(...)` | Telemetry: event hub close |
| `trackEventHubDailyLoginClaim` | `(...)` | Telemetry: daily login claim |
| `trackEventHubDailyLoginClaimAllClick` | `(...)` | Telemetry: daily login claim all |
| `trackEventHubDailyLoginModuleOpen` | `(...)` | Telemetry: daily login module open |
| `trackEventHubEventPassButtonClick` | `(...)` | Telemetry: event pass button |
| `trackEventHubIntroModalOpen` | `(...)` | Telemetry: intro modal open |
| `trackEventHubMissionChainComplete` | `(...)` | Telemetry: mission chain complete |
| `trackEventHubOpen` | `(...)` | Telemetry: event hub open |
| `trackEventHubPlayerSupportButtonClick` | `(...)` | Telemetry: player support button |
| `trackEventHubPlayGameModeButtonClick` | `(...)` | Telemetry: play game mode button |
| `trackEventHubTreasureRealmButtonClick` | `(...)` | Telemetry: treasure realm button |
| `trackEventPassClaim` | `(...)` | Telemetry: event pass claim |
| `trackMilestoneRewardsTroves` | `(...)` | Telemetry: milestone rewards troves |
| `trackOpenedModal` | `(...)` | Telemetry: modal opened |
| `trackOpenedPage` | `(...)` | Telemetry: page opened |
| `trackOpenRotationalShop` | `(...)` | Telemetry: rotation shop open |
| `trackOpenTroves` | `(...)` | Telemetry: troves open |
| `trackRollRewardTroves` | `(...)` | Telemetry: roll reward troves |
| `trackRotationalShopPreviewButtonClicked` | `(...)` | Telemetry: rotation shop preview button |
| `trackRotationalShopPreviewThumbnailExpandClicked` | `(...)` | Telemetry: rotation shop thumbnail expand |
| `trackRotationalShopRefundButtonClicked` | `(...)` | Telemetry: rotation shop refund button |
| `trackSkillTreeRewardUnlocked` | `(...)` | Telemetry: skill tree reward unlocked |
| `trackTrovesPreviewButtonClicked` | `(...)` | Telemetry: troves preview button |
| `updateRotationalShopButton` | `(...)` | Updates rotation shop button |
| `updateRotationalShopConfirmDialog` | `(...)` | Updates rotation shop confirm dialog |

## Additional Constants

| Constant | Description |
|----------|-------------|
| `PLUGIN_NAME` | TFT plugin name |
| `SERVICE_ENDPOINTS` | Service endpoints map |
| `MILESTONE_ENDPOINTS` | Milestone endpoints map |
| `SETTINGS_PATH` | Settings path |
| `INVENTORY_TYPES` | Inventory types |
| `ITEM_TYPE_FRAME_DEFINITIONS` | Item type frame definitions |
| `ITEM_TYPE_ORDERS` | Item type orders |
| `ITEM_TYPES` | Item types |
| `PHASE` | Phase constants |
| `TELEMETRY_EVENT_KEY` | Telemetry event key |
| `TELEMETRY_TABLE_NAME` | Telemetry table name |
| `TFT_CONTENT_ITEM_TYPE_ID` | Content item type ID |
| `TFT_CONTENT_TAG_RARITY` | Content tag rarity |
| `TFT_RARITY_ENUM` | Rarity enum |
| `TFT_SKILL_TREE_ASSETS_KEY` | Skill tree assets key |
| `TFT_SKILL_TREE_DIVISIONS_PER_RANK` | Divisions per rank |
| `TFT_SKILL_TREE_MOCK_LEADERBOARD_PAGE_SIZE` | Mock leaderboard page size |
| `TFT_SKILL_TREE_NUMBER_OF_APEX_RANK` | Number of apex ranks |
| `TFT_SKILL_TREE_SCROLL_DELAY` | Skill tree scroll delay |
| `TFT_SKILL_TREE_STATUS` | Skill tree status |
| `TFT_SKILL_TREE_VISIONARY_RANK` | Visionary rank |
| `TFT_ROTATIONAL_SHOP_ASSETS_KEY` | Rotation shop assets key |
| `TFT_ROTATIONAL_SHOP_BACKGROUND_ASSET_KEYS` | Rotation shop background keys |
| `TFT_ROTATIONAL_SHOP_CURRENCIES` | Rotation shop currencies |
| `TFT_ROTATIONAL_SHOP_DEFAULT_NAVS` | Rotation shop default navs |
| `TFT_ROTATIONAL_SHOP_FILTER_TYPE_IDS` | Rotation shop filter type IDs |
| `TFT_ROTATIONAL_SHOP_FILTERS` | Rotation shop filters |
| `TFT_ROTATIONAL_SHOP_GDS_ASSETS_KEY` | Rotation shop GDS assets key |
| `TFT_ROTATIONAL_SHOP_GROUPS` | Rotation shop groups |
| `TFT_ROTATIONAL_SHOP_TILE_VFX` | Rotation shop tile VFX |
| `TFT_ROTATIONAL_SHOP_TILE_VFX_MAP` | Rotation shop tile VFX map |
| `TFT_ROTATIONAL_SHOP_VERSIONS` | Rotation shop versions |
| `TFT_TROVES_GDS_PROMO_ASSETS_KEY` | Troves GDS promo assets key |
| `TFT_TROVES_TOKENS_WALLETS_KEY` | Troves tokens wallets key |
| `TROVES_TOKEN_DEFAULT_MAX_QUANTITY` | Troves token max quantity |
| `TROVES_TOKEN_DEFAULT_QUANTITY` | Troves token default quantity |
| `TELEMETRY_TFT_EVENT_PROMO_CLICKED` | Telemetry: event promo clicked |
| `TELEMETRY_TFT_PASS_UPGRADE_CLICKED` | Telemetry: pass upgrade clicked |
| `TELEMETRY_TFT_STORE_PROMO_CLICKED` | Telemetry: store promo clicked |
| `TELEMETRY_TFT_SUB_NAV_CLICKED` | Telemetry: subnav clicked |
| `AUDIO_CHANNELS` | Audio channels |
| `SOUND_UX_CHANNEL` | Sound UX channel |
| `MUSIC` | Music paths |
| `SFX` | Sound effects |
| `BATTLEPASS_LOTTIE_PATH` | Battle pass Lottie path |
| `LVL_UP_SFX_PATH` | Level up SFX path |
| `LVL_UP_STR` | Level up string |
| `DEFAULT_HUB_BACKGROUND_URL` | Default hub background URL |
| `QUICK_PLAY_CLICK_SFX_PATH` | Quick play click SFX path |
| `QUICK_PLAY_HOVER_SFX_PATH` | Quick play hover SFX path |
| `CAP_OWNERSHIP_COMPENSATION_MODE_FAIL` | Cap ownership compensation fail |
| `CAP_STATUS_COMPLETE` | Cap status complete |
| `CAP_STATUS_CREATED` | Cap status created |
| `CAP_STATUS_FAILED` | Cap status failed |
| `CAP_STATUS_REFUNDABLE` | Cap status refundable |
| `CEREMONIES_DUPLICATE_CURRENCY_AMOUNTS` | Ceremonies duplicate currency amounts |
| `CEREMONY_STATE_CURRENCY` | Ceremony state currency |
| `CEREMONY_STATE_HIGHLIGHT` | Ceremony state highlight |
| `CEREMONY_STATE_NONE` | Ceremony state none |
| `CEREMONY_STATE_PORTAL` | Ceremony state portal |
| `CEREMONY_STATE_STANDARD` | Ceremony state standard |
| `BOUNTY_TYPE_DUAL_BOUNTY` | Bounty type dual bounty |
| `BP_V2_MILESTONE_ACTIVE` | BP v2 milestone active |
| `BP_V2_MILESTONE_CLAIMABLE` | BP v2 milestone claimable |
| `BP_V2_MILESTONE_COMPLETE` | BP v2 milestone complete |
| `BP_V2_MILESTONE_REWARDABLE` | BP v2 milestone rewardable |
| `BP_V2_MILESTONE_UPCOMING` | BP v2 milestone upcoming |
| `BUDDY_ITEM_TYPE_ID` | Buddy item type ID |
| `GDS_TROVES_BACKGROUND_ASSET_KEY` | GDS troves background asset key |
| `HIGHLIGHT_SEGMENT_PAUSE_OFFSET_MS` | Highlight segment pause offset |
| `HIGHLIGHT_SLIDER_VALUE_MULTI_EPIC` | Highlight slider multi epic |
| `HIGHLIGHT_SLIDER_VALUE_MULTI_MYTHIC` | Highlight slider multi mythic |
| `HIGHLIGHT_SLIDER_VALUE_SINGLE_EPIC` | Highlight slider single epic |
| `HIGHLIGHT_SLIDER_VALUE_SINGLE_MYTHIC` | Highlight slider single mythic |
| `PULL_TYPE_MULTI` | Pull type multi |
| `PULL_TYPE_MYTHIC` | Pull type mythic |
| `PULL_TYPE_SINGLE` | Pull type single |
| `ROLL_REWARD_RARITY_EPIC` | Roll reward rarity epic |
| `ROLL_REWARD_RARITY_LEGENDARY` | Roll reward rarity legendary |
| `ROLL_REWARD_RARITY_MYTHIC` | Roll reward rarity mythic |
| `ROLL_REWARD_RARITY_RARE` | Roll reward rarity rare |
| `ROLL_REWARD_RARITY_STRING_EPIC` | Roll reward rarity string epic |
| `ROLL_REWARD_RARITY_STRING_LEGENDARY` | Roll reward rarity string legendary |
| `ROLL_REWARD_RARITY_STRING_MYTHIC` | Roll reward rarity string mythic |
| `ROLL_REWARD_RARITY_STRING_RARE` | Roll reward rarity string rare |
| `MULTI_ROLL_COUNT` | Multi roll count |
| `SINGLE_ROLL_COUNT` | Single roll count |
| `STAR_LEVEL_1` through `STAR_LEVEL_3` | Star level constants |
| `ROTATIONAL_SHOP_CURRENCY_IMAGE_PATHS` | Rotation shop currency images |
| `ROTATIONAL_SHOP_STORE_TILE_CURRENCY_IMAGE_PATHS` | Rotation shop tile currency images |
| `SKILL_TREE_REWARD_CLAIM_FEEDBACK` | Skill tree reward claim feedback |
| `TIME_CONVERSIONS` | Time conversion constants |
| `TIME_UNITS` | Time unit constants |
| `DAY_IN_MS` | Milliseconds in a day |
| `HOUR_IN_MS` | Milliseconds in an hour |
| `MINUTE_IN_MS` | Milliseconds in a minute |
| `SECOND_IN_MS` | Milliseconds in a second |
| `MAX_WAITING_TIME_IN_MS` | Max waiting time |
| `MISSION_STATUS_COMPLETED` | Mission status completed |
| `UNKNOWN_TFT_TAB_ROUTE_INDEX` | Unknown TFT tab route index |
| `DEFAULT_ROUTE_IDENTIFIER` | Default route identifier |
| `DEFAULT_TAB_COUNT_WITHOUT_EVENT` | Default tab count without event |
| `SUMMONER_PATH` | Summoner path |
| `DEFAULT_TELEMETRY_TABLE` | Default telemetry table |
| `PCS_TELEMETRY_TABLE` | PCS telemetry table |
| `WEBLINKSUBNAV_REVIVAL_LEADERBOARD` | Weblink subnav revival leaderboard |
| `TYPE_ID_COMPANION` | Type ID companion |
| `TYPE_ID_DAMAGESKIN` | Type ID damage skin |
| `TYPE_ID_MAPSKIN` | Type ID map skin |
| `TYPE_ID_MYTHICMEDALLION` | Type ID mythic medallion |
| `TYPE_ID_REALMCRYSTAL` | Type ID realm crystal |
| `TYPE_ID_STARSHARDS` | Type ID star shards |
| `TYPE_ID_TO_MILESTONE_SLIDER_VALUE` | Type ID to milestone slider value |
| `TYPE_ID_TREASURE_TOKEN` | Type ID treasure token |
| `TYPE_CURRENCIES` | Type currencies |
| `UV_TYPE_DEFINITIONS` | UV type definitions |
| `RARITY_ORDER` | Rarity order |
| `SetCoreName` | Core name |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-tft/v1/state` | TFT game state |
| `/lol-tft/v1/match-history` | TFT match history |
| `/lol-tft/v1/ranked` | TFT ranked stats |
| `/lol-tft/v1/battlepass` | Battle pass progress |
| `/lol-tft/v1/tactician` | Tactician data |

## Integration Points

### With rcp-fe-lol-navigation

Registers TFT as a navigation destination.

### With rcp-fe-lol-event-hub

Integrates TFT events.

### With rcp-fe-lol-tft-promethium

Integrates Promethium game mode.

### With rcp-fe-lol-tft-troves

Integrates Troves feature.

## Usage Example

```javascript
// Get TFT state
const state = await dataBinding.get("/lol-tft/v1/state");

// Get match history
const matches = await dataBinding.get("/lol-tft/v1/match-history");

// Get ranked stats
const ranked = await dataBinding.get("/lol-tft/v1/ranked");

// Get battle pass progress
const battlepass = await dataBinding.get("/lol-tft/v1/battlepass");
```

## Notes

- TFT is lazy-loaded (on-demand)
- Primary plugin for TFT game mode
- Includes multiple sub-features (troves, skill tree, rotational shop)
- Manages TFT-specific navigation
- Integrates with event system
