# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project Overview

**ideBox** is a local-first iOS app for capturing ideas the moment they occur. Open the app → type a title (and optional description) → save in seconds. Ideas are organized with **categories**, found again with **instant search**, and edited in place. All data lives on the device in **SwiftData** — no account, no backend, no third-party SDKs.

Full scope, screens and phases: [.claude/docs/project/PRODUCT-SPEC.md](.claude/docs/project/PRODUCT-SPEC.md).

**Status:** Phases 1–3 implemented (MVP, widgets/intents/Spotlight/export, Foundation Models suggestions, reminders, rich text, iCloud-ready). Targets: `ideBox`, `ideBoxWidgets` (extension), `ideBoxTests`, `ideBoxUITests`; shared sources in `ideBoxShared/`. Signing team + iCloud container must be configured for device builds.

## Working Agreement

- The user writes Turkish → **reply in Turkish**. Code, identifiers, comments, commit messages and docs are **English**.
- Plan before coding non-trivial work; ask when the spec is ambiguous instead of guessing scope.
- Report results honestly: if a build or test fails, say so with the output.
- Keep docs in sync: a spec or architecture change updates the matching file in `.claude/docs/project/` in the same change.

## Tech Stack

| | |
|---|---|
| Toolchain | **Xcode 27.0**, **Swift 6.4** (Swift 6 language mode, complete strict concurrency) |
| Platform | iOS **27.0+** (iPhone first; iPhone apps are resizable on iOS 27 — layout by size class) |
| UI | SwiftUI, Liquid Glass (system), SF Symbols |
| Architecture | MVVM · `@Observable` ViewModels · protocol-based DI · repository layer |
| Persistence | SwiftData (versioned schema, `@ModelActor` repositories), UserDefaults for small settings |
| Concurrency | async/await, actors; app target uses default **MainActor** isolation + Approachable Concurrency |
| Tests | Swift Testing (unit), XCTest (UI/performance only) |
| Localization | String Catalog — English (source) + Turkish |
| Dependencies | **None.** Apple frameworks only. Local Swift package `IdeaBoxCore` for Domain + Persistence |

## Build & Test

```bash
# Build
xcodebuild -project ideBox.xcodeproj -scheme ideBox -destination 'platform=iOS Simulator,name=iPhone 18 Pro' build

# All tests
xcodebuild -project ideBox.xcodeproj -scheme ideBox -destination 'platform=iOS Simulator,name=iPhone 18 Pro' test

# Unit tests only / UI tests only
xcodebuild ... -only-testing:ideBoxTests test
xcodebuild ... -only-testing:ideBoxUITests test

# Core package tests (Domain + Persistence)
swift test --package-path Packages/IdeaBoxCore
```

Simulator: **iPhone 18 Pro (iOS 27.0)** is installed locally. If missing: `xcrun simctl list devices available`.

## Architecture (summary — details in ARCHITECTURE.md)

```
Views ─▶ ViewModels ─▶ Domain protocols ─▶ SwiftData repositories ─▶ ModelContainer
(SwiftUI)  (@Observable)  (IdeaBoxCore)      (@ModelActor, IdeaBoxCore)
```

- **Views** declare UI and forward user intents. No business logic, no persistence calls.
- **ViewModels**: `@Observable @MainActor final class XViewModel`, Foundation + IdeaBoxCore only (**never `import SwiftUI`**), dependencies are protocols injected through `init`.
- **Domain** (`IdeaBoxCore/Domain`): Sendable value types — `Idea`, `IdeaSummary`, `IdeaDraft`, `IdeaCategory`, `IdeaQuery`, `AppError` — and protocols `IdeaRepositoryProtocol`, `CategoryRepositoryProtocol`, `SettingsStoreProtocol`, `ClockProtocol`.
- **Persistence** (`IdeaBoxCore/Persistence`): `SchemaV1` `@Model` classes (`IdeaRecord`, `CategoryRecord`), `IdeaBoxMigrationPlan`, `PersistenceController`, `SwiftDataIdeaRepository` / `SwiftDataCategoryRepository` (`@ModelActor`). `@Model` types never leave this layer.
- **DI**: `AppEnvironment` (`@Observable @MainActor`) built once in `IdeaBoxApp` (`.live()`, `.preview()`), injected with `.environment(...)`. No singletons.
- **Navigation**: one `NavigationStack(path: $router.path)` with `AppRoute`; sheets via `Router.presentedSheet: SheetRoute?`.
- **Errors**: repositories throw `AppError` → ViewModel sets `alert: AlertItem?` → View shows `.alert(item:)`.

```
ideBox/App · Navigation · Features/{IdeaList, QuickCapture, IdeaDetail, Categories, Settings} · DesignSystem · Shared · Resources
Packages/IdeaBoxCore/Sources/IdeaBoxCore/{Domain, Persistence} · Tests
ideBoxTests (ViewModels + Mocks) · ideBoxUITests
```

## Non-Negotiable Rules

### Swift
- `let` over `var`; `private` by default; `final` classes; value types unless identity is needed.
- No force unwrap, `try!`, `as!` outside tests. `guard` for early exits.
- `async throws` over `Result`/completion handlers.
- Never `DispatchQueue`, `Timer.scheduledTimer`, `Thread.sleep` — use `Task.sleep(for:)` (via injected clock), `.task(id:)`, `TimelineView`, `AsyncStream`.
- Check cancellation in loops. Handle every error thrown inside `Task {}`.
- Heavy work off the main actor: `@ModelActor` repositories or `@concurrent` functions.
- Logging with `os.Logger` only — no `print` in committed code.
- Don't name a type `Category` (collides with the ObjC runtime) — use `IdeaCategory`.

### SwiftUI (iOS 27)
- `@Observable` + `@State`/`@Bindable`/`@Environment` only — never `ObservableObject`, `@Published`, `@StateObject`, `@ObservedObject`, `@EnvironmentObject`.
- `@State` is a macro on iOS 27: **never** combine a default value with an `init` assignment (TN3211). Initialize ViewModels with `_viewModel = State(initialValue:)`.
- Short `body`; extract subviews; no `AnyView`; no `Task {}` inside `body`/`onAppear` → use `.task {}` / `.task(id:)`.
- Item-based `.alert(item:)` / `.confirmationDialog(_:item:)`; `ContentUnavailableView` for empty states.
- `#Preview` only (PreviewProvider is deprecated), always with in-memory data.
- Modern modifiers: `.foregroundStyle`, `.clipShape(.rect(cornerRadius:))`, `.sensoryFeedback`; no `NavigationView`, `.foregroundColor`, `.cornerRadius`.
- No UIKit in views unless bridging is unavoidable (and then isolated in `Shared/`).

### SwiftData
- Access only through repositories. ViewModels never see `ModelContext`, `@Model`, `#Predicate`.
- Every schema change ⇒ new `VersionedSchema` + migration stage. Never edit a shipped schema.
- CloudKit-ready model: defaults on every property, optional relationships, **no `@Attribute(.unique)`** (enforce uniqueness in the repository).
- Explicit `deleteRule` + `inverse` on relationships. Deleting a category nullifies its ideas.
- Search via normalized `searchKey` / `localizedStandardContains`, with `fetchLimit` and pagination (page size 50). Counts with `fetchCount`.

### Design & Motion
- Liquid Glass only on the **control layer** (toolbars, chips, floating buttons, toasts) through `DesignSystem` modifiers (`controlGlass`, `selectedGlass`, `panelGlass`) and `.buttonStyle(.glass / .glassProminent)`. Never on list rows/content. No `#available` fallbacks (iOS 27 target).
- Animations only via `Motion` tokens (`standard`, `snappy`, `emphasis`, `gentle`), triggered with `withAnimation` or `.animation(_, value:)`; always honor Reduce Motion.
- Haptics with `.sensoryFeedback(_:trigger:)`.
- Spacing/radius/colors from tokens; system text styles only (Dynamic Type up to AX5).

### Localization & Accessibility
- No hardcoded user-facing strings. Every string goes into `Localizable.xcstrings` with **en + tr**. Dotted keys (`capture.save`). Plurals/variables via catalog variations.
- Dates/numbers via `FormatStyle`. Search must be case- and diacritic-insensitive (Turkish "İ/ı" included).
- VoiceOver labels on icon-only controls, combined row elements, custom actions for swipe actions, 44 pt targets.

### Testing
- Unit tests: **Swift Testing** only (`import Testing`, `@Suite`, `@Test`, `#expect`, `#require`). UI/perf tests: XCTest. Don't mix in one file.
- ViewModels → mock repositories + `TestClock`. Repositories → real SwiftData in-memory container.
- Every ViewModel intent and repository method: at least one success and one failure test.
- UI tests launch with `-uiTesting` (in-memory store + fixtures).

### Naming
- Files = primary type name (PascalCase). `XView`, `XViewModel`, `XRepository`, `XRepositoryProtocol`, `XRecord` (`@Model`).
- Constants/tokens: `static let` inside an `enum` namespace.

## Product Rules (quick reference)

- Capture: title required (trimmed), description optional, category optional (0 or 1). Save ≤ 3 s from launch; capture sheet opens on launch when "Open in capture mode" is on.
- Detail edits auto-save (debounce 500 ms); `updatedAt` changes only on real content changes.
- List: pinned first, then by sort (updated / created / title). Archive hides ideas from the main list.
- Delete is undoable for 4 s.
- Categories: name (unique, case-insensitive) + SF Symbol + palette color + manual order; defaults seeded once (localized).

## Reference Docs

| File | Content |
|---|---|
| `.claude/docs/README.md` | Index of everything below |
| `.claude/docs/project/PRODUCT-SPEC.md` | Features, screens, domain, phases, NFRs |
| `.claude/docs/project/ARCHITECTURE.md` | Structure, DI, ViewModels, navigation, errors, testing, previews |
| `.claude/docs/project/DATA-PERSISTENCE.md` | SwiftData schema, migrations, repositories, search, settings |
| `.claude/docs/project/DESIGN-SYSTEM.md` | Liquid Glass, toolbars, tokens, components, accessibility |
| `.claude/docs/project/ANIMATION.md` | Motion tokens, key animations, haptics |
| `.claude/docs/project/PERFORMANCE.md` | Fetching, rendering, Instruments, ship checklist |
| `.claude/docs/apple/IOS27-UPDATES.md` | iOS 27 / Xcode 27 / Swift 6.4 deltas — overrides older Apple docs |
| `.claude/docs/apple/*.md` | Apple framework guides (Liquid Glass, toolbars, SwiftData, concurrency, App Intents, widgets, Foundation Models, …) |
| `.claude/skills/swiftui-engineering/SKILL.md` | Engineering skill (patterns + done checklist) |
| `.claude/commands/implement-feature.md` | `/implement-feature` workflow |
| `.claude/commands/swift-review.md` | `/swift-review` checklist |

Consult the relevant doc before implementing — they contain the full patterns and code examples.
