# Project Context

React application built with Vite.

## Tech Stack

- React 18+
- TypeScript
- Vite
- [CSS Framework: Tailwind / CSS Modules / etc.]
- [Router: React Router / TanStack Router / etc.]

## Key Directories

- `src/` - Source code
  - `components/` - Reusable UI components
  - `hooks/` - Custom React hooks
  - `pages/` - Route components
  - `utils/` - Helper functions
  - `types/` - TypeScript types
- `public/` - Static assets (unprocessed)

## Conventions

### Components
- Functional components with TypeScript
- Props interfaces defined above component
- Custom hooks for reusable logic

### Imports
- Use `@/` alias for `src/` directory
- Group: external, internal, relative, styles

### File Naming
- Components: `PascalCase.tsx`
- Hooks: `useHookName.ts`
- Utils: `camelCase.ts`

## Commands

```bash
npm run dev      # Development server (port 5173)
npm run build    # Production build
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

## Environment Variables

- `.env.local` - Local development (gitignored)
- `.env` - Shared defaults
- Prefix with `VITE_` for client access
- Access via `import.meta.env.VITE_*`

## Notes

[Add project-specific notes, API endpoints, state management approach, etc.]
