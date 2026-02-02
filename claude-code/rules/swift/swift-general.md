---
paths:
  - "**/*.swift"
---

# Swift Standards

## Naming Conventions

- **Types**: PascalCase (`UserProfile`, `NetworkManager`)
- **Functions/Variables**: camelCase (`fetchUser`, `isLoading`)
- **Constants**: camelCase (`maxRetryCount`)
- **Protocols**: Descriptive nouns or `-able`/`-ible` (`Codable`, `Identifiable`)

## Optionals

```swift
// Prefer optional binding
if let user = currentUser {
    print(user.name)
}

// Guard for early exit
guard let data = response.data else {
    return nil
}

// Nil coalescing for defaults
let name = user?.name ?? "Anonymous"

// Avoid force unwrapping (!)
// Bad: user!.name
// Good: user?.name ?? "Unknown"
```

## Error Handling

```swift
enum NetworkError: Error {
    case invalidURL
    case noData
    case decodingFailed(Error)
}

func fetchData() async throws -> Data {
    guard let url = URL(string: endpoint) else {
        throw NetworkError.invalidURL
    }
    
    let (data, _) = try await URLSession.shared.data(from: url)
    return data
}

// Usage
do {
    let data = try await fetchData()
} catch NetworkError.invalidURL {
    // Handle specific error
} catch {
    // Handle generic error
}
```

## Access Control

- Default to `private` and open up as needed
- Use `fileprivate` sparingly
- Mark types `final` when not designed for inheritance

## Prefer

- `let` over `var` when value doesn't change
- Value types (struct) over reference types (class) for data
- Protocol-oriented design
- Extensions to organize code
