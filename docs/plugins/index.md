# Plugin Index

All 21 plugins from the `FE_raw` folder, sorted by size and categorized by role.

## Plugin Overview

| Plugin | JS Size | CSS Size | Role | Dependencies |
|--------|---------|----------|------|--------------|
| [rcp-fe-ember-libs](rcp-fe-ember-libs.md) | 1,684 KB | 77 KB | Foundation | common-libs, l10n |
| [rcp-fe-lol-navigation](rcp-fe-lol-navigation.md) | 1,447 KB | 489 KB | Infrastructure | 10 plugins |
| [rcp-fe-lol-social](rcp-fe-lol-social.md) | 1,627 KB | 157 KB | Feature | 11 plugins |
| [rcp-fe-lol-parties](rcp-fe-lol-parties.md) | 1,623 KB | 491 KB | Feature | 10 plugins |
| [rcp-fe-lol-shared-components](rcp-fe-lol-shared-components.md) | 1,605 KB | 561 KB | Foundation | 5 plugins |
| [rcp-fe-common-libs](rcp-fe-common-libs.md) | 1,319 KB | — | Foundation | none |
| [rcp-fe-lol-uikit](rcp-fe-lol-uikit.md) | 1,114 KB | 86 KB | Foundation | 3 plugins |
| [rcp-fe-lol-settings](rcp-fe-lol-settings.md) | 548 KB | 54 KB | Feature | 7 plugins |
| [rcp-fe-lol-l10n](rcp-fe-lol-l10n.md) | 484 KB | — | Infrastructure | 1 plugin |
| [rcp-fe-lol-profiles](rcp-fe-lol-profiles.md) | 480 KB | 116 KB | Feature | 10 plugins |
| [rcp-fe-lol-champion-details](rcp-fe-lol-champion-details.md) | 330 KB | 140 KB | Feature | 8 plugins |
| [rcp-fe-lol-paw](rcp-fe-lol-paw.md) | 261 KB | 75 KB | Feature | 5 plugins |
| [rcp-fe-lol-premade-voice](rcp-fe-lol-premade-voice.md) | 231 KB | — | Feature | 7 plugins |
| [rcp-fe-lol-objectives](rcp-fe-lol-objectives.md) | 147 KB | 61 KB | Feature | 7 plugins |
| [rcp-fe-audio](rcp-fe-audio.md) | 106 KB | — | Infrastructure | 1 plugin |
| [rcp-fe-lol-skins-picker](rcp-fe-lol-skins-picker.md) | 75 KB | 7 KB | Feature | 5 plugins |
| [rcp-fe-lol-pft](rcp-fe-lol-pft.md) | 17 KB | 4 KB | Feature | 3 plugins |
| [rcp-fe-lol-lock-and-load](rcp-fe-lol-lock-and-load.md) | 7 KB | — | Infrastructure | 1 plugin |
| [rcp-fe-lol-typekit](rcp-fe-lol-typekit.md) | 5 KB | — | Infrastructure | 1 plugin |
| [rcp-fe-lol-champion-statistics](rcp-fe-lol-champion-statistics.md) | 4 KB | — | Data | none |
| [rcp-fe-lol-tft-team-planner](rcp-fe-lol-tft-team-planner.md) | — | — | Feature | manifest only |

## Dependency Graph

```
rcp-fe-common-libs (foundation)
├── rcp-fe-audio
├── rcp-fe-ember-libs
│   └── rcp-fe-lol-l10n
├── rcp-fe-lol-uikit
│   └── rcp-fe-lol-shared-components
├── rcp-fe-lol-navigation
│   ├── rcp-fe-lol-lock-and-load
│   ├── rcp-fe-lol-typekit
│   ├── rcp-fe-lol-pft
│   └── rcp-fe-lol-objectives
├── rcp-fe-lol-settings
├── rcp-fe-lol-profiles
├── rcp-fe-lol-champion-details
├── rcp-fe-lol-social
├── rcp-fe-lol-parties
├── rcp-fe-lol-paw
├── rcp-fe-lol-premade-voice
├── rcp-fe-lol-skins-picker
└── rcp-fe-lol-champion-statistics (standalone)
```

## By Role

### Foundation (must load first)
- **rcp-fe-common-libs** — Core utilities, DataBinding, vendor libraries
- **rcp-fe-ember-libs** — Ember.js framework runtime
- **rcp-fe-lol-uikit** — 73 UI Web Components
- **rcp-fe-lol-shared-components** — Business components (Regalia, modals, etc.)

### Infrastructure
- **rcp-fe-lol-navigation** — Client navigation and home screen
- **rcp-fe-lol-l10n** — Localization system
- **rcp-fe-audio** — Web Audio engine
- **rcp-fe-lol-typekit** — Font loading
- **rcp-fe-lol-lock-and-load** — Plugin startup gating

### Feature
- **rcp-fe-lol-settings** — Client settings UI
- **rcp-fe-lol-profiles** — Summoner profiles
- **rcp-fe-lol-champion-details** — Champion details panel
- **rcp-fe-lol-social** — Friends list and chat
- **rcp-fe-lol-parties** — Party/lobby system
- **rcp-fe-lol-paw** — In-client purchases
- **rcp-fe-lol-premade-voice** — Voice chat
- **rcp-fe-lol-objectives** — Missions and objectives
- **rcp-fe-lol-skins-picker** — Skin selection
- **rcp-fe-lol-pft** — Player Feedback Tool
- **rcp-fe-lol-tft-team-planner** — TFT team planner (manifest only)

### Data
- **rcp-fe-lol-champion-statistics** — Champion play rate data

## Search Index

Keywords indexed for quick search:

- **DataBinding**: All plugins using WebSocket reactive data
- **Web Components**: Shadow DOM custom elements
- **Ember.js**: Plugins using Ember framework
- **Provider/DI**: Dependency injection system
- **L10n**: Localization/translation
- **Audio**: Sound system
- **Settings**: Configuration management
- **Social**: Friends, chat, presence
- **Parties**: Lobby, matchmaking
- **Champion**: Champion data, mastery, skins
- **Profile**: Summoner profiles
- **Navigation**: Client navigation
- **Objectives**: Missions, season pass
- **Voice**: Voice chat
- **Store**: In-client purchases
- **Regalia**: Player identity display
