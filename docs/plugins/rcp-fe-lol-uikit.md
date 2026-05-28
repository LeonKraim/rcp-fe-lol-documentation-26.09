# rcp-fe-lol-uikit

!!! info "Foundation Plugin"
    Provides **73 Web Components** — the entire UI component library for the League client.

## Overview

| Property | Value |
|----------|-------|
| **Plugin** | `rcp-fe-lol-uikit` |
| **JS Size** | 1,114 KB |
| **CSS Size** | 86 KB |
| **Dependencies** | `rcp-fe-audio`, `rcp-fe-common-libs`, `rcp-fe-lol-l10n` |
| **Role** | Foundation |
| **WAD Size** | 5.3 MB |

## Purpose

The UI Kit provides all foundational UI components used across the League client. It includes form controls, buttons, navigation elements, dialogs, tooltips, flyouts, animations, and a complete animation state machine system. Every visible UI element in the client is built on top of these components.

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `rcp-fe-audio` | Sound effects for UI interactions |
| `rcp-fe-common-libs` | Core utilities, ShadowElement base, GSAP, Lottie |
| `rcp-fe-lol-l10n` | Localized text in components |

## Key Exports / Public API

### Manager Getters

| API | Return Type | Description |
|-----|-------------|-------------|
| `getModalManager()` | `ModalManager` | Modal dialog management (`add()`, `show()`, `close()`) |
| `getTooltipManager()` | `TooltipManager` | Tooltip lifecycle and state management |
| `getFlyoutManager()` | `FlyoutManager` | Flyout overlay positioning and lifecycle |
| `getToastManager()` | `ToastManager` | Toast notification queue management |
| `getLayerManager()` | `LayerManager` | Central layer management for all overlays |
| `getLayerWindowManager()` | `LayerWindowManager` | Window-level layer management |
| `getContextualNotificationManager()` | `ContextualNotificationManager` | Contextual notification system |
| `getTemplateHelper()` | `TemplateHelper` | Template helper utilities for dialog/toast construction |
| `getWindowManager()` | `WindowManager` | Window management (minimize, maximize, detach) |

### Tooltip Functions

| Function | Parameters | Description |
|----------|------------|-------------|
| `positionTooltip(tooltip, target, options)` | `tooltip: HTMLElement`, `target: HTMLElement`, `options: PositionOptions` | Position tooltip with collision detection against viewport bounds |
| `showTooltip(options)` | `options: { target, text, position, ... }` | Show tooltip at target element with specified content and position |
| `hideTooltip()` | — | Hide the currently displayed tooltip |
| `enableTooltip()` | — | Enable tooltip triggers (hover, focus) on all targets |
| `disableTooltip()` | — | Disable tooltip triggers globally |
| `toggleTooltip()` | — | Toggle tooltip visibility for the current target |
| `prepareTooltip(content)` | `content: string \| HTMLElement` | Prepare tooltip content (parse HTML, sanitize) |

**`showTooltip` Options:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `target` | `HTMLElement` | — | Element to attach tooltip to |
| `text` | `string` | — | Tooltip text content |
| `position` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'top'` | Tooltip position relative to target |
| `class` | `string` | `''` | Additional CSS class for the tooltip element |
| `allowHTML` | `boolean` | `false` | Whether to allow HTML content in tooltip |

### Flyout Functions

| Function | Parameters | Description |
|----------|------------|-------------|
| `assignFlyout(flyout, options)` | `flyout: HTMLElement`, `options: { target, position, ... }` | Assign flyout to a target element with positioning options |
| `unassignFlyout(flyout)` | `flyout: HTMLElement` | Remove flyout assignment from its target |

**`assignFlyout` Options:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `target` | `HTMLElement` | — | Element to attach flyout to |
| `position` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'bottom'` | Flyout position relative to target |
| `offset` | `number` | `0` | Pixel offset from target |
| `sticky` | `boolean` | `false` | Whether flyout stays open on hover |

### Layer Functions

| Function | Parameters | Description |
|----------|------------|-------------|
| `registerLayerWindow(window)` | `window: Window` | Register a layer window for overlay management |
| `showLayer(layer)` | `layer: string \| HTMLElement` | Show a named or element-based layer |
| `hideLayer(layer)` | `layer: string \| HTMLElement` | Hide a named or element-based layer |
| `createLayer(options)` | `options: LayerOptions` | Create and return a new layer element |

**`createLayer` Options:**

| Property | Type | Description |
|----------|------|-------------|
| `type` | `'modal' \| 'flyout' \| 'tooltip' \| 'toast' \| 'context-menu'` | Layer type |
| `parent` | `HTMLElement` | Parent element to append layer to |
| `className` | `string` | Additional CSS class |

### Media

| API | Return Type | Description |
|-----|-------------|-------------|
| `getVideoCache()` | `VideoCache` | Get video element cache for pooled video playback |

### Component Registration

| Function | Parameters | Description |
|----------|------------|-------------|
| `registerCustomElements()` | — | Registers all 73 custom elements with `customElements.define()` |
| `registerComponents()` | — | Registers all Ember component wrappers |

---

## Web Components (73 Tags)

### Form Controls

#### `<lol-uikit-flat-checkbox>`

Checkbox input with League visual styling.

```html
<lol-uikit-flat-checkbox checked disabled></lol-uikit-flat-checkbox>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `checked` | `boolean` | `false` | Whether the checkbox is checked |
| `disabled` | `boolean` | `false` | Whether the checkbox is disabled |

| Property | Type | Description |
|----------|------|-------------|
| `checked` | `boolean` | Current checked state |
| `disabled` | `boolean` | Current disabled state |

| Event | Detail | Description |
|-------|--------|-------------|
| `change` | `{ checked: boolean }` | Fired when checkbox state changes |

---

#### `<lol-uikit-flat-input>`

Text input field.

```html
<lol-uikit-flat-input
    value="Enter text"
    placeholder="Placeholder text"
    disabled>
</lol-uikit-flat-input>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `value` | `string` | `''` | Current input value |
| `placeholder` | `string` | `''` | Placeholder text |
| `disabled` | `boolean` | `false` | Whether the input is disabled |

| Property | Type | Description |
|----------|------|-------------|
| `value` | `string` | Current input value |
| `placeholder` | `string` | Placeholder text |
| `disabled` | `boolean` | Current disabled state |

| Event | Detail | Description |
|-------|--------|-------------|
| `input` | `{ value: string }` | Fired on each input change |
| `change` | `{ value: string }` | Fired when input value is committed |
| `focus` | — | Fired when input gains focus |
| `blur` | — | Fired when input loses focus |

---

#### `<lol-uikit-flat-textarea>`

Multi-line text input.

```html
<lol-uikit-flat-textarea
    value="Multi-line text"
    placeholder="Enter text here">
</lol-uikit-flat-textarea>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `value` | `string` | `''` | Current textarea value |
| `placeholder` | `string` | `''` | Placeholder text |
| `disabled` | `boolean` | `false` | Whether the textarea is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `input` | `{ value: string }` | Fired on each input change |
| `change` | `{ value: string }` | Fired when value is committed |

---

#### `<lol-uikit-radio-input>`

Radio button group container.

```html
<lol-uikit-radio-input>
    <lol-uikit-radio-input-option value="option1" name="group1">Option 1</lol-uikit-radio-input-option>
    <lol-uikit-radio-input-option value="option2" name="group1">Option 2</lol-uikit-radio-input-option>
</lol-uikit-radio-input>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether all radio options are disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `change` | `{ value: string, name: string }` | Fired when selected option changes |

---

#### `<lol-uikit-radio-input-option>`

Individual radio button option.

```html
<lol-uikit-radio-input-option value="option1" name="group1" disabled>
    Option 1
</lol-uikit-radio-input-option>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `value` | `string` | — | Value of the radio option |
| `name` | `string` | — | Group name for radio button association |
| `selected` | `boolean` | `false` | Whether this option is selected |
| `disabled` | `boolean` | `false` | Whether this option is disabled |

---

#### `<lol-uikit-slider>`

Range slider control.

```html
<lol-uikit-slider
    min="0"
    max="100"
    value="50"
    step="1">
</lol-uikit-slider>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `min` | `number` | `0` | Minimum value |
| `max` | `number` | `100` | Maximum value |
| `value` | `number` | `50` | Current value |
| `step` | `number` | `1` | Step increment |

| Property | Type | Description |
|----------|------|-------------|
| `min` | `number` | Current minimum |
| `max` | `number` | Current maximum |
| `value` | `number` | Current value |
| `step` | `number` | Current step increment |

| Event | Detail | Description |
|-------|--------|-------------|
| `input` | `{ value: number }` | Fired on each value change during drag |
| `change` | `{ value: number }` | Fired when value is committed (mouseup) |

---

#### `<lol-uikit-flat-dropdown>`

Dropdown select with flat styling.

```html
<lol-uikit-flat-dropdown>
    <lol-uikit-dropdown-option value="opt1">Option 1</lol-uikit-dropdown-option>
    <lol-uikit-dropdown-option value="opt2" selected>Option 2</lol-uikit-dropdown-option>
    <lol-uikit-dropdown-optgroup label="Group">
        <lol-uikit-dropdown-option value="opt3">Option 3</lol-uikit-dropdown-option>
    </lol-uikit-dropdown-optgroup>
</lol-uikit-flat-dropdown>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether the dropdown is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `change` | `{ value: string }` | Fired when selection changes |
| `open` | — | Fired when dropdown opens |
| `close` | — | Fired when dropdown closes |

---

#### `<lol-uikit-framed-dropdown>`

Dropdown select with framed styling.

```html
<lol-uikit-framed-dropdown>
    <lol-uikit-dropdown-option value="opt1">Option 1</lol-uikit-dropdown-option>
    <lol-uikit-dropdown-option value="opt2">Option 2</lol-uikit-dropdown-option>
</lol-uikit-framed-dropdown>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether the dropdown is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `change` | `{ value: string }` | Fired when selection changes |

---

#### `<lol-uikit-dropdown-option>`

Selectable dropdown item.

```html
<lol-uikit-dropdown-option value="opt1" selected disabled>
    Option Text
</lol-uikit-dropdown-option>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `value` | `string` | — | Option value |
| `selected` | `boolean` | `false` | Whether this option is selected |
| `disabled` | `boolean` | `false` | Whether this option is disabled |

| Property | Type | Description |
|----------|------|-------------|
| `value` | `string` | Option value |
| `selected` | `boolean` | Selected state |
| `disabled` | `boolean` | Disabled state |

---

#### `<lol-uikit-dropdown-optgroup>`

Group container for dropdown options.

```html
<lol-uikit-dropdown-optgroup label="Group Label">
    <lol-uikit-dropdown-option value="opt1">Option 1</lol-uikit-dropdown-option>
    <lol-uikit-dropdown-option value="opt2">Option 2</lol-uikit-dropdown-option>
</lol-uikit-dropdown-optgroup>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `label` | `string` | — | Group label text |

---

#### `<lol-uikit-resizing-text-field>`

Auto-resizing textarea that grows with content.

```html
<lol-uikit-resizing-text-field
    placeholder="Type here...">
</lol-uikit-resizing-text-field>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `value` | `string` | `''` | Current text value |
| `placeholder` | `string` | `''` | Placeholder text |
| `disabled` | `boolean` | `false` | Whether the field is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `input` | `{ value: string }` | Fired on each input change |
| `change` | `{ value: string }` | Fired when value is committed |

---

### Buttons

#### `<lol-uikit-flat-button>`

Primary flat button.

```html
<lol-uikit-flat-button>Click Me</lol-uikit-flat-button>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether the button is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `click` | — | Fired when button is clicked |

---

#### `<lol-uikit-flat-button-secondary>`

Secondary flat button with subdued styling.

```html
<lol-uikit-flat-button-secondary>Cancel</lol-uikit-flat-button-secondary>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether the button is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `click` | — | Fired when button is clicked |

---

#### `<lol-uikit-flat-button-group>`

Container for grouping buttons with consistent spacing.

```html
<lol-uikit-flat-button-group>
    <lol-uikit-flat-button-secondary>Cancel</lol-uikit-flat-button-secondary>
    <lol-uikit-flat-button>Confirm</lol-uikit-flat-button>
</lol-uikit-flat-button-group>
```

No additional attributes beyond standard HTML container behavior.

---

#### `<lol-uikit-arrow-button>`

Arrow/navigation button for directional actions.

```html
<lol-uikit-arrow-button disabled></lol-uikit-arrow-button>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether the button is disabled |
| `direction` | `'left' \| 'right'` | `'right'` | Arrow direction |

| Event | Detail | Description |
|-------|--------|-------------|
| `click` | — | Fired when button is clicked |

---

#### `<lol-uikit-primary-magic-button>`

Primary call-to-action button with animated border effect.

```html
<lol-uikit-primary-magic-button disabled>
    Purchase
</lol-uikit-primary-magic-button>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether the button is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `click` | — | Fired when button is clicked |

---

#### `<lol-uikit-purchase-button>`

Purchase/buy button for store interactions.

```html
<lol-uikit-purchase-button disabled>
    Buy Now
</lol-uikit-purchase-button>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether the button is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `click` | — | Fired when button is clicked |

---

#### `<lol-uikit-close-button>`

Close/dismiss button for dialogs and panels.

```html
<lol-uikit-close-button></lol-uikit-close-button>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `disabled` | `boolean` | `false` | Whether the button is disabled |

| Event | Detail | Description |
|-------|--------|-------------|
| `click` | — | Fired when button is clicked |

---

### Navigation & Layout

#### `<lol-uikit-navigation-bar>`

Top-level navigation bar container.

```html
<lol-uikit-navigation-bar>
    <lol-uikit-navigation-item selected>Home</lol-uikit-navigation-item>
    <lol-uikit-navigation-item>Profile</lol-uikit-navigation-item>
    <lol-uikit-navigation-item>Store</lol-uikit-navigation-item>
</lol-uikit-navigation-bar>
```

| Event | Detail | Description |
|-------|--------|-------------|
| `navigation-item-change` | `{ value: string }` | Fired when navigation item is selected |

---

#### `<lol-uikit-navigation-item>`

Individual navigation item within a navigation bar.

```html
<lol-uikit-navigation-item value="home" selected disabled>
    Home
</lol-uikit-navigation-item>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `value` | `string` | — | Item value identifier |
| `selected` | `boolean` | `false` | Whether this item is selected |
| `disabled` | `boolean` | `false` | Whether this item is disabled |

---

#### `<lol-uikit-content-block>`

Content section wrapper with consistent padding and styling.

```html
<lol-uikit-content-block>
    <div slot="header">Section Title</div>
    <div slot="content">
        <!-- Section content -->
    </div>
</lol-uikit-content-block>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `header` | `string` | `''` | Section header text |

**Slots:**

| Slot | Description |
|------|-------------|
| `header` | Section header content |
| `content` | Main section content |

---

#### `<lol-uikit-section-controller>`

Controls visibility of sections based on active state.

```html
<lol-uikit-section-controller>
    <div class="section" data-section="tab1">Tab 1 Content</div>
    <div class="section" data-section="tab2">Tab 2 Content</div>
</lol-uikit-section-controller>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `active-section` | `string` | — | ID of the currently active section |

| Property | Type | Description |
|----------|------|-------------|
| `activeSection` | `string` | ID of the currently active section |

---

#### `<lol-uikit-scrollable>`

Scroll container with custom scrollbar styling.

```html
<lol-uikit-scrollable>
    <!-- Scrollable content -->
</lol-uikit-scrollable>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `scroll-x` | `boolean` | `false` | Enable horizontal scrolling |
| `scroll-y` | `boolean` | `true` | Enable vertical scrolling |

| Property | Type | Description |
|----------|------|-------------|
| `scrollTop` | `number` | Current scroll position from top |
| `scrollLeft` | `number` | Current scroll position from left |
| `scrollHeight` | `number` | Total scrollable height |
| `scrollWidth` | `number` | Total scrollable width |

| Method | Description |
|--------|-------------|
| `scrollTo(x, y)` | Scroll to specified position |
| `scrollBy(x, y)` | Scroll by relative amount |
| `scrollToTop()` | Scroll to top |
| `scrollToBottom()` | Scroll to bottom |

---

#### `<lol-uikit-perfect-scrollable>`

Perfect Scrollbar container for enhanced scroll behavior.

```html
<lol-uikit-perfect-scrollable>
    <!-- Scrollable content -->
</lol-uikit-perfect-scrollable>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `scroll-x` | `boolean` | `false` | Enable horizontal scrolling |
| `scroll-y` | `boolean` | `true` | Enable vertical scrolling |
| `suppress-scroll-x` | `boolean` | `false` | Suppress horizontal scrollbar |
| `suppress-scroll-y` | `boolean` | `false` | Suppress vertical scrollbar |

---

#### `<lol-uikit-parallax-background>`

Parallax scrolling background layer.

```html
<lol-uikit-parallax-background>
    <!-- Background content with parallax effect -->
</lol-uikit-parallax-background>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `speed` | `number` | `0.5` | Parallax scroll speed multiplier |

---

### Dialogs & Overlays

#### `<lol-uikit-dialog-frame>`

Modal dialog container with header, body, and footer slots.

```html
<lol-uikit-dialog-frame
    header="Confirm Action"
    close-button
    bordered
    dismissable
    dismissable-type="close">
    
    <div slot="header">Dialog Title</div>
    <div slot="content">
        <!-- Dialog content -->
    </div>
    <div slot="footer">
        <lol-uikit-flat-button-secondary>Cancel</lol-uikit-flat-button-secondary>
        <lol-uikit-flat-button>Confirm</lol-uikit-flat-button>
    </div>
</lol-uikit-dialog-frame>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `header` | `string` | `''` | Dialog title text |
| `close-button` | `boolean` | `false` | Show close button in header |
| `bordered` | `boolean` | `false` | Show border around content area |
| `dismissable` | `boolean` | `false` | Allow dialog to be dismissed |
| `dismissable-type` | `'close' \| 'backdrop' \| 'both'` | `'close'` | How dialog can be dismissed |

| Property | Type | Description |
|----------|------|-------------|
| `header` | `string` | Current header text |
| `closeButton` | `boolean` | Close button visibility |
| `bordered` | `boolean` | Border visibility |
| `dismissable` | `boolean` | Dismissable state |

| Method | Description |
|--------|-------------|
| `close()` | Programmatically close the dialog |

| Event | Detail | Description |
|-------|--------|-------------|
| `dialog-close` | — | Fired when dialog is closed |

**Slots:**

| Slot | Description |
|------|-------------|
| `header` | Dialog header content |
| `content` | Dialog body content |
| `footer` | Dialog footer content |

---

#### `<lol-uikit-dialog-alert>`

Alert dialog with pre-configured layout for notifications.

```html
<lol-uikit-dialog-alert
    header="Error"
    dismissable>
    <div slot="content">
        <p>An error occurred.</p>
    </div>
</lol-uikit-dialog-alert>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `header` | `string` | `''` | Alert title text |
| `dismissable` | `boolean` | `true` | Allow alert to be dismissed |

| Event | Detail | Description |
|-------|--------|-------------|
| `dialog-close` | — | Fired when alert is closed |

---

#### `<lol-uikit-dialog-celebration>`

Celebration dialog with animated effects for achievements and rewards.

```html
<lol-uikit-dialog-celebration>
    <div slot="content">
        <!-- Celebration content -->
    </div>
</lol-uikit-dialog-celebration>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `celebration-type` | `string` | `'default'` | Type of celebration animation |

| Event | Detail | Description |
|-------|--------|-------------|
| `dialog-close` | — | Fired when celebration dialog is closed |

---

#### `<lol-uikit-context-menu>`

Right-click context menu.

```html
<lol-uikit-context-menu>
    <div slot="content">
        <div class="context-menu-item">Option 1</div>
        <div class="context-menu-item">Option 2</div>
    </div>
</lol-uikit-context-menu>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `position-x` | `number` | `0` | X coordinate of menu |
| `position-y` | `number` | `0` | Y coordinate of menu |

| Method | Description |
|--------|-------------|
| `show(x, y)` | Show context menu at coordinates |
| `hide()` | Hide context menu |

| Event | Detail | Description |
|-------|--------|-------------|
| `context-menu-close` | — | Fired when menu is closed |

---

#### `<lol-uikit-flyout-frame>`

Flyout/dropdown overlay container.

```html
<lol-uikit-flyout-frame>
    <div slot="content">
        <!-- Flyout content -->
    </div>
</lol-uikit-flyout-frame>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `position` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'bottom'` | Flyout position relative to target |

| Method | Description |
|--------|-------------|
| `show()` | Show the flyout |
| `hide()` | Hide the flyout |

| Event | Detail | Description |
|-------|--------|-------------|
| `flyout-open` | — | Fired when flyout opens |
| `flyout-close` | — | Fired when flyout closes |

---

#### `<lol-uikit-full-page-backdrop>`

Full-screen modal backdrop for blocking interactions.

```html
<lol-uikit-full-page-backdrop>
    <!-- Content displayed over backdrop -->
</lol-uikit-full-page-backdrop>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `visible` | `boolean` | `false` | Whether backdrop is visible |
| `opaque` | `boolean` | `true` | Whether backdrop is opaque (vs translucent) |

| Method | Description |
|--------|-------------|
| `show()` | Show the backdrop |
| `hide()` | Hide the backdrop |

---

### Data Display

#### `<lol-uikit-tooltip>`

Tooltip element for hover information.

```html
<lol-uikit-tooltip>
    <div slot="content">Tooltip text</div>
</lol-uikit-tooltip>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `position` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'top'` | Tooltip position |

**Slots:**

| Slot | Description |
|------|-------------|
| `content` | Tooltip content |

---

#### `<lol-uikit-tooltipped-keyword>`

Keyword with an associated tooltip on hover.

```html
<lol-uikit-tooltipped-keyword
    keyword="Critical Strike"
    tooltip="Deals bonus damage on basic attacks">
    Critical Strike
</lol-uikit-tooltipped-keyword>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `keyword` | `string` | — | Keyword text |
| `tooltip` | `string` | — | Tooltip description text |
| `position` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'top'` | Tooltip position |

---

#### `<lol-uikit-champion-mastery-tooltip>`

Champion mastery display tooltip.

```html
<lol-uikit-champion-mastery-tooltip
    champion-id="103"
    mastery-level="7"
    points="125000">
</lol-uikit-champion-mastery-tooltip>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `champion-id` | `number` | — | Champion ID |
| `mastery-level` | `number` | `0` | Mastery level (1-7) |
| `points` | `number` | `0` | Total mastery points |

---

#### `<lol-uikit-champion-thumbnail>`

Champion portrait thumbnail.

```html
<lol-uikit-champion-thumbnail
    champion-id="103"
    skin-id="103001">
</lol-uikit-champion-thumbnail>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `champion-id` | `number` | — | Champion ID |
| `skin-id` | `number` | — | Skin ID for portrait variant |

| Property | Type | Description |
|----------|------|-------------|
| `championId` | `number` | Current champion ID |
| `skinId` | `number` | Current skin ID |

---

#### `<lol-uikit-player-name>`

Player name display with Riot ID formatting.

```html
<lol-uikit-player-name
    game-name="PlayerName"
    tag-line="1234">
</lol-uikit-player-name>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `game-name` | `string` | — | Riot ID game name |
| `tag-line` | `string` | — | Riot ID tag line |

---

#### `<hextech-ui-badge>`

Badge component for status and achievement indicators.

```html
<hextech-ui-badge
    badge-type="level"
    value="7">
</hextech-ui-badge>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `badge-type` | `string` | `'default'` | Badge visual style |
| `value` | `string \| number` | — | Badge value |

---

#### `<lol-uikit-info-icon>`

Information icon with tooltip on hover.

```html
<lol-uikit-info-icon
    tooltip="Additional information here">
</lol-uikit-info-icon>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `tooltip` | `string` | — | Tooltip text |

---

#### `<lol-uikit-themed-level-ring>`

Level ring display for summoner profile.

```html
<lol-uikit-themed-level-ring
    level="30"
    theme="default">
</lol-uikit-themed-level-ring>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `level` | `number` | `1` | Summoner level |
| `theme` | `string` | `'default'` | Visual theme |

| Property | Type | Description |
|----------|------|-------------|
| `level` | `number` | Current level |

---

#### `<lol-uikit-themed-level-ring-v2>`

Level ring v2 with updated visual design.

```html
<lol-uikit-themed-level-ring-v2
    level="500"
    prestige="true">
</lol-uikit-themed-level-ring-v2>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `level` | `number` | `1` | Summoner level |
| `prestige` | `boolean` | `false` | Whether this is a prestige level |

---

#### `<lol-uikit-radial-progress>`

Circular progress indicator.

```html
<lol-uikit-radial-progress
    value="75"
    max="100"
    size="120">
</lol-uikit-radial-progress>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `value` | `number` | `0` | Current progress value |
| `max` | `number` | `100` | Maximum value |
| `size` | `number` | `80` | Diameter in pixels |

| Property | Type | Description |
|----------|------|-------------|
| `value` | `number` | Current value |
| `max` | `number` | Maximum value |
| `size` | `number` | Current size |

---

### Visual Effects

#### `<lol-uikit-animated-arrow-overlay>`

Animated arrow overlay for navigation indicators.

```html
<lol-uikit-animated-arrow-overlay
    direction="right"
    speed="normal">
</lol-uikit-animated-arrow-overlay>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `direction` | `'left' \| 'right' \| 'up' \| 'down'` | `'right'` | Arrow direction |
| `speed` | `'slow' \| 'normal' \| 'fast'` | `'normal'` | Animation speed |

---

#### `<lol-uikit-animated-border-overlay>`

Animated border overlay for emphasis effects.

```html
<lol-uikit-animated-border-overlay
    color="#c89b3c"
    width="2">
</lol-uikit-animated-border-overlay>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `color` | `string` | `'#c89b3c'` | Border color |
| `width` | `number` | `2` | Border width in pixels |

---

#### `<lol-uikit-comet-border>`

Comet-style animated border effect.

```html
<lol-uikit-comet-border
    active="true"
    color="#c89b3c">
</lol-uikit-comet-border>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `active` | `boolean` | `false` | Whether animation is active |
| `color` | `string` | `'#c89b3c'` | Comet color |

| Method | Description |
|--------|-------------|
| `start()` | Start the comet animation |
| `stop()` | Stop the comet animation |

---

#### `<lol-uikit-lottie>`

Lottie animation player for After Effects animations.

```html
<lol-uikit-lottie
    src="/path/to/animation.json"
    loop
    autoplay>
</lol-uikit-lottie>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `src` | `string` | — | Path to Lottie JSON file |
| `loop` | `boolean` | `false` | Whether animation loops |
| `autoplay` | `boolean` | `false` | Whether animation plays on load |

| Property | Type | Description |
|----------|------|-------------|
| `currentTime` | `number` | Current animation time in ms |
| `duration` | `number` | Total animation duration in ms |
| `isPlaying` | `boolean` | Whether animation is currently playing |

| Method | Description |
|--------|-------------|
| `play()` | Start/resume animation |
| `pause()` | Pause animation |
| `stop()` | Stop animation and reset to frame 0 |
| `setProgress(value)` | Set animation progress (0-1) |

---

#### `<lol-uikit-video>`

Video player component with League styling.

```html
<lol-uikit-video
    src="/path/to/video.webm"
    loop
    muted
    autoplay>
</lol-uikit-video>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `src` | `string` | — | Video source URL |
| `loop` | `boolean` | `false` | Whether video loops |
| `muted` | `boolean` | `false` | Whether video is muted |
| `autoplay` | `boolean` | `false` | Whether video plays on load |

| Property | Type | Description |
|----------|------|-------------|
| `currentTime` | `number` | Current playback time in seconds |
| `duration` | `number` | Total duration in seconds |
| `paused` | `boolean` | Whether video is paused |
| `ended` | `boolean` | Whether video has ended |
| `volume` | `number` | Volume level (0-1) |

| Method | Description |
|--------|-------------|
| `play()` | Start/resume playback |
| `pause()` | Pause playback |
| `stop()` | Stop and reset playback |
| `seek(time)` | Seek to specified time in seconds |
| `setVolume(level)` | Set volume (0-1) |

| Event | Detail | Description |
|-------|--------|-------------|
| `play` | — | Fired when playback starts |
| `pause` | — | Fired when playback pauses |
| `ended` | — | Fired when playback ends |
| `timeupdate` | `{ currentTime, duration }` | Fired during playback |

---

### Animation State Machine

#### `<uikit-state-machine>`

Root element for declarative animation state machines.

```html
<uikit-state-machine>
    <uikit-switch id="main">
        <uikit-transition
            from="idle"
            to="active"
            trigger="click">
        </uikit-transition>
    </uikit-switch>
</uikit-state-machine>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `id` | `string` | — | State machine identifier |

| Property | Type | Description |
|----------|------|-------------|
| `currentState` | `string` | Current active state name |
| `states` | `string[]` | List of available states |

| Method | Description |
|--------|-------------|
| `setState(name)` | Transition to named state |
| `getState()` | Get current state name |

---

#### `<uikit-switch>`

State switch container for defining states and transitions.

```html
<uikit-switch id="main">
    <uikit-transition from="idle" to="active" trigger="click"></uikit-transition>
    <uikit-transition from="active" to="idle" trigger="timeout" duration="3000"></uikit-transition>
</uikit-switch>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `id` | `string` | — | Switch identifier |

| Property | Type | Description |
|----------|------|-------------|
| `currentState` | `string` | Current active state |

---

#### `<uikit-transition>`

Defines a transition between two states.

```html
<uikit-transition
    from="idle"
    to="active"
    trigger="click"
    duration="500"
    easing="ease-in-out">
</uikit-transition>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `from` | `string` | — | Source state name |
| `to` | `string` | — | Target state name |
| `trigger` | `string` | — | Event that triggers transition |
| `duration` | `number` | `300` | Transition duration in milliseconds |
| `easing` | `string` | `'ease'` | Easing function name |
| `condition` | `string` | — | Condition name that must be true |

---

#### `<uikit-condition-all>`

Condition that requires all child conditions to be true.

```html
<uikit-condition-all>
    <uikit-condition-parameter name="isReady" value="true"></uikit-condition-parameter>
    <uikit-condition-media src="animation.json" state="loaded"></uikit-condition-media>
</uikit-condition-all>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | `string` | — | Condition identifier |

| Property | Type | Description |
|----------|------|-------------|
| `isMet` | `boolean` | Whether all conditions are met |

---

#### `<uikit-condition-any>`

Condition that requires any child condition to be true.

```html
<uikit-condition-any>
    <uikit-condition-parameter name="isReady" value="true"></uikit-condition-parameter>
    <uikit-condition-delay duration="5000"></uikit-condition-delay>
</uikit-condition-any>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | `string` | — | Condition identifier |

| Property | Type | Description |
|----------|------|-------------|
| `isMet` | `boolean` | Whether any condition is met |

---

#### `<uikit-condition-delay>`

Condition that becomes true after a specified delay.

```html
<uikit-condition-delay duration="3000" name="delay-3s">
</uikit-condition-delay>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `duration` | `number` | `0` | Delay duration in milliseconds |
| `name` | `string` | — | Condition identifier |

| Property | Type | Description |
|----------|------|-------------|
| `isMet` | `boolean` | Whether delay has elapsed |

---

#### `<uikit-condition-media>`

Condition that becomes true when media is loaded.

```html
<uikit-condition-media
    src="/path/to/animation.json"
    state="loaded"
    name="media-ready">
</uikit-condition-media>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `src` | `string` | — | Media source path |
| `state` | `'loaded' \| 'ready' \| 'playing'` | `'loaded'` | Required media state |
| `name` | `string` | — | Condition identifier |

| Property | Type | Description |
|----------|------|-------------|
| `isMet` | `boolean` | Whether media condition is satisfied |

---

#### `<uikit-condition-parameter>`

Condition based on a parameter value.

```html
<uikit-condition-parameter
    name="isLoggedIn"
    value="true"
    operator="equals">
</uikit-condition-parameter>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | `string` | — | Parameter name |
| `value` | `string` | — | Expected value |
| `operator` | `'equals' \| 'not-equals' \| 'contains'` | `'equals'` | Comparison operator |

| Property | Type | Description |
|----------|------|-------------|
| `isMet` | `boolean` | Whether parameter condition is satisfied |

---

#### `<uikit-behavior-media>`

Media playback behavior for state machine animations.

```html
<uikit-behavior-media
    src="/path/to/animation.json"
    action="play"
    loop>
</uikit-behavior-media>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `src` | `string` | — | Media source path |
| `action` | `'play' \| 'pause' \| 'stop' \| 'show' \| 'hide'` | `'play'` | Playback action |
| `loop` | `boolean` | `false` | Whether to loop playback |

| Property | Type | Description |
|----------|------|-------------|
| `isPlaying` | `boolean` | Whether media is currently playing |

| Method | Description |
|--------|-------------|
| `play()` | Start playback |
| `pause()` | Pause playback |
| `stop()` | Stop playback |

---

### Templates

#### `<lol-uikit-template-dialog-alert>`

Pre-built alert dialog template.

```html
<lol-uikit-template-dialog-alert
    header="Error"
    message="An error occurred. Please try again.">
</lol-uikit-template-dialog-alert>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `header` | `string` | — | Alert title |
| `message` | `string` | — | Alert message text |
| `dismissable` | `boolean` | `true` | Allow alert to be dismissed |

---

#### `<lol-uikit-template-dialog-confirm>`

Pre-built confirm dialog template with OK/Cancel buttons.

```html
<lol-uikit-template-dialog-confirm
    header="Confirm"
    message="Are you sure?">
</lol-uikit-template-dialog-confirm>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `header` | `string` | — | Dialog title |
| `message` | `string` | — | Confirmation message |
| `confirm-text` | `string` | `'OK'` | Confirm button text |
| `cancel-text` | `string` | `'Cancel'` | Cancel button text |

| Event | Detail | Description |
|-------|--------|-------------|
| `confirm` | — | Fired when confirm button is clicked |
| `cancel` | — | Fired when cancel button is clicked |
| `dialog-close` | — | Fired when dialog is closed |

---

#### `<lol-uikit-template-dialog-purchase>`

Pre-built purchase dialog template.

```html
<lol-uikit-template-dialog-purchase
    header="Purchase Item"
    item-name="Champion Skin"
    price="975"
    currency="RP">
</lol-uikit-template-dialog-purchase>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `header` | `string` | — | Dialog title |
| `item-name` | `string` | — | Item name to purchase |
| `price` | `string` | — | Item price |
| `currency` | `string` | — | Currency type (RP, BE) |

| Event | Detail | Description |
|-------|--------|-------------|
| `purchase-confirm` | — | Fired when purchase is confirmed |
| `purchase-cancel` | — | Fired when purchase is cancelled |
| `dialog-close` | — | Fired when dialog is closed |

---

#### `<lol-uikit-template-dialog-toast>`

Toast notification template.

```html
<lol-uikit-template-dialog-toast
    message="Item purchased successfully"
    duration="3000">
</lol-uikit-template-dialog-toast>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `message` | `string` | — | Toast message text |
| `duration` | `number` | `3000` | Display duration in milliseconds |
| `type` | `'info' \| 'success' \| 'warning' \| 'error'` | `'info'` | Toast type |

| Event | Detail | Description |
|-------|--------|-------------|
| `toast-close` | — | Fired when toast closes |

---

#### `<lol-uikit-template-dialog-toast-celebration>`

Celebration toast notification template.

```html
<lol-uikit-template-dialog-toast-celebration
    message="Level Up!"
    celebration-type="level-up">
</lol-uikit-template-dialog-toast-celebration>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `message` | `string` | — | Celebration message |
| `celebration-type` | `string` | — | Type of celebration animation |

---

#### `<lol-uikit-template-dialog-celebration>`

Celebration dialog template with full-screen effects.

```html
<lol-uikit-template-dialog-celebration
    celebration-type="achievement"
    title="Achievement Unlocked!">
</lol-uikit-template-dialog-celebration>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `celebration-type` | `string` | — | Type of celebration |
| `title` | `string` | — | Celebration title |

---

#### `<lol-uikit-template-first-touch-modal>`

First-touch tutorial modal for new users.

```html
<lol-uikit-template-first-touch-modal
    step="1"
    total-steps="5"
    title="Welcome to League!">
</lol-uikit-template-first-touch-modal>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `step` | `number` | `1` | Current tutorial step |
| `total-steps` | `number` | — | Total number of steps |
| `title` | `string` | — | Step title |

| Event | Detail | Description |
|-------|--------|-------------|
| `next` | — | Fired when next button is clicked |
| `skip` | — | Fired when skip button is clicked |
| `complete` | — | Fired when tutorial is completed |

---

#### `<lol-uikit-template-vignette-celebration>`

Celebration vignette template for overlay effects.

```html
<lol-uikit-template-vignette-celebration
    vignette-type="legendary">
</lol-uikit-template-vignette-celebration>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `vignette-type` | `string` | — | Type of vignette effect |

---

#### `<lol-uikit-template-dialog-frame>`

Reusable dialog frame template.

```html
<lol-uikit-template-dialog-frame
    header="Template Dialog"
    dismissable>
</lol-uikit-template-dialog-frame>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `header` | `string` | — | Dialog title |
| `dismissable` | `boolean` | `false` | Allow dialog to be dismissed |
| `close-button` | `boolean` | `false` | Show close button |

---

#### `<lol-uikit-template-keyword-tooltip>`

Keyword tooltip template for game terminology.

```html
<lol-uikit-template-keyword-tooltip
    keyword="Critical Strike"
    description="Deals 175% bonus damage on basic attacks">
</lol-uikit-template-keyword-tooltip>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `keyword` | `string` | — | Keyword term |
| `description` | `string` | — | Keyword description |

---

## Layer Content Slots

Layer content slots are special elements that define content areas within the layer system.

#### `<lc-flyout-content>`

Flyout content slot.

```html
<lc-flyout-content>
    <div>Flyout content here</div>
</lc-flyout-content>
```

---

#### `<lc-modal-content>`

Modal content slot.

```html
<lc-modal-content>
    <div>Modal content here</div>
</lc-modal-content>
```

---

#### `<lc-tooltip-content>`

Tooltip content slot.

```html
<lc-tooltip-content>
    <div>Tooltip content here</div>
</lc-tooltip-content>
```

---

#### `<lc-toast-content>`

Toast content slot.

```html
<lc-toast-content>
    <div>Toast content here</div>
</lc-toast-content>
```

---

#### `<lc-layer-content>`

Generic layer content slot.

```html
<lc-layer-content>
    <div>Layer content here</div>
</lc-layer-content>
```

---

#### `<lc-layer-window-content>`

Window layer content with detachable and resizable capabilities.

```html
<lc-layer-window-content
    detachable="true"
    resizable="true"
    min-width="400"
    min-height="300"
    max-width="1200"
    max-height="900">
    
    <div class="window-header">Window Title</div>
    <div class="window-content">
        <!-- Window content -->
    </div>
</lc-layer-window-content>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `detachable` | `boolean` | `false` | Can be detached from main window |
| `resizable` | `boolean` | `false` | Can be resized by user |
| `min-width` | `number` | `200` | Minimum width in pixels |
| `min-height` | `number` | `150` | Minimum height in pixels |
| `max-width` | `number` | — | Maximum width in pixels (no limit if omitted) |
| `max-height` | `number` | — | Maximum height in pixels (no limit if omitted) |

| Property | Type | Description |
|----------|------|-------------|
| `detachable` | `boolean` | Current detachable state |
| `resizable` | `boolean` | Current resizable state |
| `isDetached` | `boolean` | Whether window is currently detached |

| Method | Description |
|--------|-------------|
| `detach()` | Detach window from parent |
| `attach()` | Re-attach window to parent |
| `resize(width, height)` | Programmatically resize window |

---

## DataBinding Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/assets/v1/hovertips.json` | Hover tooltip definitions (keyword tooltips, info icons) |
| `/assets/v1/summoner-icons.json` | Summoner icon asset definitions |
| `/lol-game-data/assets/v1/generic-assets.json` | Generic game assets (images, animations) |

---

## Layer Manager Architecture

All overlays are managed through a central layer manager:

```html
<!-- Layer manager container -->
<div id="lol-uikit-layer-manager">
    <!-- Tooltips, flyouts, modals, toasts, context menus -->
    <!-- All rendered here for z-index management -->
</div>
```

**Z-Index Hierarchy:**

| Layer | Z-Index Range | Purpose |
|-------|---------------|---------|
| Base content | 0-99 | Page content |
| Flyouts | 100-199 | Dropdown menus, flyouts |
| Tooltips | 200-299 | Hover tooltips |
| Modals | 300-399 | Modal dialogs |
| Toasts | 400-499 | Toast notifications |
| Context menus | 500-599 | Right-click menus |
| Full-screen overlays | 600-699 | Backdrops, celebrations |

---

## Code Examples

### Registering Components

```javascript
// Register all custom elements
uikit.registerCustomElements();

// Register Ember component wrappers
uikit.registerComponents();
```

### Creating a Dialog

```javascript
// Create a dialog
const dialog = document.createElement('lol-uikit-dialog-frame');
dialog.setAttribute('header', 'Confirm Action');
dialog.setAttribute('close-button', '');
dialog.setAttribute('bordered', '');
dialog.setAttribute('dismissable', '');

dialog.innerHTML = `
    <div slot="content">
        <p>Are you sure you want to proceed?</p>
    </div>
    <div slot="footer">
        <lol-uikit-flat-button-secondary id="cancel-btn">Cancel</lol-uikit-flat-button-secondary>
        <lol-uikit-flat-button id="confirm-btn">Confirm</lol-uikit-flat-button>
    </div>
`;

document.body.appendChild(dialog);

// Listen for close event
dialog.addEventListener('dialog-close', () => {
    console.log('Dialog closed');
});

// Programmatically close
dialog.close();
```

### Using the Modal Manager

```javascript
const modalManager = uikit.getModalManager();

// Add and show a modal
const modal = document.createElement('lol-uikit-dialog-frame');
modal.setAttribute('header', 'Modal Title');
modal.innerHTML = `<div slot="content">Modal content</div>`;

modalManager.add(modal);
modalManager.show(modal);

// Close modal
modalManager.close(modal);
```

### Showing Tooltips

```javascript
// Show a tooltip
uikit.showTooltip({
    target: myButton,
    text: 'Click to proceed',
    position: 'top'
});

// Hide tooltip
uikit.hideTooltip();

// Prepare custom tooltip content
const content = uikit.prepareTooltip('<strong>Bold</strong> tooltip content');
uikit.showTooltip({
    target: myElement,
    content: content,
    position: 'bottom'
});
```

### Using Flyouts

```javascript
// Create a flyout
const flyout = document.createElement('lol-uikit-flyout-frame');
flyout.innerHTML = `<div slot="content">Flyout content</div>`;

// Assign to target
uikit.assignFlyout(flyout, {
    target: myButton,
    position: 'bottom',
    offset: 4
});

// Remove assignment
uikit.unassignFlyout(flyout);
```

### Layer Management

```javascript
const layerManager = uikit.getLayerManager();

// Create a layer
const layer = uikit.createLayer({
    type: 'modal',
    className: 'custom-modal'
});

// Show/hide layer
uikit.showLayer(layer);
uikit.hideLayer(layer);

// Register a window for layer management
uikit.registerLayerWindow(window);
```

### Toast Notifications

```javascript
const toastManager = uikit.getToastManager();

// Create and show a toast
const toast = document.createElement('lol-uikit-template-dialog-toast');
toast.setAttribute('message', 'Item purchased!');
toast.setAttribute('type', 'success');
toast.setAttribute('duration', '3000');

// Toast is automatically managed by the toast manager
```

### Video Player

```javascript
const video = document.querySelector('lol-uikit-video');
video.src = '/path/to/video.webm';
video.loop = true;
video.play();

video.addEventListener('ended', () => {
    console.log('Video finished');
});
```

### Lottie Animation

```javascript
const lottie = document.querySelector('lol-uikit-lottie');
lottie.src = '/path/to/animation.json';
lottie.loop = true;
lottie.play();

// Control playback
lottie.pause();
lottie.setProgress(0.5); // Jump to 50%
```

### Animation State Machine

```javascript
const stateMachine = document.querySelector('uikit-state-machine');

// Get current state
console.log(stateMachine.currentState); // "idle"

// Transition to new state
stateMachine.setState('active');

// Listen for state changes
stateMachine.addEventListener('state-change', (e) => {
    console.log(`State changed: ${e.detail.from} → ${e.detail.to}`);
});
```

### Scrollable Container

```javascript
const scrollable = document.querySelector('lol-uikit-scrollable');

// Scroll to bottom
scrollable.scrollToBottom();

// Programmatic scroll
scrollable.scrollTo(0, 500);

// Listen for scroll events
scrollable.addEventListener('scroll', () => {
    console.log(`Scroll position: ${scrollable.scrollTop}`);
});
```

### Dialog Templates

```javascript
// Confirm dialog
const confirmDialog = document.createElement('lol-uikit-template-dialog-confirm');
confirmDialog.setAttribute('header', 'Delete Item');
confirmDialog.setAttribute('message', 'Are you sure you want to delete this item?');
confirmDialog.setAttribute('confirm-text', 'Delete');
confirmDialog.setAttribute('cancel-text', 'Keep');

confirmDialog.addEventListener('confirm', () => {
    // Perform deletion
    deleteItem();
});

confirmDialog.addEventListener('cancel', () => {
    // User cancelled
});

document.body.appendChild(confirmDialog);

// Purchase dialog
const purchaseDialog = document.createElement('lol-uikit-template-dialog-purchase');
purchaseDialog.setAttribute('header', 'Purchase Skin');
purchaseDialog.setAttribute('item-name', 'Dark Cosmic Jinx');
purchaseDialog.setAttribute('price', '1820');
purchaseDialog.setAttribute('currency', 'RP');

purchaseDialog.addEventListener('purchase-confirm', () => {
    // Process purchase
    processPurchase();
});

document.body.appendChild(purchaseDialog);
```

---

## CSS Custom Properties

Components use CSS custom properties for theming:

```css
/* Global theme variables */
:root {
    --font-display: 'Beaufort for LOL';
    --font-body: 'Spiegel';
    --color-primary: #c89b3c;
    --color-background: #010a13;
    --color-text: #a09080;
    --color-success: #00b74f;
    --color-warning: #f0b232;
    --color-error: #e84057;
    --color-info: #0ac8b9;
}
```

---

## Related Plugins

| Plugin | Relationship |
|--------|--------------|
| `rcp-fe-common-libs` | Provides ShadowElement base class and utilities |
| `rcp-fe-audio` | Sound effects triggered by UI interactions |
| `rcp-fe-lol-l10n` | Localization for component text |
| `rcp-fe-lol-navigation` | Uses uikit for navigation bar and tabs |
| `rcp-fe-lol-shared-components` | Extends uikit with domain-specific components |
| `rcp-fe-lol-settings` | Uses form controls for settings UI |
