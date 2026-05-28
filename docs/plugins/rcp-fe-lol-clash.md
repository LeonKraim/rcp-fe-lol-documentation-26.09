# rcp-fe-lol-clash

!!! info "Feature Plugin"
    **Clash tournament UI** — handles team creation, tournament registration, brackets, and post-tournament rewards.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-clash` |
| **Type** | Feature |
| **Loading** | Non-lazy |
| **Aliases** | None |
| **Translation Keys** | 2034 |
| **Role** | Clash Tournament Interface |

## Purpose

Provides the complete Clash tournament experience including team roster management, tournament registration, bracket viewing, match history, and reward claiming. Clash is a team-based competitive tournament mode.

## Provider Pattern

### `init(registrar, deps)`

Standard provider initialization with dependency injection.

### `add(deps)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `deps.tra` | `Object` | Translation service |
| `deps.socket` | `Object` | WebSocket connection |
| `deps.dataBinding` | `Object` | DataBinding instance |
| `deps.UiKitPlugin` | `Object` | UI component library |

## Utils Class

Static utility methods used throughout the plugin:

```javascript
class Utils {
    /**
     * Safe translation lookup with fallback.
     * @param {Object} tra - Translation service
     * @param {string} key - Translation key
     * @param {string} fallback - Fallback text
     * @returns {string} Translated or fallback text
     */
    static getLocIfExists(tra, key, fallback) { /* ... */ }

    /**
     * Zero-pad a number to 2 digits.
     * @param {number} num - Number to pad
     * @returns {string} Zero-padded string
     */
    static padZeros(num) { /* ... */ }

    /**
     * Get current timestamp.
     * @returns {number} Current time in milliseconds
     */
    static getCurrentTime() { /* ... */ }

    /**
     * Clamp a value between min and max.
     * @param {number} val - Value to clamp
     * @param {number} min - Minimum value
     * @param {number} max - Maximum value
     * @returns {number} Clamped value
     */
    static clamp(val, min, max) { /* ... */ }

    /**
     * Clamp a value between 0 and 1.
     * @param {number} val - Value to clamp
     * @returns {number} Clamped value
     */
    static clamp01(val) { /* ... */ }

    /**
     * Linear interpolation between start and end.
     * @param {number} start - Start value
     * @param {number} end - End value
     * @param {number} t - Interpolation factor (0-1)
     * @returns {number} Interpolated value
     */
    static lerp(start, end, t) { /* ... */ }

    /**
     * Check if a number is valid (not NaN).
     * @param {number} num - Number to check
     * @returns {boolean} True if valid
     */
    static isNumberOk(num) { /* ... */ }

    /**
     * Wait for a DOM element to appear.
     * @param {Element} root - Root element to observe
     * @param {string} selector - CSS selector
     * @param {Object} options - MutationObserver options
     * @returns {Promise<Element>} The found element
     */
    static waitForElement(root, selector, options) { /* ... */ }

    /**
     * Wait for an Ember property to meet a condition.
     * @param {Object} obj - Ember object
     * @param {string} path - Property path
     * @param {Function} condition - Condition function
     * @returns {Promise<*>} Property value
     */
    static waitForEmber(obj, path, condition) { /* ... */ }
}
```

## Translation Keys

### Tournament Selection

| Key | Description |
|-----|-------------|
| `clash_select_tournament_header` | Tournament selection header |
| `clash_select_tournament_subheader` | Tournament selection subheader |

### Timer Formats

| Key | Description |
|-----|-------------|
| `clash_countdown_timer_format_ddhh` | Days + hours format |
| `clash_countdown_timer_format_hhmm` | Hours + minutes format |
| `clash_countdown_timer_format_mmss` | Minutes + seconds format |
| `clash_countdown_timer_format_ss` | Seconds only format |

### Position Labels

| Key | Description |
|-----|-------------|
| `clash_position_bot` | Bottom position |
| `clash_position_fill` | Fill position |
| `clash_position_jungle` | Jungle position |
| `clash_position_mid` | Mid position |
| `clash_position_support` | Support position |
| `clash_position_top` | Top position |
| `clash_position_none` | No position |

### Registration

| Key | Description |
|-----|-------------|
| `clash_register_btn` | Register button |
| `clash_register_btn_READY` | Ready to register |
| `clash_register_btn_FORCED_NOT_READY` | Not ready (forced) |
| `clash_register_btn_ticket_required` | Ticket required |

### Buyback

| Key | Description |
|-----|-------------|
| `clash_buyback_btn` | Buyback button |
| `clash_buyback_btn_READY` | Ready to buyback |
| `clash_buyback_btn_FORCED_NOT_READY` | Not ready (forced) |

### Roster States

| Key | Description |
|-----|-------------|
| `clash_roster_member_state_inviting` | Inviting state |
| `clash_roster_member_state_verify_sms` | SMS verification required |
| `clash_roster_member_state_PENDING` | Pending state |
| `clash_roster_member_state_NOT_READY` | Not ready |
| `clash_roster_member_state_READY` | Ready |
| `clash_roster_member_state_in_queue` | In queue |
| `clash_roster_member_state_waiting_for_phase` | Waiting for phase |

### Roster Tiers

| Key | Description |
|-----|-------------|
| `clash_roster_tier_name_1` | Tier 1 name |
| `clash_roster_tier_name_2` | Tier 2 name |
| `clash_roster_tier_name_3` | Tier 3 name |
| `clash_roster_tier_name_4` | Tier 4 name |

## Visual Assets

### Trophy Images

| Asset | Description |
|-------|-------------|
| `trophy-4.png` | 4-team tournament trophy |
| `trophy-8.png` | 8-team tournament trophy |
| `trophy-16.png` | 16-team tournament trophy |

### Reward Images

| Asset | Description |
|-------|-------------|
| `reward-banner.png` | Banner reward placeholder |
| `reward-flag.png` | Flag reward placeholder |
| `reward-frame.png` | Frame reward placeholder |

### Animation Videos

| Asset | Description |
|-------|-------------|
| `roster-entrance.webm` | Roster entrance animation |
| `roster-antemagic.webm` | Roster antemagic animation |
| `celebration.webm` | Victory celebration |
| `tier-change.webm` | Tier change animation |
| `prize-update.webm` | Prize update animation |
| `hub-loop.webm` | Hub background loop |

### Audio Assets

| Asset | Description |
|-------|-------------|
| `sfx-clash-*.ogg` | Various Clash sound effects |

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-clash/v1/tournaments` | Available tournaments |
| `/lol-clash/v1/roster/{id}` | Roster details |
| `/lol-clash/v1/player` | Player Clash data |
| `/lol-clash/v1/history` | Match history |
| `/lol-clash/v1/rewards` | Available rewards |

## Integration Points

### With rcp-fe-lol-navigation

Registers Clash as a navigation destination.

### With rcp-fe-lol-uikit

Uses modal manager for team management dialogs.

### With rcp-fe-lol-social

Integrates with friend list for team invites.

## Usage Example

```javascript
// Get available tournaments
const tournaments = await dataBinding.get("/lol-clash/v1/tournaments");

// Get player's rosters
const rosters = await dataBinding.get("/lol-clash/v1/player");

// Register for a tournament
await fetch("/lol-clash/v1/tournament/{id}/register", {
    method: 'POST',
    body: JSON.stringify({ rosterId: rosterId })
});

// Update roster position
await fetch("/lol-clash/v1/roster/{id}/position", {
    method: 'PUT',
    body: JSON.stringify({ position: "mid" })
});
```

## Notes

- Clash is non-lazy (loaded immediately)
- Supports 4, 8, and 16 team tournaments
- Requires SMS verification for registration
- Uses ticket currency for entry
- Team captains manage rosters
