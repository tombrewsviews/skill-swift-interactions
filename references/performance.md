# Animation Performance — iOS 26 / ProMotion 120Hz

When animations stutter, the cause is almost always one of the patterns below.

## The 120Hz target

iPhone 13 Pro and later run ProMotion at up to 120Hz — that's an 8.33ms frame budget. SwiftUI animations are buttery when:

1. Each frame's body computation is < 4ms (leaves headroom).
2. The animated property changes don't invalidate large subtrees.
3. No layout work happens mid-animation.

If any of these break, the system silently drops to 60Hz or worse.

## Diagnosing in Xcode 26.4

Instruments has a much better SwiftUI template now:

1. Cmd+I (or Product → Profile)
2. Pick **SwiftUI** template
3. Look at the **View Body Reloads** track — any view reloading more than necessary during animation is suspect.
4. **Hangs and Hitches** track shows missed frame deadlines.

The Xcode 26.4 update added per-frame ProMotion analysis showing exactly which frames missed the 8.33ms budget.

## The keystone rule for scroll perf

**Scroll-driven `@State` invalidates the entire body of whichever view owns it — at up to 120Hz.**

`.onScrollGeometryChange` is the right API, but recipes don't tell you *where* to put the `@State` it writes into. If you store `scrollOffset` on a top-level view that also computes aggregations, formats strings, or holds a long list, every one of those runs ~120 times per second while the user scrolls. That alone is enough to drop frames on a real device while the simulator looks smooth.

**Fix:** the view that owns scroll-derived `@State` must be a thin leaf containing only the scroll-reactive UI. Push aggregations, list rendering, and other heavy work into siblings or parents that *don't* see scroll updates.

```swift
// BAD — ContentView.body re-runs on every scroll tick.
//      monthSummaries / yearSections re-aggregate per frame.
struct ContentView: View {
    @State private var scrollOffset: CGFloat = 0
    var monthSummaries: [...] { /* O(N) work over all logs */ }
    var body: some View {
        ScrollView { ... }
            .onScrollGeometryChange(...) { _, v in scrollOffset = v }
    }
}

// GOOD — scroll state isolated. ContentView.body is stable while scrolling.
struct ContentView: View {
    var body: some View {
        ScrollContainer(yearSections: yearSections /* precomputed */)
    }
}

private struct ScrollContainer: View {
    let yearSections: [YearSection]
    @State private var scrollOffset: CGFloat = 0          // local, leaf-scoped
    var body: some View {
        ScrollView { ... }
            .onScrollGeometryChange(...) { _, v in scrollOffset = v }
    }
}
```

Every other rule below is a corollary: once body re-runs at scroll rate, anything expensive in it becomes a perf bug.

## Common perf killers

### 1. `.animation()` on a parent

```swift
// BAD — animates every change of every descendant
VStack {
    Text(title)
    HStack { ... }
}
.animation(.spring, value: someValue)

// GOOD — scoped
Text(title)
    .opacity(visible ? 1 : 0)
    .animation(.easeInOut(duration: 0.2), value: visible)
```

The bad version may trigger animations on text font swaps, image loads, layout changes — none of which you wanted animated.

### 2. `GeometryReader` in a `ScrollView`

`GeometryReader` invalidates every scroll frame. On a 120Hz display, that's 120 body invocations per second of every descendant. Use `.onScrollGeometryChange(for:of:action:)` or `ScrollPosition` instead.

```swift
// BAD
ScrollView {
    GeometryReader { proxy in
        ...
    }
}

// GOOD
ScrollView { ... }
    .onScrollGeometryChange(for: CGFloat.self) { geo in
        geo.contentOffset.y
    } action: { _, newOffset in
        // react here
    }
```

### 3. State that updates per-frame on the main thread

If you read a `TimelineView` or a high-frequency timer and store its value in `@State`, the parent re-renders every tick.

Push the time-dependent computation into the leaf view:

```swift
TimelineView(.animation) { context in
    Circle()
        .scaleEffect(scale(at: context.date))   // computed locally, parent doesn't know
}
```

### 4. Glass over animated content

`glassEffect()` re-blurs every frame the underlying content changes. Glass over a static gradient = cheap. Glass over a chart that animates in = costly.

If you need glass over animated content:
- Apply glass to a smaller region rather than full-screen.
- Consider `.background(.thinMaterial)` instead — visually similar, much cheaper.

### 5. Shadow on animated views

`.shadow(radius: ...)` recomputes every frame the view changes shape. For a card that morphs, prefer the implicit shadow that comes with `glassEffect()` or use a static shadow on a parent that doesn't animate.

### 6. Many `.matchedGeometryEffect` IDs in the same namespace

Each match runs a layout pass. 30+ simultaneous matches in one namespace will stutter. If you're animating a grid of items into a list, ensure only the on-screen items have IDs in the namespace.

### 7. Spring chained to spring chained to spring

```swift
// BAD — three nested animations, each layer fights the others
view
    .animation(.spring, value: a)
    .animation(.spring, value: b)
    .animation(.spring, value: c)
```

Use one `.animation()` with the right value, or `withAnimation { }` at the call site.

### 8. `.shadow` on every row of a scrolling list

A drop shadow on each row is fine when the list is static — but the moment it scrolls, the system re-rasterizes the shadow for each visible row every frame. On real devices (especially TestFlight Release builds where shadows aren't optimized away) this is one of the most common scroll-jank sources. Simulators hide it.

```swift
// BAD — per-row drop shadow on a scrolling list
RowView(...)
    .background(cardColor)
    .clipShape(RoundedRectangle(cornerRadius: 16))
    .shadow(color: .black.opacity(0.06), radius: 8, y: 4)

// GOOD — hairline border gives the depth read at near-zero GPU cost
RowView(...)
    .background(
        RoundedRectangle(cornerRadius: 16)
            .fill(cardColor)
            .overlay(
                RoundedRectangle(cornerRadius: 16)
                    .strokeBorder(.black.opacity(0.05), lineWidth: 0.5)
            )
    )
```

Single static shadow on a section header or a top bar is fine. Per-row is the trap.

### 9. Image decoding inside `body`

```swift
// BAD — re-decodes the JPEG/PNG on every body evaluation
if let data = car.imageData, let image = UIImage(data: data) {
    Image(uiImage: image)
}
```

If this `body` is in a scroll-reactive view, that's a fresh decode up to 120 times per second. Cache decoded images keyed on the underlying `Data`:

```swift
private enum ImageDecodeCache {
    static let shared: NSCache<NSData, UIImage> = {
        let c = NSCache<NSData, UIImage>(); c.countLimit = 32; return c
    }()
    static func image(for data: Data) -> UIImage? {
        let key = data as NSData
        if let hit = shared.object(forKey: key) { return hit }
        guard let img = UIImage(data: data) else { return nil }
        shared.setObject(img, forKey: key)
        return img
    }
}
```

Same principle applies to anything else that's expensive to construct: `DateFormatter`, `Calendar.current.component`, `NumberFormatter`, regex compilation, JSON decode. Build them once outside `body` (or in a `static let`) and reuse.

### 10. `ForEach` filtering an array by identity

```swift
// BAD — O(N×M) per body pass, runs at scroll rate
ForEach(cars) { car in
    let carLogs = logs.filter { $0.carId == car.id }   // walks the whole array per car
    let monthTotal = currentMonthTotal(for: carLogs)
    CardView(monthTotal: monthTotal)
}

// GOOD — pre-group once per body pass, O(1) lookup per item
let groupedLogs: [UUID: [LogEntry]] = Dictionary(grouping: logs, by: \.carId)
ForEach(cars) { car in
    let carLogs = groupedLogs[car.id, default: []]
    CardView(monthTotal: currentMonthTotal(for: carLogs))
}
```

Inside a scroll-reactive `body`, the difference between `O(N×M)` and `O(N+M)` per frame is the difference between 120Hz and stutter.

### 11. Implicit `.animation(value:)` on a scroll-derived value

```swift
// BAD — value already tracks scroll smoothly; .animation runs the SwiftUI
// animator on every scroll tick on top of that, doubling the work and
// occasionally fighting the scroll input.
.offset(y: rubberBandOffset)
.animation(.spring(response: 0.45, dampingFraction: 0.65), value: rubberBandOffset)

// GOOD — let the value drive the offset directly; it's already a smooth
// function of scroll position.
.offset(y: rubberBandOffset)
```

Rule: if `someValue` is computed from `scrollOffset` (or any value that updates per frame), do NOT wrap it in `.animation(value: someValue)`. Reserve implicit animations for discrete state changes.

### 12. Recomputed properties read inside `ForEach`

Computed properties on a `View` struct are essentially free individually — but if the `ForEach` closure reads `self.cardWidth` and `self.effectiveHeight` and `self.siblingFadeProgress` once per row, and the parent body runs at scroll rate, that adds up. Snapshot to local `let`s before the `ForEach`:

```swift
// GOOD — snapshot once per body pass, ForEach captures plain CGFloats
var body: some View {
    let frameWidth  = cardWidth
    let frameHeight = effectiveHeight
    let fade        = siblingFadeProgress

    ScrollView(.horizontal) {
        LazyHStack {
            ForEach(items) { item in
                CardView()
                    .frame(width: frameWidth, height: frameHeight)
                    .scrollTransition(...) { content, phase in
                        content.opacity(1 - abs(phase.value) * fade)
                    }
            }
        }
    }
}
```

### 13. `ViewThatFits` switching branches mid-interaction

`ViewThatFits` re-evaluates whenever its inputs or available size change. If one branch reads scroll state and another hard-codes 0 (e.g. a "non-scrolling" fallback layout), an upstream change — like swiping a horizontal carousel to an item with shorter content — can flip branches and visually teleport the layout from "collapsed" to "expanded."

If you use `ViewThatFits` *and* drive any visuals from scroll offset, you have to bring the scroll offset back to 0 with an animation when the upstream input changes, BEFORE the branch flip happens:

```swift
ScrollViewReader { proxy in
    ScrollView { ... }
        .onChange(of: selectedCarId) { _, _ in
            withAnimation(.spring(response: 0.45, dampingFraction: 0.85)) {
                proxy.scrollTo("top_anchor", anchor: .top)
            }
        }
}
```

Otherwise the user sees an instantaneous jump as `ViewThatFits` swaps to the branch that ignores scroll offset.

## The 16ms rule for off-main work

Any work that takes > 16ms on the main thread will skip a frame on a 60Hz display, or two on 120Hz. Move it off-main with `Task.detached` or `@concurrent` (Swift 6.3).

## When to drop to a lower frame rate intentionally

For ambient background animation (e.g., a slow gradient drift), force 30Hz with a `TimelineView(.periodic)`:

```swift
TimelineView(.periodic(from: .now, by: 1.0/30.0)) { context in
    AmbientGradient(t: context.date.timeIntervalSinceReferenceDate)
}
```

You save battery and free GPU budget for animations that matter.

## Scroll-perf checklist

Run through this before shipping any screen with scroll-driven animation. Each item is a real bug we've seen ship.

1. **Where does `scrollOffset` `@State` live?** It must be on a leaf-ish view that contains only the scroll-reactive UI. If it's on a view whose `body` does aggregations, formats strings, or holds long lists, fix that first — everything else below is a corollary.
2. **Are aggregations (`groupBy`, `reduce`, `sorted`, `Calendar.component`) computed in a view whose `body` re-runs at scroll rate?** Move them to a stable parent and pass results down as `let` props.
3. **Any `.shadow` on items inside a scrolling list?** Replace with `strokeBorder` overlay.
4. **Any `UIImage(data:)`, `DateFormatter`, `NumberFormatter`, regex, JSON decode happening inside `body`?** Cache the result keyed on the input.
5. **Inside any `ForEach` in a scroll-reactive view, do you call `.filter` / `.first(where:)` over a parent array?** Pre-group with `Dictionary(grouping:by:)` outside the `ForEach`.
6. **Any `.animation(_:value:)` whose `value` is computed from `scrollOffset`?** Delete it — the value already tracks scroll smoothly.
7. **Are computed properties (`cardWidth`, `effectiveHeight`, etc.) read inside the `ForEach` closure?** Snapshot to local `let`s before the `ForEach`.
8. **Does the layout use `ViewThatFits` AND drive visuals from scroll offset?** Add an animated `proxy.scrollTo("top", anchor: .top)` on the upstream input change so the branch swap doesn't visibly jump.
9. **Test in TestFlight (Release) on a real, mid-tier device.** Debug-on-simulator hides every issue above.

## Testing on lower-tier devices

A 16 Pro Max masks performance issues a base iPhone 15 will expose. If you're shipping animations:

- Test on the lowest-tier device in your target matrix.
- In Simulator: Debug → Slow Animations (Cmd+T) — exposes timing bugs.
- Watch the Hitches track in Instruments after every nontrivial change.
