# rcp-fe-lol-settings

!!! info "Feature Plugin"
    The **client settings UI** — handles all game settings, input bindings, and legal agreements.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-settings` |
| **JS Size** | 548 KB |
| **CSS Size** | 54 KB |
| **Dependencies** | 7 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

Provides the settings interface for the League client, including video, audio, interface, gameplay, and hotkey settings. Also manages legal statements (EULA, privacy policy) and account verification. Exposes a `SettingsApiImpl` class for programmatic control of the settings modal.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-ember-libs` | Ember.js framework |
| `rcp-fe-lol-l10n` | Localization |
| `rcp-fe-lol-navigation` | Client navigation |
| `rcp-fe-lol-shared-components` | Shared UI components |
| `rcp-fe-lol-uikit` | UI component library |

## Provider Pattern

The plugin uses the standard `rcp-fe` provider pattern for initialization and dependency injection.

### `init(registrar, deps)`

Called during plugin registration. Registers the plugin with the service registrar and stores core dependencies.

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar for service registration |
| `deps` | `Object` | Injected dependencies |
| `deps.audioPlugin` | `Object` | Audio plugin for sound effects |
| `deps.ComponentFactory` | `Function` | Factory for creating Ember components |
| `deps.dataBinding` | `Object` | DataBinding instance for endpoint access |
| `deps.Ember` | `Object` | Ember.js framework reference |
| `deps.emberL10n` | `Object` | Ember localization service |
| `deps.logger` | `Object` | Logging service |
| `deps.playerNames` | `Object` | Player name resolution service |
| `deps.socket` | `Object` | WebSocket connection for real-time updates |

### `add(deps)`

Called after `init` to inject additional dependencies that are available later in the plugin lifecycle.

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps` | `Object` | Additional injected dependencies |
| `deps.tra` | `Object` | Translation service for localized strings |
| `deps.db` | `Object` | DataBinding instance |
| `deps.AccountVerification` | `Object` | Account verification service |
| `deps.emberApplicationFactory` | `Function` | Factory for Ember application instances |
| `deps.jQuery` | `Function` | jQuery reference |
| `deps.lodash` | `Object` | Lodash utility library |
| `deps.ModalManager` | `Object` | Modal dialog manager from uikit |
| `deps.Navigation` | `Object` | Client navigation service |
| `deps.SharedComponents` | `Object` | Shared UI component registry |
| `deps.SharedPlayerBehaviorApps` | `Object` | Shared player behavior applications |
| `deps.sounds` | `Object` | Sound effects manager |
| `deps.Telemetry` | `Object` | Telemetry/event tracking service |
| `deps.templateHelper` | `Object` | Template helper utilities |
| `deps.TooltipManager` | `Object` | Tooltip lifecycle manager |
| `deps.WindowManager` | `Object` | Window management service |

---

## SettingsApiImpl Class

The primary public API class for programmatic control of the settings UI.

```javascript
class SettingsApiImpl {
    /**
     * @param {Object} logger - Logging service instance
     * @param {Object} modalManager - Modal dialog manager instance
     */
    constructor(logger, modalManager) {
        this.logger = logger;
        this.modalManager = modalManager;
    }

    /**
     * Opens the settings modal and navigates to a specific category.
     *
     * @param {string} categoryName - Category name from SettingsCategoryName enum
     * @returns {void}
     */
    show(categoryName) { /* ... */ }

    /**
     * Closes the settings modal.
     *
     * @returns {void}
     */
    close() { /* ... */ }

    /**
     * Returns the current LOL sound settings schema version.
     *
     * @returns {number} The schema version (currently 5)
     */
    getLolSoundSettingsSchemaVersion() { /* ... */ }
}
```

### `constructor(logger, modalManager)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `logger` | `Object` | Logging service instance |
| `modalManager` | `Object` | Modal dialog manager from uikit |

### `show(categoryName)`

Opens the settings modal and navigates directly to the specified category.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `categoryName` | `string` | — | Category name from `SettingsCategoryName` enum (e.g., `"lol-sound"`) |

**Returns:** `void`

```javascript
// Open settings to the Sound tab
settingsApi.show("lol-sound");

// Open settings to the General tab
settingsApi.show("lol-general");
```

### `close()`

Closes the currently open settings modal.

**Returns:** `void`

```javascript
settingsApi.close();
```

### `getLolSoundSettingsSchemaVersion()`

Returns the current schema version for the LOL sound settings. Used to validate settings compatibility.

**Returns:** `number` — Currently `5` (the `LOL_SOUND_SCHEMA_VERSION` constant)

```javascript
const version = settingsApi.getLolSoundSettingsSchemaVersion();
console.log(version); // 5
```

---

## SettingsCategory Enum

Enumeration of all settings category identifiers.

```javascript
const SettingsCategory = Object.freeze({
    GENERAL:          'GENERAL',
    NOTIFICATIONS:    'NOTIFICATIONS',
    CHAT:             'CHAT',
    SOUND:            'SOUND',
    VOICE:            'VOICE',
    BLOCK_LIST:       'BLOCK_LIST',
    GAME_HOTKEYS:     'GAME_HOTKEYS',
    GAME_SOUND:       'GAME_SOUND',
    GAME_INTERFACE:   'GAME_INTERFACE',
    GAME_GAMEPLAY:    'GAME_GAMEPLAY',
    REPLAYS:          'REPLAYS',
    PRIVACY_NOTICE:   'PRIVACY_NOTICE',
    TERMS_OF_USE:     'TERMS_OF_USE',
    LEGAL_STATEMENTS: 'LEGAL_STATEMENTS',
    THIRDPARTY_LICENSES: 'THIRDPARTY_LICENSES',
    VERSION:          'VERSION'
});
```

| Enum Value | Description |
|------------|-------------|
| `GENERAL` | General client settings |
| `NOTIFICATIONS` | Notification preferences |
| `CHAT` | Chat settings |
| `SOUND` | Sound settings (legacy category) |
| `VOICE` | Premade voice chat settings |
| `BLOCK_LIST` | Blocked player management |
| `GAME_HOTKEYS` | In-game key bindings |
| `GAME_SOUND` | In-game sound settings |
| `GAME_INTERFACE` | In-game HUD/interface settings |
| `GAME_GAMEPLAY` | In-game gameplay settings |
| `REPLAYS` | Replay settings |
| `PRIVACY_NOTICE` | Privacy notice/policy |
| `TERMS_OF_USE` | Terms of use agreement |
| `LEGAL_STATEMENTS` | Legal statements |
| `THIRDPARTY_LICENSES` | Third-party license notices |
| `VERSION` | Version information |

---

## SettingsCategoryName Enum

Maps category identifiers to their URL route names. Used with `show()` to navigate to specific settings pages.

```javascript
const SettingsCategoryName = Object.freeze({
    GENERAL:          'lol-general',
    NOTIFICATIONS:    'lol-notifications',
    CHAT:             'lol-chat',
    SOUND:            'lol-sound',
    VOICE:            'lol-premade-voice',
    BLOCK_LIST:       'lol-block-list',
    GAME_HOTKEYS:     'lol-in-game-hotkeys',
    GAME_SOUND:       'lol-in-game-sound',
    GAME_INTERFACE:   'lol-in-game-interface',
    GAME_GAMEPLAY:    'lol-in-game-gameplay',
    REPLAYS:          'lol-in-game-replays',
    PRIVACY_NOTICE:   'lol-privacy-notice',
    TERMS_OF_USE:     'lol-tou',
    LEGAL_STATEMENTS: 'lol-legal-statements',
    THIRDPARTY_LICENSES: 'lol-third-party-license',
    VERSION:          'lol-version'
});
```

| Enum Key | Route Name | Description |
|----------|------------|-------------|
| `GENERAL` | `lol-general` | General client settings |
| `NOTIFICATIONS` | `lol-notifications` | Notification preferences |
| `CHAT` | `lol-chat` | Chat settings |
| `SOUND` | `lol-sound` | Sound settings |
| `VOICE` | `lol-premade-voice` | Premade voice chat |
| `BLOCK_LIST` | `lol-block-list` | Blocked player management |
| `GAME_HOTKEYS` | `lol-in-game-hotkeys` | In-game key bindings |
| `GAME_SOUND` | `lol-in-game-sound` | In-game sound settings |
| `GAME_INTERFACE` | `lol-in-game-interface` | In-game HUD settings |
| `GAME_GAMEPLAY` | `lol-in-game-gameplay` | In-game gameplay settings |
| `REPLAYS` | `lol-in-game-replays` | Replay settings |
| `PRIVACY_NOTICE` | `lol-privacy-notice` | Privacy notice |
| `TERMS_OF_USE` | `lol-tou` | Terms of use |
| `LEGAL_STATEMENTS` | `lol-legal-statements` | Legal statements |
| `THIRDPARTY_LICENSES` | `lol-third-party-license` | Third-party licenses |
| `VERSION` | `lol-version` | Version information |

```javascript
// Use with SettingsApiImpl.show()
import { SettingsCategoryName } from 'rcp-fe-lol-settings';

settingsApi.show(SettingsCategoryName.SOUND);    // 'lol-sound'
settingsApi.show(SettingsCategoryName.GAME_HOTKEYS); // 'lol-in-game-hotkeys'
```

---

## ConstantsKey Enum

Keys for accessing client-side constant/config values.

```javascript
const ConstantsKey = Object.freeze({
    regionLocale:    'regionLocale',
    commandLineArgs: 'commandLineArgs',
    buildInfo:       'buildInfo',
    systemInfo:      'systemInfo',
    regionData:      'regionData'
});
```

| Key | Description |
|-----|-------------|
| `regionLocale` | Current region locale string (e.g., `"en_US"`) |
| `commandLineArgs` | Command-line arguments used to launch the client |
| `buildInfo` | Client build version information |
| `systemInfo` | System hardware/software information |
| `regionData` | Region-specific configuration data |

---

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `LOL_SOUND_SCHEMA_VERSION` | `5` | Current schema version for sound settings validation |

---

## Sound Effects

Pre-loaded sound effects available through the `sounds` dependency.

| Sound | Trigger | Description |
|-------|---------|-------------|
| `sounds.unblockSuccess` | Block list unblock | Played when a player is successfully unblocked |
| `sounds.repairClick` | Full repair button | Played when the client full repair button is clicked |

```javascript
// Play block list unblock sound
deps.sounds.unblockSuccess.play();

// Play full repair click sound
deps.sounds.repairClick.play();
```

---

## Ember Routes

The plugin defines the following Ember routes for the settings UI navigation hierarchy.

| Route | Category Name | Description |
|-------|---------------|-------------|
| `Application` | — | Root application route |
| `General` | `lol-general` | General client settings |
| `Notifications` | `lol-notifications` | Notification preferences |
| `Chat` | `lol-chat` | Chat settings |
| `Sound` | `lol-sound` | Sound settings |
| `Voice` | `lol-premade-voice` | Premade voice chat |
| `BlockList` | `lol-block-list` | Blocked player management |
| `GameHotkeys` | `lol-in-game-hotkeys` | In-game key bindings |
| `GameSound` | `lol-in-game-sound` | In-game sound settings |
| `GameInterface` | `lol-in-game-interface` | In-game HUD settings |
| `GameGameplay` | `lol-in-game-gameplay` | In-game gameplay settings |
| `Replays` | `lol-in-game-replays` | Replay settings |
| `PrivacyNotice` | `lol-privacy-notice` | Privacy notice/policy |
| `TermsOfUse` | `lol-tou` | Terms of use |
| `LegalStatements` | `lol-legal-statements` | Legal statements |
| `ThirdpartyLicenses` | `lol-third-party-license` | Third-party license notices |
| `Version` | `lol-version` | Version information |

### Route Navigation Flow

```
Application
├── General          (lol-general)
├── Notifications    (lol-notifications)
├── Chat             (lol-chat)
├── Sound            (lol-sound)
├── Voice            (lol-premade-voice)
├── BlockList        (lol-block-list)
├── GameHotkeys      (lol-in-game-hotkeys)
├── GameSound        (lol-in-game-sound)
├── GameInterface    (lol-in-game-interface)
├── GameGameplay     (lol-in-game-gameplay)
├── Replays          (lol-in-game-replays)
├── PrivacyNotice    (lol-privacy-notice)
├── TermsOfUse       (lol-tou)
├── LegalStatements  (lol-legal-statements)
├── ThirdpartyLicenses (lol-third-party-license)
└── Version          (lol-version)
```

---

## Ember Components

### `ModalHeader`

Header component for the settings modal dialog. Displays the modal title and optional close button.

```handlebars
{{#modal-header}}
    {{t "settings.header"}}
{{/modal-header}}
```

### `ModalFooter`

Footer component for the settings modal dialog. Contains action buttons (save, cancel, etc.).

```handlebars
{{#modal-footer}}
    <button {{action "save"}}>Save</button>
    <button {{action "cancel"}}>Cancel</button>
{{/modal-footer}}
```

### `NavigationBarGroup`

Groups navigation items within the settings sidebar. Acts as a container for related settings categories.

```handlebars
{{#navigation-bar-group label="Game Settings"}}
    {{navigation-bar-group-item route="gameHotkeys"}}
    {{navigation-bar-group-item route="gameSound"}}
    {{navigation-bar-group-item route="gameInterface"}}
    {{navigation-bar-group-item route="gameGameplay"}}
{{/navigation-bar-group}}
```

### `NavigationBarGroupItem`

Individual navigation item within a `NavigationBarGroup`. Links to a specific settings route.

```handlebars
{{#navigation-bar-group-item route="gameHotkeys"}}
    {{t "settings.game.hotkeys"}}
{{/navigation-bar-group-item}}
```

| Property | Type | Description |
|----------|------|-------------|
| `route` | `string` | Target route name from `SettingsCategoryName` |

### `BlockedPlayer`

Renders a single blocked player entry in the block list settings page. Displays player name and unblock action.

```handlebars
{{#blocked-player player=playerData}}
    <span>{{playerData.name}}</span>
{{/blocked-player}}
```

---

## Keybinding Functions

Utility functions for converting between keybinding formats (keyboard events, saved format, display strings).

### `formatAdditionalKeyBindings(bindings)` → `string`

Formats additional key bindings into a human-readable string.

| Parameter | Type | Description |
|-----------|------|-------------|
| `bindings` | `Array` | Array of key binding objects |

**Returns:** `string` — Formatted display string of additional bindings

```javascript
const display = formatAdditionalKeyBindings([
    { code: 'ShiftLeft', modifiers: ['Shift'] },
    { code: 'KeyA', modifiers: [] }
]);
// Returns formatted string like "Shift + A"
```

---

### `fromKeyToSaved(keyEvent)` → `string`

Converts a `KeyboardEvent.code` string to the saved format used in settings storage.

| Parameter | Type | Description |
|-----------|------|-------------|
| `keyEvent` | `string` | `KeyboardEvent.code` value (e.g., `"KeyA"`, `"ShiftLeft"`) |

**Returns:** `string` — Saved format string

```javascript
const saved = fromKeyToSaved('KeyA');       // "a"
const saved = fromKeyToSaved('ShiftLeft');  // "shift"
const saved = fromKeyToSaved('Space');      // "space"
```

---

### `fromSavedToArray(saved)` → `string[]`

Converts a saved keybinding string to an array of individual key components.

| Parameter | Type | Description |
|-----------|------|-------------|
| `saved` | `string` | Saved format keybinding string |

**Returns:** `string[]` — Array of individual key strings

```javascript
const keys = fromSavedToArray('shift+a');   // ['shift', 'a']
const keys = fromSavedToArray('ctrl+b');    // ['ctrl', 'b']
const keys = fromSavedToArray('space');     // ['space']
```

---

### `getModifiersPrefix(modifiers)` → `string`

Returns a display string for modifier keys (Ctrl, Shift, Alt).

| Parameter | Type | Description |
|-----------|------|-------------|
| `modifiers` | `string[]` | Array of modifier key strings |

**Returns:** `string` — Formatted modifier prefix string

```javascript
const prefix = getModifiersPrefix(['Shift']);       // "Shift +"
const prefix = getModifiersPrefix(['Ctrl', 'Alt']); // "Ctrl + Alt +"
```

---

### `getPrimaryMainKeyDisplay(bindings)` → `string`

Returns the display string for the primary action key (non-modifier) from a key binding.

| Parameter | Type | Description |
|-----------|------|-------------|
| `bindings` | `Object` | Key binding object with main key info |

**Returns:** `string` — Display string for the main key

```javascript
const display = getPrimaryMainKeyDisplay({ mainKey: 'a' }); // "A"
```

---

### `getPrimaryModifierDisplay(bindings)` → `string`

Returns the display string for the primary modifier keys from a key binding.

| Parameter | Type | Description |
|-----------|------|-------------|
| `bindings` | `Object` | Key binding object with modifier info |

**Returns:** `string` — Display string for the modifiers

```javascript
const display = getPrimaryModifierDisplay({ modifiers: ['Shift'] }); // "Shift"
```

---

### `isWindows()` → `boolean`

Returns whether the current platform is Windows.

**Returns:** `boolean` — `true` if running on Windows, `false` otherwise

```javascript
if (isWindows()) {
    // Use Windows-specific key mappings
}
```

---

### `normalizeKeybindingString(str)` → `string`

Normalizes a keybinding string to a canonical format (lowercase, trimmed, consistent separators).

| Parameter | Type | Description |
|-----------|------|-------------|
| `str` | `string` | Raw keybinding string |

**Returns:** `string` — Normalized keybinding string

```javascript
const normalized = normalizeKeybindingString('Shift + A'); // "shift+a"
const normalized = normalizeKeybindingString('CTRL  +  B'); // "ctrl+b"
```

---

## Key Maps

### `keycodeToDisplayMap`

Maps `KeyboardEvent.code` values to human-readable display strings. Windows-specific.

```javascript
const keycodeToDisplayMap = {
    'KeyA': 'A',
    'KeyB': 'B',
    'KeyC': 'C',
    'KeyD': 'D',
    'KeyE': 'E',
    'KeyF': 'F',
    'KeyG': 'G',
    'KeyH': 'H',
    'KeyI': 'I',
    'KeyJ': 'J',
    'KeyK': 'K',
    'KeyL': 'L',
    'KeyM': 'M',
    'KeyN': 'N',
    'KeyO': 'O',
    'KeyP': 'P',
    'KeyQ': 'Q',
    'KeyR': 'R',
    'KeyS': 'S',
    'KeyT': 'T',
    'KeyU': 'U',
    'KeyV': 'V',
    'KeyW': 'W',
    'KeyX': 'X',
    'KeyY': 'Y',
    'KeyZ': 'Z',
    'Digit0': '0',
    'Digit1': '1',
    'Digit2': '2',
    'Digit3': '3',
    'Digit4': '4',
    'Digit5': '5',
    'Digit6': '6',
    'Digit7': '7',
    'Digit8': '8',
    'Digit9': '9',
    'Space': 'Space',
    'Enter': 'Enter',
    'Escape': 'Escape',
    'Tab': 'Tab',
    'Backspace': 'Backspace',
    'Delete': 'Delete',
    'Insert': 'Insert',
    'Home': 'Home',
    'End': 'End',
    'PageUp': 'Page Up',
    'PageDown': 'Page Down',
    'ArrowUp': 'Up',
    'ArrowDown': 'Down',
    'ArrowLeft': 'Left',
    'ArrowRight': 'Right',
    'ShiftLeft': 'Shift',
    'ShiftRight': 'Shift',
    'ControlLeft': 'Ctrl',
    'ControlRight': 'Ctrl',
    'AltLeft': 'Alt',
    'AltRight': 'Alt',
    'MetaLeft': 'Win',
    'MetaRight': 'Win',
    'F1': 'F1',
    'F2': 'F2',
    'F3': 'F3',
    'F4': 'F4',
    'F5': 'F5',
    'F6': 'F6',
    'F7': 'F7',
    'F8': 'F8',
    'F9': 'F9',
    'F10': 'F10',
    'F11': 'F11',
    'F12': 'F12'
};
```

---

### `keycodeToSavedMap`

Maps `KeyboardEvent.code` values to the saved format used in settings persistence.

```javascript
const keycodeToSavedMap = {
    'KeyA': 'a',
    'KeyB': 'b',
    'KeyC': 'c',
    'KeyD': 'd',
    'KeyE': 'e',
    'KeyF': 'f',
    'KeyG': 'g',
    'KeyH': 'h',
    'KeyI': 'i',
    'KeyJ': 'j',
    'KeyK': 'k',
    'KeyL': 'l',
    'KeyM': 'm',
    'KeyN': 'n',
    'KeyO': 'o',
    'KeyP': 'p',
    'KeyQ': 'q',
    'KeyR': 'r',
    'KeyS': 's',
    'KeyT': 't',
    'KeyU': 'u',
    'KeyV': 'v',
    'KeyW': 'w',
    'KeyX': 'x',
    'KeyY': 'y',
    'KeyZ': 'z',
    'Digit0': '0',
    'Digit1': '1',
    'Digit2': '2',
    'Digit3': '3',
    'Digit4': '4',
    'Digit5': '5',
    'Digit6': '6',
    'Digit7': '7',
    'Digit8': '8',
    'Digit9': '9',
    'Space': 'space',
    'Enter': 'enter',
    'Escape': 'escape',
    'Tab': 'tab',
    'Backspace': 'backspace',
    'Delete': 'delete',
    'Insert': 'insert',
    'Home': 'home',
    'End': 'end',
    'PageUp': 'pageup',
    'PageDown': 'pagedown',
    'ArrowUp': 'up',
    'ArrowDown': 'down',
    'ArrowLeft': 'left',
    'ArrowRight': 'right',
    'ShiftLeft': 'shift',
    'ShiftRight': 'shift',
    'ControlLeft': 'ctrl',
    'ControlRight': 'ctrl',
    'AltLeft': 'alt',
    'AltRight': 'alt',
    'MetaLeft': 'meta',
    'MetaRight': 'meta',
    'F1': 'f1',
    'F2': 'f2',
    'F3': 'f3',
    'F4': 'f4',
    'F5': 'f5',
    'F6': 'f6',
    'F7': 'f7',
    'F8': 'f8',
    'F9': 'f9',
    'F10': 'f10',
    'F11': 'f11',
    'F12': 'f12'
};
```

---

### `savedToDisplayMap`

Maps saved format strings back to display strings for rendering.

```javascript
const savedToDisplayMap = {
    'a': 'A',
    'b': 'B',
    'c': 'C',
    'd': 'D',
    'e': 'E',
    'f': 'F',
    'g': 'G',
    'h': 'H',
    'i': 'I',
    'j': 'J',
    'k': 'K',
    'l': 'L',
    'm': 'M',
    'n': 'N',
    'o': 'O',
    'p': 'P',
    'q': 'Q',
    'r': 'R',
    's': 'S',
    't': 'T',
    'u': 'U',
    'v': 'V',
    'w': 'W',
    'x': 'X',
    'y': 'Y',
    'z': 'Z',
    '0': '0',
    '1': '1',
    '2': '2',
    '3': '3',
    '4': '4',
    '5': '5',
    '6': '6',
    '7': '7',
    '8': '8',
    '9': '9',
    'space': 'Space',
    'enter': 'Enter',
    'escape': 'Escape',
    'tab': 'Tab',
    'backspace': 'Backspace',
    'delete': 'Delete',
    'insert': 'Insert',
    'home': 'Home',
    'end': 'End',
    'pageup': 'Page Up',
    'pagedown': 'Page Down',
    'up': 'Up',
    'down': 'Down',
    'left': 'Left',
    'right': 'Right',
    'shift': 'Shift',
    'ctrl': 'Ctrl',
    'alt': 'Alt',
    'meta': 'Win',
    'f1': 'F1',
    'f2': 'F2',
    'f3': 'F3',
    'f4': 'F4',
    'f5': 'F5',
    'f6': 'F6',
    'f7': 'F7',
    'f8': 'F8',
    'f9': 'F9',
    'f10': 'F10',
    'f11': 'F11',
    'f12': 'F12'
};
```

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-game-settings/v1/game-settings` | Game settings CRUD |
| `/lol-game-settings/v1/game-settings-schema` | Settings schema |
| `/lol-game-settings/v1/input-settings-schema` | Input settings schema |
| `/lol-game-settings/v1/ready` | Settings ready state |
| `/lol-client-config/v3/client-config/lol` | Client config |
| `/lol-platform-config/v1/namespaces` | Platform config |
| `/lol-login/v1/session` | Login session |
| `/lol-gameflow/v1/session` | Game flow session |
| `/lol-chat/v1/me` | Chat user info |
| `/lol-chat/v1/blocked-players` | Blocked players |
| `/lol-account-verification/v1/is-verified` | Account verification |
| `/lol-license-agreement/v1/agreement` | License agreements |
| `/lol-license-agreement/v1/privacy-policy` | Privacy policy |
| `/lol-patch/v1/game-version` | Game version |
| `/lol-honeyfruit` | Honeyfruit integration |
| `/lol-premade-voice` | Voice chat settings |
| `/lol-settings/licenses/licenses` | Licenses |

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Settings Manager | Game settings CRUD operations |
| Schema Parser | Validates settings against schema |
| Input Settings | Keyboard/mouse/controller bindings |
| Sound Manager | Audio feedback for UI interactions |
| License Manager | EULA/privacy policy acceptance |
| Anonymous Mode | Privacy features (hide name, match history) |

## Settings Categories

| Category | Description |
|----------|-------------|
| Video | Resolution, quality, effects |
| Audio | Volume, music, SFX, voice |
| Interface | HUD scale, chat, minimap |
| Gameplay | Camera, movement, abilities |
| Hotkeys | Key bindings for all actions |

## Events

| Event | Purpose |
|-------|---------|
| `change` | Setting value changed |
| `click` | UI interaction |
| `message` | Message received |
| `mousedown` | Mouse interaction |
| `selected` | Option selected |

## Code Example

```javascript
import {
    SettingsApiImpl,
    SettingsCategoryName,
    LOL_SOUND_SCHEMA_VERSION
} from 'rcp-fe-lol-settings';

// Access settings API from provider
const settingsApi = new SettingsApiImpl(logger, modalManager);

// Open settings to a specific category
settingsApi.show(SettingsCategoryName.GAME_HOTKEYS);

// Check schema version
const version = settingsApi.getLolSoundSettingsSchemaVersion();
console.log(version); // 5

// Get current settings
const settings = await db.get("/lol-game-settings/v1/game-settings");

// Update a setting
await db.set("/lol-game-settings/v1/game-settings", {
    ...settings,
    Volume: 0.8
});

// Check account verification
const isVerified = await db.get("/lol-account-verification/v1/is-verified");

// Close settings when done
settingsApi.close();
```
