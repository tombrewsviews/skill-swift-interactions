# Search Toolbar Minimize

**Trigger:** "search field collapses to icon", "search bar minimizes when scrolling", "iOS 26 search toolbar behavior"

**Use when:** A search field should collapse to a magnifying-glass icon as the user scrolls and expand back into a full search field when tapped or scrolled to top. This is the iOS 26 system behavior — you opt in.

**Don't use when:** You want a fully custom search bar with no system integration (you'll lose all the iOS 26 search affordances). For 99% of cases, use the system behavior.

## APIs used

- `.searchable(text:placement:prompt:)` (iOS 15+, refined in 26)
- `.searchToolbarBehavior(.minimize)` (iOS 26+) — the new minimize behavior
- `Tab(role: .search)` (iOS 26+) — the floating search tab role
- `@FocusState` — track whether the search field is focused (optional)

## Complete code

```swift
import SwiftUI

struct SearchToolbarMinimize: View {
    @State private var query = ""
    @State private var results: [String] = []

    let allItems = (1...50).map { "Item \($0)" }

    var body: some View {
        NavigationStack {
            ScrollView {
                LazyVStack(spacing: 8) {
                    ForEach(filteredItems, id: \.self) { item in
                        HStack {
                            Text(item).font(.headline)
                            Spacer()
                            Image(systemName: "chevron.right").font(.caption.bold()).foregroundStyle(.secondary)
                        }
                        .padding()
                        .background(.background.secondary, in: .rect(cornerRadius: 12))
                    }
                }
                .padding()
            }
            .navigationTitle("Browse")
            .searchable(text: $query, placement: .navigationBarDrawer(displayMode: .always), prompt: "Search items")
            .searchToolbarBehavior(.minimize)
        }
    }

    private var filteredItems: [String] {
        if query.isEmpty { return allItems }
        return allItems.filter { $0.localizedCaseInsensitiveContains(query) }
    }
}

// MARK: - Inside a TabView with the search tab role

struct SearchAsTabRole: View {
    @State private var selectedTab: Tab = .home
    @State private var query = ""

    enum Tab: Hashable { case home, library, search }

    var body: some View {
        TabView(selection: $selectedTab) {
            SwiftUI.Tab("Home", systemImage: "house", value: Tab.home) {
                NavigationStack { Text("Home content").padding() }
            }
            SwiftUI.Tab("Library", systemImage: "books.vertical", value: Tab.library) {
                NavigationStack { Text("Library content").padding() }
            }
            // The iOS 26 floating search tab — sits to the right, morphs into a search field when tapped
            SwiftUI.Tab(value: Tab.search, role: .search) {
                NavigationStack {
                    ScrollView {
                        LazyVStack { ForEach(0..<30) { i in Text("Result \(i)").padding() } }
                    }
                    .navigationTitle("Search")
                    .searchable(text: $query)
                    .searchToolbarBehavior(.minimize)
                }
            }
        }
        .tabBarMinimizeBehavior(.onScrollDown)
    }
}
```

## How it works

**Search toolbar minimize:**
- `.searchable(text:)` is the existing iOS 15+ way to add a search bar to a navigation stack.
- `.searchToolbarBehavior(.minimize)` is the iOS 26 addition: the search field collapses to a magnifying-glass icon as the user scrolls past a threshold, and expands back when they scroll up or tap the icon.
- This is one line added to existing `.searchable` code, but it makes a huge difference in how iOS 26 a screen feels.

**Search as a tab role:**
- `Tab(role: .search)` is the new iOS 26 tab bar element — a floating search tab anchored to the right side of the tab bar.
- When the user taps it, it morphs into a full search field with keyboard. When dismissed, it shrinks back into the tab.
- Combined with `.tabBarMinimizeBehavior(.onScrollDown)`, the entire tab bar (including the search tab) collapses while scrolling.
- This is the single biggest visual differentiator between an iOS 18 app and an iOS 26 app — get it right and the app feels current; get it wrong and the app feels dated.

## Common variations

- **Search field always visible (no minimize)** — drop the `.searchToolbarBehavior(.minimize)` line. The search field stays expanded.
- **Search with scopes** — add `.searchScopes(...)`:
  ```swift
  .searchable(text: $query)
  .searchScopes($scope) {
      Text("All").tag(SearchScope.all)
      Text("Recent").tag(SearchScope.recent)
  }
  ```
- **Search with suggestions** — add `.searchSuggestions { ... }` providing tappable suggestion rows:
  ```swift
  .searchSuggestions {
      ForEach(suggestions) { Text($0).searchCompletion($0) }
  }
  ```
- **Programmatic focus on appear** — `@FocusState var searchFocused: Bool` + `.searchFocused($searchFocused)` — set `searchFocused = true` in `.task { }`.
- **Custom placement** — `.searchable(text: $query, placement: .toolbar)` puts the search field in the navigation bar instead of below it. iOS 26 supports both placements with minimize behavior.
- **Cancel button visibility** — controlled automatically. To force visible: `.searchPresentationToolbarBehavior(.alwaysVisible)`.

## Pitfalls

- **Don't build a custom search field from a `TextField` if you want iOS 26 behavior.** You lose all the system affordances — minimize, suggestions, scopes, accessibility, keyboard handling.
- **Don't use `.searchable` outside a `NavigationStack`.** It has no toolbar to attach to and silently does nothing.
- **`.searchToolbarBehavior(.minimize)` requires the screen to scroll.** On a static screen with no scroll, the behavior has nothing to react to. It's not an error, just a no-op.
- **Don't combine `Tab(role: .search)` with a manual search button in the navigation bar.** The user gets two ways to invoke search — confusing. Pick one.
- **Don't override the search tab's icon.** `Tab(role: .search)` provides the system magnifying-glass icon and expects to use it — passing a custom system image conflicts with the morph behavior.
- **The minimize threshold isn't customizable.** It's a system-determined value (~60pt of scroll). If you need a different threshold, the system behavior isn't right for you, and you should accept that you're building something less idiomatic.
- **Reduce Motion**: the system handles this — under Reduce Motion, the minimize transition becomes a cross-fade rather than a morph. No manual gating needed.
