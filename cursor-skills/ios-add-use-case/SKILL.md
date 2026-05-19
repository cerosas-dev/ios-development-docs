---
name: ios-add-use-case
description: Use when asked to create or add a use case (interactor) for an iOS module. Triggers on "add use case", "create use case", "new interactor", "add interactor", "/ios-add-use-case". Generates a use case in Domain/usecase/ conforming to the documented UseCase / FlowUseCase / NoParamsUseCase protocols, with init-based dependency injection per ios/ios_clean_architecture.md §9. Always asks the user which repositories (and/or other use cases) this use case depends on.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add Use Case

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_clean_architecture.md` §2 (naming), §8 (collaborators), §9 *Base Protocols* + *Concrete Use Cases* + *Composing Use Cases*, §13 (Factory). `Read` first; doc wins on drift.

**When NOT to create** (doc §9): if the ViewModel just calls `repository.method(id:)`, a use case is overkill. Generate one only when there's validation, multi-repo coordination, or a business rule. Confirm before scaffolding a pass-through.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits.

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Name** — PascalCase ending in `UseCase` (`GetUserUseCase`). Reject otherwise.
- **Shape** — `UseCase<Params, Output>` (one-shot, `async throws`) | `FlowUseCase<Params, Output>` (returns `AsyncStream`) | `NoParamsUseCase<Output>` (doc §9).
- **Repositories** *(required)* — list of repo protocols from `Domain/repository/`. Grep to verify; reject missing with pointer to `/ios-add-repository`.
- **Composed use cases** *(optional)* — existing `*UseCase` types to chain (doc §9 *Composing Use Cases*).
- **Helpers** *(optional)* — validators / formatters (e.g., `EmailValidator`).
- **`Params` fields** — fields of the nested `struct Params(...)`. Skip for `NoParamsUseCase`.
- **Return type** — domain type (`User`, `Void`, `[Order]`).

## Files produced
- `Domain/usecase/<Verb><Entity>UseCase.swift` — single file.
- `Domain/usecase/UseCase.swift` — only if base protocols missing (doc §9 *Base Protocols* verbatim).

No Factory `Container` extension — Use Cases are pure structs with `@Injected` dependencies; resolve via `@Injected(\.getUserUseCase)` at the call site, register once in the feature container.

## Canonical template (doc §9 *Concrete Use Cases*)

```swift
struct GetUserUseCase: UseCase {
    struct Params { let userId: UUID }

    @Injected(\.userRepository) private var repository

    func callAsFunction(_ params: Params) async throws -> User {
        try await repository.user(id: params.userId)
    }
}
```

Rules:
- `Params` is **nested** and named exactly `Params`. Callers: `GetUserUseCase.Params(userId: id)`.
- `callAsFunction` returns raw `T` and `throws` on failure. Callers use `try await getUser(.init(userId: id))`.
- Validation via `guard` / `precondition` (doc §9). Throw a domain error rather than asserting.
- Never catch and rewrap inside `callAsFunction`.

Variants — follow doc §9 verbatim:
- **FlowUseCase**: `func callAsFunction(_ params: P) -> AsyncStream<R>`; callers `for await r in useCase(params) { ... }`.
- **NoParamsUseCase**: `func callAsFunction() async throws -> R`; callers `try await useCase()`.
- **Composing**: inject other use cases via `@Injected`; call them as functions.

## Parallelism (mandatory)
- **Prerequisite scans** (`grep Domain/repository/`, `grep Domain/usecase/`, base protocols) → one message of parallel `Grep`s.
- **Base protocols write** — if missing, write `UseCase.swift` **first** (sequential), then fan out.
- **Multiple use cases in one invocation** → dispatch one `ios-feature-target` subagent per use case, single message.
- Sequential only: input prompt + base-protocols write (if missing) + final `swift build`.

## Workflow

1. **Read `ios/ios_clean_architecture.md` §2, §8, §9, §13.**
2. **Verify prerequisites** (every named repo + composed use case exists; base protocols present or write them first).
3. **Ask inputs** (one message).
4. **List target paths** for approval.
5. **Write** (parallel for multiple use cases; base protocols sequentially first if needed).
6. **Verify:** `swift build`.
7. **Suggest:** `/ios-add-view-model`.

## Refuse
- Use case in `Data/` or `Presentation/`.
- Skipping the base protocol (no inline error handling).
- `Params` outside the struct.
- Multiple public methods (one operation per type — doc §9).
- Touching `DataSource` directly (only `Repository` + other use cases).
- Returning `Result<T, Error>` from `callAsFunction` (return `T`, `throw` on failure).
- Annotating with `@MainActor` (use cases are non-isolated).
- Importing `SwiftUI` / `UIKit`.
- Logging inside `callAsFunction` (push to interceptors / analytics service).
