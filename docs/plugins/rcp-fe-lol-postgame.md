# rcp-fe-lol-postgame

!!! info "Feature Plugin"
    **Post-game screen** — displays match results, progression, honor, and challenges after game completion.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-postgame` |
| **Type** | Feature |
| **Loading** | Non-lazy |
| **Aliases** | None |
| **Translation Keys** | 505 |
| **Role** | Post-Game Interface |

## Purpose

Provides the post-game screen displayed after match completion. Shows match results, mastery progression, XP gains, honor voting, challenge completion, and friend management. Manages the sequence of progression animations.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.dataBinding` | `Object` | DataBinding instance |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.applicationInjector` | `Object` | Ember application injector |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## ProgressionComponentQueue Class

Manages the sequence of progression components:

```javascript
class ProgressionComponentQueue {
    /**
     * Priority queue for progression components.
     * @type {Array}
     */
    progressionComponentPriorityQueue = [];

    /**
     * Ember application injector.
     * @type {Object}
     */
    applicationInjector;

    /**
     * Get all queued progression components.
     * @returns {Array} Queued components
     */
    getProgressionComponents() { /* ... */ }

    /**
     * Add a progression component to the queue.
     * @param {string} name - Component name
     * @param {number} priority - Display priority (lower = first)
     * @param {boolean} hasAnimation - Whether component has animation
     * @param {boolean} isFixed - Whether component is fixed position
     */
    addProgressionComponent(name, priority, hasAnimation, isFixed) { /* ... */ }

    /**
     * Internal add method.
     * @param {string} name - Component name
     * @param {number} priority - Display priority
     * @param {boolean} hasAnimation - Has animation
     * @param {boolean} isFixed - Is fixed position
     */
    addInternalProgressionComponent(name, priority, hasAnimation, isFixed) { /* ... */ }

    /**
     * Check if a progression component exists.
     * @param {string} name - Component name
     * @returns {boolean}
     */
    hasProgressionComponent(name) { /* ... */ }

    /**
     * Remove a progression component from the queue.
     * @param {string} name - Component name
     */
    removeProgressionComponent(name) { /* ... */ }
}
```

## Exported Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `createEmberApplication` | `(...)` | Creates the postgame Ember application |
| `registerEmberApplication` | `(...)` | Registers the postgame Ember application |
| `calculateEoGChallengeSlots` | `(...)` | Calculates end-of-game challenge slots |
| `getFirstChallengeSlotScore` | `(...)` | Gets first challenge slot score |
| `getKdaDecimal` | `(kills, deaths, assists)` | Gets KDA as decimal |
| `getKdaFull` | `(kills, deaths, assists)` | Gets full KDA string |
| `groupChallengesByProgression` | `(...)` | Groups challenges by progression |
| `groupEternalsByMilestone` | `(...)` | Groups eternals by milestone |

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `POSTGAME_EMBER_APP_NAME` | `"postgame"` | Ember application name |

## Translation Keys

### Game States

| Key | Description |
|-----|-------------|
| `victory` | Victory message |
| `defeat` | Defeat message |

### Progression

| Key | Description |
|-----|-------------|
| `mastery_progression` | Mastery progression header |
| `xp_progression` | XP progression header |

### Honor System

| Key | Description |
|-----|-------------|
| `honor_scoreboard` | Honor scoreboard |
| `honor_leaf` | Honor leaf indicator |

### Challenges

| Key | Description |
|-----|-------------|
| `challenges_progression` | Challenges progression |
| `eternals_progression` | Eternals progression |

### Social

| Key | Description |
|-----|-------------|
| `friend_request` | Friend request |
| `add_friend` | Add friend button |

### Item Sets

| Key | Description |
|-----|-------------|
| `import_item_set` | Import item set |

### Chat Messages

| Key | Description |
|-----|-------------|
| `champion_mastery` | Champion mastery message |
| `s_grade` | S-grade achievement |
| `leaver` | Leaver warning |
| `unowned_champion` | Unowned champion message |

### Party Status

| Key | Description |
|-----|-------------|
| `waiting` | Waiting status |
| `ready_to_play` | Ready to play |

### Battle Boost

| Key | Description |
|-----|-------------|
| `battle_boost_celebration` | Battle boost celebration |

### Context Menus

| Key | Description |
|-----|-------------|
| `add_friend` | Add friend |
| `view_profile` | View profile |
| `mute` | Mute player |
| `block` | Block player |
| `import_item_set` | Import item set |
| `report` | Report player |

## Application Injector Integration

```javascript
// Set component on application injector
applicationInjector.setComponent(
    POSTGAME_EMBER_APP_NAME,
    componentName,
    template
);
```

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-gameflow/v1/session` | Game flow state |
| `/lol-match-history/v1/products/lol/current` | Current match |
| `/lol-honor/v1/vote` | Honor voting |
| `/lol-challenges/v1/progress` | Challenge progress |
| `/lol-mastery/v1/score` | Mastery score |

## Integration Points

### With rcp-fe-lol-navigation

Replaces navigation during post-game.

### With rcp-fe-lol-honor

Integrates honor voting system.

### With rcp-fe-lol-challenges

Displays challenge completion.

## Usage Example

```javascript
// Access postgame queue
const queue = getProvider("rcp-fe-lol-postgame").progressionComponentQueue;

// Add progression components
queue.addProgressionComponent("mastery", 1, true, false);
queue.addProgressionComponent("xp", 2, true, false);
queue.addProgressionComponent("honor", 3, false, true);

// Check if component exists
const hasMastery = queue.hasProgressionComponent("mastery");

// Remove component
queue.removeProgressionComponent("mastery");
```

## Notes

- Postgame is non-lazy (loaded immediately)
- Manages progression animation sequence
- Integrates honor and challenge systems
- Supports friend management
- Uses priority queue for display order
