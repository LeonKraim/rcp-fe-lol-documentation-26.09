# Riot Games FE - League of Legends Client Documentation

!!! info "About This Documentation"
    This site provides a comprehensive deep-dive analysis of the **League of Legends client frontend** codebase. All code is extracted from the `FE_raw` folder containing production Webpack bundles, CSS, and manifests. **43 plugins documented** with all classes, functions, and APIs.

---

## What Is This?

The League of Legends client is built as a **micro-frontend plugin system**. Each feature (settings, profiles, social, navigation, etc.) is an isolated plugin that communicates through a shared dependency injection container. This documentation covers all **43 plugins** and their underlying architecture.

## Quick Navigation

| Section | Description |
|---------|-------------|
| [Architecture](architecture/index.md) | How the plugin system, dependency injection, and data binding work |
| [Plugin Index](plugins/index.md) | Complete list of all 43 plugins with categories and loading types |
| [CSS Patterns](css/patterns.md) | Styling conventions, BEM naming, custom properties |

## Tech Stack at a Glance

```
┌─────────────────────────────────────────────────────────────────────┐
│                      League Client Frontend                         │
├─────────────────────────────────────────────────────────────────────┤
│  Ember.js (UI Framework)                                            │
│  ├── Handlebars (Templating)                                        │
│  ├── jQuery (DOM Manipulation)                                      │
│  └── Custom Web Components (Shadow DOM)                             │
├─────────────────────────────────────────────────────────────────────┤
│  Webpack (Module Bundler)                                           │
│  ├── Provider/DI System (Inter-plugin communication)                │
│  └── DataBinding (WebSocket-based reactive data)                    │
├─────────────────────────────────────────────────────────────────────┤
│  Libraries                                                          │
│  ├── Lodash, Ramda, D3.js (Utilities)                               │
│  ├── GSAP, Lottie (Animation)                                       │
│  ├── Bluebird (Promises)                                            │
│  └── Datadog RUM (Error Monitoring)                                 │
├─────────────────────────────────────────────────────────────────────┤
│  43 Micro-Frontend Plugins                                          │
│  ├── Foundation: common-libs, ember-libs, uikit, shared             │
│  ├── Infrastructure: plugin-runner, navigation, l10n, audio         │
│  ├── Backend Data: game-data, license-agreement, sanitizer          │
│  └── Feature: 30+ plugins (settings, profiles, social, TFT, etc.)  │
└─────────────────────────────────────────────────────────────────────┘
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
├── rcp-fe-plugin-runner/             # Plugin loader (preloaded first)
├── rcp-fe-audio/                     # Audio engine
├── rcp-fe-common-libs/               # Core shared library (1.3 MB)
├── rcp-fe-ember-libs/                # Ember.js runtime (1.7 MB)
├── rcp-fe-lol-uikit/                 # UI component library (1.1 MB)
├── rcp-fe-lol-shared-components/     # Shared UI components (1.6 MB)
├── rcp-fe-lol-typekit/               # Font loading
├── rcp-fe-lol-navigation/            # Client navigation (1.4 MB)
├── rcp-fe-lol-l10n/                  # Localization system
├── rcp-fe-lol-lock-and-load/         # Plugin loading orchestrator
├── rcp-be-lol-game-data/             # Static game data (JSON/images)
├── rcp-be-lol-license-agreement/     # EULA/ToU text files
├── rcp-be-sanitizer/                 # Text filtering rules
├── rcp-fe-lol-static-assets/         # Allowed character sets
├── rcp-fe-lol-profiles/              # Summoner profiles
├── rcp-fe-lol-social/                # Friends list & chat (1.6 MB)
├── rcp-fe-lol-parties/               # Party/lobby system (1.6 MB)
├── rcp-fe-lol-premade-voice/         # Voice chat
├── rcp-fe-lol-settings/              # Client settings UI
├── rcp-fe-lol-champ-select/          # Champion select UI
├── rcp-fe-lol-champion-details/      # Champion details panel
├── rcp-fe-lol-champion-statistics/   # Champion play rate data
├── rcp-fe-lol-match-history/         # Match history display
├── rcp-fe-lol-postgame/              # Post-game screen
├── rcp-fe-lol-collections/           # Champions/skins/runes/emotes
├── rcp-fe-lol-highlights/            # Game highlight clips
├── rcp-fe-lol-leagues/               # Ranked/leagues progression
├── rcp-fe-lol-clash/                 # Clash tournament system
├── rcp-fe-lol-esports-spectate/      # Esports spectating
├── rcp-fe-lol-objectives/            # Missions/objectives
├── rcp-fe-lol-tft/                   # Main TFT interface
├── rcp-fe-lol-tft-promethium/        # Ao Shin's Ascent mode
├── rcp-fe-lol-tft-troves/            # TFT Troves assets
├── rcp-fe-lol-tft-team-planner/      # TFT team planner
├── rcp-fe-lol-store/                 # In-game store
├── rcp-fe-lol-yourshop/              # Personalized shop offers
├── rcp-fe-lol-loot/                  # Hextech crafting
├── rcp-fe-lol-paw/                   # In-client store purchases
├── rcp-fe-lol-skins-picker/          # Skin selection
├── rcp-fe-lol-event-hub/             # Seasonal events/battle pass
├── rcp-fe-lol-kickout/               # Kickout/anti-addiction
├── rcp-fe-lol-pft/                   # Player Feedback Tool
├── rcp-fe-lol-new-player-experience/ # Tutorials/onboarding
└── rcp-fe-lol-champion-statistics/   # Champion play rate data
```

## Plugin Categories

### Core Infrastructure (4 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-plugin-runner](plugins/rcp-fe-plugin-runner.md) | Plugin loader and bootstrapper |
| [rcp-fe-common-libs](plugins/rcp-fe-common-libs.md) | Core utilities, DataBinding |
| [rcp-fe-ember-libs](plugins/rcp-fe-ember-libs.md) | Ember.js framework |
| [rcp-fe-audio](plugins/rcp-fe-audio.md) | Web Audio engine |

### UI Libraries (3 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-lol-uikit](plugins/rcp-fe-lol-uikit.md) | 73 UI Web Components |
| [rcp-fe-lol-shared-components](plugins/rcp-fe-lol-shared-components.md) | Business components |
| [rcp-fe-lol-typekit](plugins/rcp-fe-lol-typekit.md) | Font loading |

### Navigation & Localization (3 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-lol-navigation](plugins/rcp-fe-lol-navigation.md) | Client navigation |
| [rcp-fe-lol-l10n](plugins/rcp-fe-lol-l10n.md) | Localization system |
| [rcp-fe-lol-lock-and-load](plugins/rcp-fe-lol-lock-and-load.md) | Plugin startup gating |

### Backend Data (4 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-be-lol-game-data](plugins/rcp-be-lol-game-data.md) | Static game data |
| [rcp-be-lol-license-agreement](plugins/rcp-be-lol-license-agreement.md) | Legal text files |
| [rcp-be-sanitizer](plugins/rcp-be-sanitizer.md) | Text filtering rules |
| [rcp-fe-lol-static-assets](plugins/rcp-fe-lol-static-assets.md) | Character sets |

### Player & Social (4 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-lol-profiles](plugins/rcp-fe-lol-profiles.md) | Summoner profiles |
| [rcp-fe-lol-social](plugins/rcp-fe-lol-social.md) | Friends & chat |
| [rcp-fe-lol-parties](plugins/rcp-fe-lol-parties.md) | Party/lobby |
| [rcp-fe-lol-premade-voice](plugins/rcp-fe-lol-premade-voice.md) | Voice chat |

### Game Features (9 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-lol-settings](plugins/rcp-fe-lol-settings.md) | Client settings |
| [rcp-fe-lol-champ-select](plugins/rcp-fe-lol-champ-select.md) | Champion select |
| [rcp-fe-lol-champion-details](plugins/rcp-fe-lol-champion-details.md) | Champion details |
| [rcp-fe-lol-match-history](plugins/rcp-fe-lol-match-history.md) | Match history |
| [rcp-fe-lol-postgame](plugins/rcp-fe-lol-postgame.md) | Post-game screen |
| [rcp-fe-lol-collections](plugins/rcp-fe-lol-collections.md) | Collections |
| [rcp-fe-lol-highlights](plugins/rcp-fe-lol-highlights.md) | Game highlights |
| [rcp-fe-lol-leagues](plugins/rcp-fe-lol-leagues.md) | Ranked/leagues |
| [rcp-fe-lol-champion-statistics](plugins/rcp-fe-lol-champion-statistics.md) | Champion stats |

### Game Modes (3 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-lol-clash](plugins/rcp-fe-lol-clash.md) | Clash tournaments |
| [rcp-fe-lol-esports-spectate](plugins/rcp-fe-lol-esports-spectate.md) | Esports spectating |
| [rcp-fe-lol-objectives](plugins/rcp-fe-lol-objectives.md) | Missions/objectives |

### TFT (4 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-lol-tft](plugins/rcp-fe-lol-tft.md) | Main TFT interface |
| [rcp-fe-lol-tft-promethium](plugins/rcp-fe-lol-tft-promethium.md) | Ao Shin's Ascent |
| [rcp-fe-lol-tft-troves](plugins/rcp-fe-lol-tft-troves.md) | TFT Troves |
| [rcp-fe-lol-tft-team-planner](plugins/rcp-fe-lol-tft-team-planner.md) | Team planner |

### Store & Monetization (4 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-lol-store](plugins/rcp-fe-lol-store.md) | In-game store |
| [rcp-fe-lol-yourshop](plugins/rcp-fe-lol-yourshop.md) | Personalized offers |
| [rcp-fe-lol-loot](plugins/rcp-fe-lol-loot.md) | Hextech crafting |
| [rcp-fe-lol-paw](plugins/rcp-fe-lol-paw.md) | In-client purchases |

### Other (4 plugins)
| Plugin | Description |
|--------|-------------|
| [rcp-fe-lol-skins-picker](plugins/rcp-fe-lol-skins-picker.md) | Skin selection |
| [rcp-fe-lol-event-hub](plugins/rcp-fe-lol-event-hub.md) | Seasonal events |
| [rcp-fe-lol-kickout](plugins/rcp-fe-lol-kickout.md) | Anti-addiction |
| [rcp-fe-lol-pft](plugins/rcp-fe-lol-pft.md) | Player Feedback Tool |
| [rcp-fe-lol-new-player-experience](plugins/rcp-fe-lol-new-player-experience.md) | Tutorials |

## Loading Types

| Type | Count | Description |
|------|-------|-------------|
| **Preloaded** | 1 | `rcp-fe-plugin-runner` - loaded before all others |
| **Non-lazy** | 26 | Loaded immediately at startup |
| **Lazy** | 16 | Loaded on demand when feature is accessed |

---

!!! tip "Search"
    Use the search bar above to find any API, pattern, component, or concept across all documentation pages.
