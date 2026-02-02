---
paths:
  - "**/*.swift"
---

# SwiftUI iOS

## View Structure

```swift
struct ContentView: View {
    // 1. State properties
    @State private var isLoading = false
    @StateObject private var viewModel = ViewModel()
    
    // 2. Environment
    @Environment(\.dismiss) private var dismiss
    
    // 3. Body
    var body: some View {
        content
            .onAppear { loadData() }
    }
    
    // 4. Computed view properties
    private var content: some View {
        // ...
    }
    
    // 5. Methods
    private func loadData() { }
}
```

## Navigation (iOS 16+)

```swift
// NavigationStack with value-based navigation
NavigationStack {
    List(items) { item in
        NavigationLink(value: item) {
            ItemRow(item: item)
        }
    }
    .navigationDestination(for: Item.self) { item in
        ItemDetail(item: item)
    }
}

// Programmatic navigation
@State private var path = NavigationPath()

NavigationStack(path: $path) {
    // ...
}

// Navigate programmatically
path.append(item)
```

## State Management

- `@State` - Simple local state
- `@StateObject` - Own the ObservableObject
- `@ObservedObject` - Passed from parent
- `@EnvironmentObject` - App-wide shared state
- `@Binding` - Two-way connection to parent state

## iOS-Specific

```swift
// Safe area handling
.ignoresSafeArea(.keyboard)
.safeAreaInset(edge: .bottom) { }

// Sheet presentation
.sheet(isPresented: $showSheet) {
    SheetContent()
        .presentationDetents([.medium, .large])
}

// Tab bar
TabView {
    HomeView().tabItem { Label("Home", systemImage: "house") }
    SettingsView().tabItem { Label("Settings", systemImage: "gear") }
}
```
