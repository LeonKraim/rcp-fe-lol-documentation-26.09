# rcp-fe-lol-event-hub

!!! info "Feature Plugin"
    **Event hub UI** — displays seasonal events, battle passes, mission tracking, and reward claiming.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-event-hub` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Role** | Event Hub Interface |

## Purpose

Provides the central hub for seasonal events, battle passes, and limited-time activities. Displays event progression, milestones, missions, and reward claiming. Uses parallax backgrounds and animated elements for visual polish.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.DataBinding` | `Function` | DataBinding constructor |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.Lodash` | `Object` | Lodash utility library |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## Factory Pattern

Creates data provider and wraps in application:

```javascript
function default() {
    // Create data provider
    const dataProvider = createDataProvider();
    
    // Wrap in application
    const app = emberApplicationFactory.create({
        dataProvider,
        rootElement: '#event-hub-root'
    });
    
    return app;
}
```

## DataBinding Integration

### `dataBinding.bindTo(socket)`

Binds to event data endpoints:

```javascript
const dataBinding = new DataBinding("/lol-event-hub", socket);
dataBinding.bindTo(socket);
```

## Visual Assets

### Season Pass

| Asset | Description |
|-------|-------------|
| `season-pass-overview.png` | Season pass overview image |
| `season-pass-overview-low-spec.png` | Low-spec variant |

### Milestone Animations

| Asset | Description |
|-------|-------------|
| `milestone-flame-claimable.webm` | Claimable milestone flame |
| `milestone-flame-locked.webm` | Locked milestone flame |
| `milestone-flame-claimed.webm` | Claimed milestone flame |

### Memory Card

| Asset | Description |
|-------|-------------|
| `memory-card-unseen.webm` | Unseen memory card animation |

### Claim Button

| Asset | Description |
|-------|-------------|
| `claim-button-particles.webm` | Claim button particle effects |

### Hextech Animations

| Asset | Description |
|-------|-------------|
| `hextech-intro.webm` | Hextech intro animation |
| `hextech-reset.webm` | Hextech reset animation |
| `hextech-ring-rotation.webm` | Ring rotation animation |

### Parallax Backgrounds

| Asset | Description |
|-------|-------------|
| `parallax-background.webm` | Background layer |
| `parallax-midground.webm` | Midground layer |
| `parallax-foreground.webm` | Foreground layer |

### Lock Icons

| Asset | Description |
|-------|-------------|
| `lock-closed.png` | Closed lock icon |
| `lock-gold.png` | Gold lock icon |

### Currency/Item Icons

| Asset | Description |
|-------|-------------|
| `icon-currency.png` | Event currency icon |
| `icon-loot.png` | Loot icon |
| `icon-champion-skin.png` | Champion skin icon |
| `icon-boost.png` | Boost icon |

### Event-Specific

| Asset | Description |
|-------|-------------|
| `statue.png` | Event statue image |
| `shroud.png` | Event shroud image |
| `pillars.png` | Event pillars image |
| `checkmark.png` | Completion checkmark |
| `mission-icons.png` | Mission category icons |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-event-hub/v1/events` | Available events |
| `/lol-event-hub/v1/events/{id}` | Specific event data |
| `/lol-event-hub/v1/missions` | Event missions |
| `/lol-event-hub/v1/milestones` | Event milestones |
| `/lol-event-hub/v1/rewards` | Claimable rewards |

## Integration Points

### With rcp-fe-lol-navigation

Registers event hub as a navigation destination.

### With rcp-fe-lol-uikit

Uses modal manager for reward claiming dialogs.

### With rcp-fe-audio

Plays sound effects for milestone completion and reward claiming.

## Usage Example

```javascript
// Get available events
const events = await dataBinding.get("/lol-event-hub/v1/events");

// Get event missions
const missions = await dataBinding.get("/lol-event-hub/v1/missions");

// Claim a reward
await fetch("/lol-event-hub/v1/rewards/{id}/claim", {
    method: 'POST'
});

// Get milestone progress
const milestones = await dataBinding.get("/lol-event-hub/v1/milestones");
```

## Notes

- Event hub is lazy-loaded (on-demand)
- Uses parallax backgrounds for depth effect
- Supports multiple concurrent events
- Battle pass progression is tracked per-event
- Rewards are claimed individually or in bulk
