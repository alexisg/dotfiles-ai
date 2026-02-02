# Project Context

SwiftUI iOS application.

## Tech Stack

- SwiftUI
- Swift 5.9+
- iOS 17+ (or specify minimum deployment target)
- [Additional frameworks: CoreData, CloudKit, etc.]

## Key Directories

- `App/` - App entry point and configuration
- `Views/` - SwiftUI views
- `ViewModels/` - ObservableObjects and business logic
- `Models/` - Data models
- `Services/` - API clients, persistence, etc.
- `Utilities/` - Extensions and helpers

## Conventions

### Views
- One View per file
- Extract subviews for reusability
- Use `#Preview` macro for previews

### State Management
- `@State` for local view state
- `@StateObject` to own ObservableObjects
- `@ObservedObject` for passed ObservableObjects
- `@EnvironmentObject` for app-wide state

### Navigation
- Use `NavigationStack` (iOS 16+)
- Value-based navigation with `.navigationDestination`
- Programmatic navigation with `NavigationPath`

### Naming
- Views: `NounView.swift` (e.g., `ProfileView.swift`)
- ViewModels: `NounViewModel.swift`
- Models: `Noun.swift`

## Commands

```bash
# Build and run via Xcode
# Cmd+R - Run
# Cmd+U - Test
# Cmd+B - Build
```

## Notes

[Add project-specific notes, API endpoints, third-party SDKs, etc.]
