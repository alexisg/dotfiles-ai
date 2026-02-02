# Skills Guide

Understanding and effectively using Cursor Agent Skills.

## What Are Skills?

Skills are markdown files that teach the AI agent how to perform specific, complex tasks. Unlike rules (which provide persistent context), skills are workflows the agent follows when triggered.

**Skills are for:**
- Multi-step workflows (component creation, code review)
- Tasks requiring specialized knowledge
- Processes with templates or checklists
- Operations that benefit from scripts

**Rules are for:**
- Coding conventions and standards
- Project-specific patterns
- Always-present context
- File-type specific guidance

## Skill vs Rule Decision Tree

```
Is it a multi-step workflow?
├── Yes → Skill
└── No
    ├── Does it apply to specific file types?
    │   ├── Yes → Rule (with globs)
    │   └── No → Rule (alwaysApply)
    └── Is it contextual guidance?
        ├── Yes → Rule
        └── No → Maybe neither (just explain once)
```

## Skill Locations

### Personal Skills (`~/.cursor/skills/`)
- Available across all your projects
- Good for your personal workflows
- Not shared when you share a project

**Example uses:**
- Your preferred code review process
- Personal component templates
- Workflows for tools you always use

### Project Skills (`.cursor/skills/`)
- Shared with anyone who clones the project
- Project-specific workflows
- Team conventions

**Example uses:**
- Project-specific deployment process
- Team code review standards
- Project architecture guidelines

## Skill Structure

```
skill-name/
├── SKILL.md              # Main instructions (required)
├── reference.md          # Detailed documentation (optional)
├── examples.md           # Usage examples (optional)
└── scripts/              # Utility scripts (optional)
    └── helper.py
```

### SKILL.md Format

```markdown
---
name: skill-name
description: What this skill does. When to use it (trigger keywords).
---

# Skill Name

## Quick Start
Essential instructions for common use.

## Detailed Workflow
Step-by-step process.

## Templates/Examples
Concrete patterns to follow.

## Additional Resources
- See [reference.md](reference.md) for detailed docs
```

## How Skills Are Triggered

The agent decides to use a skill based on:

1. **Description matching** - Keywords in your request match the skill description
2. **Context** - The task fits what the skill is designed for
3. **User request** - You explicitly ask to use a skill

### Writing Good Descriptions

```yaml
# Good - specific with trigger terms
description: Generate accessible React or SwiftUI components. Use when creating new UI components, building component libraries, or when the user asks to create a component, button, card, form, or similar UI element.

# Bad - too vague
description: Helps with components.
```

Include:
- WHAT the skill does
- WHEN it should be triggered
- Key terms users might say

## Best Practices

### Keep SKILL.md Concise
- Under 500 lines
- Essential information only
- Link to reference files for details

### Provide Concrete Examples
```markdown
## Template

\`\`\`tsx
// Concrete, copy-paste-able code
export function Component({ prop }: Props) {
  return <div>{prop}</div>;
}
\`\`\`
```

### Include Checklists
```markdown
## Review Checklist
- [ ] Accessibility verified
- [ ] Tests written
- [ ] Documentation updated
```

### Use Progressive Disclosure
Put essential info in SKILL.md, details in supporting files:

```markdown
## Quick Start
[80% of use cases covered here]

## Advanced Usage
See [reference.md](reference.md) for edge cases.
```

## Creating Your First Skill

1. **Identify a workflow** you repeat often
2. **Document the steps** you follow
3. **Create templates** for common outputs
4. **Write the SKILL.md** following the format
5. **Test it** by asking the agent to perform the task
6. **Refine** based on how well it works

### Example: Creating a "New Feature" Skill

```markdown
---
name: new-feature
description: Scaffold a new feature with component, tests, and documentation. Use when starting a new feature, creating a feature folder, or when user says "new feature" or "scaffold feature".
---

# New Feature Scaffold

## Workflow

1. Create feature folder structure
2. Generate component files
3. Add test files
4. Create README

## Structure

\`\`\`
features/
└── feature-name/
    ├── FeatureName.tsx
    ├── FeatureName.test.tsx
    ├── useFeatureName.ts
    └── README.md
\`\`\`

[... templates for each file ...]
```

## Skills in This Repository

| Skill | Purpose | Use When |
|-------|---------|----------|
| component-creator | Generate React/SwiftUI components | Creating new components |
| figma-to-code | Translate Figma designs to code | Implementing designs |
| ux-reviewer | Audit for accessibility/UX | Reviewing component quality |
| rule-modifier | Create/improve Cursor rules | Capturing patterns |

Copy these to `~/.cursor/skills/` (personal) or `.cursor/skills/` (project) to use them.

## Troubleshooting

### Skill Not Being Used
- Check the description has relevant trigger words
- Ensure the skill is in the correct location
- Try explicitly mentioning the skill: "Use the component-creator skill to..."

### Skill Output Is Wrong
- Add more specific examples
- Include common edge cases
- Add a checklist for verification

### Skill Is Too Verbose
- Move details to reference files
- Use progressive disclosure
- Trust the agent's general knowledge
