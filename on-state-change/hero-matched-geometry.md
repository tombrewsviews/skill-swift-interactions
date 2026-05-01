# Hero / Matched Geometry Transition

**Trigger:** "thumbnail expands into detail view", "shared element transition", "hero animation between screens", "matched geometry"

**Use when:** A view should appear to morph from one location/size to another when state changes — e.g., a list thumbnail expanding into a full detail view, or a small avatar growing into a profile header.

**Don't use when:** The transition is between full screens with no visual continuity (use a regular `NavigationStack` push). Hero transitions are for *visual continuity* — the user should perceive the source and destination as the same element.

## APIs used

- `@Namespace` — declares a matching scope
- `.matchedGeometryEffect(id:in:properties:)` — pairs source and destination
- `.navigationTransition(.zoom(sourceID:in:))` (iOS 18+) — system-provided variant for navigation
- `.matchedTransitionSource(id:in:)` (iOS 18+) — companion to navigationTransition

## Complete code — in-place expand/collapse

```swift
import SwiftUI

struct HeroMatchedGeometry: View {
    @Namespace private var ns
    @State private var selectedID: Int?

    let items = (1...8).map { Item(id: $0, color: [.indigo, .purple, .pink, .blue, .teal, .green, .orange, .red][$0 - 1]) }

    var body: some View {
        ZStack {
            // Grid view
            ScrollView {
                LazyVGrid(columns: [.init(.adaptive(minimum: 120), spacing: 12)], spacing: 12) {
                    ForEach(items) { item in
                        if item.id != selectedID {
                            ItemTile(item: item)
                                .matchedGeometryEffect(id: item.id, in: ns)
                                .onTapGesture {
                                    selectedID = item.id
                                }
                        } else {
                            // placeholder so layout doesn't reflow
                            Color.clear
                                .aspectRatio(1, contentMode: .fit)
                        }
                    }
                }
                .padding()
            }

            // Detail view
            if let selectedID, let item = items.first(where: { $0.id == selectedID }) {
                Color.black.opacity(0.4)
                    .ignoresSafeArea()
                    .onTapGesture { self.selectedID = nil }

                ItemDetail(item: item)
                    .matchedGeometryEffect(id: item.id, in: ns)
                    .onTapGesture { self.selectedID = nil }
                    .padding()
            }
        }
        .animation(.spring(response: 0.5, dampingFraction: 0.85), value: selectedID)
    }
}

private struct Item: Identifiable {
    let id: Int
    let color: Color
}

private struct ItemTile: View {
    let item: Item
    var body: some View {
        RoundedRectangle(cornerRadius: 18)
            .fill(item.color.gradient)
            .aspectRatio(1, contentMode: .fit)
            .overlay {
                Text("\(item.id)")
                    .font(.title.bold())
                    .foregroundStyle(.white)
            }
    }
}

private struct ItemDetail: View {
    let item: Item
    var body: some View {
        RoundedRectangle(cornerRadius: 28)
            .fill(item.color.gradient)
            .frame(maxWidth: 360, maxHeight: 480)
            .overlay {
                VStack(spacing: 16) {
                    Text("\(item.id)").font(.system(size: 100, weight: .black))
                    Text("Detail").font(.title3).opacity(0.9)
                }
                .foregroundStyle(.white)
            }
    }
}
```

## Complete code — navigation zoom transition

For a hero transition across a navigation push (iOS 18+ — much simpler than the manual approach above):

```swift
import SwiftUI

struct HeroNavZoom: View {
    @Namespace private var ns
    let items = Array(1...12)

    var body: some View {
        NavigationStack {
            ScrollView {
                LazyVGrid(columns: [.init(.adaptive(minimum: 120), spacing: 12)], spacing: 12) {
                    ForEach(items, id: \.self) { id in
                        NavigationLink {
                            DetailView(id: id)
                                .navigationTransition(.zoom(sourceID: id, in: ns))
                        } label: {
                            RoundedRectangle(cornerRadius: 18)
                                .fill(Color(hue: Double(id) / 12.0, saturation: 0.7, brightness: 0.8).gradient)
                                .aspectRatio(1, contentMode: .fit)
                                .overlay { Text("\(id)").font(.title.bold()).foregroundStyle(.white) }
                                .matchedTransitionSource(id: id, in: ns)
                        }
                    }
                }.padding()
            }
            .navigationTitle("Hero Zoom")
        }
    }
}

private struct DetailView: View {
    let id: Int
    var body: some View {
        Color(hue: Double(id) / 12.0, saturation: 0.7, brightness: 0.8)
            .ignoresSafeArea()
            .overlay {
                Text("\(id)").font(.system(size: 200, weight: .black)).foregroundStyle(.white)
            }
    }
}
```

## How it works

**In-place version:**
- `@Namespace private var ns` declares a matching scope. Both the source and destination view need to use the same namespace.
- `.matchedGeometryEffect(id:in:)` on both source (the tile) and destination (the detail) tells SwiftUI: "these are the same view, animate between them."
- The conditional rendering (`if item.id != selectedID { ItemTile } else { placeholder }`) is critical — the source must be removed from the hierarchy when the destination appears, otherwise SwiftUI sees both at once and can't morph.
- The `Color.clear` placeholder preserves grid layout so other tiles don't reflow.
- The `.animation(.spring(...), value: selectedID)` drives the morph — no need to wrap state changes in `withAnimation`.

**Navigation zoom version (iOS 18+, much simpler):**
- `.matchedTransitionSource(id:in:)` on the source (in the list).
- `.navigationTransition(.zoom(sourceID:in:))` on the destination (the pushed view).
- The system handles everything else — the push transition becomes a zoom from the source rect.

## Common variations

- **Different corner radii on source vs destination** — works automatically. The system interpolates the corner radius during the morph.
- **Match only frame, not opacity** — use `.matchedGeometryEffect(id:in:properties: [.frame])` (default is `.frame` only on the source side; explicit on destination guarantees behavior).
- **Match only origin, not size** — `.matchedGeometryEffect(id:in:properties: [.position])`. Source slides to destination position but doesn't grow.
- **Multiple matched elements** (e.g., card + title + image all morphing together) — give each its own ID:
  ```swift
  Text(item.title).matchedGeometryEffect(id: "title-\(item.id)", in: ns)
  Image(item.image).matchedGeometryEffect(id: "image-\(item.id)", in: ns)
  ```
- **Animate via a longer spring for emphasis** — `.spring(response: 0.65, dampingFraction: 0.85)`. The morph feels more deliberate, almost theatrical.

## Pitfalls

- **Don't show source and destination simultaneously.** SwiftUI needs to know which is which. Use a conditional or `if/else`. If both render at once, the matched-geometry system can't determine the canonical view.
- **The placeholder `Color.clear` is critical** in grids/stacks to prevent reflow. Without it, when the source is removed, sibling items reflow to fill the gap and the destination animates from a moving target.
- **Don't `.matchedGeometryEffect` two different namespaces.** They have to be the same `@Namespace` instance — usually declared in the parent that owns both source and destination.
- **Don't put the matched view inside a list with reuse semantics** without careful ID management. List row reuse can confuse the matching system.
- **For navigation zoom (`.zoom(sourceID:in:)`), the source must use `.matchedTransitionSource(id:in:)`, NOT `.matchedGeometryEffect`.** They're different APIs for different use cases.
- **30+ simultaneous matched IDs in one namespace is a perf cliff.** Each match runs a layout pass. If animating a grid of 50+ items into a list, gate so only on-screen items are matched.
- **Reduce Motion**: matched geometry is inherently spatial. Under `\.accessibilityReduceMotion`, replace with a cross-fade. For navigation zoom, the system handles this automatically.
