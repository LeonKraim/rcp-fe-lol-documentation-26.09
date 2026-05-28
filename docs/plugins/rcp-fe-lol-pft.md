# rcp-fe-lol-pft

!!! info "Feature Plugin"
    **Player Feedback Tool** — in-client surveys.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-pft` |
| **JS Size** | 17 KB |
| **CSS Size** | 4 KB |
| **Dependencies** | 3 plugins |
| **Role** | Feature |
| **WAD Size** | — |

## Purpose

Provides the Player Feedback Tool (PFT) for in-client surveys. Displays Likert-scale questions and collects player feedback.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-common-libs` | Core utilities |
| `rcp-fe-lol-l10n` | Localization |
| `rcp-fe-lol-uikit` | UI component library |

---

## SurveyManager Class

Manages the lifecycle of surveys in the client.

### Constructor

```javascript
new SurveyManager(layerManager)
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `layerManager` | `LayerManager` | Yes | Manages dialog/UI layers |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `_layerManager` | `LayerManager` | Layer manager instance |
| `_dialogFrame` | `HTMLDialogFrameElement \| null` | Current dialog frame element |
| `_surveyDOM` | `Element \| null` | Survey DOM element |
| `_removeSurvey` | `Function` | Bound function to remove survey |

### Methods

#### `_buildSurvey(surveyModel)`

Builds the survey DOM using ComponentFactory.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `surveyModel` | `object` | Yes | Survey model to build from |

**Returns:** The built DOM element.

```javascript
const surveyManager = new SurveyManager(layerManager);
const surveyDOM = surveyManager._buildSurvey(surveyModel);
```

#### `addSurvey(surveyModel)`

Adds a survey to the UI. Creates a dialog frame and appends to the layer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `surveyModel` | `object` | Yes | Survey model to display |

**Returns:** `void`

```javascript
surveyManager.addSurvey({
    id: "survey-123",
    type: "internal",
    title: "Feedback Survey",
    description: "Please rate your experience",
    questions: [
        {
            type: "likert",
            text: "How satisfied are you?"
        }
    ]
});
```

#### `_removeSurvey()`

Removes the current survey from the UI. No parameters. No return value.

```javascript
surveyManager._removeSurvey();
```

---

## Survey Model

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `id` | `string` | Yes | Unique survey identifier |
| `type` | `string` | Yes | Survey type: `"internal"` or `"external"` |
| `questions` | `array` | Yes | Array of question objects |
| `title` | `string` | No | Survey title |
| `description` | `string` | No | Survey description text |

---

## Likert Scale Keys

| Key | Description |
|-----|-------------|
| `pft_likert_agree` | Agree |
| `pft_likert_disagree` | Disagree |
| `pft_likert_neither` | Neither agree nor disagree |
| `pft_likert_strongly_agree` | Strongly agree |
| `pft_likert_strongly_disagree` | Strongly disagree |

## Validation Keys

| Key | Description |
|-----|-------------|
| `pft_submit_button` | Submit button text |
| `pft_survey_error_multiple_required` | Error message for required questions |

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/lol-pft` | PFT data — survey definitions and responses |
| `/lol-pft/trans` | PFT translations — localized survey text |

---

## Web Components

| Tag | Description |
|-----|-------------|
| `lol-uikit-dialog-frame` | Survey dialog frame — modal container for survey |
| `lol-uikit-flat-checkbox` | Checkbox input — checkbox form element |
| `lol-uikit-radio-input-option` | Radio option — radio button form element |

---

## Events

| Event | Purpose |
|-------|---------|
| `pft.event.survey.close` | Survey closed by user |
| `pft.event.survey.expand` | Survey expanded |
| `pft.event.survey.popout` | Survey popped out |
| `pft.event.survey.submit` | Survey submitted |
| `pft.event.survey.update` | Survey updated |
| `change` | Form value changed |
| `click` | Click interaction |
| `selected` | Option selected |

---

## Major Internal Modules

| Module | Purpose |
|--------|---------|
| Survey Builder | Builds survey DOM |
| Survey Manager | Manages survey lifecycle |
| Layer Manager | Dialog layer management |

---

## Code Example

```javascript
// Add a survey
const surveyManager = new SurveyManager(layerManager);

surveyManager.addSurvey({
    id: "survey-123",
    type: "internal",
    title: "Feedback Survey",
    description: "Please rate your experience",
    questions: [
        {
            type: "likert",
            text: "How satisfied are you?",
            options: [
                "pft_likert_strongly_agree",
                "pft_likert_agree",
                "pft_likert_neither",
                "pft_likert_disagree",
                "pft_likert_strongly_disagree"
            ]
        }
    ]
});

// Remove survey
surveyManager._removeSurvey();
```
