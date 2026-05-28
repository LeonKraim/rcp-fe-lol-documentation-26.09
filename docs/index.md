# Riot Games FE - League of Legends Client Documentation

!!! info "About This Documentation"
    This site provides a comprehensive deep-dive analysis of the **League of Legends client frontend** codebase. All code is extracted from the `FE_raw` folder containing production Webpack bundles, CSS, and manifests.

---

## What Is This?

The League of Legends client is built as a **micro-frontend plugin system**. Each feature (settings, profiles, social, navigation, etc.) is an isolated plugin that communicates through a shared dependency injection container. This documentation covers all **21 plugins** and their underlying architecture.

## Quick Navigation

| Section | Description |
|---------|-------------|
| [Architecture](architecture/index.md) | How the plugin system, dependency injection, and data binding work |
| [Plugin Index](plugins/index.md) | Sortable table of all plugins with sizes, dependencies, and purposes |
| [CSS Patterns](css/patterns.md) | Styling conventions, BEM naming, custom properties |

## Tech Stack at a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                    League Client Frontend                    │
├─────────────────────────────────────────────────────────────┤
│  Ember.js (UI Framework)                                    │
│  ├── Handlebars (Templating)                                │
│  ├── jQuery (DOM Manipulation)                              │
│  └── Custom Web Components (Shadow DOM)                     │
├─────────────────────────────────────────────────────────────┤
│  Webpack (Module Bundler)                                   │
│  ├── Provider/DI System (Inter-plugin communication)        │
│  └── DataBinding (WebSocket-based reactive data)            │
├─────────────────────────────────────────────────────────────┤
│  Libraries                                                  │
│  ├── Lodash, Ramda, D3.js (Utilities)                       │
│  ├── GSAP, Lottie (Animation)                               │
│  ├── Bluebird (Promises)                                    │
│  └── Datadog RUM (Error Monitoring)                         │
├─────────────────────────────────────────────────────────────┤
│  21 Micro-Frontend Plugins                                  │
│  ├── Foundation: common-libs, ember-libs, uikit, shared     │
│  ├── Infrastructure: navigation, l10n, audio, typekit       │
│  └── Feature: settings, profiles, social, parties, etc.     │
└─────────────────────────────────────────────────────────────┘
```

## Plugin Ecosystem

All plugins follow the same pattern:

```javascript
// 1. Plugin announces itself
const pluginName = "rcp-fe-lol-settings";
const announceEvent = window.getPluginAnnounceEventName(pluginName);

// 2. Registration handler receives provider
registrationHandler(document.currentScript.ownerDocument, function(provider) {
    // 3. Init with dependencies
    provider.init(registrar, {
        "rcp-fe-common-libs": () => e.get("rcp-fe-common-libs"),
        "rcp-fe-ember-libs": () => e.get("rcp-fe-ember-libs"),
        // ...
    });
    
    // 4. Add async dependencies
    provider.add({
        "settingsService": () => loadSettingsService()
    });
});
```

## File Structure

```
FE_raw/
├── rcp-fe-audio/                    # Audio engine
├── rcp-fe-common-libs/              # Core shared library (1.3 MB)
├── rcp-fe-ember-libs/               # Ember.js runtime (1.7 MB)
├── rcp-fe-lol-champion-details/     # Champion details panel
├── rcp-fe-lol-champion-statistics/  # Champion play rate data
├── rcp-fe-lol-l10n/                 # Localization system
├── rcp-fe-lol-lock-and-load/        # Plugin loading orchestrator
├── rcp-fe-lol-navigation/           # Client navigation (1.4 MB)
├── rcp-fe-lol-objectives/           # Missions/objectives
├── rcp-fe-lol-parties/              # Party/lobby system (1.6 MB)
├── rcp-fe-lol-paw/                  # In-client store purchases
├── rcp-fe-lol-pft/                  # Player Feedback Tool
├── rcp-fe-lol-premade-voice/        # Voice chat
├── rcp-fe-lol-profiles/             # Summoner profiles
├── rcp-fe-lol-settings/             # Client settings UI
├── rcp-fe-lol-shared-components/    # Shared UI components (1.6 MB)
├── rcp-fe-lol-skins-picker/         # Skin selection
├── rcp-fe-lol-social/               # Friends list & chat (1.6 MB)
├── rcp-fe-lol-tft-team-planner/     # TFT team planner (manifest only)
├── rcp-fe-lol-typekit/              # Font loading
└── rcp-fe-lol-uikit/                # UI component library (1.1 MB)
```

---

!!! tip "Search"
    Use the search bar above to find any API, pattern, component, or concept across all documentation pages.
