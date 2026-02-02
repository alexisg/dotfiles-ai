---
paths:
  - "**/*.swift"
---

# SwiftUI macOS

## App Structure

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .commands {
            AppCommands()
        }
        
        Settings {
            SettingsView()
        }
        
        MenuBarExtra("App", systemImage: "star") {
            MenuBarContent()
        }
    }
}
```

## Window Management

```swift
// Open new window
@Environment(\.openWindow) private var openWindow

Button("Open Detail") {
    openWindow(id: "detail")
}

// Window configuration
WindowGroup(id: "detail") {
    DetailView()
}
.windowResizability(.contentSize)
.defaultSize(width: 400, height: 300)
```

## Menus and Commands

```swift
struct AppCommands: Commands {
    var body: some Commands {
        CommandGroup(after: .newItem) {
            Button("New Document") {
                // action
            }
            .keyboardShortcut("n", modifiers: [.command, .shift])
        }
        
        CommandMenu("Custom") {
            Button("Action") { }
        }
    }
}
```

## macOS-Specific UI

```swift
// Sidebar navigation
NavigationSplitView {
    List(selection: $selection) {
        // Sidebar items
    }
    .navigationSplitViewColumnWidth(min: 180, ideal: 200)
} detail: {
    DetailView()
}

// Table view
Table(items, selection: $selection) {
    TableColumn("Name", value: \.name)
    TableColumn("Date", value: \.date)
}

// Context menus
.contextMenu {
    Button("Delete") { }
}
```

## Menu Bar Apps

```swift
MenuBarExtra {
    VStack {
        StatusView()
        Divider()
        Button("Quit") { NSApp.terminate(nil) }
    }
    .frame(width: 250)
} label: {
    Image(systemName: "star")
}
.menuBarExtraStyle(.window)
```
