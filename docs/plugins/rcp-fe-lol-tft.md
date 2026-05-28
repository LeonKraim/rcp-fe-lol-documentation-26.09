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
