# rcp-be-lol-license-agreement

!!! info "Backend Data Plugin"
    **Legal text provider** — serves EULA and Terms of Use text files for all regions and locales.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-be-lol-license-agreement` |
| **Type** | Backend (data-only, no JS bundle) |
| **Loading** | Non-lazy (loaded immediately) |
| **Aliases** | None |
| **Role** | Data Provider |

## Purpose

Provides legal agreement text (Terms of Use and EULA) for all supported regions and locales. The text files are consumed by `rcp-fe-lol-settings` to display legal agreements during client startup and in the settings menu.

## Directory Structure

```
rcp-be-lol-license-agreement/
└── {region}/
    └── {locale}/
        ├── tou.txt    # Terms of Use
        └── eula.txt   # End User License Agreement (some regions only)
```

## Supported Regions

| Region Code | Region Name | Has EULA |
|-------------|-------------|----------|
| `br` | Brazil | Yes |
| `eune` | Europe Nordic & East | No |
| `euw` | Europe West | No |
| `jp` | Japan | No |
| `kr` | Korea | No |
| `la1` | Latin America North | No |
| `la2` | Latin America South | No |
| `na` | North America | No |
| `oc1` | Oceania | Yes |
| `pbe` | Public Beta Environment | No |
| `riot` | Riot Games | No |
| `ru` | Russia | Yes |
| `tr` | Turkey | No |

## Supported Locales

Each region supports multiple locales:

| Locale | Language |
|--------|----------|
| `en_us` | English (US) |
| `en_gb` | English (UK) |
| `en_au` | English (Australia) |
| `de_de` | German |
| `fr_fr` | French |
| `es_es` | Spanish (Spain) |
| `es_mx` | Spanish (Mexico) |
| `es_ar` | Spanish (Argentina) |
| `pt_br` | Portuguese (Brazil) |
| `ja_jp` | Japanese |
| `ko_kr` | Korean |
| `zh_cn` | Chinese (Simplified) |
| `zh_tw` | Chinese (Traditional) |
| `zh_my` | Chinese (Malaysia) |
| `vi_vn` | Vietnamese |
| `th_th` | Thai |
| `tr_tr` | Turkish |
| `ru_ru` | Russian |
| `pl_pl` | Polish |
| `hu_hu` | Hungarian |
| `cs_cz` | Czech |
| `el_gr` | Greek |
| `ro_ro` | Romanian |
| `it_it` | Italian |
| `ar_ae` | Arabic |
| `id_id` | Indonesian |

## File Formats

### Terms of Use (`tou.txt`)

Plain text file containing the Terms of Use agreement for the specific region/locale. Format:

```
Terms of Use

[Full legal text for the region]
...
```

### End User License Agreement (`eula.txt`)

Plain text file containing the EULA. Only present for regions that require a separate EULA:

- `br` (Brazil)
- `oc1` (Oceania)
- `ru` (Russia)

## Data Access

### Via DataBinding

```javascript
// Get Terms of Use for current region/locale
const tou = await dataBinding.get("/lol-license-agreement/v1/agreement");

// Get privacy policy
const privacy = await dataBinding.get("/lol-license-agreement/v1/privacy-policy");
```

### Via HTTP

```
GET /lol-license-agreement/v1/agreement
GET /lol-license-agreement/v1/privacy-policy
```

## Regional Resolution

The client resolves legal text using this priority:

1. **Region + Locale** — `{region}/{locale}/tou.txt` (e.g., `na/en_us/tou.txt`)
2. **Region + Default Locale** — `{region}/en_us/tou.txt`
3. **Global + Locale** — `global/{locale}/tou.txt`
4. **Global Default** — `global/en_us/tou.txt`

## Usage Example

```javascript
// Access license agreement data
const licensePlugin = getProvider("rcp-be-lol-license-agreement");

// Check if user has accepted agreements
const agreement = await dataBinding.get("/lol-license-agreement/v1/agreement");

if (!agreement) {
    // Show EULA acceptance dialog
    showModal("eula-dialog");
}
```

## Integration with Settings

The `rcp-fe-lol-settings` plugin uses this data to:

1. Display Terms of Use in the settings menu
2. Show EULA acceptance dialog on first login
3. Provide legal statement viewing in Settings > Legal Statements

## Notes

- Text files are plain text (no HTML formatting)
- Regional legal requirements vary — some regions require separate EULA
- All text is UTF-8 encoded
- The `pbe` region shares legal text with `na`
