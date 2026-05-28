# Web Components & Shadow DOM

The League client uses **Web Components v1** with Shadow DOM for encapsulated, reusable UI elements.

## Architecture

```
┌─────────────────────────────────────────────┐
│              Custom Element                  │
│  ┌─────────────────────────────────────┐    │
│  │         Shadow DOM                   │    │
│  │  ┌─────────────────────────────┐    │    │
│  │  │     Internal HTML Template   │    │    │
│  │  └─────────────────────────────┘    │    │
│  │  ┌─────────────────────────────┐    │    │
│  │  │     Scoped CSS Styles        │    │    │
│  │  └─────────────────────────────┘    │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  Public API: attributes, properties,        │
│  methods, events                            │
└─────────────────────────────────────────────┘
```

## Base Class: ShadowElement

All custom elements extend `ShadowElement`, a custom base class provided by `rcp-fe-common-libs`:

```javascript
// From rcp-fe-common-libs
class ShadowElement extends HTMLElement {
    constructor() {
        super();
        // Attach shadow DOM
        this.attachShadow({ mode: 'open' });
    }
    
    connectedCallback() {
        // Called when element is added to DOM
        this.render();
    }
    
    disconnectedCallback() {
        // Called when element is removed from DOM
        this.cleanup();
    }
    
    render() {
        // Override in subclass
    }
    
    cleanup() {
        // Override in subclass
    }
}
```

## Registration

Custom elements are registered via a helper function:

```javascript
// Registration pattern
function registerCustomElementV1(tagName, elementClass) {
    if (!customElements.get(tagName)) {
        customElements.define(tagName, elementClass);
    }
}

// Example: Registering a dialog frame
registerCustomElementV1('lol-uikit-dialog-frame', LcDialogContent);
```

## Key Custom Elements

### lol-uikit-dialog-frame

Modal dialog container with header, body, and footer:

```html
<lol-uikit-dialog-frame>
    <div slot="header">Dialog Title</div>
    <div slot="content">
        <!-- Dialog content -->
    </div>
    <div slot="footer">
        <button>Cancel</button>
        <button>Confirm</button>
    </div>
</lol-uikit-dialog-frame>
```

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `header` | String | Dialog title text |
| `close-button` | Boolean | Show/hide close button |
| `bordered` | Boolean | Show border around content |

**Events:**

| Event | Detail | Description |
|-------|--------|-------------|
| `dialog-close` | — | Fired when dialog is closed |

### lc-layer-window-content

Detachable, resizable window layer:

```html
<lc-layer-window-content
    detachable="true"
    resizable="true"
    min-width="400"
    min-height="300">
    
    <div class="window-header">Window Title</div>
    <div class="window-content">
        <!-- Window content -->
    </div>
</lc-layer-window-content>
```

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `detachable` | Boolean | Can be detached from main window |
| `resizable` | Boolean | Can be resized by user |
| `min-width` | Number | Minimum width in pixels |
| `min-height` | Number | Minimum height in pixels |
| `max-width` | Number | Maximum width in pixels |
| `max-height` | Number | Maximum height in pixels |

### lol-uikit-radial-progress

Circular progress indicator:

```html
<lol-uikit-radial-progress
    value="75"
    max="100"
    size="120">
</lol-uikit-radial-progress>
```

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `value` | Number | Current progress value |
| `max` | Number | Maximum value |
| `size` | Number | Diameter in pixels |

### lol-uikit-dropdown-option

Selectable dropdown item:

```html
<lol-uikit-dropdown-option
    selected="false"
    disabled="false">
    Option Text
</lol-uikit-dropdown-option>
```

## Shadow DOM Benefits

### Style Encapsulation

```css
/* This CSS only applies INSIDE the shadow DOM */
:host {
    display: block;
    font-family: var(--font-body);
}

.content {
    padding: 16px;
    color: white;
}

/* External CSS cannot affect this component */
```

### DOM Encapsulation

```javascript
// querySelector only finds elements within the shadow DOM
this.shadowRoot.querySelector('.content')
// Does NOT find elements outside the shadow DOM
```

### Template Reuse

```javascript
class MyComponent extends ShadowElement {
    render() {
        const template = document.createElement('template');
        template.innerHTML = `
            <style>
                .container { padding: 16px; }
            </style>
            <div class="container">
                <slot></slot>
            </div>
        `;
        this.shadowRoot.appendChild(template.content.cloneNode(true));
    }
}
```

## Component Lifecycle

```
┌─────────────────┐
│  Constructor     │  ← Element created (not in DOM yet)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ connectedCallback│  ← Element added to DOM
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render          │  ← Template rendered into shadow DOM
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attribute Changed│  ← Attribute modified
│  Callback        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ disconnectedCallback│  ← Element removed from DOM
└─────────────────┘
```

## Integration with Ember

Web Components integrate with Ember via wrappers:

```javascript
// Ember wrapper for a web component
const DialogComponent = Ember.Component.extend({
    tagName: '',
    
    didInsertElement() {
        const dialog = document.createElement('lol-uikit-dialog-frame');
        dialog.setAttribute('header', this.get('title'));
        this.element.appendChild(dialog);
    },
    
    willDestroyElement() {
        // Cleanup web component
    }
});
```

## CSS Custom Properties

Components use CSS custom properties for theming:

```css
/* Global theme variables */
:root {
    --font-display: 'Beaufort for LOL';
    --font-body: 'Spiegel';
    --color-primary: #c89b3c;
    --color-background: #010a13;
}

/* Component using theme variables */
:host {
    font-family: var(--font-body);
    background: var(--color-background);
    color: white;
}
```

## Browser Support

The League client runs on a **Chromium Embedded Framework (CEF)** browser, which supports:

- Web Components v1 ✓
- Shadow DOM ✓
- Custom Elements ✓
- HTML Templates ✓
- CSS Custom Properties ✓
- ES6+ JavaScript ✓
