# rcp-fe-lol-new-player-experience

!!! info "Feature Plugin"
    **New player experience (NPE)** — handles tutorials, onboarding, and progression for new players.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-new-player-experience` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Role** | New Player Experience Interface |

## Purpose

Provides the new player onboarding experience including tutorials, progression tracking, module completion, and reward claiming. Manages sound effects and visual effects for the tutorial system.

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

## Viewport Screen ID

```javascript
const VIEWPORT_SCREEN_ID = "rcp-fe-lol-new-player-experience";
```

## NPESoundManager Class

Manages sound effects for the new player experience:

```javascript
class NPESoundManager {
    // Sound name constants
    static MODULE_CLICKED = "module-clicked";
    static BUTTON_READY = "button-ready";
    static START_CLICKED = "start-clicked";
    static START_HOVERED = "start-hovered";
    static CAPSULE_ANIMATION = "capsule-animation";
    static MODULE_COMPLETE = "module-complete";
    static MODULE_UNLOCK = "module-unlock";

    /**
     * Initialize sound manager.
     * Creates sound channel via audioPlugin.getChannel("sfx-ui").
     */
    init() { /* ... */ }

    /**
     * Create a sound from asset path.
     * @param {string} path - Sound asset path
     * @returns {Object} Sound object with delayedPlay(ms) method
     */
    createSound(path) { /* ... */ }

    /**
     * Get a sound by name.
     * @param {string} name - Sound name constant
     * @returns {Object} Sound object
     */
    getSound(name) { /* ... */ }
}
```

### Sound Constants

| Constant | Asset Path | Description |
|----------|------------|-------------|
| `MODULE_CLICKED` | `sfx-npe-button-module-click` | Module click sound |
| `BUTTON_READY` | `sfx-npe-button-ready` | Button ready sound |
| `START_CLICKED` | `sfx-npe-button-startnow-click` | Start button click |
| `START_HOVERED` | `sfx-npe-button-startnow-hover` | Start button hover |
| `CAPSULE_ANIMATION` | `sfx-npe-capsule-anim` | Capsule animation |
| `MODULE_COMPLETE` | `sfx-npe-module-complete` | Module completion |
| `MODULE_UNLOCK` | `sfx-npe-module-unlock` | Module unlock |

### Sound Creation

```javascript
const sound = npesoundManager.createSound("sfx-npe-button-ready");
sound.delayedPlay(100); // Play after 100ms delay
```

## Audio Asset Paths

| Asset | Description |
|-------|-------------|
| `sfx-npe-button-module-click.ogg` | Module click |
| `sfx-npe-button-ready.ogg` | Button ready |
| `sfx-npe-button-startnow-hover.ogg` | Start hover |
| `sfx-npe-button-startnow-click.ogg` | Start click |
| `sfx-npe-capsule-anim.ogg` | Capsule animation |
| `sfx-npe-module-unlock.ogg` | Module unlock |
| `sfx-npe-module-complete.ogg` | Module complete |

## Visual Effects

| Asset | Description |
|-------|-------------|
| `vfx-vertical-magic-loop.webm` | Vertical magic loop |
| `vfx-tutorial-unlock.webm` | Tutorial unlock effect |
| `vfx-tutorial-complete.webm` | Tutorial complete effect |
| `vfx-league-logo-loop-idle.webm` | League logo idle loop |
| `vfx-capsule-open.webm` | Capsule open animation |
| `vfx-capsule-loop.webm` | Capsule loop animation |
| `vfx-essence-big-blue-loop.webm` | Essence blue loop |

## Tutorial Map Images

| Asset | Description |
|-------|-------------|
| `summoners-rift.png` | Summoner's Rift tutorial map |
| `brawl.png` | Brawl tutorial map |
| `baron.png` | Baron tutorial map |
| `shop.png` | Shop tutorial map |
| `arrows.png` | Navigation arrows |

## Progression Images

| Asset | Description |
|-------|-------------|
| `pip-circle.png` | Progression pip circle |
| `pip-capsule.png` | Progression pip capsule |
| `pip-checkmark.png` | Completed pip |
| `pip-lock.png` | Locked pip |
| `pip-lock-states/*.png` | Lock state variants |

## Navigation Images

| Asset | Description |
|-------|-------------|
| `nav-indicator.png` | Navigation indicator |
| `reward-icon.png` | Reward icon |
| `background-diamond.png` | Background diamond |
| `celebration-bg.png` | Celebration background |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-npe/v1/status` | NPE completion status |
| `/lol-npe/v1/tutorials` | Available tutorials |
| `/lol-npe/v1/progress` | Tutorial progress |
| `/lol-npe/v1/rewards` | Claimable rewards |

## Integration Points

### With rcp-fe-audio

Creates sound channel for NPE effects:

```javascript
const channel = audioPlugin.getChannel("sfx-ui");
const sound = channel.createSound("sfx-npe-button-ready");
sound.delayedPlay(0);
```

### With Viewport System

Uses viewport screen for display:

```javascript
const screenRoot = Viewport.main()
    .getScreenRoot("rcp-fe-lol-new-player-experience");
screenRoot.bump();
```

## Usage Example

```javascript
// Check NPE status
const status = await dataBinding.get("/lol-npe/v1/status");

// Get available tutorials
const tutorials = await dataBinding.get("/lol-npe/v1/tutorials");

// Start a tutorial
await fetch(`/lol-npe/v1/tutorials/${tutorialId}/start`, {
    method: 'POST'
});

// Complete a module
await fetch(`/lol-npe/v1/progress/modules/${moduleId}`, {
    method: 'PUT',
    body: JSON.stringify({ completed: true })
});

// Claim a reward
await fetch(`/lol-npe/v1/rewards/${rewardId}/claim`, {
    method: 'POST'
});
```

## Notes

- NPE is lazy-loaded (on-demand)
- Manages sound effects for tutorial interactions
- Tracks module completion and progression
- Supports multiple tutorial types
- Includes visual effects for transitions
