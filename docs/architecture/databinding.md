# DataBinding System

The League client uses a custom **DataBinding** abstraction over WebSocket connections to provide reactive, real-time data from the local game client API.

## Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────┐
│   Plugin    │────▶│  DataBinding │────▶│  WebSocket      │
│  (Consumer) │     │  (Reactive)  │     │  (Persistent)   │
└─────────────┘     └─────────────┘     └────────┬────────┘
                                                 │
                                                 ▼
                                        ┌─────────────────┐
                                        │  Local Game     │
                                        │  Client API     │
                                        │  (localhost)    │
                                        └─────────────────┘
```

## How It Works

### 1. Creating a DataBinding

```javascript
// Connect to a game client endpoint
const binding = new DataBinding("/lol-summoner/current-summoner");

// The binding opens a WebSocket to the local client
// and subscribes to changes on that endpoint
```

### 2. Reactive Updates

```javascript
// Register a callback for data changes
binding.addObserver({
    onValueChanged: function(newValue, oldValue) {
        // Called whenever the data changes
        updateUI(newValue);
    }
});

// Initial data load
binding.getValue().then(data => {
    renderProfile(data);
});
```

### 3. Two-Way Binding

```javascript
// Read current value
const currentValue = await binding.getValue();

// Write new value (triggers update to all observers)
await binding.setValue({ volume: 0.8 });
```

## Common Endpoints

| Endpoint | Description | Data Type |
|----------|-------------|-----------|
| `/lol-platform-config` | Client configuration | Object |
| `/lol-summoner/current-summoner` | Current player data | Summoner |
| `/lol-client-config/v1/ready-state` | Client ready state | Boolean |
| `/lol-chat/v1/me` | Chat user profile | ChatUser |
| `/lol-gameflow/v1/gameflow-phase` | Current game state | Enum |
| `/lol-settings/v1/account` | Account settings | Object |
| `/lol-settings/v1/lol` | Game settings | Object |
| `/lol-profiles/v1/profiles/{summonerId}` | Player profile | Profile |

## DataBinding in Plugins

### Settings Plugin

```javascript
// Settings plugin binds to multiple endpoints
const platformConfig = new DataBinding("/lol-platform-config");
const clientConfig = new DataBinding("/lol-client-config");
const settings = new DataBinding("/lol-settings/v1/account");

// Observe changes
platformConfig.addObserver({
    onValueChanged: function(config) {
        // React to platform config changes
        updateRegionSettings(config.region);
    }
});
```

### Navigation Plugin

```javascript
// Navigation binds to gameflow for ready-check state
const gameflow = new DataBinding("/lol-gameflow/v1/gameflow-phase");

gameflow.addObserver({
    onValueChanged: function(phase) {
        switch(phase) {
            case "Matchmaking":
                showMatchmakingUI();
                break;
            case "InProgress":
                hideClientUI();
                break;
            case "None":
                showMainMenu();
                break;
        }
    }
});
```

### Profiles Plugin

```javascript
// Profile binds to summoner data
const summoner = new DataBinding("/lol-summoner/current-summoner");
const profile = new DataBinding("/lol-profiles/v1/profiles/" + summonerId);

// Two-way binding for privacy settings
privacyToggle.onChange(async (isPrivate) => {
    await profile.setValue({ privacy: isPrivate ? "private" : "public" });
});
```

## WebSocket Protocol

The DataBinding system uses a custom WebSocket protocol:

```
Client                          Server (Local Game Client)
  │                                   │
  │──── Connect ─────────────────────▶│
  │                                   │
  │──── Subscribe("/lol-summoner") ──▶│
  │                                   │
  │◀──── Data Response ──────────────│
  │                                   │
  │◀──── Update Event ───────────────│  (when data changes)
  │                                   │
  │──── Unsubscribe ────────────────▶│
  │                                   │
  │──── Disconnect ─────────────────▶│
```

## Error Handling

```javascript
const binding = new DataBinding("/lol-summoner/current-summoner");

binding.addObserver({
    onValueChanged: function(newValue, oldValue) {
        // Handle successful updates
    },
    onError: function(error) {
        console.error("DataBinding error:", error);
        // Handle connection errors, data parse errors, etc.
    }
});

// Retry logic is built into the DataBinding system
// It automatically reconnects if the WebSocket drops
```

## Performance Considerations

- **Debouncing**: DataBinding debounces rapid updates (e.g., slider movements)
- **Diffing**: Only triggers callbacks when data actually changes (deep equality)
- **Batching**: Multiple rapid changes are batched into a single update
- **Lazy Loading**: Data is only fetched when a binding is created

## Integration with Ember

DataBinding integrates with Ember's computed properties:

```javascript
// Ember component using DataBinding
const SettingsComponent = Ember.Component.extend({
    volume: Ember.computed('settings.volume', function() {
        return this.get('settings.volume') || 1.0;
    }),
    
    init() {
        this._super(...arguments);
        const binding = new DataBinding("/lol-settings/v1/account");
        binding.addObserver({
            onValueChanged: (data) => {
                this.set('settings', data);
            }
        });
    }
});
```
