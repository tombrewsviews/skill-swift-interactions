# Card Flip (3D Rotation)

**Trigger:** "card flips on tap to reveal back", "3D card flip", "flashcard"

**Use when:** A card-shaped view should rotate around its vertical (or horizontal) axis to reveal a different content face.

**Don't use when:** You just want a content swap without 3D motion (use `.contentTransition(.opacity)` or `.symbolEffect(.replace)`). 3D flips are expressive — use deliberately.

## APIs used

- `.rotation3DEffect(_:axis:anchor:)` — the 3D rotation primitive
- `Animation.spring` — for the flip motion
- `.opacity` gating — to hide the back-facing side when you'd see it mirrored

## Complete code

```swift
import SwiftUI

struct CardFlipExample: View {
    @State private var flipped = false

    var body: some View {
        VStack(spacing: 24) {
            Text(flipped ? "Tap to see front" : "Tap to see back")
                .font(.subheadline)
                .foregroundStyle(.secondary)

            ZStack {
                FrontFace()
                    .opacity(flipped ? 0 : 1)
                BackFace()
                    .opacity(flipped ? 1 : 0)
                    .rotation3DEffect(.degrees(180), axis: (x: 0, y: 1, z: 0))
            }
            .rotation3DEffect(
                .degrees(flipped ? 180 : 0),
                axis: (x: 0, y: 1, z: 0),
                perspective: 0.5
            )
            .animation(.spring(response: 0.55, dampingFraction: 0.78), value: flipped)
            .onTapGesture {
                flipped.toggle()
            }
        }
        .padding()
    }
}

private struct FrontFace: View {
    var body: some View {
        RoundedRectangle(cornerRadius: 24)
            .fill(.tint.gradient)
            .frame(width: 280, height: 380)
            .overlay {
                VStack {
                    Spacer()
                    Text("Front").font(.system(size: 56, weight: .bold))
                        .foregroundStyle(.white)
                    Spacer()
                }
            }
    }
}

private struct BackFace: View {
    var body: some View {
        RoundedRectangle(cornerRadius: 24)
            .fill(LinearGradient(colors: [.purple, .pink], startPoint: .top, endPoint: .bottom))
            .frame(width: 280, height: 380)
            .overlay {
                VStack {
                    Spacer()
                    Text("Back").font(.system(size: 56, weight: .bold))
                        .foregroundStyle(.white)
                    Text("With more details here.")
                        .foregroundStyle(.white.opacity(0.9))
                    Spacer()
                }
            }
    }
}
```

## How it works

- We stack the front and back faces in a `ZStack`. The back face is *pre-rotated* 180° so its content reads correctly when the parent rotates.
- The parent `ZStack` rotates around the Y-axis from 0° (front visible) to 180° (back visible).
- `perspective: 0.5` adds the visual depth — without it, the rotation looks flat and unconvincing. Higher perspective = more dramatic 3D; `0.5` is a good middle ground.
- We toggle `opacity` at the midpoint in a clever way: each face is opaque only when its respective side is facing forward. This prevents the back face from showing its mirror image at 90° rotation (which would otherwise look like a thin line of glitchy content).
- The `.spring(response: 0.55, dampingFraction: 0.78)` is what makes the flip feel like a real card flip — slightly slow, subtle settle.

## Common variations

- **Horizontal flip (around X axis)** — change all `axis: (x: 0, y: 1, z: 0)` to `axis: (x: 1, y: 0, z: 0)`. The card flips like a piece of paper being lifted.
- **Faster/snappier flip** — change spring to `.spring(response: 0.4, dampingFraction: 0.85)`. Use for game-like interactions.
- **Stronger 3D effect** — change `perspective: 0.5` to `0.8`. The card looks more pronounced in depth.
- **Add shadow that flattens at 90°** — wrap the `ZStack` in a `.shadow(radius: 20 - abs(flipAngle - 90) * 0.2)` where `flipAngle` is computed from `flipped`. Note: requires animating a continuous variable, not a bool. Best done with a `@State var flipAngle: Double = 0` and animating that instead.
- **Flip on long press instead of tap** — replace `.onTapGesture` with `.onLongPressGesture(minimumDuration: 0.3) { flipped.toggle() }`.
- **Reverse direction** — change `flipped ? 180 : 0` to `flipped ? -180 : 0`. The card flips the other way (left-handed instead of right-handed).
- **Continuous spin (no settle)** — instead of toggling between 0 and 180, increment by 180 each tap, so subsequent flips continue spinning rather than reversing.

## Pitfalls

- **Don't forget to pre-rotate the back face by 180°.** Without it, the back text appears mirrored when visible.
- **Don't set the back face's `axis` differently from the parent's.** Both rotations must be on the same axis for the math to work out.
- **Don't omit `perspective:`.** Without it, the rotation looks like a 2D scale-X rather than a real flip.
- **Don't toggle `opacity` linearly.** The `flipped ? 0 : 1` discrete toggle inside `withAnimation` is correct because the system cross-fades it during the parent rotation. Trying to drive opacity by the rotation angle (e.g., `opacity: cos(angle)`) requires animating a continuous angle variable, which is more work and not noticeably better.
- **Don't put a tappable element inside the back face that triggers another animation.** During the flip transition, taps may go to the wrong face. Wait for `flipped` state to settle before allowing nested taps.
- **Don't flip very small cards (< 100pt wide).** The 3D effect needs surface area to read; small cards just look glitchy.
- **Reduce Motion**: `\.accessibilityReduceMotion` should swap the 3D flip for a cross-fade:
  ```swift
  if reduceMotion {
      // Use a content transition instead
      Group { flipped ? AnyView(BackFace()) : AnyView(FrontFace()) }
          .transition(.opacity)
  }
  ```
