# Morph Glass Container

**Trigger:** "liquid glass element morphs into another shape", "button expands into a glass card", "morph two glass shapes together"

**Use when:** A `glassEffect()` element should morph fluidly into a different shape or merge with another glass element. This is the iOS 26 signature interaction — getting it right is what makes an app feel new.

**Don't use when:** The shape change involves non-glass views (just animate the frame normally) or you only need to swap content inside a static glass shape (use `.contentTransition`).

## APIs used

- `.glassEffect()` (iOS 26+)
- `GlassEffectContainer` (iOS 26+) — required for any morph
- `.glassEffectID(_:in:)` (iOS 26+) — pairs the morph source and target
- `@Namespace` — the matching scope

## Complete code

```swift
import SwiftUI

struct MorphGlassContainer: View {
    @Namespace private var glassNS
    @State private var expanded = false

    var body: some View {
        ZStack {
            // Background to make glass visible
            LinearGradient(
                colors: [.indigo, .purple, .pink],
                startPoint: .topLeading,
                endPoint: .bottomTrailing
            )
            .ignoresSafeArea()

            GlassEffectContainer(spacing: 16) {
                if expanded {
                    // Expanded glass card
                    VStack(alignment: .leading, spacing: 12) {
                        HStack {
                            Image(systemName: "sparkles")
                                .font(.title2)
                            Text("Settings")
                                .font(.title2.bold())
                            Spacer()
                            Button {
                                withAnimation(.spring(response: 0.5, dampingFraction: 0.85)) {
                                    expanded = false
                                }
                            } label: {
                                Image(systemName: "xmark")
                            }
                        }
                        Text("Expanded glass content. Tap × to collapse.")
                            .font(.subheadline)
                        ForEach(["Notifications", "Privacy", "Account"], id: \.self) { row in
                            HStack {
                                Text(row)
                                Spacer()
                                Image(systemName: "chevron.right").font(.caption.bold())
                            }
                            .foregroundStyle(.primary)
                            .padding(.vertical, 6)
                        }
                    }
                    .padding(20)
                    .frame(maxWidth: 320)
                    .glassEffect(in: .rect(cornerRadius: 28))
                    .glassEffectID("morph", in: glassNS)
                } else {
                    // Compact button
                    Button {
                        withAnimation(.spring(response: 0.5, dampingFraction: 0.85)) {
                            expanded = true
                        }
                    } label: {
                        Image(systemName: "sparkles")
                            .font(.title2)
                            .padding(20)
                    }
                    .buttonStyle(.plain)
                    .glassEffect(in: .circle)
                    .glassEffectID("morph", in: glassNS)
                }
            }
            .foregroundStyle(.white)
        }
    }
}
```

## How it works

- `GlassEffectContainer` is **mandatory** for morphing glass elements. Without it, the change is just a cross-fade — no fluid morph.
- `.glassEffectID("morph", in: glassNS)` is the same matching pattern as `.matchedGeometryEffect`, but specifically for glass: tells the system "these two glass elements at different states are the same element, morph between them."
- The shapes (`.circle` for the compact, `.rect(cornerRadius: 28)` for expanded) interpolate fluidly because the glass layer interpolates the shape parameters under the hood.
- `withAnimation(.spring(response: 0.5, dampingFraction: 0.85))` drives the state change. `0.5` response is the right pace — fast enough to feel direct, slow enough to enjoy.
- The `if/else` pattern is correct here: SwiftUI sees one of the two branches at a time, and the glass system uses the IDs to morph between them.

## Common variations

- **Multiple glass elements merging** — give two adjacent glass views the same `.glassEffectUnion(id:namespace:)`. They fuse into one shape during the morph.
  ```swift
  HStack {
      Image(systemName: "heart").padding().glassEffect().glassEffectUnion(id: "actions", namespace: ns)
      Image(systemName: "bookmark").padding().glassEffect().glassEffectUnion(id: "actions", namespace: ns)
  }
  ```
- **Tinted glass that changes color during morph** — apply different `.tint` per state:
  ```swift
  .glassEffect(.regular.tint(expanded ? .blue.opacity(0.3) : .clear), in: shape)
  ```
  The tint interpolates.
- **Faster morph** (use for chip toggles) — `.spring(response: 0.35, dampingFraction: 0.85)`.
- **More dramatic morph (with overshoot)** — `.spring(response: 0.55, dampingFraction: 0.65)`. Bouncier; reserve for hero moments.
- **Morph triggered by data change, not Bool** — give different IDs per data state and let the system match by ID. E.g., when switching between three glass-encased preview cards: `id: "card-\(currentID)"`.

## Pitfalls

- **`GlassEffectContainer` is required.** If you skip it, the morph degrades to a cross-fade. This is the #1 mistake.
- **Don't put non-glass views inside a `GlassEffectContainer`.** It's specifically for organizing glass elements. Put non-glass siblings *outside* the container.
- **`.glassEffectID` only works inside a `GlassEffectContainer`.** Outside it, the modifier is a no-op.
- **Don't animate the glass shape directly with `.frame(width:height:)`** — let the morph come from `.glassEffect(in:)` swapping shapes (`.circle` → `.rect`). Manual frame animation fights the morph system.
- **Don't morph glass over rapidly-changing content** — the glass blur has to recompute every frame, and morphing on top is expensive. If your glass background is over an animating chart, the morph will hitch.
- **Don't morph with `\.accessibilityReduceTransparency` enabled and `.accessibilityReduceMotion` enabled.** Both should be respected — fall back to a non-glass solid material with a cross-fade.
- **Test on a real device.** Glass morphs on simulator are visually approximate; the GPU-accelerated blur looks subtly different on hardware.
