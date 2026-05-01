# Scroll Snap Paging (Carousel)

**Trigger:** "horizontal carousel that snaps to each card", "swipe between full-screen pages", "paged scrolling"

**Use when:** A horizontal scroll should snap to whole pages (full-screen) or to aligned items (carousel).

**Don't use when:** You want freeform scroll without snap (don't use this recipe — use a plain `ScrollView`).

## APIs used

- `ScrollView` (horizontal)
- `.scrollTargetBehavior(.viewAligned)` or `(.paging)` (iOS 17+)
- `.scrollTargetLayout()` (iOS 17+)
- `.containerRelativeFrame(_:count:span:spacing:)` (iOS 17+)
- `ScrollPosition` (iOS 17+) — for reading/writing current page

## Complete code — item-aligned carousel

```swift
import SwiftUI

struct ScrollSnapCarousel: View {
    let items = (1...8).map { "Card \($0)" }
    @State private var scrollPosition = ScrollPosition(idType: String.self)

    var body: some View {
        VStack(spacing: 24) {
            Text("Featured")
                .font(.title.bold())
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding(.horizontal)

            ScrollView(.horizontal) {
                LazyHStack(spacing: 16) {
                    ForEach(items, id: \.self) { item in
                        CardView(title: item)
                            .containerRelativeFrame(
                                .horizontal,
                                count: 1,
                                span: 1,
                                spacing: 16
                            )
                            .id(item)
                            .scrollTransition(axis: .horizontal) { content, phase in
                                content
                                    .scaleEffect(phase.isIdentity ? 1 : 0.9)
                                    .opacity(phase.isIdentity ? 1 : 0.6)
                            }
                    }
                }
                .scrollTargetLayout()
            }
            .scrollTargetBehavior(.viewAligned)
            .scrollPosition($scrollPosition)
            .contentMargins(.horizontal, 32, for: .scrollContent)

            // Page indicator
            HStack(spacing: 6) {
                ForEach(items, id: \.self) { item in
                    Circle()
                        .fill(scrollPosition.viewID(type: String.self) == item ? .primary : .secondary.opacity(0.3))
                        .frame(width: 6, height: 6)
                        .animation(.snappy, value: scrollPosition.viewID(type: String.self))
                }
            }
        }
        .frame(maxHeight: .infinity, alignment: .top)
        .padding(.top, 40)
    }
}

private struct CardView: View {
    let title: String

    var body: some View {
        RoundedRectangle(cornerRadius: 24)
            .fill(.tint.gradient)
            .aspectRatio(3/4, contentMode: .fit)
            .overlay(alignment: .bottomLeading) {
                Text(title)
                    .font(.title2.bold())
                    .foregroundStyle(.white)
                    .padding()
            }
            .glassEffect(.regular)
    }
}
```

## Complete code — full-page paging variant

For full-screen page-style snap (think Instagram Stories), replace the carousel ScrollView block with:

```swift
ScrollView(.horizontal) {
    LazyHStack(spacing: 0) {
        ForEach(items, id: \.self) { item in
            FullScreenPage(title: item)
                .containerRelativeFrame(.horizontal)
                .id(item)
        }
    }
    .scrollTargetLayout()
}
.scrollTargetBehavior(.paging)               // ← paging instead of viewAligned
.scrollPosition($scrollPosition)
.ignoresSafeArea()
```

## How it works

- `.scrollTargetBehavior(.viewAligned)` snaps to item boundaries — used for carousels where multiple items are visible.
- `.scrollTargetBehavior(.paging)` snaps to full container width — used for full-screen page swipes.
- `.scrollTargetLayout()` on the inner stack tells the system "these are the snap targets."
- `.containerRelativeFrame(.horizontal, count: 1, ...)` sizes each card to one container width minus spacing — that's how you control how many cards are visible at once. `count: 2` would show two per page.
- `ScrollPosition(idType:)` exposes the currently-snapped item's id, which we use to drive the page indicator.
- `.scrollTransition` adds a subtle scale-down on off-screen cards, making the focused card feel emphasized.
- `.contentMargins(.horizontal, 32, for: .scrollContent)` is what creates the "peek" effect where edges of adjacent cards show — without it, only one card would ever be visible at a time.

## Common variations

- **Show 2 cards per page** — change `count: 1` to `count: 2` in `containerRelativeFrame`. Cards become half-width.
- **Programmatic scroll to a specific card** — `scrollPosition.scrollTo(id: "Card 5")`. Wrap in `withAnimation { }` for an animated jump.
- **Vertical paging** — swap `(.horizontal)` for `(.vertical)` in `ScrollView` and `containerRelativeFrame`. TikTok-style feed.
- **No scale-down on off-screen cards** — remove the `.scrollTransition` block. Adjacent cards stay full-size.
- **Stronger emphasis on focused card** — change `0.9` to `0.85` and `0.6` to `0.4`. Off-screen cards become small thumbnails.
- **Add a snap haptic** — observe `scrollPosition.viewID` changes and call `.sensoryFeedback(.selection, trigger: scrollPosition.viewID(type: String.self))`.

## Pitfalls

- **Don't omit `.scrollTargetLayout()`.** Without it, `.scrollTargetBehavior` has nothing to snap to and the scroll feels broken.
- **`LazyHStack` not `HStack`.** A non-lazy stack instantiates all cards immediately, breaking memory budget for long carousels.
- **`containerRelativeFrame` is not optional for paging.** A fixed `frame(width:)` on cards will partially work but won't adapt to device width or rotation.
- **Don't drive page state with two sources.** Either use `ScrollPosition` (reactive read of current snap) or `@State` you mutate manually — never both. They will fight.
- **`.contentMargins(.horizontal, 32, for: .scrollContent)` matters.** Without it, the first card sits at the leading edge with no peek; the carousel feels like a single visible item.
- **Don't add `.animation()` on the outer ScrollView.** It interferes with snap physics.
- **If the carousel's height/width is also driven by an outer vertical scroll, the carousel's `body` will re-run at the outer scroll rate.** Snapshot derived sizes (`cardWidth`, `effectiveHeight`, fade progress) to local `let`s before the `ForEach`, and pre-group any per-card data with `Dictionary(grouping:by:)` outside the `ForEach`. Reading `self.foo` inside the ForEach for every card every frame stutters — see `references/performance.md` items #10 and #12.
- **Carousel + `ViewThatFits` is a jump trap.** If the page swap selects a card whose content makes a parent `ViewThatFits` switch branches (e.g. one branch reads scroll offset, another hardcodes 0), the layout teleports on selection. Wrap the inner scroll in a `ScrollViewReader` and on `selectedID` change call `proxy.scrollTo("top", anchor: .top)` inside `withAnimation { }` so scroll offset is back at 0 *before* the branch swap. See `references/performance.md` item #13.
