# Git Workflow

## Commit Messages

Use conventional commits format:

```
type(scope): brief description

[optional body with more details]
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `refactor` - Code change that neither fixes nor adds
- `style` - Formatting, no code change
- `docs` - Documentation only
- `test` - Adding or fixing tests
- `chore` - Maintenance tasks

**Examples:**
```
feat(auth): add JWT token refresh
fix(cart): prevent duplicate items on rapid clicks
refactor(api): extract common fetch logic to useApi hook
```

## Branch Naming

```
type/brief-description
```

Examples:
- `feat/user-authentication`
- `fix/cart-duplicate-items`
- `refactor/api-hooks`

## Pull Requests

- Keep PRs focused on single concern
- Include context in description
- Link related issues
- Request review when ready, not as WIP
