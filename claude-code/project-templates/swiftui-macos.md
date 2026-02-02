# Project Context

SwiftUI macOS application.

## Tech Stack

- SwiftUI
- Swift 5.9+
- macOS 14+ (or specify minimum deployment target)
- [Additional frameworks: AppKit interop, etc.]

## Key Directories

- `App/` - App entry point, scenes, and commands
- `Views/` - SwiftUI views
- `ViewModels/` - ObservableObjects and business logic
- `Models/` - Data models
- `Services/` - API clients, persistence, etc.
- `Utilities/` - Extensions and helpers

## Conventions

### App Structure
- Use `WindowGroup` for main windows
- Use `Settings` scene for preferences
- Use `MenuBarExtra` for menu bar apps
- Define keyboard shortcuts with `.keyboardShortcut`

### Views
- Use `NavigationSplitView` for sidebar navigation
- Use `Table` for tabular data
- Support window resizing and multiple windows

### State Management
- Same as iOS: `@State`, `@StateObject`, `@ObservedObject`
- `@Environment(\.openWindow)` for multi-window

### Menus and Commands
- Define in `App` with `.commands` modifier
- Use `CommandGroup` to extend system menus
- Use `CommandMenu` for custom menus

## Commands

```bash
# Build and run via Xcode
# Cmd+R - Run
# Cmd+U - Test
# Cmd+B - Build
```

## Notes

[Add project-specific notes, sandboxing requirements, notarization, etc.]
