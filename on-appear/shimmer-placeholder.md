# Shimmer Placeholder

**Trigger:** "skeleton loading state", "shimmer placeholder while data loads", "loading shimmer animation"

**Use when:** A loading skeleton (gray bars representing not-yet-loaded content) should shimmer with a moving highlight while data is being fetched.

**Don't use when:** You want a plain spinner (`ProgressView()` is fine). Shimmer is for layout-shape loading where the user can see what's coming. Don't use shimmer for backgrounds or any non-loading context.

## APIs used

- `LinearGradient` with animated `phase` offset
- `.mask(_:)` — to confine the shimmer to the placeholder shape
- `PhaseAnimator` (iOS 17+) — for the looping highlight sweep

## Complete code

```swift
import SwiftUI

struct ShimmerPlaceholder: View {
    @State private var isLoading = true

    var body: some View {
        VStack(spacing: 16) {
            if isLoading {
                ForEach(0..<5) { _ in
                    SkeletonRow()
                }
            } else {
                ForEach(0..<5) { i in
                    LoadedRow(index: i)
                        .transition(.opacity.combined(with: .scale(scale: 0.98)))
                }
            }
        }
        .padding()
        .animation(.spring(response: 0.45, dampingFraction: 0.85), value: isLoading)
        .task {
            try? await Task.sleep(for: .seconds(2))
            isLoading = false
        }
    }
}

// MARK: - Skeleton row with shimmer

private struct SkeletonRow: View {
    var body: some View {
        HStack(spacing: 12) {
            Circle().frame(width: 44, height: 44)
            VStack(alignment: .leading, spacing: 8) {
                RoundedRectangle(cornerRadius: 4).frame(height: 14)
                RoundedRectangle(cornerRadius: 4).frame(width: 180, height: 12)
            }
            Spacer()
        }
        .foregroundStyle(.secondary.opacity(0.2))
        .shimmer()
    }
}

// MARK: - The shimmer modifier

extension View {
    func shimmer() -> some View {
        modifier(Shimmer())
    }
}

private struct Shimmer: ViewModifier {
    func body(content: Content) -> some View {
        content
            .overlay {
                GeometryReader { geo in
                    Rectangle()
                        .fill(
                            LinearGradient(
                                colors: [
                                    .white.opacity(0),
                                    .white.opacity(0.55),
                                    .white.opacity(0),
                                ],
                                startPoint: .leading,
                                endPoint: .trailing
                            )
                        )
                        .frame(width: geo.size.width * 0.5)
                        .phaseAnimator([0.0, 1.0]) { layer, phase in
                            layer.offset(x: -geo.size.width * 0.5 + (geo.size.width * 1.5) * phase)
                        } animation: { _ in
                            .linear(duration: 1.4)
                        }
                }
            }
            .mask(content)
            .compositingGroup()
    }
}

private struct LoadedRow: View {
    let index: Int
    var body: some View {
        HStack(spacing: 12) {
            Circle().fill(.tint.gradient).frame(width: 44, height: 44)
            VStack(alignment: .leading, spacing: 4) {
                Text("Loaded item \(index + 1)").font(.headline)
                Text("Loaded subtitle text").font(.subheadline).foregroundStyle(.secondary)
            }
            Spacer()
        }
    }
}
```

## How it works

- The skeleton row is built from neutral gray shapes (`Circle`, `RoundedRectangle`) using `.foregroundStyle(.secondary.opacity(0.2))`.
- The `shimmer()` modifier overlays a moving gradient. The gradient is a horizontal band — transparent on the edges, slightly white in the middle — that sweeps from left to right.
- `PhaseAnimator([0.0, 1.0])` animates the band's `offset` from `-half-width` to `+1.5x-width` over 1.4 seconds, then loops. By cycling `0.0 → 1.0` continuously, the band moves across, off-screen, and resets — producing the characteristic shimmer.
- `.mask(content)` confines the shimmer overlay to the shape of the original content, so the gradient only shows where the skeleton is. Without mask, the shimmer would be a rectangle floating over the row.
- `.compositingGroup()` flattens the layer hierarchy so the mask/overlay composites correctly. Without it, you can get rendering artifacts on the gradient edges.
- When `isLoading` flips to false, the skeleton is replaced with real content via a spring transition. Both the row replacement and the cross-fade are driven by the `.animation()` on the parent VStack — but it's safe here because the only animatable values are insertion/removal of children.

## Common variations

- **Slower shimmer** — change `.linear(duration: 1.4)` to `2.0`. Use for "this might take a while" loading states.
- **Faster, snappier shimmer** — `0.9` seconds. Use for short loads where you don't want shimmer to look slow.
- **Tinted shimmer** (instead of white) — change the gradient colors to `.tint.opacity(0.0)`, `.tint.opacity(0.4)`, `.tint.opacity(0.0)`.
- **Vertical shimmer** — change `startPoint: .leading, endPoint: .trailing` to `.top, .bottom`, and change the offset axis from `x` to `y`.
- **No shimmer, just pulsing skeleton** — replace the shimmer overlay with a phase animator on the skeleton's opacity:
  ```swift
  .phaseAnimator([0.3, 0.6]) { content, opacity in
      content.opacity(opacity)
  } animation: { _ in .easeInOut(duration: 1.0) }
  ```
- **Wider gradient band** — change `frame(width: geo.size.width * 0.5)` to `0.7`. Smoother, less defined sweep.

## Pitfalls

- **Don't shimmer real content while it loads** — only shimmer the skeleton placeholder. Shimmering real text or images is distracting.
- **Don't forget `.compositingGroup()`** — without it, masked gradients can have aliasing artifacts at edges.
- **Don't use a non-linear animation for the shimmer sweep.** The sweep should be uniform (linear); using `.easeInOut` makes the highlight pause at the edges and looks broken.
- **Don't run shimmer continuously after loading completes.** Tear down the `Shimmer()` modifier when done — it consumes a small but constant amount of GPU.
- **Don't shimmer many tiny shapes** — each `mask` adds compositing cost. For a dense list, prefer one shimmer over the whole list (apply `shimmer()` to the parent stack) rather than per-row.
- **`.mask(content)` requires that `content` is a shape or has `.foregroundStyle`** — if `content` is multi-color or has images, masking will produce unexpected results. Skeleton content is intentionally monochrome to avoid this.
- **Reduce Motion**: replace shimmer with a static skeleton (no movement) or a slow opacity pulse:
  ```swift
  if reduceMotion {
      content   // skeleton without shimmer overlay
  } else {
      content.shimmer()
  }
  ```
