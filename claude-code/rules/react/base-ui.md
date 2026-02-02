---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# Base UI

Base UI is a library of headless ("unstyled") React components from the MUI team. Similar to Radix, you get accessible behavior without imposed styling.

**When to use Base UI:**
- You want headless components with a simpler API than Radix
- You're already using MUI and want consistency
- You prefer hooks-based API options

**When to use something else:**
- You want the Radix ecosystem/community (larger)
- You need more component variety (Radix has more primitives)

## Installation

```bash
npm install @base-ui-components/react
```

## Basic Pattern

```tsx
import { Dialog } from '@base-ui-components/react/dialog';

<Dialog.Root>
  <Dialog.Trigger className="px-4 py-2 bg-blue-500 text-white rounded">
    Open Dialog
  </Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Backdrop className="fixed inset-0 bg-black/50" />
    <Dialog.Popup className="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-white p-6 rounded-lg">
      <Dialog.Title className="text-lg font-semibold">Title</Dialog.Title>
      <Dialog.Description>Description text here.</Dialog.Description>
      <Dialog.Close className="mt-4 px-4 py-2 bg-gray-200 rounded">
        Close
      </Dialog.Close>
    </Dialog.Popup>
  </Dialog.Portal>
</Dialog.Root>
```

## Styling with Data Attributes

```css
[data-selected] { /* selected state */ }
[data-disabled] { /* disabled state */ }
[data-open] { /* open state */ }
```

## Differences from Radix

| Feature | Base UI | Radix |
|---------|---------|-------|
| API style | Simpler, flatter | More nested compound components |
| State attributes | `data-selected`, `data-open` | `data-state="active"` |
| Ecosystem | Newer, smaller | Larger, more resources |
