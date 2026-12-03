# iOS 27 / Xcode 27 / Swift 6.4 — Deltas vs. the iOS 26 reference docs

The other files in this folder are Apple reference guides written for the **iOS 26** SDK. Their APIs remain valid on iOS 27 unless noted here. **When a doc in this folder conflicts with this file, this file wins.** Researched 2026-10-06 from WWDC26 sessions & release notes; items marked *(unverified)* must be checked against the SDK/headers before relying on them.

## Toolchain
- **Xcode 27.0** (27A266a, Sept 2026), **Swift 6.4**, iOS 27 SDK. Apple-silicon Macs only.
- Local simulator for this project: **iPhone 18 Pro (iOS 27.0)**. Others available: iPhone 17 / 17 Pro / 17 Pro Max / 17e / Air / 18 Pro Max.
- iOS 27 supports iPhone 11 and later (+ SE 3).
- Xcode 27 adds built-in coding agents, Device Hub (simulators + devices), resizable previews.

## Swift 6.4 language
- `@available(anyAppleOS 27, *)` / `#if os(anyAppleOS)`.
- Module selectors: `Module::Type` to disambiguate names.
- `await` allowed inside `defer`.
- `withTaskCancellationShield { }` — run must-finish work even when the task is cancelled.
- New warning when a `Task {}` silently drops a thrown error.
- `weak let`; `~Sendable` to explicitly opt a type out of Sendable.
- `some T?` without parentheses.
- Memberwise init is generated (internal) even with private stored properties.
- `Dictionary.mapKeyedValues`, `FilePath` in the stdlib.
- Concurrency defaults from Swift 6.2 still apply: **Approachable Concurrency**, **default MainActor isolation** for app targets, `nonisolated(nonsending)` as the default for async functions, `@concurrent` to explicitly run on the concurrent pool. → updates `Swift-Concurrency-Updates.md`.

## Swift Testing (Xcode 27)
- XCTest ↔ Swift Testing interop in both directions; mode via Test Plan or `SWIFT_TESTING_XCTEST_INTEROP_MODE` (Complete = default for new projects, Limited, Strict, None).
- `Issue.record(_:severity: .warning)`; `Test.cancel()` replaces `XCTSkip`.

## SwiftUI
- **`@State` is now a macro** (back-deployed to iOS 17): class values are created lazily once per view lifetime. **Source-breaking:** a `@State` property with a default value that is also assigned in `init` no longer compiles → remove the default (TN3211).
- **`@ContentBuilder`** unifies `@ViewBuilder` and other builders; faster type-checking.
- Toolbars: `ToolbarItem(placement: .topBarPinnedTrailing)`, `ToolbarOverflowMenu { }`, `.visibilityPriority(.high)` — **verified in the SDK**. ⚠️ `.toolbarMinimizeBehavior(...)` does **not** exist in the iOS 27 SDK (only `.tabBarMinimizeBehavior(_:)`); don't use it. → extends `SwiftUI-New-Toolbar-Features.md`.
- Tabs: `Tab(role: .prominent)`. A `TabView` selection must refer to a visible tab (may crash otherwise).
- Reordering anywhere: `.reorderable()` on `ForEach` + `.reorderContainer(for:) { difference in }` (List, LazyVGrid, custom layouts). Verified: `ReorderDifference` has `sources: [ID]` and `destination.position` = `.before(ID)` / `.end`.
- `.swipeActionsContainer()` → swipe actions on views inside `ScrollView`/`LazyVStack`.
- Item-based `.alert(_:item:)` and `.confirmationDialog(_:item:)`.
- `AsyncImage` uses HTTP caching by default; `AsyncImage(request:)`, `.asyncImageURLSession(_:)`.
- Documents: `ReadableDocument` / `WritableDocument`, `DocumentGroupLaunchScene`, `NewDocumentButton` (prefer over `ReferenceFileDocument`).
- `@Environment(\.appearsActive)`; lazy stacks prefetch subviews.
- **iPhone apps are resizable** — lay out by size class/width, not device idiom.
- `PreviewProvider` deprecated → `#Preview` only.

## Liquid Glass
- Refined automatically on iOS 27 (materials, typography). Your iOS 26 glass code keeps working.
- **`UIDesignRequiresCompatibility` is ignored** by the iOS 27 SDK — no opting out of Liquid Glass.
- New glass-specific APIs in iOS 27: *(unverified — check headers before use)*.
→ applies to `SwiftUI-`, `UIKit-`, `AppKit-`, `WidgetKit-Implementing-Liquid-Glass-Design.md`. With an iOS 27 deployment target, drop all `#available(iOS 26, *)` checks shown in those docs.

## SwiftData
- New: **sectioned queries** `@Query(sort:sectionBy:)` → `_items.sections`.
- New: **`@Attribute(.codable)`** for non-modelable types (not usable in predicates/sorts; no migration on shape change — escape hatch only).
- New: **`ResultsObserver<Model, Never>(modelContext:)`** — observable fetch results outside views (filter/sort/sections).
- New: **`HistoryObserver(historyTokens:observedModels:authors:modelContainer:isolation:)`** (throwing init, verified) — `@Observable` class with `eventCounter`; pair with `ModelContext.fetchHistory(_:)`.
- Unchanged: `VersionedSchema`, `SchemaMigrationPlan`, `#Index`, `#Unique`, history tracking (iOS 18), class inheritance (iOS 26, see `SwiftData-Class-Inheritance.md`).
- No built-in full-text search announced → `#Predicate` + `localizedStandardContains` / normalized search keys.

## Foundation Models
- Rebuilt on-device model: better reasoning/tool calling, **image input** via `Attachment(...)` inside `session.respond { }`, fewer false refusals.
- New `LanguageModel` protocol (`contextSize`, `tokenCount(for:)` — available since iOS 26.4). Conformers: `SystemLanguageModel`, `PrivateCloudComputeLanguageModel` (32K context, `ContextOptions(reasoningLevel:)`), and open-source/third-party model packages.
- System tools: `OCRTool`, `BarcodeReaderTool`, `SpotlightSearchTool` (on-device RAG over your Core Spotlight index).
- `LanguageModelSession(profile:)` dynamic profiles; `response.usage` token accounting.
- Evaluations framework, `fm` CLI (macOS 27), Python SDK.
→ extends `FoundationModels-Using-on-device-LLM-in-your-app.md`. Always gate on availability.

## App Intents / Spotlight / Widgets
- **App Schemas**: `@AppEntity(schema: ...)`, `IndexedEntity` + `@Property(indexingKey:)` feed Spotlight's semantic index; `.appEntityIdentifier(EntityIdentifier(for:identifier:))` links views to entities.
- New intent protocols: `LongRunningIntent`, `CancellableIntent`, `ProgressReportingIntent` (Live Activity progress), `SyncableEntity`.
- `@UnionValue`, `EntityCollection<T>`, `RelevantEntities`, `allowedExecutionTargets` (`.main`, `.appIntentsExtension`, `.widgetKitExtension`); `@Parameter` supports `Duration`, `PersonNameComponents`.
- **AppIntentsTesting** framework for unit-testing intents.
- Core Spotlight: async `searchableItems(forIdentifiers:)` delegate.
- WidgetKit: new `.systemExtraLargePortrait` family. Controls / interactive snippets: unchanged from iOS 26 *(unverified)*.
→ extends `AppIntents-Updates.md`, `WidgetKit-Implementing-Liquid-Glass-Design.md`.

## Must-avoid with the iOS 27 SDK
- Apps without the **UIScene** lifecycle fail to launch (SwiftUI `App` is fine; don't add a legacy `AppDelegate` window).
- `ObservableObject` / `@Published` / `@StateObject` → use `@Observable` + `@State`.
- `PreviewProvider` → `#Preview`.
- `@State` default value + `init` assignment (TN3211).
- TabView selection pointing at a hidden tab.
- On-Demand Resources (deprecated → Background Assets); `MXMetricManager` (→ `MetricManager`); `-ld_classic` (removed).

## Verified while building ideBox (2026-10-06)
- `SwiftUI.Font` **is Codable** in an `AttributedString` encoded with `AttributeScopes.SwiftUIAttributes` — bold/italic from `TextEditor` survive a JSON round trip.
- `TextEditor(text: Binding<AttributedString>, selection:)` + `AttributedString.transformAttributes(in:)` + `@Environment(\.fontResolutionContext)` power the format bar.
- `HistoryObserver` init: `(historyTokens:observedModels:authors:modelContainer:isolation:) throws`; it is `Observable` → iterate with `Observations { observer.eventCounter }`. Detects writes from a second container on the same file.
- App Intents: `static let supportedModes: IntentModes = .background / .foreground(.immediate)`; `OpenURLIntent(_ url:)` works as a `ControlWidgetButton` action from the widget extension.
- In a default-MainActor target, `nonisolated struct` + property wrappers (`@Parameter`, `@AppDependency`) fails ("'nonisolated' cannot be applied to mutable stored properties").
- Foundation has no `#URL` macro in this SDK.
