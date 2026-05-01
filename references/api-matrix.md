# SwiftUI 26 Animation API Matrix

Every API a recipe might reference. Loaded on demand, not eagerly.

## Animation primitives

| API | Signature | Use when |
|---|---|---|
| `.animation(_:value:)` | `.animation(Animation?, value: Equatable)` | Animate a specific modifier when a specific value changes. **Default choice.** |
| `withAnimation(_:_:)` | `withAnimation(.spring) { state = newValue }` | Imperative — animate state mutation at the call site. Use inside button actions, gesture handlers. |
| `Animation.spring(response:dampingFraction:blendDuration:)` | `.spring(response: 0.4, dampingFraction: 0.8)` | Physical motion. Default for position, scale, size. |
| `Animation.bouncy` / `.smooth` / `.snappy` | preset shorthands | Named springs. `.snappy` ≈ `(0.3, 0.85)`, `.bouncy` ≈ `(0.5, 0.65)`, `.smooth` ≈ `(0.6, 1.0)`. |
| `Animation.easeInOut(duration:)` | `.easeInOut(duration: 0.25)` | Non-physical motion only — opacity, color, blur radius. |
| `Animation.interpolatingSpring(stiffness:damping:)` | `(stiffness: 300, damping: 20)` | Drag interactions where you need direct control. Survives interruption better than `.spring`. |

## Scroll-driven

| API | Signature | Use when |
|---|---|---|
| `.scrollTransition(_:axis:transition:)` | `.scrollTransition { content, phase in ... }` | Per-item effects driven by scroll position. Phases: `.topLeading`, `.identity`, `.bottomTrailing`. |
| `ScrollPosition` (`@State`) + `.scrollPosition(_:)` | `@State var pos = ScrollPosition()` | Read/write current scroll offset programmatically. Replaces old `GeometryReader` hacks. |
| `.scrollTargetBehavior(.viewAligned)` | modifier on ScrollView | Snap to item boundaries. Use with `.scrollTargetLayout()` on the inner stack. |
| `.scrollTargetBehavior(.paging)` | modifier on ScrollView | Full-page paging snap. |
| `.containerRelativeFrame(_:count:span:spacing:)` | sizes child relative to scroll container | Carousels, paged horizontal scrolls. |
| `.onScrollGeometryChange(for:of:action:)` | `.onScrollGeometryChange(for: CGFloat.self) { $0.contentOffset.y } action: { old, new in }` | Read scroll offset reactively. |
| `.searchToolbarBehavior(.minimize)` | modifier | Search field collapses to icon while scrolling. |

## Glass / Liquid Glass

| API | Signature | Use when |
|---|---|---|
| `.glassEffect()` | `.glassEffect()` or `.glassEffect(.regular.tint(.blue))` | Apply Liquid Glass material to a shape/view. |
| `GlassEffectContainer` | `GlassEffectContainer { ... }` | Wrap multiple glass views so they morph into each other. **Required for any glass morph.** |
| `.glassEffectID(_:in:)` | `.glassEffectID("id", in: namespace)` | Identify a glass element across state changes for morphing. |
| `.glassEffectUnion(id:namespace:)` | union ID across siblings | Merge multiple glass elements into one shape during transition. |
| `.glassBackgroundEffect()` | modifier | Glass material as a background layer (use sparingly — full-screen glass is rare). |

## Matched geometry / hero

| API | Signature | Use when |
|---|---|---|
| `@Namespace` | `@Namespace private var ns` | Declare a namespace for matched effects. |
| `.matchedGeometryEffect(id:in:properties:)` | `.matchedGeometryEffect(id: "hero", in: ns)` | Animate a view between two locations as if it's the same view. |
| `.matchedTransitionSource(id:in:)` | source side of zoom transition | Sets origin for `.navigationTransition(.zoom(...))`. |
| `.navigationTransition(.zoom(sourceID:in:))` | destination side | Zoom-from-source push transition. |

## Phase / keyframe

| API | Signature | Use when |
|---|---|---|
| `PhaseAnimator` | `PhaseAnimator([Phase.a, .b, .c]) { content, phase in }` | Looping multi-phase animation (e.g., pulse, breathe). |
| `.phaseAnimator(_:trigger:content:)` | trigger-driven phase animation | One-shot phase animation triggered by a value change. |
| `KeyframeAnimator` | declarative timeline of keyframes | Complex multi-property timelines (e.g., bounce-then-rotate-then-fade). |
| `Keyframes { LinearKeyframe(...); SpringKeyframe(...); CubicKeyframe(...) }` | inside KeyframeAnimator | Mix curve types per segment. |

## Custom drawing animation

| API | Signature | Use when |
|---|---|---|
| `@Animatable` macro (iOS 26+) | `@Animatable struct MyShape: Shape { var t: Double; ... }` | Auto-synthesize `Animatable` conformance for a shape with multiple animatable properties. Replaces hand-written `AnimatablePair`. |
| `Animatable` protocol | `var animatableData: AnimatableData` | Manual conformance when `@Animatable` doesn't fit. |

## Gesture

| API | Signature | Use when |
|---|---|---|
| `DragGesture(minimumDistance:coordinateSpace:)` | inside `.gesture()` | Drag tracking. Combine with `@GestureState` for transient values. |
| `@GestureState` | `@GestureState var drag: CGSize = .zero` | Auto-resets when gesture ends — better than `@State` for transient drag offsets. |
| `.simultaneousGesture(_:)` | adds gesture without overriding child | Hover/long-press combos. |
| `.sensoryFeedback(_:trigger:)` | `.sensoryFeedback(.impact, trigger: didTap)` | Haptic feedback tied to a value change. iOS 17+. |

## Visibility / appear

| API | Signature | Use when |
|---|---|---|
| `.transition(_:)` | `.transition(.scale.combined(with: .opacity))` | Insertion/removal animation when a view enters/leaves the hierarchy. |
| `.symbolEffect(_:options:value:)` | `.symbolEffect(.bounce, value: count)` | SF Symbol motion (bounce, pulse, scale, replace, draw-on). |
| `.contentTransition(_:)` | `.contentTransition(.numericText())` | Animate text/numeric content changes (rolling counter). |
| `.onAppear { }` / `.onDisappear { }` | lifecycle | Trigger animations on view lifecycle. |
| `.task { }` / `.task(id:) { }` | async lifecycle | Sequenced delayed animations. Cancel-aware. |

## Toolbar / chrome

| API | Signature | Use when |
|---|---|---|
| `.toolbar { ToolbarItem; ToolbarSpacer() }` | new in iOS 26 | `ToolbarSpacer` finally exists — proper spacing. |
| `.toolbarBackground(_:for:)` | bar background control | Set glass/material/visibility per bar. |
| `.tabViewBottomAccessory { }` | ABOVE tab bar | Persistent mini-player accessory. |
| `Tab(role: .search)` | inside TabView | Floating search tab that morphs to a search field. |

## Reduce Motion

| API | Signature | Use when |
|---|---|---|
| `@Environment(\.accessibilityReduceMotion)` | `var reduceMotion: Bool` | Branch animation behavior. Replace large motion with cross-fades. |
