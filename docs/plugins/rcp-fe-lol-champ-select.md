# rcp-fe-lol-champ-select

!!! info "Feature Plugin"
    **Champion select UI** — handles all champion selection, banning, trading, and pre-game lobby functionality.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-champ-select` |
| **Type** | Feature |
| **Loading** | Non-lazy |
| **Aliases** | None |
| **Translation Keys** | 316 |
| **Role** | Champion Select Interface |

## Purpose

Provides the complete champion select experience including champion grid, banning, pick/ban animations, trading, position assignment, battle boost, and lobby management. Integrates with the champ-select backend API via DataBinding.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.dataBinding` | `Object` | DataBinding instance |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.UiKitPlugin` | `Object` | UI component library |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |
| `deps.logger` | `Object` | Logging service |

## Translation Keys

### Position Assignment

| Key | Description |
|-----|-------------|
| `assigned_position_title` | Position assigned header |
| `assigned_position_title_autofill` | Autofill position header |

### Champion Selection

| Key | Description |
|-----|-------------|
| `banning_champion` | Banning phase text |
| `ban_button` | Ban button label |
| `vote_button` | Vote button label |
| `champion_favorite` | Favorite champion indicator |

### Battle Boost

| Key | Description |
|-----|-------------|
| `boost_button_double_skin` | Double skin boost button |
| `boost_modal_title` | Boost modal header |
| `boost_modal_message` | Boost modal description |

### Bravery Mode (Cherry)

| Key | Description |
|-----|-------------|
| `bravery-champion-grid-label` | Champion grid label |
| `bravery-champion-selected-title` | Selected champion title |
| `cherry_map_size_label` | Map size label |
| `cherry_subteam_display_name_*` | Subteam display names |

### Card Select System

| Key Pattern | Description |
|-------------|-------------|
| `card-class-*` | Champion class icons |
| `card-state-*` | Card state labels |

## Visual Assets

### Card Select Images

| Asset | Path | Description |
|-------|------|-------------|
| Assassin icon | `images/card-select/class-assassin.png` | Assassin class icon |
| Fighter icon | `images/card-select/class-fighter.png` | Fighter class icon |
| Mage icon | `images/card-select/class-mage.png` | Mage class icon |
| Marksman icon | `images/card-select/class-marksman.png` | Marksman class icon |
| Support icon | `images/card-select/class-support.png` | Support class icon |
| Tank icon | `images/card-select/class-tank.png` | Tank class icon |

### Trade System

| Asset | Path | Description |
|-------|------|-------------|
| Trade borders | `images/trades/` | Trade request border assets |

### Ban System

| Asset | Path | Description |
|-------|------|-------------|
| Ban icons | `images/team-bans/` | Ban phase icons |

### Summoner Object

| Asset | Path | Description |
|-------|------|-------------|
| Mask/ring | `images/summoner-object/` | Summoner object mask and ring assets |

## Animation Videos

### Champion Ring

| Asset | Path | Description |
|-------|------|-------------|
| Ban circle | `video/champion-ring/` | Ban circle slash animations |

### Position Assignment

| Asset | Path | Description |
|-------|------|-------------|
| North top | `video/position-assignment/north-top.webm` | Position path animation |
| South top | `video/position-assignment/south-top.webm` | Position path animation |
| Mid | `video/position-assignment/mid.webm` | Position path animation |
| Bot | `video/position-assignment/bot.webm` | Position path animation |
| Jungle | `video/position-assignment/jungle.webm` | Position path animation |

### Summoner Object Animations

| Asset | Path | Description |
|-------|------|-------------|
| Blue idle | `video/summoner-object/blue-idle.webm` | Blue team idle animation |
| Blue intro | `video/summoner-object/blue-intro.webm` | Blue team intro animation |
| Blue outro | `video/summoner-object/blue-outro.webm` | Blue team outro animation |
| Red idle | `video/summoner-object/red-idle.webm` | Red team idle animation |
| Red intro | `video/summoner-object/red-intro.webm` | Red team intro animation |
| Red outro | `video/summoner-object/red-outro.webm` | Red team outro animation |
| Gold idle | `video/summoner-object/gold-idle.webm` | Gold idle animation |
| Gold intro | `video/summoner-object/gold-intro.webm` | Gold intro animation |
| Gold outro | `video/summoner-object/gold-outro.webm` | Gold outro animation |
| Magic action | `video/summoner-object/magic-action.webm` | Magic action animation |

### Lock-in Button

| Asset | Path | Description |
|-------|------|-------------|
| Lock-in states | `video/lock-in/` | Lock-in button state animations |

### Cherry/Bravery Mode

| Asset | Path | Description |
|-------|------|-------------|
| Animated splash | `video/cherry/` | Bravery mode animated splash |

### Card Select

| Asset | Path | Description |
|-------|------|-------------|
| State animations | `video/card-select/` | Card select state animations |

## Exported Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `createFullScreenModal` | `(options)` | Creates a full-screen modal |
| `createRootComponent` | `(options)` | Creates root component |
| `getAccountSetting` | `(path)` | Gets account setting |
| `getEmberApplicationArguments` | `(...)` | Gets Ember application arguments |
| `getGameKeyFromGameMode` | `(gameMode)` | Gets game key from game mode |
| `getGameModeSubteamDisplayData` | `(gameMode)` | Gets game mode subteam display data |
| `getOngoingSwapServiceCallPath` | `(...)` | Gets ongoing swap service call path |
| `getSoundOptionsForGameMode` | `(gameMode)` | Gets sound options for game mode |
| `getSwapServiceCallPath` | `(...)` | Gets swap service call path |
| `initSubComponents` | `(...)` | Initializes sub-components |
| `saveAccountSetting` | `(path, value)` | Saves account setting |
| `swapTypeToTelemetrySwapType` | `(swapType)` | Converts swap type to telemetry type |
| `useEmotesApi` | `(...)` | Uses emotes API |
| `usePerksApi` | `(...)` | Uses perks API |
| `simpleFilter` | `(...)` | Simple filter function |

## Exported Components

| Component | Description |
|-----------|-------------|
| `ChampionCardComponent` | Champion card component |
| `ChampionCardSelectComponent` | Champion card select component |
| `ViewChampionClass` | View champion class component |
| `PositionFilter` | Position filter component |
| `MapVideos` | Map videos component |
| `PositionAssignmentPinVideos` | Position assignment pin videos |
| `PositionAssignmentPreloadVideos` | Position assignment preload videos |
| `RoleFilter` | Role filter component |

## Additional Constants

| Constant | Description |
|----------|-------------|
| `EMBER_APP_NAME` | Ember application name |
| `ANIMATION_STATES` | Animation state constants |
| `BRAVERY_CHAMP` | Bravery champion constant |
| `CEREMONIES` | Ceremonies configuration |
| `CHAMP_SELECT_PAW_SOURCE` | PAW source for champ select |
| `CHAMPION_BENCH_SIZE` | Champion bench size |
| `CHAMPION_BENCH_SWAP_COOLDOWN_MS` | Champion bench swap cooldown |
| `CHAMPION_BENCH_SOUND_COOLDOWN_MS` | Champion bench sound cooldown |
| `CHAMPION_SWAP_ONLY_QUEUE_IDS` | Champion swap-only queue IDs |
| `CONFIG_PROVIDERS` | Configuration providers |
| `DEFAULT_ABILITY_VIDEO_BASE_PATH` | Default ability video base path |
| `DEFAULT_DISCONNECT_DELAY_MS` | Default disconnect delay |
| `DEFAULT_DISCONNECT_SHOULD_EXIT_DELAY_MS` | Disconnect exit delay |
| `DEFAULT_FINALIZATION_DURATION_ARAM_SUBSET_SECONDS` | ARAM finalization duration |
| `DEFAULT_SUB_CHAMP_ID` | Default sub-champion ID |
| `DEFAULT_TEAM_SLOT_IDS` | Default team slot IDs |
| `DISCONNECT_ERROR_INDICATORS` | Disconnect error indicators |
| `DRAFT_PICK_MODES` | Draft pick modes |
| `DURATIONS` | Duration constants |
| `FINALIZATION_PHASE_CEREMONIES` | Finalization phase ceremonies |
| `GAME_MODES_USING_ROLE_FILTERS` | Game modes using role filters |
| `GAME_MODES_WITH_BRAVERY_CHAMPION_ENABLED` | Game modes with bravery champion |
| `GAME_MODES_WITH_COMPANIONS` | Game modes with companions |
| `GAME_MODES_WITH_NO_BAN_DELAY_TIMERS` | Game modes with no ban delay |
| `GAME_MODES_WITH_SUBTEAMS` | Game modes with subteams |
| `GAME_STARTING_SYS_TIMEOUT` | Game starting system timeout |
| `GAMEFLOW_PHASE_CHAMP_SELECT` | Gameflow phase constant |
| `INVALID_SKIN_ID` | Invalid skin ID |
| `INVALID_SPELL_ID` | Invalid spell ID |
| `INVALID_SWAP_ID` | Invalid swap ID |
| `MAX_POSSIBLE_SLOTS` | Max possible slots |
| `MINUTE_SECOND_TIME_DISPLAY_THRESHOLD_MS` | Time display threshold |
| `MY_TEAM_HIDDEN_NAME_KEYS` | Hidden name keys for my team |
| `NAME_VISIBILITY_TYPE` | Name visibility type |
| `NEXUS_BLITZ_QUEUE_IDS` | Nexus blitz queue IDs |
| `NONE_CHAMP_ID` | None champion ID |
| `PICK_ORDER_SWAP_ONLY_QUEUE_IDS` | Pick order swap-only queue IDs |
| `POSITIONS` | Position constants |
| `POSITION_ANY` through `POSITION_TOP` | Individual position constants |
| `QUEST_SKIN_TAG` | Quest skin tag |
| `QUEUE_TYPE_CLASH` | Queue type clash |
| `RANDOM_CHAMP` | Random champion constant |
| `ROLE_ASSASSIN` through `ROLE_TANK` | Role constants |
| `ROLE_SWAP_ENABLED_QUEUES` | Role swap enabled queues |
| `ROLES` | All roles |
| `RUNES` | Runes |
| `SCREENS` | Screen constants |
| `SETTINGS_SWAP_TOGGLE_TOOLTIP` | Settings swap toggle tooltip |
| `SFX_CHANNEL` | SFX channel name |
| `SOUNDS_PATH` | Sounds path |
| `STANDARD_MAX_TEAM_SIZE` | Standard max team size |
| `SUMMONER_OBJECT_SIZE` | Summoner object size |
| `SWAP_CREATED_STATES` | Swap created states |
| `SWAP_ONGOING_SERVICE_CALL_PATHS` | Swap ongoing service call paths |
| `SWAP_RESOLVED_STATES` | Swap resolved states |
| `SWAP_SERVICE_CALL_METHODS` | Swap service call methods |
| `SWAP_SERVICE_CALL_TIMEOUTS` | Swap service call timeouts |
| `SWAP_SESSION_SERVICE_CALL_PATHS` | Swap session service call paths |
| `SWAP_STATES` | Swap states |
| `SWAP_TYPES` | Swap types |
| `TIMER_PHASES` | Timer phase constants |
| `VOTE_MAJORITY_THRESHOLD` | Vote majority threshold |
| `GAME_CONTEXT_KEYS` | Game context keys |
| `TIME_CONVERSIONS` | Time conversions |
| `TIME_UNITS` | Time units |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-champ-select/v1/session` | Current champ select session |
| `/lol-champ-select/v1/current-champion` | Currently selected champion |
| `/lol-champ-select/v1/pickable-champion-ids` | Available champions to pick |
| `/lol-champ-select/v1/bannable-champion-ids` | Available champions to ban |
| `/lol-champ-select/v1/trades` | Active trades |
| `/lol-champ-select/v1/my-team` | Player's team |
| `/lol-champ-select/v1/bench` | Champion bench (ARAM) |

## Error Handling

### `_requestErrorHandler` Class

Handles API errors with user-friendly dialogs:

```javascript
class _requestErrorHandler {
    constructor(modalManager, tra) {
        this.modalManager = modalManager;
        this.tra = tra;
    }

    handle(error) {
        // Shows DialogAlert with translated error message
        const message = this.tra.get(error.messageKey || "error_generic");
        this.modalManager.show(DialogAlert, { message });
    }
}
```

| Error Key | Description |
|-----------|-------------|
| `error_generic` | Generic error message |
| `error_network_try_again` | Network error, try again |
| `error_unknown_try_again` | Unknown error, try again |
| `lib_ui_dialog_alert_ok` | OK button text |

## Integration Points

### With rcp-fe-lol-navigation

Registers champion select as a navigation route:

```javascript
navigationService.registerRoute("champ-select", {
    screen: "rcp-fe-lol-champ-select",
    priority: 100
});
```

### With rcp-fe-lol-uikit

Uses modal manager for dialogs:

```javascript
const modalManager = UiKitPlugin.getModalManager();
modalManager.show(DialogAlert, { message: "Error occurred" });
```

### With Ember

Creates Ember application for UI rendering:

```javascript
emberApplicationFactory.setFactoryDefinition({
    Application: Ember.Application.extend({
        rootElement: '#champ-select-root'
    })
});
```

## Usage Example

```javascript
// Access champ select data
const session = await dataBinding.get("/lol-champ-select/v1/session");

// Get pickable champions
const pickable = await dataBinding.get("/lol-champ-select/v1/pickable-champion-ids");

// Select a champion
await fetch("/lol-champ-select/v1/my-champion", {
    method: 'PUT',
    body: JSON.stringify({ championId: 103 }) // Ashe
});

// Ban a champion
await fetch("/lol-champ-select/v1/ban", {
    method: 'POST',
    body: JSON.stringify({ championId: 238 }) // Zed
});
```

## Notes

- Champion select is non-lazy (loaded immediately)
- Uses Ember for UI rendering
- Integrates with DataBinding for real-time updates
- Supports multiple game modes (Summoner's Rift, ARAM, Arena)
- Battle boost and trade systems are feature-gated
