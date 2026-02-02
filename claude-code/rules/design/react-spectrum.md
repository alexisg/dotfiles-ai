---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# React Spectrum (S2)

## Using React Spectrum MCP

When connected, use these tools:
- `list_s2_pages` - Browse available documentation
- `get_s2_page` - Get component documentation
- `search_s2_icons` - Find icons by name
- `search_s2_illustrations` - Find illustrations

## Component Usage

```tsx
import {Button, TextField, Flex} from '@adobe/react-spectrum';

function Form() {
  return (
    <Flex direction="column" gap="size-200">
      <TextField label="Name" isRequired />
      <Button variant="accent">Submit</Button>
    </Flex>
  );
}
```

## Common Patterns

### Layout
```tsx
<Flex direction="column" gap="size-200" alignItems="start">
<Grid columns={['1fr', '1fr']} gap="size-200">
```

### Forms
```tsx
<Form validationBehavior="native">
  <TextField label="Email" type="email" isRequired />
  <Button type="submit" variant="accent">Submit</Button>
</Form>
```

### Dialogs
```tsx
<DialogTrigger>
  <Button>Open</Button>
  <Dialog>
    <Heading>Title</Heading>
    <Content>Body content</Content>
  </Dialog>
</DialogTrigger>
```

## Styling

React Spectrum handles styling internally. For customization:
- Use `UNSAFE_className` sparingly for overrides
- Use style macros for layout adjustments
- Check `get_style_macro_property_values` for available properties

## Accessibility

React Spectrum components are accessible by default:
- Keyboard navigation built-in
- ARIA attributes managed
- Focus handling automatic
- Screen reader support included
