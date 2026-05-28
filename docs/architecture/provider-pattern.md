# Provider & Dependency Injection

The Provider pattern is the backbone of inter-plugin communication. Every plugin uses an identical provider implementation for dependency injection.

## The Provider Pattern

### Core Implementation

Every bundle contains this exact pattern:

```javascript
let provider;

function getProvider() {
    return provider || (
        console.error("Plugin provider not initialized. Plugin may not be loaded."),
        null
    );
}

const providerAPI = {
    /**
     * Initialize the provider with a registrar and dependencies
     * @param {Object} registrar - The dependency registrar from the plugin host
     * @param {Object} deps - Map of dependency names to factory functions
     * @returns {Promise} Resolves when all dependencies are loaded
     */
    init: function(registrar, deps) {
        provider = registrar;
        return this.add(deps);
    },

    /**
     * Resolve a dependency value
     * @param {string} key - Dependency name
     * @param {*} value - Can be: function (called), string (looked up), object (used directly)
     * @returns {*} Resolved value
     */
    _getValue: function(key, value) {
        if (typeof value === "function") {
            return value();
        }
        if (typeof value === "string") {
            return provider.get(value);
        }
        return value;
    },

    /**
     * Add multiple dependencies
     * @param {Object} deps - Map of dependency names to factory functions/values
     * @returns {Promise} Resolves when all dependencies are loaded
     */
    add: function(deps) {
        const promises = [];
        for (const key in deps) {
            if (deps.hasOwnProperty(key)) {
                const resolved = this._getValue(key, deps[key]);
                if (resolved && typeof resolved.then === "function") {
                    promises.push(resolved);
                }
            }
        }
        return Promise.all(promises);
    },

    /**
     * Get the provider instance
     * @returns {Object|null} The registrar or null if not initialized
     */
    getProvider: function() {
        return getProvider();
    }
};
```

## Usage Patterns

### 1. Declaring Dependencies

Plugins declare dependencies on other plugins by name:

```javascript
providerAPI.init(registrar, {
    // Direct plugin dependency
    "rcp-fe-common-libs": () => e.get("rcp-fe-common-libs"),
    
    // Sub-dependency (getting a specific export)
    "ember": () => e.get("rcp-fe-ember-libs").getEmber(),
    
    // Factory function (lazy evaluation)
    "settingsService": () => {
        // Only called when someone requests this dependency
        return createSettingsService();
    }
});
```

### 2. Consuming Dependencies

```javascript
// Get a dependency from the provider
const commonLibs = provider.get("rcp-fe-common-libs");
const DataBinding = commonLibs.DataBinding;

// Or via the provider API
const ember = providerAPI.getProvider().get("rcp-fe-ember-libs");
```

### 3. Async Dependencies

```javascript
// Provider handles both sync and async dependencies
providerAPI.add({
    // Sync - resolved immediately
    "lodash": () => window._,
    
    // Async - returns a Promise
    "settingsService": () => fetch("/api/settings").then(r => r.json()),
    
    // Chained - depends on another dependency
    "modalManager": () => {
        const shared = provider.get("rcp-fe-lol-shared-components");
        return shared.getModalManager();
    }
});

// Wait for all async dependencies
providerAPI.add(deps).then(() => {
    // All dependencies ready
    initializePlugin();
});
```

## Dependency Resolution Flow

```
Plugin A needs "rcp-fe-lol-navigation"
         │
         ▼
provider.get("rcp-fe-lol-navigation")
         │
         ▼
Is it registered?
├── Yes → Return cached instance
└── No  → Check if plugin is loaded
          ├── Yes → Register and return
          └── No  → Trigger plugin load
                    │
                    ▼
                    Plugin B loads and registers
                    │
                    ▼
                    Return instance to Plugin A
```

## Error Handling

```javascript
function getProvider() {
    return provider || (
        console.error("Plugin provider not initialized. Plugin may not be loaded."),
        null
    );
}
```

If a plugin tries to get a dependency before initialization:
- `getProvider()` returns `null`
- Caller must handle `null` case
- Usually results in the plugin failing gracefully

## Inter-Plugin Communication

Plugins communicate exclusively through the provider:

```javascript
// Plugin A provides a service
providerAPI.add({
    "chatService": () => createChatService()
});

// Plugin B consumes it
const chatService = provider.get("chatService");
chatService.sendMessage("Hello!");
```

### Event-Based Communication

For loose coupling, plugins also use events:

```javascript
// Plugin A emits an event
document.dispatchEvent(new CustomEvent("rcp-fe-lol-settings-changed", {
    detail: { key: "volume", value: 0.8 }
}));

// Plugin B listens
document.addEventListener("rcp-fe-lol-settings-changed", (e) => {
    console.log("Setting changed:", e.detail.key, e.detail.value);
});
```

## Key Exports from Common Libs

The `rcp-fe-common-libs` plugin provides these core utilities:

| Export | Purpose |
|--------|---------|
| `DataBinding` | WebSocket reactive data system |
| `_` (Lodash) | Utility functions (with `noConflict`) |
| `R` (Ramda) | Functional programming utilities |
| `d3` | Data visualization |
| `gsap` | Animation (GreenSock) |
| `lottie` | After Effects animations |
| `Bluebird` | Promise library |
| `ErrorMonitor` | Error tracking |
| `DatadogRUM` | Real User Monitoring |
| `ShadowElement` | Base class for Web Components |
| `sanitizeHTML` | XSS protection |
| `WebGLHelper` | WebGL utilities |
