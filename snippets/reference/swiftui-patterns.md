# SwiftUI Patterns Reference

Copy-paste patterns for common SwiftUI implementations.

## Views

### Basic View

```swift
struct ContentView: View {
    var body: some View {
        VStack {
            Text("Hello, World!")
        }
    }
}

#Preview {
    ContentView()
}
```

### View with State

```swift
struct CounterView: View {
    @State private var count = 0
    
    var body: some View {
        VStack(spacing: 20) {
            Text("Count: \(count)")
                .font(.largeTitle)
            
            HStack {
                Button("Decrement") { count -= 1 }
                Button("Increment") { count += 1 }
            }
        }
    }
}
```

### View with Binding

```swift
struct ToggleRow: View {
    let title: String
    @Binding var isOn: Bool
    
    var body: some View {
        Toggle(title, isOn: $isOn)
    }
}

// Usage
@State private var notificationsEnabled = true

ToggleRow(title: "Notifications", isOn: $notificationsEnabled)
```

## Navigation

### NavigationStack with Destinations

```swift
struct ContentView: View {
    @State private var path = NavigationPath()
    
    var body: some View {
        NavigationStack(path: $path) {
            List(items) { item in
                NavigationLink(value: item) {
                    ItemRow(item: item)
                }
            }
            .navigationTitle("Items")
            .navigationDestination(for: Item.self) { item in
                ItemDetailView(item: item)
            }
        }
    }
    
    // Programmatic navigation
    func navigateTo(_ item: Item) {
        path.append(item)
    }
}
```

### Tab View

```swift
struct MainTabView: View {
    @State private var selectedTab = 0
    
    var body: some View {
        TabView(selection: $selectedTab) {
            HomeView()
                .tabItem {
                    Label("Home", systemImage: "house")
                }
                .tag(0)
            
            SearchView()
                .tabItem {
                    Label("Search", systemImage: "magnifyingglass")
                }
                .tag(1)
            
            ProfileView()
                .tabItem {
                    Label("Profile", systemImage: "person")
                }
                .tag(2)
        }
    }
}
```

## Sheets and Modals

### Sheet Presentation

```swift
struct ParentView: View {
    @State private var showSheet = false
    @State private var selectedItem: Item?
    
    var body: some View {
        Button("Show Sheet") {
            showSheet = true
        }
        .sheet(isPresented: $showSheet) {
            SheetView()
        }
        // Or with item binding
        .sheet(item: $selectedItem) { item in
            DetailSheet(item: item)
        }
    }
}

struct SheetView: View {
    @Environment(\.dismiss) private var dismiss
    
    var body: some View {
        NavigationStack {
            Text("Sheet Content")
                .toolbar {
                    ToolbarItem(placement: .cancellationAction) {
                        Button("Done") { dismiss() }
                    }
                }
        }
        .presentationDetents([.medium, .large])
    }
}
```

### Alert

```swift
struct AlertExample: View {
    @State private var showAlert = false
    @State private var showConfirmation = false
    
    var body: some View {
        VStack {
            Button("Show Alert") { showAlert = true }
            Button("Show Confirmation") { showConfirmation = true }
        }
        .alert("Notice", isPresented: $showAlert) {
            Button("OK") { }
        } message: {
            Text("This is an informational alert.")
        }
        .confirmationDialog("Are you sure?", isPresented: $showConfirmation) {
            Button("Delete", role: .destructive) { }
            Button("Cancel", role: .cancel) { }
        }
    }
}
```

## Lists

### Basic List

```swift
struct ItemListView: View {
    let items: [Item]
    
    var body: some View {
        List(items) { item in
            ItemRow(item: item)
        }
    }
}
```

### List with Sections

```swift
struct GroupedListView: View {
    let sections: [Section]
    
    var body: some View {
        List {
            ForEach(sections) { section in
                Section(section.title) {
                    ForEach(section.items) { item in
                        ItemRow(item: item)
                    }
                }
            }
        }
        .listStyle(.insetGrouped)
    }
}
```

### Swipe Actions

```swift
List {
    ForEach(items) { item in
        ItemRow(item: item)
            .swipeActions(edge: .trailing) {
                Button(role: .destructive) {
                    delete(item)
                } label: {
                    Label("Delete", systemImage: "trash")
                }
            }
            .swipeActions(edge: .leading) {
                Button {
                    toggleFavorite(item)
                } label: {
                    Label("Favorite", systemImage: "star")
                }
                .tint(.yellow)
            }
    }
}
```

## Forms

### Settings Form

```swift
struct SettingsView: View {
    @State private var username = ""
    @State private var notificationsEnabled = true
    @State private var selectedTheme = Theme.system
    
    var body: some View {
        Form {
            Section("Account") {
                TextField("Username", text: $username)
            }
            
            Section("Preferences") {
                Toggle("Enable Notifications", isOn: $notificationsEnabled)
                
                Picker("Theme", selection: $selectedTheme) {
                    ForEach(Theme.allCases) { theme in
                        Text(theme.rawValue).tag(theme)
                    }
                }
            }
            
            Section {
                Button("Save", action: save)
            }
        }
    }
}
```

## Async Data Loading

### View with Async Loading

```swift
struct DataView: View {
    @State private var items: [Item] = []
    @State private var isLoading = true
    @State private var error: Error?
    
    var body: some View {
        Group {
            if isLoading {
                ProgressView()
            } else if let error {
                ErrorView(error: error, retry: loadData)
            } else {
                ItemList(items: items)
            }
        }
        .task {
            await loadData()
        }
    }
    
    func loadData() async {
        isLoading = true
        error = nil
        
        do {
            items = try await api.fetchItems()
        } catch {
            self.error = error
        }
        
        isLoading = false
    }
}
```

### ViewModel Pattern

```swift
@MainActor
class ItemListViewModel: ObservableObject {
    @Published var items: [Item] = []
    @Published var isLoading = false
    @Published var error: Error?
    
    private let api: APIClient
    
    init(api: APIClient = .shared) {
        self.api = api
    }
    
    func loadItems() async {
        isLoading = true
        defer { isLoading = false }
        
        do {
            items = try await api.fetchItems()
        } catch {
            self.error = error
        }
    }
}

struct ItemListView: View {
    @StateObject private var viewModel = ItemListViewModel()
    
    var body: some View {
        List(viewModel.items) { item in
            ItemRow(item: item)
        }
        .overlay {
            if viewModel.isLoading {
                ProgressView()
            }
        }
        .task {
            await viewModel.loadItems()
        }
        .refreshable {
            await viewModel.loadItems()
        }
    }
}
```

## Common Modifiers

### Conditional Modifier

```swift
extension View {
    @ViewBuilder
    func `if`<Transform: View>(
        _ condition: Bool,
        transform: (Self) -> Transform
    ) -> some View {
        if condition {
            transform(self)
        } else {
            self
        }
    }
}

// Usage
Text("Hello")
    .if(isHighlighted) { view in
        view.foregroundColor(.yellow)
    }
```

### Loading Overlay

```swift
extension View {
    func loadingOverlay(_ isLoading: Bool) -> some View {
        overlay {
            if isLoading {
                ZStack {
                    Color.black.opacity(0.3)
                    ProgressView()
                        .tint(.white)
                }
            }
        }
    }
}
```
