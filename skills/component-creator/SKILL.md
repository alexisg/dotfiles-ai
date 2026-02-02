---
name: component-creator
description: Generate accessible React or SwiftUI components with proper structure. Use when creating new UI components, building component libraries, or when the user asks to create a component, button, card, form, or similar UI element.
---

# Component Creator

Create well-structured, accessible components for React or SwiftUI.

## Workflow

1. **Determine framework** - Ask if not clear:
   - React (with TypeScript)
   - SwiftUI (iOS or macOS)

2. **Gather requirements**:
   - Component name and purpose
   - Props/parameters needed
   - Interactive states (hover, focus, disabled)
   - Styling approach (for React: Tailwind, CSS Modules, vanilla)

3. **Generate component** using templates below

4. **Verify accessibility** using checklist

## React Component Template

```tsx
import { forwardRef } from 'react';

interface ComponentNameProps {
  /** Description of prop */
  label: string;
  /** Optional click handler */
  onClick?: () => void;
  /** Disabled state */
  disabled?: boolean;
  /** Additional CSS classes */
  className?: string;
}

export const ComponentName = forwardRef<HTMLButtonElement, ComponentNameProps>(
  ({ label, onClick, disabled = false, className = '' }, ref) => {
    return (
      <button
        ref={ref}
        type="button"
        onClick={onClick}
        disabled={disabled}
        className={className}
        aria-disabled={disabled}
      >
        {label}
      </button>
    );
  }
);

ComponentName.displayName = 'ComponentName';
```

## SwiftUI Component Template

```swift
import SwiftUI

struct ComponentName: View {
    // MARK: - Properties
    let title: String
    var action: (() -> Void)?
    var isDisabled: Bool = false
    
    // MARK: - State
    @State private var isHovered = false
    
    // MARK: - Body
    var body: some View {
        Button(action: { action?() }) {
            Text(title)
                .padding()
        }
        .disabled(isDisabled)
        .accessibilityLabel(title)
    }
}

// MARK: - Preview
#Preview {
    ComponentName(title: "Example")
}
```

## Accessibility Checklist

- [ ] Keyboard accessible (Tab, Enter, Space)
- [ ] Focus indicator visible
- [ ] Appropriate ARIA attributes / accessibility modifiers
- [ ] Color contrast meets WCAG AA (4.5:1 for text)
- [ ] Touch target minimum 44x44 points
- [ ] Disabled state communicated to assistive tech
- [ ] Error states announced

## File Naming

**React:**
```
components/
├── ComponentName/
│   ├── ComponentName.tsx
│   ├── ComponentName.test.tsx
│   └── index.ts
```

**SwiftUI:**
```
Views/
├── ComponentName.swift
```
