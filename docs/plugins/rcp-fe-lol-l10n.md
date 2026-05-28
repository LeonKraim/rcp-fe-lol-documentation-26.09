# rcp-fe-lol-l10n

!!! info "Infrastructure Plugin"
    The **localization system** — handles all translations, number formatting, and locale-aware text.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-l10n` |
| **JS Size** | 484 KB |
| **CSS Size** | — |
| **Dependencies** | `rcp-fe-common-libs` |
| **Role** | Infrastructure |
| **WAD Size** | — |

## Purpose

Provides the translation overlay system (`tra`) used by all plugins for localized text. Includes Moment.js and Numeral.js for date/number formatting.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-common-libs` | Core utilities |

## Key Exports / Public API

| API | Type | Description |
|-----|------|-------------|
| `get(key)` | Function | Synchronous string lookup |
| `getAsync(key)` | Function | Async string lookup (returns Promise) |
| `exists(key)` | Function | Check if key exists |
| `existsAsync(key)` | Function | Async existence check |
| `ready()` | Function | Promise resolved when l10n loaded |
| `formatString(key, params)` | Function | Template interpolation with `{0}`, `{1}` |
| `numeral` | Object | Numeral.js instance for number formatting |
| `overlayPath` | String | Locale overlay path |
| `usePlaceholderFallback` | Boolean | Use placeholders in dev environments |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/region-locale` | Current locale/region |

## Internal Dependencies

| Library | Purpose |
|---------|---------|
| `moment` | Date/time formatting |
| `numeral` | Number formatting |
| `/fe/lol-l10n/moment-locale.js` | Custom moment locale files |
| `lol-l10n/locales.json` | Locale definitions |
| `/v1/system-settings/region_data` | Region data configuration |

## Localization Store

The core localization store is a hierarchical key-value system:

```javascript
class LocalizationStore {
    constructor(parent, overlayPath) {
        this.parent = parent;        // Parent store for fallback
        this.overlayPath = overlayPath; // Per-feature string overrides
        this.children = [];          // Child stores
        this.watchers = [];          // Change watchers
    }
    
    get(key) {
        // 1. Check overlay
        // 2. Check local store
        // 3. Fall back to parent
        // 4. Return placeholder if not found
    }
    
    getAsync(key) {
        return new Promise((resolve) => {
            resolve(this.get(key));
        });
    }
    
    exists(key) {
        return this.get(key) !== undefined;
    }
}
```

## Locale ID Format

```javascript
// Locale IDs follow the format: en_US, fr_FR, de_DE, etc.
const locale = "en_US";
const lang = locale.split("_")[0].toLowerCase(); // "en"
```

## Placeholder Fallback

In development environments (`data-env` attribute on `<body>`), missing keys return placeholders:

```html
<body data-env="dev">
    <!-- Missing keys show placeholder text -->
</body>
```

## Test Key

```javascript
// The sentinel key used to verify l10n is loaded
const TEST_KEY = "I_am_the_one_who_tests";
if (!l10n.exists(TEST_KEY)) {
    console.error("Localization not loaded!");
}
```

## Pluralization

Supports locale-aware plural forms:

```javascript
// English: singular, plural
l10n.get("champions.count", { count: 1 });  // "1 champion"
l10n.get("champions.count", { count: 5 });  // "5 champions"

// Some languages have more plural forms
// Arabic: zero, one, two, few, many, other
```

## Code Example

```javascript
// Basic translation
const text = tra.get("settings.audio.volume");

// Async translation
const text = await tra.getAsync("settings.audio.volume");

// String interpolation
const text = tra.formatString("player.level", [summoner.name, summoner.level]);
// "SummonerName is level 30"

// Number formatting
const gold = numeral(12345).format("0,0");
// "12,345"

// Date formatting
const date = moment().locale("en").format("LL");
// "May 28, 2026"
```
