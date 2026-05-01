# Animatable Shape (Custom Drawing)

**Trigger:** "animate a custom shape", "animate a wave shape", "shape with animatable parameters", "custom drawing animation"

**Use when:** A custom `Shape` has multiple animatable parameters (e.g., a wave with frequency *and* amplitude, a progress arc with start *and* end). Uses the iOS 26 `@Animatable` macro to auto-generate the `Animatable` conformance.

**Don't use when:** A single-parameter shape (`@Animatable` is overkill — just conform to `Animatable` with `var animatableData: CGFloat`). Or when system shapes (`Circle`, `RoundedRectangle`) suffice — don't write a custom shape unless you need to.

## APIs used

- `Shape` protocol
- `@Animatable` macro (iOS 26+, Swift 6.2+) — auto-synthesizes the Animatable conformance
- `Animation.spring`, `Animation.linear` — driving the property changes

## Complete code

```swift
import SwiftUI

struct AnimatableShapeExample: View {
    @State private var amplitude: CGFloat = 30
    @State private var frequency: CGFloat = 1.5
    @State private var phase: CGFloat = 0

    var body: some View {
        VStack(spacing: 24) {
            WaveShape(amplitude: amplitude, frequency: frequency, phase: phase)
                .stroke(.tint.gradient, style: .init(lineWidth: 4, lineCap: .round))
                .frame(height: 160)
                .padding()
                .background(.background.secondary, in: .rect(cornerRadius: 20))
                .animation(.spring(response: 0.6, dampingFraction: 0.8), value: amplitude)
                .animation(.spring(response: 0.6, dampingFraction: 0.8), value: frequency)
                .animation(.linear(duration: 2.0).repeatForever(autoreverses: false), value: phase)
                .padding()

            VStack(alignment: .leading) {
                Text("Amplitude: \(Int(amplitude))")
                Slider(value: $amplitude, in: 5...60)
            }
            VStack(alignment: .leading) {
                Text("Frequency: \(frequency, specifier: "%.1f")")
                Slider(value: $frequency, in: 0.5...4)
            }

            HStack {
                Button("Animate phase") {
                    phase = (phase == 0) ? .pi * 4 : 0
                }
                .buttonStyle(.borderedProminent)
            }
        }
        .padding()
    }
}

// MARK: - The shape

@Animatable
struct WaveShape: Shape {
    var amplitude: CGFloat
    var frequency: CGFloat
    var phase: CGFloat

    func path(in rect: CGRect) -> Path {
        var path = Path()
        let midY = rect.midY
        let width = rect.width
        let stepCount = max(60, Int(width))

        path.move(to: CGPoint(x: 0, y: midY))
        for i in 1...stepCount {
            let x = CGFloat(i) / CGFloat(stepCount) * width
            let normalizedX = x / width
            let y = midY + sin(normalizedX * .pi * 2 * frequency + phase) * amplitude
            path.addLine(to: CGPoint(x: x, y: y))
        }
        return path
    }
}
```

## How it works

- The `@Animatable` macro is the key iOS 26 addition. It auto-generates the `Animatable` conformance for any `Shape` (or `ViewModifier`) with multiple `CGFloat`/`Double` properties.
- Without `@Animatable`, you'd have to manually write:
  ```swift
  var animatableData: AnimatablePair<CGFloat, AnimatablePair<CGFloat, CGFloat>> {
      get { .init(amplitude, .init(frequency, phase)) }
      set { amplitude = newValue.first; frequency = newValue.second.first; phase = newValue.second.second }
  }
  ```
  Nested `AnimatablePair`s are gross; the macro replaces all of that.
- The shape's `path(in:)` is called once per animation frame with interpolated values of `amplitude`, `frequency`, `phase`. This is what produces the smooth animation.
- `.animation(.linear(duration: 2.0).repeatForever(autoreverses: false), value: phase)` is the trick for a continuously-animating wave: when `phase` changes, animate it linearly from current to target over 2s, repeating forever. Toggling `phase` between `0` and `4π` produces continuous motion.

## Common variations

- **Animate stroke trim instead of shape parameters** — for a "drawing" animation, use the existing `.trim(from:to:)` modifier on `Shape`. Animate the `to:` from 0 to 1.
- **Animated progress arc with start and end angles** — apply `@Animatable` to a custom arc shape with `var startAngle: Double; var endAngle: Double`.
- **Morphing rectangle to circle** — make a custom shape with `var cornerRadius: CGFloat; var aspectScale: CGFloat`. Animate cornerRadius from `0` to `width/2` and you get a rounded-rect-to-pill morph.
- **Heartbeat / pulse path** — define an `@Animatable` shape with `var t: Double` from 0 to 1. Compute path differently based on `t` (e.g., compress vertical at certain ranges).
- **Bezier handle drag (control point animation)** — `var controlPoint1: CGPoint; var controlPoint2: CGPoint`. The macro handles `CGPoint` properties (which are pairs of CGFloat).

## Pitfalls

- **Don't conform manually if `@Animatable` works.** The macro is precisely for this and produces cleaner code.
- **`@Animatable` requires Swift 6.2+ / Xcode 26+.** This skill targets iOS 26 only, so that's fine, but be aware if you ever paste this into an older project.
- **`@Animatable` only synthesizes for `CGFloat`, `Double`, `Float`, `CGPoint`, `CGSize`, and `AnimatableData`-conforming types.** A `Color` or `Bool` won't work — the macro will error.
- **Don't put expensive computations in `path(in:)`.** It's called per frame; if you allocate, hash, or do trig in a loop with hundreds of iterations, you'll skip frames. Pre-compute as much as possible outside.
- **Don't use `.repeatForever` carelessly.** It runs in perpetuity. If the view disappears, the animation may still be active in memory. Tie it to the view's `.task { }` or use `PhaseAnimator` instead for ambient loops.
- **Don't animate `phase` and `amplitude` with the same animation modifier.** Use separate `.animation(_, value: phase)` and `.animation(_, value: amplitude)` so each can have its own curve.
- **Reduce Motion**: ambient shape animations (waves, pulses) are exactly the kind of thing Reduce Motion users want disabled. Gate the continuous `phase` animation:
  ```swift
  @Environment(\.accessibilityReduceMotion) private var reduceMotion
  // Don't trigger the phase animation if reduceMotion is true; or animate it once-only.
  ```
