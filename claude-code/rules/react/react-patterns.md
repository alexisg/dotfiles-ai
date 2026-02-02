---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# React Patterns

## Component Structure

```tsx
// 1. Imports
import { useState, useCallback } from 'react';

// 2. Types
interface Props {
  title: string;
  onAction?: () => void;
}

// 3. Component
export function MyComponent({ title, onAction }: Props) {
  // Hooks first
  const [state, setState] = useState(false);
  
  // Callbacks
  const handleClick = useCallback(() => {
    setState(true);
    onAction?.();
  }, [onAction]);
  
  // Render
  return <button onClick={handleClick}>{title}</button>;
}
```

## Hooks Best Practices

- Extract reusable logic into custom hooks (`useX` naming)
- Keep hooks at top level, never conditional
- Memoize expensive computations with `useMemo`
- Memoize callbacks passed to children with `useCallback`

## State Management

- Start with local state (`useState`)
- Lift state only when needed for sibling communication
- Use context for truly global state (theme, auth)
- Consider external state for complex apps (Zustand, Jotai)

## Props

- Destructure props in function signature
- Use TypeScript interfaces for prop types
- Prefer composition over prop drilling
- Use `children` for flexible layouts

## Performance

- Use React.memo for expensive pure components
- Avoid inline object/array creation in JSX
- Split large components for better re-render boundaries
