---
paths:
  - "**/*.tsx"
  - "**/*.css"
---

# Figma Design Workflow

This rule helps translate Figma designs into code. When you have the Figma MCP (Model Context Protocol) connected, the AI can directly read your Figma files.

**What is MCP?** It's a way for AI assistants to connect to external tools. With Figma MCP, the AI can see your selected Figma elements and help translate them to code.

## Using Figma MCP

When connected, ask the AI to use these capabilities:

### Generate Code from Selection
1. Select elements in Figma
2. Ask: "Generate code for the selected Figma elements"
3. Review and adapt the generated code

### Create Design System Rules
Ask: "Create design system rules from my Figma file" to generate AI rules that match your design tokens.

### Code Connect
Ask: "Map this Figma component to my code" to link Figma components to your codebase.

## Without MCP (Manual Workflow)

If MCP isn't connected, describe or screenshot the design and extract:
1. Colors (exact hex values)
2. Spacing (padding, margins, gaps)
3. Typography (font, size, weight, line-height)
4. Layout (direction, alignment)

## Design-to-Code Translation

| Figma | CSS/React |
|-------|-----------|
| Auto Layout (horizontal) | `display: flex` or `flex-direction: row` |
| Auto Layout (vertical) | `flex-direction: column` |
| Gap between items | `gap: Xpx` |
| Padding | `padding: Xpx` |
| Corner radius | `border-radius: Xpx` |
| Fill | `background-color` |
| Stroke | `border` |

## Best Practices

### Spacing
- Use consistent spacing scale: 4, 8, 12, 16, 24, 32, 48, 64
- Map Figma spacing to Tailwind classes or CSS variables

### Colors
- Extract colors as CSS variables or Tailwind config
- Use semantic names: `--color-primary` not `--color-blue`

### Typography
- Match Figma text styles to CSS classes
- Verify font weights and line heights

## Review Checklist

- [ ] Colors match design tokens
- [ ] Spacing uses consistent scale
- [ ] Typography matches text styles
- [ ] Responsive behavior defined
- [ ] Interactive states included (hover, focus, active)
- [ ] Accessibility attributes added
