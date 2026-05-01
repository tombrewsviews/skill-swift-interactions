# Ripple + Haptic on Tap

**Trigger:** "ripple effect on tap", "tap produces a ring at touch point", "tap with strong feedback"

**Use when:** A tap should produce a visible ripple emanating from the touch point combined with a haptic. Use sparingly — for emphasis on important actions (like, send, confirm).

**Don't use when:** Every button needs press feedback (use `press-down-spring.md`). Ripples are emphatic; overusing them makes the app feel cheap.

## APIs used

- `DragGesture(minimumDistance: 0, coordinateSpace: .local)` — captures tap location
- `.sensoryFeedback(_:trigger:)` (iOS 17+)
- Manual ripple animation with `@State` and an expanding circle

## Complete code

```swift
import SwiftUI

struct RippleTap: View {
    @State private var ripples: [Ripple] = []
    @State private var tapTrigger = 0

    var body: some View {
        ZStack {
            // The tappable surface
            RoundedRectangle(cornerRadius: 24)
                .fill(.tint.gradient)
                .overlay(
                    Text("Tap to like")
                        .font(.title2.bold())
                        .foregroundStyle(.white)
                )
                .frame(height: 200)
                .padding()

            // Ripple layer
            ForEach(ripples) { ripple in
                Circle()
                    .stroke(Color.white.opacity(ripple.opacity), lineWidth: 2)
                    .frame(width: ripple.diameter, height: ripple.diameter)
                    .position(ripple.position)
                    .allowsHitTesting(false)
            }
        }
        .contentShape(.rect)
        .gesture(
            DragGesture(minimumDistance: 0, coordinateSpace: .local)
                .onEnded { value in
                    addRipple(at: value.location)
                    tapTrigger += 1
                }
        )
        .sensoryFeedback(.impact(weight: .medium), trigger: tapTrigger)
    }

    private func addRipple(at point: CGPoint) {
        let ripple = Ripple(position: point)
        ripples.append(ripple)

        // Animate the ripple growing and fading
        withAnimation(.easeOut(duration: 0.6)) {
            if let idx = ripples.firstIndex(where: { $0.id == ripple.id }) {
                ripples[idx].diameter = 400
                ripples[idx].opacity = 0
            }
        }

        // Clean up after the animation completes
        Task {
            try? await Task.sleep(for: .milliseconds(700))
            ripples.removeAll { $0.id == ripple.id }
        }
    }
}

private struct Ripple: Identifiable, Equatable {
    let id = UUID()
    var position: CGPoint
    var diameter: CGFloat = 0
    var opacity: Double = 0.6
}
```

## How it works

- `DragGesture(minimumDistance: 0, coordinateSpace: .local)` is the trick: it fires on tap (because `minimumDistance: 0`) and gives you the local coordinate of the touch point in `value.location`.
- We append a `Ripple` to a state array, then in the same call, animate its `diameter` from 0 → 400 and `opacity` from 0.6 → 0 over 0.6 seconds.
- `.allowsHitTesting(false)` on the ripple circle ensures it doesn't intercept further taps while expanding.
- The cleanup `Task` removes finished ripples to prevent memory growth on repeated tapping.
- `.sensoryFeedback(.impact(weight: .medium), trigger: tapTrigger)` fires a medium haptic synchronously with the tap. `.medium` matches the visual weight of the ripple; pair `.light` haptic with subtle ripples and `.heavy` with strong ones.
- Multiple rapid taps produce overlapping ripples — that's intentional and feels right. Each one fades independently.

## Common variations

- **Filled ripple instead of stroke** — change `.stroke(Color.white.opacity(...))` to `.fill(Color.white.opacity(ripple.opacity * 0.3))`. More dramatic.
- **Tinted to match action** — replace `Color.white` with `Color.red` for a "like" action, `Color.green` for "confirm".
- **Slower, more luxurious ripple** — change `0.6` duration to `1.0` and target diameter from 400 to 600. Use for hero confirmations.
- **Larger initial ripple (no expansion, just fade)** — start `diameter` at 200 and animate only the opacity. Reads as a "halo" rather than a ripple.
- **Sound effect alongside haptic** — add a `.task { AudioServicesPlaySystemSound(1104) }` (system tap sound). Use very sparingly — sound on every tap is annoying.
- **No haptic** (visual only) — drop the `.sensoryFeedback` line.

## Pitfalls

- **Don't use this for every tappable.** Ripples are emphatic; overusing them is the iOS equivalent of a website with sparkle cursors. Use only for actions that deserve emphasis.
- **Don't forget `.contentShape(.rect)`.** Without it, taps in transparent regions (e.g., the corners of a rounded shape) may not register.
- **Don't track ripples in a class with `@Published`.** The diff frequency makes a struct + `@State` better — fewer indirections.
- **Don't omit the cleanup `Task`.** Rapid tapping over time accumulates `Ripple` instances; clean them up after their animation ends.
- **Don't animate `position` on existing ripples.** It must be set once at creation and stay put — animating position breaks the "emanating from touch point" illusion.
- **Reduce Motion**: gate the ripple expansion on `\.accessibilityReduceMotion` — replace the expanding circle with a brief flash:
  ```swift
  if reduceMotion {
      // Just flash a static highlight at the position briefly
      ripples[idx].diameter = 80; ripples[idx].opacity = 0
  } else {
      ripples[idx].diameter = 400; ripples[idx].opacity = 0
  }
  ```
