# Liquid Glass — `glassEffect` System

iOS 26's signature material. Everything you need to use it correctly without it looking dated.

## The three primitives

```swift
// 1. Apply glass to a single shape/view
RoundedRectangle(cornerRadius: 20)
    .glassEffect()

// 2. Apply tinted/styled glass
RoundedRectangle(cornerRadius: 20)
    .glassEffect(.regular.tint(.blue.opacity(0.3)))

// 3. Wrap multiple glass views so they morph fluidly into each other
GlassEffectContainer {
    HStack {
        Capsule().glassEffect().glassEffectID("a", in: ns)
        Capsule().glassEffect().glassEffectID("b", in: ns)
    }
}
```

## The morph rule

**Any time a glass element changes shape, position, or merges with another glass element, it MUST be inside a `GlassEffectContainer`.** Without the container, glass just cross-fades — you lose the fluid morph that makes Liquid Glass feel alive.

```swift
@Namespace private var ns
@State private var expanded = false

GlassEffectContainer {                       // ← required
    if expanded {
        RoundedRectangle(cornerRadius: 28)
            .glassEffect()
            .glassEffectID("card", in: ns)   // ← same id across states
            .frame(width: 320, height: 200)
    } else {
        Circle()
            .glassEffect()
            .glassEffectID("card", in: ns)   // ← same id
            .frame(width: 56, height: 56)
    }
}
.animation(.spring(response: 0.5, dampingFraction: 0.85), value: expanded)
```

## When to use `glassEffectUnion`

When two adjacent glass elements should *merge* into one shape during a transition (e.g., two pill buttons fusing into one wider pill), give them the same union ID:

```swift
GlassEffectContainer {
    HStack(spacing: 8) {
        Image(systemName: "heart.fill")
            .padding(12)
            .glassEffect()
            .glassEffectUnion(id: "actions", namespace: ns)
        Image(systemName: "bookmark.fill")
            .padding(12)
            .glassEffect()
            .glassEffectUnion(id: "actions", namespace: ns)
    }
}
```

The container fuses them into a single glass blob with the icons inside.

## Tints

`.glassEffect(.regular.tint(.blue))` — tints the glass without making it opaque. Saturate carefully; tinted glass is loud. Reasonable opacity range: `0.15–0.35`.

```swift
.glassEffect(.regular.tint(.accentColor.opacity(0.25)))
```

## When NOT to use glass

- **Body text background.** Glass behind paragraphs reduces legibility. Use a regular `.background(.thinMaterial)` or solid color.
- **Tap targets smaller than 36pt.** Glass needs visual surface area to feel like glass; on tiny chips it just looks like a frosted square.
- **Inside scrolling content with high-frequency content updates.** Glass is more expensive to render than `.thinMaterial` — fine for static cards, costly for an animating chart background.
- **Full-screen background.** `.glassBackgroundEffect()` exists but using it as a primary background flattens the OS's own glass hierarchy. Prefer `.background(.thinMaterial)` or solid.

## Contrast rules

Glass adapts to what's behind it. Two failure modes:

1. **Glass over a busy photo with mid-luminance content.** Text on glass becomes unreadable. Either darken the photo with a gradient overlay first, or skip glass.
2. **Glass over solid white/black.** Glass loses its identity — it just looks like a slight blur. Either pick a non-glass material, or ensure there's color/texture variation behind.

## Performance

`glassEffect()` is GPU-accelerated and cheap for static views. Cost rises with:

- Number of simultaneously-visible glass surfaces (>20 in a single screen is too many)
- Glass over animated content (the blur recomputes every frame)
- Glass with shadows applied separately

Use Instruments → SwiftUI template → "View Body Reloads" if a screen with glass feels sluggish.

## Reduce Transparency

`@Environment(\.accessibilityReduceTransparency)` — when true, replace `glassEffect()` with `.background(.regularMaterial)` or a solid fill. The system does this automatically for some cases but not all custom glass usage.

```swift
@Environment(\.accessibilityReduceTransparency) private var reduceTransparency

var body: some View {
    Capsule()
        .fill(reduceTransparency ? AnyShapeStyle(.regularMaterial) : AnyShapeStyle(.clear))
        .glassEffect(reduceTransparency ? .regular.tint(.clear) : .regular)
}
```

## Apple docs

- https://developer.apple.com/documentation/swiftui/glasseffect
- https://developer.apple.com/documentation/swiftui/glasseffectcontainer
