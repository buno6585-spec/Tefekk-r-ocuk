---
description: Review Swift/SwiftUI code in ideBox against project conventions (MVVM, SwiftData, iOS 27, concurrency)
argument-hint: [files, folder or "recent changes"]
---

# Swift Review: $ARGUMENTS

Review the given files (or the recent changes if none given) against `CLAUDE.md` and `.claude/docs/project/*`. Report each issue with `file:line`, why it matters, and a concrete fix.

## Architecture
- [ ] MVVM: no business logic in Views; Views only bind to ViewModel state and call intents
- [ ] ViewModel is `@Observable @MainActor final class`, no `import SwiftUI`
- [ ] Dependencies injected through `init` as protocols (`IdeaRepositoryProtocol`, `CategoryRepositoryProtocol`, …) — no singletons, no `ModelContext` in ViewModels
- [ ] `@Model` types don't leak outside the persistence/repository boundary where the docs say they shouldn't
- [ ] New screens registered in `AppRoute`

## SwiftData
- [ ] Schema changes go through a new `VersionedSchema` + `SchemaMigrationPlan` stage
- [ ] Relationships have explicit `deleteRule` and `inverse`
- [ ] Predicates use `localizedStandardContains` for user search; fetches use `fetchLimit`/sorting where relevant
- [ ] No `ModelContext` crossing actors (use `@ModelActor` for background work)
- [ ] Saves are explicit and errors surfaced as `AppError`

## Swift 6.4 / Concurrency
- [ ] No data-race warnings; `Sendable` correctness
- [ ] No `DispatchQueue`, `Timer.scheduledTimer`, completion handlers in new code
- [ ] `Task.isCancelled` / `try Task.checkCancellation()` in loops; debounce via `Task.sleep` in `.task(id:)`
- [ ] `@concurrent` used only for genuinely heavy work that must leave the caller's actor

## Swift Style
- [ ] `let` over `var`, `private` by default, `final` classes
- [ ] No force-unwrap / `try!` outside tests; `guard` for early exits
- [ ] Naming matches file/type conventions

## SwiftUI / iOS 27
- [ ] Body short; subviews extracted; no `AnyView`; no inline `Task {}` in body
- [ ] `.task {}` for async work; `.task(id:)` for value-driven work
- [ ] Liquid Glass only on the control layer via design-system modifiers; no custom blur/material imitations
- [ ] `Motion` tokens + Reduce Motion; `.sensoryFeedback` for haptics
- [ ] No deprecated APIs (`ObservableObject`, `@Published`, `NavigationView`, `.foregroundColor`, `.cornerRadius`, …)

## Localization & Accessibility
- [ ] All strings in the String Catalog (en + tr)
- [ ] VoiceOver labels on icon-only buttons; Dynamic Type works (no fixed heights on text)
- [ ] 44pt tap targets; color is not the only signal (category color + icon)

## Tests
- [ ] ViewModel/repository logic covered with Swift Testing (`@Test`, `#expect`) using in-memory containers or mocks
- [ ] No XCTest in unit tests (XCTest only for UI tests)

Finish with a short summary: blocking issues, recommended improvements, and what looks good.
