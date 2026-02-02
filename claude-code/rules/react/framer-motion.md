---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# Framer Motion

Framer Motion is the go-to animation library for React. It makes complex animations simple with a declarative API.

**When to use Framer Motion:**
- You need smooth, physics-based animations
- Page transitions and layout animations
- Gesture-based interactions (drag, hover, tap)
- Complex animation sequences

**When to use something else:**
- Simple CSS transitions are enough (use Tailwind's `transition-*`)
- Performance-critical animations (consider CSS or GSAP)

## Installation

```bash
npm install framer-motion
```

## Basic Animation

```tsx
import { motion } from 'framer-motion';

<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.3 }}
>
  Fades in and slides up
</motion.div>
```

## Common Patterns

### Scale on Hover

```tsx
<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
>
  Click me
</motion.button>
```

### Exit Animation

```tsx
import { AnimatePresence, motion } from 'framer-motion';

<AnimatePresence>
  {isOpen && (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
    >
      Content
    </motion.div>
  )}
</AnimatePresence>
```

### Staggered Children

```tsx
const container = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: { staggerChildren: 0.1 },
  },
};

const item = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0 },
};

<motion.ul variants={container} initial="hidden" animate="show">
  {items.map((i) => (
    <motion.li key={i} variants={item}>{i}</motion.li>
  ))}
</motion.ul>
```

### Layout Animation

```tsx
<motion.div layout>
  {expanded && <div>Extra content</div>}
</motion.div>
```

## Performance Tips

1. Prefer `transform` properties (`x`, `y`, `scale`, `rotate`) - GPU-accelerated
2. Avoid animating `width`/`height` - use `scale` instead
3. Use `layout` sparingly - powerful but expensive
