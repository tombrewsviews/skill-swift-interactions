# Interactive Bottom Sheet

**Trigger:** "draggable bottom sheet", "sheet that follows my finger", "interactive bottom sheet with detents", "sheet with rubber band at limits"

**Use when:** A bottom sheet should follow the user's drag and resist with rubber-banding past its limits, snapping to one of several detents on release.

**Don't use when:** The standard `.sheet(isPresented:) { ... }` with `.presentationDetents([.medium, .large])` is enough — the system handles the drag interaction perfectly. Use this recipe only when you need full visual control of the sheet (e.g., custom backdrop blur, custom corner radius animation, content that responds to sheet position).

## APIs used

- `.sheet(isPresented:)` + `.presentationDetents` (iOS 16+) — the simple built-in approach
- `DragGesture` + `@GestureState` — for fully custom sheets
- `Animation.interpolatingSpring` — better than `.spring` for drag interactions

## Complete code — built-in (preferred)

```swift
import SwiftUI

struct BuiltInInteractiveSheet: View {
    @State private var showSheet = false

    var body: some View {
        Button("Show sheet") { showSheet = true }
            .sheet(isPresented: $showSheet) {
                SheetContent()
                    .presentationDetents([.height(200), .medium, .large])
                    .presentationDragIndicator(.visible)
                    .presentationBackgroundInteraction(.enabled(upThrough: .medium))
                    .presentationCornerRadius(28)
            }
    }
}

private struct SheetContent: View {
    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 16) {
                Text("Details").font(.title.bold())
                ForEach(0..<20) { i in Text("Row \(i)").padding(.vertical, 8) }
            }.padding()
        }
    }
}
```

That's it. The system handles drag, detent snapping, and rubber-banding. **Use this version unless you need fully custom visuals.**

## Complete code — custom interactive sheet

```swift
import SwiftUI

struct CustomInteractiveSheet: View {
    @State private var sheetState: SheetDetent = .closed
    @GestureState private var dragOffset: CGFloat = 0

    var body: some View {
        ZStack {
            // Background content
            Color(.systemBackground).ignoresSafeArea()
            VStack {
                Text("Tap below to open").padding()
                Button("Open sheet") { sheetState = .medium }
                    .buttonStyle(.borderedProminent)
                Spacer()
            }

            // The custom sheet
            GeometryReader { geo in
                let height = geo.size.height
                let resting = sheetState.height(in: height)
                let dragged = resting + dragOffset

                VStack(spacing: 0) {
                    Capsule()
                        .fill(.secondary)
                        .frame(width: 40, height: 5)
                        .padding(.vertical, 12)
                    SheetContents()
                }
                .frame(maxWidth: .infinity)
                .frame(height: height)
                .background(.background, in: .rect(cornerRadius: 28))
                .shadow(color: .black.opacity(0.15), radius: 20, y: -4)
                .offset(y: clampedOffset(dragged: dragged, height: height))
                .gesture(
                    DragGesture()
                        .updating($dragOffset) { value, state, _ in
                            state = value.translation.height
                        }
                        .onEnded { value in
                            handleDragEnd(translation: value.translation.height, predicted: value.predictedEndTranslation.height, height: height)
                        }
                )
                .animation(.interpolatingSpring(stiffness: 280, damping: 28), value: sheetState)
            }
            .ignoresSafeArea()
        }
    }

    private func clampedOffset(dragged: CGFloat, height: CGFloat) -> CGFloat {
        // Rubber-band when above the topmost detent (small height = sheet pulled higher than allowed)
        let minHeight = SheetDetent.large.height(in: height)
        let maxHeight = SheetDetent.closed.height(in: height)

        if dragged < minHeight {
            let overshoot = minHeight - dragged
            return minHeight - rubberBand(overshoot)
        }
        if dragged > maxHeight {
            let overshoot = dragged - maxHeight
            return maxHeight + rubberBand(overshoot)
        }
        return dragged
    }

    private func rubberBand(_ delta: CGFloat) -> CGFloat {
        // Standard rubber-banding curve: resistance increases as you pull further
        let constant: CGFloat = 0.55
        return (1 - 1 / ((delta * constant / 200) + 1)) * 200
    }

    private func handleDragEnd(translation: CGFloat, predicted: CGFloat, height: CGFloat) {
        let currentHeight = sheetState.height(in: height) + predicted
        // Snap to nearest detent based on predicted final position (accounts for velocity)
        let candidates: [SheetDetent] = [.large, .medium, .closed]
        let nearest = candidates.min { abs($0.height(in: height) - currentHeight) < abs($1.height(in: height) - currentHeight) }!
        sheetState = nearest
    }
}

private enum SheetDetent {
    case closed, medium, large

    func height(in totalHeight: CGFloat) -> CGFloat {
        switch self {
        case .closed: return totalHeight - 40    // peek
        case .medium: return totalHeight * 0.5
        case .large: return totalHeight * 0.1    // 90% of screen
        }
    }
}

private struct SheetContents: View {
    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 14) {
                Text("Custom Sheet").font(.title.bold())
                ForEach(0..<20) { i in Text("Row \(i)").padding(.vertical, 8) }
            }.padding()
        }
    }
}
```

## How it works

**Built-in version:**
- `.presentationDetents([.height(200), .medium, .large])` defines snap points. The system handles the drag.
- `.presentationDragIndicator(.visible)` shows the grabber handle.
- `.presentationBackgroundInteraction(.enabled(upThrough: .medium))` lets the user interact with content behind the sheet up through `.medium` detent.
- `.presentationCornerRadius(28)` rounds the sheet's corners.

**Custom version:**
- `@GestureState dragOffset` auto-resets when the gesture ends — same trick as `swipe-to-dismiss.md`. The visible offset is `resting + dragOffset`.
- We *clamp* the visible offset using a rubber-band function: when the user drags past a detent boundary, the visible motion is reduced so it feels like elastic resistance. The rubber-band formula `1 - 1/((x*c/200)+1) * 200` is the same curve UIKit uses internally.
- On drag end, we use `value.predictedEndTranslation` (velocity-aware) to predict where the sheet would land. We snap to the nearest detent.
- `.interpolatingSpring(stiffness: 280, damping: 28)` is the right animation for drag interactions — unlike `.spring`, it survives interruption (re-grabbing during the snap animation feels right).

## Common variations

- **Two detents only** — change `candidates: [SheetDetent] = [.medium, .closed]`. Sheet has only two snap points.
- **Continuous drag without snap** — drop the `handleDragEnd` snap logic; just save the current dragged offset to `sheetState` as a continuous value. Sheet stops wherever the user releases.
- **Backdrop fade based on sheet position** — add a `Color.black.opacity(...)` behind the sheet whose opacity depends on how far the sheet is pulled up. Compute from the offset.
- **Different content per detent** — use `sheetState` to switch content: at `.closed`, show only a peek; at `.medium`, show summary; at `.large`, show full details.
- **Sheet that snaps to where you released** (no rubber-banding into a fixed set) — replace the snap logic with `sheetState = .custom(currentHeight)`.

## Pitfalls

- **Use the built-in version unless you have a specific reason not to.** The custom version is ~80 lines vs ~5 and handles more edge cases.
- **Don't use `.spring` instead of `.interpolatingSpring`.** A regular spring doesn't handle gesture interruption well — re-grabbing the sheet mid-snap feels janky.
- **Don't omit the rubber-banding.** Without it, dragging past a limit either feels broken (sheet stops dead) or gives unlimited free motion. Rubber-banding signals "this is the limit" tactilely.
- **Don't compute detent positions in `body`** — make them functions of total height so they adapt to device size. The recipe does this with `height(in:)`.
- **Don't track sheet state in two places.** `sheetState` (the resting position) and `dragOffset` (the transient drag) are the only two state values you need.
- **The custom sheet doesn't get system-provided gestures** like swipe-to-dismiss-the-back-stack from a navigation push behind it. If your design depends on that, use the built-in `.sheet`.
- **Reduce Motion**: under `\.accessibilityReduceMotion`, replace the spring with `.easeOut(duration: 0.25)` and skip the rubber-band overshoot during snap.
