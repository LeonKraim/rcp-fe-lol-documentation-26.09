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
