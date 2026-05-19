---
name: ios-add-screen
description: Use when asked to create or add a stateful SwiftUI Screen view for an iOS feature, or to scaffold the wiring half of the Screen / Content pattern. Triggers on "add screen", "add screen view", "create screen view", "stateful view", "/ios-add-screen". Generates an XxxScreen SwiftUI View that resolves the ViewModel via Factory @Injected, observes state, drains events from the ViewModel's AsyncStream in a .task modifier, and delegates rendering to an XxxContent — exactly as documented in ios/ios_clean_architecture.md §11 Screen / Content Pattern. Always asks the user which XxxContent and which ViewModel to use.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add SwiftUI Screen

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_clean_architecture.md` §2 (naming), §10 (`state` / `events` surface), §11 *Screen / Content Pattern → Anatomy*, *Side Effects*, *Navigation*, §13 (Factory). `Read` first; doc wins on drift.

Screen owns three things: ViewModel storage (`@State`), lifecycle-bound state observation, one-time event drain. Everything else delegates to `<Feature>Content`.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits.

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Feature** — lowercase (`userlist`).
- **Content view** *(required)* — `<Feature>Content` must exist; grep to verify; reject missing → route to `/ios-add-content`. Read its parameter list to infer the wiring.
- **ViewModel** *(required)* — `<Feature>ViewModel` must exist; grep to verify; reject missing → route to `/ios-add-view-model`. Read its public surface (`state`, `events`, `on*` functions).
- **Route arguments** — values from the parent `NavigationStack` route (e.g., `userId: UUID`) passed to the ViewModel's `init`.
- **Navigation closures** — `onNavigateXxx(...)` parameters supplied by the parent. Never `NavigationPath` directly.

## Files produced
- `Presentation/feature/<feature>/<Feature>Screen.swift`

No Factory `Container` entry — the Screen owns the VM via `@State`.

## Canonical template (doc §11 *Anatomy → Screen.swift*)

```swift
struct UserListScreen: View {
    @State private var viewModel = UserListViewModel()
    let onNavigateToDetail: (UUID) -> Void

    var body: some View {
        UserListContent(
            state:          viewModel.state,
            onQueryChanged: viewModel.onQueryChanged,
            onUserTap:      { viewModel.onUserTap($0) },
            onRetry:        { Task { await viewModel.onRetry() } }
        )
        .task { await viewModel.onAppear() }
        .task {
            for await event in viewModel.events {
                switch event {
                case .navigateToDetail(let id): onNavigateToDetail(id)
                case .showRetrySnackbar:        break  // defer to snackbar coordinator
                }
            }
        }
    }
}
```

Rules:
- ViewModel stored as `@State private var viewModel = ...` (SwiftUI owns lifetime).
- One `.task` per concern: load + event drain. They can be separate `.task { }` blocks (each runs concurrently and cancels on disappear).
- Navigation closures **first** in the parameter list; ViewModel construction happens inside the View.
- Closure-style passing to Content (`{ Task { await viewModel.x() } }`) for `async` methods; method references (`viewModel.onQueryChanged`) for sync.

**Route-arg variant** — when the VM needs init arguments:
```swift
struct UserDetailScreen: View {
    let userId: UUID
    let onNavigateBack: () -> Void

    @State private var viewModel: UserDetailViewModel

    init(userId: UUID, onNavigateBack: @escaping () -> Void) {
        self.userId = userId
        self.onNavigateBack = onNavigateBack
        _viewModel = State(initialValue: UserDetailViewModel(userId: userId))
    }

    var body: some View { /* … */ }
}
```

**NavigationStack wiring snippet** — print to user after generation; do NOT modify `AppNavHost.swift` automatically.

## Parallelism (mandatory)
- **Prerequisite reads** (`<Feature>Content.swift`, `<Feature>ViewModel.swift`, existing `AppNavHost.swift`) → one message of parallel `Read`s.
- **Slice writes** — `Screen` (+ optional `Route` wrapper if requested) in one message of parallel `Write`s.
- **Multiple Screens in one invocation** → dispatch one `ios-feature-target` subagent per Screen, single message.
- Sequential only: input prompt + final `swift build`.

## Workflow

1. **Read `ios/ios_clean_architecture.md` §2, §10, §11, §13.**
2. **Verify both prerequisites exist** (`Content` + `ViewModel`); reject with pointers if missing.
3. **Read both files** (parallel) and reconcile every Content parameter with a VM member (`state` / `events` / `on*`). If a Content parameter has no VM member, stop and ask.
4. **Ask inputs** (one message).
5. **List target files** for approval.
6. **Write** (`Screen` — and optional route variant if needed).
7. **Verify:** `swift build`.
8. **Print** the `NavigationStack` wiring snippet for the user to integrate.

## Refuse
- Passing ViewModel into Content.
- `@Injected` resolving the VM inside Content (only Screen owns the VM).
- `NavigationPath` / `NavigationLink(value:)` parameters on Screen (use `onNavigateXxx` closures).
- `state` observation via Combine when `@Observable` automatic tracking is documented.
- Reading `events` outside a `.task` (no `Task { }` inside `body`).
- Layout / `switch state` in Screen — push down to Content.
- Multiple `.task` blocks for *the same* concern (split by concern instead).
- `@StateObject` for an `@Observable` VM (use `@State`).
- Inlining navigation actions instead of forwarding `onNavigateXxx`.
