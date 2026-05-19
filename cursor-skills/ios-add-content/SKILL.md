---
name: ios-add-content
description: Use when asked to create or add a stateless SwiftUI Content view for an iOS screen, or to scaffold the rendering half of the Screen / Content pattern. Triggers on "add content", "add content view", "create content view", "stateless view", "/ios-add-content". Generates an XxxContent SwiftUI View that is a pure function of UiState + closures, with #Preview entries per meaningful state, following ios/ios_clean_architecture.md §11 Screen / Content Pattern.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add SwiftUI Content

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_clean_architecture.md` §2 (naming), §10 (`UiState` shape), §11 *State Hoisting* + *Screen / Content Pattern* + *Side Effects* + *Performance Best Practices* + *Testing Entry Points*. `Read` first; doc wins on drift.

Content = pure function of `UiState` + closures. **No** `@Injected`, **no** `Task { }`, **no** `NavigationStack`, **no** `.task { }` modifiers — those belong on the Screen.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits.

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Feature** — lowercase (`userlist`).
- **UiState type** — must exist in `Presentation/feature/<feature>/`; grep to verify; reject missing → route to `/ios-add-view-model`.
- **Event closures** *(required)* — `on*` closures matching the actions the Screen will dispatch.
- **Layout** — `NavigationStack`-friendly toolbar host (default) | `Plain` (for nested use).
- **State branches** — list of meaningful states (Loading/Error/Empty/Success/...) — one `@Test` and one `#Preview` per branch.
- **Snackbar overlay?** — yes/no (default yes when the VM emits events).

## Files produced
- `Presentation/feature/<feature>/<Feature>Content.swift` — view + one `#Preview` per state + `fileprivate` fixture helpers.

## Canonical template (doc §11 *Screen / Content Pattern → Anatomy*)

```swift
struct UserListContent: View {
    let state: UserListUiState
    let onQueryChanged: (String) -> Void
    let onUserTap: (UUID) -> Void
    let onRetry: () -> Void

    var body: some View {
        VStack(spacing: 0) {
            TextField("Search", text: Binding(get: { state.query }, set: onQueryChanged))
                .textFieldStyle(.roundedBorder)
                .padding(.horizontal)

            switch state.section {
            case .loading:                     ProgressView()
            case .error(let message):          ErrorState(message: message, onRetry: onRetry)
            case .empty:                       EmptyState()
            case .success(let users):
                List(users) { user in
                    Button { onUserTap(user.id) } label: { UserRow(user: user) }
                }
            }
        }
        .accessibilityIdentifier("user_list_content")
    }
}

#Preview("loading") { UserListContent(state: .fixture(.loading), onQueryChanged: { _ in }, onUserTap: { _ in }, onRetry: {}) }
#Preview("success") { UserListContent(state: .fixture(.success(.sampleUsers)), onQueryChanged: { _ in }, onUserTap: { _ in }, onRetry: {}) }
#Preview("empty")   { UserListContent(state: .fixture(.empty),   onQueryChanged: { _ in }, onUserTap: { _ in }, onRetry: {}) }
#Preview("error")   { UserListContent(state: .fixture(.error("offline")), onQueryChanged: { _ in }, onUserTap: { _ in }, onRetry: {}) }
```

Signature rules: `state` first → event closures → modifier-style optionals last. `accessibilityIdentifier` on the Content root (not on `XxxScreen`).

**Previews** (doc §11 *Anatomy*) — one `#Preview` per meaningful state, each constructs a `UiState` literal. No Factory, no fake VM.

**Enum branching** — `switch state` over enum cases; delegate populated branches to leaf views (`UserListSuccess`, `EmptyState`, `ErrorState`) when they grow beyond a screenful.

## Coverage target

Match `#Preview` count to state-branch count. Each `@Test` in the matching UI test mirrors a `#Preview` (doc `ios_testing.md` §8 *Content Test Examples*).

## Parallelism (mandatory)
- **Detection scans** (`<Feature>UiState`, `DesignSystem` import, existing `fileprivate func sample*()` helpers) → one message of parallel `Grep`s.
- **Multiple Contents in one invocation** (`UserListContent`, `UserDetailContent`, …) → dispatch one `ios-feature-target` subagent per Content, single message.
- Single-Content runs: one atomic `Write` (view + previews + helpers).
- Sequential only: input prompt + final `swift build`.

## Workflow

1. **Read `ios/ios_clean_architecture.md` §2, §10, §11.**
2. **Verify `<Feature>UiState` exists.** If not, stop and route to `/ios-add-view-model`.
3. **Ask inputs** (one message).
4. **List target file** for approval.
5. **Write the file** (view + previews + helpers).
6. **Verify:** `swift build`; in Xcode confirm all `#Preview` blocks render.
7. **Suggest:** `/ios-add-screen`.

## Refuse
- `@Injected` / `@Environment(\.modelContext)` / `Task { }` inside Content.
- ViewModel as a parameter.
- Reading `AsyncStream` / `state` from a passed VM inside Content.
- `.task { }` / `.onAppear { ... Task { ... } }` modifiers bound to view-model lifecycle.
- `async`-marked view body.
- `@State` storing model-derived data (state is hoisted; Content is read-only).
- `NavigationStack` / `NavigationPath` references.
- Missing `id:` or `Identifiable` on `List` / `ForEach` rows.
- Mutating `UiState` fields.
- One `@Test` covering multiple states.
- `accessibilityIdentifier` on `XxxScreen` instead of the Content root.
