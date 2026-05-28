# rcp-fe-plugin-runner

!!! warning "Core Infrastructure"
    **Plugin loader and bootstrapper** — the first plugin loaded; initializes the WebSocket, dependency graph, and loads all other plugins.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-plugin-runner` |
| **Type** | Core Infrastructure |
| **Loading** | Preloaded (loaded before all other plugins) |
| **Aliases** | None |
| **Role** | Bootstrap / Plugin Loader |

## Purpose

The plugin runner is the entry point for the entire frontend plugin system. It initializes the client window, establishes the WebSocket connection, loads the plugin dependency graph, and orchestrates the loading of all other plugins in the correct order.

## Plugin Loading Order

```
rcp-fe-plugin-runner (preloaded)
    ↓
Dependency Graph Loaded
    ↓
Non-lazy plugins loaded sequentially
    ↓
Lazy plugins loaded on-demand
```

## Classes

### `PluginRunner`

Main class that orchestrates client initialization.

```javascript
class PluginRunner {
    /**
     * @param {string} dependencyGraphUrl - URL to fetch the plugin dependency graph
     * @param {string} websocketUrl - WebSocket URL for client communication
     */
    constructor(dependencyGraphUrl, websocketUrl) {
        this.dependencyGraphUrl = dependencyGraphUrl;
        this.websocketUrl = websocketUrl;
    }

    /**
     * Main initialization sequence.
     * 1. Shows and sizes the client window
     * 2. Creates WebSocket connection
     * 3. Waits for socket ready
     * 4. Loads dependency graph
     * 5. Starts plugin loading
     */
    async init() { /* ... */ }

    /**
     * Sizes and centers the client window to 1280x720.
     * Calls RiotClient window management commands.
     */
    showWindow() { /* ... */ }
}
```

#### `init()` — Initialization Sequence

```javascript
async init() {
    // 1. Show and size window
    this.showWindow();
    
    // 2. Create WebSocket connection
    const socket = new CoreSocket(this.websocketUrl);
    
    // 3. Wait for socket ready
    await new Promise(resolve => socket.on('ready', resolve));
    
    // 4. Add socket to provider
    provider.add({ socket });
    
    // 5. Load dependency graph
    const depGraph = await DependencyGraph.load(this.dependencyGraphUrl);
    
    // 6. Create plugin loader and start
    const loader = new PluginLoader(socket, depGraph);
    await loader.start();
}
```

#### `showWindow()` — Window Management

Calls RiotClient commands to set up the client window:

```javascript
showWindow() {
    Window.ResizeTo(1280, 720);
    Window.CenterToScreen();
    Window.Show();
}
```

| Command | Description |
|---------|-------------|
| `Window.ResizeTo(1280, 720)` | Set window dimensions |
| `Window.CenterToScreen()` | Center window on screen |
| `Window.Show()` | Make window visible |

---

### `DependencyGraph`

Manages the plugin dependency graph and load ordering.

```javascript
class DependencyGraph {
    /**
     * Fetch and parse the dependency graph from a URL.
     * @param {string} url - URL to fetch graph JSON
     * @returns {Promise<DependencyGraph>}
     */
    static async load(url) { /* ... */ }

    /**
     * Set graph data and compute inverted dependencies.
     * @param {Object} graph - Raw dependency graph data
     */
    use(graph) { /* ... */ }

    /**
     * Get direct dependencies for a plugin.
     * @param {string} name - Plugin name
     * @returns {string[]} Direct dependencies
     */
    dependencies(name) { /* ... */ }

    /**
     * Get all transitive dependencies (recursive).
     * @param {string} name - Plugin name
     * @param {Set} visited - Visited plugins (for cycle detection)
     * @returns {string[]} All dependencies
     */
    recursiveDependencies(name, visited) { /* ... */ }

    /**
     * Get reverse dependencies (what depends on this plugin).
     * @param {string} name - Plugin name
     * @returns {string[]} Plugins that depend on this one
     */
    invertedDependencies(name) { /* ... */ }

    /**
     * Get plugins in topological load order.
     * @returns {string[]} Ordered plugin names
     */
    sequence() { /* ... */ }

    /**
     * Check if a plugin exists in the graph.
     * @param {string} name - Plugin name
     * @returns {boolean}
     */
    exists(name) { /* ... */ }

    /**
     * Get list of lazy-loaded plugins.
     * @returns {string[]} Lazy plugin names
     */
    lazy() { /* ... */ }

    /**
     * Check if a plugin is lazy-loaded.
     * @param {string} name - Plugin name
     * @returns {boolean}
     */
    isLazy(name) { /* ... */ }

    /**
     * Force plugins to not be lazy-loaded.
     * @param {...string} names - Plugin names to force load
     */
    unsetLazy(...names) { /* ... */ }
}
```

#### Dependency Graph Data Structure

```json
{
    "rcp-fe-plugin-runner": {
        "dependencies": []
    },
    "rcp-fe-common-libs": {
        "dependencies": ["rcp-fe-plugin-runner"]
    },
    "rcp-fe-ember-libs": {
        "dependencies": ["rcp-fe-common-libs"]
    },
    "rcp-fe-lol-settings": {
        "dependencies": [
            "rcp-fe-audio",
            "rcp-fe-common-libs",
            "rcp-fe-ember-libs",
            "rcp-fe-lol-l10n",
            "rcp-fe-lol-navigation",
            "rcp-fe-lol-shared-components",
            "rcp-fe-lol-uikit"
        ]
    }
}
```

---

### `PluginLoader`

Loads plugins in dependency order using the dependency graph.

```javascript
class PluginLoader {
    /**
     * @param {Object} socket - WebSocket connection
     * @param {DependencyGraph} dependencyGraph - Loaded dependency graph
     */
    constructor(socket, dependencyGraph) { /* ... */ }

    /**
     * Start loading plugins sequentially in dependency order.
     * Uses window.getPluginAnnounceEventName() for discovery.
     */
    async start() { /* ... */ }
}
```

#### Plugin Discovery

Plugins are discovered using the global event name function:

```javascript
const eventName = window.getPluginAnnounceEventName("rcp-fe-lol-settings");
// Returns: "rcp-fe-lol-settings-announce"
```

Each plugin announces itself by firing this event after loading.

## Initialization Flow

```mermaid
graph TD
    A[Plugin Runner Starts] --> B[showWindow]
    B --> C[Create CoreSocket]
    C --> D[Wait for Socket Ready]
    D --> E[Add Socket to Provider]
    E --> F[Load Dependency Graph]
    F --> G[Create PluginLoader]
    G --> H[Load Non-lazy Plugins]
    H --> I[Ready for Lazy Loading]
```

## Provider Pattern Integration

The plugin runner integrates with the provider system:

```javascript
// After socket is ready
provider.add({ socket: coreSocket });

// Other plugins can now access the socket
const socket = getProvider("rcp-fe-plugin-runner").socket;
```

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `WINDOW_WIDTH` | `1280` | Client window width |
| `WINDOW_HEIGHT` | `720` | Client window height |

## Error Handling

| Error | Cause | Recovery |
|-------|-------|----------|
| Socket connection failed | Network issue | Retry with backoff |
| Dependency graph load failed | Invalid URL or network | Fall back to hardcoded graph |
| Plugin load failed | Missing dependency | Skip plugin, log error |

## Usage Example

```javascript
// Plugin runner is automatically invoked at client startup
// No manual invocation needed

// Access after initialization
const pluginRunner = getProvider("rcp-fe-plugin-runner");
const depGraph = pluginRunner.dependencyGraph;

// Check if a plugin is lazy
const isLazy = depGraph.isLazy("rcp-fe-lol-store"); // true

// Force load a lazy plugin
depGraph.unsetLazy("rcp-fe-lol-store");

// Get load order
const order = depGraph.sequence();
console.log(order);
// ["rcp-fe-plugin-runner", "rcp-fe-common-libs", "rcp-fe-ember-libs", ...]
```

## Notes

- This plugin is loaded **before** all others (preloaded)
- The dependency graph is fetched from the client's HTTP server
- Window sizing happens before WebSocket connection
- Lazy plugins are only loaded when first accessed
- The plugin runner handles plugin failure gracefully (logs and continues)
