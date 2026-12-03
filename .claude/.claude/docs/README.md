# ideBox Docs Index

```
.claude/
├── skills/swiftui-engineering/SKILL.md   ← auto-loaded skill: how we write Swift here
├── commands/
│   ├── implement-feature.md             ← /implement-feature <description>
│   └── swift-review.md                  ← /swift-review [files]
└── docs/
    ├── README.md                        ← this file
    ├── project/                         ← ideBox-specific (source of truth)
    └── apple/                           ← Apple framework references (iOS 26 docs + iOS 27 deltas)
```

## project/ — read these for ideBox work

| File | What it decides |
|---|---|
| `PRODUCT-SPEC.md` | **What** we build: screens, flows, domain, phases, non-functional targets |
| `ARCHITECTURE.md` | Layers, folder structure, DI (`AppEnvironment`), ViewModel pattern, navigation, errors, testing, previews |
| `DATA-PERSISTENCE.md` | SwiftData schema v1, migrations, container, repository contracts, search, settings store |
| `DESIGN-SYSTEM.md` | Liquid Glass rules, semantic glass modifiers, toolbars, search, tokens, components, accessibility |
| `ANIMATION.md` | Motion tokens, Reduce Motion, key animations, `.sensoryFeedback` haptics |
| `PERFORMANCE.md` | Launch, fetch/pagination/indexes, search, rendering, Instruments checklist |

## apple/ — framework references

Start with **`IOS27-UPDATES.md`** — it lists what changed in iOS 27 / Xcode 27 / Swift 6.4 and overrides the older docs.

| Relevance | Files |
|---|---|
| **Core (MVP)** | `SwiftUI-Implementing-Liquid-Glass-Design.md`, `SwiftUI-New-Toolbar-Features.md`, `Swift-Concurrency-Updates.md`, `SwiftData-Class-Inheritance.md`, `Foundation-AttributedString-Updates.md` (search highlighting), `Implementing-Assistive-Access-in-iOS.md` |
| **Phase 2 (system)** | `AppIntents-Updates.md` (Shortcuts/Siri/Spotlight), `WidgetKit-Implementing-Liquid-Glass-Design.md` (widgets & controls) |
| **Phase 3 (smart)** | `FoundationModels-Using-on-device-LLM-in-your-app.md` (category/title suggestions), `SwiftUI-Styled-Text-Editing.md` (rich text body), `SwiftUI-AlarmKit-Integration.md` (idea reminders), `Implementing-Visual-Intelligence-in-iOS.md` |
| **Reference only / not planned** | `UIKit-Implementing-Liquid-Glass-Design.md`, `AppKit-Implementing-Liquid-Glass-Design.md`, `Swift-InlineArray-Span.md`, `StoreKit-Updates.md`, `SwiftUI-WebKit-Integration.md`, `Swift-Charts-3D-Visualization.md`, `MapKit-GeoToolbox-PlaceDescriptors.md`, `Widgets-for-visionOS.md` |

## Keeping docs healthy
- Spec change → update `PRODUCT-SPEC.md` first, then code.
- New architectural decision → record it in the relevant `project/` doc (short "Decision / Why" note) in the same change.
- New Apple API learned/verified → add it to `apple/IOS27-UPDATES.md`.
