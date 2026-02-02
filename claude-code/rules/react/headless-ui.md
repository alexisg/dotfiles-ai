---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# Headless UI

Headless UI is from Tailwind Labs—unstyled, accessible components designed to work seamlessly with Tailwind CSS.

**When to use Headless UI:**
- You're using Tailwind CSS (best integration)
- You want simple, clean APIs
- You need the core components (Menu, Dialog, Listbox, etc.)

**When to use something else:**
- You need more components (Radix has more variety)
- You're not using Tailwind (Radix or Base UI may be better fits)

## Installation

```bash
npm install @headlessui/react
```

## Basic Pattern

```tsx
import { Dialog } from '@headlessui/react';
import { useState } from 'react';

function MyDialog() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>Open</button>
      
      <Dialog open={isOpen} onClose={() => setIsOpen(false)} className="relative z-50">
        <div className="fixed inset-0 bg-black/30" aria-hidden="true" />
        <div className="fixed inset-0 flex items-center justify-center p-4">
          <Dialog.Panel className="bg-white rounded-lg p-6 max-w-md">
            <Dialog.Title className="text-lg font-medium">Title</Dialog.Title>
            <button onClick={() => setIsOpen(false)}>Close</button>
          </Dialog.Panel>
        </div>
      </Dialog>
    </>
  );
}
```

## Render Props Pattern

Headless UI uses render props to expose state:

```tsx
<Menu.Item>
  {({ active, disabled }) => (
    <button className={active ? 'bg-blue-500' : ''}>
      Item
    </button>
  )}
</Menu.Item>
```

## Transitions

```tsx
import { Transition } from '@headlessui/react';

<Transition
  show={isOpen}
  enter="transition duration-100 ease-out"
  enterFrom="transform scale-95 opacity-0"
  enterTo="transform scale-100 opacity-100"
  leave="transition duration-75 ease-out"
  leaveFrom="transform scale-100 opacity-100"
  leaveTo="transform scale-95 opacity-0"
>
  <div>Animated content</div>
</Transition>
```
