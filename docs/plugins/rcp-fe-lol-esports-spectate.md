# rcp-fe-lol-esports-spectate

!!! info "Feature Plugin"
    **Esports spectate UI** — displays the esports spectating interface when spectating professional matches.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-esports-spectate` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Role** | Esports Spectating Interface |

## Purpose

Provides a specialized UI for spectating esports matches. Activates when the client detects a spectate request for a professional game, replacing the standard champ-select view with esports-specific overlays and controls.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ViewportPlugin` | `Object` | Viewport management |
| `deps.DataBinding` | `Function` | DataBinding constructor |
| `deps.ChampSelectPlugin` | `Object` | Champion select integration |
| `deps.Ember` | `Object` | Ember.js framework |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.emberApplicationFactory` | `Function` | Ember application factory |

## Initialization Flow

```mermaid
graph TD
    A[init called] --> B[Get Viewport Screen Root]
    B --> C[Create DataBinding for Gameflow]
    C --> D[Register Replacement Handler]
    D --> E[Show() called]
    E --> F[Preload Application Data]
    F --> G[Bump Screen Root]
    G --> H[Append Ember App]
```

## Viewport Integration

### `ViewportPlugin.fullScreen().getScreenRoot("lol-esports-spectate")`

Creates a full-screen viewport for the esports spectate UI:

```javascript
const screenRoot = ViewportPlugin.fullScreen()
    .getScreenRoot("lol-esports-spectate");
```

### Screen Root Methods

| Method | Description |
|--------|-------------|
| `bump()` | Bring screen to front |
| `hide()` | Hide screen |
| `show()` | Show screen |

## DataBinding Integration

### Gameflow Binding

```javascript
const dataBinding = new DataBinding("/lol-gameflow", socket);
```

Monitors gameflow state to detect spectate sessions.

## ChampSelect Replacement Handler

Registers a replacement handler to intercept champ-select when spectating:

```javascript
ChampSelectPlugin.registerReplacementChampSelectHandler({
    condition: (gameflow) => gameflow && gameflow.isSpectating,
    handler: () => {
        // Show esports spectate view instead of normal champ-select
        screenRoot.bump();
        showEsportsSpectate();
    }
});
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `condition` | `Function` | Returns true when spectating |
| `handler` | `Function` | Called to show esports view |

## Lifecycle Methods

### `show()`

Called when esports spectate should be displayed:

```javascript
async show() {
    // Preload application data
    await this.preload();
    
    // Bring screen to front
    this.screenRoot.bump();
    
    // Append Ember application
    this.appendEmberApp();
}
```

### `preload()`

Dynamically loads application data via webpack:

```javascript
async preload() {
    // Dynamic import of application code
    const app = await import('./application.js');
    return app;
}
```

## Font Assets

| Asset | Path | Description |
|-------|------|-------------|
| Shentox | `assets/shentox/shentox.ttf` | Primary font |
| Shentox Semibold | `assets/shentox/shentox-semibold.ttf` | Bold variant |
| Shentox Light | `assets/shentox/shentox-light.ttf` | Light variant |

## Image Assets

| Asset | Path | Description |
|-------|------|-------------|
| Ban icon | `assets/ban-icon.png` | Ban phase icon |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-gameflow/v1/session` | Game flow state |
| `/lol-spectator/v1/spectate` | Spectate session info |
| `/lol-esports/v1/match` | Match metadata |

## Integration Points

### With rcp-fe-lol-champ-select

Replaces champ-select when spectating:

```javascript
ChampSelectPlugin.registerReplacementChampSelectHandler(handler);
```

### With Viewport System

Uses full-screen viewport for display:

```javascript
ViewportPlugin.fullScreen().getScreenRoot("lol-esports-spectate");
```

## Usage Example

```javascript
// Plugin activates automatically when spectating
// Manual activation (for testing):

const screenRoot = ViewportPlugin.fullScreen()
    .getScreenRoot("lol-esports-spectate");

// Show esports spectate
screenRoot.bump();

// Hide esports spectate
screenRoot.hide();
```

## Notes

- Esports spectate is lazy-loaded (on-demand)
- Only activates when spectating professional matches
- Replaces standard champ-select view
- Uses dynamic imports for code splitting
- Integrates with viewport system for full-screen display
