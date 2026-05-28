# rcp-fe-lol-leagues

!!! info "Feature Plugin"
    **Leagues/ranked UI** — displays ranked progression, league tiers, and promotion animations.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-leagues` |
| **Type** | Feature |
| **Loading** | Non-lazy |
| **Aliases** | None |
| **Role** | Ranked/Leagues Interface |

## Purpose

Provides the ranked leagues interface showing player rank, league points, division progression, promotion/relegation animations, and rank-specific visual effects. Includes celebration animations for each rank tier.

## Provider Pattern

### `init(registrar, deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `registrar` | `Object` | Plugin registrar |
| `deps.Ember` | `Object` | Ember.js framework |
| `deps.traService` | `Object` | Translation service |

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |

## Translation Service Wrapper

### `wrapTra(traService)`

Wraps the translation service with metadata handling:

```javascript
function wrapTra(traService) {
    return {
        /**
         * Change the current locale.
         * @param {string} localeId - Locale identifier
         */
        setLocale(localeId) { /* ... */ },

        /**
         * Format a string with parameters.
         * @param {string} str - Format string
         * @param {Object} params - Parameters to insert
         * @returns {string} Formatted string
         */
        formatString(str, params) { /* ... */ },

        /**
         * Date/time formatting.
         * @param {...*} args - Moment.js arguments
         * @returns {Object} Moment object
         */
        moment(...args) { /* ... */ },

        /**
         * Wait for translation readiness.
         * @returns {Promise<void>}
         */
        ready() { /* ... */ },

        /**
         * Get translation metadata.
         */
        metadata: {
            get region() { return traService.get("metadata.region"); },
            get locale() { return traService.get("metadata.locale"); }
        }
    };
}
```

## Ember Service Pattern

Uses Ember Service for state management:

```javascript
e.Service.extend({
    /**
     * Initialize service.
     */
    init() {
        this._super(...arguments);
        // Observe traService metadata changes
        this.traService.addObserver("metadata.region", this, this._onRegionChange);
        this.traService.addObserver("metadata.locale", this, this._onLocaleChange);
    },

    /**
     * Handle region change.
     */
    _onRegionChange() {
        const region = this.traService.get("metadata.region");
        // Update ranked data for new region
        this._updateRankedData(region);
    },

    /**
     * Handle locale change.
     */
    _onLocaleChange() {
        const locale = this.traService.get("metadata.locale");
        // Update translations
        this._updateTranslations(locale);
    }
});
```

## Audio Assets

| Asset | Description |
|-------|-------------|
| `celebration-bronze.ogg` | Bronze tier celebration |
| `celebration-silver.ogg` | Silver tier celebration |
| `celebration-gold.ogg` | Gold tier celebration |
| `celebration-gladiator.ogg` | Gladiator tier celebration |

## Animation Videos

| Asset | Description |
|-------|-------------|
| `celebration-bronze.webm` | Bronze promotion animation |
| `celebration-silver.webm` | Silver promotion animation |
| `celebration-gold.webm` | Gold promotion animation |
| `celebration-gladiator.webm` | Gladiator promotion animation |

## Image Assets

| Asset | Description |
|-------|-------------|
| `cherry-promotion-vignette.png` | Cherry promotion vignette |
| `memorial-rewards.png` | Memorial rewards image |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-ranked/v1/current-ranked-stats` | Current ranked stats |
| `/lol-ranked/v1/ranked-stats` | All ranked stats |
| `/lol-ranked/v1/league-history` | League history |
| `/lol-ranked/v1/promotion-progress` | Promotion series progress |

## Integration Points

### With rcp-fe-lol-navigation

Registers leagues as a navigation destination.

### With rcp-fe-audio

Plays celebration sounds for promotions:

```javascript
const channel = audioPlugin.getChannel("sfx-ui");
channel.play("celebration-gold");
```

### With rcp-fe-lol-profiles

Displays rank in profile summary.

## Usage Example

```javascript
// Get current ranked stats
const ranked = await dataBinding.get("/lol-ranked/v1/current-ranked-stats");

console.log(ranked.tier);      // "GOLD"
console.log(ranked.division);  // "II"
console.log(ranked.leaguePoints); // 45

// Get promotion progress
const promotion = await dataBinding.get("/lol-ranked/v1/promotion-progress");
if (promotion) {
    console.log(promotion.wins);   // 2
    console.log(promotion.losses); // 1
}
```

## Notes

- Leagues is non-lazy (loaded immediately)
- Uses Ember Service for state management
- Includes celebration animations per tier
- Supports region/locale changes
- Integrates with profile system
