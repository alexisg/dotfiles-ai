---
paths:
  - "app/**/*.tsx"
  - "app/**/*.ts"
---

# Next.js App Router

## Server vs Client Components

**Default to Server Components** - they're the default and more performant.

Use Client Components (`'use client'`) only when you need:
- useState, useEffect, or other hooks
- Event handlers (onClick, onChange)
- Browser-only APIs
- Third-party client libraries

## File Conventions

```
app/
├── layout.tsx      # Shared UI wrapper
├── page.tsx        # Route UI
├── loading.tsx     # Loading state
├── error.tsx       # Error boundary
├── not-found.tsx   # 404 page
└── [slug]/         # Dynamic route
    └── page.tsx
```

## Data Fetching

```tsx
// Server Component - fetch directly
async function Page() {
  const data = await fetch('https://api.example.com/data');
  return <div>{data.title}</div>;
}

// With caching options
const data = await fetch(url, {
  cache: 'force-cache',  // Default, cached
  next: { revalidate: 60 }  // ISR, revalidate every 60s
});
```

## Server Actions

```tsx
// In server component or separate file
'use server'

async function submitForm(formData: FormData) {
  const name = formData.get('name');
  await db.insert({ name });
  revalidatePath('/');
}
```

## Metadata

```tsx
export const metadata = {
  title: 'Page Title',
  description: 'Page description',
};
```
