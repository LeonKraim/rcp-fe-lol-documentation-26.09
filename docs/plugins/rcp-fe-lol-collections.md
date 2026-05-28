# rcp-fe-lol-collections

!!! info "Feature Plugin"
    **Collections UI** — manages champions, skins, chromas, icons, wards, runes, emotes, and item sets.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-collections` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Translation Files** | 4 (main, item-sets, perks, emote-panel) |
| **Role** | Collections Management Interface |

## Purpose

Provides the client's collections interface where players can view and manage their champions, skins, chromas, summoner icons, ward skins, runes/perks, emotes, and custom item sets. Uses Web Components with Shadow DOM for encapsulation.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.ComponentFactory` | `Function` | Factory for Ember components |
| `deps.dataBinding` | `Object` | DataBinding instance |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.webComponents` | `Object` | Web Components registry |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## Custom Element Registration System

### `getVarFromCSS(sheetName, varName)`

Extracts CSS variable values from a stylesheet.

| Parameter | Type | Description |
|-----------|------|-------------|
| `sheetName` | `string` | Stylesheet name |
| `varName` | `string` | CSS variable name (without `--` prefix) |

**Returns:** `string` — CSS variable value

```javascript
const bgColor = getVarFromCSS('main', 'background-color');
// Returns: "#1a1a2e"
```

### `populateShadow(element, template, stylesheet)`

Populates a shadow DOM element with template and styles.

| Parameter | Type | Description |
|-----------|------|-------------|
| `element` | `Element` | Shadow DOM host element |
| `template` | `HTMLTemplateElement` | Template to clone |
| `stylesheet` | `CSSStyleSheet` | Stylesheet to adopt |

```javascript
const host = document.createElement('my-component');
const template = document.querySelector('#my-template');
const stylesheet = new CSSStyleSheet();
stylesheet.replaceSync(`:host { display: block; }`);

populateShadow(host, template, stylesheet);
```

### `registerCustomElement(element)`

Registers a custom element with the browser.

| Parameter | Type | Description |
|-----------|------|-------------|
| `element` | `Object` | Element definition with `tag`, `class`, etc. |

```javascript
registerCustomElement({
    tag: 'my-component',
    class: MyComponentElement
});
```

### `registerCustomElementV1(element)`

Registers a V1 custom element (v1 spec).

| Parameter | Type | Description |
|-----------|------|-------------|
| `element` | `Object` | V1 element definition |

## SubDoc Class

Document context management for shadow DOM:

```javascript
class SubDoc {
    /**
     * @param {Document} doc - Parent document
     */
    constructor(doc) { /* ... */ }

    /**
     * Create an element in the sub-document context.
     * @param {string} tag - Element tag name
     * @returns {Element}
     */
    createElement(tag) { /* ... */ }

    /**
     * Query for elements within the sub-document.
     * @param {string} selector - CSS selector
     * @returns {Element[]}
     */
    querySelectorAll(selector) { /* ... */ }
}
```

## Translation Files

### Main (trans.json)

| Category | Keys | Description |
|----------|------|-------------|
| Champion Grid | mastery tooltips, ownership, roles, sorting | Champion collection view |
| Sub-navigation | champions, chromas, icons, wards, finishers, masteries, runes, emotes, items, skins, spells | Navigation tabs |

### Item Sets (trans-item-sets.json)

| Category | Description |
|----------|-------------|
| Item set management | UI for creating/editing custom item sets |

### Perks (trans-perks.json)

| Category | Description |
|----------|-------------|
| Rune page management | UI for creating/editing rune pages |

### Emote Panel (trans-emote-panel.json)

| Category | Description |
|----------|-------------|
| Emote wheel | UI for configuring emote wheel slots |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-champions/v1/inventories/{summonerId}/champions` | Owned champions |
| `/lol-champions/v1/inventories/{summonerId}/skins` | Owned skins |
| `/lol-perks/v1/pages` | Rune pages |
| `/lol-perks/v1/currentpage` | Current rune page |
| `/lol-emotes/v1/emote-grid` | Available emotes |
| `/lol-item-sets/v1/item-sets` | Custom item sets |
| `/lol-icons/v1/icons` | Summoner icons |
| `/lol-ward-skins/v1/list` | Ward skins |

## Integration Points

### With Web Components

Uses `webComponents.ShadowElement` as base class:

```javascript
class MyElement extends webComponents.ShadowElement {
    constructor() {
        super();
        // Shadow DOM setup
    }
}
```

### With Ember

Creates Ember application for complex UI:

```javascript
emberApplicationFactory.setFactoryDefinition({
    Application: Ember.Application.extend({
        rootElement: '#collections-root'
    })
});
```

## Usage Example

```javascript
// Access collections data
const champions = await dataBinding.get("/lol-champions/v1/inventories/12345/champions");

// Get rune pages
const runePages = await dataBinding.get("/lol-perks/v1/pages");

// Create custom item set
await fetch("/lol-item-sets/v1/item-sets", {
    method: 'POST',
    body: JSON.stringify({
        title: "My Build",
        blocks: [{
            items: [{ id: 3031, count: 1 }]
        }]
    })
});

// Update emote wheel
await fetch("/lol-emotes/v1/emote-wheel", {
    method: 'PUT',
    body: JSON.stringify({
        slots: [emoteId1, emoteId2, emoteId3, emoteId4]
    })
});
```

## Notes

- Collections is lazy-loaded (on-demand)
- Uses Shadow DOM for style encapsulation
- Supports multiple collection categories
- Integrates with Web Components system
- Custom item sets are synced to server
