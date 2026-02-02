---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/*.html"
---

# Tailwind CSS

Tailwind is a utility-first CSS framework where you style elements by adding classes directly to your HTML/JSX instead of writing separate CSS files.

**When to use Tailwind:**
- Rapid prototyping and iteration
- Projects where you want consistent spacing/colors without custom CSS
- Teams that prefer seeing styles inline with markup

**When to use something else:**
- You need complex animations (consider vanilla CSS)
- You prefer traditional separation of concerns (consider CSS Modules)

## Class Organization

Order classes consistently:
1. Layout (flex, grid, position)
2. Sizing (w-, h-, p-, m-)
3. Typography (text-, font-)
4. Colors (bg-, text-, border-)
5. Effects (shadow, opacity)
6. States (hover:, focus:, dark:)

```tsx
// Good - organized
<div className="flex items-center gap-4 p-4 text-sm text-gray-700 bg-white rounded-lg shadow hover:shadow-md">

// Avoid - random order
<div className="shadow text-sm flex bg-white p-4 hover:shadow-md rounded-lg gap-4 items-center text-gray-700">
```

## Component Patterns

```tsx
// Extract repeated patterns into variables
const buttonBase = "px-4 py-2 rounded-lg font-medium transition-colors";
const buttonPrimary = `${buttonBase} bg-blue-600 text-white hover:bg-blue-700`;
const buttonSecondary = `${buttonBase} bg-gray-100 text-gray-700 hover:bg-gray-200`;
```

## Responsive Design

Mobile-first approach (styles apply to mobile, then override for larger screens):
```tsx
<div className="p-4 md:p-6 lg:p-8">
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
```

## Dark Mode

Use `dark:` variant consistently:
```tsx
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100">
```

## Custom Values

Prefer design tokens over arbitrary values:
```tsx
// Prefer - uses Tailwind's scale
<div className="p-4 text-sm">

// Avoid (unless necessary) - arbitrary values
<div className="p-[13px] text-[15px]">
```
