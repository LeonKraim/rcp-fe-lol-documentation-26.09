# rcp-fe-lol-navigation

!!! info "Infrastructure Plugin"
    The **main navigation system** — handles the client home screen, tabs, game state transitions, and coordinates all client screen routing.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-navigation` |
| **JS Size** | 1,447 KB |
| **CSS Size** | 489 KB |
| **Dependencies** | 10 plugins |
| **Role** | Infrastructure |
| **WAD Size** | 48 MB |
| **DataBinding Endpoints** | 50+ |
| **Unique Property Bindings** | 800+ |

## Purpose

The navigation plugin is the largest infrastructure plugin. It manages the client's main navigation bar, home screen, activity center, and coordinates transitions between all client screens (lobby, store, loot, profiles, etc.). It is the primary routing layer for the League of Legends client frontend.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-common-libs` | Core utilities, helpers, data binding |
| `rcp-fe-ember-libs` | Ember.js framework, component lifecycle |
| `rcp-fe-lol-shared-components` | Shared UI components (buttons, modals, layout) |
| `rcp-fe-lol-uikit` | UI component library (design system) |
| `rcp-fe-lol-l10n` | Localization and i18n |
| `rcp-fe-lol-lock-and-load` | Startup gating, initialization sequencing |
| `rcp-fe-lol-objectives` | Missions display, objective tracking |
| `rcp-fe-lol-paw` | In-client purchases, PAW integration |
| `rcp-fe-lol-pft` | Player Feedback Tool |
| `rcp-fe-audio` | Sound effects, audio cues |

---

## Key Exports / Public API

### Ember Components

| Export | Type | Description |
|--------|------|-------------|
| `rcp-fe-lol-navigation-app` | Ember Component | Main application wrapper. Root component that bootstraps the navigation system, manages top-level layout, and provides the navigation shell for all client screens. |
| `rcp-fe-lol-navigation-screen` | Ember Component | Screen switching component. Handles transitions between client screens, manages screen visibility, and coordinates screen lifecycle events. |

### Sub-Apps

| Export | Type | Description |
|--------|------|-------------|
| `rcp-fe-lol-navigation/activity-center` | Sub-app | Activity center sub-application. Displays media cards, featured content, news, and promotional material within the client home screen. |

---

## Navigation Manager API

The navigation manager is the central orchestrator for all navigation-related operations. It is exposed as a service and provides the following methods:

### Button Subscriptions

| Method | Signature | Description |
|--------|-----------|-------------|
| `playButtonSubscribe` | `(callback: Function) → void` | Subscribe to play button click events. The callback is invoked when the user clicks the Play button in the navigation bar. |
| `lobbyButtonSubscribe` | `(callback: Function) → void` | Subscribe to lobby button click events. The callback is invoked when the user clicks the Lobby button. |
| `tftLobbySubscribe` | `(callback: Function) → void` | Subscribe to TFT lobby events. The callback is invoked for TFT-specific lobby transitions. |

### Lobby Management

| Method | Signature | Description |
|--------|-----------|-------------|
| `setIsShowingLobby` | `(isShowing: boolean) → void` | Set the lobby visibility state. Controls whether the lobby panel is displayed in the navigation bar. |
| `clearActive` | `() → Function` | Clear the active navigation state. Returns a restore function that can be called to reinstate the previous active state. Useful for temporary overlays or modals. |

### Navigation

| Method | Signature | Description |
|--------|-----------|-------------|
| `showHome` | `() → void` | Navigate to the home screen. Programmatically triggers navigation to the home hub. |

### Telemetry

| Method | Signature | Description |
|--------|-----------|-------------|
| `sendTFTScreenLoadTelemetryEvent` | `(data: { path: string, screen: string, subScreen: string }) → void` | Send TFT screen load telemetry event. Tracks screen navigation analytics for TFT integration. |

---

## DataBinding Endpoints (50+)

The navigation plugin subscribes to a large number of DataBinding endpoints to manage client state. These are categorized below by functional area.

### Region & Locale

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/region-locale` | Region and locale data for the current client instance | `{ region: string, locale: string, webRegion: string }` |
| `/riotclient/region-locale` | Riot client locale settings | `{ locale: string, region: string }` |
| `/riotclient/region-locale-override` | Locale override settings (debug) | `{ locale: string } \| null` |

### Game Flow

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-gameflow/v1/session` | Current game flow session state | `{ phase: string, gameMode: string, ... }` |
| `/lol-gameflow/v1/gameflow-phase` | Current gameflow phase | `string` (enum: `None`, `Lobby`, `Matchmaking`, `ReadyCheck`, `ChampSelect`, `GameStart`, `InProgress`, `WaitingForStats`, `EndOfGame`) |
| `/lol-gameflow/v1/tft/gameflow-phase` | TFT-specific gameflow phase | `string` |

### Login & Authentication

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-login/v1/session` | Login session state | `{ state: string, summoner: object }` |
| `/lol-login/v1/login-connection-state` | Login connection state | `string` (enum: `Connected`, `Connecting`, `Disconnected`, etc.) |
| `/lol-login/v1/login-queue-state` | Login queue position and state | `{ position: number, estimatedWait: number }` |
| `/lol-login/v1/login-data-packet` | Login data packet with auth tokens | `object` |
| `/v1/authorization` | Authorization state | `{ entitlements: string[], scopes: string[] }` |

### Matchmaking & Ready Check

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-matchmaking/v1/ready-check` | Ready check state | `{ state: string, playerResponse: string, timer: number }` |
| `/lol-matchmaking/v1/search` | Matchmaking search state | `{ dodgeData: object, estimatedWaitTime: number }` |
| `/lol-matchmaking/v1/lobby` | Matchmaking lobby | `{ lobbyId: string, members: object[] }` |

### Summoner & Profile

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-summoner/v1/summoner-requests-ready` | Whether summoner data is ready | `boolean` |
| `/lol-summoner/v1/current-summoner` | Current summoner data | `{ summonerId: number, displayName: string, ... }` |
| `/v1/current-summoner` | Current summoner (alternate path) | `{ accountId: number, summonerId: number, ... }` |

### Settings

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-settings/v2/local/lol-user-experience` | UX settings (NPE state, etc.) | `{ hasSeenNewPlayerExperience: boolean, ... }` |
| `/lol-settings/v2/ready` | Settings system ready state | `boolean` |
| `/v2/account/LCUPreferences/lol-home` | Home screen preferences | `{ layout: string, ... }` |

### Honor System

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-honor-v2/v1/level-change-notifications` | Honor level change notifications | `array` of `{ levelChange: number, ... }` |
| `/lol-honor-v2/v1/config` | Honor system configuration | `{ maxLevel: number, ... }` |

### Activity Center

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-activity-center/v1/ready` | Activity center readiness | `boolean` |
| `/lol-activity-center/v1/cards` | Activity center card data | `array` of `{ id: string, title: string, ... }` |
| `/lol-activity-center/v1/media-cards` | Media cards for activity center | `array` of `{ mediaType: string, url: string, ... }` |

### Loot & Inventory

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-inventory/v1/wallet/mgs_opal_shield` | Wallet data (RP, BE, etc.) | `{ RP: number, BE: number }` |
| `/lol-loot/v1/player-loot` | Player loot items | `array` of `{ lootId: string, count: number, ... }` |
| `/lol-loot/v1/ready` | Loot system readiness | `boolean` |

### Store

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-store/v1/getStoreUrl` | Store URL endpoint | `string` |
| `/lol-store/v1/status` | Store status | `{ isDown: boolean }` |

### Seasons & Ranked

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-seasons/v1/season/should-ac-refresh` | Season annual challenge refresh | `boolean` |
| `/lol-ranked/v1/current-ranked-stats` | Current ranked statistics | `{ queue: string, tier: string, division: string }` |
| `/lol-ranked/v1/ranked_stats` | Ranked stats by queue | `object` |

### Services & Configuration

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-service-status/v1/lcu-status` | LCU service status | `{ status: string, incidents: array }` |
| `/lol-platform-config/v1/initial-configuration-complete` | Platform config ready | `boolean` |
| `/lol-loyalty/v1/status-notification` | Loyalty status notification | `{ status: string }` |

### Navigation

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/navigation-button-data` | Navigation button configuration data | `object` with button definitions |
| `/navigation/current-tab` | Current active tab | `string` |

### TFT Integration

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/v1/tft/homeHub` | TFT home hub data | `{ featuredItems: array, ... }` |
| `/v2/tft/battlepass` | TFT battlepass state | `{ level: number, xp: number, ... }` |
| `/v2/tft/clash` | TFT clash state | `{ state: string }` |

### Rewards & Products

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/v1/login-rewards/state` | Login rewards state | `{ rewards: array, claimed: boolean }` |
| `/v1/products/league_of_legends/state` | Product state for LoL | `{ ownedSkins: array, ... }` |

### Spectate

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-spectate/v1/spectate/featured-games` | Featured games for spectating | `array` of `{ gameList: array }` |
| `/lol-spectate/v1/spectate/launch` | Spectate launch data | `object` |

### Clash

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-clash/v1/active-tournaments` | Active clash tournaments | `array` of `{ tournamentId: number }` |
| `/lol-clash/v1/player` | Clash player data | `{ token: string, teamId: number }` |

### Client Config

| Endpoint | Purpose | Data Type |
|----------|---------|-----------|
| `/lol-pft/v2/pft-data` | Player feedback tool data | `object` |
| `/lol-anti-addiction/v1/status` | Anti-addiction (shutdown law) status | `{ isShutdownRequired: boolean }` |
| `/lol-email-verification/v1/is-verified` | Email verification status | `boolean` |

---

## Game States

The navigation plugin manages transitions between the following game states. Each state corresponds to a specific screen or mode in the client.

| State | Description | Screen Component |
|-------|-------------|-----------------|
| `lobby` | Party lobby — pre-game group formation | Lobby screen |
| `game-select` | Game mode selection (Ranked, Normal, ARAM, etc.) | Game select screen |
| `game-mode` | Specific game mode details | Game mode screen |
| `matchmaking` | Active matchmaking search | Matchmaking screen |
| `ready-check` | Ready check confirmation | Ready check screen |
| `clash` | Clash tournament mode | Clash screen |
| `collection` | Champion and skin collection | Collection screen |
| `store` | In-client store | Store screen |
| `loot` | Loot and capsule opening | Loot screen |
| `spectate` | Spectating another player's game | Spectate screen |
| `honor` | Post-game honor screen | Honor screen |
| `end-of-game` | Post-game summary and rewards | End-of-game screen |
| `profile` | Summoner profile view | Profile screen |
| `ranked` | Ranked information and stats | Ranked screen |
| `tutorial` | Tutorial and new player experience | Tutorial screen |

---

## Major Internal Modules

### Navigation Screen Manager

The screen manager handles active screen/tab selection and game state transitions. It is the core routing engine that determines which screen component is rendered based on the current game flow state and user navigation.

**Responsibilities:**
- Track active screen and tab state
- Coordinate transitions between screens
- Handle deep link navigation
- Manage screen component lifecycle (mount/unmount)

### PIP Manager (22 references)

Picture-in-Picture manager for stream overlays. Provides the ability to display live stream content in a minimized overlay panel while navigating other screens.

**Responsibilities:**
- Manage PIP panel visibility and positioning
- Handle stream playback in PIP mode
- Coordinate PIP with screen transitions
- Manage PIP user interactions (close, expand, move)

### Activity Center

The activity center sub-application displays media cards, featured content, news, and promotional material on the home screen.

**Responsibilities:**
- Render media cards (images, videos, links)
- Handle card interactions (click, dismiss)
- Manage activity center loading states
- Coordinate with home hub data

### Tab Configuration (73 references)

Manages navigation tabs, deep links, visibility rules, and tab ordering. The most referenced internal module, handling complex tab state management.

**Responsibilities:**
- Define tab hierarchy and ordering
- Manage tab visibility based on game state
- Handle deep link resolution
- Coordinate tab animations and transitions
- Manage tab-specific content loading

### ANTLR Parser

A full ANTLR4 grammar parser (~30+ modules) for processing complex configuration or routing expressions. Includes lexer, parser, ATN (Augmented Transition Network), and DFA (Deterministic Finite Automaton) implementations.

**Components:**
- **Lexer**: Tokenizes input strings into grammar tokens
- **Parser**: Builds parse trees from token streams
- **ATN**: Augmented Transition Network for grammar state tracking
- **DFA**: Deterministic Finite Automaton for efficient token recognition

### Status Ticker

Server status display and incident notifications. Shows real-time server status information in the navigation area.

**Responsibilities:**
- Display server status (online, degraded, offline)
- Show incident notifications
- Handle status ticker animations
- Coordinate with service status API

### Honor System

Handles honor level change celebrations and demotion warnings. Manages the visual feedback for honor-related events.

**Responsibilities:**
- Display honor level change animations
- Show demotion warnings
- Handle honor celebration effects
- Coordinate with honor DataBinding endpoints

### Missions Tracker

Mission progress tracking and series management. Displays mission objectives and tracks completion progress.

**Responsibilities:**
- Track mission progress
- Display mission series
- Handle mission completion events
- Coordinate with objectives plugin

### Login Queue

Queue position display and cancel queue functionality. Manages the visual representation of login queue state.

**Responsibilities:**
- Display queue position
- Show estimated wait time
- Handle queue cancellation
- Coordinate with login session state

### NPE Flow (New Player Experience)

First touch, tutorial paths, and name creation. Manages the new player experience flow for first-time users.

**Responsibilities:**
- Guide new players through first experience
- Handle tutorial path selection
- Manage name creation flow
- Track NPE completion state

### Shutdown Law

Korean shutdown law compliance (Cinderella Law). Enforces play time restrictions for minors during specified hours.

**Responsibilities:**
- Check shutdown law status
- Display shutdown warnings
- Handle shutdown countdown
- Coordinate with anti-addiction API

### Email Verification

Email verification flow for account security. Manages the email verification prompt and completion state.

**Responsibilities:**
- Display email verification prompt
- Handle verification completion
- Track verification state
- Coordinate with email verification API

### Vignette System

Level up, honor, and challenge celebration effects. Manages full-screen celebration animations and overlays.

**Responsibilities:**
- Display level up celebrations
- Show honor vignettes
- Handle challenge completion effects
- Coordinate with vignette animations

### Skin Carousel

Featured skins display on the home screen. Manages the rotating skin showcase carousel.

**Responsibilities:**
- Display featured skins
- Handle carousel rotation
- Manage skin preview interactions
- Coordinate with store data

### Info Hub

Information hub with events and news. Displays informational content and event announcements.

**Responsibilities:**
- Display informational cards
- Handle event announcements
- Manage content updates
- Coordinate with activity center

### Rewards System

Login rewards and loot integration. Manages reward display and claiming flows.

**Responsibilities:**
- Display login rewards
- Handle reward claiming
- Show loot integration
- Coordinate with rewards API

### TFT Integration

TFT home hub and battlepass integration. Manages TFT-specific navigation and content display.

**Responsibilities:**
- Display TFT home hub
- Handle TFT battlepass display
- Manage TFT-specific navigation
- Coordinate with TFT DataBinding endpoints

---

## Events

### Listened To (Incoming Events)

| Event | Source | Purpose |
|-------|--------|---------|
| `homeHubsAreLoaded` | Home hub system | Home hubs finished loading; triggers navigation ready state |
| `homeHubsAreLoading` | Home hub system | Home hubs started loading; shows loading state |
| `riotPlugin.pluginLoaded` | Plugin system | Plugin loaded; updates plugin dependency state |
| `riotPlugin.pluginLoading` | Plugin system | Plugin loading; tracks dependency loading |
| `riot.userInitiatedExit` | Client system | User initiated exit; triggers shutdown flow |
| `close-modal` | Modal system | Modal closed; restores navigation state |
| `fullPageModalClose` | Modal system | Full page modal closed; restores navigation state |
| `rewardContentShowing` | Rewards system | Reward content displayed; adjusts navigation overlay |

### Emitted (Outgoing Events)

| Event | Target | Purpose |
|-------|--------|---------|
| `navigate` | Navigation system | Navigate to specified screen |
| `setNavBarState` | Navigation bar | Set navigation bar state (visible, hidden, minimized) |
| `setSelectedGame` | Game mode selector | Set selected game mode |
| `hideLobby` | Lobby system | Hide the lobby panel |
| `showFirstExperience` | NPE system | Show first experience flow |
| `Window.Minimize` | Window manager | Minimize the client window |
| `RiotClient.Exit` | Riot client | Exit the Riot client |

---

## Notable Patterns

!!! info "ANTLR4 Parser"
    Unusually for a navigation plugin, this bundle includes a full ANTLR4 parser (~30+ modules) for grammar processing. This is used for parsing complex configuration or routing expressions, enabling sophisticated navigation rules and conditional screen transitions.

!!! info "Extremely Stateful"
    Over 800 unique property bindings observed in DataBinding — making this one of the most stateful plugins in the system. This reflects the plugin's role as the central state coordinator for all client screens.

!!! info "Tab Configuration Complexity"
    With 73 references, the Tab Configuration module is the most referenced internal module, handling complex tab visibility rules, deep links, and state-dependent tab ordering.

!!! info "PIP Manager Usage"
    The PIP Manager (22 references) indicates significant investment in picture-in-picture functionality, allowing users to watch streams while navigating other client screens.

!!! info "TFT Integration"
    TFT has its own dedicated DataBinding endpoints and telemetry, indicating deep integration rather than a simple overlay.

!!! info "Korean Compliance"
    The Shutdown Law module handles Korean Cinderella Law compliance, demonstrating region-specific regulatory adherence built directly into the navigation system.

---

## Startup Sequence

1. **Lock-and-Load Gating**: Navigation waits for `rcp-fe-lol-lock-and-load` to signal readiness
2. **Settings Load**: Waits for `/lol-settings/v2/ready` endpoint
3. **Summoner Ready**: Waits for `/lol-summoner/v1/summoner-requests-ready`
4. **Login Session**: Establishes `/lol-login/v1/session` connection
5. **Game Flow**: Initializes `/lol-gameflow/v1/session` state
6. **Home Hubs**: Waits for `homeHubsAreLoaded` event
7. **Activity Center**: Loads `/lol-activity-center/v1/ready` state
8. **Navigation Ready**: Full navigation system operational

---

## State Transitions

```
None → Lobby → Matchmaking → ReadyCheck → ChampSelect → GameStart → InProgress → WaitingForStats → EndOfGame
  ↓        ↓           ↓            ↓            ↓
Lobby   GameSelect  GameMode     Clash        Tutorial
```

Each transition triggers:
1. Screen component unmount (old)
2. Navigation state update
3. Screen component mount (new)
4. DataBinding endpoint subscriptions
5. Event emissions for dependent plugins
