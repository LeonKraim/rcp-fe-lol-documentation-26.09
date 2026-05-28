# rcp-fe-lol-champion-statistics

!!! info "Data Plugin"
    **Champion play rate data** — static data module for champion statistics.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-champion-statistics` |
| **JS Size** | 4 KB |
| **CSS Size** | — |
| **Dependencies** | none |
| **Role** | Data |
| **WAD Size** | — |

## Purpose

Pure data module containing champion play rate statistics. Used by the parties plugin for champion recommendations.

## Dependencies

None — standalone data module.

---

## Functions

### `getPlayRates()`

Returns play rate data for all champions across all positions.

**Returns:** `Object` — A map of champion IDs to position play rates.

```javascript
const playRates = getPlayRates();
console.log(playRates[1]);
// Output: { "BOTTOM": 0.01, "JUNGLE": 0.02, "MIDDLE": 0.15, "SUPPORT": 0.08, "TOP": 0.03 }
```

### `getPreferredPosition(championId)`

Returns the position with the highest play rate for a champion.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `championId` | `number` | Yes | The champion ID to query |

**Returns:** `string` — One of `"BOTTOM"`, `"JUNGLE"`, `"MIDDLE"`, `"SUPPORT"`, `"TOP"`.

```javascript
const position = getPreferredPosition(1);
console.log(position);  // "MIDDLE"
```

### `getPositions(championId)`

Returns all positions for a champion, sorted by play rate (highest first).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `championId` | `number` | Yes | The champion ID to query |

**Returns:** `string[]` — Array of position strings, sorted by play rate descending.

```javascript
const positions = getPositions(1);
console.log(positions);  // ["MIDDLE", "SUPPORT", "TOP", "JUNGLE", "BOTTOM"]
```

---

## Data Structure

```javascript
{
    "championId": {
        "BOTTOM": number,  // 0-1 play rate
        "JUNGLE": number,  // 0-1 play rate
        "MIDDLE": number,  // 0-1 play rate
        "SUPPORT": number, // 0-1 play rate
        "TOP": number      // 0-1 play rate
    }
}
```

### Position Enum

| Position | Description |
|----------|-------------|
| `BOTTOM` | Bot lane (ADC) |
| `JUNGLE` | Jungle |
| `MIDDLE` | Mid lane |
| `SUPPORT` | Support |
| `TOP` | Top lane |

### Champion ID Range

Champion IDs range from **1** to **950**.

### Data Coverage

Contains play rate data for **172 champions** across **5 positions**.

---

## Data Example

```javascript
{
    "1": {  // Annie
        "BOTTOM": 0.01,
        "JUNGLE": 0.02,
        "MIDDLE": 0.15,
        "SUPPORT": 0.08,
        "TOP": 0.03
    },
    "2": {  // Olaf
        "BOTTOM": 0.00,
        "JUNGLE": 0.12,
        "MIDDLE": 0.01,
        "SUPPORT": 0.00,
        "TOP": 0.10
    }
    // ... 170 more champions
}
```

---

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Play Rate Data | JSON blob of champion play rates |
| Position Calculator | Determines preferred positions |
| Sorting Logic | Sorts positions by play rate |

---

## Code Example

```javascript
// Get play rates for a champion
const playRates = getPlayRates();
console.log(playRates[1]);  // Annie's play rates

// Get preferred position
const position = getPreferredPosition(1);
console.log(position);  // "MIDDLE"

// Get all positions sorted by play rate
const positions = getPositions(1);
console.log(positions);  // ["MIDDLE", "SUPPORT", "TOP", "JUNGLE", "BOTTOM"]
```

## Usage in Parties Plugin

```javascript
// Parties plugin uses this for champion recommendations
const recommended = getPreferredPosition(selectedChampion);
// Suggests champions for the selected position
```
