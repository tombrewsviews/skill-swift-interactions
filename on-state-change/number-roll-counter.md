# Number Roll Counter

**Trigger:** "number ticks up smoothly", "rolling counter", "stat number animates on change", "number roll animation"

**Use when:** A numeric value should animate between values when it changes — counters, stats, scores, prices.

**Don't use when:** The number changes drastically (1 to 1,000,000) — the roll feels slow. For huge changes, prefer a quick fade. Use this recipe for incremental or near-incremental changes.

## APIs used

- `.contentTransition(.numericText(...))` (iOS 16+, refined in 17+) — the magic
- `Animation.spring` — drives the transition

## Complete code

```swift
import SwiftUI

struct NumberRollCounter: View {
    @State private var likes = 0
    @State private var balance = 1234.56
    @State private var score = 0

    var body: some View {
        VStack(spacing: 32) {
            // 1. Counting up — incremental
            VStack(spacing: 8) {
                Text("\(likes)")
                    .font(.system(size: 72, weight: .black))
                    .contentTransition(.numericText(value: Double(likes)))
                    .animation(.spring(response: 0.4, dampingFraction: 0.8), value: likes)
                Button("Like") {
                    likes += 1
                }
                .buttonStyle(.borderedProminent)
            }

            // 2. Balance — formatted currency, counts up/down
            VStack(spacing: 8) {
                Text(balance, format: .currency(code: "USD"))
                    .font(.system(size: 56, weight: .bold).monospacedDigit())
                    .contentTransition(.numericText(value: balance))
                    .animation(.spring(response: 0.5, dampingFraction: 0.9), value: balance)
                HStack {
                    Button("-100") { balance -= 100 }.buttonStyle(.bordered)
                    Button("+100") { balance += 100 }.buttonStyle(.bordered)
                }
            }

            // 3. Score — quick increments
            VStack(spacing: 8) {
                Text("\(score) pts")
                    .font(.system(size: 44, weight: .bold).monospacedDigit())
                    .contentTransition(.numericText(value: Double(score)))
                    .animation(.snappy, value: score)
                Button("Add 10") { score += 10 }.buttonStyle(.bordered)
            }
        }
        .padding()
    }
}
```

## How it works

- `.contentTransition(.numericText(value:))` is the API. It tells SwiftUI: "this Text contains a number; when it changes, animate digit-by-digit."
- The system handles the rolling internally — old digits slide out, new digits slide in. It also intelligently determines whether to roll up or down based on the value direction.
- `value:` parameter is essential. It tells the transition which numeric value to compare for direction. Without it, the transition still works but doesn't know up vs down.
- `.animation(.spring(...), value: someValue)` controls the *timing* of the roll. `.snappy` is good for quick increments (likes, scores); `.spring(response: 0.5, dampingFraction: 0.9)` is good for more substantial values (currency).
- `.monospacedDigit()` on the font is critical for currency or any number that updates frequently — without it, the layout shifts as digit widths change, which fights the roll animation.

## Common variations

- **Whole-number counter only (no decimal)** — pass an `Int` directly: `Text("\(intValue)")` and `.contentTransition(.numericText(value: Double(intValue)))`.
- **Percentage** — `Text(value, format: .percent)`. Same `.contentTransition`.
- **No animation on first appear** — the transition only animates when the value *changes*, so initial render is fine. If you start with a placeholder value (e.g., `0`) and load real data, it'll animate from 0 to the loaded value, which is usually what you want.
- **Counts up dramatically (e.g., 0 → 1,000,000)** — large jumps look weird in a roll. Either do a fade transition for big jumps:
  ```swift
  .contentTransition(abs(newValue - oldValue) > 1000 ? .opacity : .numericText(value: newValue))
  ```
- **Slot-machine style (each digit independently)** — that's what `.numericText` already does. If you want a more dramatic per-digit roll, use a custom layout that breaks the number into individual digit views and animates each.
- **Localized number formatting** — use `Text(value, format: .number)` and the system handles locale-specific separators automatically.

## Pitfalls

- **Don't omit the `value:` parameter** in `.numericText(value:)`. Without it, the system can't determine direction, and rolls can go the wrong way (digits going up when value decreased).
- **Don't forget `.monospacedDigit()` for currency or counters** that update frequently. Without it, the text width changes per digit and the roll animation is jittery.
- **Don't animate value changes that aren't visible** (e.g., off-screen counters). The transition does no work when the view isn't on-screen, but updating the value forces a re-render.
- **Don't roll values that change every frame** (e.g., a live timer at 60fps). The transition isn't designed for per-frame updates — use a static `Text` with `TimelineView(.animation)` instead.
- **Don't combine `.contentTransition(.numericText)` with `.contentTransition(.opacity)` on the same view.** Only one content transition at a time.
- **Reduce Motion**: `.contentTransition(.numericText)` respects Reduce Motion automatically — under that setting, it falls back to a quick cross-fade. You don't need to gate manually.
