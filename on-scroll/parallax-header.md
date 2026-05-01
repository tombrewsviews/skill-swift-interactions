# Parallax Header

**Trigger:** "parallax header", "hero image that drifts on scroll", "stretchy header that grows when you pull down"

**Use when:** A hero image at the top of a vertical scroll should move slower than the content (parallax) and stretch when the user overscrolls past the top edge.

**Don't use when:** The header should *shrink* (use `sticky-shrink-toolbar.md`) or the whole page is a horizontal carousel (use `scroll-snap-paging.md`).

## APIs used

- `ScrollView` + `.onScrollGeometryChange(for:of:action:)` (iOS 18+)
- Stretchy effect via direct `frame(height:)` on the image

## Complete code

```swift
import SwiftUI

struct ParallaxHeader: View {
    @State private var scrollOffset: CGFloat = 0
    private let baseHeaderHeight: CGFloat = 280

    var body: some View {
        ScrollView {
            VStack(spacing: 0) {
                // Header — sized dynamically based on scroll offset
                headerImage
                    .frame(height: headerHeight)
                    .frame(maxWidth: .infinity)
                    .clipped()
                    .offset(y: parallaxOffset)

                // Body content
                VStack(alignment: .leading, spacing: 16) {
                    Text("Mountain Light").font(.largeTitle.bold())
                    Text("A long-form description that the user scrolls through. The header above moves at half speed, and stretches when the user overscrolls.")
                        .font(.body)
                    ForEach(0..<20) { i in
                        Text("Body line \(i)")
                            .padding(.vertical, 8)
                    }
                }
                .padding()
                .background(.background)
            }
        }
        .ignoresSafeArea(edges: .top)
        .onScrollGeometryChange(for: CGFloat.self) { geometry in
            geometry.contentOffset.y
        } action: { _, newOffset in
            scrollOffset = newOffset
        }
    }

    private var headerImage: some View {
        LinearGradient(
            colors: [.indigo, .purple, .pink],
            startPoint: .topLeading,
            endPoint: .bottomTrailing
        )
        .overlay {
            Image(systemName: "mountain.2.fill")
                .resizable()
                .aspectRatio(contentMode: .fit)
                .padding(60)
                .foregroundStyle(.white.opacity(0.6))
        }
    }

    /// Stretches when overscrolled (offset is negative), stays base size otherwise.
    private var headerHeight: CGFloat {
        if scrollOffset < 0 {
            return baseHeaderHeight - scrollOffset   // grows
        } else {
            return baseHeaderHeight
        }
    }

    /// Parallax: when scrolling DOWN (positive offset), move header up at HALF speed.
    /// When overscrolling UP (negative offset), don't offset — the stretch handles that.
    private var parallaxOffset: CGFloat {
        if scrollOffset > 0 {
            return scrollOffset * 0.5    // header moves up at half scroll speed
        } else {
            return scrollOffset * 0.5    // also slight offset on overscroll for centered stretch
        }
    }
}
```

## How it works

- `.onScrollGeometryChange` reads the scroll offset reactively without `GeometryReader`. This is the iOS 18+ idiomatic way; everything else is a hack.
- **Parallax** = moving the header at half scroll speed (`scrollOffset * 0.5`). The body scrolls at 1.0x, the header at 0.5x, so the header appears to "stick" relative to the user's scroll input.
- **Stretch** = when `scrollOffset < 0` (overscroll), grow the header height by the absolute overscroll amount. This is why we use `frame(height: headerHeight)` instead of a fixed value.
- `.ignoresSafeArea(edges: .top)` lets the header bleed under the status bar — essential for a real-feeling parallax header.
- No `.animation()` needed — the offset values track scroll directly, so motion is frame-perfect.

## Common variations

- **Steeper parallax (header almost stays put)** — change `scrollOffset * 0.5` to `scrollOffset * 0.85`. The header barely moves while the body scrolls.
- **Inverse parallax (header moves faster)** — change `0.5` to `1.5`. Less common but striking for short headers.
- **Add a fade-out as the header scrolls away** — overlay an opacity modifier:
  ```swift
  .opacity(max(0, 1 - (scrollOffset / baseHeaderHeight)))
  ```
- **Add a blur as the header collapses** — `.blur(radius: max(0, scrollOffset * 0.05))` on the headerImage.
- **Replace gradient with a real image** — swap the `LinearGradient` for `Image("hero").resizable().aspectRatio(contentMode: .fill)`. Keep the `.clipped()`.
- **Add a title that scales as it pulls down** — overlay a `Text(...).scaleEffect(1 + max(0, -scrollOffset / 1000))` inside the header.

## Pitfalls

- **Don't use `GeometryReader`.** It invalidates the subtree every frame at 120Hz and is the #1 cause of janky parallax. `.onScrollGeometryChange` is purpose-built for this.
- **Don't animate `headerHeight` or `parallaxOffset` with `.animation()`.** They're already smooth because they track the scroll directly. Adding animation causes a wobble effect as the system fights the scroll input.
- **Don't forget `.clipped()` on the header.** Without it, the stretch overflows the bounds visibly.
- **`.ignoresSafeArea(edges: .top)` is required**, otherwise the header sits below the status bar and the parallax looks like a regular sliding panel.
- **Don't store offset in a `@StateObject` view model**. Use plain `@State`. The offset updates 120 times per second; bouncing through `@Published` adds latency and can cause skipped frames.
- **Don't store offset on a parent view that does other work.** `scrollOffset` `@State` must live on the same view that owns the `ScrollView` — and that view's `body` should contain *only* the scroll-reactive UI. If the same view also runs aggregations, formats strings, or renders a long list, every one of those re-runs at scroll rate and you'll drop frames on real devices (the simulator hides this). See `references/performance.md` → "The keystone rule for scroll perf."
- **Reduce Motion**: for `\.accessibilityReduceMotion`, drop both parallax and stretch (set `parallaxOffset = 0`, keep `headerHeight = baseHeaderHeight` always).
