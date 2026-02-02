---
paths:
  - "**/*.module.css"
  - "**/*.module.scss"
---

# CSS Modules

## File Naming

```
Component.tsx
Component.module.css
```

## Class Naming

Use camelCase for class names (they become JS properties):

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
import styles from './Component.module.css';

<div className={styles.container}>
  <h1 className={styles.headerTitle}>Title</h1>
</div>
```

## Composing Styles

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

```tsx
import cn from 'classnames'; // or clsx

<div className={cn(styles.item, {
  [styles.isActive]: isActive,
  [styles.isDisabled]: disabled,
})}>
```

## Global Styles

```css
/* For truly global styles */
:global(.some-global-class) {
  /* styles */
}

/* Or scope to component */
.wrapper :global(.external-lib-class) {
  /* override external library styles */
}
```
