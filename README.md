# swift-interactions

A progressive-disclosure skill for generating idiomatic SwiftUI micro-interactions and animations. Target: **iOS 26.x, SwiftUI 26.4, Swift 6.3**. Built-in APIs only — no Lottie, Rive, or `UIViewRepresentable` bridges.

## What this skill does

Routes a SwiftUI animation request to exactly one self-contained recipe. The agent reads the trigger phrase ("on scroll", "while dragging", "when tapped"…), opens the matching folder's index, and loads only the recipe it needs — keeping context small while producing production-quality code.

## When it triggers

Phrases like:

- **Scroll** — "on scroll", "parallax header", "shrink toolbar", "scroll-driven"
- **Tap** — "when tapped", "card flip", "ripple", "press-down spring", "haptic"
- **Appear** — "on appear", "stagger", "shimmer", "fade in on load"
- **Drag** — "while dragging", "swipe to dismiss", "pull to refresh", "drag to reorder", "interactive sheet"
- **State change** — "morph", "hero transition", "matched geometry", "number roll", "when toggled"
- **Focus** — "on focus", "search bar collapse", "keyboard appears"

Plus generic asks: "make this animate", "spring", "liquid glass".

## Layout

```
swift-interactions/
├── SKILL.md                      # entry point — routing rules + global rules
├── on-scroll/                    # 6 recipes (collapse, parallax, reveal, snap, sticky, tab-bar)
├── on-tap/                       # 4 recipes (card-flip, icon-toggle, press-spring, ripple-haptic)
├── on-appear/                    # 3 recipes (phase-animator, shimmer, stagger)
├── on-drag/                      # 4 recipes (reorder, sheet, pull-to-refresh, swipe-dismiss)
├── on-state-change/              # 5 recipes (animatable-shape, bool-toggle, hero, morph-glass, number-roll)
├── on-focus/                     # 2 recipes (toolbar-minimize, textfield-glow)
└── references/
    ├── animation-curves.md       # spring vs ease decision tree + recommended values
    ├── api-matrix.md             # every animation-relevant SwiftUI 26 API
    ├── liquid-glass.md           # glassEffect / GlassEffectContainer / glassEffectID rules
    └── performance.md            # 120Hz targeting, scroll-perf checklist, Instruments audit
```

Each folder has a `README.md` indexing its recipes with one-line "use when" descriptions. Each recipe is fully self-contained: APIs used, complete runnable code, how it works, common variations, pitfalls.

## Routing flow

1. **Identify the trigger** — match the user's phrase to one folder. If multiple fit, the explicitly named trigger wins (`on scroll` beats `morph`).
2. **Read that folder's `README.md`** — pick the recipe whose "use when" line matches.
3. **Read only that recipe** — write code from it. Don't load other folders.

If the recipe is close but not exact, follow it and adapt via its **Common variations** section. If nothing matches, fall back to `references/animation-curves.md` and write the animation directly.

## Global rules

These are non-negotiable for every recipe:

1. **iOS 26 only** — no `#available` checks, no fork patterns.
2. **Built-in SwiftUI only** — no Lottie, Rive, Core Animation bridges, `UIViewRepresentable`, or `CADisplayLink`.
3. **Springs are the default curve** — `.spring(response:dampingFraction:)` or `.bouncy` / `.smooth` / `.snappy`. Reach for `.easeInOut` only for non-physical motion.
4. **Glass morphs need a `GlassEffectContainer`** — see `references/liquid-glass.md`.
5. **Never put `.animation()` on a parent** — always scope: `.animation(_, value:)` on the specific modifier, or `withAnimation { ... }` at the mutation site.
6. **Respect Reduce Motion** — gate nontrivial motion on `@Environment(\.accessibilityReduceMotion)` with a fade-only fallback.
7. **No magic numbers without comment** — name the feel (`// snappy card collapse`) so Reduce Motion overrides and future readers have context.
8. **Scroll-driven `@State` lives on a leaf view** — `.onScrollGeometryChange` writes 60–120Hz; the owning view's `body` re-runs each time. Isolate scroll state in a thin container; precompute heavier work in a parent. Run the scroll-perf checklist in `references/performance.md` before shipping.

## When to push back

If a request violates a global rule (e.g., "use Lottie"), say so once and offer the SwiftUI-native equivalent. If a request fights system behavior (e.g., a custom tab bar that breaks `.tabViewBottomAccessory`), surface the conflict before generating code.
