# rcp-fe-ember-libs

!!! info "Foundation Plugin"
    Provides the **Ember.js framework** used by most other plugins for UI composition.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-ember-libs` |
| **JS Size** | 1,684 KB |
| **CSS Size** | 77 KB |
| **Dependencies** | `rcp-fe-common-libs`, `rcp-fe-lol-l10n` |
| **Role** | Foundation |
| **WAD Size** | 48 MB |

## Purpose

Provides the patched Ember.js framework, Ember Data, Glimmer template compiler, and Ember-specific utilities. This is the largest single JS bundle and provides the UI framework foundation for navigation, settings, profiles, and other complex UIs. All Ember instances are patched with `EXTEND_PROTOTYPES: false` to prevent prototype pollution across the client.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-common-libs` | Core utilities, base classes |
| `rcp-fe-lol-l10n` | Localization for Ember templates |

---

## Provider Pattern

The plugin exposes a standard provider interface consistent with all RCP plugins:

### `init(registrar, deps)`

```typescript
function init(registrar: object, deps: object[]): Promise<void>
```

Initializes the provider with a service registrar and dependency list. Must be called before any other provider methods.

### `add(deps)`

```typescript
function add(deps: object[]): Promise<void>
```

Adds additional dependencies to the already-initialized provider.

### `getProvider()`

```typescript
function getProvider(): object
```

Returns the provider instance containing all exported services and utilities.

---

## Main Exports

### `getEmber()`

```typescript
function getEmber(): Promise<Ember>
```

Returns the patched Ember framework instance. The returned Ember object has `EXTEND_PROTOTYPES` set to `false`, which prevents Ember from extending native JavaScript prototypes (Array, String, Object). This is critical for avoiding conflicts with other libraries and the custom client runtime.

**Key differences from standard Ember:**

- `EXTEND_PROTOTYPES: false` — No prototype extensions
- jQuery integration disabled in favor of custom DOM handling
- `Ember.LinkComponent` reopened with custom attribute bindings and navigation interception

**Usage:**

```javascript
const Ember = await getEmber();
const Component = Ember.Component.extend({
    classNameBindings: ['isActive:active'],
    isActive: false
});
```

---

### `getEmberL10n(version?)`

```typescript
function getEmberL10n(version?: number): Promise<EmberL10n>
```

Returns the Ember-based localization system. The optional `version` parameter selects the localization API version (defaults to the current version).

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `locale` | `string` | Current locale string (e.g. `en_US`) |
| `translations` | `object` | Loaded translation bundles |

**Methods:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `t(key, params?)` | `(key: string, params?: object) => string` | Translate a key with optional interpolation |
| `exists(key)` | `(key: string) => boolean` | Check if a translation key exists |
| `loadTranslations(locale, data)` | `(locale: string, data: object) => void` | Load translation data for a locale |
| `setLocale(locale)` | `(locale: string) => void` | Change the active locale |

**Usage:**

```javascript
const l10n = await getEmberL10n();
const greeting = l10n.t('summoner.welcome', { name: 'Player1' });
```

---

### `getEmberApplicationFactory()`

```typescript
function getEmberApplicationFactory(): Promise<EmberApplicationFactory>
```

Returns a factory for creating Ember application instances. Each plugin that uses Ember creates its own application instance through this factory.

**Factory Methods:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `create(options)` | `(options: ApplicationOptions) => Ember.Application` | Create a new Ember application |

**ApplicationOptions:**

```typescript
interface ApplicationOptions {
    rootElement: string;       // CSS selector for the root DOM element
    LOG_TRANSITIONS?: boolean; // Enable route transition logging
    LOG_ACTIVE_GENERATION?: boolean; // Log component generation
    LOG_MODULE_LOADING?: boolean;    // Log module loading
    customEvents?: object;     // Custom event bindings
    namespace?: string;        // Application namespace
}
```

**Usage:**

```javascript
const factory = await getEmberApplicationFactory();
const app = factory.create({
    rootElement: '#my-plugin-root',
    LOG_TRANSITIONS: false
});
```

---

### `getEmberHelpers()`

```typescript
function getEmberHelpers(): Promise<EmberHelpers>
```

Returns a collection of Ember template helpers for use in Handlebars/Glimmer templates.

**Available Helpers:**

| Helper | Signature | Description |
|--------|-----------|-------------|
| `format-date` | `(date, format?)` | Format a date value |
| `format-number` | `(number, options?)` | Format a number with locale rules |
| `format-currency` | `(amount, currency?)` | Format as currency |
| `format-relative` | `(date, options?)` | Format as relative time |
| `html-safe` | `(string)` | Mark string as HTML-safe |
| `if-equal` | `(a, b, ifTrue, ifFalse?)` | Equality check helper |
| `not` | `(value)` | Boolean negation |
| `and` | `(...args)` | Logical AND |
| `or` | `(...args)` | Logical OR |
| `get` | `(object, path)` | Dynamic property access |
| `invoke` | `(fn, ...args)` | Invoke a function with arguments |
| `tooltip` | `(text, options?)` | Attach tooltip to element |

**Usage in templates:**

```handlebars
{{format-date this.player.joinDate "short"}}
{{#if-equal this.status "active"}}
    <span class="badge">Online</span>
{{/if-equal}}
```

---

### `getEmberDebugTools()`

```typescript
function getEmberDebugTools(): Promise<EmberDebugTools>
```

Returns debug utilities for development and troubleshooting.

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `isEnabled` | `boolean` | Whether debug mode is active |
| `version` | `string` | Ember version string |

**Methods:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `logComponentTree()` | `() => void` | Log the full component tree to console |
| `logRoutes()` | `() => void` | Log all registered routes |
| `logResolver()` | `() => void` | Log the module resolver |
| `inspectView(view)` | `(view: object) => object` | Inspect a view/component instance |
| `getComponents()` | `() => ComponentInfo[]` | List all mounted components |
| `getContainer()` | `() => object` | Access the DI container |
| `registerHelper(name, fn)` | `(name: string, fn: Function) => void` | Register a debug helper |

---

## Ember Configuration

The Ember instance is patched at load time with the following environment configuration:

```javascript
ENV = {
    EXTEND_PROTOTYPES: false,  // Prevents prototype pollution
    // Custom LinkComponent bindings
    // jQuery integration disabled in favor of custom DOM handling
};
```

**What `EXTEND_PROTOTYPES: false` disables:**

- `Array` prototype extensions (`pushObject`, `removeObject`, etc.)
- `String` prototype extensions (`fmt`, `w`, etc.)
- `Function` prototype extensions (`property`, `observes`, etc.)
- `Object` prototype extensions (`create`, `addBeforeObserver`, etc.)

Developers must use Ember's explicit API methods (`Ember.get`, `Ember.set`, `Ember.A()`) instead of prototype-extended methods.

---

## EmberLinkComponent Reopen

The plugin reopens `Ember.LinkComponent` to support custom attribute bindings and navigation interception:

```javascript
Ember.LinkComponent.reopen({
    attributeBindings: [
        'slot',
        'style',
        'src',
        'style-name',
        'disabledAttr:disabled'
    ],

    linkClickEventHandler: null,

    didInsertElement() {
        // Sets up click interception for navigation control
        // Allows the client to override default link behavior
        // and route navigation through the custom navigation system
    },

    willDestroyElement() {
        // Cleanup: removes click event handlers
        // Prevents memory leaks from attached listeners
    },

    disabledAttr: Ember.computed('disabled', function() {
        // Computed property that maps the custom disabledAttr
        // binding to the actual disabled state of the element
    })
});
```

**Attribute Bindings:**

| Binding | Maps To | Description |
|---------|---------|-------------|
| `slot` | `slot` | Named slot for content projection |
| `style` | `style` | Inline CSS styles |
| `src` | `src` | Source URL (for img-like links) |
| `style-name` | `class` | CSS class name binding |
| `disabledAttr:disabled` | `disabled` | Disabled state |

---

## Ember Mixins

### RegistryProxyMixin

Proxies method calls to the application registry, allowing components to look up registered types (components, services, routes) without direct container access.

```javascript
const Component = Ember.Component.extend(RegistryProxyMixin, {
    init() {
        this._super(...arguments);
        const lookup = this.registry.lookup('service:my-service');
    }
});
```

**Methods:**

| Method | Description |
|--------|-------------|
| `lookup(type)` | Look up a registered type |
| `lookupDescription(type)` | Get the full description of a type |
| `resolveRegistration(type)` | Resolve a registration to a factory |
| `register(type, factory, options?)` | Register a new type |

---

### ContainerProxyMixin

Proxies method calls to the dependency injection container. Provides deeper access than RegistryProxyMixin.

```javascript
const Service = Ember.Service.extend(ContainerProxyMixin, {
    init() {
        this._super(...arguments);
        const factory = this.container.lookupFactory('component:my-component');
    }
});
```

**Methods:**

| Method | Description |
|--------|-------------|
| `lookup(type)` | Look up a type from the container |
| `lookupFactory(type)` | Look up a factory (class) for a type |
| `resolveRegistration(type)` | Resolve a type to its registered factory |
| `register(type, factory, options?)` | Register a new type |
| `unregister(type)` | Unregister a type |

---

### ViewMixin

Provides view rendering capabilities. Used by components to manage DOM rendering and element callbacks.

```javascript
const MyView = Ember.View.extend(ViewMixin, {
    template: Ember.Handlebars.compile('<div>{{yield}}</div>'),

    didRender() {
        // Called after the view has been rendered to the DOM
    }
});
```

**Lifecycle Callbacks:**

| Callback | Description |
|----------|-------------|
| `willRender()` | Called before rendering begins |
| `didRender()` | Called after rendering completes |
| `willInsertElement()` | Before element is inserted |
| `didInsertElement()` | After element is inserted into DOM |
| `willUpdate()` | Before a re-render update |
| `didUpdate()` | After a re-render update |

---

### ControllerMixin

Adds controller-level logic including query parameter handling, target/action patterns, and `send()` for action delegation.

```javascript
const MyController = Ember.Controller.extend(ControllerMixin, {
    queryParams: ['tab', 'page'],
    tab: 'overview',
    page: 1,

    actions: {
        changeTab(tab) {
            this.set('tab', tab);
        }
    }
});
```

**Methods:**

| Method | Description |
|--------|-------------|
| `send(actionName, ...args)` | Send an action to the current route |
| `setProperties(props)` | Set multiple properties at once |
| `transitionToRoute(routeName)` | Transition to a named route |
| `replaceRoute(routeName)` | Replace the current route |

---

### `_ProxyMixin`

Internal proxy mixin for property delegation. Used by the provider system to proxy access to underlying service implementations.

```javascript
const ProxyService = Ember.Object.extend(_ProxyMixin, {
    content: computed(function() {
        return this.get('container').lookup('service:real-service');
    })
});
```

---

### PromiseProxyMixin

Creates a promise-aware proxy that resolves to a value. Useful for async data loading in templates.

```javascript
const DataLoader = Ember.Object.extend(PromiseProxyMixin, {
    promise: computed(function() {
        return fetch('/api/data').then(r => r.json());
    })
});

// In template:
// {{#if DataLoader.isFulfilled}}
//   {{DataLoader.content.name}}
// {{else if DataLoader.isRejected}}
//   Error loading data
// {{/if}}
```

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `isPending` | `boolean` | True while the promise is pending |
| `isFulfilled` | `boolean` | True after the promise resolves |
| `isRejected` | `boolean` | True if the promise rejects |
| `content` | `any` | The resolved value |
| `reason` | `any` | The rejection reason |

---

### DroppableMixin

Adds drag-and-drop support to components. Provides events and state for droppable elements.

```javascript
const DropZone = Ember.Component.extend(DroppableMixin, {
    classNames: ['drop-zone'],

    droppableDragEntered(event) {
        // A dragged item entered this drop zone
        this.set('isHovered', true);
    },

    droppableDragLeft(event) {
        // A dragged item left this drop zone
        this.set('isHovered', false);
    },

    droppableDropped(event) {
        // An item was dropped on this zone
        const data = event.dataTransfer.getData('text/plain');
        this.send('handleDrop', data);
    }
});
```

**Events:**

| Event | Parameters | Description |
|-------|-----------|-------------|
| `droppableDragEntered` | `event: DragEvent` | Dragged item entered the drop zone |
| `droppableDragLeft` | `event: DragEvent` | Dragged item left the drop zone |
| `droppableDropped` | `event: DragEvent` | Item was dropped on the zone |

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `droppableIsEnabled` | `boolean` | Whether the drop zone is active |
| `droppableAccept` | `string` | MIME types to accept (e.g. `"text/plain"`) |

---

### DomMixin

Provides Ember-integrated DOM manipulation utilities. Wraps DOM operations in the Ember run loop to ensure proper rendering synchronization.

```javascript
const MyComponent = Ember.Component.extend(DomMixin, {
    init() {
        this._super(...arguments);
        this.domAddEventListener(this.element, 'click', this.handleClick);
    },

    willDestroyElement() {
        this.domRemoveEventListener(this.element, 'click', this.handleClick);
        this._super(...arguments);
    }
});
```

**Methods:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `domAddEventListener` | `(element, event, handler, options?)` | Add DOM event listener within run loop |
| `domRemoveEventListener` | `(element, event, handler)` | Remove DOM event listener |
| `domReplaceChild` | `(parent, newChild, oldChild)` | Replace a child element |
| `domAppendChild` | `(parent, child)` | Append a child element |
| `domRemoveChild` | `(parent, child)` | Remove a child element |
| `domQuerySelector` | `(selector)` | Query a single element |
| `domQuerySelectorAll` | `(selector)` | Query all matching elements |

---

### RunMixin

Wraps the Ember RunLoop for scheduling work. Provides convenient methods for deferred and throttled execution.

```javascript
const MyComponent = Ember.Component.extend(RunMixin, {
    debounceSearch(query) {
        this.runDebounce(this, this.performSearch, query, 300);
    },

    throttleUpdate() {
        this.runThrottle(this, this.applyUpdate, 100);
    }
});
```

**Methods:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `runLater` | `(target, method, ...args, wait)` | Execute after a delay |
| `runDebounce` | `(target, method, ...args, wait)` | Debounce execution |
| `runThrottle` | `(target, method, ...args, wait)` | Throttle execution |
| `runNext` | `(target, method, ...args)` | Execute on the next run loop |
| `runCancel` | `(timer)` | Cancel a scheduled run |
| `runInAction` | `(label, fn)` | Execute within a named run loop action |

---

### DisposableMixin

Manages resource cleanup throughout a component's lifecycle. Automatically calls dispose methods when the component is destroyed.

```javascript
const MyComponent = Ember.Component.extend(DisposableMixin, {
    disposables: null,

    init() {
        this._super(...arguments);
        this.set('disposables', []);

        const subscription = someEmitter.on('event', this.handleEvent);
        this.addDisposable(subscription);
    },

    addDisposable(item) {
        this.get('disposables').pushObject(item);
    },

    willDestroyElement() {
        this.get('disposables').forEach(d => {
            if (d && typeof d.dispose === 'function') {
                d.dispose();
            }
        });
        this._super(...arguments);
    }
});
```

**Methods:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `addDisposable` | `(item: Disposable) => void` | Register a resource for cleanup |
| `disposeAll` | `() => void` | Dispose all registered resources |

**Disposable Interface:**

```typescript
interface Disposable {
    dispose(): void;
}
```

---

### DataBindingMixin

Bridges the Riot Client's DataBinding system with Ember. Creates observable data bindings that sync client state with Ember component properties.

```javascript
const MyComponent = Ember.Component.extend(DataBindingMixin, {
    init() {
        this._super(...arguments);
        const binding = this.createDataBinding('/lol-summoner/current-summoner');
        binding.addObserver({
            onValueChanged: (data) => this.set('summoner', data)
        });
    }
});
```

**Methods:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `createDataBinding` | `(path: string) => DataBinding` | Create a binding to a client data endpoint |

**DataBinding Object:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `addObserver` | `(observer: BindingObserver) => void` | Add a change observer |
| `removeObserver` | `(observer: BindingObserver) => void` | Remove a change observer |
| `getValue` | `() => any` | Get the current bound value |
| `setValue` | `(value: any) => void` | Set the bound value |

**BindingObserver Interface:**

```typescript
interface BindingObserver {
    onValueChanged: (data: any) => void;
}
```

**DataBinding Endpoints:**

| Endpoint | Description |
|----------|-------------|
| `/lol-settings/v2/account/LCUPreferences/cosmetics-settings` | Cosmetics settings persistence |
| `/v1/namespaces/LootConfig` | Loot/chest configuration |

---

### FixDataBindingMixin

Applies bugfixes to the DataBinding system. Patches known issues in the Riot Client's DataBinding layer that affect Ember components.

```javascript
const FixedComponent = Ember.Component.extend(FixDataBindingMixin, {
    // DataBinding operations will use patched behavior
    // Fixes: stale observer callbacks, missing null checks,
    // and race conditions during rapid data updates
});
```

---

## Internal Modules

| Module | Purpose |
|--------|---------|
| Ember.js (patched) | Full Ember framework with custom patches |
| Ember Data | Data layer for model/store management |
| Ember Glimmer | Template compilation (Handlebars to bytecode) |
| Ember Routing | Router, route, outlet management |
| Ember Metal | Computed properties, observers, bindings |
| Ember Object | Object model, mixins, class system |
| Provider/Service locator | Dependency injection system |
| Glimmer VM | Template bytecode compiler |

### Ember.js (patched)

The core Ember framework loaded with custom patches. Key modifications:

- `EXTEND_PROTOTYPES: false` enforced
- jQuery integration replaced with custom DOM handling
- `LinkComponent` reopened with custom attribute bindings
- Console warnings suppressed for production builds

### Ember Data

Provides the data persistence layer:

| Component | Purpose |
|-----------|---------|
| `DS.Store` | Central data store for model records |
| `DS.Model` | Base model class for data records |
| `DS.RESTAdapter` | REST adapter for API communication |
| `DS.JSONSerializer` | JSON serialization/deserialization |
| `DS.RecordArray` | Live-updating arrays of records |
| `DS.PromiseArray` | Promise-aware record collections |

### Ember Glimmer

Template compilation pipeline:

| Component | Purpose |
|-----------|---------|
| `Ember.Templates.compiler` | Compiles Handlebars templates |
| `Ember.Component` | Component base with Glimmer rendering |
| `Ember.View` | View rendering layer |
| `Ember.Helper` | Template helper registration |

### Ember Routing

| Component | Purpose |
|-----------|---------|
| `Ember.Router` | Application router |
| `Ember.Route` | Individual route handlers |
| `Ember.Router.Outlet` | Outlet for nested route rendering |
| `Ember.Router.LinkComponent` | Link-to helper for navigation |
| `Ember.RouteInfo` | Route metadata |

### Ember Metal

| Component | Purpose |
|-----------|---------|
| `Ember.computed` | Computed property decorator |
| `Ember.observer` | Property observer decorator |
| `Ember.bind` | Two-way data binding |
| `Ember.run` | Run loop management |
| `Ember.keys` | Safe object key enumeration |
| `Ember.get` / `Ember.set` | Property access (required with EXTEND_PROTOTYPES: false) |

### Ember Object

| Component | Purpose |
|-----------|---------|
| `Ember.Object` | Base object class |
| `Ember.Component` | Component class |
| `Ember.Service` | Service class |
| `Ember.Controller` | Controller class |
| `Ember.Route` | Route class |
| `Ember.Mixin` | Mixin class |
| `Ember.ObjectProxy` | Object proxy |
| `Ember.ArrayProxy` | Array proxy |
| `Ember.Deferred` | Deferred promise |

### Provider/Service Locator

The dependency injection system:

```javascript
const provider = getProvider();

// Register services
provider.register('service:my-service', MyService);

// Look up services
const service = provider.lookup('service:my-service');
```

### Glimmer VM

The Glimmer template bytecode compiler:

| Component | Purpose |
|-----------|---------|
| `compile()` | Compiles templates to bytecode |
| `build()` | Builds the rendering pipeline |
| `Opcode` | Low-level rendering opcodes |
| `VM` | Virtual machine for template execution |

---

## Component Lifecycle Events

### Full Lifecycle Order

```
1.  willInsertElement
2.  didInsertElement
3.  didRender
4.  willUpdate        (on subsequent re-renders)
5.  didUpdate         (on subsequent re-renders)
6.  willRender        (on every render)
7.  willClearRender
8.  willDestroyElement
9.  didDestroyElement
```

### Event Reference

| Event | When | Common Use |
|-------|------|------------|
| `willInsertElement` | Before element is inserted into DOM | Pre-insert setup |
| `didInsertElement` | After element is inserted into DOM | DOM manipulation, event binding |
| `didRender` | After rendering completes | Post-render setup |
| `willUpdate` | Before a re-render update | Capture previous state |
| `didUpdate` | After a re-render update | React to state changes |
| `willRender` | On every render cycle | Prepare for render |
| `willClearRender` | Before the element's DOM is cleared | Save DOM state |
| `willDestroyElement` | Before element is removed from DOM | Cleanup event handlers |
| `didDestroyElement` | After element is removed from DOM | Final cleanup |

### Drag & Drop Events

| Event | When | Common Use |
|-------|------|------------|
| `droppableDragEntered` | Dragged item enters drop zone | Highlight drop zone |
| `droppableDragLeft` | Dragged item leaves drop zone | Remove highlight |
| `droppableDropped` | Item is dropped on zone | Handle dropped data |

### Navigation Events

| Event | When | Common Use |
|-------|------|------------|
| `tournamentsButton` | Tournaments nav button clicked | Route to tournaments |
| `playButton` | Play nav button clicked | Route to play/lobby |
| `lobbyButton` | Lobby nav button clicked | Route to lobby |
| `isButtonEnabled` | Button state changed | Update button disabled state |

---

## Code Examples

### Creating an Ember Application

```javascript
const factory = await getEmberApplicationFactory();
const app = factory.create({
    rootElement: '#my-plugin',
    LOG_TRANSITIONS: false
});
```

### Component with DataBinding

```javascript
const Ember = await getEmber();

const MyComponent = Ember.Component.extend(DataBindingMixin, {
    summonerName: null,
    accountId: null,

    init() {
        this._super(...arguments);

        const binding = this.createDataBinding('/lol-summoner/current-summoner');
        binding.addObserver({
            onValueChanged: (data) => {
                this.setProperties({
                    summonerName: data.displayName,
                    accountId: data.accountId
                });
            }
        });
    }
});
```

### Using Mixins Together

```javascript
const Ember = await getEmber();

const InventorySlot = Ember.Component.extend(
    DroppableMixin,
    DisposableMixin,
    {
        item: null,

        droppableDropped(event) {
            const itemId = event.dataTransfer.getData('application/riot-item');
            this.set('item', itemId);
        },

        init() {
            this._super(...arguments);
            const sub = itemService.on('update', this.syncItem.bind(this));
            this.addDisposable(sub);
        }
    }
);
```

### Template with Helpers

```handlebars
<div class="inventory">
  {{#each this.items as |item|}}
    {{#if-equal item.rarity "legendary"}}
      <div class="item item--legendary">
        {{format-currency item.price}}
      </div>
    {{/if-equal}}
  {{/each}}
</div>
```

### Localization in Components

```javascript
const Ember = await getEmber();
const l10n = await getEmberL10n();

const WelcomeBanner = Ember.Component.extend({
    message: computed(function() {
        return l10n.t('lobby.welcome', {
            name: this.get('summonerName')
        });
    })
});
```
