---
paths:
  - "**/*.css"
  - "**/*.scss"
---

# Vanilla CSS

Plain CSS (or SCSS) without frameworks. You have full control but need to manage organization yourself.

**When to use vanilla CSS:**
- Small projects or prototypes
- You need full control over every detail
- Complex animations and transitions
- Learning CSS fundamentals

**When to use something else:**
- Large projects with many contributors (consider CSS Modules for scoping)
- Rapid iteration (Tailwind is faster)

## BEM Naming Convention

BEM (Block, Element, Modifier) prevents naming conflicts:

```css
/* Block - the component itself */
.card { }

/* Element - part of the block (use double underscore) */
.card__header { }
.card__body { }
.card__footer { }

/* Modifier - variation of block or element (use double hyphen) */
.card--featured { }
.card--compact { }
.card__header--large { }
```

## CSS Custom Properties (Variables)

Define your design tokens in `:root`:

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

## File Organization

```
styles/
├── base/
│   ├── reset.css       # CSS reset/normalize
│   ├── typography.css  # Font styles
│   └── variables.css   # CSS custom properties
├── components/
│   ├── button.css
│   └── card.css
├── layouts/
│   └── grid.css
└── main.css           # Imports all the above
```

## Media Queries

Mobile-first breakpoints:

```css
/* Base styles (mobile) */
.container { padding: 1rem; }

/* Tablet and up */
@media (min-width: 768px) {
  .container { padding: 2rem; }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .container { padding: 3rem; }
}
```

## Avoid

- **IDs for styling** - Use classes (IDs have too high specificity)
- **!important** - Fix the specificity issue instead
- **Deep nesting** - Keep selectors at 3 levels max
- **Overly specific selectors** - `.nav ul li a` is fragile
