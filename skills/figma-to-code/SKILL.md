---
name: figma-to-code
description: Translate Figma designs to React or SwiftUI code. Use when implementing designs from Figma, converting mockups to code, or when the user mentions Figma, design implementation, or design-to-code.
---

# Figma to Code

Translate Figma designs into production-ready React or SwiftUI code.

## Prerequisites

- Figma MCP server connected (check Cursor settings if unavailable)
- Design file open in Figma
- Elements selected for translation

## Workflow

### Step 1: Extract Design Information

If Figma MCP is available, use:
```
get_code_for_selection - Generate code from selected Figma elements
```

Otherwise, ask the user to describe or screenshot the design.

### Step 2: Identify Design Tokens

Extract these values from the design:

**Colors**
- Background colors
- Text colors
- Border colors
- State colors (hover, active, disabled)

**Typography**
- Font family
- Font size
- Font weight
- Line height
- Letter spacing

**Spacing**
- Padding (internal)
- Margin (external)
- Gap (between elements)

**Layout**
- Direction (row/column)
- Alignment
- Distribution

### Step 3: Map to Code

| Figma Property | React/CSS | SwiftUI |
|----------------|-----------|---------|
| Auto Layout (horizontal) | `display: flex` | `HStack` |
| Auto Layout (vertical) | `flex-direction: column` | `VStack` |
| Gap | `gap: Xpx` | `spacing: X` |
| Padding | `padding: Xpx` | `.padding(X)` |
| Corner radius | `border-radius: Xpx` | `.cornerRadius(X)` |
| Fill | `background-color` | `.background()` |
| Stroke | `border` | `.overlay(RoundedRectangle...)` |

### Step 4: Generate Component

Use the component-creator skill patterns, incorporating extracted design values.

### Step 5: Verify Implementation

Compare against design:
- [ ] Colors match exactly
- [ ] Spacing is accurate
- [ ] Typography is correct
- [ ] Responsive behavior works
- [ ] Interactive states included
- [ ] Accessibility maintained

## Common Translations

### Figma Button to React
```tsx
// Figma: Auto Layout, padding 12/24, fill #3B82F6, radius 8
<button className="px-6 py-3 bg-blue-500 rounded-lg text-white font-medium hover:bg-blue-600">
  {label}
</button>
```

### Figma Card to SwiftUI
```swift
// Figma: Auto Layout vertical, padding 16, fill white, shadow, radius 12
VStack(alignment: .leading, spacing: 12) {
    Text(title).font(.headline)
    Text(description).foregroundColor(.secondary)
}
.padding(16)
.background(Color.white)
.cornerRadius(12)
.shadow(radius: 4)
```

## Tips

- Use design tokens instead of hard-coded values
- Create reusable components for repeated patterns
- Match Figma layer names to component/element names
- Preserve design intent, adapt for platform conventions
