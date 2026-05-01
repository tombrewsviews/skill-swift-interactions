# Text Field Focus Glow

**Trigger:** "text field glows when focused", "input border animates on focus", "form field highlight on focus"

**Use when:** A text field should animate its border, background, or shadow when it gains focus, and animate back when it loses focus.

**Don't use when:** The default system `.textFieldStyle(.roundedBorder)` is fine. Use this for custom-styled forms where the focus state needs visible attention.

## APIs used

- `@FocusState` — the canonical iOS 15+ way to track focus
- `.focused(_:)` — binds a field to the focus state
- `Animation.spring` — drives the visual change

## Complete code

```swift
import SwiftUI

struct TextFieldFocusGlow: View {
    @State private var email = ""
    @State private var password = ""
    @FocusState private var focusedField: Field?

    private enum Field: Hashable {
        case email, password
    }

    var body: some View {
        VStack(spacing: 16) {
            CustomTextField(
                title: "Email",
                text: $email,
                isFocused: focusedField == .email
            )
            .focused($focusedField, equals: .email)
            .textContentType(.emailAddress)
            .keyboardType(.emailAddress)

            CustomTextField(
                title: "Password",
                text: $password,
                isFocused: focusedField == .password,
                isSecure: true
            )
            .focused($focusedField, equals: .password)
            .textContentType(.password)

            Button("Sign In") {
                focusedField = nil    // dismiss keyboard on tap
            }
            .buttonStyle(.borderedProminent)
            .controlSize(.large)
            .padding(.top, 8)
        }
        .padding()
    }
}

private struct CustomTextField: View {
    let title: String
    @Binding var text: String
    var isFocused: Bool
    var isSecure: Bool = false

    var body: some View {
        VStack(alignment: .leading, spacing: 6) {
            Text(title)
                .font(.caption.weight(.semibold))
                .foregroundStyle(isFocused ? .tint : .secondary)
                .scaleEffect(isFocused ? 1.0 : 0.95, anchor: .leading)

            Group {
                if isSecure {
                    SecureField("", text: $text)
                } else {
                    TextField("", text: $text)
                }
            }
            .font(.body)
            .padding(14)
            .background(.background.secondary, in: .rect(cornerRadius: 12))
            .overlay {
                RoundedRectangle(cornerRadius: 12)
                    .strokeBorder(
                        isFocused ? AnyShapeStyle(.tint) : AnyShapeStyle(.secondary.opacity(0.3)),
                        lineWidth: isFocused ? 2 : 1
                    )
            }
            .shadow(
                color: isFocused ? .tint.opacity(0.25) : .clear,
                radius: isFocused ? 12 : 0,
                y: isFocused ? 4 : 0
            )
        }
        .animation(.spring(response: 0.35, dampingFraction: 0.85), value: isFocused)
    }
}
```

## How it works

- `@FocusState private var focusedField: Field?` — the canonical pattern for tracking which field has focus across multiple inputs. Setting `focusedField = nil` dismisses the keyboard.
- `.focused($focusedField, equals: .email)` binds the field to a specific case. Multiple fields can share the same `@FocusState` enum.
- The `CustomTextField` accepts `isFocused: Bool` and uses it to drive several simultaneous changes:
  - Label color shifts from secondary → tint
  - Label scales up slightly (95% → 100%) — subtle but noticeable
  - Border color and width animate (1pt secondary → 2pt tint)
  - Shadow appears (transparent → tint glow with 12pt radius)
- A single `.animation(.spring(response: 0.35, dampingFraction: 0.85), value: isFocused)` drives all of them in unison. The 0.35 response feels responsive without being abrupt.
- `Button("Sign In") { focusedField = nil }` dismisses the keyboard on submit — important UX, easy to forget.

## Common variations

- **Inline floating label** (label moves into the field when empty, lifts up when focused/non-empty):
  ```swift
  ZStack(alignment: .leading) {
      Text(title)
          .font(text.isEmpty ? .body : .caption)
          .foregroundStyle(isFocused ? .tint : .secondary)
          .offset(y: text.isEmpty ? 0 : -22)
      TextField("", text: $text)
  }
  .animation(.spring(response: 0.3, dampingFraction: 0.85), value: text.isEmpty)
  ```
- **No glow shadow** (more subtle, just border) — drop the `.shadow(...)` block. Keeps the border-only treatment.
- **Heavier glow** (login screen hero) — change shadow `radius` to `20` and `color` opacity to `0.4`.
- **Error state** — add an `error: Bool` parameter; when true, set border and label to `.red` and shake briefly:
  ```swift
  .modifier(ShakeEffect(shakes: error ? 3 : 0))
  ```
- **Focus a specific field on appear** — `.task { focusedField = .email }`.
- **Tab through fields** — `.onSubmit { focusedField = .password }` on the email field, `.onSubmit { /* submit form */ }` on the password.

## Pitfalls

- **Don't track focus with `@State var isFocused: Bool`.** It won't be the source of truth; `@FocusState` is what the system uses for keyboard dismissal, accessibility focus, etc.
- **Don't omit `.focused(_:equals:)`.** Without it, your focus state isn't bound to the field — the keyboard appears, but `focusedField` won't update.
- **Don't put `.animation()` without `value:` on the field container.** It would animate text changes too, which would lag every keystroke.
- **`AnyShapeStyle` wrapper on `.strokeBorder`** is required for conditional ShapeStyles in iOS 17+. Without it, you'll hit type-mismatch errors when one branch returns `Color` and another returns `Material`.
- **Don't shadow on every keystroke.** The shadow's `radius` is recomputed and re-rasterized when it changes; if a child view (like an autocompletion overlay) causes the field to redraw frequently, performance suffers. Set the shadow on the field's container, not on a per-keystroke-changing element.
- **Don't put a glow shadow inside a `ScrollView`'s clipped region.** The shadow gets clipped — looks like a hard border. Shadow needs to extend beyond the parent's bounds; ensure the parent doesn't clip.
- **Reduce Motion**: keep the color/border changes (those are non-physical), drop the scale on the label and the soft shadow appearance under `\.accessibilityReduceMotion`.
