# rcp-fe-lol-shared-components

!!! info "Foundation Plugin"
    Provides **55+ business components** — Regalia, modals, notifications, layer management, and all shared UI infrastructure for the League client.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-shared-components` |
| **JS Size** | 1,605 KB |
| **CSS Size** | 561 KB |
| **Dependencies** | 5 plugins |
| **Role** | Foundation |
| **WAD Size** | 23.2 MB |

## Purpose

Shared components provides the business-level UI components used across multiple features: player identity (Regalia), modals, toasts, notifications, honor system, layer management, and more. It has the largest WAD file (23.2 MB) containing textures, Lottie animations, and game data.

All exports are getter functions — you call them to obtain singleton instances of managers, settings objects, and handlers.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-lol-uikit` | Base UI components |
| `rcp-fe-ember-libs` | Ember.js framework |
| `rcp-fe-lol-l10n` | Localization |

---

## Complete Export List

All exports are **getter functions** that return singleton instances or resolved references.

### Layer / Overlay Management

These managers control the entire overlay/layering system for the client UI.

| Export | Returns | Description |
|--------|---------|-------------|
| `getFlyoutManager()` | `FlyoutManager` | Controls flyout panel lifecycle, positioning, and stacking. Flyouts anchor to trigger elements and auto-dismiss. |
| `getModalManager()` | `ModalManager` | Controls modal dialog lifecycle. Supports stacked modals, backdrop遮罩, and escape-to-close. |
| `getTooltipManager()` | `TooltipManager` | Controls tooltip lifecycle and positioning. Handles hover-delay, anchor tracking, and content rendering. |
| `getToastManager()` | `ToastManager` | Controls toast notification queue. Manages auto-dismiss timers, stacking, and priority ordering. |
| `getLayerManager()` | `LayerManager` | Central layer management for the in-client UI. Manages z-index stacking, layer registration, and focus trapping across all overlay types. |
| `getLayerWindowManager()` | `LayerWindowManager` | Window-level layer management. Extends `LayerManager` to handle the top-level window container and cross-window layer coordination. |

### Screen Management

| Export | Returns | Description |
|--------|---------|-------------|
| `getCurrentScreenRoot()` | `ScreenRoot` | Returns the current screen root element — the top-level Ember view for the active screen. |
| `getActiveScreenRoot()` | `ScreenRoot` | Returns the active (focused/visible) screen root element. May differ from current during transitions. |
| `getAllRenderStackNames()` | `string[]` | Returns an array of all registered render stack names (e.g., `"champ-select"`, `"profile"`, `"lobby"`). |
| `getTopRenderStackName()` | `string` | Returns the name of the topmost render stack currently displayed. |

### Settings

| Export | Returns | Description |
|--------|---------|-------------|
| `getUXSettingsReadyPromise()` | `Promise<UXSettings>` | Returns a promise that resolves when UX settings are loaded and ready. Use this for async initialization. |
| `getUXSettings()` | `UXSettings` | Returns current UX settings synchronously. Contains `potatoMode` (low-spec mode), motion settings, and other user experience preferences. |
| `getCurrentMachineSpec()` | `MachineSpec` | Returns the detected machine specification (low/medium/high) used for automatic quality adjustments. |

### UI Element Getters

Factory functions that create player identity and status UI elements.

| Export | Returns | Description |
|--------|---------|-------------|
| `getIconElement()` | `(summonerId, options) → HTMLElement` | Avatar icon element creator. Renders the circular player icon with border, based on summoner ID and configuration options. |
| `getRingElement()` | `(summonerId, options) → HTMLElement` | Level ring element creator. Renders the ring surrounding the avatar icon, colored by summoner level tier (orange/gold for high levels). |
| `getAvailabilityElement()` | `(status) → HTMLElement` | Online status indicator element creator. Renders the colored dot (green/yellow/red/gray) indicating player availability. |
| `getHovercardOptions()` | `HovercardOptions` | Returns default hovercard configuration options (positioning, delays, animation settings). |
| `getWindowRectPromise()` | `Promise<WindowRect>` | Returns a promise that resolves with the current client window dimensions `{ x, y, width, height }`. |

### Handler Resolvers

Functions that resolve to handlers for navigating to specific client sections.

| Export | Returns | Description |
|--------|---------|-------------|
| `resolveOpenSettingsHandler()` | `Function` | Returns a handler function that opens the client settings panel. |
| `resolveCloseSettingsHandler()` | `Function` | Returns a handler function that closes the client settings panel. |
| `resolveRunesHandler()` | `Function` | Returns a handler function that opens the rune page editor. |
| `resolveFreeToPlayHandler()` | `Function` | Returns a handler function that opens the free-to-play champion rotation view. |
| `getChampCollectionsHandler()` | `Function` | Returns a handler function for navigating to champion collections (skins, champions owned). |
| `resolvePartiesHandler()` | `Function` | Returns a handler function for navigating to the parties/lobby system. |

### Utility

| Export | Returns | Description |
|--------|---------|-------------|
| `getTierNameToOrdinal()` | `Function` | Returns a mapping function from rank tier names (`"bronze"`, `"silver"`, `"gold"`, etc.) to their numeric ordinal values. Used for sorting and comparing ranked tiers. |

---

## API Sub-modules

These are accessed via the plugin's internal module system and provide API wrappers for specific features.

### `getApi_AccountVerification()`

Returns `AccountVerificationApi` — API client for account verification flows.

### `getApi_SharedPlayerBehaviorApps()`

Returns `SharedPlayerBehaviorApps` — API client for shared player behavior applications (honor, report, feedback systems).

### `getApi_SharedDiscordPopupComponents()`

Returns an object containing Discord integration components:

```javascript
{
  DiscordBetaComponent,          // Discord beta opt-in UI
  DiscordButtonComponent,        // Discord linking button
  DiscordLinkingPopupComponent,  // Full Discord linking popup flow
  DiscordPopupComponent          // Discord notification popup
}
```

### `getApi_HomeRegistry()`

Returns `HomeRegistry` — Registry for home screen customizations. Provides handler resolvers:

```javascript
{
  resolveOpenSettingsHandler,   // Same as top-level export
  resolveCloseSettingsHandler   // Same as top-level export
}
```

### `getSharedEmberComponents()`

Returns shared Ember components used across the client:

```javascript
{
  PlayerNameComponent,    // Player name display component
  PlayerNameInputApi      // Player name input/edit API
}
```

---

## DataBinding Endpoints (46)

These are the endpoints this plugin reads from or subscribes to for live data binding.

### Configuration & Session

| Endpoint | Description |
|----------|-------------|
| `/v1/configuration` | Client configuration data |
| `/v1/session` | Current client session state |
| `/v1/authorization/access-token` | Current access token |
| `/system/v1/builds` | Client build version info |
| `/riotclient/system-info/v1/basic-info` | System information (OS, GPU, etc.) |
| `/riotclient/region-locale` | Region and locale settings |
| `/region-locale` | Region/locale (alternate path) |

### Summoner & Player

| Endpoint | Description |
|----------|-------------|
| `/v1/current-summoner` | Current summoner profile data |
| `/v1/summary-player-data/local-player` | Aggregated local player summary |

### Regalia & Titles

| Endpoint | Description |
|----------|-------------|
| `/v2/current-summoner/regalia` | Current summoner's regalia (crest, banner, ranked badge) |
| `/v2/titles/all` | All available titles |
| `/v2/titles/local-player` | Local player's unlocked titles |
| `/v3/inventory/REGALIA_BANNER` | Regalia banner inventory |

### Champion Mastery & Challenges

| Endpoint | Description |
|----------|-------------|
| `/v1/local-player/champion-mastery-sets-and-rewards` | Champion mastery sets and available rewards |
| `/v1/challenges/category-data` | Challenge category definitions |
| `/v1/challenges/local-player` | Local player's challenge progress |

### Game & Match

| Endpoint | Description |
|----------|-------------|
| `/v1/participants` | Current game participants |

### Login

| Endpoint | Description |
|----------|-------------|
| `/lol-login/v1/session` | Login session data |

### Settings & Preferences

| Endpoint | Description |
|----------|-------------|
| `/lol-settings/v1/local/lol-replays` | Replay settings |
| `/lol-settings/v1/local/lol-user-experience` | UX settings (potato mode, motion) |
| `/lol-tastes/v1/skins-model` | Skins taste/preference data |
| `/lol-platform-config/v1/namespaces/*` | Platform configuration (wildcard namespace) |

### Discord Integration

| Endpoint | Description |
|----------|-------------|
| `/lol-client-config/v3/client-config/lol.client_settings.discordIntegrationBeta.enabled` | Discord integration beta flag |

---

## Web Components (55+)

All web components are registered by this plugin and available for use in the client UI.

### Regalia System (Player Identity)

The Regalia system renders all player identity visual elements — crests, banners, badges, and hovercards.

#### Crest Components

| Tag | Description |
|-----|-------------|
| `<lol-regalia-crest-element>` | Player crest/shield (v1) — displays ranked badge and faction emblem |
| `<lol-regalia-crest-v2-element>` | Crest v2 — updated design with animated elements |

#### Crystal Component

| Tag | Description |
|-----|-------------|
| `<lol-regalia-crystal-element>` | Crystal element — decorative crystal graphic used in ranked displays |

#### Banner Components

| Tag | Description |
|-----|-------------|
| `<lol-regalia-banner-element>` | Player banner (v1) — horizontal banner displaying summoner name and title |
| `<lol-regalia-banner-v2-element>` | Banner v2 — updated design with additional styling options |

#### Hovercard Components

| Tag | Description |
|-----|-------------|
| `<lol-regalia-hovercard-element>` | Hover card (v1) — popup card shown when hovering a player identity element |
| `<lol-regalia-hovercard-v2-element>` | Hovercard v2 — updated design with richer content and animations |

#### Parties Components

| Tag | Description |
|-----|-------------|
| `<lol-regalia-parties-element>` | Parties display (v1) — regalia shown in party/lobby context |
| `<lol-regalia-parties-v2-element>` | Parties v2 — updated party regalia with animated elements |

#### Profile Components

| Tag | Description |
|-----|-------------|
| `<lol-regalia-profile-element>` | Profile display (v1) — full regalia composition for the profile page |
| `<lol-regalia-profile-v2-element>` | Profile v2 — updated profile regalia with animated components |

#### Ranked Banner Components

| Tag | Description |
|-----|-------------|
| `<lol-regalia-ranked-banner-element>` | Ranked banner (v1) — banner displaying ranked tier, division, and LP |
| `<lol-regalia-ranked-banner-v2-element>` | Ranked banner v2 — updated design with animated ranked elements |

#### Emblem Component

| Tag | Description |
|-----|-------------|
| `<lol-regalia-emblem-element>` | Emblem display — renders achievement or rank emblems |

#### Identity Customizer

| Tag | Description |
|-----|-------------|
| `<lol-regalia-identity-customizer-element>` | Identity customization UI — allows players to select and customize their regalia |

#### Post-Game

| Tag | Description |
|-----|-------------|
| `<lol-regalia-postgame-toast-element>` | Post-game toast — displays regalia summary after game completion |

### Eternals Components

| Tag | Description |
|-----|-------------|
| `<lol-eternals-mastery-vignette>` | Mastery vignette — displays champion mastery progress and milestones |
| `<lol-eternals-rekindled-vignette>` | Rekindled vignette — displays rekindled eternal tracking and milestones |

### Social Components

| Tag | Description |
|-----|-------------|
| `<lol-social-avatar-availability>` | Avatar online status indicator — colored dot showing player availability |
| `<lol-social-avatar-icon>` | Avatar icon — circular player icon with level border |
| `<lol-parties-comm-halo>` | Communication halo — visual indicator for voice/party communication state |

### Layer Content Slots

These are content slot components used by the layer management system to render content into different overlay layers.

| Tag | Description |
|-----|-------------|
| `<lc-flyout-content>` | Flyout content slot — renders content in the flyout overlay layer |
| `<lc-modal-content>` | Modal content slot — renders content in the modal overlay layer |
| `<lc-tooltip-content>` | Tooltip content slot — renders content in the tooltip overlay layer |
| `<lc-toast-content>` | Toast content slot — renders content in the toast overlay layer |
| `<lc-layer-content>` | Generic layer content slot — renders content in the base layer |
| `<lc-layer-window-content>` | Window layer content slot — renders content in the top-level window layer |

---

## Internal Modules

| Module | Purpose |
|--------|---------|
| **Regalia Rendering Engine** | Full regalia rendering (crest, banner, crystal, hovercard) with texture atlas support |
| **Social Avatar System** | Avatar icon + availability status with online/offline/busy indicators |
| **Modal/Toast/Layer Manager** | Complete UI overlay management with z-index stacking and focus trapping |
| **Flyout System** | Flyout positioning, lifecycle management, and auto-dismiss |
| **Tooltip System** | Tooltip content rendering with hover-delay and anchor tracking |
| **Eternals Display** | Mastery and rekindled vignette rendering and progress tracking |
| **Parties System** | Party UI components for lobby and matchmaking contexts |
| **Report Modal** | Player reporting workflow with category selection and submission |
| **Verbal Abuse Remedy** | Post-report remedy flow for verbal abuse reports |
| **Honor v3 Explainer** | Honor system onboarding and explainer UI |
| **Discord Integration** | Discord linking UI flow and notification popups |
| **Alias Change** | Summoner alias change modal with validation |
| **Settings Handlers** | Navigation handlers for settings, runes, free-to-play |
| **Champion Collections** | Champion data collection and skin browsing handler |
| **DataBinding Subscriptions** | Reactive data binding to 46 endpoints with automatic re-rendering |

---

## Notable Patterns

!!! info "Dual Regalia Support"
    Both v1 and v2 regalia rendering systems are bundled, supporting both old and new player identity displays. The v2 system includes animated elements and improved visual fidelity.

!!! info "Huge Asset Bundle"
    The 23.2 MB WAD file contains regalia textures, Lottie animations, and game data — much larger than the JS bundle itself.

!!! info "Getter Function Pattern"
    All public API exports are getter functions (`getXxx()`) rather than direct references. This ensures lazy initialization and singleton access — the manager is only instantiated on first call.

!!! info "DataBinding Subscriptions"
    The 46 DataBinding endpoints provide reactive data. Components subscribe to these endpoints and automatically re-render when the underlying data changes (e.g., when the player's regalia is updated after a ranked game).

!!! info "Layer System Architecture"
    The layer system (`LayerManager` + `LayerWindowManager`) provides a unified z-index management system. All overlays (flyouts, modals, tooltips, toasts) register with the layer manager, which handles stacking order, focus trapping, and backdrop遮罩 for modals.
