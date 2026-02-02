# CSS Patterns Reference

Copy-paste patterns for common CSS/Tailwind implementations.

## Layout Patterns

### Flexbox Center

```css
/* CSS */
.center {
  display: flex;
  align-items: center;
  justify-content: center;
}
```

```tsx
// Tailwind
<div className="flex items-center justify-center">
```

### Flexbox Space Between

```css
/* CSS */
.space-between {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
```

```tsx
// Tailwind
<div className="flex items-center justify-between">
```

### CSS Grid Auto-fit

```css
/* CSS */
.grid-auto {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
}
```

```tsx
// Tailwind (with arbitrary values)
<div className="grid grid-cols-[repeat(auto-fit,minmax(300px,1fr))] gap-4">
```

### Responsive Grid

```css
/* CSS */
.responsive-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 768px) {
  .responsive-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .responsive-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

```tsx
// Tailwind
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
```

## Component Patterns

### Card

```css
/* CSS */
.card {
  padding: 1.5rem;
  background: white;
  border-radius: 0.75rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}
```

```tsx
// Tailwind
<div className="p-6 bg-white rounded-xl shadow-sm">
```

### Button Variants

```css
/* CSS */
.btn {
  padding: 0.5rem 1rem;
  font-weight: 500;
  border-radius: 0.5rem;
  transition: all 0.2s;
}

.btn-primary {
  background: #3b82f6;
  color: white;
}

.btn-primary:hover {
  background: #2563eb;
}

.btn-secondary {
  background: #f3f4f6;
  color: #374151;
}

.btn-secondary:hover {
  background: #e5e7eb;
}
```

```tsx
// Tailwind
<button className="px-4 py-2 font-medium rounded-lg bg-blue-500 text-white hover:bg-blue-600 transition-colors">
  Primary
</button>

<button className="px-4 py-2 font-medium rounded-lg bg-gray-100 text-gray-700 hover:bg-gray-200 transition-colors">
  Secondary
</button>
```

### Input Field

```css
/* CSS */
.input {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 1px solid #d1d5db;
  border-radius: 0.5rem;
  font-size: 1rem;
}

.input:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}
```

```tsx
// Tailwind
<input className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20" />
```

### Badge

```css
/* CSS */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 0.25rem 0.75rem;
  font-size: 0.75rem;
  font-weight: 500;
  border-radius: 9999px;
}

.badge-success {
  background: #dcfce7;
  color: #166534;
}

.badge-warning {
  background: #fef3c7;
  color: #92400e;
}

.badge-error {
  background: #fee2e2;
  color: #991b1b;
}
```

```tsx
// Tailwind
<span className="inline-flex items-center px-3 py-1 text-xs font-medium rounded-full bg-green-100 text-green-800">
  Success
</span>
```

## Typography

### Responsive Typography

```css
/* CSS */
.heading {
  font-size: 1.5rem;
  font-weight: 700;
  line-height: 1.2;
}

@media (min-width: 768px) {
  .heading {
    font-size: 2rem;
  }
}

@media (min-width: 1024px) {
  .heading {
    font-size: 2.5rem;
  }
}
```

```tsx
// Tailwind
<h1 className="text-2xl md:text-3xl lg:text-4xl font-bold leading-tight">
```

### Text Truncation

```css
/* Single line */
.truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* Multi-line (with line-clamp) */
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

```tsx
// Tailwind
<p className="truncate">Single line truncate</p>
<p className="line-clamp-2">Multi-line truncate with two lines</p>
```

## Animations

### Fade In

```css
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-in {
  animation: fadeIn 0.3s ease-out;
}
```

### Spin

```css
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.spin {
  animation: spin 1s linear infinite;
}
```

```tsx
// Tailwind
<div className="animate-spin">
```

### Pulse

```css
@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

.pulse {
  animation: pulse 2s ease-in-out infinite;
}
```

```tsx
// Tailwind
<div className="animate-pulse">
```

## Dark Mode

### CSS Variables Approach

```css
:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f3f4f6;
  --text-primary: #111827;
  --text-secondary: #6b7280;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary: #111827;
    --bg-secondary: #1f2937;
    --text-primary: #f9fafb;
    --text-secondary: #9ca3af;
  }
}

.card {
  background: var(--bg-primary);
  color: var(--text-primary);
}
```

### Tailwind Dark Mode

```tsx
// Tailwind with dark: variant
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100">
  <p className="text-gray-600 dark:text-gray-400">
    Secondary text
  </p>
</div>
```

## Utility Classes

### Visually Hidden (Screen Reader Only)

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

```tsx
// Tailwind
<span className="sr-only">Screen reader text</span>
```

### Aspect Ratio

```css
.aspect-video {
  aspect-ratio: 16 / 9;
}

.aspect-square {
  aspect-ratio: 1 / 1;
}
```

```tsx
// Tailwind
<div className="aspect-video">
<div className="aspect-square">
```

### Container with Max Width

```css
.container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}
```

```tsx
// Tailwind
<div className="w-full max-w-6xl mx-auto px-4">
```
