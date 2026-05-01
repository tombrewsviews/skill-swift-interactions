# Pull to Refresh — Custom Visual

**Trigger:** "custom pull to refresh animation", "branded refresh indicator", "pull to refresh with custom UI"

**Use when:** You want to keep the standard `.refreshable` pull behavior but with a custom visual indicator (logo bounce, progress arc, etc.) instead of the default spinner.

**Don't use when:** The default spinner is fine — `.refreshable { await load() }` is one line and handles everything. Use this only when the custom visual matters for branding.

## APIs used

- `.refreshable(action:)` (iOS 15+, refined in iOS 17+) — handles the gesture and async lifecycle
- `.onScrollGeometryChange(for:of:action:)` (iOS 18+) — read pull progress reactively
- Custom indicator view positioned in the scroll content

## Complete code

```swift
import SwiftUI

struct CustomPullToRefresh: View {
    @State private var items = (1...20).map { "Row \($0)" }
    @State private var pullProgress: CGFloat = 0
    @State private var isRefreshing = false

    var body: some View {
        ScrollView {
            ZStack(alignment: .top) {
                // Custom indicator that reflects pull progress
                CustomRefreshIndicator(progress: pullProgress, isRefreshing: isRefreshing)
                    .frame(height: 60)
                    .offset(y: -60)   // sits just above the content origin

                // The actual list
                LazyVStack(spacing: 8) {
                    ForEach(items, id: \.self) { item in
                        HStack {
                            Text(item).font(.headline)
                            Spacer()
                        }
                        .padding()
                        .background(.background.secondary, in: .rect(cornerRadius: 12))
                    }
                }
                .padding()
            }
        }
        .onScrollGeometryChange(for: CGFloat.self) { geometry in
            geometry.contentOffset.y
        } action: { _, newOffset in
            // Negative offset means user is pulling down past the top
            if !isRefreshing {
                pullProgress = max(0, min(1, -newOffset / 80))
            }
        }
        .refreshable {
            isRefreshing = true
            await Task.sleep(forSeconds: 1.5)
            items.insert("New \(Int.random(in: 100...999))", at: 0)
            isRefreshing = false
            pullProgress = 0
        }
    }
}

private struct CustomRefreshIndicator: View {
    let progress: CGFloat
    let isRefreshing: Bool

    var body: some View {
        ZStack {
            // Progress arc (when pulling)
            if !isRefreshing {
                Circle()
                    .trim(from: 0, to: progress)
                    .stroke(.tint, style: .init(lineWidth: 3, lineCap: .round))
                    .frame(width: 32, height: 32)
                    .rotationEffect(.degrees(-90))
                    .scaleEffect(0.6 + progress * 0.4)
                    .opacity(progress)
            }

            // Spinning logo (when refreshing)
            if isRefreshing {
                Image(systemName: "arrow.triangle.2.circlepath")
                    .font(.title2.bold())
                    .foregroundStyle(.tint)
                    .symbolEffect(.rotate, options: .repeating)
            }
        }
        .frame(maxWidth: .infinity)
    }
}

// Helper for the example
private extension Task where Success == Never, Failure == Never {
    static func sleep(forSeconds seconds: Double) async {
        try? await Task.sleep(for: .seconds(seconds))
    }
}
```

## How it works

- The standard `.refreshable { ... }` modifier provides the *behavior* — handling the pull gesture, triggering the async closure, and managing the in-flight state. We don't replace it; we just add a custom *visual* on top.
- `.onScrollGeometryChange` lets us read the scroll offset every frame. When the user pulls past the top, `contentOffset.y` becomes negative. We map that to `pullProgress: 0..1` over a pull distance of 80pt.
- The custom indicator is placed inside the scroll content with `.offset(y: -60)` so it sits *just above* the origin, only visible during pull.
- Two visual states:
  - **Pulling**: a progress arc trimmed from 0 to `pullProgress`, scaled and opaque'd by progress. Gives feedback as the user pulls.
  - **Refreshing**: a rotating SF Symbol using `.symbolEffect(.rotate, options: .repeating)`. The symbol effect handles the rotation animation entirely.
- When `.refreshable` fires its async closure, we set `isRefreshing = true` so the indicator switches modes; when the work completes, we reset both flags.

## Common variations

- **Logo instead of arc** — replace the `Circle().trim` with your logo image, scale and rotate it based on `pullProgress`:
  ```swift
  Image("logo")
      .scaleEffect(0.5 + pullProgress * 0.5)
      .rotationEffect(.degrees(360 * pullProgress))
      .opacity(pullProgress)
  ```
- **Bouncing dots** — three circles with staggered offsets driven by a `phaseAnimator` while refreshing.
- **Color shift as you pull** — tint the arc by progress: `.foregroundStyle(.linearGradient(colors: [.gray, .tint], startPoint: .leading, endPoint: .trailing).opacity(pullProgress))`.
- **Haptic at the dismiss threshold** — fire `.sensoryFeedback(.impact(weight: .light), trigger: pullProgress >= 1.0)` so the user feels confirmation when they've pulled enough.
- **Different indicator for failure state** — add an `error: Bool` property to the indicator, swap to `xmark.circle` with a red tint when refresh fails.

## Pitfalls

- **Don't replace `.refreshable` with a custom DragGesture.** Re-implementing pull-to-refresh from scratch loses accessibility, system integration, and the predicted-translation logic. Always layer custom visuals on top of `.refreshable`.
- **Don't position the indicator absolutely with `GeometryReader`.** Use the `.offset(y: -60)` pattern inside the scroll content — it's frame-budget-cheap.
- **Don't update `pullProgress` while `isRefreshing` is true.** During the async work, the user can scroll freely; updating progress would create visual noise.
- **Don't set `pullProgress` from a published property in a view model.** Use `@State` directly on the view that owns the scroll. The 120Hz update rate doesn't tolerate indirection.
- **Don't make the pull threshold too small.** 60–100pt is the standard. Below 60pt, casual scrolls accidentally trigger refresh.
- **Don't forget to reset `pullProgress = 0` after refresh completes.** Otherwise the indicator stays at full progress until the next pull starts.
- **Reduce Motion**: drop the rotating symbol and use a static `ProgressView()` or a fade-pulse when `\.accessibilityReduceMotion` is true.
