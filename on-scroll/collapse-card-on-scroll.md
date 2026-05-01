# Collapse Card on Scroll

**Trigger:** "on scroll, collapse the card height smoothly", "shrink the card as it scrolls past", "card gets smaller as it leaves the screen"

**Use when:** Each card in a vertical scroll should shrink (height, scale, or both) and fade as it scrolls toward the top edge of the viewport, then disappear smoothly.

**Don't use when:** You want a single header that collapses (use `sticky-shrink-toolbar.md` instead) or items entering the viewport should animate in (use `reveal-on-scroll.md`).

## APIs used

- `ScrollView` (iOS 13+)
- `.scrollTransition(_:axis:transition:)` (iOS 17+) — the workhorse here
- `.containerRelativeFrame(_:)` (iOS 17+) — keeps cards consistent

## Complete code

```swift
import SwiftUI

struct CollapseCardOnScroll: View {
    let items = (1...20).map { "Item \($0)" }

    var body: some View {
        ScrollView {
            LazyVStack(spacing: 16) {
                ForEach(items, id: \.self) { item in
                    CardView(title: item)
                        .scrollTransition(axis: .vertical) { content, phase in
                            // phase.value: -1 (above viewport) → 0 (centered) → +1 (below viewport)
                            // We collapse only as the card moves UP past center toward the top edge.
                            let collapseAmount = max(0, -phase.value)   // 0 when below or centered, 1 when above

                            return content
                                .scaleEffect(
                                    x: 1.0 - (collapseAmount * 0.15),  // shrink to 85% width
                                    y: 1.0 - (collapseAmount * 0.6),   // shrink height much more
                                    anchor: .top
                                )
                                .opacity(1.0 - collapseAmount)
                                .blur(radius: collapseAmount * 4)
                        }
                }
            }
            .padding()
            .scrollTargetLayout()
        }
        .contentMargins(.vertical, 16, for: .scrollContent)
    }
}

private struct CardView: View {
    let title: String

    var body: some View {
        RoundedRectangle(cornerRadius: 20)
            .fill(.background)
            .glassEffect()
            .frame(height: 160)
            .overlay(alignment: .leading) {
                VStack(alignment: .leading, spacing: 6) {
                    Text(title).font(.title2.bold())
                    Text("Tap for details").font(.subheadline).foregroundStyle(.secondary)
                }
                .padding()
            }
    }
}
```

## How it works

- `.scrollTransition` runs a closure for each scroll frame, giving you a `phase` whose `.value` ranges from `-1` (item above the viewport) through `0` (centered) to `+1` (below the viewport).
- We use `max(0, -phase.value)` so the effect only kicks in when the card moves *above* center — cards entering from the bottom stay full-size.
- Combining `scaleEffect` + `opacity` + `blur` is what makes the collapse feel premium. Any one of them alone reads as cheap.
- Anchor is `.top` so the card visually compresses *into* its top edge rather than collapsing toward its center (which would feel like teleporting).
- No explicit `.animation()` — `.scrollTransition` is driven by scroll position directly, so it's frame-perfect and interruptible by definition.

## Common variations

- **Collapse to a smaller fixed height instead of zero** — replace `1.0 - (collapseAmount * 0.6)` with `1.0 - (collapseAmount * 0.4)` (shrinks to 60% instead of 40%).
- **Collapse only height, no scale-X or blur** — remove the `x:` argument from `scaleEffect`, drop `.blur`. Keeps the effect more subtle.
- **Symmetric collapse (also shrinks as it appears from below)** — use `abs(phase.value)` instead of `max(0, -phase.value)`.
- **Collapse to a horizontal pill instead of disappearing** — replace `scaleEffect(y:)` collapse with a `.frame(height: 160 - (collapseAmount * 100))` modifier on the inner content.
- **Add a subtle rotation** — `.rotation3DEffect(.degrees(collapseAmount * -8), axis: (x: 1, y: 0, z: 0), anchor: .top)` — gives a "tipping back" feel.

## Pitfalls

- **Don't add `.animation()` to the card.** `.scrollTransition` is already scroll-driven; adding `.animation()` causes double-animation lag.
- **Don't put `.scrollTransition` on a parent stack.** It must be on each item directly, otherwise all items animate as one block.
- **`LazyVStack` is required, not `VStack`.** A non-lazy stack renders all items at once and breaks `.scrollTransition` phase tracking off-screen.
- **Don't use `GeometryReader`** to read scroll position for this — `.scrollTransition` exists exactly to avoid that pattern. `GeometryReader` invalidates the entire subtree per frame.
- **Reduce Motion.** For accessibility, gate the scale/blur on `@Environment(\.accessibilityReduceMotion)` — opacity-only is the appropriate fallback:
  ```swift
  @Environment(\.accessibilityReduceMotion) private var reduceMotion
  // inside the closure:
  return content
      .opacity(1.0 - collapseAmount)
      .scaleEffect(reduceMotion ? 1.0 : (1.0 - collapseAmount * 0.6), anchor: .top)
      .blur(radius: reduceMotion ? 0 : collapseAmount * 4)
  ```
