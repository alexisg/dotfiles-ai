---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# Radix UI

Radix UI provides unstyled, accessible component primitives. You get the behavior and accessibility—you add the styling.

**When to use Radix UI:**
- You want full control over styling
- Accessibility is important (Radix handles it for you)
- Building a custom design system
- You need specific components (Dialog, Dropdown, Tabs, etc.)

**When to use something else:**
- You want pre-styled components (consider shadcn/ui which uses Radix)
- You're using Tailwind and want tighter integration (consider Headless UI)

## Installation

```bash
# Install individual components as needed
npm install @radix-ui/react-dialog
npm install @radix-ui/react-dropdown-menu
npm install @radix-ui/react-tabs
```

## Basic Pattern

Radix components use a compound component pattern:

```tsx
import * as Dialog from '@radix-ui/react-dialog';

function MyDialog() {
  return (
    <Dialog.Root>
      <Dialog.Trigger>Open</Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50" />
        <Dialog.Content className="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-white p-6 rounded-lg">
          <Dialog.Title>Dialog Title</Dialog.Title>
          <Dialog.Description>Dialog description here.</Dialog.Description>
          <Dialog.Close>Close</Dialog.Close>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

## Styling with Data Attributes

Radix exposes state via `data-*` attributes:

```css
[data-state="open"] { /* when open */ }
[data-state="closed"] { /* when closed */ }
[data-state="active"] { /* when active (tabs) */ }
[data-highlighted] { /* when item is highlighted */ }
```

With Tailwind:
```tsx
<Tabs.Trigger className="data-[state=active]:bg-blue-500 data-[state=active]:text-white">
```

## Accessibility Notes

- Radix handles ARIA attributes automatically
- Keyboard navigation is built-in
- Focus management is automatic
- You don't need to add `aria-*` attributes manually
