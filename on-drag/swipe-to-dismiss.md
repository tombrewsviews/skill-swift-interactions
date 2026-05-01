# Swipe to Dismiss

**Trigger:** "swipe a card off the screen", "swipe to dismiss", "swipe to delete card"

**Use when:** A card-like view should follow the user's horizontal drag, and once threshold is exceeded, animate off-screen and trigger removal. If the threshold isn't reached, the card snaps back.

**Don't use when:** You want the system list-row swipe-to-delete (use `.swipeActions { Button(...) }` instead). This recipe is for full-card swipe like Tinder, notification cards, or dismissable banners.

## APIs used

- `DragGesture` (iOS 13+)
- `@GestureState` for transient drag offset
- `.sensoryFeedback(_:trigger:)` (iOS 17+)
- `.transition(_:)` for the off-screen exit

## Complete code

```swift
import SwiftUI

struct SwipeToDismissExample: View {
    @State private var cards: [Card] = [
        Card(title: "First", color: .indigo),
        Card(title: "Second", color: .purple),
        Card(title: "Third", color: .pink),
    ]

    var body: some View {
        ZStack {
            ForEach(cards) { card in
                SwipeableCard(card: card) { dismissedCard in
                    cards.removeAll { $0.id == dismissedCard.id }
                }
            }
            if cards.isEmpty {
                Text("All done").font(.title2.bold()).foregroundStyle(.secondary)
            }
        }
        .padding()
    }
}

private struct Card: Identifiable, Equatable {
    let id = UUID()
    let title: String
    let color: Color
}

private struct SwipeableCard: View {
    let card: Card
    let onDismiss: (Card) -> Void

    @GestureState private var dragOffset: CGSize = .zero
    @State private var dismissed = false
    @State private var dragHaptic = 0

    private let dismissThreshold: CGFloat = 120

    var body: some View {
        RoundedRectangle(cornerRadius: 28)
            .fill(card.color.gradient)
            .frame(maxWidth: 320, maxHeight: 440)
            .overlay {
                Text(card.title)
                    .font(.system(size: 64, weight: .black))
                    .foregroundStyle(.white)
            }
            .shadow(color: .black.opacity(0.2), radius: 20, y: 8)
            .offset(x: dragOffset.width, y: dragOffset.height * 0.3)
            .rotationEffect(.degrees(Double(dragOffset.width / 20)))
            .opacity(dismissed ? 0 : 1)
            .gesture(
                DragGesture()
                    .updating($dragOffset) { value, state, _ in
                        state = value.translation
                    }
                    .onEnded { value in
                        let predicted = value.predictedEndTranslation.width
                        if abs(predicted) > dismissThreshold {
                            dismissOff(direction: predicted > 0 ? .right : .left)
                        }
                    }
            )
            .sensoryFeedback(.impact(weight: .light), trigger: dismissed)
            .animation(.spring(response: 0.35, dampingFraction: 0.75), value: dragOffset)
    }

    private enum Direction { case left, right }

    private func dismissOff(direction: Direction) {
        withAnimation(.easeOut(duration: 0.3)) {
            dismissed = true
        }
        Task {
            try? await Task.sleep(for: .milliseconds(320))
            onDismiss(card)
        }
    }
}
```

## How it works

- `@GestureState private var dragOffset: CGSize` is the key trick: gesture state automatically resets to its initial value when the gesture ends. So if the user drags partway and releases, `dragOffset` snaps back to `.zero` and the spring animation slides the card home — no manual reset code needed.
- The card responds to drag by:
  - `.offset(x: dragOffset.width, y: dragOffset.height * 0.3)` — full horizontal follow, partial vertical (so it feels like a card on a table, not a free-floating object)
  - `.rotationEffect(.degrees(Double(dragOffset.width / 20)))` — tilts proportionally to drag distance, like a real card
- We use `value.predictedEndTranslation.width` for the dismiss check, not `value.translation`. The predicted translation accounts for *velocity* — a fast flick dismisses even if the actual drag distance was small. This is what makes swipe-to-dismiss feel responsive.
- When dismissing, we set `dismissed = true` (animates opacity to 0) and after the animation completes (320ms), call `onDismiss` to remove from the data source.
- `.animation(.spring(...), value: dragOffset)` ensures the snap-back when the gesture ends without dismissal.

## Common variations

- **Swipe down to dismiss** (sheet-style) — change the threshold check to `value.predictedEndTranslation.height > dismissThreshold` and remove the rotation. Use `dragOffset.height` for the offset.
- **Swipe in any direction** — track the absolute distance: `if abs(predicted.width) > threshold || abs(predicted.height) > threshold`. Adjust offset to follow both axes equally.
- **No rotation (simpler)** — remove `.rotationEffect(...)`. Card slides flat. Use for notifications.
- **Stack of cards** (Tinder-style) — render multiple cards in the ZStack, scale and offset the back ones slightly:
  ```swift
  ForEach(Array(cards.enumerated()), id: \.element.id) { index, card in
      SwipeableCard(card: card) { dismissed in ... }
          .scaleEffect(1 - Double(index) * 0.04)
          .offset(y: Double(index) * 8)
          .zIndex(Double(cards.count - index))
  }
  ```
- **Different threshold per direction** — separate `leftThreshold` and `rightThreshold` constants. Common in onboarding cards where one direction has more meaning than the other.
- **Color/icon hint as user drags** — add an overlay that fades in based on drag distance:
  ```swift
  .overlay(alignment: .leading) {
      if dragOffset.width < -20 {
          Image(systemName: "trash.fill").foregroundStyle(.red).padding()
              .opacity(min(1, abs(dragOffset.width) / dismissThreshold))
      }
  }
  ```

## Pitfalls

- **Don't use `@State` for the drag offset.** It won't auto-reset when the gesture ends. `@GestureState` is the correct primitive.
- **Don't use `value.translation` for the dismiss check.** A user can flick quickly with a tiny drag — `predictedEndTranslation` accounts for velocity and matches user intent.
- **Don't trigger removal in `.onEnded` directly.** The card needs to animate off-screen first; if you remove from the data source immediately, the animation cuts off.
- **Don't put the card inside a `List`.** `List` consumes drag gestures for its own row swipe behavior. Use `ScrollView` + `LazyVStack` or a plain `ZStack`.
- **Don't make the threshold too low.** Below 80pt, accidental drags trigger dismissal. 100–150pt is the sweet spot.
- **Rotation tied to drag distance can look weird if the divisor is too small.** Test on device — 20–30 is the typical sweet spot.
- **Reduce Motion**: skip the rotation and the partial-vertical offset under `\.accessibilityReduceMotion`. Keep the linear horizontal follow and the dismiss fade.
