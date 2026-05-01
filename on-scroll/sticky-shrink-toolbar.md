# Sticky Shrink Toolbar

**Trigger:** "large title that shrinks as user scrolls", "toolbar collapses to compact form", "header morphs into nav bar"

**Use when:** A large title at the top of a scroll should smoothly transition into a compact navigation bar title as the user scrolls down.

**Don't use when:** You want full Apple-style large title behavior with no customization (use `.navigationTitle()` and `.toolbarTitleDisplayMode(.large)`) — those handle this for you. Use this recipe only if you need custom behavior or visual treatment.

## APIs used

- `ScrollView` + `.onScrollGeometryChange(for:of:action:)` (iOS 18+)
- `.toolbar` + `ToolbarItem`
- `.toolbarBackground(_:for:)` (iOS 16+, refined in 26)

## Complete code

```swift
import SwiftUI

struct StickyShrinkToolbar: View {
    @State private var scrollOffset: CGFloat = 0
    private let collapseThreshold: CGFloat = 60

    /// 0 = fully expanded, 1 = fully collapsed
    private var collapseProgress: CGFloat {
        min(1, max(0, scrollOffset / collapseThreshold))
    }

    var body: some View {
        NavigationStack {
            ScrollView {
                VStack(alignment: .leading, spacing: 16) {
                    // Large header that shrinks/fades
                    Text("Inbox")
                        .font(.largeTitle.bold())
                        .padding(.horizontal)
                        .padding(.top, 8)
                        .scaleEffect(1 - (collapseProgress * 0.2), anchor: .leading)
                        .opacity(1 - collapseProgress)
                        .frame(height: 44 * (1 - collapseProgress), alignment: .topLeading)

                    // Content
                    ForEach(0..<30) { i in
                        HStack {
                            Circle().fill(.tint).frame(width: 36, height: 36)
                            VStack(alignment: .leading) {
                                Text("Sender \(i)").font(.headline)
                                Text("Subject preview line").foregroundStyle(.secondary)
                            }
                            Spacer()
                        }
                        .padding(.horizontal)
                    }
                }
                .padding(.bottom)
            }
            .onScrollGeometryChange(for: CGFloat.self) { geometry in
                geometry.contentOffset.y
            } action: { _, newOffset in
                scrollOffset = newOffset
            }
            .toolbar {
                ToolbarItem(placement: .principal) {
                    Text("Inbox")
                        .font(.headline)
                        .opacity(collapseProgress)        // appears as the large title fades
                }
                ToolbarItem(placement: .topBarTrailing) {
                    Button("Compose", systemImage: "square.and.pencil") { }
                }
            }
            .toolbarBackground(
                collapseProgress > 0.95 ? .visible : .hidden,
                for: .navigationBar
            )
            .animation(.easeInOut(duration: 0.15), value: collapseProgress > 0.95)
        }
    }
}
```

## How it works

- We track scroll offset reactively with `.onScrollGeometryChange`. As it grows from 0 to `collapseThreshold` (60pt here), `collapseProgress` ramps from 0 to 1.
- The large title scales down (to 80% of original size, anchored left), fades out, and shrinks its frame so the content slides up into its space.
- The compact toolbar title fades in inversely. At full collapse, the large title is invisible and the toolbar title is fully shown.
- `.toolbarBackground` becomes visible only past 95% collapse — this is the moment the navigation bar gets its blur/material divider, which prevents an awkward "half-faded" state.
- The animation modifier on `toolbarBackground` is for the *boolean* threshold (visible/hidden), not the progress ramp. The ramp itself is scroll-driven.

## Common variations

- **Use the system large title behavior instead** — if you don't need custom styling, just `Text("Inbox").navigationTitle("Inbox")` with `.toolbarTitleDisplayMode(.inlineLarge)` does most of this for free. Only use this recipe when you need custom visuals.
- **Faster collapse** — reduce `collapseThreshold` to `40`. Now the title shrinks within a 40pt scroll instead of 60.
- **Add a subtitle that disappears first** — put a `Text("12 unread").opacity(1 - collapseProgress * 2)` above the title, so it fades out by the time scroll reaches 30pt while the title hangs around.
- **Slide instead of fade** — replace the toolbar title's `.opacity` with `.offset(y: 20 * (1 - collapseProgress))` for a slide-up entrance.
- **Add a leading icon to the toolbar title** — combine icon + text in the `ToolbarItem(placement: .principal)` for branded compact bars.

## Pitfalls

- **Don't put the large title inside `.toolbar`** — toolbar items get their own layout pass; you can't smoothly morph between scroll-driven content and toolbar items. Keep the large title in the scroll content and the compact title in the toolbar; cross-fade them.
- **Don't animate `collapseProgress` itself** — it must remain a pure function of scroll offset, otherwise the title visibly lags the user's scroll input.
- **`.toolbarBackground(.hidden)` requires the navigation stack to allow it.** Inside a sheet, it may not work — check the presentation context.
- **Don't use `.opacity(0)` on the toolbar title initially** — when the user lands on the page, the toolbar title flashes in for one frame before the scroll position settles. Initialize `scrollOffset = 0` and the math handles it.
- **Don't host `scrollOffset` `@State` on a view that also does heavy work.** That `@State` is updated by `.onScrollGeometryChange` at up to 120Hz, and the owning view's `body` re-runs every time. If the toolbar's view also renders the list of mail items / chats / whatever, isolate them: keep the toolbar + its scroll state in one view, pre-compute the list data in a parent, pass it in as a `let`. Otherwise the body work runs 120×/sec and frames drop on real devices. See `references/performance.md` → "Scroll-perf checklist."
- **Reduce Motion**: for `\.accessibilityReduceMotion`, replace the `scaleEffect` with a pure crossfade (drop the scale, keep the opacity) so the title doesn't physically shrink.
