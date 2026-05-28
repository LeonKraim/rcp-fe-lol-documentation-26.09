# rcp-be-lol-game-data

!!! info "Backend Data Plugin"
    **Static game data provider** — serves champion icons, profile icons, ward skins, TFT data, and universe/lore data as JSON and image assets.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-be-lol-game-data` |
| **Type** | Backend (data-only, no JS bundle) |
| **Loading** | Non-lazy (loaded immediately) |
| **Aliases** | None |
| **Role** | Data Provider |

## Purpose

Provides static game data as JSON files and image assets. This plugin has no JavaScript — it purely serves data that other plugins consume via DataBinding or HTTP requests. Organized by region/locale with a `global/default` fallback.

## Directory Structure

```
rcp-be-lol-game-data/
├── global/
│   ├── default/           # Default locale data
│   │   ├── v1/            # API version directory
│   │   │   ├── champions.json
│   │   │   ├── profile-icons.json
│   │   │   └── ...
│   └── zh_tw/
│       └── v1/            # Traditional Chinese locale
├── na/
│   └── default/
│       └── v1/            # North America region
├── tencent/
│   └── default/
│       └── v1/            # Tencent (China) region
└── unknown/
    └── *.png              # Hash-named image assets (champion splashes, etc.)
```

## JSON Data Files

### Champion Data

| File | Description |
|------|-------------|
| `champions.json` | All champion definitions (id, name, key, title, tags, stats) |
| `champion-icons/{championId}.png` | Champion square icons |

### Profile Icons

| File | Description |
|------|-------------|
| `profile-icons.json` | All profile icon definitions |
| `profile-icons/{iconId}.jpg` | Profile icon images |

### Ward Skins

| File | Description |
|------|-------------|
| `ward-skins.json` | All ward skin definitions |
| `ward-skin-sets.json` | Ward skin set groupings |

### Universe / Lore Data

| File | Description |
|------|-------------|
| `universes.json` | Skin universe definitions containing: |
| | - `skinSet` IDs |
| | - Descriptions |
| | - Lore text |
| | - Associated champion data |

### TFT Data Files

| File | Description |
|------|-------------|
| `tfttraits.json` | TFT trait definitions (class/origin names, effects) |
| `tftsets.json` | TFT set definitions (which traits/champs are in each set) |
| `tftplaybooks.json` | TFT playbook data (recommended compositions) |
| `tftskilltree.json` | TFT skill tree progression data |
| `tftregionportals.json` | TFT region portal definitions |
| `tftuxtunables.json` | TFT UI configuration tunables |
| `tftpasswelcomedata.json` | TFT welcome pass data |
| `tftrotationalshopitemdata.json` | TFT rotational shop item data |
| `tfttrovesbanners.json` | TFT Troves banner definitions |
| `tfttrovesbannerrewards.json` | TFT Troves banner reward data |
| `tfttrovestablesnames.json` | TFT Troves table name data |
| `tftzoomskins.json` | TFT zoom skin definitions |

## Regional Variants

Data is organized by region with locale-specific overrides:

| Region | Path | Description |
|--------|------|-------------|
| `global/default` | Fallback for all regions | Default data |
| `global/zh_tw` | Traditional Chinese | Taiwan locale |
| `na/default` | North America | NA region data |
| `tencent/default` | Tencent | China region data |

**Resolution order:** Region-specific → Global locale → Global default

## Data Access Patterns

### Via DataBinding

Other plugins consume this data through DataBinding endpoints:

```javascript
// Get champion data
const champions = await dataBinding.get("/lol-game-data/v1/champions");

// Get profile icons
const icons = await dataBinding.get("/lol-game-data/v1/profile-icons");

// Get ward skins
const wards = await dataBinding.get("/lol-game-data/v1/ward-skins");
```

### Via HTTP

Data can also be accessed directly via the client's HTTP server:

```
GET /lol-game-data/v1/champions.json
GET /lol-game-data/v1/profile-icons.json
GET /lol-game-data/v1/ward-skins.json
```

## Image Asset Paths

| Asset Type | Path Pattern | Format |
|------------|--------------|--------|
| Champion icons | `/lol-game-data/assets/champion-icons/{id}.png` | PNG |
| Profile icons | `/lol-game-data/assets/profile-icons/{id}.jpg` | JPG |
| Ward skins | `/lol-game-data/assets/ward-skins/{id}.png` | PNG |
| Unknown assets | `/lol-game-data/assets/unknown/{hash}.png` | PNG |

## Usage Example

```javascript
// Access game data through provider
const gameDataPlugin = getProvider("rcp-be-lol-game-data");

// Load champion data
const championData = await fetch("/lol-game-data/v1/champions.json");
const champions = await championData.json();

// Find a specific champion
const ashe = champions.find(c => c.id === 103);
console.log(ashe.name); // "Ashe"

// Load profile icon
const iconUrl = "/lol-game-data/assets/profile-icons/1.png";
```

## Notes

- This plugin is **data-only** — no JavaScript logic
- All data is static and loaded at client startup
- Regional data overrides global defaults
- Image assets are served as static files
- The `unknown/` directory contains hashed filenames for assets that may be dynamically referenced
