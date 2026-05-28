# rcp-fe-audio

!!! info "Infrastructure Plugin"
    The **audio engine** — Web Audio API-based sound system with channel management, ducking, and playback strategies.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-audio` |
| **JS Size** | ~106 KB |
| **CSS Size** | — |
| **Dependencies** | `rcp-fe-common-libs` |
| **Role** | Infrastructure |
| **WAD Size** | — |

## Purpose

Provides the audio system for the League client. Uses the Web Audio API (not HTML5 Audio) for low-latency, high-quality sound with channel-based volume control, audio ducking, and configurable playback strategies.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-common-libs` | Core utilities |

## Key Exports / Public API

### Playback Control

#### `play(url, options)` → `void`

Play audio from a URL. Supports configurable channel assignment, volume, looping, and concurrency limits.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `url` | `string` | — | URL of the audio file to play |
| `options` | `object` | `{}` | Playback options |
| `options.channel` | `string` | `"sfx"` | Target audio channel name |
| `options.volume` | `number` | `1.0` | Playback volume (0–1) |
| `options.isLoop` | `boolean` | `false` | Whether to loop playback |
| `options.maxConcurrent` | `number` | `5` | Maximum concurrent instances of this sound |

**Returns:** `void`

```javascript
audio.play("/sounds/button-click.ogg", { channel: "sfx" });
audio.play("/music/menu-theme.ogg", { channel: "music", isLoop: true });
audio.play("/sounds/explosion.ogg", { channel: "sfx", volume: 0.8, maxConcurrent: 3 });
```

#### `pause()` → `void`

Pause the currently playing audio.

**Returns:** `void`

```javascript
audio.pause();
```

#### `stop()` → `void`

Stop the currently playing audio.

**Returns:** `void`

```javascript
audio.stop();
```

#### `crossfade(url, options, duration)` → `void`

Crossfade from current audio to new audio over a specified duration.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `url` | `string` | — | URL of the new audio to crossfade to |
| `options` | `object` | `{}` | Playback options (same as `play()`) |
| `options.channel` | `string` | `"music"` | Target channel |
| `options.volume` | `number` | `1.0` | Target volume (0–1) |
| `duration` | `number` | `1000` | Crossfade duration in milliseconds |

**Returns:** `void`

```javascript
audio.crossfade("/music/new-theme.ogg", { channel: "music" }, 2000);
```

#### `fadeIn(url, options, duration)` → `void`

Fade in audio from silence to target volume over a specified duration.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `url` | `string` | — | URL of the audio to fade in |
| `options` | `object` | `{}` | Playback options (same as `play()`) |
| `options.channel` | `string` | `"music"` | Target channel |
| `options.volume` | `number` | `1.0` | Target volume (0–1) |
| `duration` | `number` | `1000` | Fade-in duration in milliseconds |

**Returns:** `void`

```javascript
audio.fadeIn("/music/ambient.ogg", { channel: "music" }, 3000);
```

#### `fadeOut(duration)` → `void`

Fade out current audio from current volume to silence over a specified duration.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `duration` | `number` | `1000` | Fade-out duration in milliseconds |

**Returns:** `void`

```javascript
audio.fadeOut(1000);
```

### Channel Management

#### `createChannel(name, options)` → `AudioChannel`

Create a named audio channel with independent volume and mute controls.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | `string` | — | Channel name identifier |
| `options` | `object` | `{}` | Channel configuration |
| `options.volume` | `number` | `1.0` | Initial channel volume (0–1) |
| `options.muted` | `boolean` | `false` | Initial mute state |

**Returns:** `AudioChannel` — The created channel instance.

```javascript
const announcerChannel = audio.createChannel("announcer", { volume: 0.6 });
```

#### `setChannelVolume(name, volume)` → `void`

Set the volume for a specific audio channel.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Channel name |
| `volume` | `number` | Volume level (0–1) |

**Returns:** `void`

```javascript
audio.setChannelVolume("music", 0.5);
audio.setChannelVolume("sfx", 0.8);
audio.setChannelVolume("voice", 1.0);
```

#### `setChannelMuted(name, muted)` → `void`

Mute or unmute a specific audio channel.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Channel name |
| `muted` | `boolean` | `true` to mute, `false` to unmute |

**Returns:** `void`

```javascript
audio.setChannelMuted("music", true);
```

#### `getChannelNode(name)` → `GainNode`

Get the Web Audio API GainNode for a specific channel. Useful for advanced audio processing or connecting custom audio nodes.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Channel name |

**Returns:** `GainNode` — Web Audio API GainNode for the channel.

```javascript
const musicGain = audio.getChannelNode("music");
musicGain.gain.value = 0.5;
```

### Master Volume Control

#### `setMasterVolume(volume)` → `void`

Set the master volume for all audio output.

| Parameter | Type | Description |
|-----------|------|-------------|
| `volume` | `number` | Master volume level (0–1) |

**Returns:** `void`

```javascript
audio.setMasterVolume(0.8);
```

#### `setMasterMuted(muted)` → `void`

Mute or unmute the master audio output. Affects all channels.

| Parameter | Type | Description |
|-----------|------|-------------|
| `muted` | `boolean` | `true` to mute, `false` to unmute |

**Returns:** `void`

```javascript
audio.setMasterMuted(true);
```

#### `getMasterGainNode()` → `GainNode`

Get the master Web Audio API GainNode. Useful for advanced audio processing or connecting analyser nodes.

**Returns:** `GainNode` — Master GainNode.

```javascript
const masterGain = audio.getMasterGainNode();
const analyser = audio.getContext().createAnalyser();
masterGain.connect(analyser);
```

### Configuration

#### `setPlaybackStrategy(strategy)` → `void`

Set the audio playback strategy. Determines how audio files are loaded and played.

| Parameter | Type | Description |
|-----------|------|-------------|
| `strategy` | `string` | Playback strategy identifier |

**Returns:** `void`

```javascript
audio.setPlaybackStrategy("html5");
```

## AudioChannel Class

Represents an audio channel with independent volume and mute controls.

```javascript
class AudioChannel {
    /**
     * Create a sound on this channel.
     *
     * @param {string} url - URL of the audio file
     * @param {object} options - Sound options
     * @param {boolean} options.allowConcurrency - Allow multiple instances of this sound
     * @returns {Sound} Sound instance
     */
    createSound(url, options) { /* ... */ }

    /**
     * Channel volume level (0–1).
     * @type {number}
     */
    volume;

    /**
     * Channel mute state.
     * @type {boolean}
     */
    muted;
}
```

### `createSound(url, options)` → `Sound`

Create a sound on this channel.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `url` | `string` | — | URL of the audio file |
| `options` | `object` | `{}` | Sound options |
| `options.allowConcurrency` | `boolean` | `false` | Allow multiple simultaneous instances |

**Returns:** `Sound` — Sound instance on this channel.

```javascript
const channel = audio.getChannelNode("sfx");
const sound = channel.createSound("/sounds/click.ogg", { allowConcurrency: true });
sound.play();
```

## Sound Class

Represents an individual sound instance.

```javascript
class Sound {
    /** @returns {void} Start or resume playback */
    play() { /* ... */ }

    /** @returns {void} Pause playback */
    pause() { /* ... */ }

    /** @returns {void} Stop playback and reset position */
    stop() { /* ... */ }
}
```

| Method | Returns | Description |
|--------|---------|-------------|
| `play()` | `void` | Start or resume playback |
| `pause()` | `void` | Pause playback at current position |
| `stop()` | `void` | Stop playback and reset to beginning |

```javascript
const sound = channel.createSound("/sounds/notification.ogg");
sound.play();
sound.pause();
sound.stop();
```

## Audio Channels

| Channel | Purpose | Default Volume |
|---------|---------|----------------|
| `music` | Background music, lobby themes | `1.0` |
| `sfx` | Sound effects, UI interactions | `1.0` |
| `voice` | Voice lines, announcer | `1.0` |

```javascript
// Set individual channel volumes
audio.setChannelVolume("music", 0.4);
audio.setChannelVolume("sfx", 0.7);
audio.setChannelVolume("voice", 1.0);

// Mute specific channels
audio.setChannelMuted("music", true);
```

## Audio Ducking

Automatically reduces music volume when voice or sfx play. Configurable via ducking parameters.

| Property | Type | Description |
|----------|------|-------------|
| `duckAttackMilliseconds` | `number` | Fade-in time for ducking effect (ms) |
| `duckReleaseMilliseconds` | `number` | Fade-out time for ducking release (ms) |
| `duckThreshold` | `number` | Volume threshold to trigger ducking |
| `duckVolumePercent` | `number` | Volume reduction percentage during ducking |
| `duckProcessingInterval` | `number` | How often to check ducking conditions (ms) |

### Ducking Flow

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  Voice/SFX   │────▶│ Duck Threshold   │────▶│ Reduce Music Vol │
│  Playing     │     │ Exceeded?        │     │ by VolumePercent │
└──────────────┘     └──────────────────┘     └──────────────────┘
                             │                         │
                             │ No                      │ Yes
                             ▼                         ▼
                     ┌──────────────────┐     ┌──────────────────┐
                     │  Release Duck    │     │  Attack Duck     │
                     │  (Fade Back)     │     │  (Fade Down)     │
                     └──────────────────┘     └──────────────────┘
```

## Configuration Properties

| Property | Type | Description |
|----------|------|-------------|
| `defaultVolume` | `number` | Default volume level for new channels |
| `volume` | `number` | Current master volume |
| `analyserFftSize` | `number` | FFT size for audio analyser node |
| `concurrentSoundCullingStrategy` | `string` | Strategy for handling concurrent sound limits |
| `isLoop` | `boolean` | Whether current playback loops |
| `maxConcurrent` | `number` | Maximum concurrent sound instances |
| `playbackStrategy` | `string` | Current playback strategy |
| `gainNode` | `GainNode` | Web Audio API GainNode reference |

## Audio Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         AudioContext                                │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                      Master GainNode                         │   │
│  │                      (setMasterVolume)                       │   │
│  │                                                             │   │
│  │  ┌───────────────────────────────────────────────────────┐  │   │
│  │  │              Music Channel (GainNode)                  │  │   │
│  │  │              └─ Sound instances                        │  │   │
│  │  └───────────────────────────────────────────────────────┘  │   │
│  │                                                             │   │
│  │  ┌───────────────────────────────────────────────────────┐  │   │
│  │  │              SFX Channel (GainNode)                    │  │   │
│  │  │              └─ Sound instances                        │  │   │
│  │  └───────────────────────────────────────────────────────┘  │   │
│  │                                                             │   │
│  │  ┌───────────────────────────────────────────────────────┐  │   │
│  │  │              Voice Channel (GainNode)                  │  │   │
│  │  │              └─ Sound instances                        │  │   │
│  │  └───────────────────────────────────────────────────────┘  │   │
│  │                                                             │   │
│  │  ┌───────────────────────────────────────────────────────┐  │   │
│  │  │              Custom Channels...                        │  │   │
│  │  └───────────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### Node Connection Path

```
Sound Source ──▶ Channel GainNode ──▶ Master GainNode ──▶ AudioContext.destination
                  (per-channel)         (global volume)      (speakers)
```

## DataBinding Endpoints

| Endpoint | Purpose | Type |
|----------|---------|------|
| `/lol-settings/v1/local/lol-audio` | Audio settings persistence | Read/Write |

```javascript
// Access audio settings
const audioSettings = await db.get("/lol-settings/v1/local/lol-audio");

// Update audio settings
await db.set("/lol-settings/v1/local/lol-audio", {
    ...audioSettings,
    MusicVolume: 0.5,
    SfxVolume: 0.8
});
```

## Internal Modules

| Module | Purpose |
|--------|---------|
| AudioContext Manager | Creates and manages Web Audio API AudioContext |
| Channel System | Map-based named channels with individual gain |
| Master Gain Node | Central volume control with mute |
| Default Channels | Initializes music, sfx, voice channels |
| Channel Interaction | Cross-channel ducking logic |
| Audio Settings Observer | Watches `/lol-settings/v1/local/lol-audio` |
| MutationObserver | Toggles CSS class based on audio state |
| Playback Strategies | Different strategies for playing audio |
| Concurrent Sound Culling | Limits concurrent sound playback |

## Code Examples

### Basic Playback

```javascript
// Play a sound effect
audio.play("/sounds/button-click.ogg", { channel: "sfx" });

// Play background music with looping
audio.play("/music/menu-theme.ogg", { channel: "music", isLoop: true });
```

### Volume Control

```javascript
// Set master volume
audio.setMasterVolume(0.8);

// Set individual channel volumes
audio.setChannelVolume("music", 0.4);
audio.setChannelVolume("sfx", 0.7);
audio.setChannelVolume("voice", 1.0);

// Mute everything
audio.setMasterMuted(true);
```

### Crossfading

```javascript
// Crossfade to new music over 2 seconds
audio.crossfade("/music/new-theme.ogg", { channel: "music" }, 2000);
```

### Fade Effects

```javascript
// Fade in ambient music over 3 seconds
audio.fadeIn("/music/ambient.ogg", { channel: "music" }, 3000);

// Fade out all audio over 1 second
audio.fadeOut(1000);
```

### Custom Channels

```javascript
// Create a custom channel
const announcer = audio.createChannel("announcer", { volume: 0.6 });

// Play sound on custom channel
audio.play("/voice/announcer.ogg", { channel: "announcer" });
```

### Advanced: GainNode Access

```javascript
// Get master gain node for analyser
const masterGain = audio.getMasterGainNode();
const analyser = audio.getContext().createAnalyser();
masterGain.connect(analyser);

// Get channel gain node
const musicGain = audio.getChannelNode("music");
musicGain.gain.value = 0.5;
```
