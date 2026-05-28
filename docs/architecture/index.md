# Architecture Overview

The League of Legends client frontend is a **micro-frontend plugin system** where each feature is an isolated, self-contained plugin. Plugins communicate through a shared dependency injection container and WebSocket-based data binding.

## Core Concepts

### 1. Plugin Isolation

Every feature lives in its own plugin bundle:

```
rcp-fe-lol-settings/
├── _manifest.json          # Plugin metadata
├── rcp-fe-lol-settings.js  # Webpack bundle
└── rcp-fe-lol-settings.css # Component styles
```

Plugins are **completely decoupled** — they share no code directly, only through the provider/DI system.

### 2. Dependency Injection (Provider)

All plugins use a universal **provider pattern** for inter-plugin communication:

```javascript
// Every bundle contains this identical pattern
let provider;

function getProvider() {
    return provider || (console.error("Plugin not initialized"), null);
}

const providerAPI = {
    init: function(registrar, deps) {
        provider = registrar;
        return this.add(deps);
    },
    _getValue: function(key, value) {
        // Resolves: function → call it
        //          string  → look up in registry
        //          object  → use as-is
    },
    add: function(deps) {
        // Resolves all dependencies, returns Promise.all
    },
    getProvider: function() {
        return getProvider();
    }
};
```

### 3. DataBinding (WebSocket Reactive Data)

The client uses a custom `DataBinding` abstraction over WebSocket connections to the local game client API:

```
Plugin → DataBinding → WebSocket → Local Game Client API
         (reactive)    (persistent)  (localhost endpoints)
```

Common endpoints:
- `/lol-platform-config` — Client configuration
- `/lol-summoner` — Player data
- `/lol-client-config` — Client settings
- `/lol-chat` — Chat system
- `/lol-gameflow` — Game state

### 4. Web Components (Shadow DOM)

Custom elements are registered via `registerCustomElementV1()` and extend a custom `ShadowElement` base class:

```javascript
class LcLayerWindowContent extends ShadowElement {
    // Shadow DOM encapsulation
    // Lifecycle: connectedCallback, disconnectedCallback
    // Template rendering via Handlebars
}
```

## Layer Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Feature Layer                          │
│  settings │ profiles │ social │ parties │ objectives │ ...│
├──────────────────────────────────────────────────────────┤
│                  Shared Components                        │
│  lol-uikit │ lol-shared-components │ lol-navigation      │
├──────────────────────────────────────────────────────────┤
│                  Infrastructure Layer                     │
│  lol-l10n │ audio │ typekit │ lock-and-load              │
├──────────────────────────────────────────────────────────┤
│                   Foundation Layer                        │
│  common-libs │ ember-libs                                │
├──────────────────────────────────────────────────────────┤
│                   Runtime Layer                           │
│  Ember.js │ jQuery │ Webpack │ WebSockets                │
└──────────────────────────────────────────────────────────┘
```

## Plugin Lifecycle

1. **Discovery**: Plugin host loads `_manifest.json` and discovers the `.js` bundle
2. **Registration**: Plugin calls `window.getPluginAnnounceEventName(pluginName)`
3. **Initialization**: Registration handler creates a provider instance
4. **Dependency Resolution**: Plugin declares dependencies via `provider.init()`
5. **Async Loading**: Additional dependencies loaded via `provider.add()`
6. **Rendering**: Plugin renders its UI into the client DOM

## Bundle Structure

Every JS bundle is a Webpack IIFE:

```javascript
(()=>{var __webpack_modules__=[
    // Module 0: Entry point
    // Module 1-N: Internal modules
], __webpack_exports__=[];
(()=>{/* entry module */})()
})()
```

Source maps reference `.map` files but these are not present in the extracted bundles.

## Key Patterns

| Pattern | Used By | Purpose |
|---------|---------|---------|
| Provider/DI | All plugins | Inter-plugin dependency resolution |
| DataBinding | Settings, Profiles, Navigation | Reactive WebSocket data |
| ShadowElement | UIKit, Shared Components | Encapsulated web components |
| Ember Components | Navigation, Social, Settings | UI composition and lifecycle |
| Event Emitter | Audio, Navigation, Social | Cross-plugin event communication |
| Template Method | Social, Parties | Custom component framework |
