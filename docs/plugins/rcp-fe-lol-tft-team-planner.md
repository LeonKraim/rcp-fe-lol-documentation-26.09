# rcp-fe-lol-tft-team-planner

!!! info "Feature Plugin"
    **TFT team planner** — Teamfight Tactics team composition planner.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-tft-team-planner` |
| **JS Size** | — (manifest only) |
| **CSS Size** | — |
| **Dependencies** | — |
| **Role** | Feature |
| **WAD Size** | 753 KB |

## Purpose

Provides the TFT team composition planner interface. Only the manifest was extracted — no JS/CSS bundle is present in the `FE_raw` folder.

## Manifest

```json
{
  "plugin": "rcp-fe-lol-tft-team-planner",
  "generatedAt": "2026-05-25T14:36:16.541Z",
  "wads": {
    "assets.wad": {
      "path": "C:\\Riot Games\\League of Legends\\Plugins\\rcp-fe-lol-tft-team-planner\\assets.wad",
      "size": 771264,
      "entries": 0,
      "files": []
    }
  }
}
```

## Notes

- Only manifest available (no JS bundle in FE_raw)
- Assets are packed in WAD format (753 KB)
- Likely contains TFT team planner UI components
- The JS bundle may be loaded differently or not yet extracted

## Likely Functionality

Based on the plugin name and TFT integration in other plugins:

| Feature | Description |
|---------|-------------|
| Team Composition | Build and save team comps |
| Champion Selection | Select TFT champions |
| Item Planning | Plan item builds |
| Synergy Display | Show trait synergies |
| Sharing | Share compositions with others |
