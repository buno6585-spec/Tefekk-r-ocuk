---
description: Implement a new ideBox feature following the project's MVVM architecture and conventions
argument-hint: <feature description>
---

# Implement Feature: $ARGUMENTS

## 0. Before writing code
1. Read `CLAUDE.md` (rules) and the relevant section of `.claude/docs/project/PRODUCT-SPEC.md` (scope).
2. Load the `swiftui-engineering` skill and consult the docs it points to:
   - `ARCHITECTURE.md` — layers, DI, navigation, errors
   - `DATA-PERSISTENCE.md` — SwiftData models, repository, migrations
   - `DESIGN-SYSTEM.md` / `ANIMATION.md` — UI, Liquid Glass, motion, haptics
3. List the files to create/modify and the tests to write. Confirm the plan with the user if scope is ambiguous.

## 1. Implementation order (inside-out)
1. **Domain / Model** — `Domain/` value types or `Persistence/Models/` `@Model` classes. A schema change ⇒ new `VersionedSchema` + migration stage (never edit a shipped schema).
2. **Repository / Service** — protocol in `Domain/Protocols/`, implementation in `Persistence/` or `Services/`. Returns domain values / throws `AppError`.
3. **ViewModel** — `@Observable @MainActor final class`, dependencies via `init` (protocols), no `import SwiftUI`.
4. **View** — `Features/<Feature>/`; `@State private var viewModel`; body short, subviews extracted; `.task` for async.
5. **Navigation** — add the case to `AppRoute` and the destination switch if it is a new screen.
6. **Localization** — every string in `Localizable.xcstrings` (en + tr). Use `String(localized:)` / `LocalizedStringResource`.
7. **Accessibility** — labels, hints, Dynamic Type, Reduce Motion.
8. **Tests** — Swift Testing for ViewModel + repository (in-memory `ModelContainer`). UI test if it's a primary flow.

## 2. Verify
```bash
xcodebuild -project ideBox.xcodeproj -scheme ideBox -destination 'platform=iOS Simulator,name=iPhone 18 Pro' build
xcodebuild -project ideBox.xcodeproj -scheme ideBox -destination 'platform=iOS Simulator,name=iPhone 18 Pro' test
```
Fix all warnings introduced (Swift 6 strict concurrency warnings count as errors for us).

## 3. Self-check before reporting done
- [ ] No force unwraps / `try!` outside tests
- [ ] No hardcoded user-facing strings; en + tr present
- [ ] ViewModel doesn't import SwiftUI; View has no business logic
- [ ] SwiftData only touched through the repository (except `@Query` read-only lists, if chosen)
- [ ] Animations use `Motion` tokens and respect Reduce Motion
- [ ] Tests added and passing — report the actual result
