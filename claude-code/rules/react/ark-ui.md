---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# Ark UI

Ark UI is a headless component library from the Chakra UI team. It provides unstyled, accessible primitives with a clean, modern API.

**When to use Ark UI:**
- You want a modern, well-designed API
- You need state machine-based components (predictable behavior)
- You're familiar with Chakra UI patterns
- You want framework-agnostic components (also works with Vue/Solid)

**When to use something else:**
- You want a larger ecosystem (Radix has more community resources)
- You're already invested in another headless library

## Installation

```bash
npm install @ark-ui/react
```

## Basic Pattern

```tsx
import { Dialog } from '@ark-ui/react';

function MyDialog() {
  return (
    <Dialog.Root>
      <Dialog.Trigger className="px-4 py-2 bg-blue-500 text-white rounded">
        Open Dialog
      </Dialog.Trigger>
      <Dialog.Backdrop className="fixed inset-0 bg-black/50" />
      <Dialog.Positioner className="fixed inset-0 flex items-center justify-center">
        <Dialog.Content className="bg-white p-6 rounded-lg max-w-md">
          <Dialog.Title className="text-lg font-semibold">Title</Dialog.Title>
          <Dialog.Description className="text-gray-600 mt-2">
            Description text here.
          </Dialog.Description>
          <Dialog.CloseTrigger className="mt-4 px-4 py-2 bg-gray-200 rounded">
            Close
          </Dialog.CloseTrigger>
        </Dialog.Content>
      </Dialog.Positioner>
    </Dialog.Root>
  );
}
```

## Data Attributes

```css
[data-state="open"] { /* open state */ }
[data-state="closed"] { /* closed state */ }
[data-selected] { /* selected state */ }
[data-highlighted] { /* highlighted/focused */ }
```

## Context Hook Pattern

```tsx
import { Dialog } from '@ark-ui/react';

function DialogContent() {
  const dialog = Dialog.useContext();
  return (
    <button onClick={() => dialog.setOpen(false)}>Close</button>
  );
}
```
