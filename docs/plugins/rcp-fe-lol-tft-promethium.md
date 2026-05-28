# rcp-fe-lol-tft-promethium

!!! info "Feature Plugin"
    **Promethium game mode** — handles Ao Shin's Ascent (Promethium) event and game mode.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-tft-promethium` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Translation Keys** | 68 |
| **Role** | Promethium Game Mode Interface |

## Purpose

Provides the Promethium (Ao Shin's Ascent) game mode interface including hub navigation, mountain progression, buddy system, and level details. Promethium is a special TFT event mode with unique progression mechanics.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.dataBinding` | `Object` | DataBinding instance |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.audioPlugin` | `Object` | Audio plugin for sounds |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## PromethiumManager Class

Component registry for Promethium features:

```javascript
class PromethiumManager {
    // Component registry
    PromethiumHubComponent;
    PromethiumMountainComponent;
    PromethiumMountainNodeComponent;
    PromethiumLevelDetailsComponent;
    PromethiumCtaButtonComponent;
    PromethiumBuddiesComponent;
    PromethiumBuddiesModalComponent;
    PromethiumBuddiesModalBuddyComponent;
    PromethiumInfoModalComponent;
    PromethiumIntroModalComponent;
    PromethiumLobbyIconComponent;
    PromethiumLobbyLevelComponent;
}
```

### Factory

```javascript
// Returns new PromethiumManager instance
function default() {
    return new PromethiumManager();
}
```

## Components

### `PromethiumHubComponent`

Main hub component for Promethium mode.

### `PromethiumMountainComponent`

Mountain progression visualization.

### `PromethiumMountainNodeComponent`

Individual node on the mountain.

### `PromethiumLevelDetailsComponent`

Level details and rewards display.

### `PromethiumCtaButtonComponent`

Call-to-action button for starting matches.

### `PromethiumBuddiesComponent`

Buddy system management.

### `PromethiumBuddiesModalComponent`

Modal for buddy selection.

### `PromethiumBuddiesModalBuddyComponent`

Individual buddy display in modal.

### `PromethiumInfoModalComponent`

Information modal for Promethium.

### `PromethiumIntroModalComponent`

Introduction modal for first-time players.

### `PromethiumLobbyIconComponent`

Lobby icon display.

### `PromethiumLobbyLevelComponent`

Lobby level display.

## Translation Keys

| Key | Description |
|-----|-------------|
| `promethium` | "Ao Shin's Ascent" |
| `play` | Play button |
| `guides` | Guides text |
| `buddy_*` | Buddy system text |
| `premium` | Premium buddy |
| `equip` | Equip buddy |
| `journey_*` | Journey track text |
| `xp` | Experience points |
| `level_*` | Level unlock text |
| `difficulty_*` | Difficulty levels (1-5) |
| `boss_*` | Boss names |
| `celestial_*` | Celestial challenges |
| `victory` | Victory state |
| `defeat` | Defeat state |
| `run_*` | Run summary |
| `event_*` | Event bundle |
| `lobby_*` | Lobby navigation |
| `game_type_PROMETHIUM_TFT` | Game type label |
| `ready_check_queue_type_PROMETHIUM_TFT` | Queue type label |

## Audio Assets

| Asset | Description |
|-------|-------------|
| `sfx-pm-level-unlock-2.ogg` | Level 2 unlock |
| `sfx-pm-level-unlock-3.ogg` | Level 3 unlock |
| `sfx-pm-level-unlock-4.ogg` | Level 4 unlock |
| `sfx-pm-level-unlock-5.ogg` | Level 5 unlock |
| `sfx-pm-level-select-unlocked-hover.ogg` | Unlocked level hover |
| `sfx-pm-level-select-click.ogg` | Level select click |
| `sfx-pm-level-select-chosen-hover.ogg` | Chosen level hover |
| `sfx-pm-level-select-chosen-click.ogg` | Chosen level click |
| `sfx-pm-level-all-completed.ogg` | All levels completed |
| `sfx-pm-hub-amb-01.ogg` | Hub ambiance 1 |
| `sfx-pm-hub-amb-02.ogg` | Hub ambiance 2 |
| `sfx-pm-hub-amb-03.ogg` | Hub ambiance 3 |
| `sfx-pm-button-noclick.ogg` | Button disabled click |
| `mus-pm-hub-base.ogg` | Hub music |

## Video Assets

| Asset | Description |
|-------|-------------|
| `node-locked.webm` | Locked node state |
| `node-unlocked.webm` | Unlocked node state |
| `node-selected.webm` | Selected node state |
| `node-hover-*.webm` | Node hover variants |
| `node-click-*.webm` | Node click variants |
| `node-default-*.webm` | Node default variants |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-tft-promethium/v1/state` | Promethium game state |
| `/lol-tft-promethium/v1/progress` | Progression data |
| `/lol-tft-promethium/v1/buddies` | Buddy system data |
| `/lol-tft-promethium/v1/levels` | Level definitions |

## Integration Points

### With rcp-fe-lol-tft

Integrates with main TFT plugin.

### With rcp-fe-audio

Plays Promethium-specific sounds.

## Usage Example

```javascript
// Get Promethium state
const state = await dataBinding.get("/lol-tft-promethium/v1/state");

// Get progression
const progress = await dataBinding.get("/lol-tft-promethium/v1/progress");

// Get buddies
const buddies = await dataBinding.get("/lol-tft-promethium/v1/buddies");

// Equip a buddy
await fetch("/lol-tft-promethium/v1/buddies/equip", {
    method: 'PUT',
    body: JSON.stringify({ buddyId: buddyId })
});
```

## Notes

- Promethium is lazy-loaded (on-demand)
- Special TFT event mode
- Includes buddy system
- Mountain progression visualization
- Level-based progression
