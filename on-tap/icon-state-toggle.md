# Icon State Toggle (SF Symbols)

**Trigger:** "heart fills in when tapped", "bookmark toggle animation", "play pause icon morph", "follow button checkmark animation", "icon animates on toggle"

**Use when:** An SF Symbol icon should animate when its state toggles — heart/bookmark/star (fill), play/pause (replace), follow/following (checkmark draw-on).

**Don't use when:** You need a custom (non-SF Symbol) icon. SF Symbol effects don't apply to arbitrary images.

## APIs used

- SF Symbols (always)
- `.symbolEffect(_:options:value:)` (iOS 17+, expanded in 26)
- `.symbolRenderingMode(.hierarchical)` or `.palette` for color
- `.contentTransition(.symbolEffect(.replace))` (iOS 17+)
- `.sensoryFeedback(_:trigger:)` (iOS 17+)

## Complete code

```swift
import SwiftUI

struct IconStateToggleExamples: View {
    @State private var liked = false
    @State private var bookmarked = false
    @State private var isPlaying = false
    @State private var following = false

    var body: some View {
        HStack(spacing: 28) {
            // 1. Heart — fill toggle with bounce
            Button {
                liked.toggle()
            } label: {
                Image(systemName: liked ? "heart.fill" : "heart")
                    .font(.title)
                    .foregroundStyle(liked ? .red : .secondary)
                    .contentTransition(.symbolEffect(.replace))
                    .symbolEffect(.bounce, value: liked)
            }
            .sensoryFeedback(liked ? .impact(weight: .medium) : .impact(weight: .light), trigger: liked)

            // 2. Bookmark — replace with downward whole-symbol motion
            Button {
                bookmarked.toggle()
            } label: {
                Image(systemName: bookmarked ? "bookmark.fill" : "bookmark")
                    .font(.title)
                    .foregroundStyle(bookmarked ? .orange : .secondary)
                    .contentTransition(.symbolEffect(.replace.downUp.byLayer))
            }

            // 3. Play / pause — clean replace
            Button {
                isPlaying.toggle()
            } label: {
                Image(systemName: isPlaying ? "pause.fill" : "play.fill")
                    .font(.title)
                    .contentTransition(.symbolEffect(.replace))
            }

            // 4. Follow — draw-on checkmark when activating
            Button {
                following.toggle()
            } label: {
                if following {
                    Label("Following", systemImage: "checkmark")
                        .symbolEffect(.drawOn.individually, options: .nonRepeating, value: following)
                        .padding(.horizontal, 12).padding(.vertical, 8)
                        .background(.tertiary, in: .capsule)
                } else {
                    Label("Follow", systemImage: "plus")
                        .padding(.horizontal, 12).padding(.vertical, 8)
                        .background(.tint, in: .capsule)
                        .foregroundStyle(.white)
                }
            }
            .contentTransition(.opacity)
        }
        .padding()
    }
}
```

## How it works

There are three distinct iOS 26 SF Symbol animation primitives, and picking the right one matters:

- **`.contentTransition(.symbolEffect(.replace))`** — for swapping between two different symbols (heart vs heart.fill, play vs pause, bookmark vs bookmark.fill). The system morphs intelligently.
- **`.symbolEffect(.bounce, value:)`** — adds a bounce animation when `value` changes. Stacks ON TOP of the replace transition. Use to add emphasis to important toggles (likes, favorites).
- **`.symbolEffect(.drawOn, options:, value:)`** — for icons that should *draw themselves on* (checkmarks, send arrows). The strokes draw progressively. iOS 26 made this much smoother with the `.individually` option which draws each glyph layer separately.

The `.replace` variants:
- `.replace` — default, smart morph
- `.replace.upUp` — both icons move upward (old up out, new up in)
- `.replace.downUp` — old goes down, new comes up (good for bookmarks "saving down")
- `.replace.offUp` / `.replace.offUp.byLayer` — different layer-based variants for multi-color symbols

For **the haptic**, fire a `.medium` weight when activating a positive state, `.light` when deactivating. Match the haptic to the visual weight of the change.

## Common variations

- **Heart with bigger bounce** — `.symbolEffect(.bounce.up.byLayer, value: liked)`. Bouncier and animates by symbol layer.
- **Pulse instead of bounce** — `.symbolEffect(.pulse.wholeSymbol, value: liked)`. Subtle ongoing breathe; better for "alert" icons.
- **Star with rotation** — combine: `.symbolEffect(.bounce, value: starred)` AND `.rotationEffect(.degrees(starred ? 360 : 0)).animation(.spring(response: 0.5, dampingFraction: 0.7), value: starred)`.
- **Send arrow that flies away** — `Image(systemName: "paperplane.fill").offset(x: sent ? 100 : 0).opacity(sent ? 0 : 1).animation(.easeIn(duration: 0.4), value: sent)`.
- **Follow that doesn't change shape** (just fills) — replace the conditional Label with one fixed icon and toggle `.foregroundStyle` only:
  ```swift
  Image(systemName: "person.fill.checkmark")
      .foregroundStyle(following ? .blue : .secondary)
      .symbolEffect(.bounce, value: following)
  ```

## Pitfalls

- **Don't use `.transition(.scale)` on SF Symbols.** It looks coarse and ignores the symbol's internal structure. `.contentTransition(.symbolEffect(.replace))` is what you want.
- **Don't put `.symbolEffect(.bounce)` on a static icon expecting it to bounce when tapped.** It needs a `value:` to change. Without `value:`, it does nothing (or for `.bounce.value(.always)` it bounces continuously, which is rarely what you want).
- **Don't combine `.symbolEffect(.replace)` and `.symbolEffect(.bounce)` with conflicting `value:` parameters.** They run in parallel; ensure both observe the same state.
- **Don't use `.drawOn` for symbols that have no clear stroke order.** Icons like `.heart.fill` don't draw on cleanly — they look weird. `.drawOn` is for line-based glyphs (checkmark, arrows, scribbles).
- **Don't change icon color via `.animation(...)` on `foregroundStyle`.** The transition modifier handles cross-fade; an explicit color animation can fight with it.
- **Reduce Motion**: SF Symbol effects mostly respect Reduce Motion automatically. The `.bounce` and `.pulse` are softened by the system. You don't usually need to gate manually.
