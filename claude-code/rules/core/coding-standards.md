# Coding Standards

## Error Handling

Always handle errors explicitly with meaningful messages:

```typescript
// Bad
try {
  await fetchData();
} catch (e) {}

// Good
try {
  await fetchData();
} catch (error) {
  console.error('Failed to fetch data:', error);
  throw new Error(`Data fetch failed: ${error.message}`);
}
```

## Naming Conventions

- **Variables/Functions**: camelCase, descriptive names
- **Components/Classes**: PascalCase
- **Constants**: SCREAMING_SNAKE_CASE for true constants
- **Files**: Match the primary export (Component.tsx, useHook.ts)

## Code Organization

1. Imports grouped: external deps, internal deps, relative imports
2. Constants and types at top of file
3. Main logic in middle
4. Exports at bottom (if not inline)

## Documentation

- Add comments for "why", not "what"
- Document non-obvious business logic
- Keep function signatures self-documenting with good names

## Accessibility

- All interactive elements must be keyboard accessible
- Images need alt text
- Form inputs need labels
- Color is never the only indicator
