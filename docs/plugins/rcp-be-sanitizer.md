# rcp-be-sanitizer

!!! info "Backend Data Plugin"
    **Text filtering provider** — serves word filters, whitelists, and character sanitization rules for chat and user input.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-be-sanitizer` |
| **Type** | Backend (data-only, no JS bundle) |
| **Loading** | Non-lazy (loaded immediately) |
| **Aliases** | None |
| **Role** | Data Provider |

## Purpose

Provides text filtering and sanitization data used to moderate chat messages, summoner names, and other user-generated content. Contains CSV filter lists, character mapping rules, and whitelists organized by language, country, and category.

## Directory Structure

```
rcp-be-sanitizer/
└── global/
    └── default/
        ├── 1.filter.language.{lang}.csv
        ├── 1.filter.country.{cc}.csv
        ├── 1.filter.category.{cat}.csv
        ├── 2.filter.csv
        ├── 3.filter.csv
        ├── 1.unfilter.csv
        ├── 1.unfilter.language.{lang}.csv
        ├── 1.unfilter.country.{cc}.csv
        ├── 1.whitelist.csv
        ├── 1.whitelist.language.{lang}.csv
        ├── punctuationchars.txt
        ├── projectedchars1337.txt
        ├── projectedchars.txt
        ├── breakingchars.txt
        └── variantaliases.txt
```

## Filter CSV Files

### Naming Convention

```
{priority}.filter.{scope}.{target}.csv
```

- **priority**: `1` (primary), `2` (secondary), `3` (tertiary)
- **scope**: `language`, `country`, `category`, or global (no scope)
- **target**: Language code, country code, or category name

### Language-Specific Filters

| File | Languages |
|------|-----------|
| `1.filter.language.de.csv` | German |
| `1.filter.language.en.csv` | English |
| `1.filter.language.es.csv` | Spanish |
| `1.filter.language.fr.csv` | French |
| `1.filter.language.it.csv` | Italian |
| `1.filter.language.ja.csv` | Japanese |
| `1.filter.language.ko.csv` | Korean |
| `1.filter.language.pl.csv` | Polish |
| `1.filter.language.pt.csv` | Portuguese |
| `1.filter.language.ro.csv` | Romanian |
| `1.filter.language.ru.csv` | Russian |
| `1.filter.language.tr.csv` | Turkish |
| `1.filter.language.cs.csv` | Czech |
| `1.filter.language.vn.csv` | Vietnamese |

### Country-Specific Filters

| File | Countries |
|------|-----------|
| `1.filter.country.br.csv` | Brazil |
| `1.filter.country.es.csv` | Spain |
| `1.filter.country.mx.csv` | Mexico |

### Category Filters

| File | Categories |
|------|------------|
| `1.filter.category.riot.csv` | Riot Games terms |
| `1.filter.category.garena.csv` | Garena region terms |

### Global Filters

| File | Description |
|------|-------------|
| `2.filter.csv` | Secondary global filter list |
| `2.filter.category.garena.csv` | Garena-specific secondary filter |
| `3.filter.csv` | Tertiary global filter list |

## Unfilter (Exception) Files

Unfilter files contain words that should NOT be filtered even if they match filter patterns:

| File | Description |
|------|-------------|
| `1.unfilter.csv` | Global unfilter exceptions |
| `1.unfilter.language.{lang}.csv` | Language-specific exceptions |
| `1.unfilter.country.{cc}.csv` | Country-specific exceptions |
| `1.unfilter.category.garena.csv` | Garena-specific exceptions |

## Whitelist Files

Whitelist files contain words that are always allowed:

| File | Description |
|------|-------------|
| `1.whitelist.csv` | Global whitelist |
| `1.whitelist.language.{lang}.csv` | Language-specific whitelists |

## Character Sanitization Files

### `punctuationchars.txt`

Defines punctuation characters that are treated as word boundaries or separators.

### `projectedchars1337.txt`

L33tspeak character mappings for detecting obfuscated profanity:

```
a -> 4, @
e -> 3
i -> 1, !
o -> 0
s -> 5, $
t -> 7
```

### `projectedchars.txt`

Character variant mappings for detecting bypass attempts:

```
a -> á, à, â, ä, å, ã
e -> é, è, ê, ë
i -> í, ì, î, ï
o -> ó, ò, ô, ö, õ
u -> ú, ù, û, ü
```

### `breakingchars.txt`

Characters that can be inserted between letters to break up words:

```
-, _, ., *, ~, `, ', ", spaces
```

### `variantaliases.txt`

Alternative character representations:

```
fullwidth_a -> ａ
cyrillic_a -> а
```

## Filter Priority System

Filters are applied in priority order:

1. **Priority 1** — Primary filters (language → country → category)
2. **Priority 2** — Secondary filters (global + category)
3. **Priority 3** — Tertiary filters (global)

**Resolution:** Unfilters and whitelists override filters at any priority.

## Data Access

### Via DataBinding

```javascript
// Get filter rules for current locale
const filters = await dataBinding.get("/lol-sanitizer/v1/filters");

// Get whitelist
const whitelist = await dataBinding.get("/lol-sanitizer/v1/whitelist");
```

### Via HTTP

```
GET /lol-sanitizer/v1/filters
GET /lol-sanitizer/v1/whitelist
GET /lol-sanitizer/v1/unfilters
```

## Usage Example

```javascript
// Sanitize user input
function sanitizeText(text, locale) {
    // Load filter data
    const filters = loadFilters(locale);
    const unfilters = loadUnfilters(locale);
    const whitelist = loadWhitelist(locale);
    
    // Apply character projections (l33tspeak, variants)
    const projected = projectCharacters(text);
    
    // Check against filters
    const words = projected.split(/\s+/);
    const filtered = words.map(word => {
        if (whitelist.includes(word)) return word;
        if (unfilters.includes(word)) return word;
        if (filters.some(f => f.test(word))) return "***";
        return word;
    });
    
    return filtered.join(" ");
}
```

## Integration

This data is consumed by:

- **Chat system** — Filters chat messages
- **Summoner name validation** — Validates new summoner names
- **Club tags** — Validates club/tag names
- **Custom game names** — Filters custom game lobby names

## Notes

- Filter lists are loaded at client startup
- Regional filters are applied based on the user's region and locale
- The filter system supports multiple character encodings
- L33tspeak and variant detection prevents common bypass techniques
