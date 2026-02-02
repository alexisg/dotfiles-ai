---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "components/ui/**"
---

# shadcn/ui

shadcn/ui is not a component library—it's a collection of beautifully designed, accessible components you copy into your project. Built on Radix UI + Tailwind CSS.

**When to use shadcn/ui:**
- You want beautiful, accessible components immediately
- You need full control (you own the code)
- You're using Tailwind CSS
- You want to customize without fighting a library

**When to use something else:**
- You don't want to manage component code yourself
- You're not using Tailwind

## Setup

```bash
npx shadcn@latest init
npx shadcn@latest add button dialog dropdown-menu
```

Components are copied to `components/ui/`.

## Using Components

```tsx
import { Button } from "@/components/ui/button";
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog";

function Example() {
  return (
    <Dialog>
      <DialogTrigger asChild>
        <Button variant="outline">Open Dialog</Button>
      </DialogTrigger>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>Dialog Title</DialogTitle>
        </DialogHeader>
        <p>Dialog body content.</p>
      </DialogContent>
    </Dialog>
  );
}
```

## Button Variants

```tsx
<Button>Default</Button>
<Button variant="secondary">Secondary</Button>
<Button variant="destructive">Destructive</Button>
<Button variant="outline">Outline</Button>
<Button variant="ghost">Ghost</Button>
```

## Theming

Edit CSS variables in `globals.css`:

```css
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 222.2 47.4% 11.2%;
}
```
