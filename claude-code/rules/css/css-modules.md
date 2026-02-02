---
paths:
  - "**/*.module.css"
  - "**/*.module.scss"
---

# CSS Modules

CSS Modules let you write traditional CSS but with automatic scoping—class names are made unique so they won't conflict with styles elsewhere in your app.

**When to use CSS Modules:**
- You prefer writing traditional CSS
- You want clear separation between styles and markup
- You need complex selectors or animations

**When to use something else:**
- Rapid prototyping (Tailwind is faster)
- Very simple styling needs (vanilla CSS might be simpler)

## File Naming

Keep CSS Modules next to their components:
```
Button.tsx
Button.module.css
```

## Class Naming

Use camelCase for class names (they become JavaScript properties):

```css
/* Component.module.css */
.container {
  display: flex;
}

.headerTitle {
  font-size: 1.5rem;
}

.isActive {
  color: blue;
}
```

```tsx
// In your component
import styles from './Component.module.css';

<div className={styles.container}>
  <h1 className={styles.headerTitle}>Title</h1>
</div>
```

## Composing Styles

Reuse base styles with `composes`:

```css
.button {
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
}

.primary {
  composes: button;
  background: blue;
  color: white;
}

.secondary {
  composes: button;
  background: gray;
}
```

## Conditional Classes

Use `classnames` or `clsx` library:

```tsx
import cn from 'classnames'; // or clsx

<div className={cn(styles.item, {
  [styles.isActive]: isActive,
  [styles.isDisabled]: disabled,
})}>
```

## Global Styles

For styles that need to escape scoping:

```css
/* Truly global styles */
:global(.some-global-class) {
  /* styles */
}

/* Override external library styles */
.wrapper :global(.external-lib-class) {
  color: red;
}
```
