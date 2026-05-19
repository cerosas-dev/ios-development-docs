---
name: ios-add-view-model
description: Use when asked to create or add a ViewModel for an iOS SwiftUI screen. Triggers on "add view model", "add viewmodel", "create viewmodel", "new vm", "/ios-add-view-model". Generates an @Observable @MainActor ViewModel together with its UiState (enum or struct) and Event enum surfaced as AsyncStream, following ios/ios_clean_architecture.md §10 (ViewModel) and §11 (SwiftUI Screen-Content pattern). Always asks the user which use cases this ViewModel will invoke.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add ViewModel

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_clean_architecture.md` §1 (UDF), §2 (naming + `Presentation/feature/<feature>/`), §6 (Swift Concurrency, AsyncSequence), §9 (collaborators), §10 *UI State Design* + *Full ViewModel with Events* + *Debouncing User Input* + *Combining Multiple Reactive Sources*, §11 (Screen / Content pattern this VM feeds), §13 (Factory `@Injected`). `Read` first; doc wins on drift.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits. Required: `Factory` (already in `Dependencies`).

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Feature** — lowercase (`userlist`).
- **Use cases** *(required)* — list from `Domain/usecase/`; grep to verify; reject missing.
- **UiState style** — `enum` (mutually exclusive states) | `struct` with `AsyncData<T>` sections (multi-section dashboards) — doc §10.
- **Reactive sources?** — yes/no (yes if any injected use case is `FlowUseCase`/`Observe*`).
- **Init arguments** — list of route-bound values (e.g., `userId: UUID`) injected through the VM's `init`, not Factory.
- **Debounced input?** — yes/no (yes → `AsyncStream` + `Task.sleep(for:)` debounce loop per doc §10).
- **One-time events?** — yes/no (default yes when navigation/snackbar exist).

## Files produced
- `Presentation/feature/<feature>/<Feature>UiState.swift`
- `Presentation/feature/<feature>/<Feature>Event.swift` *(only when events needed)*
- `Presentation/feature/<feature>/<Feature>ViewModel.swift`

No Factory `Container` entry — the Screen stores the VM as `@State` and constructs it directly (route arguments) or resolves via `@Injected` for argument-free VMs.

## Canonical template (doc §10 *Full ViewModel with Events*)

```swift
@Observable
@MainActor
final class UserDetailViewModel {
    private(set) var state: UserDetailUiState = .idle

    @ObservationIgnored @Injected(\.getUserUseCase)    private var getUser
    @ObservationIgnored @Injected(\.updateUserUseCase) private var updateUser

    private let userId: UUID
    private let eventsContinuation: AsyncStream<UserDetailEvent>.Continuation
    let events: AsyncStream<UserDetailEvent>

    init(userId: UUID) {
        self.userId = userId
        (events, eventsContinuation) = AsyncStream<UserDetailEvent>.makeStream(
            bufferingPolicy: .bufferingOldest(1)
        )
    }

    func onAppear() async { await load() }
    func onRetry()  async { await load() }

    private func load() async {
        state = .loading
        do {
            let user = try await getUser(.init(userId: userId))
            state = .success(user)
        } catch {
            state = .error(
                message: error.localizedDescription,
                isRetryable: (error as? URLError) != nil
            )
            eventsContinuation.yield(.showRetrySnackbar)
        }
    }
}
```

**UiState** — `enum` (doc §10 *UI State Design — Enum*) **or** `struct` with `AsyncData<T>` sections (*Struct with AsyncData sections*). If `AsyncData` not in project, create at `Presentation/common/AsyncData.swift` per doc §10.

**Event** — `enum`, one case per event (doc §10 *Full ViewModel with Events*).

**Debounced / combine** variants — doc §10 *Debouncing User Input* + *Combining Multiple Reactive Sources* verbatim.

## Parallelism (mandatory)
- **All slice `Write`s in one message** (`UiState` + `Event` + `ViewModel`).
- **Prerequisite scans** (each named use case, `Factory` import, `AsyncData<T>` presence) → one message of parallel `Grep`s.
- **Multiple ViewModels in one invocation** → dispatch one `ios-feature-target` subagent per VM, single message.
- Sequential only: input prompt + final `swift build`.

## Workflow

1. **Read `ios/ios_clean_architecture.md` §1, §2, §6, §9, §10, §11, §13.**
2. **Verify prerequisites** (use cases exist; Factory registered for each).
3. **Ask inputs** (one message).
4. **List target paths** for approval.
5. **Write** (parallel `Write`s, order: `Event` → `UiState` → `ViewModel`).
6. **Verify:** `swift build`.
7. **Suggest:** `/ios-add-content` then `/ios-add-screen`.

## Refuse
- Exposing mutable state (no `var state` — always `private(set) var state`).
- One-time events on `state` (use `AsyncStream<Event>` with `bufferingOldest(1)`).
- Constructor-injecting a `Repository` (VMs depend on use cases).
- Importing `SwiftUI` (only `@MainActor` from Observation is allowed).
- `ObservableObject` / `@Published` when iOS 17+ baseline is documented (use `@Observable`).
- Mixing UI state and events in one stream.
- Mutating `state` outside of `@MainActor` context.
- `Task { ... }` directly in `init` (kick off work from `onAppear`).
- Storing raw `Result<T, Error>` in `state`.
- Resolving a Factory VM inside another VM (compose use cases instead).
