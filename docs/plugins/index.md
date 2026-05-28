# Plugin Index

All 43 plugins from the `FE_raw` folder with documentation, sorted by size and categorized by role.

## Plugin Overview

### Core Infrastructure

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-plugin-runner](rcp-fe-plugin-runner.md) | Preloaded | Bootstrap | Plugin loader and bootstrapper |
| [rcp-fe-common-libs](rcp-fe-common-libs.md) | Non-lazy | Foundation | Core utilities, DataBinding, vendor libraries |
| [rcp-fe-ember-libs](rcp-fe-ember-libs.md) | Non-lazy | Foundation | Ember.js framework runtime |
| [rcp-fe-audio](rcp-fe-audio.md) | Non-lazy | Infrastructure | Web Audio engine |

### UI Libraries

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-uikit](rcp-fe-lol-uikit.md) | Non-lazy | Foundation | 73 UI Web Components |
| [rcp-fe-lol-shared-components](rcp-fe-lol-shared-components.md) | Non-lazy | Foundation | Business components (Regalia, modals, etc.) |
| [rcp-fe-lol-typekit](rcp-fe-lol-typekit.md) | Non-lazy | Infrastructure | Font loading |

### Navigation & Localization

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-navigation](rcp-fe-lol-navigation.md) | Non-lazy | Infrastructure | Client navigation and home screen |
| [rcp-fe-lol-l10n](rcp-fe-lol-l10n.md) | Non-lazy | Infrastructure | Localization system |
| [rcp-fe-lol-lock-and-load](rcp-fe-lol-lock-and-load.md) | Non-lazy | Infrastructure | Plugin startup gating |

### Backend Data Plugins

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-be-lol-game-data](rcp-be-lol-game-data.md) | Non-lazy | Data | Static game data (champions, icons, TFT) |
| [rcp-be-lol-license-agreement](rcp-be-lol-license-agreement.md) | Non-lazy | Data | EULA/ToU text files by region/locale |
| [rcp-be-sanitizer](rcp-be-sanitizer.md) | Non-lazy | Data | Text filtering rules and character mappings |
| [rcp-fe-lol-static-assets](rcp-fe-lol-static-assets.md) | Non-lazy | Data | Allowed character sets per locale |

### Player Profile & Social

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-profiles](rcp-fe-lol-profiles.md) | Non-lazy | Feature | Summoner profiles |
| [rcp-fe-lol-social](rcp-fe-lol-social.md) | Non-lazy | Feature | Friends list and chat |
| [rcp-fe-lol-parties](rcp-fe-lol-parties.md) | Non-lazy | Feature | Party/lobby system |
| [rcp-fe-lol-premade-voice](rcp-fe-lol-premade-voice.md) | Non-lazy | Feature | Voice chat |

### Game Features

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-settings](rcp-fe-lol-settings.md) | Lazy | Feature | Client settings UI |
| [rcp-fe-lol-champ-select](rcp-fe-lol-champ-select.md) | Non-lazy | Feature | Champion select UI |
| [rcp-fe-lol-champion-details](rcp-fe-lol-champion-details.md) | Non-lazy | Feature | Champion details panel |
| [rcp-fe-lol-champion-statistics](rcp-fe-lol-champion-statistics.md) | Non-lazy | Data | Champion play rate data |
| [rcp-fe-lol-match-history](rcp-fe-lol-match-history.md) | Lazy | Feature | Match history display |
| [rcp-fe-lol-postgame](rcp-fe-lol-postgame.md) | Non-lazy | Feature | Post-game screen |
| [rcp-fe-lol-collections](rcp-fe-lol-collections.md) | Lazy | Feature | Champions/skins/runes/emotes management |
| [rcp-fe-lol-highlights](rcp-fe-lol-highlights.md) | Non-lazy | Feature | Game highlight clips |
| [rcp-fe-lol-leagues](rcp-fe-lol-leagues.md) | Non-lazy | Feature | Ranked/leagues progression |

### Game Modes

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-clash](rcp-fe-lol-clash.md) | Non-lazy | Feature | Clash tournament system |
| [rcp-fe-lol-esports-spectate](rcp-fe-lol-esports-spectate.md) | Lazy | Feature | Esports spectating |
| [rcp-fe-lol-objectives](rcp-fe-lol-objectives.md) | Non-lazy | Feature | Missions and objectives |

### TFT (Teamfight Tactics)

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-tft](rcp-fe-lol-tft.md) | Lazy | Feature | Main TFT interface |
| [rcp-fe-lol-tft-promethium](rcp-fe-lol-tft-promethium.md) | Lazy | Feature | Ao Shin's Ascent mode |
| [rcp-fe-lol-tft-troves](rcp-fe-lol-tft-troves.md) | Non-lazy | Feature | TFT Troves assets |
| [rcp-fe-lol-tft-team-planner](rcp-fe-lol-tft-team-planner.md) | Lazy | Feature | TFT team planner |

### Store & Monetization

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-store](rcp-fe-lol-store.md) | Lazy | Feature | In-game store |
| [rcp-fe-lol-yourshop](rcp-fe-lol-yourshop.md) | Lazy | Feature | Personalized shop offers |
| [rcp-fe-lol-loot](rcp-fe-lol-loot.md) | Lazy | Feature | Hextech crafting |
| [rcp-fe-lol-paw](rcp-fe-lol-paw.md) | Lazy | Feature | In-client purchases |

### Cosmetics

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-skins-picker](rcp-fe-lol-skins-picker.md) | Non-lazy | Feature | Skin selection |

### Events

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-event-hub](rcp-fe-lol-event-hub.md) | Lazy | Feature | Seasonal events/battle pass |

### Security & Compliance

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-kickout](rcp-fe-lol-kickout.md) | Non-lazy | Feature | Kickout/anti-addiction |
| [rcp-fe-lol-pft](rcp-fe-lol-pft.md) | Lazy | Feature | Player Feedback Tool |

### New Player Experience

| Plugin | Loading | Role | Description |
|--------|---------|------|-------------|
| [rcp-fe-lol-new-player-experience](rcp-fe-lol-new-player-experience.md) | Lazy | Feature | Tutorials/onboarding |

## Dependency Graph

```
rcp-fe-plugin-runner (preloaded)
└── rcp-fe-common-libs (foundation)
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
    ├── rcp-fe-lol-champion-statistics (standalone)
    │
    │   Backend Data (no JS)
    ├── rcp-be-lol-game-data
    ├── rcp-be-lol-license-agreement
    ├── rcp-be-sanitizer
    └── rcp-fe-lol-static-assets

    Feature Plugins (loaded on demand)
    ├── rcp-fe-lol-champ-select
    ├── rcp-fe-lol-clash
    ├── rcp-fe-lol-collections
    ├── rcp-fe-lol-esports-spectate
    ├── rcp-fe-lol-event-hub
    ├── rcp-fe-lol-highlights
    ├── rcp-fe-lol-kickout
    ├── rcp-fe-lol-leagues
    ├── rcp-fe-lol-loot
    ├── rcp-fe-lol-match-history
    ├── rcp-fe-lol-new-player-experience
    ├── rcp-fe-lol-postgame
    ├── rcp-fe-lol-store
    ├── rcp-fe-lol-tft
    ├── rcp-fe-lol-tft-promethium
    ├── rcp-fe-lol-tft-troves
    └── rcp-fe-lol-yourshop
```

## By Role

### Foundation (must load first)
- **rcp-fe-common-libs** — Core utilities, DataBinding, vendor libraries
- **rcp-fe-ember-libs** — Ember.js framework runtime
- **rcp-fe-lol-uikit** — 73 UI Web Components
- **rcp-fe-lol-shared-components** — Business components (Regalia, modals, etc.)

### Infrastructure
- **rcp-fe-plugin-runner** — Plugin loader and bootstrapper (preloaded first)
- **rcp-fe-lol-navigation** — Client navigation and home screen
- **rcp-fe-lol-l10n** — Localization system
- **rcp-fe-audio** — Web Audio engine
- **rcp-fe-lol-typekit** — Font loading
- **rcp-fe-lol-lock-and-load** — Plugin startup gating

### Backend Data
- **rcp-be-lol-game-data** — Static game data (champions, icons, TFT data)
- **rcp-be-lol-license-agreement** — EULA/ToU text files by region/locale
- **rcp-be-sanitizer** — Text filtering rules and character mappings
- **rcp-fe-lol-static-assets** — Allowed character sets per locale
- **rcp-fe-lol-champion-statistics** — Champion play rate data

### Player Profile & Social
- **rcp-fe-lol-profiles** — Summoner profiles
- **rcp-fe-lol-social** — Friends list and chat
- **rcp-fe-lol-parties** — Party/lobby system
- **rcp-fe-lol-premade-voice** — Voice chat

### Game Features
- **rcp-fe-lol-settings** — Client settings UI
- **rcp-fe-lol-champ-select** — Champion select UI (316 translation keys)
- **rcp-fe-lol-champion-details** — Champion details panel
- **rcp-fe-lol-match-history** — Match history display
- **rcp-fe-lol-postgame** — Post-game screen (505 keys)
- **rcp-fe-lol-collections** — Champions/skins/runes/emotes management
- **rcp-fe-lol-highlights** — Game highlight clips
- **rcp-fe-lol-leagues** — Ranked/leagues progression
- **rcp-fe-lol-objectives** — Missions and objectives

### Game Modes
- **rcp-fe-lol-clash** — Clash tournament system (2034 keys)
- **rcp-fe-lol-esports-spectate** — Esports spectating

### TFT (Teamfight Tactics)
- **rcp-fe-lol-tft** — Main TFT interface (4 translation files)
- **rcp-fe-lol-tft-promethium** — Ao Shin's Ascent mode
- **rcp-fe-lol-tft-troves** — TFT Troves assets
- **rcp-fe-lol-tft-team-planner** — TFT team planner

### Store & Monetization
- **rcp-fe-lol-store** — In-game store
- **rcp-fe-lol-yourshop** — Personalized shop offers
- **rcp-fe-lol-loot** — Hextech crafting (2071 keys)
- **rcp-fe-lol-paw** — In-client purchases

### Cosmetics
- **rcp-fe-lol-skins-picker** — Skin selection

### Events
- **rcp-fe-lol-event-hub** — Seasonal events/battle pass

### Security & Compliance
- **rcp-fe-lol-kickout** — Kickout/anti-addiction
- **rcp-fe-lol-pft** — Player Feedback Tool

### New Player Experience
- **rcp-fe-lol-new-player-experience** — Tutorials/onboarding

## Loading Types

### Preloaded (loaded before all others)
- `rcp-fe-plugin-runner`

### Non-lazy (loaded immediately at startup)
- `rcp-fe-common-libs`, `rcp-fe-ember-libs`, `rcp-fe-audio`
- `rcp-fe-lol-uikit`, `rcp-fe-lol-shared-components`, `rcp-fe-lol-typekit`
- `rcp-fe-lol-navigation`, `rcp-fe-lol-l10n`, `rcp-fe-lol-lock-and-load`
- `rcp-be-lol-game-data`, `rcp-be-lol-license-agreement`, `rcp-be-sanitizer`
- `rcp-fe-lol-static-assets`, `rcp-fe-lol-champion-statistics`
- `rcp-fe-lol-profiles`, `rcp-fe-lol-social`, `rcp-fe-lol-parties`, `rcp-fe-lol-premade-voice`
- `rcp-fe-lol-champ-select`, `rcp-fe-lol-champion-details`
- `rcp-fe-lol-postgame`, `rcp-fe-lol-highlights`, `rcp-fe-lol-leagues`
- `rcp-fe-lol-clash`, `rcp-fe-lol-objectives`
- `rcp-fe-lol-tft-troves`, `rcp-fe-lol-skins-picker`
- `rcp-fe-lol-kickout`

### Lazy (loaded on demand)
- `rcp-fe-lol-settings`, `rcp-fe-lol-collections`
- `rcp-fe-lol-match-history`, `rcp-fe-lol-esports-spectate`
- `rcp-fe-lol-event-hub`, `rcp-fe-lol-loot`
- `rcp-fe-lol-store`, `rcp-fe-lol-yourshop`
- `rcp-fe-lol-tft`, `rcp-fe-lol-tft-promethium`
- `rcp-fe-lol-tft-team-planner`
- `rcp-fe-lol-new-player-experience`
- `rcp-fe-lol-paw`, `rcp-fe-lol-pft`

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
- **TFT**: Teamfight Tactics
- **Clash**: Tournament system
- **Loot**: Hextech crafting
- **Match History**: Game history
- **Postgame**: End-of-game screen
- **Collections**: Skins, champions, runes
- **Highlights**: Game clips
- **Esports**: Professional match spectating
- **Event Hub**: Seasonal events
- **Kickout**: Anti-addiction compliance
- **NPE**: New player experience
