---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# React Spectrum (S2)

React Spectrum is Adobe's design system and component library. It provides accessible, well-designed components that follow Adobe's design language.

**When to use React Spectrum:**
- Building Adobe-related products or integrations
- You want accessible components out of the box
- You prefer a complete design system over assembling your own

**When to use something else:**
- You need highly custom designs (Spectrum is opinionated)
- You're not in the Adobe ecosystem

## Using React Spectrum MCP

When connected, ask the AI to:
- "List available React Spectrum components"
- "Show me how to use the Button component"
- "Find icons related to settings"
- "What illustrations are available?"

## Basic Usage

```tsx
import { Button, TextField, Flex } from '@adobe/react-spectrum';

function Form() {
  return (
    <Flex direction="column" gap="size-200">
      <TextField label="Name" isRequired />
      <Button variant="accent">Submit</Button>
    </Flex>
  );
}
```

## Layout

Spectrum uses size tokens for consistent spacing:

```tsx
// Flex layout
<Flex direction="column" gap="size-200" alignItems="start">
  {children}
</Flex>

// Grid layout
<Grid columns={['1fr', '1fr']} gap="size-200">
  {children}
</Grid>
```

## Forms

```tsx
<Form validationBehavior="native">
  <TextField label="Email" type="email" isRequired />
  <TextArea label="Message" />
  <Button type="submit" variant="accent">Send</Button>
</Form>
```

## Dialogs

```tsx
<DialogTrigger>
  <Button>Open Dialog</Button>
  <Dialog>
    <Heading>Dialog Title</Heading>
    <Content>Dialog body content goes here.</Content>
    <ButtonGroup>
      <Button variant="secondary">Cancel</Button>
      <Button variant="accent">Confirm</Button>
    </ButtonGroup>
  </Dialog>
</DialogTrigger>
```

## Accessibility

React Spectrum components are accessible by default:
- Keyboard navigation works automatically
- ARIA attributes are managed for you
- Focus handling is built-in
- Screen reader support included

You don't need to add `aria-label` or `role` attributes manually—Spectrum handles it.
