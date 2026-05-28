# rcp-fe-lol-social

!!! info "Feature Plugin"
    **Social system** — friends list, chat, presence, and notifications.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-social` |
| **JS Size** | 1,627 KB |
| **CSS Size** | 157 KB |
| **Dependencies** | 11 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

The largest feature plugin. Provides the complete social system: friends list, chat windows, player presence, friend requests, clash rosters, and player notifications.

## Dependencies

### Provider Init Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects for notifications and chat |
| `ComponentFactory` | Component instantiation and lifecycle |
| `dataBinding` | Two-way data binding system |
| `Ember` | Ember.js framework core |
| `emberL10n` | Localization support |
| `logger` | Logging utilities |
| `playerNames` | Player name resolution |
| `socket` | WebSocket communication |

### Provider Add Dependencies

| Dependency | Purpose |
|------------|---------|
| `tra` | Telemetry and analytics |
| `db` | DataBinding endpoint access |
| `AccountVerification` | Account verification system |
| `emberApplicationFactory` | Ember application creation |
| `jQuery` | DOM manipulation |
| `lodash` | Utility functions |
| `ModalManager` | Modal dialog management |
| `Navigation` | Client navigation system |
| `SharedComponents` | Shared UI components |
| `SharedPlayerBehaviorApps` | Player behavior apps |
| `sounds` | Sound effect definitions |
| `Telemetry` | Telemetry tracking |
| `templateHelper` | Template utilities |
| `TooltipManager` | Tooltip management |
| `WindowManager` | Window management |

## Key Exports / Public API

| API | Type | Description |
|-----|------|-------------|
| `registerDefaults(components)` | Function | Register default observers for the components system |
| `setBoundDataBinding(binding)` | Function | Set data binding for the components system |
| `contextMenuHandler(event)` | Function | Handle context menu events |
| `handleOnResize(event)` | Function | Handle window resize |
| `queueCalculateUnread()` | Function | Queue unread message count calculation |

## Components System (Rivets-like)

The social plugin implements a custom Rivets-like data binding and component system built on top of fragments.

### Components Constructor

```javascript
function components() {
    this.registeredElements = {}
    this.fragments = fragments.create()
    this.observations = this.fragments.observations
    this.computed = this.observations.computed
    this.globals = this.observations.globals
}
```

### Static Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `components.Template` | `(html) → Template` | Create template from HTML string |
| `components.View` | `(view) → View` | Create view from view definition |
| `components.defineElement` | `(name, definition) → void` | Define custom element |
| `components.createDefinerElement` | `(name) → Element` | Create definer element |
| `components.observe` | `(...) → Observer` | **Deprecated**, use `components.watch` |
| `components.binder` | `(name, definition?) → Binder` | Register or get attribute binder |
| `components.formatter` | `(name, definition?) → Formatter` | Register or get formatter |
| `components.animation` | `(name, definition?) → Animation` | Register or get animation |
| `components.setBoundDataBinding` | `(binding) → void` | Set data binding for all components |
| `components.wrapWithSync` | `(fn) → Function` | Wrap function with automatic sync |

### Fragments System

The fragments system provides template compilation, element binding, and observation capabilities.

#### Template Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `fragments.createTemplate` | `(html) → Template` | Create template from HTML string |
| `fragments.compileTemplate` | `(template) → CompiledTemplate` | Compile template for rendering |
| `fragments.compileElement` | `(element) → CompiledElement` | Compile element for binding |

#### Binding Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `fragments.bindElement` | `(element, context) → Binding` | Bind element to data context |
| `fragments.registerElement` | `(name, definition) → void` | Register element binder |
| `fragments.registerAttribute` | `(name, definition) → void` | Register attribute binder |
| `fragments.registerText` | `(name, definition) → void` | Register text binder |
| `fragments.registerFormatter` | `(name, fn) → void` | Register formatter function |
| `fragments.registerAnimation` | `(name, definition) → void` | Register animation definition |
| `fragments.unregisterElement` | `(name) → void` | Unregister element binder |
| `fragments.unregisterAttribute` | `(name) → void` | Unregister attribute binder |
| `fragments.unregisterText` | `(name) → void` | Unregister text binder |
| `fragments.unregisterFormatter` | `(name) → void` | Unregister formatter |
| `fragments.unregisterAnimation` | `(name) → void` | Unregister animation |
| `fragments.getElementBinder` | `(name) → Binder` | Get element binder by name |
| `fragments.getAttributeBinder` | `(name) → Binder` | Get attribute binder by name |
| `fragments.getTextBinder` | `(name) → Binder` | Get text binder by name |
| `fragments.findBinder` | `(type, name, value) → Binder` | Find matching binder |

#### Expression Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `fragments.setExpressionDelimiters` | `(type, open, close, delimitersOnlyInDefault?) → void` | Set expression delimiters |
| `fragments.isBound` | `(type, value) → boolean` | Check if value is a bound expression |
| `fragments.codifyExpression` | `(type, value, nonDefault?) → string` | Codify expression to internal format |

#### Observation Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `fragments.observe` | `(target, path, callback) → Observer` | Observe a path on target |

### Observations System

The observations system provides reactive data watching and synchronization.

#### Factory Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `observations.create` | `() → Observations` | Create new observations instance |
| `observations.getExpression` | `(expression, options?) → ExpressionParser` | Get expression parser |
| `observations.get` | `(context, expression) → any` | Get value from context |
| `observations.set` | `(context, expression, value) → void` | Set value on context |
| `observations.sync` | `() → void` | Sync all pending observers |

#### Observer Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `observations.watch` | `(path, target, callback) → Watcher` | Watch path for changes |
| `observations.observe` | `(path, target, callback) → Watcher` | Alias for `watch` |
| `observations.track` | `(path, target, onAdd, onRemove) → Tracker` | Track member additions/removals |
| `observations.observeMembers` | `(path, target, onAdd, onRemove) → Tracker` | Observe collection members |
| `observations.createObserver` | `(target, callback, path?) → Observer` | Create single-value observer |
| `observations.createMemberObserver` | `(target, onAdd, onRemove, path?) → MemberObserver` | Create member observer |

### View Class

Views manage DOM rendering and lifecycle.

| Method | Signature | Description |
|--------|-----------|-------------|
| `view.createView` | `(document) → View` | Create view from template |
| `view.returnView` | `(view) → void` | Return view to object pool |
| `view.bind` | `(context) → void` | Bind view to data context |
| `view.unbind` | `() → void` | Unbind view from context |
| `view.attach` | `() → void` | Attach view to DOM |
| `view.detach` | `() → void` | Detach view from DOM |
| `view.sync` | `() → void` | Sync all bindings |
| `view.dispose` | `() → void` | Dispose and clean up |
| `view.remove` | `() → void` | Remove from DOM entirely |

| Property | Type | Description |
|----------|------|-------------|
| `view.inDOM` | `boolean` | Whether view is currently attached to DOM |

### Binding Class

Bindings connect data to DOM elements with lifecycle hooks.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `binding.cloneForView` | `(view) → Binding` | Clone binding for a specific view |
| `binding.bind` | `(context) → void` | Bind to data context |
| `binding.unbind` | `() → void` | Unbind from context |
| `binding.attach` | `() → void` | Attach DOM listeners |
| `binding.detach` | `() → void` | Detach DOM listeners |
| `binding.dispose` | `() → void` | Dispose binding |
| `binding.sync` | `() → void` | Sync observer value |
| `binding.observe` | `(path, target, callback) → Observer` | Observe a sub-path |

#### Lifecycle Hooks

| Hook | Signature | Description |
|------|-----------|-------------|
| `compiled` | `() → void` | Called when binding is compiled |
| `created` | `() → void` | Called after binding creation |
| `updated` | `(value) → void` | Called when bound value changes |
| `bound` | `() → void` | Called when binding is attached to context |
| `unbound` | `() → void` | Called when binding is detached from context |
| `attached` | `() → void` | Called when element is attached to DOM |
| `detached` | `() → void` | Called when element is detached from DOM |
| `disposed` | `() → void` | Called when binding is disposed |

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `priority` | `number` | Binding compilation priority |
| `camelCase` | `string` | CamelCase attribute name |
| `node` | `Node` | Bound DOM node |
| `element` | `Element` | Bound DOM element |
| `name` | `string` | Attribute name |
| `match` | `string` | Matched expression |
| `expression` | `string` | Raw expression string |
| `fragments` | `Fragments` | Fragments instance |
| `observations` | `Observations` | Observations instance |
| `context` | `any` | Current data context |

### Listener System

| Method | Signature | Description |
|--------|-----------|-------------|
| `listeners.listen` | `(target, eventName, listener, context?, capture?) → Cleanup` | Add event listener with auto-cleanup |
| `listeners.enabled` | `boolean` | Enable or disable all listeners globally |

## DataBinding Endpoints (170+)

### Chat & Friends (Core)

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-chat/v1/friends` | `GET` | Friends list |
| `/lol-chat/v1/friend-groups` | `GET` | Friend groups |
| `/lol-chat/v1/conversations` | `GET` | Chat conversations |
| `/lol-chat/v1/conversations/active` | `GET/SET` | Active conversations |
| `/lol-chat/v1/session` | `GET` | Chat session info |
| `/lol-chat/v1/settings` | `GET/SET` | Chat settings |
| `/lol-chat/v1/config` | `GET` | Chat configuration |
| `/lol-chat/v1/errors` | `GET` | Chat errors |
| `/lol-chat/v1/player-mutes` | `GET` | Player mute list |
| `/lol-chat/v2/friend-requests` | `GET` | Friend requests |

### Player & Identity

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-chat/v1/me` | `GET` | Current player info |
| `/lol-chat/v1/player` | `GET` | Player profile data |
| `/lol-regalia/v1/current-summoner/regalia` | `GET` | Player regalia (banner/icons) |
| `/lol-regalia/v2/current-summoner/banners` | `GET` | Player banners |
| `/lol-challenges/v1/summary-player-data/player` | `GET` | Player challenge summary |
| `/lol-challenges/v2/titles/all` | `GET` | All available titles |

### Clash

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-clash/v1/player/chat-rosters` | `GET` | Clash chat rosters |
| `/lol-clash/v1/enabled` | `GET` | Clash enabled status |
| `/lol-clash/v1/tournaments` | `GET` | Tournament list |
| `/lol-clash/v1/player` | `GET` | Player clash data |

### Game State

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-champ-select/v1/session` | `GET` | Champion select session |
| `/lol-gameflow/v1/session` | `GET` | Game flow session |
| `/lol-gameflow/v1/gameflow-phase` | `GET` | Current game phase |
| `/lol-matchmaking/v1/search` | `GET` | Matchmaking search status |

### Notifications & Social

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-player-notifications` | `GET` | Player notifications |
| `/lol-player-notifications/v1/notifications` | `GET` | Notification list |
| `/lol-lfg/v1/lfg-status` | `GET` | Looking for group status |
| `/lol-lfg/v1/lfg-posts` | `GET` | LFG posts |
| `/lol-league-session/v1/league-session-token` | `GET` | League session token |

### Configuration

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-client-config/v3/client-config/lol` | `GET` | Client config |
| `/lol-client-config/v3/client-config/operational` | `GET` | Operational config |
| `/lol-chat/v1/is-discord-integration-enabled` | `GET` | Discord integration status |
| `/lol-summoner/v1/current-summoner/summoner-icons` | `GET` | Summoner icons |

## Web Components (50+)

### Social Components

| Tag | Description |
|-----|-------------|
| `lol-social-panel` | Main social panel container |
| `lol-social-sidebar` | Social sidebar navigation |
| `lol-social-roster` | Friends roster container |
| `lol-social-roster-group` | Roster group section |
| `lol-social-roster-group-name` | Group name label |
| `lol-social-roster-member` | Individual roster member |
| `lol-social-chat-window` | Chat window container |
| `lol-social-chat-room` | Chat room view |
| `lol-social-chat-messages` | Message list view |
| `lol-social-chat-message` | Individual chat message |
| `lol-social-chat-input` | Chat text input |
| `lol-social-chat-toggle-button` | Chat panel toggle |
| `lol-social-avatar` | Player avatar display |
| `lol-social-status` | Online status indicator |
| `lol-social-menu` | Social context menu |
| `lol-social-menu-item` | Menu item entry |
| `lol-social-game-panel` | Game panel container |
| `lol-social-game-invite` | Individual game invite |
| `lol-social-game-invites` | Game invites list |
| `lol-social-friend-request` | Friend request entry |
| `lol-social-friend-requests` | Friend requests list |
| `lol-social-clash-roster-panel` | Clash roster panel |
| `lol-social-actions-bar` | Social actions toolbar |
| `lol-social-identity` | Player identity display |
| `lol-social-player-notification-element` | Player notification |

### Notification Components

| Tag | Description |
|-----|-------------|
| `lol-player-notifications-button` | Notification bell button |
| `lol-player-notifications-tray` | Notification tray popup |
| `lol-player-notifications-item` | Notification list item |
| `lol-player-notifications-toast` | Base toast notification |
| `lol-player-notifications-default-toast` | Default notification toast |
| `lol-player-notifications-esports-toast` | Esports notification toast |
| `lol-player-notifications-merch-toast` | Merch notification toast |
| `lol-player-notifications-rewards-program-toast` | Rewards program toast |

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Friends Manager | Friends list management and presence tracking |
| Chat Manager | Chat window/room lifecycle management |
| Clash Manager | Clash roster display and coordination |
| Notification Manager | Player notification system and toast display |
| Context Menu Handler | Right-click menu rendering and actions |
| Drag/Drop Handler | Drag and drop support for roster members |
| Resize Handler | Window resize event handling |
| Regalia Manager | Banner and icon display management |

## Events

| Event | Purpose |
|-------|---------|
| `blur` | Input field blur |
| `change` | Value change |
| `click` | Click interaction |
| `contextmenu` | Right-click context menu |
| `copy` | Copy action |
| `dragstart` | Drag operation start |
| `dragend` | Drag operation end |
| `dragenter` | Drag enter target |
| `dragleave` | Drag leave target |
| `dragover` | Drag over target |
| `drop` | Drop on target |
| `focus` | Element focused |
| `focusin` | Focus entering element |
| `focusout` | Focus leaving element |
| `keydown` | Key press |

## Code Examples

### Accessing Friends List

```javascript
// Get friends list via DataBinding
const friends = await socialPlugin.db.get("/lol-chat/v1/friends");

// Get friend groups
const groups = await socialPlugin.db.get("/lol-chat/v1/friend-groups");
```

### Chat Operations

```javascript
// Get active conversations
const active = await socialPlugin.db.get("/lol-chat/v1/conversations/active");

// Send a chat message
await socialPlugin.db.set("/lol-chat/v1/conversations/" + friendId, {
    message: "Hello!"
});
```

### Notifications

```javascript
// Show notification tray
const tray = document.createElement('lol-player-notifications-tray');
document.body.appendChild(tray);

// Get player notifications
const notifications = await socialPlugin.db.get("/lol-player-notifications/v1/notifications");
```

### Components System

```javascript
// Define a custom element
components.defineElement('my-social-widget', {
    created() {
        this.el.innerHTML = '<span></span>';
    },
    bound() {
        this.span = this.el.querySelector('span');
    },
    updated(value) {
        this.span.textContent = value;
    }
});

// Create a view
const template = components.Template('<div>{{name}}</div>');
const view = components.View({
    template: template,
    bindings: {
        'text': 'name'
    }
});

// Use observations for reactive data
const obs = observations.create();
obs.watch('user.name', target, (newVal) => {
    console.log('Name changed:', newVal);
});
```

### Binding Lifecycle

```javascript
// Custom binder with lifecycle hooks
components.binder('social-status', {
    compiled() {
        // Called when binding is compiled
        this.element.classList.add('status-bound');
    },
    created() {
        // Called after binding creation
    },
    updated(value) {
        // Called when bound value changes
        this.element.dataset.status = value;
    },
    bound() {
        // Called when binding attaches to context
    },
    unbound() {
        // Called when binding detaches from context
    },
    attached() {
        // Called when element enters DOM
    },
    detached() {
        // Called when element leaves DOM
    }
});
```

### Listener Management

```javascript
// Add event listener with automatic cleanup
const cleanup = listeners.listen(element, 'click', (event) => {
    console.log('Clicked!', event.target);
});

// Later: clean up the listener
cleanup();

// Disable all listeners globally
listeners.enabled = false;
```
