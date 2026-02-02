---
paths:
  - "src/**/*.tsx"
  - "src/**/*.ts"
  - "vite.config.ts"
---

# Vite React Patterns

## Project Structure

```
src/
├── components/     # Reusable UI components
├── hooks/          # Custom hooks
├── pages/          # Route components (if using router)
├── utils/          # Helper functions
├── types/          # TypeScript types
├── assets/         # Static assets (imported)
└── App.tsx         # Root component
```

## Environment Variables

```tsx
// Must be prefixed with VITE_
const apiUrl = import.meta.env.VITE_API_URL;

// Type augmentation in vite-env.d.ts
interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}
```

## Asset Handling

```tsx
// Import assets for hashed URLs
import logo from './assets/logo.svg';

// Public folder for static assets (no processing)
<img src="/static-image.png" />
```

## Path Aliases

```typescript
// vite.config.ts
export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});

// Usage
import { Button } from '@/components/Button';
```

## Build Optimization

- Use dynamic imports for code splitting
- Configure `build.rollupOptions` for manual chunks
- Use `optimizeDeps.include` for large dependencies
