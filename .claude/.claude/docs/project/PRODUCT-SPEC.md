# ideBox — Product Spec

> The source of truth for **what** we build. `CLAUDE.md` defines **how** we build it.
> Update this file when scope changes — never let code and spec drift apart.

## 1. Vision

When an idea hits, you open ideBox and it is saved within seconds — a title and (optionally) a description. Later you can find it again through search and categories, refine it and organize it.

**Product principles**
1. **Capture speed above everything** — app launch → keyboard open → save should take ≤ 3 seconds. Nothing (onboarding, required fields, network) gets in between.
2. **Local-first & private** — all data stays on the device (SwiftData). No account, no server, no analytics SDKs.
3. **Find it again** — capturing an idea is pointless if you can't find it later. Search must be instant and forgiving.
4. **Native iOS 27 feel** — Liquid Glass, system components, Dynamic Type, VoiceOver, dark mode work out of the box.

## 2. Domain Model (conceptual)

| Entity | Fields | Notes |
|--------|--------|-------|
| **Idea** | `id: UUID`, `title: String`, `body: String`, `createdAt: Date`, `updatedAt: Date`, `isPinned: Bool`, `isArchived: Bool`, `category: Category?` | `title` is required (trimmed, non-empty). `body` can be empty. |
| **Category** | `id: UUID`, `name: String`, `symbolName: String` (SF Symbol), `colorToken: String`, `sortOrder: Int`, `createdAt: Date`, `ideas: [Idea]` | An idea belongs to **0 or 1** category. Deleting a category does **not** delete its ideas (`.nullify`). |

- Category names are unique (case-insensitive) — enforced in the repository layer (not with `#Unique`, to stay CloudKit-compatible).
- The "Uncategorized" filter is virtual (`category == nil`), not a real record.
- Persistence details: [DATA-PERSISTENCE.md](DATA-PERSISTENCE.md).

## 3. Screens & Flows

### 3.1 Idea List (Home / root)
- `NavigationStack` + list of ideas sorted by `updatedAt` descending; **pinned ideas on top**.
- Each row: title (1 line), body preview (2 lines, secondary), category chip (icon + color), relative date.
- Horizontal **category filter chips** at the top: All · Uncategorized · each category. Selection morphs with a spring animation.
- Swipe actions: Pin/Unpin (leading), Delete (trailing, with undo snackbar/toast), Archive.
- Toolbar: **New Idea** button (prominent, glass), category management, sort menu (Updated / Created / Title A–Z).
- Empty state: `ContentUnavailableView` + "Capture your first idea" CTA.
- Search: `.searchable` — see 3.4.

### 3.2 Quick Capture (sheet)
- Opens from the toolbar button, from the App Intent / Control / widget, and **automatically on cold launch if the setting "Open in capture mode" is on** (default on).
- Title `TextField` is **focused immediately** (`@FocusState`); return key → moves to the body.
- Body: multi-line `TextEditor` (plain text in the MVP; rich text later — see Phase 3).
- Category picker (menu/chips); the last used category is remembered.
- Save: toolbar ✓ button + ⌘↩ on hardware keyboards. Save is disabled when the title is empty.
- Dismissing with unsaved text → confirmation dialog (Discard / Keep editing). Draft is kept in memory while the sheet is open.
- Successful save: `.sensoryFeedback(.success, ...)`, sheet closes, the new row animates into the list.

### 3.3 Idea Detail / Edit
- Push from the list. Title + body editable **in place** (no separate "Edit" mode).
- **Auto-save** with debounce (≈500 ms after the last keystroke) + save on disappear. `updatedAt` changes only when the content actually changes.
- Toolbar menu: change category, pin, archive, share (`ShareLink` — plain text), delete (confirmation).
- Shows metadata: created / last edited.

### 3.4 Search
- `.searchable(text:placement:)` on the list; results update as you type (debounced ≈250 ms).
- Matches **title and body**, case- and diacritic-insensitive (`localizedStandardContains`) — "İstanbul" ≈ "istanbul".
- Combinable with the category filter (search scope / token = category).
- Result rows highlight the matched text (AttributedString).
- No results → `ContentUnavailableView.search(text:)`.
- Recent searches (max 5, UserDefaults) — Phase 2.

### 3.5 Categories Management
- List of categories with drag-to-reorder (`sortOrder`), add / rename / delete.
- Category editor: name, SF Symbol picker (curated list of ~40 symbols), color picker (fixed palette of design tokens — no free colors, to keep the design consistent).
- Delete → confirmation stating "N ideas will become uncategorized".
- Seeded defaults on first launch (localized): Work, Personal, Project, Learning. The user can delete them.

### 3.6 Settings
- Open in capture mode on launch (toggle)
- Default category for new ideas
- Archive: view archived ideas, restore/delete
- Export all ideas (JSON / Markdown via `ShareLink`/`fileExporter`) — Phase 2
- About / version

## 4. System Integrations

| Feature | Framework | Phase |
|---------|-----------|-------|
| "New Idea" & "Find Idea" Shortcuts, Siri, Spotlight, Action Button | App Intents (`AppShortcutsProvider`) | 2 |
| Control Center / Lock Screen "New Idea" control | WidgetKit `ControlWidget` | 2 |
| Home screen widget: recent/pinned ideas + quick add | WidgetKit (shared App Group SwiftData store) | 2 |
| Ideas searchable in system Spotlight | `IndexedEntity` / Core Spotlight | 2 |
| Auto-suggest category & title from the body | Foundation Models (on-device) — optional, only if `SystemLanguageModel.default.isAvailable` | 3 |
| iCloud sync | SwiftData + CloudKit (model is already designed to be compatible) | 3 |
| Rich text body | `TextEditor` + `AttributedString` | 3 |
| Reminder for an idea ("remind me tomorrow") | UserNotifications / AlarmKit | 3 |

## 5. Phases

> **Status (2026-10-06):** Phase 1, 2 and 3 implemented. Notes: the Archive screen shipped in Phase 1; reminders use presets (later today / tomorrow 9:00 / next week) via UserNotifications; iCloud sync needs the developer team + CloudKit container `iCloud.com.onuryildirim.ideBox` to be set up before it works on a device.

**Phase 1 — MVP (local core)**
Xcode project setup · SwiftData models + repository · Idea list · Quick capture · Detail/auto-save · Search · Category CRUD + filter · Settings (basic) · en + tr localization · unit tests for all ViewModels & the repository · UI test for the capture flow.

**Phase 2 — System**
App Intents + Shortcuts · Control widget · Home widget (App Group store) · Spotlight indexing · Export · Archive screen · recent searches.

**Phase 3 — Smart & Sync**
Foundation Models suggestions · iCloud sync · rich text · reminders.

## 6. Non-Functional Requirements

- **Performance:** cold launch to focused capture field < 1 s on a recent device; list scrolling 120 fps with 10,000 ideas; search results < 100 ms for 10,000 ideas.
- **Reliability:** no data loss — every save goes through the repository and is confirmed; migrations are versioned (`VersionedSchema`) from v1.
- **Accessibility:** Dynamic Type up to AX5, full VoiceOver labels/hints, Reduce Motion & Reduce Transparency respected, minimum 44pt tap targets.
- **Localization:** String Catalog (`Localizable.xcstrings`); English (source) + Turkish at launch. No hardcoded user-facing strings.
- **Privacy:** no third-party SDKs, no network calls. Privacy manifest (`PrivacyInfo.xcprivacy`) declares the UserDefaults usage.
