---
name: ios-add-ui-test
description: Use when asked to add UI tests for an iOS SwiftUI Component or Content view. Triggers on "add ui test", "add ui tests", "add content test", "write swiftui ui test", "/ios-add-ui-test". Reads ios/ios_testing.md §8 Screen vs Content Tests for patterns. UI tests target stateless XxxContent views and reusable SwiftUI components ONLY via ViewInspector. SwiftUI Screens are out of scope — they belong to /ios-add-integration-test. User provides one or more files; if not, the skill asks for a module and identifies which Content / Component views lack coverage and adds tests for those.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add UI Test

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_testing.md` §5 (Fixtures), §8 *UI Tests with SwiftUI* + *Screen vs Content Tests* + *Content Test Examples*. `Read` first; doc wins on drift.

Targets: `*Content.swift` and reusable leaf views (`UserRow`, `ErrorBanner`, etc.). **Never** `*Screen.swift` — those route to `/ios-add-integration-test`.

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Files** — one or more paths. Reject any `*Screen.swift` with pointer to `/ios-add-integration-test`.
- **OR module name** — triggers *Coverage Analysis* (below), then a multi-select.

## Coverage Analysis (when no file given)

```bash
MODULE=<module>
SRC="Packages/$MODULE/Sources/$MODULE"; T="Packages/$MODULE/Tests/${MODULE}Tests"

# Content views only
find "$SRC" -type f -name "*Content.swift" | while read f; do
    c=$(basename "$f" .swift)
    find "$T" -type f -name "${c}Tests.swift" | grep -q . || echo "NO_TEST $f"
done

# Reusable components
find "$SRC" -path "*/Presentation/common/components/*.swift" -type f 2>/dev/null | while read f; do
    c=$(basename "$f" .swift)
    find "$T" -type f -name "${c}Tests.swift" | grep -q . || echo "NO_TEST $f"
done
```

Always exclude `*Screen.swift`.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits. Required (under the `TestDependencies` product): `ViewInspector`. **No** `Factory` `Container.shared.reset()` — if you need it, the test is wrong (Content is dependency-free).

## File layout
`Tests/<Module>Tests/Content/<View>Tests.swift`. Mirrors source path. Struct = `<View>Tests`.

## Canonical template (doc §8 *Content Test Examples*)

```swift
import Testing
import ViewInspector
@testable import UserList

@Suite @MainActor
struct UserListContentTests {

    @Test
    func showsEmptyState_whenNoUsers() throws {
        let sut = UserListContent(
            state: .fixture(.empty),
            onQueryChanged: { _ in }, onUserTap: { _ in }, onRetry: {}
        )
        let view = try sut.inspect()
        #expect(throws: Never.self) {
            _ = try view.find(text: "No users yet")
        }
    }

    @Test
    func clickingRetry_invokesOnRetryClosure() throws {
        var retried = false
        let sut = UserListContent(
            state: .fixture(.error("boom")),
            onQueryChanged: { _ in }, onUserTap: { _ in }, onRetry: { retried = true }
        )
        let view = try sut.inspect()
        try view.find(ViewType.Button.self) {
            try $0.labelView().text().string() == "Retry"
        }.tap()
        #expect(retried)
    }
}
```

## Coverage target

Per doc §8 *Screen vs Content Tests* table: **one `@Test` per `#Preview`** for the Content under test, plus one `@Test` per `on*` closure (verifying invocation).

## Selectors

Prefer `accessibilityIdentifier` over searching by text where the label changes with localisation. Tag the root of `XxxContent` (`.accessibilityIdentifier("user_list_content")`), not `XxxScreen`. Fix missing identifiers in production rather than working around.

## Fixtures (doc §5 + §8 *Combining Fixtures and Robots*)

If a Content file has `fileprivate func sampleXxx()` helpers used by `#Preview`, **promote** to `internal func` (same file or shared `<Feature>Previews.swift`) so both `#Preview` and the test share one builder.

## No-robot rule (doc §4 *Robot Pattern → When to Use*)

Content tests stay flat: construct → inspect → assert. Robots earn their keep only on Screen tests (`/ios-add-integration-test`).

## Parallelism (mandatory and high-value)
- **Coverage scans** → one message of parallel `Bash`/`Grep`.
- **N targets** → **dispatch one `ios-test-target` subagent per target**, single message. Pass each: production path, target type (Content vs component), the template section, output path, `#Preview` count to match.
- **Promoting shared `sample*()` fixtures**: do it **once before** the fan-out.
- Sequential only: input prompt + shared-fixture promotion + final `swift test`.

## Workflow

1. **Read `ios/ios_testing.md` §5, §8.**
2. **Resolve target(s)** — reject `*Screen.swift`. Module input → Coverage Analysis + confirm.
3. **Verify SPM deps** (ViewInspector pinned).
4. **Promote shared `sample*()` helpers** if needed (before fan-out).
5. **For 2+ targets: fan out one `ios-test-target` subagent per target** (single message).
6. **Single target**: write the test file directly.
7. **Verify:** `swift test --filter <ViewType>Tests` from the package root.
8. **Report** — files, `@Test` count, `#Preview` parity, `accessibilityIdentifier` additions flagged.

## Refuse
- UI test for `*Screen.swift` → reroute to `/ios-add-integration-test`.
- `Container.shared.reset()` / `@Injected` in a Content test.
- XCUITest (`XCUIApplication`) in a Content test (wrong runner).
- Generated-mock VM — state + closures only.
- `Factory` resolution anywhere in test setup.
- One `@Test` covering multiple states.
- `accessibilityIdentifier` on `XxxScreen` instead of Content root.
- `@ViewBuilder` / `View`-returning fixture helpers (use plain `func`).
- Asserting on layout metrics (use snapshot tests for visual regression).
