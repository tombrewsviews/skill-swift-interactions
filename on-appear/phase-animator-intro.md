# Phase Animator Intro

**Trigger:** "multi-step entrance animation", "scale in then settle then highlight", "scripted intro animation"

**Use when:** A view needs a multi-step entrance: e.g., scale in → bounce → settle, or fade in → highlight → return to normal. Each phase has different timing and curve.

**Don't use when:** A single transition is enough (use `.transition()` or `.task { withAnimation { } }`). Phase animator is for choreographed sequences.

## APIs used

- `.phaseAnimator(_:trigger:content:)` (iOS 17+) — one-shot phase animation triggered by a value change
- `PhaseAnimator(_:content:)` (iOS 17+) — looping phase animation
- Custom enum to enumerate phases

## Complete code — one-shot intro on appear

```swift
import SwiftUI

struct PhaseAnimatorIntro: View {
    @State private var hasAppeared = false

    var body: some View {
        VStack(spacing: 24) {
            BadgeView()
                .phaseAnimator(IntroPhase.allCases, trigger: hasAppeared) { content, phase in
                    content
                        .scaleEffect(phase.scale)
                        .opacity(phase.opacity)
                        .rotationEffect(.degrees(phase.rotation))
                } animation: { phase in
                    phase.animation
                }

            Text("Welcome").font(.largeTitle.bold())
        }
        .task {
            // Trigger the phase sequence once on appear
            hasAppeared = true
        }
    }
}

private enum IntroPhase: CaseIterable {
    case initial    // before appear: invisible, small, slightly rotated
    case overshoot  // bounce in past final size
    case settled    // settle to natural state
    case emphasis   // brief subtle pulse
    case final      // final resting state

    var scale: CGFloat {
        switch self {
        case .initial: return 0.3
        case .overshoot: return 1.15
        case .settled: return 1.0
        case .emphasis: return 1.05
        case .final: return 1.0
        }
    }

    var opacity: Double {
        switch self {
        case .initial: return 0
        default: return 1
        }
    }

    var rotation: Double {
        switch self {
        case .initial: return -15
        default: return 0
        }
    }

    var animation: Animation {
        switch self {
        case .initial: return .linear(duration: 0)                    // jumps to initial, no visible animation
        case .overshoot: return .spring(response: 0.4, dampingFraction: 0.55)
        case .settled: return .spring(response: 0.3, dampingFraction: 0.9)
        case .emphasis: return .easeInOut(duration: 0.2).delay(0.1)
        case .final: return .easeInOut(duration: 0.2)
        }
    }
}

private struct BadgeView: View {
    var body: some View {
        ZStack {
            Circle()
                .fill(.tint.gradient)
                .frame(width: 120, height: 120)
            Image(systemName: "checkmark")
                .font(.system(size: 60, weight: .bold))
                .foregroundStyle(.white)
        }
        .shadow(color: .tint.opacity(0.3), radius: 20, y: 8)
    }
}
```

## Complete code — looping breathing animation

For an ongoing pulse/breathe (e.g., a recording indicator):

```swift
import SwiftUI

struct BreathingDot: View {
    var body: some View {
        Circle()
            .fill(.red)
            .frame(width: 16, height: 16)
            .phaseAnimator([1.0, 1.4]) { content, scale in
                content.scaleEffect(scale).opacity(scale == 1.0 ? 1.0 : 0.6)
            } animation: { _ in
                .easeInOut(duration: 0.8)
            }
    }
}
```

## How it works

- `.phaseAnimator(IntroPhase.allCases, trigger: hasAppeared)` runs through the cases in order, triggered once when `hasAppeared` flips. Each phase applies its modifiers (scale, opacity, rotation) for the duration specified by `animation:`.
- Each phase's `animation` block defines the curve and duration *between this phase and the next*. So `.initial` uses a 0-duration animation (instant snap to the start state), and `.overshoot` uses an under-damped spring (0.55 damping = bouncy) to scale up *past* 1.0 to 1.15.
- The intro sequence here: invisible/rotated → bounce up to 115% → settle to 100% (clean spring) → brief 105% pulse → back to 100%. About 1.2 seconds total.
- For looping (the breathing dot), use the `PhaseAnimator(_:)` shorthand without a `trigger:`. It cycles through forever.

## Common variations

- **Shorter intro** — keep only `.initial`, `.overshoot`, `.settled`. Cuts the emphasis pulse, ends after ~700ms.
- **No rotation** (more reserved) — set `rotation` to `0` for all phases.
- **Bigger overshoot** — change `.overshoot` scale to `1.25`. More dramatic. Good for confetti-style success states.
- **Add color shift** — give each phase a `tint` property and apply `.foregroundStyle(phase.tint)` in the closure.
- **Triggered by user action** — set `trigger:` to a value that changes on tap rather than on appear:
  ```swift
  .phaseAnimator(IntroPhase.allCases, trigger: tapCount) { content, phase in ... }
  ```
- **Number of phases mid-sequence** — `IntroPhase.allCases` gives all in declaration order. To re-run, change `trigger:`'s value.

## Pitfalls

- **Don't use `.phaseAnimator` for simple fade-in/scale-in.** A single `withAnimation { }` is simpler. Phase animator's value is in *sequencing multiple steps*.
- **Don't put expensive views inside the animator.** The closure runs at every frame of every phase; a heavy view body will hitch.
- **Don't change the case list dynamically.** `IntroPhase.allCases` should be stable. If you need conditional phases, return them from a computed property and re-trigger.
- **Don't forget the `animation:` parameter.** Without it, all phases use the default animation, which can feel monotone. Different curves per phase is what makes a sequence feel choreographed.
- **The `.initial` phase needs `linear(duration: 0)` if you want it to instantly snap to the start state.** Otherwise the system animates from the *last* phase to `.initial`, which on first appear means animating from "no state" to "initial" — visible glitch.
- **Looping animators don't respect `.task` cancellation.** Use them for ambient effects only — recording indicators, wait spinners, etc. — never for one-shot.
- **Reduce Motion**: gate the phase animator on `\.accessibilityReduceMotion`. For Reduce Motion, replace with a single fade-in:
  ```swift
  if reduceMotion {
      BadgeView().opacity(hasAppeared ? 1 : 0).animation(.easeIn(duration: 0.2), value: hasAppeared)
  } else {
      // phase animator version
  }
  ```
