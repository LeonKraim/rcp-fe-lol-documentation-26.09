# rcp-fe-lol-premade-voice

!!! info "Feature Plugin"
    **Voice chat** — premade voice communication system.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-premade-voice` |
| **JS Size** | 231 KB |
| **CSS Size** | — |
| **Dependencies** | 7 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

Provides the voice chat system for premade parties. Supports push-to-talk, voice activity detection, and mic testing.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Audio system |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-lol-l10n` | Localization |
| `rcp-fe-lol-settings` | Voice settings |
| `rcp-fe-lol-shared-components` | Shared UI components |
| `rcp-fe-lol-social` | Party member data |
| `rcp-fe-lol-uikit` | UI component library |

---

## Provider Init Dependencies

These dependencies are required during plugin initialization:

| Dependency | Purpose |
|------------|---------|
| `Audio` | Audio system for voice I/O |
| `ComponentFactory` | Factory for creating web components |
| `ContextualNotificationManager` | Manages contextual notifications |
| `dataBinding` | Data binding service |
| `FlyoutManager` | Manages flyout/popover UI |
| `logger` | Logging service |
| `ModalManager` | Manages modal dialogs |
| `SharedPlayerBehaviorApps` | Shared player behavior applications |
| `Social` | Social/party data |
| `TemplateHelper` | Template rendering helper |
| `TooltipManager` | Manages tooltip display |
| `tra` | Translation/localization service |
| `webComponents` | Web component registry |

## Provider Add Dependencies

Additional dependencies registered after init:

| Dependency | Purpose |
|------------|---------|
| `Settings` | Voice settings from settings plugin |

---

## Web Components

| Tag | Description |
|-----|-------------|
| `lol-parties-comm-button` | Communication button — main voice chat toggle |
| `lol-parties-comm-panel` | Communication panel — expanded voice panel |
| `lol-parties-comm-halo` | Communication halo — visual indicator around button |
| `lol-parties-comm-participant` | Voice participants — individual participant display |
| `lol-parties-key-bind-indicator` | Keybind indicator — shows current push-to-talk key |
| `lol-parties-mic-test-button` | Microphone test — button to test microphone |
| `lol-parties-team-voice-eat` | Team voice eat — visual audio activity indicator |
| `lol-parties-team-voice-tooltip` | Voice tooltips — contextual help tooltips |

---

## Voice States and Patterns

### Button States

| Pattern | Description |
|---------|-------------|
| `comm_button_error_disabled` | Voice button disabled (system unavailable) |
| `comm_button_error_in_custom_game` | Voice unavailable in custom games |
| `comm_button_error_not_in_party` | Voice unavailable when not in a party |

### Panel States

| Pattern | Description |
|---------|-------------|
| `comm_panel_connect_text` | Text shown during connection |
| `comm_panel_error` | Panel error state |
| `comm_panel_header_text_party_only` | Header text for party-only voice |
| `comm_panel_msg_disconnected` | Disconnected message |
| `comm_panel_msg_premade_no_channel` | No voice channel available |
| `comm_panel_party_header` | Party header display |
| `comm_panel_party_voice_no_party_body` | Body text when no party exists |
| `comm_panel_set_keybind` | Keybind configuration text |
| `comm_panel_slider_percentage` | Volume slider percentage display |

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-team-voice` | Team voice state — team voice connection status |
| `/lol-premade-voice` | Premade voice state — premade party voice status |
| `/lol-lobby` | Lobby state — current lobby/party information |
| `/lol-gameflow/v1/session` | Game flow — current game phase |
| `/lol-clash` | Clash state — Clash tournament status |
| `/lol-end-of-game` | End of game — post-game screen state |
| `/lol-login` | Login session — current login state |
| `/lol-settings` | Settings — voice settings (PTT key, volume, etc.) |
| `/lol-chat` | Chat state — chat connection state |

---

## Voice Modes

| Mode | Description |
|------|-------------|
| Push-to-Talk | Voice activates only when key is held |
| Voice Activity | Voice activates automatically via microphone |

---

## Events

| Event | Purpose |
|-------|---------|
| `click` | Button click interaction |
| `dismiss` | Dismiss notification |
| `keybind-set-click` | Keybind configuration clicked |
| `keydown` | Key pressed |
| `keyup` | Key released |

---

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Voice Manager | Core voice chat functionality |
| Keybind Handler | Push-to-talk keybinds |
| Participant Tracker | Voice participants |
| Connection Manager | Voice connection state |
| Settings Integration | Voice settings from settings plugin |

---

## Code Example

```javascript
// Create voice button
const commButton = document.createElement('lol-parties-comm-button');
document.body.appendChild(commButton);

// Create voice panel
const commPanel = document.createElement('lol-parties-comm-panel');
document.body.appendChild(commPanel);

// Get voice participants
const participants = await voicePlugin.db.get("/lol-premade-voice");

// Access voice settings
const settings = await voicePlugin.db.get("/lol-settings");
```
