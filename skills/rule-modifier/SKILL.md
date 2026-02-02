---
name: rule-modifier
description: Create and improve Cursor rules based on repeated patterns. Use when the user wants to create a new rule, update existing rules, capture a coding pattern, or improve their AI workflow.
---

# Rule Modifier

Create and improve Cursor rules to capture recurring patterns and preferences.

## When to Create a Rule

Create a rule when you notice:
- Repeatedly giving the same instructions
- Correcting the same mistakes
- Explaining project-specific conventions
- Describing patterns that apply to multiple files

## Workflow

### Step 1: Identify the Pattern

Ask these questions:
1. What behavior should the agent follow?
2. When should this apply? (Always, or for specific files?)
3. Are there concrete examples to include?

### Step 2: Determine Scope

| Scope | Frontmatter | Use When |
|-------|-------------|----------|
| Always apply | `alwaysApply: true` | Universal standards, project conventions |
| File-specific | `globs: "**/*.tsx"` | Language/framework specific patterns |

### Step 3: Write the Rule

Use this template:

```markdown
---
description: Brief description for rule picker
globs: **/*.ts  # or alwaysApply: true
alwaysApply: false
---

# Rule Title

## Pattern

[Describe the pattern or convention]

## Examples

\`\`\`typescript
// Bad
[anti-pattern example]

// Good
[correct pattern example]
\`\`\`

## Rationale

[Why this pattern matters - optional but helpful]
```

### Step 4: Verify Quality

- [ ] Description is clear and specific
- [ ] Glob pattern matches intended files
- [ ] Examples are concrete and actionable
- [ ] Content is under 50 lines (concise)
- [ ] No redundancy with existing rules

## Rule Improvement

### When to Improve

- Rule isn't being followed consistently
- New edge cases discovered
- Pattern has evolved
- Rule is too verbose

### How to Improve

1. Review current rule effectiveness
2. Identify gaps or ambiguities
3. Add specific examples for edge cases
4. Remove redundant content
5. Test with typical scenarios

## Rule Organization

```
.cursor/rules/
├── always-apply/        # Core standards
│   ├── coding-standards.mdc
│   └── git-workflow.mdc
├── react/               # React-specific
│   └── react-patterns.mdc
├── typescript/          # TypeScript-specific
│   └── typescript.mdc
└── project/             # Project-specific
    └── api-conventions.mdc
```

## Common Rule Types

### Coding Conventions
```yaml
description: TypeScript naming conventions
globs: "**/*.ts,**/*.tsx"
```

### Error Handling
```yaml
description: API error handling patterns
globs: "**/api/**/*.ts"
```

### Documentation
```yaml
description: Documentation requirements
alwaysApply: true
```

### Testing
```yaml
description: Test file conventions
globs: "**/*.test.ts,**/*.spec.ts"
```

## Transferring Rules

When a rule proves valuable:
1. Copy to your reference repo (`ai-templates/rules/`)
2. Document any project-specific variations
3. Consider making it more generic for reuse
