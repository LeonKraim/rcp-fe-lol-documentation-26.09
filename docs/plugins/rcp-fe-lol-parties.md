# rcp-fe-lol-parties

!!! info "Feature Plugin"
    **Party/lobby system** — matchmaking, team composition, and TFT cosmetics.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-parties` |
| **JS Size** | 1,623 KB |
| **CSS Size** | 491 KB |
| **Dependencies** | 10 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

The second largest feature plugin. Manages the party/lobby system including matchmaking, champion select, game mode selection, and TFT-specific cosmetics.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects |
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-ember-libs` | Ember.js framework |
| `rcp-fe-lol-champion-statistics` | Champion play rates |
| `rcp-fe-lol-l10n` | Localization |
| `rcp-fe-lol-navigation` | Client navigation |
| `rcp-fe-lol-objectives` | Missions/objectives |
| `rcp-fe-lol-paw` | In-client purchases |
| `rcp-fe-lol-shared-components` | Shared UI components |
| `rcp-fe-lol-uikit` | UI component library |

## Key Exports / Public API

### PartyApi Class

The main export of the parties plugin. Provides methods for party management, lobby creation, and player invitations.

| Method | Signature | Description |
|--------|-----------|-------------|
| `constructor` | `() → PartyApi` | Create new PartyApi instance |
| `show` | `() → Promise<void>` | Show parties screen |
| `showParty` | `(force?: boolean) → Promise<void>` | Show party view, optionally forcing display |
| `showGameSelect` | `() → Promise<void>` | Show game mode selection |
| `showGameSelectPreselected` | `(queueId: number) → void` | Show game select with preselected queue |
| `showTrainingPracticeTool` | `() → Promise<void>` | Show practice tool selection |
| `getAvailableQueueIds` | `(category: string, gameType: string) → QueueId[]` | Get available queues for category |
| `hide` | `() → void` | Hide parties screen |
| `canInvitePlayer` | `(summonerId: number) → boolean` | Check if player can be invited by summoner ID |
| `canInvitePlayerByPuuid` | `(puuid: string) → boolean` | Check if player can be invited by PUUID |
| `invitePlayer` | `(summonerId: number, invitationMethod: string) → Promise` | Invite player to party |
| `invitePlayerDiscord` | `() → Promise` | Invite via Discord integration |
| `invitePlayerRiot` | `() → Promise` | Invite via Riot client |
| `subscribeCanInvite` | `(callback: Function) → Function` | Subscribe to invite eligibility changes, returns unsubscribe function |
| `unsubscribeCanInvite` | `(callback: Function) → void` | Unsubscribe from invite eligibility changes |
| `acceptGameInvite` | `(invitation: GameInvite) → Promise` | Accept a game invitation |
| `createLobby` | `(queueId: number) → Promise` | Create a lobby for specified queue |
| `leaveLobby` | `() → Promise` | Leave current lobby |
| `suppressNavigateHomeForNextPartyDestroy` | `() → void` | Suppress home navigation on next party destroy |
| `clearSuppressNavigateHome` | `() → void` | Clear navigation suppression |
| `navigateHomeIfPartyEndedInLobby` | `() → Promise<void>` | Navigate home if party ended while in lobby |
| `loadQueueEligibilitiesIfDirty` | `() → Promise<void>` | Load queue eligibilities if stale |

#### PartyApi Usage

```javascript
import { PartyApi } from 'rcp-fe-lol-parties';

const partyApi = new PartyApi();

// Show the parties screen
await partyApi.show();

// Create a Ranked Solo lobby (queue 420)
await partyApi.createLobby(420);

// Invite a player
await partyApi.invitePlayer(summonerId, 'riot');

// Subscribe to invite eligibility
const unsubscribe = partyApi.subscribeCanInvite((canInvite) => {
    console.log('Can invite players:', canInvite);
});

// Later: unsubscribe
unsubscribe();
```

### LobbiesObserver Class

Observes lobby lifecycle events and provides lobby management.

| Method | Signature | Description |
|--------|-----------|-------------|
| `constructor` | `(callbacks: LobbiesObserverCallbacks) → LobbiesObserver` | Create observer with lifecycle callbacks |
| `createLobby` | `(queueId: number) → Promise` | Create a new lobby |
| `leaveLobby` | `() → Promise` | Leave current lobby |
| `lastLobbyQueueId` | `() → Promise<number \| null>` | Get queue ID of last lobby |

#### LobbiesObserverCallbacks

| Callback | Signature | Description |
|----------|-----------|-------------|
| `currentPlayer` | `(player: Player) → void` | Called when current player data changes |
| `partyCreated` | `(party: Party) → void` | Called when party is created |
| `partyDestroyed` | `(party: Party) → void` | Called when party is destroyed |
| `partyKicked` | `(party: Party) → void` | Called when player is kicked from party |
| `partyTimeout` | `(party: Party) → void` | Called when party times out |
| `partyGameStartError` | `(error: Error) → void` | Called on game start error |
| `partyServiceShutdown` | `() → void` | Called when party service shuts down |
| `partyServiceUnavailable` | `() → void` | Called when party service is unavailable |

```javascript
const observer = new LobbiesObserver({
    currentPlayer: (player) => console.log('Current player:', player),
    partyCreated: (party) => console.log('Party created:', party),
    partyDestroyed: (party) => console.log('Party destroyed:', party),
    partyKicked: (party) => console.log('Kicked from party'),
    partyTimeout: (party) => console.log('Party timed out'),
    partyGameStartError: (err) => console.error('Game start error:', err),
    partyServiceShutdown: () => console.log('Party service shutdown'),
    partyServiceUnavailable: () => console.log('Party service unavailable')
});

// Create lobby
await observer.createLobby(420);

// Get last lobby queue ID
const lastQueueId = await observer.lastLobbyQueueId();
```

### GameflowObserver Class

Observes gameflow phase changes.

| Method | Signature | Description |
|--------|-----------|-------------|
| `constructor` | `(phaseChangedCallback: Function) → GameflowObserver` | Create observer with phase change callback |

```javascript
const gameflowObserver = new GameflowObserver((newPhase, oldPhase) => {
    console.log(`Phase changed: ${oldPhase} → ${newPhase}`);
});
```

### QueueEligibilityService

Ember Object that manages queue eligibility data and restrictions.

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `queues` | `Queue[]` | Available queues |
| `eligibilities` | `Eligibility[]` | Queue eligibilities |
| `validForSummonerIds` | `number[]` | Summoner IDs with valid eligibility |
| `validForPuuids` | `string[]` | PUUIDs with valid eligibility |
| `restrictions` | `Restriction[]` | All restrictions |
| `warnings` | `Warning[]` | All warnings |
| `lobbyRestrictionsDoNotExist` | `boolean` | True if no lobby restrictions |
| `lobbyRestrictionsExist` | `boolean` | True if lobby restrictions exist |
| `memberSummonerIds` | `number[]` | Member summoner IDs |
| `memberPuuids` | `string[]` | Member PUUIDs |
| `playerRestrictions` | `Restriction[]` | Player-level restrictions |
| `teamRestrictions` | `Restriction[]` | Team-level restrictions |

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `hasMinorRestriction` | `(restrictions: Restriction[]) → boolean` | Check if restrictions contain minor restrictions |
| `isTeamRestriction` | `(restriction: Restriction) → boolean` | Check if restriction is team-level |
| `isPlayerAndTeamRestriction` | `(restriction: Restriction) → boolean` | Check if restriction is both player and team level |
| `groupMissingTokenRestrictions` | `(restrictions: Restriction[]) → GroupedRestrictions` | Group restrictions by missing tokens |
| `fetchEligibilities` | `() → Promise` | Fetch fresh eligibility data |

```javascript
const eligibilityService = QueueEligibilityService.create();

// Fetch eligibilities
await eligibilityService.fetchEligibilities();

// Check restrictions
if (eligibilityService.lobbyRestrictionsExist) {
    console.log('Lobby restrictions:', eligibilityService.restrictions);
}

// Group missing token restrictions
const grouped = eligibilityService.groupMissingTokenRestrictions(
    eligibilityService.restrictions
);
```

### PartyEndedAlert

| Function | Signature | Description |
|----------|-----------|-------------|
| `alertPartyEnded` | `(bodyKey: string, okKey?: string) → void` | Show party ended alert dialog |

```javascript
alertPartyEnded('party-ended-body', 'party-ended-ok');
```

## Constants

| Constant | Type | Description |
|----------|------|-------------|
| `TUTORIAL_QUEUE_IDS` | `number[]` | Queue IDs for tutorial modes |
| `DEFAULT_QUEUE_ID` | `number` | Default queue ID (420 - Ranked Solo) |
| `DEFAULT_TFT_QUEUE_ID` | `number` | Default TFT queue ID |
| `TUTORIAL_TYPE_MAPS` | `Map` | Maps tutorial types to their configurations |
| `TRAINING_TYPES` | `TrainingType[]` | Available training types |
| `PRACTICE_TOOL_SELECT_TIMEOUTS` | `Timeouts` | Practice tool selection timeout values |
| `NPE_FIRST_TOUCH_QUEUE_SELECT_ID` | `number` | New player experience first queue selection ID |
| `CATEGORY_NAMES` | `CategoryNames` | Queue category display names |
| `DISMISS_TUTORIAL_WITH_ANY_BUTTON` | `boolean` | Whether any button dismisses tutorial |
| `ONE_PAGE_TUTORIAL_GAME_MODES` | `string[]` | Game modes with one-page tutorial |
| `ONE_PAGE_TUTORIAL_LONG_CARD_LAYOUT_GAME_MODES` | `string[]` | Game modes with long card tutorial layout |
| `LANDSCAPE_IMAGE_LAYOUT_GAME_MODES` | `string[]` | Game modes with landscape image layout |
| `TENCENT_MINOR_RESTRICTIONS` | `Restriction[]` | Tencent-specific minor restrictions |

## DataBinding Endpoints (296+)

### Lobby & Party (Core)

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-lobby/v2/lobby` | `GET/POST/DELETE` | Lobby management |
| `/lol-lobby/v2/lobby/members` | `GET` | Lobby members |
| `/lol-lobby/v2/lobby/members/*/title` | `PUT` | Set member title |
| `/lol-lobby/v2/lobby/members/*/position` | `PUT` | Set member position |
| `/lol-lobby/v2/lobby/members/*/champion` | `PUT` | Set member champion preference |
| `/lol-lobby/v2/lobby/members/*/ready` | `PUT` | Set member ready status |
| `/lol-lobby/v2/lobby/members/*/kick` | `POST` | Kick member |
| `/lol-lobby/v2/lobby/members/*/ban` | `POST` | Ban member |
| `/lol-lobby/v2/lobby/invitations` | `GET` | Lobby invitations |
| `/lol-lobby/v2/lobby/invitations` | `POST` | Send invitation |
| `/lol-lobby/v2/lobby/invitations/*/accept` | `POST` | Accept invitation |
| `/lol-lobby/v2/lobby/invitations/*/decline` | `POST` | Decline invitation |
| `/lol-lobby/v2/lobby/custom` | `GET` | Custom lobby settings |
| `/lol-lobby/v2/lobby/custom/bots` | `GET` | Custom game bots |
| `/lol-lobby/v2/lobby/timer` | `GET` | Lobby timer |

### Matchmaking

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-matchmaking/v1/search` | `GET/POST/DELETE` | Matchmaking search |
| `/lol-matchmaking/v1/search/state` | `GET` | Search state |
| `/lol-matchmaking/v1/search/estimated-time` | `GET` | Estimated wait time |
| `/lol-matchmaking/v1/search/errors` | `GET` | Search errors |
| `/lol-matchmaking/v1/ready-check` | `GET` | Ready check status |
| `/lol-matchmaking/v1/ready-check/accept` | `POST` | Accept ready check |
| `/lol-matchmaking/v1/ready-check/decline` | `POST` | Decline ready check |

### Gameflow

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-gameflow/v1/session` | `GET` | Game flow session |
| `/lol-gameflow/v1/gameflow-phase` | `GET` | Current phase |
| `/lol-gameflow/v1/lobby` | `GET` | Gameflow lobby |
| `/lol-gameflow/v1/matchflow` | `GET` | Match flow |
| `/lol-gameflow/v1/extra-ip` | `GET` | Extra IP info |
| `/lol-gameflow/v1/spectate` | `POST` | Spectate game |
| `/lol-gameflow/v1/tickets` | `GET` | Game tickets |

### Champion Select

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-champ-select/v1/session` | `GET` | Champ select session |
| `/lol-champ-select/v1/current-champion` | `GET` | Current champion |
| `/lol-champ-select/v1/pickable-skin-ids` | `GET` | Pickable skins |
| `/lol-champ-select/v1/bannable-champion-ids` | `GET` | Bannable champions |
| `/lol-champ-select/v1/pickable-champion-ids` | `GET` | Pickable champions |
| `/lol-champ-select/v1/ongoing-trade` | `GET` | Ongoing trade |
| `/lol-champ-select/v1/bench` | `GET` | ARAM bench |
| `/lol-champ-select/v1/timers` | `GET` | Select timers |
| `/lol-champ-select/v1/my-selection` | `GET` | My selection |
| `/lol-champ-select/v1/session/my-pick` | `POST` | Pick champion |
| `/lol-champ-select/v1/session/my-ban` | `POST` | Ban champion |
| `/lol-champ-select/v1/session/bench/swap` | `POST` | Bench swap (ARAM) |

### TFT Cosmetics

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-cosmetics/v1/favorites/tft/companions` | `GET` | Favorite TFT companions |
| `/lol-cosmetics/v1/favorites/tft/map-skins` | `GET` | Favorite TFT map skins |
| `/lol-cosmetics/v1/favorites/tft/pet` | `GET` | Favorite TFT pet |
| `/lol-cosmetics/v1/inventories/tft/companions` | `GET` | TFT companion inventory |
| `/lol-cosmetics/v1/inventories/tft/map-skins` | `GET` | TFT map skin inventory |
| `/lol-cosmetics/v1/inventories/tft/pet` | `GET` | TFT pet inventory |
| `/lol-cosmetics/v1/inventories/tft/emotes` | `GET` | TFT emote inventory |
| `/lol-cosmetics/v1/favorites/tft/emotes` | `GET` | Favorite TFT emotes |

### Queues & Eligibility

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-challenges/v1/available-queue-ids` | `GET` | Available queue IDs |
| `/lol-lobby/v2/lobby/queue-eligibility` | `GET` | Queue eligibility |
| `/lol-game-queues/v1/custom` | `GET` | Custom game queues |
| `/lol-game-queues/v1/queues` | `GET` | All game queues |

### Player & Inventory

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-champion-mastery/v1/local-player/champion-mastery` | `GET` | Champion mastery |
| `/lol-champion-mastery/v1/local-player/champion-mastery/scores` | `GET` | Mastery scores |
| `/lol-champions/v1/inventories` | `GET` | Champion inventories |
| `/lol-summoner/v1/current-summoner` | `GET` | Current summoner |
| `/lol-perks/v1/currentpage` | `GET` | Current rune page |
| `/lol-perks/v1/pages` | `GET` | All rune pages |
| `/lol-summoner-spells/v1/selected-spells` | `GET` | Selected summoner spells |

### Configuration

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-client-config/v3/client-config/lol` | `GET` | Client config |
| `/lol-client-config/v3/client-config/operational` | `GET` | Operational config |
| `/lol-chat/v1/is-discord-integration-enabled` | `GET` | Discord integration |
| `/lol-cap-missions` | `GET` | CAP missions |

### Pre-Game

| Endpoint | Type | Purpose |
|----------|------|---------|
| `/lol-pre-end-of-game/v1/currentGame` | `GET` | Pre-end-of-game data |
| `/lol-end-of-game/v1/tick` | `POST` | End of game tick |
| `/lol-end-of-game/v1/state` | `GET` | End of game state |
| `/lol-end-of-game/v1/report` | `POST` | Report player |
| `/lol-end-of-game/v1/reward-notify` | `GET` | Reward notification |

## Web Components

### Cosmetics Components

| Tag | Description |
|-----|-------------|
| `lol-parties-cosmetics-renderer` | Cosmetics display renderer |
| `lol-parties-cosmetics-panel` | Cosmetics selection panel |
| `lol-parties-cosmetics-picker` | Cosmetics picker dialog |
| `lol-parties-loadouts-purchase-dialog-content` | Purchase dialog content |

### Game Components

| Tag | Description |
|-----|-------------|
| `lol-parties-game-info-panel` | Game information panel |
| `lol-parties-game-invite` | Individual game invite card |
| `lol-parties-game-invites` | Game invites container |
| `lol-parties-game-search` | Matchmaking search UI |
| `lol-parties-game-select` | Game mode selection UI |
| `lol-parties-status-card` | Party status card |
| `lol-parties-series-button` | Series button (ranked) |
| `lol-parties-reward-celebration` | Reward celebration animation |

### Template Components

| Tag | Description |
|-----|-------------|
| `lol-parties-cosmetics-item` | Individual cosmetics item |
| `lol-parties-cosmetics-grid` | Cosmetics grid layout |
| `lol-parties-cosmetics-category` | Cosmetics category |
| `lol-parties-member-card` | Party member card |
| `lol-parties-lobby-card` | Lobby card display |
| `lol-parties-invite-modal` | Invite modal dialog |
| `lol-parties-game-mode-card` | Game mode card |
| `lol-parties-queue-card` | Queue card display |
| `lol-parties-restriction-tooltip` | Restriction tooltip |
| `lol-parties-tutorial-overlay` | Tutorial overlay |

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Party Manager | Core party/lobby management and state |
| Cosmetics Manager | TFT cosmetics management and display |
| Game Select | Game mode selection UI and queue filtering |
| Matchmaking | Matchmaking search management and status |
| Champ Select | Champion select integration and interactions |
| Discord Integration | Discord voice chat integration |
| Purchase Dialog | In-party cosmetics purchase flow |
| Reward Celebration | Post-game reward animations |
| Queue Eligibility | Queue eligibility checking and restrictions |
| Tutorial Manager | New player tutorial flow |
| Lobby Observer | Lobby lifecycle event observation |
| Gameflow Observer | Game phase change observation |

## Game Modes

| Mode | Queue ID | Description |
|------|----------|-------------|
| Ranked Solo/Duo | 420 | 5v5 ranked solo/duo |
| Ranked Flex | 440 | Flexible ranked |
| Normal Draft | 400 | Normal with draft pick |
| Normal Blind | 430 | Normal with blind pick |
| ARAM | 450 | All Random All Mid |
| TFT Normal | 1090 | Teamfight Tactics normal |
| TFT Ranked | 1100 | Teamfight Tactics ranked |
| TFT Hyper Roll | 1130 | TFT Hyper Roll |
| TFT Double Up | 1210 | TFT Double Up |
| Clash | Various | Tournament mode |
| Custom | Various | Custom games |
| Practice Tool | 1650 | Practice tool |
| Tutorial | Various | Tutorial modes |

## Events

| Event | Purpose |
|-------|---------|
| `animationend` | CSS animation complete |
| `click` | Click interaction |
| `closeinvitemodal` | Invite modal closed |
| `copy` | Copy action |
| `disableacceptbutton` | Accept button disabled |
| `enableacceptbutton` | Accept button enabled |
| `keydown` | Key press |
| `keyup` | Key release |
| `mousedown` | Mouse button down |
| `mouseup` | Mouse button up |
| `mouseenter` | Mouse enter element |
| `mouseleave` | Mouse leave element |
| `partycreated` | Party created event |
| `partydestroyed` | Party destroyed event |
| `lobbyjoined` | Lobby joined event |
| `lobbyleft` | Lobby left event |
| `matchmakingstarted` | Matchmaking started |
| `matchmakingcancelled` | Matchmaking cancelled |
| `readycheckstarted` | Ready check started |
| `readycheckpassed` | Ready check passed |
| `readycheckfailed` | Ready check failed |
| `gameinviteaccepted` | Game invite accepted |
| `gameinvitedeclined` | Game invite declined |
| `cosmeticschanged` | Cosmetics selection changed |

## Code Examples

### Create and Manage Lobby

```javascript
import { PartyApi } from 'rcp-fe-lol-parties';

const partyApi = new PartyApi();

// Create a Ranked Solo lobby
await partyApi.createLobby(420);

// Show the parties screen
await partyApi.show();

// Invite a player by summoner ID
await partyApi.invitePlayer(12345678, 'riot');

// Leave the lobby
await partyApi.leaveLobby();
```

### Access Lobby Data

```javascript
// Get lobby info
const lobby = await partiesPlugin.db.get("/lol-lobby/v2/lobby");

// Get lobby members
const members = await partiesPlugin.db.get("/lol-lobby/v2/lobby/members");

// Get lobby invitations
const invitations = await partiesPlugin.db.get("/lol-lobby/v2/lobby/invitations");
```

### Matchmaking

```javascript
// Start matchmaking
await partiesPlugin.db.set("/lol-matchmaking/v1/search", {
    queueId: 420
});

// Check search status
const search = await partiesPlugin.db.get("/lol-matchmaking/v1/search");

// Accept ready check
await partiesPlugin.db.set("/lol-matchmaking/v1/ready-check/accept", {});

// Cancel matchmaking
await partiesPlugin.db.delete("/lol-matchmaking/v1/search");
```

### Champion Select

```javascript
// Get champ select session
const session = await partiesPlugin.db.get("/lol-champ-select/v1/session");

// Pick a champion
await partiesPlugin.db.set("/lol-champ-select/v1/session/my-pick", {
    championId: 103 // Ahri
});

// Ban a champion
await partiesPlugin.db.set("/lol-champ-select/v1/session/my-ban", {
    championId: 55 // Katarina
});

// ARAM bench swap
await partiesPlugin.db.set("/lol-champ-select/v1/session/bench/swap", {
    championId: 103
});
```

### Queue Eligibility

```javascript
// Check if a queue is eligible
const eligibility = await partiesPlugin.db.get(
    "/lol-lobby/v2/lobby/queue-eligibility"
);

// Get available queues
const queues = await partiesPlugin.db.get("/lol-game-queues/v1/queues");

// Filter queues by category
const rankedQueues = queues.filter(q => q.category === 'ranked');
```

### TFT Cosmetics

```javascript
// Get TFT companion inventory
const companions = await partiesPlugin.db.get(
    "/lol-cosmetics/v1/inventories/tft/companions"
);

// Get favorite map skins
const favoriteSkins = await partiesPlugin.db.get(
    "/lol-cosmetics/v1/favorites/tft/map-skins"
);

// Set favorite companion
await partiesPlugin.db.set(
    "/lol-cosmetics/v1/favorites/tft/companions",
    { companionId: "companion_123" }
);
```

### Observer Pattern

```javascript
import { LobbiesObserver, GameflowObserver } from 'rcp-fe-lol-parties';

// Observe lobby lifecycle
const lobbiesObserver = new LobbiesObserver({
    currentPlayer: (player) => {
        console.log('Player loaded:', player.displayName);
    },
    partyCreated: (party) => {
        console.log('Party created with', party.members.length, 'members');
    },
    partyDestroyed: (party) => {
        console.log('Party destroyed');
    },
    partyKicked: (party) => {
        console.log('You were kicked from the party');
    },
    partyTimeout: (party) => {
        console.log('Party timed out');
    },
    partyGameStartError: (error) => {
        console.error('Failed to start game:', error);
    },
    partyServiceShutdown: () => {
        console.log('Party service is shutting down');
    },
    partyServiceUnavailable: () => {
        console.log('Party service is unavailable');
    }
});

// Observe gameflow changes
const gameflowObserver = new GameflowObserver((newPhase, oldPhase) => {
    switch (newPhase) {
        case 'Lobby':
            console.log('In lobby');
            break;
        case 'Matchmaking':
            console.log('Searching for match');
            break;
        case 'ReadyCheck':
            console.log('Ready check');
            break;
        case 'ChampSelect':
            console.log('Champion select');
            break;
        case 'InProgress':
            console.log('Game in progress');
            break;
        case 'EndOfGame':
            console.log('Game ended');
            break;
    }
});
```
