# rcp-fe-lol-typekit

!!! info "Infrastructure Plugin"
    **Font loading** — loads Adobe Typekit fonts based on region and locale.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-typekit` |
| **JS Size** | 5 KB |
| **CSS Size** | — |
| **Dependencies** | `rcp-fe-common-libs` |
| **Role** | Infrastructure |
| **WAD Size** | — |

## Purpose

Loads the appropriate fonts for the client based on the current region and locale. Uses Adobe Typekit/Fonts for the League of Legends font families.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-common-libs` | Core utilities, PublicApi class |

---

## Functions

### `loadStyles(region, locale)`

Loads the font CSS for the specified region and locale.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `region` | `string` | Yes | Region code (e.g., `"NA"`, `"EUW"`, `"KR"`) |
| `locale` | `string` | Yes | Locale code (e.g., `"en_US"`, `"de_DE"`, `"ko_KR"`) |

**Returns:** `void`

```javascript
loadStyles("NA", "en_US");
loadStyles("EUW", "de_DE");
loadStyles("KR", "ko_KR");
```

### `onStyleLoad()`

Callback that fires when fonts finish loading. Also acts as the 300ms timeout fallback.

**Returns:** `void`

```javascript
onStyleLoad();
// Called automatically after font load or 300ms timeout
```

---

## Properties

### `isLoaded`

Whether fonts have loaded.

| Property | Type | Description |
|----------|------|-------------|
| `isLoaded` | `boolean` | `true` if fonts have loaded |

```javascript
if (isLoaded) {
    console.log("Fonts are loaded");
}
```

### `isReady`

Whether fonts are ready to use (loaded or fallback applied).

| Property | Type | Description |
|----------|------|-------------|
| `isReady` | `boolean` | `true` if fonts are ready |

```javascript
if (isReady) {
    document.body.classList.add('fonts-ready');
}
```

### `waitForReady()`

Returns a Promise that resolves when fonts are ready.

**Returns:** `Promise` — Resolves when fonts are ready.

```javascript
waitForReady().then(() => {
    console.log("Fonts are ready to use");
    document.body.classList.add('fonts-loaded');
});
```

### `getPublicApi()`

Returns the public API object.

**Returns:** `PublicApi` — The public API instance.

```javascript
const api = getPublicApi();
```

### `setRegion(region)`

Sets the current region for font loading.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `region` | `string` | Yes | Region code |

**Returns:** `void`

```javascript
setRegion("NA");
```

### `setLocale(locale)`

Sets the current locale for font loading.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `locale` | `string` | Yes | Locale code |

**Returns:** `void`

```javascript
setLocale("en_US");
```

---

## CSS URL Pattern

```
/fe/lol-typekit/fonts/fonts.css?locale={region}-{locale}
```

### Examples

| Region | Locale | URL |
|--------|--------|-----|
| NA | en_US | `/fe/lol-typekit/fonts/fonts.css?locale=NA-en_US` |
| EUW | de_DE | `/fe/lol-typekit/fonts/fonts.css?locale=EUW-de_DE` |
| KR | ko_KR | `/fe/lol-typekit/fonts/fonts.css?locale=KR-ko_KR` |

---

## Font Families

| Font Family | CSS Variable | Usage |
|-------------|--------------|-------|
| `Beaufort for LOL` | `--font-display` | Display/headings |
| `Spiegel` | `--font-body` | Body text |

---

## Timeout Behavior

If fonts don't load within 300ms, the callback fires anyway with fallback fonts.

```javascript
// 300ms timeout for font loading fallback
setTimeout(this.onStyleLoad, 300);
```

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/region-locale` | Region/locale observation — tracks region/locale changes |
| `/riotclient` | Riot client data — Riot client metadata |

---

## Code Example

```javascript
// Load fonts for a region
loadStyles("NA", "en_US");

// Wait for fonts to be ready
waitForReady().then(() => {
    // Fonts loaded, safe to render text
    document.body.classList.add('fonts-loaded');
});

// Check if fonts are ready
if (isReady) {
    console.log("Fonts are ready");
}

// Set region and locale
setRegion("EUW");
setLocale("de_DE");
```
