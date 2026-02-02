# Design Tokens Reference

Design tokens are the building blocks of your visual design: colors, spacing, typography, and more. Using tokens instead of hard-coded values makes your design consistent and easy to update.

## Color System

### CSS Custom Properties

```css
:root {
  /* Primary brand colors */
  --color-primary: #3b82f6;
  --color-primary-hover: #2563eb;
  --color-primary-light: #dbeafe;
  
  /* Neutral/gray scale */
  --color-gray-50: #f9fafb;
  --color-gray-100: #f3f4f6;
  --color-gray-200: #e5e7eb;
  --color-gray-300: #d1d5db;
  --color-gray-400: #9ca3af;
  --color-gray-500: #6b7280;
  --color-gray-600: #4b5563;
  --color-gray-700: #374151;
  --color-gray-800: #1f2937;
  --color-gray-900: #111827;
  
  /* Semantic colors */
  --color-success: #22c55e;
  --color-warning: #f59e0b;
  --color-error: #ef4444;
  --color-info: #3b82f6;
  
  /* Text colors */
  --color-text-primary: var(--color-gray-900);
  --color-text-secondary: var(--color-gray-600);
  --color-text-muted: var(--color-gray-400);
  
  /* Background colors */
  --color-bg-primary: #ffffff;
  --color-bg-secondary: var(--color-gray-50);
  --color-bg-tertiary: var(--color-gray-100);
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-text-primary: var(--color-gray-100);
    --color-text-secondary: var(--color-gray-400);
    --color-bg-primary: var(--color-gray-900);
    --color-bg-secondary: var(--color-gray-800);
  }
}
```

### Tailwind Config

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: '#3b82f6',
          hover: '#2563eb',
          light: '#dbeafe',
        },
        success: '#22c55e',
        warning: '#f59e0b',
        error: '#ef4444',
      },
    },
  },
};
```

## Spacing Scale

A consistent spacing scale based on 4px increments:

### CSS Custom Properties

```css
:root {
  --space-0: 0;
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-5: 1.25rem;  /* 20px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */
  --space-10: 2.5rem;  /* 40px */
  --space-12: 3rem;    /* 48px */
  --space-16: 4rem;    /* 64px */
}
```

### Usage Examples

```css
.card {
  padding: var(--space-4);          /* 16px */
  margin-bottom: var(--space-6);    /* 24px */
}

.card__header {
  padding-bottom: var(--space-3);   /* 12px */
}
```

### Tailwind Equivalents

| Token | Tailwind | Value |
|-------|----------|-------|
| --space-1 | p-1, m-1 | 4px |
| --space-2 | p-2, m-2 | 8px |
| --space-3 | p-3, m-3 | 12px |
| --space-4 | p-4, m-4 | 16px |
| --space-6 | p-6, m-6 | 24px |
| --space-8 | p-8, m-8 | 32px |

## Typography Scale

### CSS Custom Properties

```css
:root {
  /* Font families */
  --font-sans: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, 'SF Mono', Menlo, monospace;
  
  /* Font sizes */
  --text-xs: 0.75rem;    /* 12px */
  --text-sm: 0.875rem;   /* 14px */
  --text-base: 1rem;     /* 16px */
  --text-lg: 1.125rem;   /* 18px */
  --text-xl: 1.25rem;    /* 20px */
  --text-2xl: 1.5rem;    /* 24px */
  --text-3xl: 1.875rem;  /* 30px */
  --text-4xl: 2.25rem;   /* 36px */
  
  /* Font weights */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
  
  /* Line heights */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
}
```

### Typography Classes

```css
.text-heading-1 {
  font-size: var(--text-4xl);
  font-weight: var(--font-bold);
  line-height: var(--leading-tight);
}

.text-heading-2 {
  font-size: var(--text-3xl);
  font-weight: var(--font-semibold);
  line-height: var(--leading-tight);
}

.text-body {
  font-size: var(--text-base);
  font-weight: var(--font-normal);
  line-height: var(--leading-normal);
}

.text-small {
  font-size: var(--text-sm);
  font-weight: var(--font-normal);
  line-height: var(--leading-normal);
}
```

## Border Radius

```css
:root {
  --radius-none: 0;
  --radius-sm: 0.25rem;   /* 4px - subtle rounding */
  --radius-md: 0.375rem;  /* 6px - default */
  --radius-lg: 0.5rem;    /* 8px - buttons, inputs */
  --radius-xl: 0.75rem;   /* 12px - cards */
  --radius-2xl: 1rem;     /* 16px - modals */
  --radius-full: 9999px;  /* Fully round (pills, avatars) */
}
```

## Shadows

```css
:root {
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1);
}
```

## Breakpoints

Standard responsive breakpoints:

```css
/* Mobile first - default styles apply to mobile */

/* Tablet */
@media (min-width: 768px) { }

/* Desktop */
@media (min-width: 1024px) { }

/* Large desktop */
@media (min-width: 1280px) { }
```

### Tailwind Breakpoints

| Prefix | Min Width | Common Use |
|--------|-----------|------------|
| (none) | 0px | Mobile |
| sm: | 640px | Large phones |
| md: | 768px | Tablets |
| lg: | 1024px | Laptops |
| xl: | 1280px | Desktops |
| 2xl: | 1536px | Large screens |

## Complete Example

A button using design tokens:

```css
.button {
  /* Spacing */
  padding: var(--space-2) var(--space-4);
  
  /* Typography */
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  
  /* Colors */
  background-color: var(--color-primary);
  color: white;
  
  /* Shape */
  border-radius: var(--radius-lg);
  
  /* Effects */
  box-shadow: var(--shadow-sm);
  transition: all 0.2s ease;
}

.button:hover {
  background-color: var(--color-primary-hover);
  box-shadow: var(--shadow-md);
}
```

Tailwind equivalent:

```tsx
<button className="px-4 py-2 text-sm font-medium bg-primary text-white rounded-lg shadow-sm hover:bg-primary-hover hover:shadow-md transition-all">
  Click me
</button>
```
