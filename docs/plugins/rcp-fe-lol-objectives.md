# rcp-fe-lol-objectives

!!! info "Feature Plugin"
    **Missions and objectives** — season pass, event hubs, and rewards.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-objectives` |
| **JS Size** | 147 KB |
| **CSS Size** | 61 KB |
| **Dependencies** | 7 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

Manages the missions/objectives system including season passes, event hubs, mastery groups, and reward tracking.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-ember-libs` | Ember.js framework |
| `rcp-fe-lol-l10n` | Localization |
| `rcp-fe-lol-paw` | In-client purchases |
| `rcp-fe-lol-shared-components` | Shared UI components |
| `rcp-fe-lol-uikit` | UI component library |

---

## Constants

### Core Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `APP_NAME` | `"rcp-fe-lol-objectives"` | Application name |
| `APPLICATION_ROUTE_NAME` | `"rcp-fe-lol-objectives"` | Route name for the objectives view |
| `DEFAULT_MASTERY_GROUP_NAME` | `"Mastery_Non_Pooled_Objectives"` | Default mastery group identifier |
| `OBJECTIVES_PLAYER_PREFERENCES` | `"/lol-settings/v2/account/LCUPreferences/objectives"` | Player preferences storage path |
| `SEASON_PASS` | `"kSeasonPass"` | Season pass key |
| `SEASON_PASS_PREMIUM` | `"PREMIUM"` | Premium pass type |
| `TELEMETRY_ORIGIN_OBJECTIVES` | `"objectives_modal"` | Telemetry origin identifier |
| `EXPIRATION_TIME_48HRS_MS` | `172800000` | 48 hours in milliseconds |

### `ACTIVE_MISSION_DISPLAY_STATUS_V2`

| Key | Description |
|-----|-------------|
| `ACTIVE_MISSION_DISPLAY_STATUS_V2` | Current display status for active missions |

### `CURRENCY_REWARD_TYPES`

| Key | Description |
|-----|-------------|
| `CURRENCY_REWARD_TYPES` | Types of currency rewards (BE, RP, event tokens) |

### `EVENT_HUB_TYPE_OVERRIDE_LOCATION`

| Key | Description |
|-----|-------------|
| `EVENT_HUB_TYPE_OVERRIDE_LOCATION` | Override location for event hub types |

### `GAMEPHASE`

| Key | Description |
|-----|-------------|
| `GAMEPHASE` | Current game phase (lobby, in-game, post-game) |

### `GAMEPHASE_OBJECTIVES_BANNER_DEEPLINK_ALLOWED`

| Key | Description |
|-----|-------------|
| `GAMEPHASE_OBJECTIVES_BANNER_DEEPLINK_ALLOWED` | Game phases where objectives banner deeplinks are allowed |

### `MISSION_EXPRESSION_TYPE`

| Key | Description |
|-----|-------------|
| `MISSION_EXPRESSION_TYPE` | Mission expression types for condition evaluation |

### `MISSION_EXPRESSION_TYPE_SEARCH_SAFE`

| Key | Description |
|-----|-------------|
| `MISSION_EXPRESSION_TYPE_SEARCH_SAFE` | Search-safe mission expression types |

### `MISSIONS_STATUS`

| Key | Description |
|-----|-------------|
| `MISSIONS_STATUS` | Mission status values (active, completed, expired) |

### `OBJECTIVE_DIVIDER_ENUM`

| Key | Description |
|-----|-------------|
| `OBJECTIVE_DIVIDER_ENUM` | Enum for visual dividers between objectives |

### `OBJECTIVE_MISSION_TYPES`

| Key | Description |
|-----|-------------|
| `OBJECTIVE_MISSION_TYPES` | Types of objective missions (repeating, one-time) |

### `OBJECTIVE_TOOLTIP_ICON_TYPE`

| Key | Description |
|-----|-------------|
| `OBJECTIVE_TOOLTIP_ICON_TYPE` | Icon types for objective tooltips |

### `OBJECTIVES_GAME_TABS`

| Key | Description |
|-----|-------------|
| `OBJECTIVES_GAME_TABS` | Available tabs in the objectives game view |

### `OBJECTIVES_GAME_TAB_ASSETS_STATES`

| Key | Description |
|-----|-------------|
| `OBJECTIVES_GAME_TAB_ASSETS_STATES` | Asset states for game tabs (default, hover, active) |

### `OBJECTIVES_GROUP_HEADER_PADDING`

| Key | Description |
|-----|-------------|
| `OBJECTIVES_GROUP_HEADER_PADDING` | Padding values for objective group headers |

### `REWARD_TOOLTIP_STYLE_ENUM`

| Key | Description |
|-----|-------------|
| `REWARD_TOOLTIP_STYLE_ENUM` | Enum for reward tooltip visual styles |

### `REWARD_TYPE`

| Key | Description |
|-----|-------------|
| `REWARD_TYPE` | Types of rewards (IP, BE, skin, champion, etc.) |

### `SFX`

| Key | Description |
|-----|-------------|
| `SFX` | Sound effects identifiers for objectives UI |

### `TELEMETRY_EVENTS`

| Key | Description |
|-----|-------------|
| `TELEMETRY_EVENTS` | Telemetry event identifiers for analytics |

### `TELEMETRY_TYPE`

| Key | Description |
|-----|-------------|
| `TELEMETRY_TYPE` | Telemetry type classifications |

### `TFT_PASS_TYPE`

| Key | Description |
|-----|-------------|
| `TFT_PASS_TYPE` | TFT-specific pass types |

### `TFT_PASS_TYPE_TO_ROUTE`

| Key | Description |
|-----|-------------|
| `TFT_PASS_TYPE_TO_ROUTE` | Mapping from TFT pass types to routes |

---

## Functions

### `getObjectiveGameTab()`

Returns the current objective game tab.

**Returns:** The current objective game tab object.

```javascript
const tab = objectivesPlugin.getObjectiveGameTab();
```

### `getRewardTooltipStyle(rewardType)`

Returns the tooltip style enum for a given reward type.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `rewardType` | `string` | Yes | The reward type to get style for |

**Returns:** `REWARD_TOOLTIP_STYLE_ENUM` — the tooltip style for the reward type.

```javascript
const style = getRewardTooltipStyle("CHAMPION");
```

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-missions/v1/player` | Player missions — active and completed missions |
| `/lol-missions` | Missions data — all available missions |
| `/lol-gameflow/v1/session` | Game flow session — current game phase |
| `/lol-game-data` | Game data — static game data including mission definitions |
| `/lol-event-hub` | Event hub — active events and event currency |
| `/lol-settings/v2` | Settings — player preferences including objectives settings |
| `/lol-maps` | Maps data — map information for mission display |
| `/lol-client-config` | Client config — client configuration |

---

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Missions Manager | Mission tracking and display |
| Event Hub Integration | Event hub data |
| Pass Manager | Season pass management |
| Mastery Group Manager | Mastery group organization |
| Telemetry | Analytics tracking |

---

## Events

| Event | Purpose |
|-------|---------|
| `pass-clicked` | Pass clicked by user |
| `pass-hover` | Pass hovered by user |
| `scroll` | Scroll event in objectives panel |

---

## Code Example

```javascript
// Get player missions
const missions = await objectivesPlugin.db.get("/lol-missions/v1/player");

// Get objective game tab
const tab = objectivesPlugin.getObjectiveGameTab();

// Check season pass status
const pass = await objectivesPlugin.db.get("/lol-event-hub");

// Get reward tooltip style
const style = getRewardTooltipStyle("CHAMPION");

// Access player preferences
const prefs = await objectivesPlugin.db.get(
    "/lol-settings/v2/account/LCUPreferences/objectives"
);
```
