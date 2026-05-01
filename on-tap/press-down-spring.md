# Press-Down Spring

**Trigger:** "button presses down on tap", "card scales down when pressed", "press feedback animation", "make tappable feel responsive"

**Use when:** Any tappable view should scale down slightly on press and spring back on release. This is the default polish for almost any custom button or tappable card.

**Don't use when:** You're using a stock `Button` with a built-in style — it already has press feedback. Use this recipe for custom tappable views or when you want a more dramatic press effect than the default.

## APIs used

- `ButtonStyle` — the right place to customize button press behavior
- `Animation.spring` — physical bounce on release
- `.sensoryFeedback(_:trigger:)` (iOS 17+) — haptic on tap

## Complete code

```swift
import SwiftUI

struct PressDownSpringExample: View {
    @State private var tapCount = 0

    var body: some View {
        VStack(spacing: 24) {
            // 1. Button using a custom press style
            Button {
                tapCount += 1
            } label: {
                Label("Save", systemImage: "checkmark")
                    .font(.headline)
                    .frame(maxWidth: .infinity)
                    .padding(.vertical, 14)
                    .padding(.horizontal, 20)
                    .foregroundStyle(.white)
                    .background(.tint, in: .capsule)
            }
            .buttonStyle(PressDownStyle())
            .sensoryFeedback(.impact(weight: .light), trigger: tapCount)

            // 2. Custom tappable card (not a Button) — uses the modifier form
            CardView(title: "Tap me")
                .pressDownEffect()
        }
        .padding()
    }
}

// MARK: - The reusable button style

struct PressDownStyle: ButtonStyle {
    var scale: CGFloat = 0.96

    func makeBody(configuration: Configuration) -> some View {
        configuration.label
            .scaleEffect(configuration.isPressed ? scale : 1.0)
            .animation(
                configuration.isPressed
                    ? .easeOut(duration: 0.1)                                  // press goes down quickly
                    : .spring(response: 0.35, dampingFraction: 0.55),          // release bounces back (slightly bouncy)
                value: configuration.isPressed
            )
            .brightness(configuration.isPressed ? -0.05 : 0)                   // subtle darken
    }
}

// MARK: - Modifier for non-Button tappable views

extension View {
    func pressDownEffect(scale: CGFloat = 0.96) -> some View {
        modifier(PressDownModifier(scale: scale))
    }
}

private struct PressDownModifier: ViewModifier {
    let scale: CGFloat
    @State private var isPressed = false

    func body(content: Content) -> some View {
        content
            .scaleEffect(isPressed ? scale : 1.0)
            .animation(
                isPressed
                    ? .easeOut(duration: 0.1)
                    : .spring(response: 0.35, dampingFraction: 0.55),
                value: isPressed
            )
            .gesture(
                DragGesture(minimumDistance: 0)
                    .onChanged { _ in isPressed = true }
                    .onEnded { _ in isPressed = false }
            )
    }
}

private struct CardView: View {
    let title: String
    var body: some View {
        VStack(alignment: .leading) {
            Text(title).font(.title2.bold())
            Text("Some details").foregroundStyle(.secondary)
        }
        .padding()
        .frame(maxWidth: .infinity, alignment: .leading)
        .background(.background.secondary, in: .rect(cornerRadius: 16))
    }
}
```

## How it works

- **Asymmetric timing is the secret.** The press *down* uses a fast `.easeOut(duration: 0.1)` — instant, no bounce — because users expect immediate feedback. The release *up* uses a slightly under-damped spring (`dampingFraction: 0.55`) so it overshoots ever-so-slightly and settles. This is what makes the effect feel "alive" rather than mechanical.
- **`ButtonStyle` is the right primitive for buttons** — `configuration.isPressed` is the canonical press state. Gesture-based approaches on `Button` will break accessibility (VoiceOver triple-taps).
- **For non-Button views**, use the `DragGesture(minimumDistance: 0)` pattern — it tracks press down/up without consuming the tap. Note that this disables accessibility's ability to trigger the press; if accessibility matters, wrap the tappable view in a `Button` and apply `PressDownStyle` instead.
- `scale: 0.96` is the sweet spot. `0.95` is almost imperceptible; `0.92` and below feel like the button is malfunctioning.
- `.sensoryFeedback(.impact(weight: .light))` triggered on tap count — match haptic weight to action importance: `.light` for cards, `.medium` for primary buttons, `.heavy` only for destructive or major confirmations.

## Common variations

- **Stronger press** — change `scale: 0.96` to `0.92`. Use for emphasis on hero CTAs.
- **No bounce on release** (more reserved feel) — change release animation to `.spring(response: 0.3, dampingFraction: 0.85)`. Settles without overshoot.
- **Add a glow on press** — add `.shadow(color: .tint.opacity(configuration.isPressed ? 0.5 : 0), radius: 12)` after `scaleEffect`.
- **Press also offsets down** — add `.offset(y: configuration.isPressed ? 1 : 0)` for a "physical button" feel.
- **Different haptic on long press vs tap** — combine with `.onLongPressGesture { ... }` and trigger `.sensoryFeedback(.impact(weight: .medium), trigger: longPressCount)`.
- **Disabled state** — `PressDownStyle()` plus `.disabled(...)` works automatically — disabled buttons skip the press animation.

## Pitfalls

- **Don't put `.scaleEffect` on a view inside a `Button` and read `isPressed` via `@State`** — you'll fight the system's own press handling. Use `ButtonStyle` and the `configuration` parameter.
- **Don't animate scale with `.linear`** — it feels mechanical. Always use spring or ease.
- **Don't make the press scale too dramatic.** Below 0.9 reads as a glitch, not a press.
- **Don't trigger heavy haptics on small chip taps.** It feels overbearing. Light or selection-only.
- **Don't combine this with `.contentShape(.rect)` set on the wrong view** — make sure the tap target matches the visual bounds, otherwise corners of cards won't register taps.
- **Reduce Motion**: scale changes of <5% are generally fine even with Reduce Motion. If you go larger (`0.92` and below), gate on `\.accessibilityReduceMotion` and skip the scale, keeping only the brightness change.
