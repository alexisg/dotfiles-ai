# AI Templates

A reference repository for setting up Cursor and Claude Code projects with rules, skills, MCP configurations, and workflow guidance.

## Quick Start

### For Cursor Users

```bash
# Copy rules to your project
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/react/react-patterns.mdc .cursor/rules/
```

### For Claude Code Users

```bash
# Copy rules to your project
mkdir -p .claude/rules
cp ai-templates/claude-code/rules/core/* .claude/rules/

# Copy project memory template
cp ai-templates/claude-code/project-templates/react-nextjs.md ./CLAUDE.md
```

### Install Skills (Cursor)

```bash
# Personal skills (all projects)
cp -r ai-templates/skills/* ~/.cursor/skills/

# Or project skills (shared with team)
cp -r ai-templates/skills/* .cursor/skills/
```

## Repository Structure

```
ai-templates/
├── docs/                       # Guidance documentation
│   ├── MODEL-GUIDANCE.md       # Model selection advice
│   ├── SKILLS-GUIDE.md         # Skills vs rules explained
│   ├── WORKFLOW.md             # Improvement process
│   └── CURSOR-VS-CLAUDE.md     # Tool comparison
├── rules/                      # Cursor rules (.mdc files)
│   ├── core/                   # Always-apply rules
│   ├── react/                  # React/Next.js/Vite
│   ├── css/                    # Tailwind/Modules/Vanilla
│   ├── swift/                  # SwiftUI iOS/macOS
│   ├── eleventy/               # 11ty templates
│   └── design/                 # Figma/React Spectrum
├── claude-code/                # Claude Code specific
│   ├── rules/                  # Claude Code format rules
│   └── project-templates/      # CLAUDE.md templates
├── mcp-configs/                # MCP server configurations
│   ├── figma.json              # Figma MCP
│   ├── react-spectrum.json     # React Spectrum S2
│   └── combined.json           # All MCPs
├── snippets/                   # Code snippets
│   ├── vscode/                 # VS Code/Cursor snippets
│   └── reference/              # Markdown patterns
├── skills/                     # Agent skills
└── templates/                  # Project starters
```

## Cursor vs Claude Code

This repo supports both tools. Key differences:

| Feature | Cursor | Claude Code |
|---------|--------|-------------|
| Rules location | `.cursor/rules/` | `.claude/rules/` |
| File format | `.mdc` | `.md` |
| Path targeting | `globs:` | `paths:` |
| Global rules | `alwaysApply: true` | No `paths:` field |
| Project memory | N/A | `CLAUDE.md` |

See [docs/CURSOR-VS-CLAUDE.md](docs/CURSOR-VS-CLAUDE.md) for full comparison and interoperability options.

## Rules

Rules provide persistent context to the AI based on file patterns.

| Category | Cursor Files | Claude Code Files |
|----------|--------------|-------------------|
| **Core** | `rules/core/*.mdc` | `claude-code/rules/core/*.md` |
| **React** | `rules/react/*.mdc` | `claude-code/rules/react/*.md` |
| **CSS** | `rules/css/*.mdc` | `claude-code/rules/css/*.md` |
| **Swift** | `rules/swift/*.mdc` | `claude-code/rules/swift/*.md` |
| **Eleventy** | `rules/eleventy/*.mdc` | `claude-code/rules/eleventy/*.md` |
| **Design** | `rules/design/*.mdc` | `claude-code/rules/design/*.md` |

## Skills

Skills are multi-step workflows for complex tasks (Cursor only).

| Skill | Purpose |
|-------|---------|
| **component-creator** | Generate React/SwiftUI components |
| **figma-to-code** | Design-to-code translation |
| **ux-reviewer** | Accessibility and UX audit |
| **rule-modifier** | Create and improve rules |

## MCP Configurations

Pre-configured MCP servers for design engineering. See [mcp-configs/README.md](mcp-configs/README.md) for setup instructions.

| Config | Servers | Use Case |
|--------|---------|----------|
| `figma.json` | Figma | Design-to-code |
| `react-spectrum.json` | React Spectrum S2 | Adobe design system |
| `combined.json` | All | Full design engineer setup |

### Quick MCP Setup

1. Get a Figma access token from Account Settings
2. Set environment variable:
   ```bash
   export FIGMA_ACCESS_TOKEN="your-token"
   ```
3. Add MCP servers in Cursor Settings > Features > MCP

## Snippets

Code snippets in two formats:

### VS Code/Cursor Snippets

Copy to your snippets folder:
```bash
# macOS Cursor
cp ai-templates/snippets/vscode/* ~/Library/Application\ Support/Cursor/User/snippets/

# macOS VS Code
cp ai-templates/snippets/vscode/* ~/Library/Application\ Support/Code/User/snippets/
```

Available snippets:
- `react.code-snippets` - Components, hooks, forms
- `swiftui.code-snippets` - Views, navigation, state
- `css.code-snippets` - Layout, components, Tailwind
- `api.code-snippets` - Fetch, TanStack Query, Server Actions

### Reference Patterns

Copy-paste patterns in markdown:
- [React Patterns](snippets/reference/react-patterns.md)
- [SwiftUI Patterns](snippets/reference/swiftui-patterns.md)
- [CSS Patterns](snippets/reference/css-patterns.md)
- [API Patterns](snippets/reference/api-patterns.md)

## Documentation

| Doc | Description |
|-----|-------------|
| [Model Guidance](docs/MODEL-GUIDANCE.md) | When to use fast vs capable models |
| [Skills Guide](docs/SKILLS-GUIDE.md) | Skills vs rules, creation guide |
| [Workflow](docs/WORKFLOW.md) | Continuous improvement process |
| [Cursor vs Claude](docs/CURSOR-VS-CLAUDE.md) | Tool comparison and migration |

## Setting Up a New Project

### React (Next.js) - Cursor

```bash
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/react/react-patterns.mdc .cursor/rules/
cp ai-templates/rules/react/nextjs.mdc .cursor/rules/
cp ai-templates/rules/css/tailwind.mdc .cursor/rules/
```

### React (Next.js) - Claude Code

```bash
mkdir -p .claude/rules
cp ai-templates/claude-code/rules/core/* .claude/rules/
cp ai-templates/claude-code/rules/react/react-patterns.md .claude/rules/
cp ai-templates/claude-code/rules/react/nextjs.md .claude/rules/
cp ai-templates/claude-code/project-templates/react-nextjs.md ./CLAUDE.md
```

### SwiftUI iOS - Cursor

```bash
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/swift/swift-general.mdc .cursor/rules/
cp ai-templates/rules/swift/swiftui-ios.mdc .cursor/rules/
```

### SwiftUI iOS - Claude Code

```bash
mkdir -p .claude/rules
cp ai-templates/claude-code/rules/core/* .claude/rules/
cp ai-templates/claude-code/rules/swift/swift-general.md .claude/rules/
cp ai-templates/claude-code/rules/swift/swiftui-ios.md .claude/rules/
cp ai-templates/claude-code/project-templates/swiftui-ios.md ./CLAUDE.md
```

## Interoperability

Use the same rules for both tools:

```bash
# Create rules in Cursor format
# Claude Code ignores unknown frontmatter

# Option 1: Symlink
ln -s .cursor/rules .claude/rules

# Option 2: Use Cursor rules directly
# Claude Code will read them and ignore globs/alwaysApply
```

## Contributing

When you develop patterns worth keeping:

1. Test in a real project first
2. Generalize (remove project-specific details)
3. Add to appropriate folder
4. Update this README if significant

## License

Personal use. Customize freely for your workflow.
