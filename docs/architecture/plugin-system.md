# Plugin System

The League client uses a **micro-frontend plugin architecture** where each feature is an isolated, independently loadable bundle.

## Plugin Structure

Every plugin follows this directory structure:

```
rcp-fe-{name}/
├── _manifest.json           # Plugin metadata (name, WAD paths, sizes)
├── rcp-fe-{name}.js         # Webpack bundle (all JS code)
├── rcp-fe-{name}.css        # Styles (optional, some plugins have none)
└── assets.wad               # Binary assets (images, sounds) — not extracted
```

## Manifest Format

```json
{
  "plugin": "rcp-fe-lol-settings",
  "generatedAt": "2026-05-25T14:36:15.477Z",
  "wads": {
    "assets.wad": {
      "path": "C:\\Riot Games\\League of Legends\\Plugins\\rcp-fe-lol-settings\\assets.wad",
      "size": 5354068,
      "entries": 0,
      "files": []
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `plugin` | Unique plugin identifier (matches directory name) |
| `generatedAt` | Extraction timestamp |
| `wads` | Map of WAD archive files with paths and sizes |

## Plugin Registration Flow

```javascript
// Step 1: Plugin announces itself
const pluginName = "rcp-fe-lol-settings";
const announceEvent = window.getPluginAnnounceEventName(pluginName);

// Step 2: Plugin host discovers and loads the bundle
// Step 3: Registration handler is invoked
registrationHandler(document.currentScript.ownerDocument, function(registrar) {
    // Step 4: Plugin initializes its provider
    providerAPI.init(registrar, {
        "rcp-fe-common-libs": () => e.get("rcp-fe-common-libs"),
        "rcp-fe-ember-libs": () => e.get("rcp-fe-ember-libs"),
        "rcp-fe-lol-navigation": () => e.get("rcp-fe-lol-navigation"),
    });
    
    // Step 5: Plugin adds async dependencies
    providerAPI.add({
        "settingsService": () => loadSettingsService(),
        "modalManager": () => loadModalManager(),
    });
    
    // Step 6: Plugin renders its UI
    renderSettingsPanel();
});
```

## Dependency Graph

Plugins declare dependencies on other plugins by name. The provider resolves these at runtime:

```
rcp-fe-lol-settings
├── rcp-fe-common-libs (foundation)
├── rcp-fe-ember-libs (UI framework)
├── rcp-fe-lol-navigation (client nav)
├── rcp-fe-lol-shared-components (shared UI)
└── rcp-fe-audio (sound system)

rcp-fe-lol-social
├── rcp-fe-common-libs
├── rcp-fe-ember-libs
├── rcp-fe-lol-uikit
├── rcp-fe-lol-navigation
└── rcp-fe-lol-l10n

rcp-fe-lol-parties
├── rcp-fe-common-libs
├── rcp-fe-ember-libs
├── rcp-fe-lol-uikit
├── rcp-fe-lol-social
├── rcp-fe-lol-navigation
└── rcp-fe-lol-l10n
```

## Bundle Format

All JS bundles are **Webpack IIFE bundles**:

```javascript
(()=>{var __webpack_modules__=[
    /* 0 */ function(module, exports, __webpack_require__) {
        // Entry point
    },
    /* 1 */ function(module, exports, __webpack_require__) {
        // Internal module
    },
    // ... hundreds more modules
], __webpack_exports__=[];

// Webpack runtime
var __webpack_require__ = function(moduleId) {
    // Module caching and execution
};

// Entry point execution
(()=>{var exports = {};
var module = { exports: exports };
__webpack_modules__[0](module, exports, __webpack_require__);
})()
})()
```

## Plugin Sizes

| Plugin | JS Size | CSS Size | Total |
|--------|---------|----------|-------|
| rcp-fe-common-libs | 1,319 KB | — | 1,319 KB |
| rcp-fe-ember-libs | 1,684 KB | 77 KB | 1,761 KB |
| rcp-fe-lol-navigation | 1,447 KB | 489 KB | 1,936 KB |
| rcp-fe-lol-social | 1,627 KB | 157 KB | 1,784 KB |
| rcp-fe-lol-parties | 1,623 KB | 491 KB | 2,114 KB |
| rcp-fe-lol-shared-components | 1,605 KB | 561 KB | 2,166 KB |
| rcp-fe-lol-uikit | 1,114 KB | 86 KB | 1,200 KB |
| rcp-fe-lol-l10n | 484 KB | — | 484 KB |
| rcp-fe-lol-settings | 548 KB | 54 KB | 602 KB |
| rcp-fe-lol-profiles | 480 KB | 116 KB | 596 KB |
| rcp-fe-lol-champion-details | 330 KB | 140 KB | 470 KB |
| rcp-fe-lol-paw | 261 KB | 75 KB | 336 KB |
| rcp-fe-lol-premade-voice | 231 KB | — | 231 KB |
| rcp-fe-lol-objectives | 147 KB | 61 KB | 208 KB |
| rcp-fe-audio | 106 KB | — | 106 KB |
| rcp-fe-lol-skins-picker | 75 KB | 7 KB | 82 KB |
| rcp-fe-lol-pft | 17 KB | 4 KB | 21 KB |
| rcp-fe-lol-lock-and-load | 7 KB | — | 7 KB |
| rcp-fe-lol-typekit | 5 KB | — | 5 KB |
| rcp-fe-lol-champion-statistics | 4 KB | — | 4 KB |
| rcp-fe-lol-tft-team-planner | — | — | (manifest only) |

**Total: ~14.8 MB JS, ~2.1 MB CSS**
