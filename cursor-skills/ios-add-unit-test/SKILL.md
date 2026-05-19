---
name: ios-add-unit-test
description: Use when asked to add unit tests for an iOS class — DataSource, Repository, UseCase, or ViewModel. Triggers on "add unit test", "add unit tests", "write unit tests", "/ios-add-unit-test". Reads ios/ios_testing.md §6 for patterns (Swift Testing @Test/#expect, @MainActor traits for VM tests, fakes preferred over mocks, AsyncStream capture via `for await`). User provides one or more files; if not, the skill asks for a module and identifies which DataSource / Repository / UseCase / ViewModel files lack coverage and adds tests for those.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add Unit Test

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_testing.md` §3 (Stubbing & Mocking — Fakes vs Mocks vs Stubs), §5 (Test Fixtures), §6 (Unit Tests — Swift Testing setup, `@MainActor` discipline, ViewModel + Use Case templates, AsyncSequence capture). `Read` first; doc wins on drift.

Targets: **DataSource**, **Repository**, **UseCase**, **ViewModel** — host-process Swift Testing only (`Tests/<Module>Tests/`). Anything needing the simulator / `UIScreen` / SwiftUI rendering belongs to `/ios-add-ui-test` or `/ios-add-integration-test`.

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Files** — one or more paths.
- **OR module name** — triggers *Coverage Analysis* (below), then a multi-select for confirmed gaps.

## Coverage Analysis (when no file given)

Enumerate testable types by doc §2 naming suffixes, exclude base abstractions, check for sibling test:

```bash
MODULE=<module>
SRC="Packages/$MODULE/Sources/$MODULE"; T="Packages/$MODULE/Tests/${MODULE}Tests"

find "$SRC" -type f \( \
    -name "*RemoteDataSourceImpl.swift" -o -name "*LocalDataSourceImpl.swift" -o -name "*InMemoryCache.swift" \
 -o -name "*RepositoryImpl.swift" -o -name "*UseCase.swift" -o -name "*ViewModel.swift" \
\) -not -name "UseCase.swift" -not -name "FlowUseCase.swift" -not -name "NoParamsUseCase.swift" \
| while read f; do
    c=$(basename "$f" .swift)
    find "$T" -type f -name "${c}Tests.swift" | grep -q . || echo "NO_TEST $f"
  done
```

Present gap list via the input prompt as a multi-select. Never bulk-write without confirmation.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits. Required: `Factory` (already in `Dependencies`); Swift Testing ships with Swift 5.10+ — no extra dependency.

## File layout
Test path mirrors source path. Test struct = `<ClassUnderTest>Tests` (plural — matches Swift Testing convention).

## Templates (doc §6 verbatim — follow exactly)

**Use Case** (doc §6 *Testing Use Cases*):
- One `@Test` per `guard`/`precondition` branch + happy path + repo-failure propagation.
- Fakes for repositories (doc §3 *Avoid Mocking What You Own Too Early*).
- `@Suite` (no need for `.serialized` unless the suite touches Factory).
- `Container.shared.reset()` in `init` when Factory is involved.

**ViewModel** (doc §6 *Testing ViewModels*):
- `@Suite(.serialized) @MainActor struct ...Tests { init() { Container.shared.reset() } ... }`.
- One `@Test` per state transition + per event emission + per public function.
- Drain `events` with `for await event in sut.events.prefix(n) { ... }`.
- `#expect(throws: SomeError.self) { try await ... }` for typed failure assertions.
- No `Task.sleep` as a wait substitute — only when *the test* paces the SUT.

**Repository**:
- Fakes for data sources (preferred); scripted stubs for one-off paths.
- One `@Test` per cache branch + online/offline + clear-on-refresh + `observe*` capture.

**Remote DataSource**:
- In-process `StubURLProtocol` (doc §5 *URLProtocol Stub Fixture*) — registers canned responses per URL.
- **Local DataSource** (SwiftData): push to `/ios-add-integration-test` (needs real `ModelContainer`).

## Fakes over Mocks (doc §3 *Fakes vs Mocks*)

Reuse existing `Fake*` under `Tests/<Module>Tests/Fakes/`. If a fake is needed by **multiple** parallel subagents, write it **once before the fan-out**, never let agents race.

## Parallelism (mandatory and high-value)
- **Coverage scans** → one message of parallel `Bash`/`Grep`.
- **N targets** → **dispatch one `ios-test-target` subagent per target**, single message. Pass each: production path, layer, the template section, fakes to reuse, output path.
- **One-target runs**: parallel `Read` + fake-fixture `Grep` + Factory-binding check in one message.
- **Shared fakes**: write once before fan-out.
- Sequential only: input prompt + shared-fake pre-writes + final `swift test` (or `xcodebuild test -workspace ... -scheme <Module>Tests`).

## Workflow

1. **Read `ios/ios_testing.md` §3, §5, §6.**
2. **Resolve target(s)** — direct files, or run Coverage Analysis + confirm.
3. **Verify SPM deps**; ensure `Container.shared.reset()` is wired into VM-test `init`s.
4. **Pre-write shared fakes** if any target needs them.
5. **For 2+ targets: fan out one `ios-test-target` subagent per target** (single message).
6. **Single target**: write the test file directly.
7. **Verify:** `swift test` from the package root. Fix tests, not production code.
8. **Report** — files created, `@Test` count per file, anything routed elsewhere.

## Refuse
- Simulator-dependent work in unit tests (needs SwiftUI / SwiftData container / XCUITest → reroute).
- Mocking what you own (Use Case → use a Fake repo, not a generated mock).
- Interaction assertions where state assertions work (doc §3).
- Missing `@MainActor` on a ViewModel test suite.
- `XCTest` boilerplate (use Swift Testing).
- `@Suite` without `(.serialized)` when the suite touches `Container.shared`.
- Singular `<Class>Test.swift` (Swift Testing convention is plural `<Class>Tests.swift`).
- One test struct for two production types.
- `Task.sleep` as a substitute for `await` / `prefix(n)`.
- UI tests for a ViewModel (assert `state` + `events` via `prefix(n)`, not rendered UI).
