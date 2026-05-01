# Drag to Reorder

**Trigger:** "drag to reorder list", "long press and drag to rearrange", "reorderable list items"

**Use when:** Items in a list should be reorderable by long-press-and-drag.

**Don't use when:** A simple `List` with `EditButton()` is enough — `List` has built-in reordering via `.onMove(perform:)`. Use this recipe only if you need a custom non-`List` layout (grid, custom layout) or you want richer drag visuals.

## APIs used

- `List` + `.onMove(perform:)` — the simple built-in approach
- `LazyVStack` + `.draggable(_:)` + `.dropDestination(for:action:)` (iOS 16+) — for custom layouts
- `@State` array as the data source

## Complete code — built-in (preferred)

```swift
import SwiftUI

struct ReorderListBuiltIn: View {
    @State private var items = (1...8).map { "Item \($0)" }

    var body: some View {
        NavigationStack {
            List {
                ForEach(items, id: \.self) { item in
                    HStack {
                        Image(systemName: "line.3.horizontal").foregroundStyle(.secondary)
                        Text(item)
                    }
                }
                .onMove { indices, newOffset in
                    items.move(fromOffsets: indices, toOffset: newOffset)
                }
            }
            .toolbar { EditButton() }
            .navigationTitle("Reorder")
        }
    }
}
```

That's it for the built-in version. Tap "Edit" → drag handles appear → user reorders. **Use this version unless the design specifically calls for something else.**

## Complete code — custom drag-to-reorder

For a custom layout (e.g., grid, ZStack of cards) where `List` doesn't work:

```swift
import SwiftUI
import UniformTypeIdentifiers

struct ReorderListCustom: View {
    @State private var items: [ReorderItem] = (1...8).map { ReorderItem(text: "Card \($0)") }
    @State private var draggingItem: ReorderItem?

    var body: some View {
        ScrollView {
            LazyVStack(spacing: 10) {
                ForEach(items) { item in
                    CardRow(item: item)
                        .opacity(draggingItem?.id == item.id ? 0.4 : 1)
                        .scaleEffect(draggingItem?.id == item.id ? 1.04 : 1)
                        .draggable(item.id.uuidString) {
                            // Preview shown under the user's finger while dragging
                            CardRow(item: item).frame(maxWidth: 320)
                        }
                        .dropDestination(for: String.self) { dropped, _ in
                            handleDrop(dropped: dropped, target: item)
                            return true
                        } isTargeted: { targeted in
                            if targeted, draggingItem == nil {
                                draggingItem = items.first { item.id == $0.id }
                            }
                        }
                        .animation(.spring(response: 0.4, dampingFraction: 0.8), value: items)
                }
            }
            .padding()
        }
        .onChange(of: draggingItem) { _, newValue in
            // Clear drag state when drop completes
            if newValue == nil { /* nothing */ }
        }
    }

    private func handleDrop(dropped: [String], target: ReorderItem) {
        guard let draggedID = dropped.first.flatMap(UUID.init),
              let fromIndex = items.firstIndex(where: { $0.id == draggedID }),
              let toIndex = items.firstIndex(where: { $0.id == target.id }),
              fromIndex != toIndex
        else {
            draggingItem = nil
            return
        }
        withAnimation(.spring(response: 0.45, dampingFraction: 0.85)) {
            let item = items.remove(at: fromIndex)
            items.insert(item, at: toIndex)
            draggingItem = nil
        }
    }
}

private struct ReorderItem: Identifiable, Equatable {
    let id = UUID()
    let text: String
}

private struct CardRow: View {
    let item: ReorderItem
    var body: some View {
        HStack {
            Image(systemName: "line.3.horizontal").foregroundStyle(.secondary)
            Text(item.text).font(.headline)
            Spacer()
        }
        .padding()
        .background(.background.secondary, in: .rect(cornerRadius: 14))
    }
}
```

## How it works

**Built-in version:**
- `.onMove(perform:)` is the standard `List` reorder hook. When wrapped in a `ForEach`, drag handles appear in edit mode (or always, with iOS 16's `.swipeActions` and certain list styles).
- The closure provides the moved items' indices and target offset; you call `.move(fromOffsets:toOffset:)` on your data array.
- Reorder animation is automatic and looks correct.

**Custom version:**
- `.draggable(_:preview:)` makes a view a drag source. The string we pass is the item's ID, used to identify it on drop. The preview view shows under the user's finger.
- `.dropDestination(for:action:isTargeted:)` makes a view a drop target. When the user drops on it, the action fires with the dragged data; `isTargeted` notifies as the user hovers over.
- We track `draggingItem` as `@State` to dim/scale the source item while it's being dragged.
- On successful drop, we remove the dragged item from its position and reinsert at the target's position, wrapped in a spring animation so the layout reflows smoothly.

## Common variations

- **Grid reordering** — replace `LazyVStack` with `LazyVGrid(columns: [GridItem(.adaptive(minimum: 100))])`. Same `.draggable`/`.dropDestination` modifiers; the grid handles layout.
- **Visible drop indicator** (line between rows) — add a thin `Capsule()` between rows whose opacity is 1 when targeted, 0 otherwise. Compute target index based on hover position.
- **Drag handles only** (not whole-row drag) — apply `.draggable` to a small icon view rather than the row, by extracting the icon and giving it the modifier.
- **Long-press to start drag** — `.draggable` already requires a brief press. To require longer, wrap in `.onLongPressGesture(minimumDuration: 0.5) { /* enable drag */ }` with a `@State var isDraggable: Bool` gating `.draggable`.
- **Multi-select drag** — track a `Set<UUID>` of selected items, call `.draggable` returning multiple items, and on drop move them all at once.

## Pitfalls

- **Use `List` if it fits.** The custom version is significantly more code and has more edge cases (drop on empty space, partial-overlap drops, etc.). Don't reach for it without reason.
- **Don't update `draggingItem` from inside `withAnimation`** — animating its identity changes can fight `.scaleEffect` reads. Set `draggingItem = nil` first, then animate the array mutation.
- **Don't omit the `preview:` argument** — without it, the dragged item shows as a system-generated preview which often looks wrong.
- **`.onMove` only works inside `ForEach` inside `List`.** It doesn't work in `LazyVStack` or `LazyVGrid` — that's why the custom version exists.
- **Don't reorder during the drag.** Wait for the drop to complete. Mid-drag reorders cause the dragged item to keep changing index, which jitters the preview.
- **Test on a real device for haptics.** Simulator doesn't render haptic feedback during drag handoffs. The system handles them automatically; just be aware.
- **Reduce Motion**: drag-to-reorder is inherently movement-based. Respect `\.accessibilityReduceMotion` by removing the scale on the dragged item and using a faster, less bouncy spring on the reorder animation.
