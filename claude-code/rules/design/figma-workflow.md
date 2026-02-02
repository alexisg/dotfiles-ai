---
paths:
  - "**/*.tsx"
  - "**/*.css"
---

# Figma Design Workflow

## Using Figma MCP

When the Figma MCP server is connected, use these prompts:

### Generate Code from Selection
Use `get_code_for_selection` to translate Figma designs to code:
1. Select elements in Figma
2. Run the MCP prompt
3. Review and adapt generated code

### Create Design System Rules
Use `create_design_system_rules` to generate rules from your Figma design system.

### Code Connect Mapping
Use `map_selection_to_code_connect` to link Figma components to code components.

## Design-to-Code Translation

### Spacing
- Map Figma spacing to design tokens
- Use consistent spacing scale (4, 8, 12, 16, 24, 32, 48, 64)

### Typography
- Match Figma text styles to CSS/Tailwind classes
- Verify font weights and line heights

### Colors
- Extract colors as CSS custom properties
- Use semantic naming (--color-primary, not --color-blue)

### Layout
- Figma Auto Layout to Flexbox
- Figma grids to CSS Grid
- Constraints to position/sizing

## Review Checklist

- [ ] Colors match design tokens
- [ ] Spacing uses consistent scale
- [ ] Typography matches text styles
- [ ] Responsive behavior defined
- [ ] Interactive states included (hover, focus, active)
- [ ] Accessibility attributes added
