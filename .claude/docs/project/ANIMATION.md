# Animation & Haptics

Motion in ideBox should feel **fast and calm**: capturing an idea is a quick act, so animations confirm, never delay. Nothing the user waits for may be blocked by an animation.

## 1. Spring Tokens

Define once in `DesignSystem/Motion.swift` and use **only** these — no ad-hoc curves.

```swift
enum Motion {
    /// Standard interaction: toggles, cards, row changes
    static let standard = Animation.spring(duration: 0.45, bounce: 0.2)
    /// Snappy feedback: chip selection, small state flips, button press
    static let snappy   = Animation.snappy(duration: 0.3)
    /// Emphasis: first idea saved, empty → content
    static let emphasis = Animation.spring(duration: 0.55, bounce: 0.3)
    /// Ambient: background/decorative only
    static let gentle   = Animation.smooth(duration: 0.9)
}
```

- Use `withAnimation(Motion.standard) { ... }` on the **state change**, or `.animation(Motion.snappy, value: x)` scoped to one value.
- Never `.animation(.default)` / `.animation(_:)` without `value:`.

## 2. Reduce Motion

Every non-essential animation must respect Reduce Motion. Use the helper instead of checking at each call site:

```swift
extension Animation {
    /// Returns nil (no animation) when Reduce Motion is on.
    @MainActor
    static func adaptive(_ animation: Animation, reduceMotion: Bool) -> Animation? {
        reduceMotion ? nil : animation
    }
}

// In a View
@Environment(\.accessibilityReduceMotion) private var reduceMotion

withAnimation(.adaptive(Motion.standard, reduceMotion: reduceMotion)) {
    viewModel.togglePin(idea)
}
```

With Reduce Motion: replace moves/scales with opacity cross-fades; no bounce.

## 3. Key Animations

### 3.1 New idea appears in the list
The sheet dismisses, the list scrolls to top, the new row slides in. `List` animates inserts automatically when the change happens inside `withAnimation`; SwiftData `@Query`-driven changes animate with `@Query(animation:)`.

The list is driven by the ViewModel (no `@Query`, see DATA-PERSISTENCE §1): `IdeaListContent` uses `.animation(.adaptive(Motion.standard, reduceMotion:), value: viewModel.ideas)` so inserts/removals animate.

### 3.2 Category filter chips (morphing selection)
Use a Liquid Glass container so the selected chip morphs between positions.

```swift
@Namespace private var chipNamespace

GlassEffectContainer(spacing: 8) {
    ScrollView(.horizontal) {
        HStack(spacing: 8) {
            ForEach(viewModel.filters) { filter in
                CategoryChip(filter: filter, isSelected: filter == viewModel.selectedFilter)
                    .glassEffect(
                        filter == viewModel.selectedFilter ? .regular.tint(filter.tint).interactive() : .regular.interactive(),
                        in: .capsule
                    )
                    .glassEffectID(filter.id, in: chipNamespace)
                    .onTapGesture {
                        withAnimation(Motion.snappy) { viewModel.select(filter) }
                    }
            }
        }
        .padding(.horizontal, 16)
    }
    .scrollIndicators(.hidden)
}
.sensoryFeedback(.selection, trigger: viewModel.selectedFilter)
```

> Glass usage rules and the design-system wrappers live in [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md). Glass is for the **navigation/control layer** (chips, toolbars, floating buttons) — never for list rows/content.

### 3.3 Quick capture sheet
- System sheet presentation (Liquid Glass background on partial detents is automatic — don't set `presentationBackground`).
- `.presentationDetents([.medium, .large])`, keyboard focus on appear via `@FocusState` in `.task` / `.onAppear` (no artificial delay).
- Save button enabled state animates with `.animation(Motion.snappy, value: viewModel.canSave)`.

### 3.4 Toolbar "New Idea" button → sheet morph (zoom transition)
```swift
@Namespace private var captureNamespace

// Source
Button("new_idea", systemImage: "plus") { viewModel.startCapture() }
    .matchedTransitionSource(id: "capture", in: captureNamespace)

// Destination
.sheet(isPresented: $viewModel.isCapturing) {
    QuickCaptureView(...)
        .navigationTransition(.zoom(sourceID: "capture", in: captureNamespace))
}
```

### 3.5 Pin / Unpin
Row moves to the pinned section inside `withAnimation(Motion.standard)`; the pin symbol uses `.contentTransition(.symbolEffect(.replace))`.

### 3.6 Delete with Undo
Row removal animates; a glass toast slides up from the bottom (`.transition(.move(edge: .bottom).combined(with: .opacity))`) and auto-hides after 4 s using `Task.sleep` inside `.task(id:)` — never `DispatchQueue.asyncAfter` or `Timer`.

### 3.7 Counters & dates
Numeric badges (idea counts per category): `.contentTransition(.numericText(value: Double(count)))`.

### 3.8 Empty → content
`ContentUnavailableView` fades out, list fades in with `Motion.emphasis` — only on the very first idea.

## 4. Haptics — use `.sensoryFeedback`, not UIKit generators

SwiftUI's `.sensoryFeedback(_:trigger:)` is declarative, testable and needs no UIKit import.

| Interaction | Feedback |
|---|---|
| Idea saved | `.success` |
| Category chip / sort change | `.selection` |
| Pin / unpin, archive | `.impact(weight: .light)` |
| Delete | `.impact(weight: .medium)` |
| Validation error | `.error` — not used in the MVP: Save (and ⌘↩) is disabled while the title is empty |
| Drag reorder categories | `.alignment` on drop |

```swift
.sensoryFeedback(.success, trigger: viewModel.savedIdeaCount)
.sensoryFeedback(.selection, trigger: viewModel.selectedFilter)
```

Triggers are ViewModel state (an incrementing counter or the changed value) — never trigger haptics from `body` evaluation.

## 5. Anti-Patterns

- ❌ `.animation(.default)` or `.animation()` without `value:` on a parent view
- ❌ `DispatchQueue.main.asyncAfter` / `Timer` for sequencing — use `Task.sleep(for:)` in `.task`
- ❌ Animating `@State` in `onAppear` without `withAnimation`
- ❌ `matchedGeometryEffect`/`glassEffectID` without a `@Namespace`
- ❌ Animations that delay keyboard focus or saving
- ❌ `UIImpactFeedbackGenerator` in views — use `.sensoryFeedback`
- ❌ Ignoring Reduce Motion for moves/scales/bounces
- ❌ Glass on list rows or long content
