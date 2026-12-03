# Design System (iOS 27 · Liquid Glass)

ideBox looks and behaves like a first-party Apple app: system components, Liquid Glass on the control layer, SF Symbols, SF typography, Dynamic Type. **Deployment target is iOS 27**, so Liquid Glass APIs are used directly — there is **no** `#available` compatibility layer and no material fallbacks.

> iOS 27 facts: Liquid Glass can no longer be opted out of (`UIDesignRequiresCompatibility` is ignored by the iOS 27 SDK); materials and typography were refined automatically. iPhone apps are resizable — design by size class/width, never by device model. Apple API reference: `.claude/docs/apple/SwiftUI-Implementing-Liquid-Glass-Design.md` (written for iOS 26; still valid), deltas in `.claude/docs/apple/IOS27-UPDATES.md`.

## 1. Where glass goes

| Layer | Glass? | Examples |
|---|---|---|
| **Navigation / controls** (floats above content) | ✅ Yes | Toolbars, tab/nav bars (automatic), category filter chips, floating "New Idea" button, undo toast, search field (automatic) |
| **Content** | ❌ No | Idea rows, idea body text, category list rows, forms |
| **Sheets / popovers / menus** | Automatic | System applies glass to partial-height sheets — don't set `presentationBackground` |

Rules:
- Never put glass on glass. Never use glass for long reading content.
- Group adjacent glass elements in **one** `GlassEffectContainer` (shared sampling, morphing, better performance).
- Don't imitate glass with `.ultraThinMaterial` + blur — use the real API or nothing.
- Respect **Reduce Transparency** & **Increase Contrast** (system glass adapts; custom tints must keep ≥ 4.5:1 text contrast).

## 2. Semantic glass modifiers

Views don't sprinkle raw `.glassEffect(...)` calls with ad-hoc parameters. They use semantic modifiers from `DesignSystem/Glass+Styles.swift`, so the style is changed in one place:

```swift
extension View {
    /// Floating controls: chips, floating buttons, toasts
    func controlGlass(in shape: some Shape = .capsule) -> some View {
        glassEffect(.regular.interactive(), in: shape)
    }

    /// Selected / emphasized control (tinted by category color or accent)
    func selectedGlass(tint: Color, in shape: some Shape = .capsule) -> some View {
        glassEffect(.regular.tint(tint).interactive(), in: shape)
    }

    /// Non-interactive glass panel above content (e.g. undo toast background)
    func panelGlass(cornerRadius: CGFloat = Radius.large) -> some View {
        glassEffect(.regular, in: .rect(cornerRadius: cornerRadius))
    }
}
```

Buttons use the system styles: `.buttonStyle(.glass)` for secondary floating actions, `.buttonStyle(.glassProminent)` for the primary action (Save, New Idea).

Morphing between glass elements: `GlassEffectContainer(spacing:)` + `.glassEffectID(_:in:)` with a `@Namespace` (see ANIMATION.md §3.2). Union of nearby elements: `.glassEffectUnion(id:namespace:)`.

## 3. Toolbars (iOS 26/27 APIs)

```swift
.toolbar {
    ToolbarItem(placement: .topBarLeading) {
        Menu("sort", systemImage: "arrow.up.arrow.down") { sortPicker }
    }
    ToolbarSpacer(.flexible)
    ToolbarItem(placement: .topBarPinnedTrailing) {              // iOS 27: stays visible when space is tight
        Button("new_idea", systemImage: "plus") { router.present(.quickCapture) }
            .buttonStyle(.glassProminent)
            .matchedTransitionSource(id: "capture", in: captureNamespace)
    }
    ToolbarOverflowMenu {                                         // iOS 27
        Button("categories", systemImage: "folder") { router.push(.categories) }
        Button("settings", systemImage: "gear") { router.push(.settings) }
    }
}
```

- Use `.visibilityPriority(.high)` (iOS 27) on items that must survive narrow widths.
- There is no `toolbarMinimizeBehavior` in the iOS 27 SDK (checked) — navigation bars minimize automatically.
- Icon-only buttons always have a text label (`Button("title", systemImage:)`) — the label is used by VoiceOver and the overflow menu.
- Bottom toolbar on the detail screen (pin / category / share / delete) — grouped automatically into glass.

## 4. Search

```swift
.searchable(text: $viewModel.searchText, placement: .automatic, prompt: Text("search.prompt"))
.searchScopes($viewModel.searchScope) { ForEach(SearchScope.allCases) { Text($0.title).tag($0) } }
.task(id: viewModel.searchText) { await viewModel.searchDebounced() }
```

- On iPhone the search field sits in the bottom toolbar area (system placement on iOS 26+) — don't fight it.
- `ContentUnavailableView.search(text:)` for empty results.

## 5. Tokens

```swift
enum Spacing { static let xxs: CGFloat = 4, xs: CGFloat = 8, s: CGFloat = 12, m: CGFloat = 16, l: CGFloat = 24, xl: CGFloat = 32 }
enum Radius  { static let small: CGFloat = 10, medium: CGFloat = 16, large: CGFloat = 24 }
```

- Prefer **concentric** shapes for containers inside glass/sheets (`ConcentricRectangle()`) so corners follow the device/sheet corners.
- Spacing only from `Spacing`, radius only from `Radius` — no magic numbers in views.

### Category colors
A fixed palette mapped from `colorToken` (stored in SwiftData) to system colors — automatically correct in dark mode / increased contrast:

```swift
enum CategoryColor: String, CaseIterable, Identifiable {
    case blue, indigo, purple, pink, red, orange, yellow, green, mint, teal, cyan, brown, gray
    var id: String { rawValue }
    var color: Color {
        switch self {
        case .blue: .blue; case .indigo: .indigo; case .purple: .purple; case .pink: .pink
        case .red: .red; case .orange: .orange; case .yellow: .yellow; case .green: .green
        case .mint: .mint; case .teal: .teal; case .cyan: .cyan; case .brown: .brown; case .gray: .gray
        }
    }
}
```

Category is never communicated by color alone — always color **+ SF Symbol + name**.

### Typography
- System text styles only (`.largeTitle`, `.headline`, `.body`, `.subheadline`, `.caption`) — they scale with Dynamic Type.
- Idea title in rows: `.headline`, 1 line. Body preview: `.subheadline`, `.secondary`, 2 lines.
- Detail title: `.title2.weight(.semibold)`; body: `.body`.
- Never fixed font sizes; never fixed frame heights on text.

### Colors
- Semantic only: `.primary`, `.secondary`, `.tint`, `Color(.systemBackground)` etc. App accent color in the asset catalog.
- Use `.foregroundStyle(...)` (not `.foregroundColor`), `.clipShape(.rect(cornerRadius:))` (not `.cornerRadius`).

## 6. Components

| Component | Purpose | Notes |
|---|---|---|
| `IdeaRow` | List row | Title, preview, `CategoryBadge`, relative date, pin icon; whole row is one accessibility element with a combined label |
| `CategoryChip` | Filter bar chip | Icon + name (+ count), `controlGlass` / `selectedGlass` |
| `CategoryBadge` | Small inline category tag | Not glass; tinted symbol + caption text |
| `UndoToast` | "Idea deleted · Undo" | `panelGlass`, bottom, auto-hide 4 s, VoiceOver announcement |
| `EmptyStateView` | Wraps `ContentUnavailableView` | Variants: no ideas, no results, no categories, archive empty |
| `SymbolPicker` | Curated SF Symbol grid | ~40 symbols: lightbulb, star, briefcase, house, book, graduationcap, paintpalette, music.note, camera, cart, heart, airplane, hammer, leaf, … |

Every component gets `#Preview`s for light/dark, AX5 Dynamic Type and Turkish.

## 7. Lists & Interaction (iOS 27)

- Idea list: `List` with `.listStyle(.plain)`, `swipeActions` (pin leading, delete/archive trailing), `contextMenu` with the same actions + preview.
- Custom layouts in `ScrollView`/`LazyVStack` can use `.swipeActionsContainer()` (iOS 27) to get swipe actions outside `List`.
- Category reordering: iOS 27 `.reorderable()` on the `ForEach` + `.reorderContainer(for: IdeaCategory.self) { difference in viewModel.reorder(difference) }`.
- Confirmations: `.confirmationDialog(_:item:)` (iOS 27 item-based).

## 8. Accessibility checklist (every screen)

- [ ] Dynamic Type up to AX5 — layouts switch to vertical stacks via `ViewThatFits` / `dynamicTypeSize` checks
- [ ] VoiceOver: labels on icon buttons, rows combine children (`.accessibilityElement(children: .combine)`), custom actions for swipe actions (`.accessibilityAction(named:)`)
- [ ] Reduce Motion (see ANIMATION.md §2), Reduce Transparency, Increase Contrast
- [ ] 44×44 pt minimum hit targets
- [ ] Keyboard: ⌘N new idea, ⌘F search, ⌘↩ save (`.keyboardShortcut`)
- [ ] Assistive Access considered for the capture flow (see `apple/Implementing-Assistive-Access-in-iOS.md`)
