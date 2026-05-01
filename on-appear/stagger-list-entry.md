# Stagger List Entry

**Trigger:** "list items animate in one by one", "cascading entrance", "stagger animation on appear", "items fade in with delay"

**Use when:** When a list or grid first appears, items should fade in with a cascading delay so they appear to land in sequence.

**Don't use when:** Items should animate as the user scrolls them into view (use `on-scroll/reveal-on-scroll.md`). Stagger is an entry animation, not a scroll-driven one.

## APIs used

- `.task(id:) { }` — async, cancel-aware lifecycle hook (preferred over `.onAppear`)
- `Animation.spring` with explicit `delay`
- `@State` array tracking which items have appeared

## Complete code

```swift
import SwiftUI

struct StaggerListEntry: View {
    let items = (1...12).map { "Item \($0)" }
    @State private var appearedIndices: Set<Int> = []

    var body: some View {
        ScrollView {
            LazyVStack(spacing: 12) {
                ForEach(Array(items.enumerated()), id: \.offset) { index, item in
                    RowView(title: item)
                        .opacity(appearedIndices.contains(index) ? 1 : 0)
                        .offset(y: appearedIndices.contains(index) ? 0 : 24)
                        .blur(radius: appearedIndices.contains(index) ? 0 : 4)
                        .animation(
                            .spring(response: 0.5, dampingFraction: 0.8)
                                .delay(Double(index) * 0.05),
                            value: appearedIndices
                        )
                }
            }
            .padding()
        }
        .task {
            // Trigger all items to appear; the staggered delay is in the .animation modifier
            appearedIndices = Set(items.indices)
        }
    }
}

private struct RowView: View {
    let title: String
    var body: some View {
        HStack {
            Circle().fill(.tint.gradient).frame(width: 40, height: 40)
            VStack(alignment: .leading) {
                Text(title).font(.headline)
                Text("Subtitle").font(.subheadline).foregroundStyle(.secondary)
            }
            Spacer()
        }
        .padding(12)
        .background(.background.secondary, in: .rect(cornerRadius: 14))
    }
}
```

## How it works

- We track which items have "appeared" in a `Set<Int>`. Initially empty.
- Inside `.task { }`, we set the entire set of indices at once. The state change is instant — but the animation modifier on each item has a different `.delay`, so each item animates with its own offset in time.
- The `delay(Double(index) * 0.05)` is the heart of the stagger: 50ms between each item. With 12 items, the full cascade is 600ms — feels deliberate without being slow.
- Combining `opacity`, `offset`, and `blur` is what makes the entrance feel premium. Each by itself is too plain.
- `.task { }` is preferred over `.onAppear { }` — it's async (so we can `await` if needed) and cancels automatically if the view disappears.

## Common variations

- **Faster cascade** — change `0.05` to `0.03`. Items appear nearly together; good for short lists.
- **Slower, more deliberate cascade** — change `0.05` to `0.08`. Use for hero screens with few items.
- **Cap the cascade duration regardless of count** — `delay(min(Double(index) * 0.05, 0.5))`. After 10 items, the delay maxes out at 500ms.
- **Slide from the side instead of below** — replace `.offset(y: ...)` with `.offset(x: appearedIndices.contains(index) ? 0 : -40)`. Good for chat-like UIs.
- **Scale instead of slide** — replace `.offset` with `.scaleEffect(appearedIndices.contains(index) ? 1 : 0.85, anchor: .leading)`.
- **Stagger only the first N items** — wrap in `if index < 8 { delay } else { 0 }`. Items beyond N appear immediately. Good for very long lists where only the first viewport benefits from stagger.
- **Reverse direction (last item first)** — change `Double(index) * 0.05` to `Double(items.count - 1 - index) * 0.05`.

## Pitfalls

- **Don't put `.animation()` on the parent stack.** It would animate every property of every child, including non-stagger changes (like data updates). Always scope the animation to the modifier.
- **Don't use `.onAppear { }` here.** It fires multiple times (e.g., after returning from a nav push) and lacks async support. `.task { }` is correct.
- **Don't trigger the stagger every time the data changes.** This animation is for *first appearance*. If items can change, key the appearance set by item identity, not index, so it doesn't replay when data updates.
- **Don't stagger lists with > 30 items.** A 1.5-second cascade feels broken. Cap with `min(...)` as shown in variations.
- **Animating `opacity` from 0 inside a list with a background can cause the row to flash.** Make sure the row's background is on the same view that's getting `.opacity` applied — otherwise you'll see a half-faded row with a fully opaque background.
- **Reduce Motion**: gate offset and blur on `\.accessibilityReduceMotion`. Keep only opacity, and reduce per-item delay to 0.02 so the cascade is barely perceptible:
  ```swift
  .delay(Double(index) * (reduceMotion ? 0.02 : 0.05))
  // and skip offset/blur in the reduceMotion branch
  ```
