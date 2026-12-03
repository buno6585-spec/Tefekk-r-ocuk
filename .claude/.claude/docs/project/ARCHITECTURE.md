# Architecture Reference

ideBox uses **MVVM with protocol-based dependency injection**, a **repository layer over SwiftData**, and **feature-based folders**. Toolchain: Xcode 27, Swift 6.4 (Swift 6 language mode, strict concurrency), deployment target **iOS 27.0**.

## 1. Layers

```
┌──────────────────────────────────────────────────────────┐
│ App target (ideBox) — default actor isolation: MainActor │
│                                                          │
│  Views (SwiftUI)  ──binds──▶  ViewModels (@Observable)   │
│        │                          │ calls protocols      │
│        ▼                          ▼                      │
│  DesignSystem               AppEnvironment (DI container)│
└──────────────────────────────┬───────────────────────────┘
                               │ depends on
┌──────────────────────────────▼───────────────────────────┐
│ Local package IdeaBoxCore — default isolation: nonisolated│
│  Domain:      Idea, IdeaCategory, IdeaDraft, IdeaQuery,  │
│               AppError, repository & service protocols   │
│  Persistence: SchemaV1 (@Model), migrations,             │
│               SwiftData repositories (@ModelActor),      │
│               PersistenceController, SettingsStore       │
└──────────────────────────────────────────────────────────┘
        ▲ also used by: widget extension, App Intents (Phase 2)
```

**Dependency rule:** arrows point inward only. Views know ViewModels; ViewModels know Domain protocols; only Persistence knows SwiftData. Domain imports **Foundation only**.

## 2. Project Structure

```
ideBox/
├── ideBox.xcodeproj
├── ideBox/                              # App target
│   ├── App/
│   │   ├── IdeaBoxApp.swift             # @main, WindowGroup, container + environment
│   │   ├── AppEnvironment.swift         # DI container (@Observable)
│   │   └── RootView.swift               # NavigationStack + route destinations
│   ├── Navigation/
│   │   ├── AppRoute.swift
│   │   └── Router.swift
│   ├── Features/
│   │   ├── IdeaList/                    # IdeaListView, IdeaListViewModel, IdeaRow, CategoryFilterBar
│   │   ├── QuickCapture/                # QuickCaptureView, QuickCaptureViewModel
│   │   ├── IdeaDetail/                  # IdeaDetailView, IdeaDetailViewModel
│   │   ├── Categories/                  # CategoryListView, CategoryEditorView (+ ViewModels)
│   │   └── Settings/                    # SettingsView, SettingsViewModel, ArchiveView
│   ├── DesignSystem/
│   │   ├── Tokens/                      # Spacing, Radius, CategoryColor, Typography
│   │   ├── Motion.swift                 # spring tokens
│   │   ├── Glass+Styles.swift           # semantic glass modifiers
│   │   └── Components/                  # CategoryChip, EmptyStateView, UndoToast, IconButton
│   ├── Shared/                          # Extensions (Date+Format, View+If), AlertItem
│   ├── Resources/
│   │   ├── Localizable.xcstrings        # en (source) + tr
│   │   ├── Assets.xcassets
│   │   └── PrivacyInfo.xcprivacy
│   └── Preview Content/                 # PreviewData, preview container
├── Packages/
│   └── IdeaBoxCore/
│       ├── Package.swift                # swift-tools 6.4, platforms: iOS 27
│       ├── Sources/IdeaBoxCore/
│       │   ├── Domain/                  # Models/, Protocols/, AppError.swift
│       │   └── Persistence/             # Schema/, Migrations/, Repositories/, PersistenceController.swift
│       └── Tests/IdeaBoxCoreTests/      # repository + query + migration tests (Swift Testing)
├── ideBoxTests/                         # ViewModel tests (Swift Testing) + Mocks/
└── ideBoxUITests/                       # XCUITest flows (capture, search, category)
```

- One primary type per file; file name = type name.
- Feature folders contain everything for that feature (View, ViewModel, feature-private subviews).
- Anything used by 2+ features moves to `DesignSystem/` or `Shared/`.

## 3. Concurrency Model

- **App target:** `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, `SWIFT_APPROACHABLE_CONCURRENCY = YES`, Swift 6 language mode. UI types are main-actor by default; we still write `@MainActor` on ViewModels explicitly for readability.
- **IdeaBoxCore:** default `nonisolated`. Domain types are `Sendable` structs/enums. Repositories are `@ModelActor` actors.
- `nonisolated(nonsending)` is the default behaviour for `async` functions (they run on the caller's actor). Mark CPU-heavy work (export, import, large normalization) `@concurrent` so it leaves the main actor.
- Use `withTaskCancellationShield { }` (Swift 6.4) only for must-finish work such as the final save on disappear.
- Swift 6.4 warns when a `Task {}`'s thrown error is silently dropped — always handle errors inside the task.

## 4. Dependency Injection

### 4.1 Container

```swift
import SwiftUI
import IdeaBoxCore

@Observable
@MainActor
final class AppEnvironment {
    let ideaRepository: any IdeaRepositoryProtocol
    let categoryRepository: any CategoryRepositoryProtocol
    let settings: any SettingsStoreProtocol
    let clock: any ClockProtocol

    init(
        ideaRepository: any IdeaRepositoryProtocol,
        categoryRepository: any CategoryRepositoryProtocol,
        settings: any SettingsStoreProtocol,
        clock: any ClockProtocol = SystemClock()
    ) {
        self.ideaRepository = ideaRepository
        self.categoryRepository = categoryRepository
        self.settings = settings
        self.clock = clock
    }

    static func live() throws -> AppEnvironment {
        let container = try PersistenceController.makeContainer()
        return AppEnvironment(
            ideaRepository: SwiftDataIdeaRepository(modelContainer: container),
            categoryRepository: SwiftDataCategoryRepository(modelContainer: container),
            settings: UserDefaultsSettingsStore()
        )
    }

    static func preview() -> AppEnvironment { /* in-memory container + PreviewData seed */ }
}
```

- **No singletons** (`.shared`) for app logic. Everything is created in `AppEnvironment.live()` and passed down.
- Inject into the view tree with `.environment(appEnvironment)`; read with `@Environment(AppEnvironment.self)`.
- ViewModels get **only the protocols they need** through `init` — never the whole `AppEnvironment`.

### 4.2 App entry

```swift
@main
struct IdeaBoxApp: App {
    @State private var environment: Result<AppEnvironment, any Error> = Result { try AppEnvironment.live() }

    var body: some Scene {
        WindowGroup {
            switch environment {
            case .success(let env):
                RootView().environment(env)
            case .failure(let error):
                StoreErrorView(error: error)
            }
        }
    }
}
```

> iOS 27: `@State` is a macro and initializes lazily once per view lifetime. **Never give a `@State` property a default value *and* assign it in `init`** — that is now a compile error (TN3211). Pick one.

### 4.3 Creating ViewModels in Views

```swift
struct IdeaDetailView: View {
    @State private var viewModel: IdeaDetailViewModel

    init(ideaID: UUID, ideaRepository: any IdeaRepositoryProtocol, categoryRepository: any CategoryRepositoryProtocol) {
        _viewModel = State(initialValue: IdeaDetailViewModel(
            ideaID: ideaID,
            ideaRepository: ideaRepository,
            categoryRepository: categoryRepository
        ))
    }

    var body: some View {
        IdeaDetailContent(viewModel: viewModel)
            .task { await viewModel.load() }
    }
}
```

The destination builder in `RootView` reads `AppEnvironment` once and passes the protocols into the screen's `init`. Child views receive the ViewModel (`let viewModel: X` or `@Bindable var viewModel: X` when they need bindings).

## 5. ViewModel Pattern

```swift
import Foundation
import IdeaBoxCore

@Observable
@MainActor
final class QuickCaptureViewModel {
    // MARK: - State
    var draft = IdeaDraft()
    var categories: [IdeaCategory] = []
    private(set) var isSaving = false
    private(set) var savedCount = 0          // haptic trigger
    var alert: AlertItem?

    // MARK: - Derived
    var canSave: Bool { draft.isValid && !isSaving }
    var hasUnsavedChanges: Bool { !draft.title.isEmpty || !draft.body.isEmpty }

    // MARK: - Dependencies
    private let ideaRepository: any IdeaRepositoryProtocol
    private let categoryRepository: any CategoryRepositoryProtocol
    private let settings: any SettingsStoreProtocol

    init(
        ideaRepository: any IdeaRepositoryProtocol,
        categoryRepository: any CategoryRepositoryProtocol,
        settings: any SettingsStoreProtocol
    ) {
        self.ideaRepository = ideaRepository
        self.categoryRepository = categoryRepository
        self.settings = settings
        self.draft.categoryID = settings.lastUsedCategoryID ?? settings.defaultCategoryID
    }

    // MARK: - Intents
    func load() async {
        do { categories = try await categoryRepository.categories() }
        catch { alert = AlertItem(error) }
    }

    /// Returns true when the sheet should dismiss.
    func save() async -> Bool {
        guard canSave else { return false }
        isSaving = true
        defer { isSaving = false }
        do {
            try await ideaRepository.create(draft)
            settings.lastUsedCategoryID = draft.categoryID
            savedCount += 1
            draft = IdeaDraft(categoryID: draft.categoryID)
            return true
        } catch {
            alert = AlertItem(error)
            return false
        }
    }
}
```

### Rules
- `@Observable @MainActor final class`, file `SomethingViewModel.swift`, **no `import SwiftUI`** (Foundation + IdeaBoxCore only). No `Color`, `Image`, `LocalizedStringKey` in ViewModels — expose tokens/enums, map in the View.
- State is `var` (observable) or `private(set) var`; dependencies are `private let`.
- Public methods are **intents** named after user actions (`save()`, `togglePin(_:)`, `select(_:)`, `search(_:)`), `async` when they touch repositories.
- ViewModels never navigate directly; they expose state (`isCapturing`, `deletedIdea`) or return results, and the View/Router reacts.
- Group with `// MARK: - State / Derived / Dependencies / Intents / Private`.
- Debounce/timing via injected `ClockProtocol` (`Task.sleep(for:clock:)`) so tests run instantly.

### Live updates in list ViewModels
```swift
func observeChanges() async {
    for await _ in ideaRepository.changes() {
        await reloadCurrentPage()
    }
}
// View: .task { await viewModel.observeChanges() }   — cancelled automatically on disappear
```

## 6. Navigation

```swift
enum AppRoute: Hashable {
    case ideaDetail(id: UUID)
    case categories
    case categoryEditor(id: UUID?)   // nil = new
    case settings
    case archive
}

@Observable
@MainActor
final class Router {
    var path: [AppRoute] = []
    var presentedSheet: SheetRoute?

    func push(_ route: AppRoute) { path.append(route) }
    func pop() { _ = path.popLast() }
    func popToRoot() { path.removeAll() }
    func present(_ sheet: SheetRoute) { presentedSheet = sheet }
    func dismissSheet() { presentedSheet = nil }
}

enum SheetRoute: Identifiable, Hashable {
    case quickCapture
    case categoryPicker(selected: UUID?)
    var id: Self { self }
}
```

```swift
struct RootView: View {
    @Environment(AppEnvironment.self) private var env
    @State private var router = Router()

    var body: some View {
        NavigationStack(path: $router.path) {
            IdeaListView(ideaRepository: env.ideaRepository, categoryRepository: env.categoryRepository, clock: env.clock)
                .navigationDestination(for: AppRoute.self, destination: destination)
        }
        .sheet(item: $router.presentedSheet, content: sheet)
        .environment(router)
    }

    @ContentBuilder
    private func destination(_ route: AppRoute) -> some View {
        switch route {
        case .ideaDetail(let id): IdeaDetailView(ideaID: id, ideaRepository: env.ideaRepository, categoryRepository: env.categoryRepository)
        case .categories: CategoryListView(categoryRepository: env.categoryRepository)
        case .categoryEditor(let id): CategoryEditorView(categoryID: id, categoryRepository: env.categoryRepository)
        case .settings: SettingsView(settings: env.settings, categoryRepository: env.categoryRepository)
        case .archive: ArchiveView(ideaRepository: env.ideaRepository)
        }
    }
}
```

- Single `NavigationStack` (iPhone). iOS 27 iPhone apps are **resizable** — lay out by size class / available width, never by device idiom. A `NavigationSplitView` for regular width is a Phase 2 consideration.
- Deep links / App Intents map to `AppRoute` / `SheetRoute` through `Router.handle(_ url: URL)` (one place).

## 7. Error Handling

```swift
// IdeaBoxCore/Domain/AppError.swift
public enum AppError: Error, Equatable, Sendable {
    case notFound
    case emptyTitle
    case duplicateCategoryName(String)
    case persistence(String)      // underlying description, for logs
    case storeUnavailable
}
```

- Repositories throw `AppError` only (wrap SwiftData/Foundation errors).
- The app target maps `AppError` to localized UI text in **one** place:

```swift
struct AlertItem: Identifiable, Hashable {
    let id = UUID()
    let title: LocalizedStringResource
    let message: LocalizedStringResource

    init(_ error: any Error) {
        switch error as? AppError {
        case .notFound?:                    (title, message) = ("error.title", "error.notFound")
        case .duplicateCategoryName(let n)?: (title, message) = ("error.title", "error.duplicateCategory \(n)")
        case .emptyTitle?:                  (title, message) = ("error.title", "error.emptyTitle")
        default:                            (title, message) = ("error.title", "error.generic")
        }
    }
}
```

- Views present with the iOS 27 item-based API: `.alert(item: $viewModel.alert) { item in ... }` / `.confirmationDialog(_:item:)`.
- Non-fatal failures (e.g. auto-save retry) are logged with `os.Logger` (subsystem = bundle id, category = feature), never `print`.

## 8. Testing

| Layer | Framework | How |
|---|---|---|
| IdeaBoxCore repositories, queries, migrations | Swift Testing | Real SwiftData, **in-memory** container |
| ViewModels | Swift Testing | **Mock** repositories + `TestClock` |
| Primary flows (capture, search, edit, category) | XCUITest | Launch arg `-uiTesting` → in-memory store with fixtures |
| Performance | XCTest metrics | Launch arg `-seedIdeas 10000` |

- Xcode 27: Swift Testing ↔ XCTest interop is on; new projects use **Complete** interop mode. Still: unit tests are written with Swift Testing only (`import Testing`, `@Test`, `#expect`, `#require`, `@Suite`, parameterized `arguments:`); XCTest only for UI/perf tests. Use `Test.cancel()` instead of `XCTSkip`.
- Mocks live in `ideBoxTests/Mocks/` and conform to the Domain protocols:

```swift
actor MockIdeaRepository: IdeaRepositoryProtocol {
    var stored: [Idea] = []
    var errorToThrow: AppError?
    private(set) var createCallCount = 0

    func create(_ draft: IdeaDraft) async throws -> Idea {
        if let errorToThrow { throw errorToThrow }
        createCallCount += 1
        let idea = Idea(id: UUID(), title: draft.trimmedTitle, body: draft.body, categoryID: draft.categoryID,
                        isPinned: false, isArchived: false, createdAt: .now, updatedAt: .now)
        stored.append(idea)
        return idea
    }
    // ... other requirements
}
```

```swift
import Testing
@testable import ideBox
import IdeaBoxCore

@MainActor
@Suite("QuickCaptureViewModel")
struct QuickCaptureViewModelTests {
    @Test func saveIsDisabledForWhitespaceTitle() {
        let vm = QuickCaptureViewModel.make()
        vm.draft.title = "   "
        #expect(vm.canSave == false)
    }

    @Test func saveCreatesIdeaAndResetsDraft() async {
        let repo = MockIdeaRepository()
        let vm = QuickCaptureViewModel.make(ideaRepository: repo)
        vm.draft.title = "Uygulama fikri"

        let dismissed = await vm.save()

        #expect(dismissed)
        #expect(await repo.createCallCount == 1)
        #expect(vm.draft.title.isEmpty)
        #expect(vm.savedCount == 1)
    }

    @Test func saveFailureShowsAlertAndKeepsDraft() async {
        let repo = MockIdeaRepository(); await repo.fail(with: .persistence("disk full"))
        let vm = QuickCaptureViewModel.make(ideaRepository: repo)
        vm.draft.title = "Fikir"

        #expect(await vm.save() == false)
        #expect(vm.alert != nil)
        #expect(vm.draft.title == "Fikir")
    }
}
```

- Test names describe behaviour. One behaviour per test. No sleeping in tests — use `TestClock`.
- Coverage expectation: every ViewModel intent and every repository method has at least one success and one failure test.

## 9. Previews

- `#Preview` only (`PreviewProvider` is deprecated in the iOS 27 SDK).
- Previews use `AppEnvironment.preview()` (in-memory store seeded from `PreviewData`) — never the real store.
- Provide previews for: empty state, populated list, long titles, AX5 Dynamic Type, dark mode, Turkish locale.

```swift
#Preview("Populated") {
    @Previewable @State var env = AppEnvironment.preview()
    RootView().environment(env)
}
```

## 10. System integrations (Phase 2–3)

```
ideBox/Services/   RichTextCoding · SpotlightIndexing (+ SpotlightIndexingIdeaRepository decorator)
                   ReminderScheduling (+ NotificationRouter) · IdeaSuggesting (Foundation Models) · WidgetReloading
ideBox/Intents/    IdeaEntity (IndexedEntity) · IdeaEntityQuery · Create/New/Open/Search intents · IdeaBoxShortcuts
ideBoxShared/      compiled into app + widget: CategoryColor, Spacing, Radius, DeepLink, AppGroup/WidgetKinds
ideBoxWidgets/     RecentIdeasWidget (small/medium/large) · NewIdeaControl (Control Center) · WidgetIdeaStore
```

- **Deep links** (`idebox://new`, `idebox://idea/<uuid>`, `idebox://search?q=`) → `DeepLink` → `Router.handle(_:)` — the one place links become navigation. Out-of-view sources (App Intents, notification taps) post to `DeepLinkCenter`; `RootView` consumes it (`onChange(initial: true)`) and handles `onOpenURL`.
- **App Intents** get dependencies through `AppDependencyManager` (`@AppDependency`), registered in `IdeaBoxApp.init` via `AppEnvironment.activateSystemIntegrations()` — before any intent can run.
- **Spotlight** is a repository *decorator*: ViewModels and intents don't know about indexing; a full re-index runs when `SpotlightIndex.version` changes.
- **Long-lived work** (`runBackgroundServices`: seeding, re-index, history bridge, widget reloads) runs in `RootView`'s `.task` with a discarding task group, so it is cancelled with the scene.
- **Concurrency gotchas (default MainActor target):** protocols for services must be declared `nonisolated protocol`, or they silently become `@MainActor`. Types using property wrappers (`@Parameter`, `@AppDependency`) can't be `nonisolated struct` — leave intents/queries main-actor (the default).
