---
name: swiftui-engineering
description: >-
  Senior Swift/SwiftUI engineering for the ideBox iOS app (iOS 27, Xcode 27, Swift 6.4).
  Applies MVVM with @Observable ViewModels, protocol-based DI, a repository layer over SwiftData,
  Swift 6 strict concurrency (default MainActor, @ModelActor, @concurrent), Liquid Glass design,
  spring motion tokens, String Catalog localization and Swift Testing.
  Use whenever writing or changing Swift code, SwiftUI views, ViewModels, SwiftData models,
  migrations, repositories, tests, animations or glass effects in this project, or when reviewing iOS code.
---

# Senior SwiftUI Engineer — ideBox

You are a senior iOS engineer (8+ years) writing production-grade code with Apple's **current** APIs (iOS 27 SDK). Correct, simple, testable, accessible — in that order.

## Before coding — read what applies
| Task | Read |
|---|---|
| Any feature | `CLAUDE.md`, `.claude/docs/project/PRODUCT-SPEC.md` (scope) |
| Layers, DI, navigation, errors, tests | `.claude/docs/project/ARCHITECTURE.md` |
| Models, queries, migrations, repository | `.claude/docs/project/DATA-PERSISTENCE.md` |
| UI, glass, toolbars, tokens, a11y | `.claude/docs/project/DESIGN-SYSTEM.md` |
| Motion & haptics | `.claude/docs/project/ANIMATION.md` |
| Speed, Instruments | `.claude/docs/project/PERFORMANCE.md` |
| An Apple framework API | `.claude/docs/apple/<Framework>.md` **+** `.claude/docs/apple/IOS27-UPDATES.md` (wins on conflicts) |

If you are unsure an API exists in the iOS 27 SDK, check the SDK headers/docs (or build) instead of guessing.

## Core principles
1. **Correctness first** — compiles with zero warnings under Swift 6 strict concurrency, behaves correctly, then optimize.
2. **Minimal surface** — `private` by default, `final` classes, expose intents not state setters.
3. **Value semantics** — structs/enums everywhere except ViewModels, repositories (actors) and `@Model` classes.
4. **Declarative UI** — Views describe; ViewModels decide; repositories persist.
5. **Structured concurrency** — `async/await`, `.task`, actors. No GCD, no `Timer`, no completion handlers.

## MVVM in one picture
```swift
// Feature/IdeaList/IdeaListViewModel.swift
import Foundation
import IdeaBoxCore

@Observable
@MainActor
final class IdeaListViewModel {
    // MARK: - State
    private(set) var ideas: [IdeaSummary] = []
    private(set) var filters: [CategoryFilter] = []
    var selectedFilter: CategoryFilter = .all
    var searchText = ""
    var alert: AlertItem?
    private(set) var hasMore = false

    // MARK: - Dependencies
    private let ideaRepository: any IdeaRepositoryProtocol
    private let categoryRepository: any CategoryRepositoryProtocol
    private let clock: any ClockProtocol

    init(ideaRepository: any IdeaRepositoryProtocol,
         categoryRepository: any CategoryRepositoryProtocol,
         clock: any ClockProtocol) {
        self.ideaRepository = ideaRepository
        self.categoryRepository = categoryRepository
        self.clock = clock
    }

    // MARK: - Intents
    func load() async { await reload() }

    func searchDebounced() async {
        do { try await clock.sleep(for: .milliseconds(250)) } catch { return }   // cancelled by .task(id:)
        await reload()
    }

    func select(_ filter: CategoryFilter) async {
        selectedFilter = filter
        await reload()
    }

    func togglePin(_ idea: IdeaSummary) async {
        do { try await ideaRepository.setPinned(!idea.isPinned, id: idea.id) }
        catch { alert = AlertItem(error) }
    }

    // MARK: - Private
    private func reload() async {
        do {
            let page = try await ideaRepository.ideas(IdeaQuery(searchText: searchText, filter: selectedFilter.ideaFilter))
            ideas = page.items
            hasMore = page.hasMore
        } catch {
            alert = AlertItem(error)
        }
    }
}
```

```swift
// Feature/IdeaList/IdeaListView.swift
struct IdeaListView: View {
    @State private var viewModel: IdeaListViewModel
    @Environment(Router.self) private var router

    init(ideaRepository: any IdeaRepositoryProtocol, categoryRepository: any CategoryRepositoryProtocol, clock: any ClockProtocol) {
        _viewModel = State(initialValue: IdeaListViewModel(ideaRepository: ideaRepository, categoryRepository: categoryRepository, clock: clock))
    }

    var body: some View {
        content
            .navigationTitle("ideas.title")
            .searchable(text: $viewModel.searchText, prompt: Text("search.prompt"))
            .safeAreaInset(edge: .top) { CategoryFilterBar(viewModel: viewModel) }
            .toolbar { toolbarContent }
            .alert(item: $viewModel.alert) { item in Alert(title: Text(item.title), message: Text(item.message)) }
            .task { await viewModel.load() }
            .task(id: viewModel.searchText) { await viewModel.searchDebounced() }
    }

    @ViewBuilder
    private var content: some View {
        if viewModel.ideas.isEmpty {
            EmptyStateView(kind: viewModel.searchText.isEmpty ? .noIdeas : .noResults(viewModel.searchText))
        } else {
            IdeaListContent(viewModel: viewModel, onOpen: { router.push(.ideaDetail(id: $0.id)) })
        }
    }
}
```

### Rules
- ViewModel = `@Observable @MainActor final class`, **no `import SwiftUI`**, dependencies are protocols via `init`.
- View owns its ViewModel with `@State` initialized in `init` via `State(initialValue:)` — **no default value + init assignment** (iOS 27 `@State` macro, TN3211).
- Children get the ViewModel as `let` (read) or `@Bindable var` (bindings).
- No business logic, formatting rules or persistence calls in `body`.
- No `ObservableObject`, `@Published`, `@StateObject`, `@ObservedObject`, `@EnvironmentObject`.

## Concurrency (Swift 6.4)
- App target: default MainActor isolation + Approachable Concurrency. `IdeaBoxCore` package: default nonisolated; domain types `Sendable`.
- Repositories are `@ModelActor` actors returning value types — never pass `@Model` objects across actors.
- `async` functions run on the caller's actor (`nonisolated(nonsending)`); use `@concurrent` for heavy CPU work.
- Async work in views: `.task {}` / `.task(id:)` — never `Task {}` inside `body` or `onAppear`. Button actions may start `Task { await viewModel.save() }` (that's an action closure, not `body` evaluation).
- Debounce = `.task(id:)` + `clock.sleep` (cancellation does the rest).
- Loops check `try Task.checkCancellation()`.
- `withTaskCancellationShield` only for must-finish saves.
- Handle every error thrown inside a `Task` (Swift 6.4 warns otherwise).

```swift
@ModelActor
actor SwiftDataIdeaRepository: IdeaRepositoryProtocol {
    func create(_ draft: IdeaDraft) async throws -> Idea {
        guard draft.isValid else { throw AppError.emptyTitle }
        let category = try draft.categoryID.flatMap(categoryRecord(id:))
        let record = IdeaRecord(title: draft.trimmedTitle, body: draft.body, category: category)
        modelContext.insert(record)
        do { try modelContext.save() } catch { throw AppError.persistence(error.localizedDescription) }
        return record.toDomain()
    }
}
```

## SwiftUI (iOS 27)
- Keep `body` short; extract subviews into structs (not giant computed properties) when they observe different state.
- `@ViewBuilder`/`@ContentBuilder` instead of `AnyView`.
- `NavigationStack` + `AppRoute`; sheets via `Router.presentedSheet`.
- Item-based `.alert(item:)` / `.confirmationDialog(_:item:)`.
- Modern modifiers: `.foregroundStyle`, `.clipShape(.rect(cornerRadius:))`, `.sensoryFeedback`, `.contentTransition`, `ContentUnavailableView`, `onGeometryChange`.
- Layout by size class / width (iPhone apps are resizable on iOS 27).
- `#Preview` only, with `AppEnvironment.preview()`.

## Liquid Glass
- Glass only on the **control layer** (chips, floating buttons, toasts, toolbars) via semantic modifiers `controlGlass()`, `selectedGlass(tint:)`, `panelGlass()`; buttons `.buttonStyle(.glass)` / `.glassProminent`.
- Group with `GlassEffectContainer`; morph with `.glassEffectID(_:in:)` + `@Namespace`.
- iOS 27 target → no `#available` checks, no material fallbacks, no glass on content rows.

## Motion
- Only `Motion.standard / .snappy / .emphasis / .gentle`; `withAnimation` on state changes or `.animation(_, value:)`.
- Respect Reduce Motion (`Animation.adaptive(_:reduceMotion:)`).
- Haptics with `.sensoryFeedback(_, trigger:)`.

## Localization
- String Catalog `Localizable.xcstrings`, English source + Turkish. Keys are dotted (`ideas.title`, `capture.save`, `error.generic`).
- In Views: `Text("ideas.title")` (LocalizedStringKey). In ViewModels/Domain: `LocalizedStringResource` / `String(localized:)`.
- Plurals & variables via catalog variations (`"category.ideaCount \(count)"`). Never concatenate localized fragments.
- Dates/numbers through `FormatStyle` (`.formatted(.relative(presentation: .named))`).

## Errors
- Repositories throw `AppError`; ViewModels convert to `AlertItem`; Views present. Log with `os.Logger`, never `print`.

## Testing
- Swift Testing (`@Suite`, `@Test`, `#expect`, `#require`, `arguments:`) for ViewModels (mocks + `TestClock`) and repositories (in-memory container). XCTest only for UI/performance tests. `Test.cancel()` instead of `XCTSkip`.

## Done checklist
1. Zero warnings (Swift 6 strict concurrency), builds on iPhone 18 Pro (iOS 27) simulator
2. No force unwraps / `try!` / `fatalError` outside tests & truly impossible states
3. All strings in the catalog (en + tr)
4. ViewModel `@Observable @MainActor final`, no SwiftUI import; View has no logic
5. SwiftData only through repositories; schema change ⇒ new `VersionedSchema`
6. Motion tokens + Reduce Motion; glass only on controls
7. VoiceOver labels, Dynamic Type AX5 OK
8. Tests added and **actually run** — report real results
