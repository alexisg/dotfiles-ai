# Glossary

Plain-language definitions of terms used in this repo.

## AI Tools

### Cursor
An AI-powered code editor (like VS Code with AI built in). It can read your code and help you write more.

### Claude Code
A command-line AI coding assistant from Anthropic. You use it in your terminal instead of a visual editor.

### MCP (Model Context Protocol)
A way for AI assistants to connect to external apps like Figma. Think of it as a plugin system that lets the AI "see" and work with other tools.

## Configuration Concepts

### Rules
Text files that give the AI persistent instructions. Instead of telling the AI "always use Tailwind" in every conversation, you write it once in a rule file.

- **Cursor rules** use `.mdc` files in `.cursor/rules/`
- **Claude Code rules** use `.md` files in `.claude/rules/`

### Skills
Step-by-step instructions for complex tasks. While rules are short guidelines, skills are detailed workflows (like a recipe for creating an accessible component).

### Globs / File Patterns
A way to specify which files a rule applies to. For example:
- `**/*.tsx` means "all .tsx files in any folder"
- `app/**/*.ts` means "all .ts files inside the app folder"

The `**` means "any number of folders deep."

### Frontmatter
The section at the top of a file between `---` markers. It contains settings like which files the rule applies to:

```markdown
---
description: What this rule does
globs: "**/*.tsx"
---
# Rule content here
```

### alwaysApply
A setting in Cursor rules. When `true`, the rule is always active. When `false`, it only activates when you're working with matching files.

### CLAUDE.md
A special file for Claude Code that acts as "project memory." It tells Claude about your project's structure and conventions.

## Code Patterns

### Component
A reusable piece of UI. In React, it's a function that returns HTML-like code (JSX). In SwiftUI, it's a struct with a `body` property.

### Hook (React)
A function that lets you use React features like state. Hooks start with `use` (like `useState`, `useEffect`).

### State
Data that can change over time and causes the UI to update when it does.

### Props
Data passed into a component from its parent, like function arguments.

## CSS Terms

### Tailwind CSS
A CSS framework where you style elements by adding utility classes directly in your HTML/JSX. Instead of writing CSS files, you write `className="p-4 bg-blue-500"`.

### CSS Modules
A way to write CSS where class names are automatically made unique to avoid conflicts. Files end in `.module.css`.

### Design Tokens
Named values for your design system (colors, spacing, fonts). Instead of `#3b82f6`, you use `--color-primary`. Makes it easy to maintain consistency.

## Swift Terms

### SwiftUI
Apple's modern framework for building user interfaces. You describe what you want, and SwiftUI handles how to display it.

### View
In SwiftUI, a piece of UI. Everything you see on screen is a View.

### @State
A property wrapper in SwiftUI that creates state the view owns and can modify.

### @Binding
A property wrapper that creates a two-way connection to state owned by another view.

## File Locations

### `~` (Tilde)
Shorthand for your home folder. On Mac, `~` means `/Users/yourname/`.

### `.cursor/` or `.claude/`
Hidden folders (the dot makes them hidden) in your project that store AI configuration.

### `~/Library/Application Support/`
Where apps store their data on Mac. Cursor and VS Code keep user settings here.

## Other Terms

### Symlink
A shortcut that points to another file or folder. Lets you have the same file appear in multiple places.

### Environment Variable
A setting stored outside your code, usually for secrets like API keys. You set them in your terminal profile (`.zshrc`) or `.env` files.

### Frontmatter
See definition above in "Configuration Concepts."
