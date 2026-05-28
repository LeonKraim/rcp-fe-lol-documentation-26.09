# CSS Patterns

Documentation of CSS patterns, naming conventions, and design tokens used across the League client.

## Overview

All CSS in the League client follows consistent patterns across plugins. Styles are **not modular** — each plugin has its own CSS file that applies globally.

## File Structure

| Plugin | CSS Size | Purpose |
|--------|----------|---------|
| `rcp-fe-lol-navigation` | 489 KB | Navigation styles |
| `rcp-fe-lol-shared-components` | 561 KB | Shared component styles |
| `rcp-fe-lol-parties` | 491 KB | Party/lobby styles |
| `rcp-fe-lol-social` | 157 KB | Social system styles |
| `rcp-fe-lol-champion-details` | 140 KB | Champion details styles |
| `rcp-fe-lol-profiles` | 116 KB | Profile styles |
| `rcp-fe-lol-uikit` | 86 KB | UI component styles |
| `rcp-fe-ember-libs` | 77 KB | Ember framework styles |
| `rcp-fe-lol-paw` | 75 KB | Purchase widget styles |
| `rcp-fe-lol-objectives` | 61 KB | Objectives styles |
| `rcp-fe-lol-settings` | 54 KB | Settings styles |
| `rcp-fe-lol-skins-picker` | 7 KB | Skins picker styles |
| `rcp-fe-lol-pft` | 4 KB | PFT styles |

## Naming Conventions

### BEM-like Naming

```css
/* Block */
.main-navigation-menu-item { }

/* Element */
.main-navigation-menu-item .menu-item-attention-tooltip-text-title { }

/* Modifier */
.main-navigation-menu-item.is-selected { }
.main-navigation-menu-item.is-disabled { }
```

### Component-Scoped Classes

```css
/* lol-uikit components */
.lol-uikit-dialog-frame { }
.lol-uikit-flat-button { }
.lol-uikit-tooltip { }

/* lc-layer components */
.lc-layer-window-content { }
.lc-flyout-content { }

/* lol-social components */
.lol-social-panel { }
.lol-social-roster { }
.lol-social-chat-window { }

/* lol-parties components */
.lol-parties-game-info-panel { }
.lol-parties-cosmetics-picker { }
```

## CSS Custom Properties (Design Tokens)

### Typography

```css
:root {
    /* Display font (headings, titles) */
    --font-display: 'Beaufort for LOL';
    
    /* Body font (text, descriptions) */
    --font-body: 'Spiegel';
    
    /* Monospace font (code, numbers) */
    --font-mono: 'Roboto Mono';
}
```

### Colors

```css
:root {
    /* Primary gold */
    --color-primary: #c89b3c;
    --color-primary-light: #f0e6d2;
    
    /* Background colors */
    --color-background: #010a13;
    --color-background-light: #0a1428;
    --color-background-dark: #000000;
    
    /* Text colors */
    --color-text: #ffffff;
    --color-text-muted: #a09b8c;
    --color-text-accent: #c89b3c;
    
    /* Status colors */
    --color-success: #00b74f;
    --color-warning: #f0b232;
    --color-error: #e84057;
    --color-info: #0ac8b9;
    
    /* Border colors */
    --color-border: #3b3b3b;
    --color-border-light: #5b5b5b;
}
```

### Spacing

```css
:root {
    /* Spacing scale */
    --spacing-xs: 4px;
    --spacing-sm: 8px;
    --spacing-md: 16px;
    --spacing-lg: 24px;
    --spacing-xl: 32px;
    --spacing-2xl: 48px;
}
```

### Border Radius

```css
:root {
    --radius-sm: 2px;
    --radius-md: 4px;
    --radius-lg: 8px;
    --radius-full: 9999px;
}
```

### Z-Index Scale

```css
:root {
    --z-base: 0;
    --z-dropdown: 100;
    --z-sticky: 200;
    --z-modal: 300;
    --z-tooltip: 400;
    --z-toast: 500;
    --z-overlay: 600;
}
```

## Vendor-Prefixed Properties

```css
/* WebKit-specific */
-webkit-mask: url('mask.svg');
-webkit-font-smoothing: antialiased;
-webkit-user-select: none;
-webkit-appearance: none;

/* Mozilla-specific */
-moz-appearance: none;
-moz-user-select: none;
```

## Common Patterns

### Full-Screen Overlay

```css
.full-page-backdrop {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.8);
    z-index: var(--z-overlay);
}
```

### Scrollable Container

```css
.scrollable-container {
    overflow-y: auto;
    overflow-x: hidden;
    scrollbar-width: thin;
    scrollbar-color: var(--color-border) transparent;
}

.scrollable-container::-webkit-scrollbar {
    width: 6px;
}

.scrollable-container::-webkit-scrollbar-track {
    background: transparent;
}

.scrollable-container::-webkit-scrollbar-thumb {
    background: var(--color-border);
    border-radius: var(--radius-full);
}
```

### Button States

```css
.button {
    /* Base state */
    background: var(--color-primary);
    color: var(--color-background);
    transition: all 0.2s ease;
}

.button:hover {
    /* Hover state */
    background: var(--color-primary-light);
}

.button:active {
    /* Active/pressed state */
    transform: scale(0.98);
}

.button:disabled {
    /* Disabled state */
    opacity: 0.5;
    cursor: not-allowed;
}

.button.is-loading {
    /* Loading state */
    pointer-events: none;
}
```

### Tooltip

```css
.tooltip {
    position: absolute;
    background: var(--color-background-dark);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    padding: var(--spacing-sm);
    font-size: 12px;
    z-index: var(--z-tooltip);
    pointer-events: none;
}

.tooltip::after {
    /* Arrow */
    content: '';
    position: absolute;
    bottom: -6px;
    left: 50%;
    transform: translateX(-50%);
    border-left: 6px solid transparent;
    border-right: 6px solid transparent;
    border-top: 6px solid var(--color-background-dark);
}
```

## Animations

### Transitions

```css
/* Standard transition */
.transition-standard {
    transition: all 0.2s ease;
}

/* Slow transition */
.transition-slow {
    transition: all 0.4s ease;
}

/* Instant (no transition) */
.transition-instant {
    transition: none;
}
```

### Keyframes

```css
/* Fade in */
@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

/* Slide up */
@keyframes slideUp {
    from { 
        opacity: 0;
        transform: translateY(20px);
    }
    to { 
        opacity: 1;
        transform: translateY(0);
    }
}

/* Pulse */
@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
}

/* Spin */
@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}
```

## Responsive Design

The League client runs at fixed resolutions, but some responsive patterns exist:

```css
/* Small screens (client windowed) */
@media (max-width: 1024px) {
    .sidebar {
        width: 200px;
    }
}

/* Large screens (full screen) */
@media (min-width: 1920px) {
    .sidebar {
        width: 300px;
    }
}
```

## Shadow DOM Styles

Components using Shadow DOM have scoped styles:

```css
/* This only applies inside the shadow DOM */
:host {
    display: block;
    font-family: var(--font-body);
}

.content {
    padding: var(--spacing-md);
    color: var(--color-text);
}

/* External CSS cannot affect this component */
```

## Dark Mode

The client is always in dark mode, but some components support light/dark variants:

```css
/* Dark mode (default) */
.theme-dark {
    --color-background: #010a13;
    --color-text: #ffffff;
}

/* Light mode (rare, for specific components) */
.theme-light {
    --color-background: #f5f5f5;
    --color-text: #000000;
}
```
