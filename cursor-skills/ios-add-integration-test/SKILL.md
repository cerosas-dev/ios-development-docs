---
name: ios-add-integration-test
description: Use when asked to add integration tests for an iOS SwiftUI Screen or NavigationStack flow. Triggers on "add integration test", "add integration tests", "add screen test", "add navigation test", "/ios-add-integration-test". Reads ios/ios_testing.md §7 and §8 Screen vs Content Tests for patterns. Integration tests wire Factory + ViewModel + SwiftUI + Navigation together by resetting the Container with `Container.shared.reset()` and registering fake repositories; for full-flow checks they use XCUITest with launch-argument-controlled fakes. User provides one or more files; if not, the skill asks for a module and identifies which Screen / NavigationStack views lack coverage and adds tests for those.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add Integration Test

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_testing.md` §4 (Robot Pattern), §5 (Fixtures), §7 (Integration Tests — in-memory `ModelContainer`, `StubURLProtocol`, Factory graph), §8 *Screen vs Content Tests* + *Screen Test Example (In-Process)* + *Screen Test Example (XCUITest)* + *Testing Navigation*. `Read` first; doc wins on drift.

Targets: `*Screen.swift` and the file containing `NavigationStack(...)` (typically `AppNavHost.swift`). **Never** `*Content.swift` / leaf components → `/ios-add-ui-test`. Never pure logic → `/ios-add-unit-test`.

Doc §8: "Default to Content tests. Push all `UiState`-coverage assertions down to the Content layer. Reserve Screen tests for the wiring you cannot verify any other way."

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Files** — one or more paths. Reject `*Content.swift` with pointer to `/ios-add-ui-test`.
- **OR module name** — triggers *Coverage Analysis* (below), then a multi-select.

## Coverage Analysis (when no file given)

```bash
MODULE=<module>
SRC="Packages/$MODULE/Sources/$MODULE"; T="Packages/$MODULE/Tests/${MODULE}Tests"

# Screens (Route wrappers excluded)
find "$SRC" -type f -name "*Screen.swift" | while read f; do
    c=$(basename "$f" .swift)
    find "$T" -type f -name "${c}Tests.swift" | grep -q . || echo "NO_TEST $f"
done

# NavigationStack hosts
grep -rl "NavigationStack(" "$SRC" | while read f; do
    c=$(basename "$f" .swift)
    find "$T" -type f -name "${c}Tests.swift" | grep -q . || echo "NO_TEST $f"
done
```

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits. Required (under `TestDependencies`): `ViewInspector` (in-process) and/or an XCUITest target (out-of-process). `Factory` is already in `Dependencies`.

## One-time setup (write if missing)

- `Tests/<Module>Tests/Fakes/Fake<Entity>Repository.swift` — hand-rolled fake conforming to the production protocol. Shared across tests, written **before** any fan-out.
- `Tests/<Module>Tests/Fixtures/StubURLProtocol.swift` — per `ios_testing.md` §5 *URLProtocol Stub Fixture* (only needed when the Screen exercises the network through real data sources).
- `<App>UITests/<App>UITests.swift` — XCUITest host target wired with `app.launchArguments = ["UITEST_MODE", ...]` per `ios_testing.md` §8 *Screen Test Example (XCUITest)*. App `init` reads launch args and registers fakes into `Container.shared`.

## File layout
- In-process: `Tests/<Module>Tests/Screen/<Screen>Tests.swift`.
- XCUITest: `<App>UITests/<Screen>UITests.swift`.

## Canonical template (doc §8 *Screen Test Example (In-Process)*)

```swift
import Testing
import ViewInspector
import Factory
@testable import UserList

@Suite(.serialized) @MainActor
struct UserListScreenTests {

    init() {
        Container.shared.reset()
        Container.shared.userRepository.register {
            InMemoryUserRepository(items: [.fixture, .fixture(name: "Bob")])
        }
    }

    @Test
    func screenRendersUsersFromInjectedRepository() async throws {
        var navigatedTo: UUID?
        let sut = UserListScreen(onNavigateToDetail: { navigatedTo = $0 })

        let view = try sut.inspect()
        try await view.callOnAppear()

        let list = try view.find(ViewType.List.self)
        #expect(try list.count == 2)

        try view.find(ViewType.Button.self) { _ in true }.tap()
        #expect(navigatedTo != nil)
    }

    @Test
    func failureEmitsRetrySnackbarEventExactlyOnce() async throws {
        Container.shared.userRepository.register {
            FailingUserRepository(error: URLError(.notConnectedToInternet))
        }
        let sut = UserListScreen(onNavigateToDetail: { _ in })

        let view = try sut.inspect()
        try await view.callOnAppear()

        // VM `events` is a one-shot stream — verify exactly-once on the VM directly
        // when the Screen-level signal is hard to observe from the View tree.
    }
}
```

**XCUITest variant** (doc §8 *Screen Test Example (XCUITest)*):
```swift
@Suite(.serialized) @MainActor
final class UserListScreenUITests {
    var app: XCUIApplication!

    init() {
        app = XCUIApplication()
        app.launchArguments = ["UITEST_MODE", "UITEST_FAKES_USERS_TWO"]
        app.launch()
    }

    @Test
    func userListShowsTwoSeededUsers() {
        UserListRobot(app)
            .assertUserVisible(name: "Alice")
            .assertUserVisible(name: "Bob")
            .tapUser(named: "Alice")
            .assertDetailVisible(name: "Alice")
    }
}
```

## NavigationStack test template (doc §8 *Testing Navigation*)

In-process: inspect the `NavigationStack`'s `NavigationPath` after a simulated tap and assert the expected `Route` value was appended. Out-of-process: tap the destination in XCUITest and `waitForExistence(timeout:)` on the next screen's accessibility identifier.

## Coverage target (doc §8 *Screen vs Content Tests* table)

Per Screen: **(1) happy-path wiring + (2) one-time event delivery (exactly-once)**. Do not re-prove `UiState` branches — that's the Content test's job (doc §8: *"Push all `UiState`-coverage assertions down to the Content layer"*).

## Robot Pattern (doc §4 + §8)

When a Screen has 2+ tests with the same interactions, extract a Robot under `Tests/<Module>Tests/Robots/<Feature>Robot.swift`. Two flavours: in-process Robot wrapping `ViewInspector`, out-of-process Robot wrapping `XCUIApplication`. Chain robots for multi-screen flows (doc §4 *Chaining Robots for Multi-Screen Flows*).

## Parallelism (mandatory and high-value)
- **Coverage scans** → one message of parallel `Bash`/`Grep`.
- **One-time setup writes** (`Fake<Entity>Repository`, `StubURLProtocol`, XCUITest host scaffolding) — if all missing, write in one message of parallel `Write`s.
- **N targets** → **dispatch one `ios-test-target` subagent per target**, single message. Pass each: production path, the template section, fake repo paths (pre-written), `Container` reset hook, output path.
- **Shared `Fake*Repository`**: write **once before** the fan-out; never let agents race to write them.
- Sequential only: input prompt + one-time/shared writes + final `swift test` (in-process) and/or `xcodebuild test -workspace ... -scheme <App>UITests` (XCUITest).

## Workflow

1. **Read `ios/ios_testing.md` §4, §5, §7, §8.**
2. **Resolve target(s)** — reject `*Content.swift`. Module input → Coverage Analysis + confirm.
3. **Verify SPM deps + one-time setup** (fakes, `StubURLProtocol`, XCUITest scaffolding); write missing in parallel.
4. **Pre-write shared fakes** for every repository the target Screens depend on.
5. **For 2+ targets: fan out one `ios-test-target` subagent per target** (single message).
6. **Single target**: write the test file directly.
7. **Verify:** `swift test --filter Screen` from the package root, and `xcodebuild test -scheme <App>UITests` if XCUITest variants exist.
8. **Report** — files, `@Test` count, accessibility-identifier additions flagged.

## Refuse
- Integration test for `*Content.swift` → reroute to `/ios-add-ui-test`.
- ViewInspector for a pure-logic test → reroute to `/ios-add-unit-test`.
- Re-asserting `UiState` branches already covered by Content tests.
- Generated-mock VMs — real VM + fake repository registered via `Container.shared.<x>.register { ... }`.
- Hand-built `UiState` passed through `XxxScreen` (that's a Content test).
- Skipping `Container.shared.reset()` in suite `init`.
- `accessibilityIdentifier` on `XxxScreen` (belongs on Content root).
- Interaction assertions where state assertions work (doc §3).
- NavigationStack test in a feature module (belongs in `App/` or whichever module owns the `NavigationStack`).
- `@MainActor.run` wrappers as a substitute for `@MainActor`-isolating the suite.
- Hitting the real network (always stub `URLProtocol`).
