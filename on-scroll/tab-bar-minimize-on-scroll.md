# Tab Bar Minimize on Scroll

**Trigger:** "tab bar minimizes when scrolling", "hide tab bar on scroll down", "auto-collapse tab bar"

**Use when:** The system tab bar should minimize while the user scrolls down, restore when they stop or scroll up. This is the iOS 26 default behavior — you only opt in or tune.

**Don't use when:** You want to fully hide the tab bar based on a state flag (use `.toolbar(.hidden, for: .tabBar)` directly).

## APIs used

- `TabView` (iOS 26)
- `.tabBarMinimizeBehavior(_:)` (iOS 26)
- `Tab(role: .search)` (iOS 26) — the floating search tab
- `.tabViewBottomAccessory { }` (iOS 26) — persistent accessory above tab bar

## Complete code

```swift
import SwiftUI

struct TabBarMinimizeOnScroll: View {
    @State private var selectedTab: AppTab = .home

    var body: some View {
        TabView(selection: $selectedTab) {
            Tab("Home", systemImage: "house", value: AppTab.home) {
                NavigationStack { HomeFeed() }
            }
            Tab("Library", systemImage: "books.vertical", value: AppTab.library) {
                NavigationStack { LibraryView() }
            }
            // The iOS 26 floating search tab — morphs into a search field on tap
            Tab(value: AppTab.search, role: .search) {
                NavigationStack { SearchView() }
            }
        }
        // Minimize tab bar as user scrolls down; restore when they scroll up or stop.
        .tabBarMinimizeBehavior(.onScrollDown)
        // Optional persistent accessory (mini-player style) ABOVE the tab bar
        .tabViewBottomAccessory {
            NowPlayingBar()
        }
    }
}

private enum AppTab: Hashable { case home, library, search }

private struct HomeFeed: View {
    var body: some View {
        ScrollView {
            LazyVStack(spacing: 12) {
                ForEach(0..<40) { i in
                    RoundedRectangle(cornerRadius: 16)
                        .fill(.tint.gradient.opacity(0.5))
                        .frame(height: 100)
                        .overlay(Text("Feed item \(i)").foregroundStyle(.white))
                        .padding(.horizontal)
                }
            }
            .padding(.vertical)
        }
        .navigationTitle("Home")
    }
}

private struct LibraryView: View {
    var body: some View {
        ScrollView {
            LazyVStack { ForEach(0..<30) { i in Text("Library row \(i)").padding() } }
        }
        .navigationTitle("Library")
    }
}

private struct SearchView: View {
    @State private var query = ""
    var body: some View {
        ScrollView { Text("Search results").padding() }
            .navigationTitle("Search")
            .searchable(text: $query)
            .searchToolbarBehavior(.minimize)   // search field collapses to icon while scrolling
    }
}

private struct NowPlayingBar: View {
    var body: some View {
        HStack(spacing: 12) {
            RoundedRectangle(cornerRadius: 6).fill(.tint).frame(width: 36, height: 36)
            VStack(alignment: .leading, spacing: 2) {
                Text("Now Playing").font(.subheadline.bold())
                Text("Artist · Song").font(.caption).foregroundStyle(.secondary)
            }
            Spacer()
            Image(systemName: "play.fill")
        }
        .padding(.horizontal)
        .frame(height: 56)
    }
}
```

## How it works

- `.tabBarMinimizeBehavior(.onScrollDown)` is the one-liner that opts into iOS 26's auto-minimize behavior. As scroll velocity exceeds a threshold downward, the tab bar collapses to a thin pill. When the user pauses or scrolls up, it restores.
- `Tab(role: .search)` produces the floating search-style tab on the right side that morphs into a search field when tapped. **This is the single biggest "tells" of an iOS 26 app vs older apps.**
- `.tabViewBottomAccessory { }` adds a persistent bar (mini-player, ongoing call indicator, etc.) above the tab bar. It also minimizes in sync.
- `.searchToolbarBehavior(.minimize)` inside the search tab makes the search field collapse to a magnifying-glass icon as the user scrolls — same family of behavior.

## Common variations

- **Always-visible tab bar** — change `.tabBarMinimizeBehavior(.onScrollDown)` to `.tabBarMinimizeBehavior(.never)`. Default for older apps that haven't been updated.
- **Manually hide the tab bar entirely** (e.g., for a full-screen player) — `.toolbar(.hidden, for: .tabBar)` on the destination view.
- **No bottom accessory** — drop the `.tabViewBottomAccessory` block.
- **Bottom accessory only on certain tabs** — wrap it in a conditional based on `selectedTab`.
- **Hide based on scroll AND show during specific actions** — combine: use `.tabBarMinimizeBehavior(.onScrollDown)` and additionally bind a `@State var hideForAction: Bool` to a `.toolbar(hideForAction ? .hidden : .visible, for: .tabBar)` on a child view.

## Pitfalls

- **Don't replace the system tab bar with a custom HStack.** You lose `tabBarMinimizeBehavior`, `tabViewBottomAccessory`, the search tab role, and accessibility integrations. The iOS 26 tab bar is a feature surface, not just decoration.
- **Don't put a custom toolbar at the bottom of the screen.** It will visually conflict with the tab bar minimize animation. Use `.tabViewBottomAccessory` for persistent bottom UI.
- **Search tab role is iOS 26-only.** No fallback needed since this skill is iOS 26 only, but be aware that taking this code to an older project will require changes.
- **`.tabBarMinimizeBehavior(.onScrollDown)` requires the tab content to be a scroll view.** If your tab is a static screen, the modifier does nothing — that's fine, but don't expect it to minimize on tap or non-scroll gestures.
- **Don't change the bottom accessory content per-frame on scroll.** It's not designed for scroll-driven animation — only for state-based content (now playing, ongoing call).
