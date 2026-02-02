---
paths:
  - "app/**/*.tsx"
  - "app/**/*.ts"
---

# Next.js App Router

Next.js is a React framework that adds routing, server-side rendering, and other features. The App Router (in the `app/` folder) is the modern way to build Next.js apps.

**When to use Next.js:**
- You need SEO-friendly pages (server rendering)
- You want file-based routing (pages created from folder structure)
- You're building a full website, not just a web app
- You need API routes in the same project

**When to use Vite instead:**
- Pure client-side app (no SEO needs)
- Simpler setup with fewer concepts
- You'll deploy the API separately

## Server vs Client Components

**Default to Server Components** - they run on the server, not in the browser.

Only add `'use client'` when you need:
- `useState`, `useEffect`, or other hooks
- Event handlers (onClick, onChange)
- Browser-only APIs
- Third-party client libraries

```tsx
// This runs on the server (default)
export default function Page() {
  return <div>Hello</div>;
}

// This runs in the browser
'use client'
export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

## File Conventions

Files in `app/` have special meanings:

```
app/
├── layout.tsx      # Wraps all pages (header, footer)
├── page.tsx        # The actual page content
├── loading.tsx     # Shown while page loads
├── error.tsx       # Shown when something breaks
├── not-found.tsx   # 404 page
└── [slug]/         # Dynamic route (e.g., /posts/my-post)
    └── page.tsx
```

## Data Fetching

In Server Components, you can fetch data directly:

```tsx
// This runs on the server
async function Page() {
  const data = await fetch('https://api.example.com/data');
  return <div>{data.title}</div>;
}
```

## Server Actions

Handle form submissions without API routes:

```tsx
// In your component or a separate file
'use server'

async function submitForm(formData: FormData) {
  const name = formData.get('name');
  await db.insert({ name });
  revalidatePath('/'); // Refresh the page data
}
```

## Page Metadata

Set the page title and description:

```tsx
export const metadata = {
  title: 'Page Title',
  description: 'Page description for SEO',
};
```
