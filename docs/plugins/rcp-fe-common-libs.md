# rcp-fe-common-libs

!!! info "Foundation Plugin"
    This is the **foundation of all other plugins**. Every other plugin depends on it. It is the root of the League of Legends client frontend dependency tree.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-common-libs` |
| **JS Size** | 1,319 KB |
| **CSS Size** | — |
| **Dependencies** | None (root of dependency tree) |
| **Role** | Foundation |
| **WAD Size** | 350 KB |
| **Module ID** | 268 (ComponentFactory source) |

## Purpose

`rcp-fe-common-libs` is the core shared library that provides all foundational utilities, vendor libraries, and infrastructure used by every other plugin in the League client. It bundles third-party libraries (Lodash, jQuery, D3, GSAP, etc.) and provides the DataBinding system, error monitoring, Web Components base class, telemetry, and security utilities.

## Dependencies

None — this is the root of the dependency tree. All other plugins depend on this plugin.

---

## Vendor Library Getters

All vendor library getters return `Promise` instances. The libraries are lazily loaded on first access.

### `getLodash()`

```typescript
getLodash(): Promise<Lodash>
```

Returns the vendored Lodash library. After resolution, the plugin calls `Lodash.noConflict()` and deletes `window._` to prevent global namespace pollution.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<Lodash>` | `Promise<Lodash>` | Resolves to the Lodash library instance with `noConflict()` already applied |

**Behavior:**

- Calls `_.noConflict()` internally — the resolved instance will not overwrite `window._`
- Deletes `window._` after initialization

**Example:**

```javascript
const commonLibs = await getPlugin('rcp-fe-common-libs');

const _ = await commonLibs.getLodash();
console.log(_.isArray([1, 2, 3])); // true
console.log(window._); // undefined (cleaned up)
```

---

### `getRamda()`

```typescript
getRamda(): Promise<Ramda>
```

Returns the vendored Ramda functional programming library.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<Ramda>` | `Promise<Ramda>` | Resolves to the Ramda library instance |

**Example:**

```javascript
const R = await commonLibs.getRamda();

const add = R.add(1, 2); // 3
const compose = R.compose(R.toUpper, R.toString);
console.log(compose(42)); // "42"
```

---

### `getJquery()`

```typescript
getJquery(): Promise<JQueryStatic>
```

Returns the vendored jQuery library with XSS hardening applied. The plugin patches jQuery's `ajaxPrefilter` to block cross-domain JSONP requests (see [jQuery XSS Hardening](#jquery-xss-hardening)).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<JQueryStatic>` | `Promise<JQueryStatic>` | Resolves to the jQuery static object with security patches applied |

**Example:**

```javascript
const $ = await commonLibs.getJquery();
$('#my-element').text('Hello, world!');
```

---

### `getBluebird()`

```typescript
getBluebird(): Promise<Bluebird>
```

Returns the vendored Bluebird promise library. After resolution, the plugin deletes `window.P` to prevent global namespace pollution.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<Bluebird>` | `Promise<Bluebird>` | Resolves to the Bluebird promise library instance |

**Behavior:**

- Deletes `window.P` after initialization

**Example:**

```javascript
const Promise = await commonLibs.getBluebird();

const p = new Promise((resolve, reject) => {
    setTimeout(() => resolve('done'), 1000);
});
p.then(console.log); // "done" after 1s
```

---

### `getD3()`

```typescript
getD3(): Promise<D3>
```

Returns the vendored D3.js data visualization library. After resolution, the plugin deletes `window.d3` to prevent global namespace pollution.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<D3>` | `Promise<D3>` | Resolves to the D3.js library instance |

**Behavior:**

- Deletes `window.d3` after initialization

**Example:**

```javascript
const d3 = await commonLibs.getD3();

const svg = d3.select('body').append('svg')
    .attr('width', 100)
    .attr('height', 100);
```

---

### `getGsap()`

```typescript
getGsap(): Promise<GSAP>
```

Returns the vendored GreenSock Animation Platform (GSAP) library.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<GSAP>` | `Promise<GSAP>` | Resolves to the GSAP library instance |

**Example:**

```javascript
const gsap = await commonLibs.getGsap();

gsap.to('.box', {
    duration: 1,
    x: 100,
    rotation: 360,
    ease: 'power2.inOut'
});
```

---

### `getGsapCustomEase()`

```typescript
getGsapCustomEase(): Promise<CustomEase>
```

Returns the GSAP CustomEase plugin for creating custom easing functions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<CustomEase>` | `Promise<CustomEase>` | Resolves to the CustomEase plugin instance |

**Example:**

```javascript
const CustomEase = await commonLibs.getGsapCustomEase();

CustomEase.create('myEase', 'M0,0 C0.1,0 0.2,1 0.5,1 0.8,1 0.9,0 1,0');
gsap.to('.box', { duration: 1, ease: 'myEase' });
```

---

### `getLottie()`

```typescript
getLottie(): Promise<Lottie>
```

Returns the vendored Lottie animation player. Supports SVG, Canvas, and Hybrid renderers.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<Lottie>` | `Promise<Lottie>` | Resolves to the Lottie animation player instance |

**Available renderers:**

- `CanvasRenderer` — Canvas-based rendering
- `SVGRenderer` — SVG-based rendering
- `HRenderer` — Hybrid renderer

**Example:**

```javascript
const lottie = await commonLibs.getLottie();

const animation = lottie.loadAnimation({
    container: document.getElementById('anim-container'),
    renderer: 'svg',
    loop: true,
    autoplay: true,
    path: '/assets/animation.json'
});
```

---

## DataBinding Getters

### `getDataBindingApi()`

```typescript
getDataBindingApi(): Promise<DataBindingApi>
```

Returns the global DataBinding API singleton. This is the primary interface for creating and managing DataBinding instances that connect UI components to data sources.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<DataBindingApi>` | `Promise<DataBindingApi>` | Resolves to the DataBinding API singleton |

**Example:**

```javascript
const api = await commonLibs.getDataBindingApi();
const binding = api.create('/lol-summoner/current-summoner');
binding.addObserver({
    onValueChanged: (data) => console.log('Summoner data:', data)
});
```

---

### `getDataBinding(id)`

```typescript
getDataBinding(id: string): Promise<DataBindingInstance>
```

Returns a named DataBinding instance by its plugin ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | `string` | Yes | The plugin ID of the DataBinding instance to retrieve |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<DataBindingInstance>` | `Promise<DataBindingInstance>` | Resolves to the DataBinding instance for the given ID |

**Example:**

```javascript
const binding = await commonLibs.getDataBinding('some-plugin-id');
binding.addObserver({
    onValueChanged: (data) => console.log(data)
});
```

---

## Component & Security

### `getComponentFactory()`

```typescript
getComponentFactory(): Promise<ComponentFactory>
```

Returns the Web Component factory. This is the class sourced from module 268 that provides the base for creating custom Web Components with shadow DOM encapsulation.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<ComponentFactory>` | `Promise<ComponentFactory>` | Resolves to the ComponentFactory class (from module 268) |

**Example:**

```javascript
const ComponentFactory = await commonLibs.getComponentFactory();

class MyComponent extends ComponentFactory {
    constructor() {
        super();
        // Component initialization
    }
}
```

---

### `getHtmlSanitizer()`

```typescript
getHtmlSanitizer(): Promise<HtmlSanitizer>
```

Returns the HTML sanitizer utility used for XSS prevention. The sanitizer strips potentially malicious HTML content before rendering.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<HtmlSanitizer>` | `Promise<HtmlSanitizer>` | Resolves to the HTML sanitizer instance |

**Example:**

```javascript
const sanitizer = await commonLibs.getHtmlSanitizer();
const cleanHTML = sanitizer.sanitize('<img src="x" onerror="alert(1)">');
// Result: '<img src="x">'
```

---

## Monitoring & Telemetry

### `getErrorMonitor()`

```typescript
getErrorMonitor(): ErrorMonitor
```

!!! warning "Synchronous"
    Unlike other getters, this is **synchronous** and returns the `ErrorMonitor` directly, not a Promise.

Returns the ErrorMonitor instance which is integrated with Datadog for error tracking and reporting.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `ErrorMonitor` | `ErrorMonitor` | The ErrorMonitor singleton (synchronous) |

**Internal class structure:**

```typescript
class ErrorMonitor {
    constructor(binding: DataBindingInstance, options: ErrorMonitorOptions);
    api: ErrorMonitorApi;
}
```

| Property | Type | Description |
|----------|------|-------------|
| `api` | `ErrorMonitorApi` | The public error monitoring API for tracking and reporting errors |

**Example:**

```javascript
const errorMonitor = commonLibs.getErrorMonitor();
errorMonitor.api.reportError(new Error('Something went wrong'), {
    severity: 'error',
    source: 'my-component'
});
```

---

### `getDatadogRum()`

```typescript
getDatadogRum(): Promise<DatadogRumServiceApi>
```

Returns the Datadog Real User Monitoring (RUM) API service. This provides performance monitoring, session tracking, and user experience metrics.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<DatadogRumServiceApi>` | `Promise<DatadogRumServiceApi>` | Resolves to the Datadog RUM service API |

**Internal class structure:**

```typescript
class DatadogRumServiceApi {
    constructor(binding: DataBindingInstance, errorMonitor: ErrorMonitor);

    // Experience Points (XP) tracking constants
    readonly XP_CGL_PREGAME_PLAY_GAME_SELECT: string;
    readonly XP_CGL_PREGAME_PLAY_TFT_LOBBY: string;
    readonly XP_CGL_PREGAME_PLAY_LOBBY: string;

    // Operation lifecycle methods
    stopOperationWithOk(operation: string, data: object): void;
    stopOperationWithError(operation: string, error: Error, data: object): void;
}
```

**Constants:**

| Constant | Type | Description |
|----------|------|-------------|
| `XP_CGL_PREGAME_PLAY_GAME_SELECT` | `string` | XP tracking point for game mode selection |
| `XP_CGL_PREGAME_PLAY_TFT_LOBBY` | `string` | XP tracking point for TFT lobby |
| `XP_CGL_PREGAME_PLAY_LOBBY` | `string` | XP tracking point for standard play lobby |

**Methods:**

| Method | Parameters | Return | Description |
|--------|-----------|--------|-------------|
| `stopOperationWithOk` | `operation: string, data: object` | `void` | Marks an operation as successfully completed |
| `stopOperationWithError` | `operation: string, error: Error, data: object` | `void` | Marks an operation as failed with error details |

**Example:**

```javascript
const rum = await commonLibs.getDatadogRum();

rum.stopOperationWithOk(rum.XP_CGL_PREGAME_PLAY_GAME_SELECT, {
    gameMode: 'ranked',
    timestamp: Date.now()
});
```

---

### `getTelemetry()`

```typescript
getTelemetry(): Promise<TelemetryApi>
```

Returns the Telemetry API instance for client-side analytics and event tracking.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `Promise<TelemetryApi>` | `Promise<TelemetryApi>` | Resolves to the Telemetry API instance |

**Example:**

```javascript
const telemetry = await commonLibs.getTelemetry();
telemetry.trackEvent('client_action', {
    action: 'queue_joined',
    queueId: 420
});
```

---

## Web Components

### `getWebComponents(doc)`

```typescript
getWebComponents(doc: Document): {
    ShadowElement: typeof ShadowElement;
    registerCustomElementV1: (tagName: string, elementClass: typeof HTMLElement) => void;
}
```

Returns an object containing the ShadowElement base class and a utility function for registering custom elements. This is a **synchronous** getter.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `doc` | `Document` | Yes | The document object to scope the shadow DOM elements to |

| Return | Type | Description |
|--------|------|-------------|
| `Object` | `{ ShadowElement, registerCustomElementV1 }` | Object containing the base class and registration function |

#### `ShadowElement`

A base class extending `HTMLElement` that provides shadow DOM encapsulation.

```typescript
class ShadowElement extends HTMLElement {
    constructor();
    getImportDocument(): Document;
}
```

| Method | Return | Description |
|--------|--------|-------------|
| `getImportDocument()` | `Document` | Returns the `Document` instance passed to `getWebComponents()` |

#### `registerCustomElementV1(tagName, elementClass)`

Registers a custom element with the browser's Custom Elements API (v1).

```typescript
registerCustomElementV1(
    tagName: string,
    elementClass: typeof HTMLElement
): void
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tagName` | `string` | Yes | The custom element tag name (must contain a hyphen) |
| `elementClass` | `typeof HTMLElement` | Yes | The class to register as the custom element constructor |

**Example:**

```javascript
const { ShadowElement, registerCustomElementV1 } = commonLibs.getWebComponents(document);

class MyWidget extends ShadowElement {
    constructor() {
        super();
        const shadow = this.attachShadow({ mode: 'open' });
        shadow.innerHTML = '<style>:host { display: block; }</style><div>Hello</div>';
    }

    connectedCallback() {
        console.log('Widget connected');
    }
}

registerCustomElementV1('my-widget', MyWidget);

// Usage in HTML:
// <my-widget></my-widget>
```

---

## Utility Exports

### `getPatcherEvents`

```typescript
getPatcherEvents: PatcherEvents
```

!!! warning "Synchronous"
    This is a **synchronous** getter that returns the PatcherEvents instance directly.

Returns the Patcher event system used for intercepting and patching plugin behavior.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `PatcherEvents` | `PatcherEvents` | The patcher event system singleton |

**Example:**

```javascript
const patcherEvents = commonLibs.getPatcherEvents();
```

---

### `getWindowMessenger`

```typescript
getWindowMessenger: WindowMessenger
```

!!! warning "Synchronous"
    This is a **synchronous** getter that returns the WindowMessenger instance directly.

Returns the cross-window messaging utility for communication between windows/iframes.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| — | — | — | No parameters |

| Return | Type | Description |
|--------|------|-------------|
| `WindowMessenger` | `WindowMessenger` | The cross-window messaging utility |

**Example:**

```javascript
const messenger = commonLibs.getWindowMessenger();
```

---

### `localeDirectionOverrides`

```typescript
localeDirectionOverrides: Object
```

!!! warning "Synchronous"
    This is a **synchronous** export (not a function).

A map of locale codes to text direction overrides (RTL/LTR).

| Property | Type | Description |
|----------|------|-------------|
| `localeDirectionOverrides` | `Object` | Map of locale codes to `'rtl'` or `'ltr'` direction strings |

**Example:**

```javascript
const direction = commonLibs.localeDirectionOverrides['ar_SA'];
// 'rtl'
```

---

### `logging`

```typescript
logging: Logging
```

!!! warning "Synchronous"
    This is a **synchronous** export (not a function).

A shared logging instance that can be used to create named loggers.

| Property | Type | Description |
|----------|------|-------------|
| `logging` | `Logging` | The shared logging instance |

**Methods:**

| Method | Parameters | Return | Description |
|--------|-----------|--------|-------------|
| `create(name)` | `name: string` | `Logger` | Creates a named logger instance |

**Example:**

```javascript
const logger = commonLibs.logging.create('my-plugin');
logger.info('Plugin initialized');
logger.warn('Deprecated API usage');
logger.error('Failed to load data', error);
```

---

### `playerNames`

```typescript
playerNames: PlayerNameManager
```

!!! warning "Synchronous"
    This is a **synchronous** export (not a function).

Manages player name resolution and display.

| Property | Type | Description |
|----------|------|-------------|
| `playerNames` | `PlayerNameManager` | The player name resolution manager |

**Example:**

```javascript
const manager = commonLibs.playerNames;
// Use manager methods to resolve player names
```

---

## Security Features

### jQuery XSS Hardening

The plugin patches jQuery's `ajaxPrefilter` to block cross-domain JSONP requests. This prevents XSS attacks that could be exploited through JSONP callbacks.

!!! danger "Security: RCBUG-11609"
    This hardening was introduced to address vulnerability RCBUG-11609. Do not remove or disable this patch.

**Implementation:**

```javascript
$.ajaxPrefilter(function(options, originalOptions, jqXHR) {
    if (options.dataType === "jsonp" || options.dataType === "jsonp") {
        throw new Error("JSONP disabled for security");
    }
});
```

**Behavior:**

- Intercepts all jQuery AJAX requests before they are sent
- Checks if the `dataType` option is set to `"jsonp"`
- Throws an error if JSONP is detected, preventing the request
- This applies to both `$.ajax()` and `$.getJSON()` when configured for JSONP

**Example (blocked):**

```javascript
const $ = await commonLibs.getJquery();

// This will throw: "JSONP disabled for security"
$.ajax({
    url: 'https://evil.com/api',
    dataType: 'jsonp',
    success: (data) => console.log(data)
});
```

**Example (allowed):**

```javascript
// Standard AJAX requests work normally
$.ajax({
    url: '/lol-summoner/v1/current-summoner',
    dataType: 'json',
    success: (data) => console.log(data)
});
```

### HTML Sanitizer

```typescript
const sanitizer = await commonLibs.getHtmlSanitizer();
const cleanHTML = sanitizer.sanitize(dirtyHTML: string): string
```

| Method | Parameters | Return | Description |
|--------|-----------|--------|-------------|
| `sanitize` | `dirtyHTML: string` | `string` | Strips malicious HTML and returns sanitized content |

**Example:**

```javascript
const sanitizer = await commonLibs.getHtmlSanitizer();

const userInput = '<script>alert("XSS")</script><p>Hello</p>';
const safe = sanitizer.sanitize(userInput);
// Result: '<p>Hello</p>'
```

---

## DataBinding Endpoints

These are the HTTP endpoints that the DataBinding system connects to for fetching real-time client data.

| Endpoint | Purpose | Data |
|----------|---------|------|
| `/data-build-lol/v1/currentGameVersion` | Current game version | Game build version string |
| `/lol-summoner/v1/current-summoner` | Current summoner info | Summoner profile data |
| `/lol-summoner/v2/summoners/puuid/{puuid}` | Summoner lookup by PUUID | Summoner data for specified PUUID |
| `/performance/v1/quickstats` | Performance quickstats | Client performance metrics |

**Example:**

```javascript
const api = await commonLibs.getDataBindingApi();
const summonerBinding = await commonLibs.getDataBinding('summoner-data');

summonerBinding.addObserver({
    onValueChanged: (data) => {
        console.log('Current summoner:', data.displayName);
        console.log('Level:', data.summonerLevel);
    }
});
```

---

## Events

### jQuery AJAX Lifecycle Events

| Event | Trigger | Description |
|-------|---------|-------------|
| `ajaxStart` | Global AJAX request starts | Fires when the first AJAX request begins |
| `ajaxSend` | Before request is sent | Fires immediately before an AJAX request is sent |
| `ajaxComplete` | Request completes | Fires after an AJAX request completes (success or error) |
| `ajaxStop` | All requests finished | Fires when the last AJAX request completes |

**Example:**

```javascript
const $ = await commonLibs.getJquery();

$(document).on('ajaxStart', function() {
    console.log('Loading...');
});

$(document).on('ajaxStop', function() {
    console.log('All requests complete');
});
```

### DataBinding Events

| Event | Trigger | Description |
|-------|---------|-------------|
| `data_failed` | Data fetch fails | Fired when a DataBinding request encounters an error |
| `data_ready` | Data loaded successfully | Fired when DataBinding data is available |

**Example:**

```javascript
document.addEventListener('data_ready', (e) => {
    console.log('Data ready:', e.detail);
});

document.addEventListener('data_failed', (e) => {
    console.error('Data fetch failed:', e.detail);
});
```

### DOM Events

| Event | Trigger | Description |
|-------|---------|-------------|
| `DOMLoaded` | DOM is ready | Fired when the DOM has finished loading |
| `loaded_images` | Images loaded | Fired when all referenced images have finished loading |

### Config Events

| Event | Trigger | Description |
|-------|---------|-------------|
| `config_ready` | Config loaded | Fired when client configuration is available |

### Lottie Events

| Event | Trigger | Description |
|-------|---------|-------------|
| `enterFrame` | Animation frame | Fired on each animation frame |
| `_active` | Animation active | Fired when animation enters active state |
| `_idle` | Animation idle | Fired when animation enters idle state |
| `loopComplete` | Loop finished | Fired when an animation loop completes |
| `complete` | Animation done | Fired when the entire animation finishes |
| `segmentStart` | Segment begun | Fired when an animation segment starts |
| `destroy` | Animation destroyed | Fired when an animation is destroyed |

**Example:**

```javascript
const lottie = await commonLibs.getLottie();

const anim = lottie.loadAnimation({
    container: document.getElementById('anim'),
    path: '/assets/anim.json',
    renderer: 'svg',
    loop: false,
    autoplay: true
});

anim.addEventListener('complete', () => {
    console.log('Animation finished');
});

anim.addEventListener('loopComplete', () => {
    console.log('Loop completed');
});
```

---

## Internal Classes

### `WebGLHelper`

WebGL rendering utilities used internally by the client for hardware-accelerated rendering operations.

| Property | Type | Description |
|----------|------|-------------|
| — | `class` | WebGL rendering helper utilities |

### `ErrorMonitor`

```typescript
class ErrorMonitor {
    constructor(binding: DataBindingInstance, options: ErrorMonitorOptions);
    api: ErrorMonitorApi;
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `binding` | `DataBindingInstance` | Yes | DataBinding instance for configuration |
| `options` | `ErrorMonitorOptions` | Yes | Configuration options for error monitoring |

| Property | Type | Description |
|----------|------|-------------|
| `api` | `ErrorMonitorApi` | Public API for error tracking and reporting |

### `DatadogRumServiceApi`

```typescript
class DatadogRumServiceApi {
    constructor(binding: DataBindingInstance, errorMonitor: ErrorMonitor);

    readonly XP_CGL_PREGAME_PLAY_GAME_SELECT: string;
    readonly XP_CGL_PREGAME_PLAY_TFT_LOBBY: string;
    readonly XP_CGL_PREGAME_PLAY_LOBBY: string;

    stopOperationWithOk(operation: string, data: object): void;
    stopOperationWithError(operation: string, error: Error, data: object): void;
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `binding` | `DataBindingInstance` | Yes | DataBinding instance for configuration |
| `errorMonitor` | `ErrorMonitor` | Yes | ErrorMonitor instance for error tracking |

### `PlayerNameManager`

Manages player name resolution and display formatting for summoner names across the client.

| Property | Type | Description |
|----------|------|-------------|
| — | `class` | Player name resolution and display management |

---

## Code Example

```javascript
// ============================================
// Complete rcp-fe-common-libs Usage Example
// ============================================

// Get the plugin instance
const commonLibs = await getPlugin('rcp-fe-common-libs');

// ------------------------------------------
// Vendor Libraries
// ------------------------------------------

// Lodash (window._ is cleaned up)
const _ = await commonLibs.getLodash();
const users = _.filter([{ name: 'Teemo', level: 5 }, { name: 'Yasuo', level: 7 }], { level: 7 });

// Ramda (functional programming)
const R = await commonLibs.getRamda();
const getNames = R.map(R.prop('name'));

// jQuery (XSS-hardened, JSONP blocked)
const $ = await commonLibs.getJquery();
$('.champion-select').addClass('active');

// Bluebird (window.P is cleaned up)
const Bluebird = await commonLibs.getBluebird();
const delayed = Bluebird.delay(1000).then(() => 'ready');

// D3.js (window.d3 is cleaned up)
const d3 = await commonLibs.getD3();
const chart = d3.select('#chart').append('svg');

// GSAP
const gsap = await commonLibs.getGsap();
gsap.from('.champion-card', { opacity: 0, y: 20, stagger: 0.1 });

// GSAP CustomEase
const CustomEase = await commonLibs.getGsapCustomEase();
CustomEase.create('bounce', 'M0,0 ...');

// Lottie
const lottie = await commonLibs.getLottie();
const anim = lottie.loadAnimation({ container: el, path: '/anim.json', renderer: 'svg' });

// ------------------------------------------
// DataBinding
// ------------------------------------------

const api = await commonLibs.getDataBindingApi();
const summonerBinding = await commonLibs.getDataBinding('summoner-data');

summonerBinding.addObserver({
    onValueChanged: (data) => {
        console.log('Summoner:', data.displayName);
    }
});

// ------------------------------------------
// Component Factory
// ------------------------------------------

const ComponentFactory = await commonLibs.getComponentFactory();

class MyPanel extends ComponentFactory {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
        this.shadowRoot.innerHTML = '<style>:host{display:block}</style><slot></slot>';
    }
}

// ------------------------------------------
// HTML Sanitizer
// ------------------------------------------

const sanitizer = await commonLibs.getHtmlSanitizer();
const safeHTML = sanitizer.sanitize(userInput);

// ------------------------------------------
// Error Monitor (synchronous!)
// ------------------------------------------

const errorMonitor = commonLibs.getErrorMonitor();
errorMonitor.api.reportError(new Error('Test error'), { severity: 'error' });

// ------------------------------------------
// Datadog RUM
// ------------------------------------------

const rum = await commonLibs.getDatadogRum();
rum.stopOperationWithOk(rum.XP_CGL_PREGAME_PLAY_GAME_SELECT, { mode: 'ranked' });

// ------------------------------------------
// Telemetry
// ------------------------------------------

const telemetry = await commonLibs.getTelemetry();
telemetry.trackEvent('queue_joined', { queueId: 420 });

// ------------------------------------------
// Web Components
// ------------------------------------------

const { ShadowElement, registerCustomElementV1 } = commonLibs.getWebComponents(document);

class GameCard extends ShadowElement {
    constructor() {
        super();
        const shadow = this.attachShadow({ mode: 'open' });
        shadow.innerHTML = '<div class="card"><slot></slot></div>';
    }
}

registerCustomElementV1('game-card', GameCard);

// ------------------------------------------
// Logging
// ------------------------------------------

const logger = commonLibs.logging.create('my-plugin');
logger.info('Plugin loaded');

// ------------------------------------------
// Patcher Events (synchronous)
// ------------------------------------------

const patcherEvents = commonLibs.getPatcherEvents();

// ------------------------------------------
// Window Messenger (synchronous)
// ------------------------------------------

const messenger = commonLibs.getWindowMessenger();

// ------------------------------------------
// Locale Overrides (synchronous)
// ------------------------------------------

const isRTL = commonLibs.localeDirectionOverrides['ar_SA'] === 'rtl';

// ------------------------------------------
// Player Names (synchronous)
// ------------------------------------------

const playerNameManager = commonLibs.playerNames;
```

---

## Source Reference

| Internal Module | Source | Description |
|-----------------|--------|-------------|
| Lodash (vendored) | Module | Utility functions with `noConflict()` |
| Ramda (vendored) | Module | Functional programming |
| jQuery (vendored) | Module | DOM manipulation with XSS hardening |
| Bluebird (vendored) | Module | Promise library with cancellation |
| D3.js (vendored) | Module | Data visualization |
| GSAP (vendored) | Module | Animation engine |
| CustomEase (vendored) | Module | GSAP easing functions |
| Lottie (vendored) | Module | After Effects animation player (SVG, Canvas, Hybrid renderers) |
| Lottie renderers | Module | `CanvasRenderer`, `SVGRenderer`, `HRenderer` |
| Lottie elements | Module | `CVShapeElement`, `CVImageElement`, `HCompElement`, etc. |
| Lottie effects | Module | `EffectsManager`, `ColorEffect`, `CheckboxEffect`, `GroupEffect` |
| Lottie expressions | Module | `ExpressionManager`, `Expressions` |
| Component factory | Module 268 | Shadow DOM component registration |
| HTML Sanitizer | Module | XSS prevention |
| Error Monitor | Module | Datadog error tracking |
| Datadog RUM | Module | Real User Monitoring |
| WebGL Helper | Module | WebGL rendering utilities |
| Player Name Manager | Module | Player name resolution |
| Patcher Events | Module | Plugin patching event system |
| Window Messenger | Module | Cross-window/iframe messaging |
