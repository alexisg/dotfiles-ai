# AI Templates

A collection of pre-built configurations that make AI coding assistants (like Cursor and Claude Code) work better for your projects.

## What is This?

When you use AI assistants to help write code, they work best when they understand your project's conventions and patterns. This repo gives you ready-to-use configuration files that teach the AI:

- **Rules** - Guidelines the AI follows automatically (like "use Tailwind classes" or "prefer functional components")
- **Skills** - Step-by-step workflows for complex tasks (like creating accessible components or translating Figma designs to code)
- **Snippets** - Code patterns you can quickly insert or reference
- **MCP Configs** - Connections to external tools like Figma (MCP = Model Context Protocol, a way for AI assistants to connect to other apps)

**No AI experience required** - just copy the files you need into your project.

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
# Personal skills (available in all your projects)
cp -r ai-templates/skills/* ~/.cursor/skills/

# Or project skills (shared with your team)
cp -r ai-templates/skills/* .cursor/skills/
```

## What's Included

### Rules by Category

Pick the rules that match your project:

| Category | What It's For | When to Use |
|----------|---------------|-------------|
| **Core** | Coding standards, git workflow | Every project |
| **React** | Component patterns, Next.js, Vite | React/Next.js projects |
| **Component Libraries** | Radix, Headless UI, shadcn/ui, etc. | When using a component library |
| **CSS** | Tailwind, CSS Modules, vanilla CSS | Based on your styling choice |
| **Swift** | SwiftUI for iOS and macOS | Apple platform projects |
| **Eleventy** | Static site generator patterns | 11ty projects |
| **Design** | Figma workflows, React Spectrum | Design-to-code work |

### Component Libraries

Rules for headless/accessible component libraries:

| Library | Type | Best For |
|---------|------|----------|
| **Radix UI** | Headless primitives | Custom design systems, full styling control |
| **Base UI** | Headless (MUI team) | Simpler API than Radix |
| **Headless UI** | Headless (Tailwind Labs) | Tailwind CSS projects |
| **Ark UI** | Headless (Chakra team) | Modern API, state machines |
| **shadcn/ui** | Copy-paste collection | Beautiful components fast (Radix + Tailwind) |
| **Framer Motion** | Animation library | Page transitions, gestures, complex animations |

### Skills

Skills guide the AI through multi-step tasks:

| Skill | What It Does |
|-------|--------------|
| **component-creator** | Generates accessible React or SwiftUI components with proper structure |
| **figma-to-code** | Translates Figma designs into working code |
| **ux-reviewer** | Audits your code for accessibility and UX issues |
| **rule-modifier** | Helps you create new rules from patterns you notice |

### Snippets

Code patterns in two formats:
- **VS Code snippets** - Type a shortcut, press Tab, get code
- **Reference docs** - Copy-paste patterns with explanations

## Cursor vs Claude Code

This repo supports both tools. They're similar but use slightly different file formats:

| | Cursor | Claude Code |
|---|--------|-------------|
| **Rules folder** | `.cursor/rules/` | `.claude/rules/` |
| **File extension** | `.mdc` | `.md` |
| **Project memory** | Not supported | `CLAUDE.md` file |

See [Cursor vs Claude Code](docs/CURSOR-VS-CLAUDE.md) for details.

## Setting Up a New Project

### React + Next.js

```bash
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/react/react-patterns.mdc .cursor/rules/
cp ai-templates/rules/react/nextjs.mdc .cursor/rules/
cp ai-templates/rules/css/tailwind.mdc .cursor/rules/
```

### React + Vite

```bash
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/react/react-patterns.mdc .cursor/rules/
cp ai-templates/rules/react/vite.mdc .cursor/rules/
```

### SwiftUI (iOS)

```bash
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/swift/swift-general.mdc .cursor/rules/
cp ai-templates/rules/swift/swiftui-ios.mdc .cursor/rules/
```

### SwiftUI (macOS)

```bash
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/swift/swift-general.mdc .cursor/rules/
cp ai-templates/rules/swift/swiftui-macos.mdc .cursor/rules/
```

### React + shadcn/ui (Popular Stack)

```bash
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/react/react-patterns.mdc .cursor/rules/
cp ai-templates/rules/react/shadcn-ui.mdc .cursor/rules/
cp ai-templates/rules/react/radix-ui.mdc .cursor/rules/
cp ai-templates/rules/css/tailwind.mdc .cursor/rules/
cp ai-templates/rules/react/framer-motion.mdc .cursor/rules/
```

### React + Custom Headless Components

```bash
mkdir -p .cursor/rules
cp ai-templates/rules/core/* .cursor/rules/
cp ai-templates/rules/react/react-patterns.mdc .cursor/rules/
# Pick your headless library:
cp ai-templates/rules/react/radix-ui.mdc .cursor/rules/
# OR cp ai-templates/rules/react/headless-ui.mdc .cursor/rules/
# OR cp ai-templates/rules/react/ark-ui.mdc .cursor/rules/
```

## MCP Setup (Figma Integration)

MCP (Model Context Protocol) lets AI assistants connect to external tools. To enable Figma integration:

1. Get a Figma access token: Figma → Account Settings → Personal Access Tokens
2. Set the environment variable:
   ```bash
   export FIGMA_ACCESS_TOKEN="your-token"
   ```
3. In Cursor: Settings → Features → MCP → Add the Figma server

See [MCP Configs README](mcp-configs/README.md) for detailed setup.

## Snippets Setup

### VS Code/Cursor Snippets

Copy to your snippets folder:
```bash
# macOS Cursor
cp ai-templates/snippets/vscode/* ~/Library/Application\ Support/Cursor/User/snippets/

# macOS VS Code
cp ai-templates/snippets/vscode/* ~/Library/Application\ Support/Code/User/snippets/
```

### Reference Patterns

Browse copy-paste patterns:
- [React Patterns](snippets/reference/react-patterns.md)
- [SwiftUI Patterns](snippets/reference/swiftui-patterns.md)
- [CSS Patterns](snippets/reference/css-patterns.md)
- [API Patterns](snippets/reference/api-patterns.md)
- [Design Tokens](snippets/reference/design-tokens.md)

## Documentation

| Guide | What You'll Learn |
|-------|-------------------|
| [Glossary](docs/GLOSSARY.md) | Definitions of terms used in this repo |
| [Model Guidance](docs/MODEL-GUIDANCE.md) | When to use fast vs capable AI models |
| [Skills Guide](docs/SKILLS-GUIDE.md) | How to use and create skills |
| [Workflow](docs/WORKFLOW.md) | How to improve your AI setup over time |
| [Cursor vs Claude](docs/CURSOR-VS-CLAUDE.md) | Detailed tool comparison |

## Repository Structure

```
ai-templates/
├── docs/                       # Guides and documentation
├── rules/                      # Cursor rules (.mdc files)
│   ├── core/                   # Universal rules
│   ├── react/                  # React ecosystem
│   ├── css/                    # Styling approaches
│   ├── swift/                  # SwiftUI patterns
│   ├── eleventy/               # Static sites
│   └── design/                 # Design-to-code
├── claude-code/                # Claude Code specific files
│   ├── rules/                  # Claude Code format rules
│   └── project-templates/      # CLAUDE.md templates
├── mcp-configs/                # MCP server configurations
├── snippets/                   # Code snippets
│   ├── vscode/                 # Tab-expandable snippets
│   └── reference/              # Copy-paste patterns
├── skills/                     # Multi-step workflows
└── templates/                  # Project starters
```

## Contributing

When you develop patterns worth keeping:

1. Test in a real project first
2. Generalize (remove project-specific details)
3. Add to the appropriate folder
4. Update this README if significant

## License

Personal use. Customize freely for your workflow.
