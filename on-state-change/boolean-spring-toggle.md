# Boolean Spring Toggle (Expand / Collapse / Show / Hide)

**Trigger:** "expand collapse on toggle", "show hide with animation", "boolean state change spring", "card expands when tapped", "section accordion"

**Use when:** A view should spring between two visual states when a Bool flips — expanded/collapsed, expanded/peek, visible/hidden, on/off. The most common animation pattern in apps.

**Don't use when:** The state has more than two values (use `phase-animator-intro.md` for sequenced multi-state) or the state involves a hero transition between screens (use `hero-matched-geometry.md`).

## APIs used

- `withAnimation(_:_:)` — for imperative state changes from button actions
- `.animation(_:value:)` — for declarative animations that follow a value
- `Animation.spring`, `.snappy`, `.bouncy`, `.smooth`

## Complete code

```swift
import SwiftUI

struct BooleanSpringToggle: View {
    @State private var expanded = false
    @State private var showDetails = false
    @State private var liked = false

    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 24) {
                // 1. Accordion section
                AccordionSection(expanded: $expanded)

                // 2. Show/hide a detail panel
                Button("Toggle details") {
                    withAnimation(.spring(response: 0.45, dampingFraction: 0.85)) {
                        showDetails.toggle()
                    }
                }
                .buttonStyle(.borderedProminent)

                if showDetails {
                    VStack(alignment: .leading) {
                        Text("Details").font(.headline)
                        Text("More info shown when toggled. Slides in/out with the parent transition.")
                    }
                    .padding()
                    .frame(maxWidth: .infinity, alignment: .leading)
                    .background(.background.secondary, in: .rect(cornerRadius: 14))
                    .transition(.asymmetric(
                        insertion: .move(edge: .top).combined(with: .opacity),
                        removal: .opacity
                    ))
                }

                // 3. Like button — multi-property change with one spring
                LikeButton(liked: $liked)
            }
            .padding()
            .animation(.spring(response: 0.45, dampingFraction: 0.85), value: showDetails)
        }
    }
}

// MARK: - Accordion that expands its height

private struct AccordionSection: View {
    @Binding var expanded: Bool

    var body: some View {
        VStack(alignment: .leading, spacing: 0) {
            Button {
                expanded.toggle()
            } label: {
                HStack {
                    Text("FAQ Item").font(.headline)
                    Spacer()
                    Image(systemName: "chevron.down")
                        .rotationEffect(.degrees(expanded ? 180 : 0))
                }
                .foregroundStyle(.primary)
                .padding()
            }

            if expanded {
                Text("This is the answer that's revealed when expanded. The container animates its height smoothly.")
                    .padding(.horizontal)
                    .padding(.bottom)
                    .frame(maxWidth: .infinity, alignment: .leading)
                    .transition(.opacity.combined(with: .scale(scale: 0.95, anchor: .top)))
            }
        }
        .background(.background.secondary, in: .rect(cornerRadius: 16))
        .animation(.spring(response: 0.4, dampingFraction: 0.8), value: expanded)
    }
}

// MARK: - Like button with multi-property spring

private struct LikeButton: View {
    @Binding var liked: Bool

    var body: some View {
        Button {
            liked.toggle()
        } label: {
            HStack(spacing: 8) {
                Image(systemName: liked ? "heart.fill" : "heart")
                    .symbolEffect(.bounce, value: liked)
                Text(liked ? "Liked" : "Like")
            }
            .padding(.horizontal, 16)
            .padding(.vertical, 10)
            .background(liked ? Color.red.opacity(0.15) : Color.clear, in: .capsule)
            .overlay(.capsule.opacity(liked ? 0 : 1).strokeBorder(.secondary, lineWidth: 1))
            .foregroundStyle(liked ? .red : .primary)
            .scaleEffect(liked ? 1.05 : 1.0)
        }
        .animation(.spring(response: 0.4, dampingFraction: 0.6), value: liked)
        .sensoryFeedback(.impact(weight: .light), trigger: liked)
    }
}
```

## How it works

Three patterns in one example:

**1. Accordion (`AccordionSection`):**
- `.animation(.spring, value: expanded)` on the container — the Bool change drives ALL animatable properties inside (chevron rotation, height change from `if expanded { ... }`).
- The inner `if` block uses `.transition()` to control how the answer text enters/leaves — `.opacity.combined(with: .scale)` so it both fades and scales from a small starting point.

**2. Show/hide panel:**
- `withAnimation(.spring) { showDetails.toggle() }` — the imperative form. Best for state changes triggered by button actions.
- `.transition(.asymmetric(insertion:removal:))` — different animations for entering vs leaving. Insertion slides down from the top; removal just fades. Asymmetric transitions feel more polished for show/hide because removal can be quicker.
- `.animation(.spring, value: showDetails)` on the parent VStack ensures the layout reflows smoothly as the panel appears/disappears.

**3. Like button:**
- Five properties change at once when `liked` flips: icon name, text, background color, border, scale.
- A single `.animation(.spring, value: liked)` animates all of them with one coherent spring. This is what makes the toggle feel cohesive rather than piecemeal.
- `.symbolEffect(.bounce, value: liked)` adds a system-provided bounce on top of the icon.

## Common variations

- **Slide instead of scale on accordion** — change `.scale(scale: 0.95, anchor: .top)` to `.move(edge: .top)`. The text slides down from the header.
- **Snappier toggle** — replace `.spring(response: 0.45, ...)` with `.snappy`. Good for quick UI elements.
- **Bouncier emphasis** — `.spring(response: 0.5, dampingFraction: 0.6)`. Use sparingly — for "yes, you did the thing" moments.
- **Cross-fade only (no scale or movement)** — use `.transition(.opacity)` and `.animation(.easeInOut(duration: 0.2), value: ...)`. Most reserved option.
- **Animation on multiple values** — for state with two related Booleans, use `.animation(.spring, value: state)` where `state` is a struct: `struct Visibility: Equatable { var expanded, highlighted: Bool }`. The single `value:` covers both flips.
- **Keep the children in the hierarchy but hide them** — instead of `if expanded { content }`, use `content.opacity(expanded ? 1 : 0).frame(height: expanded ? nil : 0).clipped()`. Avoids the insertion/removal transition; just animates frame and opacity. Useful when you want simpler, more controlled animations.

## Pitfalls

- **`withAnimation { }` vs `.animation(_:value:)` is not interchangeable.** Use `withAnimation` inside button actions; use `.animation(_:value:)` when the state is set elsewhere (e.g., from a model). Both work; pick the one that puts the animation declaration closest to the relevant code.
- **Don't put `.animation()` without `value:` on a parent.** It animates every change of every descendant — including data updates, image loads, layout shifts. Always pass `value:`.
- **Don't combine `.transition()` and `.animation()` on the same view at the same time.** They can fight. `.transition()` is for insertion/removal; `.animation()` is for value changes.
- **Don't forget the chevron rotation.** A common detail miss in expand/collapse — the chevron should flip 180° to indicate state. Add `.rotationEffect(.degrees(expanded ? 180 : 0))`.
- **Don't animate `frame(height:)` between an explicit value and `nil`.** That's not animatable. Either both are explicit values, or use the if/`.transition()` pattern.
- **Don't use `.spring` with very high response (> 0.7) for UI toggles.** It feels sluggish. Stay in 0.3–0.5 for most cases.
- **Reduce Motion**: gate scale and movement, keep opacity. For the accordion, `\.accessibilityReduceMotion` should make the answer text just fade in instead of scaling-and-fading.
