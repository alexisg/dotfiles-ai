# Cursor vs Claude Code

A comparison guide for using AI coding assistants effectively.

## Quick Comparison

| Feature | Cursor | Claude Code |
|---------|--------|-------------|
| Rules location | `.cursor/rules/` | `.claude/rules/` |
| File extension | `.mdc` | `.md` |
| Path targeting | `globs: "**/*.ts"` | `paths:` with list |
| Global rules | `alwaysApply: true` | Rules without `paths:` |
| Rule descriptions | `description:` field | Not supported |
| Project memory | N/A | `CLAUDE.md` at project root |
| Skills location | `.cursor/skills/` | Not yet supported |

## Format Differences

### Cursor Rules (.mdc)

```markdown
---
description: React component patterns for this project
globs: "**/*.tsx,**/*.jsx"
alwaysApply: false
---

# React Patterns

Your rule content here...
```

**Frontmatter fields:**
- `description` - Shows in rule picker UI
- `globs` - File patterns that trigger the rule
- `alwaysApply` - If true, always active regardless of files

### Claude Code Rules (.md)

```markdown
---
paths:
  - src/**/*.tsx
  - components/**/*.tsx
---

# React Patterns

Your rule content here...
```

**Frontmatter fields:**
- `paths` - List of file patterns (rules without paths always apply)

### Key Difference: Global Rules

**Cursor:** Use `alwaysApply: true`
```yaml
---
description: Coding standards
alwaysApply: true
---
```

**Claude Code:** Omit the `paths:` field entirely
```markdown
# Coding Standards

(No frontmatter = always applies)
```

## Project Memory: CLAUDE.md

Claude Code uses a `CLAUDE.md` file at the project root for universal context. This is similar to Cursor's `alwaysApply` rules but serves as a single project memory file.

**CLAUDE.md example:**
```markdown
# Project Context

## Tech Stack
- Next.js 14 with App Router
- TypeScript
- Tailwind CSS

## Key Conventions
- Server Components by default
- Use Zod for validation

## Commands
- `npm run dev` - Start development
- `npm run build` - Production build
```

Cursor doesn't have an equivalent single file, but you can achieve similar results with an `alwaysApply: true` rule.

## Interoperability

### Option 1: Use Cursor Format for Both

Claude Code ignores unknown frontmatter fields, so Cursor-formatted rules work in both tools:

```markdown
---
description: React patterns (Cursor only)
globs: "**/*.tsx"
alwaysApply: false
---

# React Patterns
...
```

Claude Code will read this but ignore `description`, `globs`, and `alwaysApply`.

### Option 2: Symlink Rules

```bash
# Create rules in one location, symlink to the other
ln -s .cursor/rules .claude/rules
```

### Option 3: Maintain Separate Rules

Keep optimized rules for each tool:
```
.cursor/rules/     # Cursor-optimized with descriptions
.claude/rules/     # Claude Code with paths:
```

## When to Use Each Tool

### Use Cursor When:
- You want IDE integration (inline suggestions, tab completion)
- You need the rule picker UI with descriptions
- You're using Cursor skills
- You prefer visual MCP configuration

### Use Claude Code When:
- You want terminal-based workflow
- You need `CLAUDE.md` project memory
- You're working in environments without Cursor
- You prefer command-line interaction

### Use Both When:
- You switch between terminal and IDE workflows
- You want backup AI assistance
- Different tasks suit different tools

## Migration Guide

### Cursor to Claude Code

1. **Copy rules:**
   ```bash
   mkdir -p .claude/rules
   cp .cursor/rules/*.mdc .claude/rules/
   # Rename to .md
   for f in .claude/rules/*.mdc; do mv "$f" "${f%.mdc}.md"; done
   ```

2. **Convert frontmatter:**
   - Remove `description:` (not used)
   - Change `globs:` to `paths:` list format
   - Remove `alwaysApply: true` rules' frontmatter entirely

3. **Create CLAUDE.md** from your `alwaysApply` rules

### Claude Code to Cursor

1. **Copy rules:**
   ```bash
   mkdir -p .cursor/rules
   cp .claude/rules/*.md .cursor/rules/
   # Rename to .mdc
   for f in .cursor/rules/*.md; do mv "$f" "${f%.md}.mdc"; done
   ```

2. **Convert frontmatter:**
   - Add `description:` for rule picker
   - Change `paths:` to `globs:` string format
   - Add `alwaysApply: false` to path-specific rules

3. **Convert CLAUDE.md** to `alwaysApply: true` rule

## Best Practices

### For Both Tools

1. **Keep rules focused** - One concern per file
2. **Use clear file names** - `react-patterns.md` not `rules1.md`
3. **Include examples** - Concrete code samples help
4. **Stay concise** - Rules compete for context window

### Cursor-Specific

1. **Write good descriptions** - They appear in the rule picker
2. **Use precise globs** - Avoid overly broad patterns
3. **Leverage skills** - For complex multi-step workflows

### Claude Code-Specific

1. **Use CLAUDE.md wisely** - Keep it focused on essentials
2. **Organize with subdirectories** - `.claude/rules/react/`, etc.
3. **Path-target aggressively** - Reduce irrelevant context

## Example: Same Rule, Both Formats

### Cursor Version

```markdown
---
description: TypeScript error handling patterns
globs: "**/*.ts,**/*.tsx"
alwaysApply: false
---

# Error Handling

Always use typed errors:

\`\`\`typescript
// Bad
throw new Error('Failed');

// Good
throw new ValidationError('Invalid email format');
\`\`\`
```

### Claude Code Version

```markdown
---
paths:
  - "**/*.ts"
  - "**/*.tsx"
---

# Error Handling

Always use typed errors:

\`\`\`typescript
// Bad
throw new Error('Failed');

// Good
throw new ValidationError('Invalid email format');
\`\`\`
```
