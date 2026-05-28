# rcp-fe-lol-highlights

!!! info "Feature Plugin"
    **Highlights UI** — manages game highlight clips, recording, and replay functionality.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-highlights` |
| **Type** | Feature |
| **Loading** | Non-lazy |
| **Aliases** | None |
| **Role** | Highlights Management Interface |

## Purpose

Provides the highlights system for recording, viewing, and managing game highlight clips. Integrates with the profile system to display highlights in a dedicated tab. Supports recording, replay, download, and deletion of highlight clips.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.dataBinding` | `Object` | DataBinding instance |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.profilesApi` | `Object` | Profile section registration |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## Profile Section Registration

Registers as a profile section in the client:

```javascript
profilesApi.mainSection().registerSection({
    id: "profile-main-highlights",
    title: tra.get("lol_highlights_profile_tab"),
    priority: "5",
    handler: {
        selected: () => {
            // Create and show highlights component
            const component = ComponentFactory.create({
                component: 'rcp-fe-lol-highlights',
                target: sectionElement
            });
        },
        deselected: () => {
            // Clean up component
            component.destroy();
        }
    }
});
```

### Registration Config

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | `"profile-main-highlights"` |
| `title` | `string` | Translated tab title |
| `priority` | `string` | `"5"` (display order) |
| `handler.selected` | `Function` | Called when tab is selected |
| `handler.deselected` | `Function` | Called when tab is deselected |

## DataBinding Integration

### Config Binding

```javascript
const config = await dataBinding.get("/lol-highlights/v1/config");
const isEnabled = config.isHighlightsEnabled;
```

### Highlights Enabled Check

```javascript
// Check if highlights feature is enabled
const config = await dataBinding.get("/lol-highlights/v1/config");
if (!config.isHighlightsEnabled) {
    // Hide highlights tab
    return;
}
```

## Button Images

| Asset | Path | Description |
|-------|------|-------------|
| Record | `images/record.png` | Record button |
| Replay | `images/replay.png` | Replay button |
| Watch | `images/watch.png` | Watch button |
| Download | `images/download.png` | Download button |
| Delete | `images/delete.png` | Delete button |
| Folder | `images/folder.png` | Open folder button |
| Edit | `images/edit.png` | Edit button |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-highlights/v1/config` | Highlights configuration |
| `/lol-highlights/v1/highlights` | List of highlights |
| `/lol-highlights/v1/highlights/{id}` | Specific highlight |
| `/lol-highlights/v1/recording` | Recording state |

## Ember Application Factory

```javascript
emberApplicationFactory.setFactoryDefinition({
    Application: Ember.Application.extend({
        rootElement: '#highlights-root'
    })
});
```

## Integration Points

### With rcp-fe-lol-profiles

Registers as a profile tab section.

### With rcp-fe-lol-match-history

Links highlights to specific matches.

### With rcp-fe-audio

Plays recording start/stop sounds.

## Usage Example

```javascript
// Check if highlights is enabled
const config = await dataBinding.get("/lol-highlights/v1/config");
if (config.isHighlightsEnabled) {
    // Get highlights list
    const highlights = await dataBinding.get("/lol-highlights/v1/highlights");
    
    // Start recording
    await fetch("/lol-highlights/v1/recording", {
        method: 'POST'
    });
    
    // Stop recording
    await fetch("/lol-highlights/v1/recording", {
        method: 'DELETE'
    });
    
    // Download a highlight
    await fetch(`/lol-highlights/v1/highlights/${id}/download`, {
        method: 'POST'
    });
    
    // Delete a highlight
    await fetch(`/lol-highlights/v1/highlights/${id}`, {
        method: 'DELETE'
    });
}
```

## Notes

- Highlights is non-lazy (loaded immediately)
- Feature-gated via config endpoint
- Registers as profile section
- Supports recording, replay, download, and deletion
- Integrates with profile system for display
