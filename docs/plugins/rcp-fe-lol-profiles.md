# rcp-fe-lol-profiles

!!! info "Feature Plugin"
    **Summoner profiles** — profile modal, match history, challenges, and privacy settings.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-profiles` |
| **JS Size** | 480 KB |
| **CSS Size** | 116 KB |
| **Dependencies** | 10 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

Provides the summoner profile interface, including the profile modal, match history, challenges display, champion mastery, and profile privacy settings. Exports manager classes for challenges, match history, and privacy controls.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-ember-libs` | Ember.js framework |
| `rcp-fe-lol-l10n` | Localization |
| `rcp-fe-lol-lock-and-load` | Startup gating |
| `rcp-fe-lol-navigation` | Client navigation |
| `rcp-fe-lol-parties` | Party system |
| `rcp-fe-lol-shared-components` | Shared UI components |
| `rcp-fe-lol-skins-picker` | Skin selection |
| `rcp-fe-lol-uikit` | UI component library |

---

## Key Exports / Public API

### ChallengesManager

Manages the display and interaction of challenge collections within the profile modal.

```javascript
class ChallengesManager {
    /**
     * @param {Object} databinding - DataBinding instance for endpoint access
     * @param {Object} logger - Logging service instance
     */
    constructor(databinding, logger) { /* ... */ }

    /**
     * Initializes the challenges manager, loads challenge data from endpoints.
     *
     * @returns {Promise<void>}
     */
    async init() { /* ... */ }

    /**
     * Returns the list of challenge categories available for display.
     *
     * @returns {Object[]} Array of category objects with id, name, and tier info
     */
    getCategories() { /* ... */ }

    /**
     * Returns challenges filtered by category.
     *
     * @param {string} categoryId - The challenge category ID
     * @returns {Object[]} Array of challenge objects in the category
     */
    getChallengesByCategory(categoryId) { /* ... */ }

    /**
     * Returns the player's current challenge score.
     *
     * @returns {number} Total challenge points
     */
    getTotalScore() { /* ... */ }

    /**
     * Returns the highest tier achieved across all challenges.
     *
     * @returns {string} Tier name (e.g., "platinum", "diamond")
     */
    getHighestTier() { /* ... */ }
}
```

| Method | Returns | Description |
|--------|---------|-------------|
| `init()` | `Promise<void>` | Load challenge data from endpoints |
| `getCategories()` | `Object[]` | Get all challenge categories |
| `getChallengesByCategory(categoryId)` | `Object[]` | Get challenges in a category |
| `getTotalScore()` | `number` | Get total challenge points |
| `getHighestTier()` | `string` | Get highest achieved tier |

```javascript
import { ChallengesManager } from 'rcp-fe-lol-profiles';

const manager = new ChallengesManager(dataBinding, logger);
await manager.init();

const categories = manager.getCategories();
const score = manager.getTotalScore();
```

---

### MatchHistoryManager

Manages match history data loading and rendering within the profile modal.

```javascript
class MatchHistoryManager {
    /**
     * @param {Object} databinding - DataBinding instance for endpoint access
     * @param {Object} logger - Logging service instance
     */
    constructor(databinding, logger) { /* ... */ }

    /**
     * Initializes match history data for a specific summoner.
     *
     * @param {number} summonerId - The summoner ID to fetch match history for
     * @returns {Promise<void>}
     */
    async init(summonerId) { /* ... */ }

    /**
     * Returns the list of recent matches for the summoner.
     *
     * @returns {Object[]} Array of match objects with game data
     */
    getMatches() { /* ... */ }

    /**
     * Returns match history filtered by queue type.
     *
     * @param {number} queueId - The queue ID to filter by (e.g., 420 for Ranked Solo)
     * @returns {Object[]} Filtered array of match objects
     */
    getMatchesByQueue(queueId) { /* ... */ }

    /**
     * Returns summary statistics for the match history.
     *
     * @returns {Object} Summary with wins, losses, kills, deaths, assists
     */
    getSummary() { /* ... */ }

    /**
     * Loads the next page of match history data.
     *
     * @returns {Promise<void>}
     */
    async loadMore() { /* ... */ }
}
```

| Method | Returns | Description |
|--------|---------|-------------|
| `init(summonerId)` | `Promise<void>` | Load match history for summoner |
| `getMatches()` | `Object[]` | Get all recent matches |
| `getMatchesByQueue(queueId)` | `Object[]` | Get matches filtered by queue |
| `getSummary()` | `Object` | Get win/loss and KDA summary |
| `loadMore()` | `Promise<void>` | Load next page of matches |

```javascript
import { MatchHistoryManager } from 'rcp-fe-lol-profiles';

const manager = new MatchHistoryManager(dataBinding, logger);
await manager.init(summonerId);

const matches = manager.getMatches();
const rankedMatches = manager.getMatchesByQueue(420);
const summary = manager.getSummary();
console.log(summary); // { wins: 10, losses: 5, kills: 120, deaths: 80, assists: 200 }
```

---

### ProfilePrivacySetting

Controls profile privacy settings including match history visibility and ranked stats visibility.

```javascript
class ProfilePrivacySetting {
    /**
     * @param {Object} databinding - DataBinding instance for endpoint access
     * @param {Object} logger - Logging service instance
     */
    constructor(databinding, logger) { /* ... */ }

    /**
     * Returns the current privacy setting value.
     *
     * @returns {Promise<string>} Current privacy setting ("public" or "private")
     */
    async getSetting() { /* ... */ }

    /**
     * Updates the privacy setting value.
     *
     * @param {string} value - New privacy setting ("public" or "private")
     * @returns {Promise<void>}
     */
    async setSetting(value) { /* ... */ }

    /**
     * Returns whether the profile is currently visible to others.
     *
     * @returns {Promise<boolean>} True if profile is public
     */
    async isVisible() { /* ... */ }
}
```

| Method | Returns | Description |
|--------|---------|-------------|
| `getSetting()` | `Promise<string>` | Get current privacy setting |
| `setSetting(value)` | `Promise<void>` | Update privacy setting |
| `isVisible()` | `Promise<boolean>` | Check if profile is public |

```javascript
import { ProfilePrivacySetting } from 'rcp-fe-lol-profiles';

const privacy = new ProfilePrivacySetting(dataBinding, logger);

// Check current setting
const current = await privacy.getSetting();
console.log(current); // "public" or "private"

// Set to private
await privacy.setSetting("private");

// Check visibility
const isVisible = await privacy.isVisible();
console.log(isVisible); // false
```

---

### ProfilePrivacyEnabledState

Manages the enabled/disabled state of privacy controls. Tracks whether the user can modify privacy settings.

```javascript
class ProfilePrivacyEnabledState {
    /**
     * @param {Object} databinding - DataBinding instance for endpoint access
     * @param {Object} logger - Logging service instance
     */
    constructor(databinding, logger) { /* ... */ }

    /**
     * Returns whether privacy controls are enabled for this account.
     *
     * @returns {Promise<boolean>} True if privacy controls are enabled
     */
    async isEnabled() { /* ... */ }

    /**
     * Returns the list of privacy options available to the user.
     *
     * @returns {Promise<Object[]>} Array of privacy option objects
     */
    async getOptions() { /* ... */ }

    /**
     * Checks if the user is eligible for anonymous mode.
     *
     * @returns {Promise<boolean>} True if anonymous mode is available
     */
    async isAnonymousModeAvailable() { /* ... */ }
}
```

| Method | Returns | Description |
|--------|---------|-------------|
| `isEnabled()` | `Promise<boolean>` | Check if privacy controls are enabled |
| `getOptions()` | `Promise<Object[]>` | Get available privacy options |
| `isAnonymousModeAvailable()` | `Promise<boolean>` | Check anonymous mode eligibility |

```javascript
import { ProfilePrivacyEnabledState } from 'rcp-fe-lol-profiles';

const state = new ProfilePrivacyEnabledState(dataBinding, logger);

const enabled = await state.isEnabled();
const options = await state.getOptions();
const canAnon = await state.isAnonymousModeAvailable();
```

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-ranked/v1/current-ranked-stats` | Ranked stats |
| `/lol-seasons/v1/season/product` | Season data |
| `/lol-challenges` | Challenges data |
| `/lol-champion-mastery` | Champion mastery |
| `/lol-collections` | Collections data |
| `/lol-inventory` | Inventory data |
| `/lol-profiles` | Profile data |
| `/lol-banners` | Profile banners |
| `/lol-customizer-tokens` | Customizer tokens |
| `/lol-settings/v2/account` | Account settings |
| `/lol-notifications` | Notifications |
| `/lol-game-data/assets` | Game assets |

---

## Profile Tabs

| Tab | Description |
|-----|-------------|
| Overview | Summoner info, rank, mastery |
| Match History | Recent games |
| Challenges | Achievement challenges |
| Runes | Rune pages |

### Tab Navigation Flow

```
Profile Modal
├── Overview
│   ├── Summoner Info (name, level, icon)
│   ├── Ranked Stats (solo, flex)
│   ├── Champion Mastery (top 5)
│   └── Profile Banner
├── Match History
│   ├── Recent Games List
│   ├── Queue Filter
│   └── Match Details
├── Challenges
│   ├── Challenge Categories
│   ├── Challenge Grid
│   └── Score/Tier Display
└── Runes
    ├── Rune Pages
    └── Rune Editor
```

---

## Internal Modules

| Module | Purpose |
|--------|---------|
| Challenges Manager | Challenge collection display |
| Match History Manager | Match history initialization |
| Privacy Manager | Profile privacy controls |
| Banner Manager | Profile banner customization |
| Platform Config Listener | Config change observers |
| Modal Profile | Profile modal dialogs |

### Module Architecture

```
Profile Plugin
├── Challenges Manager
│   ├── Challenge data fetcher
│   ├── Category renderer
│   └── Tier display
├── Match History Manager
│   ├── Match data fetcher
│   ├── Queue filter
│   └── Summary calculator
├── Privacy Manager
│   ├── Privacy settings API
│   ├── Visibility checker
│   └── Anonymous mode handler
├── Banner Manager
│   ├── Banner data fetcher
│   ├── Banner renderer
│   └── Customization tokens
├── Platform Config Listener
│   ├── Config change watcher
│   └── Feature flag handler
└── Modal Profile
    ├── Dialog frame setup
    ├── Tab navigation
    └── Content rendering
```

---

## Web Components

| Tag | Description |
|-----|-------------|
| `lol-uikit-dialog-frame` | Profile modal frame |
| `lol-uikit-navigation-bar` | Profile tabs |
| `lol-uikit-navigation-item` | Tab items |
| `lol-uikit-section` | Content sections |
| `lol-uikit-section-controller` | Section visibility |
| `lol-uikit-tooltip` | Tooltips |

### `lol-uikit-dialog-frame`

Wraps the profile modal content with header, body, and footer slots.

```html
<lol-uikit-dialog-frame
    header="Summoner Profile"
    close-button
    bordered
    dismissable>
    <div slot="content">
        <!-- Profile content -->
    </div>
</lol-uikit-dialog-frame>
```

### `lol-uikit-navigation-bar`

Container for profile tab navigation.

```html
<lol-uikit-navigation-bar>
    <lol-uikit-navigation-item value="overview" selected>Overview</lol-uikit-navigation-item>
    <lol-uikit-navigation-item value="matchHistory">Match History</lol-uikit-navigation-item>
    <lol-uikit-navigation-item value="challenges">Challenges</lol-uikit-navigation-item>
    <lol-uikit-navigation-item value="runes">Runes</lol-uikit-navigation-item>
</lol-uikit-navigation-bar>
```

### `lol-uikit-navigation-item`

Individual tab item within the navigation bar.

| Attribute | Type | Description |
|-----------|------|-------------|
| `value` | `string` | Tab identifier |
| `selected` | `boolean` | Whether this tab is active |

### `lol-uikit-section`

Content section container within the profile modal.

```html
<lol-uikit-section data-section="overview">
    <!-- Overview content -->
</lol-uikit-section>
```

### `lol-uikit-section-controller`

Controls which section is visible based on the active tab.

```html
<lol-uikit-section-controller active-section="overview">
    <lol-uikit-section data-section="overview">Overview</lol-uikit-section>
    <lol-uikit-section data-section="matchHistory">Match History</lol-uikit-section>
</lol-uikit-section-controller>
```

### `lol-uikit-tooltip`

Tooltip element for displaying additional information on hover.

```html
<lol-uikit-tooltip>
    <div slot="content">Tooltip text</div>
</lol-uikit-tooltip>
```

---

## Events

| Event | Purpose |
|-------|---------|
| `close` | Modal closed |
| `deselected` | Tab deselected |
| `hide` | Panel hidden |
| `selected` | Tab selected |

| Event | Detail | Description |
|-------|--------|-------------|
| `close` | `{ summonerId }` | Fired when profile modal is closed |
| `selected` | `{ tab: string }` | Fired when a profile tab is selected |
| `deselected` | `{ tab: string }` | Fired when a profile tab is deselected |
| `hide` | `{ panel: string }` | Fired when a profile panel is hidden |

---

## Code Example

```javascript
import {
    ChallengesManager,
    MatchHistoryManager,
    ProfilePrivacySetting,
    ProfilePrivacyEnabledState
} from 'rcp-fe-lol-profiles';

// --- Challenges ---
const challengesManager = new ChallengesManager(dataBinding, logger);
await challengesManager.init();

const categories = challengesManager.getCategories();
const challenges = challengesManager.getChallengesByCategory(categories[0].id);
const score = challengesManager.getTotalScore();
const tier = challengesManager.getHighestTier();
console.log(`Score: ${score}, Tier: ${tier}`);

// --- Match History ---
const matchHistoryManager = new MatchHistoryManager(dataBinding, logger);
await matchHistoryManager.init(summonerId);

const matches = matchHistoryManager.getMatches();
const rankedMatches = matchHistoryManager.getMatchesByQueue(420);
const summary = matchHistoryManager.getSummary();
console.log(`${summary.wins}W ${summary.losses}L`);

// --- Privacy ---
const privacy = new ProfilePrivacySetting(dataBinding, logger);
await privacy.setSetting("private");

const isVisible = await privacy.isVisible();
console.log(`Profile visible: ${isVisible}`);

// --- Privacy State ---
const privacyState = new ProfilePrivacyEnabledState(dataBinding, logger);
const enabled = await privacyState.isEnabled();
const canAnon = await privacyState.isAnonymousModeAvailable();

// --- Open Profile Modal (DOM usage) ---
const profileModal = document.createElement('lol-uikit-dialog-frame');
profileModal.setAttribute('header', 'Summoner Profile');
profileModal.setAttribute('close-button', '');
profileModal.setAttribute('bordered', '');
profileModal.setAttribute('dismissable', '');

profileModal.innerHTML = `
    <div slot="content">
        <lol-uikit-navigation-bar>
            <lol-uikit-navigation-item value="overview" selected>Overview</lol-uikit-navigation-item>
            <lol-uikit-navigation-item value="matchHistory">Match History</lol-uikit-navigation-item>
            <lol-uikit-navigation-item value="challenges">Challenges</lol-uikit-navigation-item>
            <lol-uikit-navigation-item value="runes">Runes</lol-uikit-navigation-item>
        </lol-uikit-navigation-bar>
        <lol-uikit-section-controller active-section="overview">
            <lol-uikit-section data-section="overview">
                <!-- Summoner info, rank, mastery -->
            </lol-uikit-section>
            <lol-uikit-section data-section="matchHistory">
                <!-- Match history list -->
            </lol-uikit-section>
            <lol-uikit-section data-section="challenges">
                <!-- Challenge grid -->
            </lol-uikit-section>
            <lol-uikit-section data-section="runes">
                <!-- Rune pages -->
            </lol-uikit-section>
        </lol-uikit-section-controller>
    </div>
`;

document.body.appendChild(profileModal);

profileModal.addEventListener('dialog-close', () => {
    console.log('Profile modal closed');
});
```
