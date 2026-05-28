# rcp-fe-lol-static-assets

!!! info "Backend Data Plugin"
    **Static asset provider** — serves allowed character sets and other static assets per locale.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-static-assets` |
| **Type** | Backend (data-only, no JS bundle) |
| **Loading** | Non-lazy |
| **Aliases** | None |
| **Role** | Data Provider |

## Purpose

Provides static assets including allowed character sets for text input validation. Each locale has its own set of allowed characters for summoner names, club tags, and other user-generated content.

## Directory Structure

```
rcp-fe-lol-static-assets/
└── global/
    └── {locale}/
        └── allowedcharacters.txt
```

## Allowed Character Files

### Supported Locales

| Locale | Language |
|--------|----------|
| `cs_cz` | Czech |
| `de_de` | German |
| `el_gr` | Greek |
| `en_us` | English (US) |
| `es_ar` | Spanish (Argentina) |
| `es_es` | Spanish (Spain) |
| `es_mx` | Spanish (Mexico) |
| `fr_fr` | French |
| `hu_hu` | Hungarian |
| `it_it` | Italian |
| `ja_jp` | Japanese |
| `ko_kr` | Korean |
| `pl_pl` | Polish |
| `pt_br` | Portuguese (Brazil) |
| `ru_ru` | Russian |
| `vn_vn` | Vietnamese |
| `zh_cn` | Chinese (Simplified) |
| `zh_my` | Chinese (Malaysia) |
| `zh_tw` | Chinese (Traditional) |

### File Format

Plain text file containing one character per line or character ranges:

```
A
B
C
...
Z
a
b
c
...
z
0
1
2
...
9
```

### Usage in Validation

```javascript
// Load allowed characters for locale
const response = await fetch(`/lol-static-assets/assets/global/${locale}/allowedcharacters.txt`);
const allowedChars = await response.text();

// Validate input
function isCharAllowed(char, allowedChars) {
    return allowedChars.includes(char);
}
```

## Other Static Assets

The plugin also serves hash-named binary assets:

| Type | Format | Description |
|------|--------|-------------|
| PNG | Image | Various static images |
| SVG | Vector | Vector graphics |
| JPG | Image | JPEG images |
| OGG | Audio | Audio files |
| WEBM | Video | Video files |

## Data Access

### Via HTTP

```
GET /lol-static-assets/assets/global/{locale}/allowedcharacters.txt
GET /lol-static-assets/assets/{hash}.png
GET /lol-static-assets/assets/{hash}.svg
```

## Integration

This data is consumed by:

- **Summoner name validation** — Checks if characters are allowed
- **Club tag validation** — Validates club tag characters
- **Chat input** — Filters disallowed characters
- **Custom game names** — Validates lobby names

## Usage Example

```javascript
// Validate summoner name
async function validateSummonerName(name, locale) {
    const response = await fetch(
        `/lol-static-assets/assets/global/${locale}/allowedcharacters.txt`
    );
    const allowedChars = await response.text();
    
    for (const char of name) {
        if (!allowedChars.includes(char)) {
            return { valid: false, invalidChar: char };
        }
    }
    
    return { valid: true };
}
```

## Notes

- Static assets plugin is non-lazy (loaded immediately)
- Allowed characters are locale-specific
- Hash-named assets are served as static files
- Used for input validation across the client
