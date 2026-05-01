# Reveal on Scroll

**Trigger:** "items fade in as they enter the screen", "list items rise into place on scroll", "reveal animation for cards"

**Use when:** Each item in a vertical scroll should fade in and rise into place as it enters the viewport from below.

**Don't use when:** Items should disappear as they leave the top of the viewport (use `collapse-card-on-scroll.md`).

## APIs used

- `ScrollView` + `LazyVStack`
- `.scrollTransition(_:axis:transition:)` (iOS 17+)

## Complete code

```swift
import SwiftUI

struct RevealOnScroll: View {
    let items = (1...30).map { "Item \($0)" }

    var body: some View {
        ScrollView {
            LazyVStack(spacing: 14) {
                ForEach(items, id: \.self) { item in
                    RowView(title: item)
                        .scrollTransition(
                            .interactive(timingCurve: .easeInOut),
                            axis: .vertical
                        ) { content, phase in
                            // phase.value: -1 (above) → 0 (centered) → +1 (below viewport)
                            // We only animate items appearing from below (phase.value > 0).
                            let entering = max(0, phase.value)

                            return content
                                .opacity(1 - entering)               // 0 when below, 1 when in view
                                .offset(y: entering * 40)            // rises 40pt into place
                                .blur(radius: entering * 2)
                        }
                }
            }
            .padding()
        }
    }
}

private struct RowView: View {
    let title: String

    var body: some View {
        HStack(spacing: 14) {
            RoundedRectangle(cornerRadius: 12)
                .fill(.tint.gradient)
                .frame(width: 56, height: 56)
            VStack(alignment: .leading, spacing: 4) {
                Text(title).font(.headline)
                Text("Subtitle").font(.subheadline).foregroundStyle(.secondary)
            }
            Spacer()
        }
        .padding(12)
        .background(.background.secondary, in: .rect(cornerRadius: 16))
    }
}
```

## How it works

- `.scrollTransition(.interactive(...))` runs every scroll frame and gives you a `phase` whose `.value` ranges from `-1` (above viewport) to `+1` (below viewport), with `0` at center.
- We use `max(0, phase.value)` so the effect only applies to items *below* the viewport — items already on screen stay full-opacity, items above the viewport (already scrolled past) don't animate.
- Combining `opacity` + `offset` + `blur` produces the "rises into place" effect. Each layer alone is too subtle; together they're crisp.
- `.interactive(timingCurve:)` makes the transition responsive to scroll velocity — fast scroll = quick transition, slow scroll = leisurely.
- No explicit animation needed — `.scrollTransition` is scroll-driven by design.

## Common variations

- **Symmetric (also fades out as it scrolls past the top)** — use `abs(phase.value)` instead of `max(0, phase.value)`. Items fade in from below and out at the top.
- **Slide from left instead of bottom** — replace `.offset(y: entering * 40)` with `.offset(x: entering * 60)`. Good for chat-like UIs.
- **Scale in instead of slide** — replace offset/blur with `.scaleEffect(1 - (entering * 0.15), anchor: .center)`.
- **No blur (cheaper, more subtle)** — drop the `.blur` line. Especially good if the row contains text — blur on text can read as visual noise.
- **Stronger reveal** — change `entering * 40` to `entering * 80`, items rise from further away. Use sparingly; large offsets can feel laggy.
- **Use a spring-like transition** — replace `.interactive(timingCurve: .easeInOut)` with `.animated(.spring(response: 0.5, dampingFraction: 0.8))`. The transition then has spring feel rather than tracking scroll directly.

## Pitfalls

- **Don't use `.transition()` for this.** `.transition()` runs only on insertion/removal; here items always exist (lazy-loaded) and just enter/leave the viewport.
- **`LazyVStack` is required**, not `VStack`. Non-lazy stacks render all items at full opacity at once.
- **Don't apply `.scrollTransition` to a parent stack.** It must be on each item individually.
- **Don't add `.animation()`** on top of `.scrollTransition` — they fight each other.
- **Don't blur text-only rows on slow devices.** Blur is GPU-accelerated but small text + blur can look mushy. Drop blur for text-heavy rows.
- **First-frame flash:** when the view first appears, items already in the viewport may briefly render at the "below viewport" state (faded, offset). If this is visible, ensure `.scrollTransition` is the only transition modifier and nothing else gates initial appearance.
- **Reduce Motion**: drop the `offset` and `blur`, keep only `opacity` for the fallback.
