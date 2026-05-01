# Animation Curves — Decision Tree

When a recipe says "pick the right curve" or you don't have a specific recipe match.

## The decision tree

```
Is the thing moving in space (position, scale, size, rotation)?
├── YES → SPRING (always)
│         ├── Quick UI response (button press, toggle) → .snappy or .spring(response: 0.3, dampingFraction: 0.85)
│         ├── Card / sheet motion → .spring(response: 0.4, dampingFraction: 0.8)
│         ├── Hero / large view morph → .spring(response: 0.5, dampingFraction: 0.85)
│         ├── Should feel playful / overshoot → .bouncy or .spring(response: 0.5, dampingFraction: 0.65)
│         └── Drag follow-through (interruptible) → .interpolatingSpring(stiffness: 300, damping: 25)
│
└── NO → it's a non-physical change (opacity, color, blur, brightness)
         ├── Default → .easeInOut(duration: 0.25)
         ├── Quick fade → .easeOut(duration: 0.15)
         └── Slow reveal → .easeInOut(duration: 0.4)
```

## Why springs for physical motion

`.easeInOut(duration:)` is fixed-time. If the user interrupts a 0.3s ease half-way through a card slide, the spring continues from the current position at the current velocity. The ease snaps. Springs feel native because the OS uses springs everywhere.

## Recommended (response, dampingFraction) pairs

Comment your code with the **feel name**, not the numbers.

| Feel | response | damping | When |
|---|---|---|---|
| Snappy toggle | 0.25 | 0.85 | Buttons, small chip toggles |
| Card collapse | 0.4 | 0.8 | Card height/width changes, list item shrinks |
| Sheet present | 0.45 | 0.85 | Sheets, modal presentation |
| Hero morph | 0.5 | 0.85 | Matched geometry transitions |
| Bouncy emphasis | 0.5 | 0.65 | "Hey look at me" moments — sparingly |
| Drag follow | n/a | n/a | Use `.interpolatingSpring(stiffness: 300, damping: 25)` |
| Slow drift | 0.7 | 0.9 | Background parallax, ambient motion |

## Named springs cheat sheet

iOS gives you these without the numbers:

- `.snappy` — fast, controlled. Default for "quick UI response."
- `.smooth` — gentle, no overshoot. Default for "card-like."
- `.bouncy` — playful, overshoots. Use sparingly.

Use the named ones in 90% of cases. Drop to explicit `(response, damping)` only when a recipe specifies exact values or the feel is wrong.

## Duration heuristic for non-physical animations

- 0.10s — instant feedback (tap acknowledgment)
- 0.15–0.20s — quick fade in/out
- 0.25s — default UI transition (the "right" duration most of the time)
- 0.40s — slow, deliberate reveal
- > 0.5s — almost always wrong; reconsider

## The Reduce Motion fallback

Whenever you use a spring for nontrivial spatial motion, branch:

```swift
@Environment(\.accessibilityReduceMotion) private var reduceMotion

private var motion: Animation {
    reduceMotion ? .easeInOut(duration: 0.2) : .spring(response: 0.4, dampingFraction: 0.8)
}
```

For a parallax or hero transition, Reduce Motion should produce a cross-fade with no spatial movement at all.

## Common mistakes

- **`.linear` for UI motion.** Almost always wrong. Use `.easeInOut`.
- **Long durations (> 0.4s) for everything.** Feels sluggish. Default to 0.25s.
- **Spring for opacity.** Springs ring around the target — opacity oscillating between 0.95 and 1.05 isn't visible but is slightly more expensive. Use `.easeInOut`.
- **`.animation()` with no `value:` argument on iOS 26.** It animates everything inside. Always pass `value:` or use `withAnimation`.
