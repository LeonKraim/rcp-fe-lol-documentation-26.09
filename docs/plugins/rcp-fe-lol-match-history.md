# rcp-fe-lol-match-history

!!! info "Feature Plugin"
    **Match history UI** — displays match history, game details, and statistics for player profiles.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-match-history` |
| **Type** | Feature |
| **Loading** | Lazy |
| **Aliases** | None |
| **Role** | Match History Interface |

## Purpose

Provides the match history interface showing past games, detailed statistics, item builds, and champion performance. Integrates with the profile system to display match history in a dedicated tab.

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

## MatchHistoryApi Class

Public API for match history display:

```javascript
class MatchHistoryApi {
    /**
     * Display match summary for a champion.
     * @param {number} championId - Champion ID
     */
    displayMatchSummary(championId) { /* ... */ }

    /**
     * Hide match summary.
     * @param {number} championId - Champion ID
     */
    hideMatchSummary(championId) { /* ... */ }

    /**
     * Display detailed match information.
     * @param {Object} matchData - Match data object
     */
    displayMatchDetails(matchData) { /* ... */ }

    /**
     * Hide match details view.
     */
    hideMatchDetails() { /* ... */ }
}
```

### Sub-modules

| Module | Description |
|--------|-------------|
| `MatchSummaryApi` | Match summary display |
| `MatchDetailsApi` | Detailed match view |

## Translation Service

Creates translation service with overlays:

```javascript
const traService = tra()
    .overlay("/fe/lol-l10n/trans.json")
    .overlay("/fe/lol-match-history/trans.json");
```

## Image Assets

### Map Images

| Asset | Description |
|-------|-------------|
| `map11.png` | Summoner's Rift map |
| `map12.png` | Twisted Treeline map |
| `map21.png` | Howling Abyss map |

### Building Icons

| Asset | Description |
|-------|-------------|
| `tower-blue.png` | Blue team tower |
| `tower-red.png` | Red team tower |
| `inhibitor-blue.png` | Blue team inhibitor |
| `inhibitor-red.png` | Red team inhibitor |
| `nexus-blue.png` | Blue team nexus |
| `nexus-red.png` | Red team nexus |

### Role Icons

| Asset | Description |
|-------|-------------|
| `role-assassin.png` | Assassin role |
| `role-fighter.png` | Fighter role |
| `role-mage.png` | Mage role |
| `role-marksman.png` | Marksman role |
| `role-support.png` | Support role |
| `role-tank.png` | Tank role |

### Game State Icons

| Asset | Description |
|-------|-------------|
| `gold.png` | Gold earned |
| `kills.png` | Kills |
| `minions.png` | Minions killed |
| `herald.png` | Rift Herald |
| `vilemaw.png` | Vilemaw |
| `water.png` | Water dragon |
| `fire.png` | Fire dragon |

### TFT Assets

| Asset | Description |
|-------|-------------|
| `tft-piece-star-2.png` | 2-star TFT piece |
| `tft-piece-star-3.png` | 3-star TFT piece |

### Ranked Borders

| Asset | Description |
|-------|-------------|
| `border-silver.png` | Silver border |
| `border-gold.png` | Gold border |
| `border-unique.png` | Unique border |
| `border-threat.png` | Threat border |

### Subteam SVGs

| Asset | Description |
|-------|-------------|
| `subteam-wolf.svg` | Wolf subteam |
| `subteam-sentinel.svg` | Sentinel subteam |
| `subteam-scuttle.svg` | Scuttle subteam |
| `subteam-raptor.svg` | Raptor subteam |
| `subteam-poro.svg` | Poro subteam |
| `subteam-minion.svg` | Minion subteam |
| `subteam-krug.svg` | Krug subteam |
| `subteam-gromp.svg` | Gromp subteam |

## Audio Assets

| Asset | Description |
|-------|-------------|
| `sfx-grid-hover.ogg` | Grid hover sound |
| `sfx-grid-click.ogg` | Grid click sound |
| `sfx-generic-click.ogg` | Generic click sound |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-match-history/v1/products/lol/current` | Current match history |
| `/lol-match-history/v1/products/lol/{gameId}` | Specific match |
| `/lol-match-history/v1/products/tft/current` | TFT match history |

## Integration Points

### With rcp-fe-lol-profiles

Registers match history as a profile tab:

```javascript
profilesApi.mainSection().registerSection({
    id: "profile-main-match-history",
    title: tra.get("match_history_tab"),
    priority: "3"
});
```

## Usage Example

```javascript
// Access match history API
const matchHistoryApi = getProvider("rcp-fe-lol-match-history");

// Display match summary
matchHistoryApi.displayMatchSummary(championId);

// Display match details
matchHistoryApi.displayMatchDetails(matchData);

// Hide match details
matchHistoryApi.hideMatchDetails();
```

## Notes

- Match history is lazy-loaded (on-demand)
- Registers as profile section
- Supports LoL and TFT match history
- Includes detailed game statistics
- Integrates with profile system
