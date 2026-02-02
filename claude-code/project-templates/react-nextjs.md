# Project Context

Next.js application with App Router.

## Tech Stack

- Next.js 14+ (App Router)
- TypeScript
- React 18+
- [CSS Framework: Tailwind / CSS Modules / etc.]

## Key Directories

- `app/` - Routes and pages (App Router)
- `components/` - Reusable UI components
- `lib/` - Utilities and helpers
- `public/` - Static assets

## Conventions

### Components
- Server Components by default
- Add `'use client'` only when needed (hooks, events, browser APIs)
- Colocate components with their routes when route-specific

### Data Fetching
- Fetch in Server Components directly
- Use Server Actions for mutations
- Cache with `fetch` options or `unstable_cache`

### File Naming
- `page.tsx` - Route pages
- `layout.tsx` - Shared layouts
- `loading.tsx` - Loading states
- `error.tsx` - Error boundaries

## Commands

```bash
npm run dev      # Development server
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Environment Variables

- `.env.local` - Local development (gitignored)
- `.env` - Shared defaults
- Prefix with `NEXT_PUBLIC_` for client-side access

## Notes

[Add project-specific notes, API endpoints, third-party integrations, etc.]
