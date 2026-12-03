# Data & Persistence (SwiftData)

ideBox is **local-first**: the on-device SwiftData store is the single source of truth. No backend. The model is designed so iCloud sync (SwiftData + CloudKit) can be switched on later without a destructive migration.

## 1. Layering

```
Views ──▶ ViewModels ──▶ Repository protocols (Domain) ──▶ SwiftData repositories (Persistence) ──▶ ModelContainer
           (value types)        IdeaRepositoryProtocol            SwiftDataIdeaRepository
                                CategoryRepositoryProtocol        SwiftDataCategoryRepository
```

- **`@Model` classes live only in `Persistence/`.** Everything above the repository works with **Sendable value types** (`Idea`, `IdeaCategory`, `IdeaSummary`, `IdeaDraft`).
- ViewModels never see `ModelContext`, `@Model`, `FetchDescriptor` or `#Predicate`.
- Why: testable ViewModels (mock repositories, no container), Sendable data across actors, freedom to change storage without touching UI.
- **Location:** Domain + Persistence live in the local Swift package `IdeaBoxCore` (see ARCHITECTURE.md §2) so the app, widget extension and App Intents share one implementation. The package keeps Swift's default `nonisolated` actor isolation (the app target uses `MainActor` by default) — otherwise value types would be inferred `@MainActor` and couldn't be used from the `@ModelActor` repository.
- Exception (allowed, explicit): none in the MVP. If a screen ever needs `@Query` for raw performance, document the reason in the file header.

> Naming: don't name a type `Category` — it collides with the Objective-C runtime `Category` typedef. Use `IdeaCategory` (domain) / `CategoryRecord` (model).

## 2. Schema v1

```swift
import Foundation
import SwiftData

enum SchemaV1: VersionedSchema {
    static let versionIdentifier = Schema.Version(1, 0, 0)
    static var models: [any PersistentModel.Type] { [IdeaRecord.self, CategoryRecord.self] }

    @Model
    final class IdeaRecord {
        #Index<IdeaRecord>([\.updatedAt], [\.createdAt], [\.isArchived, \.pinRank, \.updatedAt], [\.searchKey])

        // CloudKit-compatible: every stored property has a default, no @Attribute(.unique)
        var id: UUID = UUID()
        var title: String = ""
        var body: String = ""
        var bodyPreview: String = ""      // first ~200 chars, for list rows
        var searchKey: String = ""        // normalized title + body for fast search
        var createdAt: Date = Date.now
        var updatedAt: Date = Date.now
        var pinRank: Int = 0              // 1 = pinned, 0 = not (Bool isn't sortable in SortDescriptor)
        var isArchived: Bool = false

        @Relationship(deleteRule: .nullify, inverse: \CategoryRecord.ideas)
        var category: CategoryRecord?

        init(id: UUID = UUID(), title: String, body: String, category: CategoryRecord?, now: Date = .now) {
            self.id = id
            self.title = title
            self.body = body
            self.category = category
            self.createdAt = now
            self.updatedAt = now
            refreshDerivedFields()
        }

        func refreshDerivedFields() {
            bodyPreview = String(body.prefix(200))
            searchKey = SearchNormalizer.normalize(title + " " + body)
        }
    }

    @Model
    final class CategoryRecord {
        #Index<CategoryRecord>([\.sortOrder], [\.normalizedName])

        var id: UUID = UUID()
        var name: String = ""
        var normalizedName: String = ""   // uniqueness check (case/diacritic-insensitive)
        var symbolName: String = "lightbulb"
        var colorToken: String = "blue"   // maps to DesignSystem.CategoryColor
        var sortOrder: Int = 0
        var createdAt: Date = Date.now

        // CloudKit requires to-many relationships to be optional
        @Relationship(deleteRule: .nullify)
        var ideas: [IdeaRecord]? = []

        init(name: String, symbolName: String, colorToken: String, sortOrder: Int) {
            self.name = name
            self.normalizedName = SearchNormalizer.normalize(name)
            self.symbolName = symbolName
            self.colorToken = colorToken
            self.sortOrder = sortOrder
        }
    }
}

// Current-version aliases used by the rest of Persistence/
typealias IdeaRecord = SchemaV1.IdeaRecord
typealias CategoryRecord = SchemaV1.CategoryRecord
```

```swift
enum SearchNormalizer {
    /// Case-, diacritic- and width-insensitive key. "İstanbul Fikri" → "istanbul fikri"
    static func normalize(_ text: String) -> String {
        text.replacing("ı", with: "i").replacing("İ", with: "i")
            .folding(options: [.caseInsensitive, .diacriticInsensitive, .widthInsensitive], locale: nil)
            .trimmingCharacters(in: .whitespacesAndNewlines)
    }
}
```

> **Decision / Why:** fold with a fixed `nil` locale and map `ı`/`İ` → `i` first. With `locale: .current` a Turkish device lowercases `I` to `ı`, so stored keys would depend on the device region and "ISTANBUL" would not match "istanbul" (`ı` is a letter, not a diacritic).

```swift
```

### Rules
- **Every** stored property has a default value; relationships are optional; no `@Attribute(.unique)` → keeps CloudKit sync possible. Uniqueness (category name) is enforced by the repository.
- Explicit `deleteRule` + `inverse` on every relationship.
- Derived fields (`bodyPreview`, `searchKey`, `normalizedName`) are updated **only** in one place (`refreshDerivedFields()` / repository) on every write.
- `updatedAt` changes only when `title`, `body` or `category` actually change.

## 3. Migrations

- The app ships with `SchemaV1` and a `SchemaMigrationPlan` from day one, even with a single stage list.
- **Never edit a shipped schema.** Add `SchemaV2` (copy models, change), then a `MigrationStage.lightweight` (rename via `@Attribute(originalName:)`, new defaulted properties) or `.custom` (data transformation).

```swift
enum IdeaBoxMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] { [SchemaV1.self] }
    static var stages: [MigrationStage] { [] }
}
```

- Migration tests: create a store file with V(n-1) fixtures in a temp directory, open it with the new container, assert data.

## 4. ModelContainer Setup

```swift
enum PersistenceController {
    static func makeContainer(inMemory: Bool = false) throws -> ModelContainer {
        let schema = Schema(versionedSchema: SchemaV1.self)
        let configuration = ModelConfiguration(
            "ideBox",
            schema: schema,
            isStoredInMemoryOnly: inMemory,
            groupContainer: .none,         // Phase 2: .identifier(AppGroup.identifier), shared with widgets/intents
            cloudKitDatabase: .none                                            // flip to .automatic for iCloud (Phase 3)
        )
        return try ModelContainer(for: schema, migrationPlan: IdeaBoxMigrationPlan.self, configurations: [configuration])
    }
}
```

- Created **once** in `AppEnvironment`; the same factory is used by the widget extension and App Intents (App Group store).
- Container creation failure is fatal for the app's purpose → show a dedicated `StoreErrorView` (with "Export raw store" support info), never `fatalError` silently in production.
- Tests and previews use `makeContainer(inMemory: true)`.
- Previews, UI tests (`-uiTesting`, `-uiTestingEmpty`, `-uiTestingCaptureOnLaunch`) and profiling (`-seedIdeas N`) use `makeContainer(inMemory:fixture:)` with a `StoreFixture` (value types only), so the app never touches `@Model` types. Launch arguments are DEBUG-only (`LaunchOptions`).

## 5. Repository Contracts (Domain)

```swift
protocol IdeaRepositoryProtocol: Sendable {
    func ideas(_ query: IdeaQuery) async throws -> Page<IdeaSummary>
    func idea(id: UUID) async throws -> Idea
    @discardableResult func create(_ draft: IdeaDraft) async throws -> Idea
    func update(_ idea: Idea) async throws
    func setPinned(_ pinned: Bool, id: UUID) async throws
    func setArchived(_ archived: Bool, id: UUID) async throws
    func delete(id: UUID) async throws
    func restore(_ idea: Idea) async throws            // undo delete
    func count(_ filter: IdeaFilter) async throws -> Int
    func changes() -> AsyncStream<Void>                 // emits after any save (incl. widgets/intents)
}

protocol CategoryRepositoryProtocol: Sendable {
    func categories() async throws -> [IdeaCategory]   // sorted by sortOrder
    @discardableResult func create(name: String, symbolName: String, colorToken: String) async throws -> IdeaCategory
    func update(_ category: IdeaCategory) async throws  // throws .duplicateCategoryName
    func reorder(_ ids: [UUID]) async throws
    func delete(id: UUID) async throws                  // ideas become uncategorized
    func category(id: UUID) async throws -> IdeaCategory
    /// Inserts the (app-localized) seeds only when the store has no categories. The app guards it
    /// with the `hasSeededDefaults` setting so deleted defaults never come back.
    @discardableResult func seedDefaultsIfNeeded(_ seeds: [CategorySeed]) async throws -> Bool
}

struct IdeaQuery: Sendable, Hashable {
    var searchText: String = ""
    var filter: IdeaFilter = .all
    var sort: IdeaSort = .updatedDescending
    var archived = false        // false = main list, true = archive only
    var limit = 50
    var offset = 0
}

enum IdeaFilter: Sendable, Hashable { case all, uncategorized, category(UUID) }
enum IdeaSort: String, Sendable, CaseIterable { case updatedDescending, createdDescending, titleAscending }

struct Page<Item: Sendable>: Sendable { let items: [Item]; let hasMore: Bool }
```

Domain value types:

```swift
struct Idea: Identifiable, Hashable, Sendable {
    let id: UUID
    var title: String
    var body: String
    var categoryID: UUID?
    var isPinned: Bool
    var isArchived: Bool
    let createdAt: Date
    var updatedAt: Date
}

struct IdeaSummary: Identifiable, Hashable, Sendable {      // list rows
    let id: UUID
    let title: String
    let bodyPreview: String
    let category: IdeaCategory?
    let isPinned: Bool
    let updatedAt: Date
}

struct IdeaDraft: Hashable, Sendable {
    var title = ""
    var body = ""
    var categoryID: UUID?
    var trimmedTitle: String { title.trimmingCharacters(in: .whitespacesAndNewlines) }
    var isValid: Bool { !trimmedTitle.isEmpty }
}

struct IdeaCategory: Identifiable, Hashable, Sendable {
    let id: UUID
    var name: String
    var symbolName: String
    var colorToken: String
    var sortOrder: Int
}
```

## 6. Repository Implementation Notes

- Repositories are written as the **`@ModelActor` expansion by hand** (`actor X: ModelActor` with `modelContainer` + `DefaultSerialModelExecutor`) so the init can set `modelContext.author` and inject a `now` date source for tests.
- `SwiftDataIdeaRepository` is a **`@ModelActor` actor** → all store access happens off the main thread on the actor's own `ModelContext`; it returns value types, so nothing non-Sendable crosses actors.
- Map `@Model` → domain in one place (`IdeaRecord.toDomain()`, `toSummary()`).
- Build predicates from `IdeaQuery` in a single `IdeaQuery.fetchDescriptor()` helper (unit-tested):

```swift
extension IdeaQuery {
    func fetchDescriptor() -> FetchDescriptor<IdeaRecord> {
        let term = SearchNormalizer.normalize(searchText)
        let showArchived = includeArchived
        let predicate: Predicate<IdeaRecord>
        switch filter {
        case .all:
            predicate = #Predicate { (showArchived || !$0.isArchived) && (term.isEmpty || $0.searchKey.contains(term)) }
        case .uncategorized:
            predicate = #Predicate { (showArchived || !$0.isArchived) && $0.category == nil && (term.isEmpty || $0.searchKey.contains(term)) }
        case .category(let categoryID):
            predicate = #Predicate { (showArchived || !$0.isArchived) && $0.category?.id == categoryID && (term.isEmpty || $0.searchKey.contains(term)) }
        }
        var descriptor = FetchDescriptor(predicate: predicate, sortBy: sort.descriptors)
        descriptor.fetchLimit = limit + 1   // +1 to compute hasMore
        descriptor.fetchOffset = offset
        descriptor.relationshipKeyPathsForPrefetching = [\.category]
        return descriptor
    }
}

extension IdeaSort {
    var descriptors: [SortDescriptor<IdeaRecord>] {
        let pinnedFirst = SortDescriptor(\IdeaRecord.pinRank, order: .reverse)
        switch self {
        case .updatedDescending: return [pinnedFirst, SortDescriptor(\.updatedAt, order: .reverse)]
        case .createdDescending: return [pinnedFirst, SortDescriptor(\.createdAt, order: .reverse)]
        case .titleAscending:    return [pinnedFirst, SortDescriptor(\.title, comparator: .localizedStandard)]
        }
    }
}
```

- Save explicitly after each mutation (`try modelContext.save()`) and wrap failures in `AppError.persistence(...)`.
- **Phase 1 (current):** `changes()` comes from a shared in-process `StoreChangeNotifier` that both repositories call after every successful save (categories too, so list chips refresh). Bursts coalesce via `bufferingNewest(1)`.
- **Phase 2:** when widgets/intents write from other processes, also feed the notifier from the iOS 27 **`HistoryObserver(authors:modelContainer:)`** (its observable `eventCounter` bumps on every committed transaction, including writes by widgets/App Intents in other processes; read details with `ModelContext.fetchHistory(_:)`). Set `modelContext.author` (`"app"`, `"widget"`, `"intent"`) on every context so history can be filtered. ViewModels re-fetch their current page on each emission (bursts coalesce in the stream buffer; stale responses are dropped via a reload generation counter).
- iOS 27 also adds **`ResultsObserver<Model, Never>(modelContext:)`** (observable fetch results outside views, with filter/sort/sections). We don't use it in ViewModels because it would expose `@Model` objects above the repository; it is the recommended tool *inside* the repository if a live, main-context-backed list is ever needed (e.g. widgets' timeline provider).
- `@Query(sort:sectionBy:)` (iOS 27 sectioned queries) and `@Attribute(.codable)` exist — we don't use `@Query` (see §1) and avoid `.codable` attributes (not queryable, no migration safety).
- `update(_:)` stores the trimmed title and only bumps `updatedAt` when title/body/category changed.
- Delete supports **undo**: the ViewModel keeps the deleted `Idea` value for the toast duration and calls `restore(_:)` (re-inserts with the same `id`/dates).

## 7. Testing

```swift
import Testing
import Foundation
@testable import ideBox

@Suite("SwiftDataIdeaRepository")
struct IdeaRepositoryTests {
    let repository: SwiftDataIdeaRepository

    init() throws {
        repository = SwiftDataIdeaRepository(modelContainer: try PersistenceController.makeContainer(inMemory: true))
    }

    @Test func createTrimsTitleAndStoresIdea() async throws {
        let idea = try await repository.create(IdeaDraft(title: "  Yeni fikir  ", body: "Detay"))
        #expect(idea.title == "Yeni fikir")
        #expect(try await repository.count(.all) == 1)
    }

    @Test func searchIsCaseAndDiacriticInsensitive() async throws {
        try await repository.create(IdeaDraft(title: "İstanbul gezisi"))
        let page = try await repository.ideas(IdeaQuery(searchText: "istanbul"))
        #expect(page.items.count == 1)
    }

    @Test(arguments: [IdeaSort.updatedDescending, .createdDescending, .titleAscending])
    func pinnedIdeasAlwaysComeFirst(sort: IdeaSort) async throws { /* ... */ }
}
```

- Every repository method has tests against an **in-memory container** (real SwiftData, not mocks).
- ViewModels are tested with **mock repositories** (see ARCHITECTURE.md §Testing).

## 8. Small Local Settings (UserDefaults)

Only device-level preferences — never ideas or categories.

| Key | Type | Purpose |
|---|---|---|
| `openInCaptureMode` | Bool (default true) | Open the capture sheet on cold launch |
| `defaultCategoryID` | String? (UUID) | Pre-selected category for new ideas |
| `lastUsedCategoryID` | String? | Remember last picked category |
| `ideaSort` | String (`IdeaSort.rawValue`) | Persist sort choice |
| `hasSeededDefaults` | Bool | Seed default categories once |
| `recentSearches` | [String] (max 5) | Phase 2 |

Access through a `SettingsStoreProtocol` (wrapping `UserDefaults`, injectable, App Group suite in Phase 2) — no `@AppStorage` inside ViewModels; `@AppStorage` is acceptable only in pure settings Views that bind directly.

## 9. Phase 2–3 decisions (implemented)

- **Schema V2** (`SchemaV2.swift`): adds `IdeaRecord.richBody: Data?` (archived `AttributedString`, SwiftUI attribute scope). `body` always keeps the plain text for search, previews, sharing and export. Lightweight stage `migrateV1toV2`; covered by `MigrationTests` (a real V1 store file is opened through the current container).
- **Store location:** the App Group container `group.com.onuryildirim.ideBox` (`StoreLocation.appGroupStoreURL`). A store from Phase 1 in Application Support is moved once (`StoreLocation.moveStoreIfNeeded`, store + `-shm`/`-wal`). Without the entitlement the app falls back to the default location.
- **iCloud:** the app opens the store with `cloudSync: true` → `cloudKitDatabase: .automatic` (no-op without the iCloud entitlement). The widget opens the same file with `cloudSync: false`.
- **Cross-process changes:** `StoreHistoryBridge` (iOS 27 `HistoryObserver` + `Observations`) forwards widget/iCloud writes to the shared `StoreChangeNotifier`; tested with a second container writing to the same file.
- **New repository API:** `allIdeas()` (export + Spotlight re-index). Settings gained `recentSearches` (max 5) and `spotlightIndexVersion`.
- **Export:** `IdeaExporter` (Domain, pure, `@concurrent`) → JSON (versioned document) or Markdown (grouped by category, labels passed in localized by the app).
