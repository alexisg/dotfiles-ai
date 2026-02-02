---
paths:
  - "**/*.css"
  - "**/*.scss"
---

# Vanilla CSS

## BEM Naming Convention

```css
/* Block */
.card { }

/* Element (part of block) */
.card__header { }
.card__body { }
.card__footer { }

/* Modifier (variation) */
.card--featured { }
.card--compact { }
.card__header--large { }
```

## File Organization

```
styles/
├── base/
│   ├── reset.css
│   ├── typography.css
│   └── variables.css
├── components/
│   ├── button.css
│   └── card.css
├── layouts/
│   └── grid.css
└── main.css (imports all)
```

## CSS Custom Properties

```css
:root {
  /* Colors */
  --color-primary: #3b82f6;
  --color-text: #1f2937;
  --color-background: #ffffff;
  
  /* Spacing */
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 2rem;
  
  /* Typography */
  --font-sans: system-ui, sans-serif;
  --font-mono: ui-monospace, monospace;
}

.button {
  padding: var(--space-sm) var(--space-md);
  background: var(--color-primary);
}
```

## Media Queries

```css
/* Mobile-first breakpoints */
@media (min-width: 640px) { /* sm */ }
@media (min-width: 768px) { /* md */ }
@media (min-width: 1024px) { /* lg */ }
@media (min-width: 1280px) { /* xl */ }
```

## Avoid

- IDs for styling (use classes)
- !important (specificity issues)
- Deep nesting (max 3 levels)
- Overly specific selectors
