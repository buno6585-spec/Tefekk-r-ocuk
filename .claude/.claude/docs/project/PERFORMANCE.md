# Performance

Targets (from PRODUCT-SPEC §6): cold launch → focused capture field **< 1 s**, smooth scrolling with **10,000 ideas**, search **< 100 ms** for 10,000 ideas. Measure before optimizing — Instruments, not guesses.

## 1. App Launch

- `ModelContainer` is created **once** in `AppEnvironment` (see ARCHITECTURE.md) — never per view, never lazily on first save.
- No work in `App.init` besides building the container and dependencies. Seeding default categories runs in a background `@ModelActor` and only on first launch (UserDefaults flag `hasSeededDefaults`).
- Do not block the first frame on fetches: the list renders immediately (empty/placeholder) and the capture sheet can open before the list has loaded.
- Avoid large asset catalogs, custom fonts or heavy images on the first screen.

## 2. SwiftData Fetching

### 2.1 Fetch only what the screen needs
```swift
var descriptor = FetchDescriptor<IdeaRecord>(
    predicate: #Predicate { !$0.isArchived },
    sortBy: [SortDescriptor(\.pinRank, order: .reverse), SortDescriptor(\.updatedAt, order: .reverse)]
)
descriptor.fetchLimit = 50          // page size
descriptor.fetchOffset = page * 50  // pagination
descriptor.propertiesToFetch = [\.title, \.bodyPreview, \.updatedAt, \.pinRank] // list rows only
descriptor.relationshipKeyPathsForPrefetching = [\.category]       // avoid N+1 faults for chips
```

- **Paginate** the list (page size 50, load next page when the row 10 from the end appears). Even if today's data set is small, the repository API supports `limit`/`offset` from day one.
- **Counts:** use `modelContext.fetchCount(_:)` for category badges — never `fetch(...).count`.
- **Indexes:** add `#Index` on the fields we filter/sort by (`updatedAt`, `createdAt`, `isArchived`, `isPinned`, `title`). See DATA-PERSISTENCE.md.
- Store a denormalized `bodyPreview` (first ~200 chars) so list rows never load the full body.

### 2.2 Search
- Debounce input **250 ms** with `.task(id: searchText)` + `Task.sleep` — cancellation is automatic when the text changes.
- Query in the repository with `#Predicate { $0.title.localizedStandardContains(term) || $0.body.localizedStandardContains(term) }` + `fetchLimit`.
- For very large data sets keep a normalized `searchKey` (lowercased, diacritics folded title + body) maintained on save; then predicate on `searchKey.contains(normalizedTerm)` which can use the index.
- Run search fetches on a background `@ModelActor` if Instruments shows main-thread time > 8 ms; return `IdeaSummary` value types (Sendable), not `@Model` objects.

### 2.3 Writes
- Auto-save is **debounced (500 ms)**; never save on every keystroke.
- Batch operations (delete category → nullify N ideas, import) run on a `@ModelActor` and save once.
- Use `modelContext.delete(model:where:)` for bulk deletes instead of fetching + looping.

## 3. SwiftUI Rendering

- **Extract subviews** so state changes recompute the smallest body possible (e.g. the search field's text must not re-render every row).
- Row views take **value types** (`IdeaSummary`) and are cheap; mark them `Equatable` when inputs are simple.
- Use `List` (cell reuse) for the idea list; iOS 27 lazy stacks also prefetch subviews, so `LazyVStack` + `.swipeActionsContainer()` is a valid alternative for custom row designs; `LazyVStack`/`LazyVGrid` only for custom layouts. Never a plain `VStack` + `ForEach` for dynamic content.
- Stable identity: `ForEach(ideas, id: \.id)` with `UUID`s — never indices.
- No `GeometryReader` in rows. Prefer `containerRelativeFrame`, `onGeometryChange` when measurement is needed.
- Date formatting: use `Text(date, format: .relative(presentation: .named))` / `Date.FormatStyle` — no `DateFormatter` creation in `body`.
- Liquid Glass is GPU work: keep glass to the control layer, group neighbours in a single `GlassEffectContainer`, and don't stack glass on glass.
- Shadows: `.compositingGroup()` before `.shadow()` on composed shapes; avoid shadows in rows.

## 4. Memory

- No image loading in the MVP. If attachments come later: downsample with `ImageIO` (`CGImageSourceCreateThumbnailAtIndex`), cache in `NSCache` with a cost limit.
- `@Model` objects held by ViewModels keep their context alive — hold `PersistentIdentifier`/`UUID` and value snapshots instead of long-lived model references in shared state.
- Cancel long-running `Task`s in `.task` (automatic) — no stored `Task` without cancellation in `deinit`/`onDisappear`.

## 5. Concurrency Rules (perf-relevant)

- Main actor is the default for UI code (project uses default MainActor isolation — see CLAUDE.md). Heavy work (export, import, big searches) goes to a `@ModelActor` or an `@concurrent` function.
- Never `DispatchQueue`, never `Timer.scheduledTimer`; use `Task.sleep(for:)`, `TimelineView` or `AsyncStream`.
- Check `Task.isCancelled` / `try Task.checkCancellation()` in loops (export, import, migration).

## 6. Instruments Checklist

Use **Product ▸ Profile** (Release build, real device when possible).

| Tool | Look for |
|---|---|
| **SwiftUI** instrument | Body evaluations per frame, long view updates, "cause & effect" of updates — any row re-evaluating on keystrokes is a bug |
| **Time Profiler** | Main-thread work > 8 ms during scroll/typing |
| **Hangs** | Any hang > 250 ms (launch, save, search) |
| **SwiftData / Core Data** | Fetch counts & durations, faults firing in loops (N+1) |
| **Allocations / Leaks** | Memory plateaus after scrolling 10k ideas; zero leaks after open/close capture 20× |
| **App Launch** | Time to first frame and to focused text field |

Create a **performance fixture**: a DEBUG-only launch argument `-seedIdeas 10000` that fills an in-memory store, used for profiling and UI performance tests (`XCTOSSignpostMetric`, `XCTClockMetric`).

## 7. Before Shipping

1. Launch → capture field focused < 1 s (App Launch template)
2. Scroll 10k ideas without hitches (Hitches instrument)
3. Search 10k ideas < 100 ms
4. No hangs > 250 ms
5. Zero leaks; memory stable
6. Debounced auto-save verified (no save per keystroke)
7. Pagination + `fetchCount` + indexes in place
