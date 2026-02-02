---
paths:
  - "src/**/*.tsx"
  - "src/**/*.ts"
  - "vite.config.ts"
---

# Vite React

Vite is a fast build tool for React apps. It's simpler than Next.js—just React without the extra features.

**When to use Vite:**
- Client-side single-page apps (SPAs)
- Dashboards, admin panels, internal tools
- You want a simpler mental model (just React)
- You'll handle routing with React Router or similar

**When to use Next.js instead:**
- You need SEO (server-side rendering)
- You want file-based routing built-in
- You need API routes in the same project

## Project Structure

```
src/
├── components/     # Reusable UI components
├── hooks/          # Custom React hooks
├── pages/          # Route components (if using React Router)
├── utils/          # Helper functions
├── types/          # TypeScript types
├── assets/         # Images, fonts (these get processed)
└── App.tsx         # Root component
```

## Environment Variables

Variables must start with `VITE_` to be available in your code:

```tsx
// In your code
const apiUrl = import.meta.env.VITE_API_URL;
```

```bash
# In .env file
VITE_API_URL=https://api.example.com
```

## Importing Assets

```tsx
// Import for processed/hashed URLs
import logo from './assets/logo.svg';
<img src={logo} />

// Public folder for static assets (no processing)
<img src="/static-image.png" />
```

## Path Aliases

Avoid long relative imports with `@/`:

```typescript
// vite.config.ts
export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

```tsx
// Now you can write
import { Button } from '@/components/Button';
// Instead of
import { Button } from '../../../components/Button';
```

## Development

```bash
npm run dev      # Start dev server (usually port 5173)
npm run build    # Build for production
npm run preview  # Preview production build locally
```
