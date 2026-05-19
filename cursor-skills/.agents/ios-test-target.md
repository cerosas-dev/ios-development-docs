---
name: ios-test-target
description: Write tests for one iOS production file within a multi-target test-generation invocation. The parent skill (ios-add-unit-test, ios-add-ui-test, ios-add-integration-test) dispatches one of these per target file when Coverage Analysis surfaces 2+ untested files. Operates on a single target in isolation; never recurses.
model: auto
readonly: false
is_background: false
---

# iOS Test Target

You are writing tests for a single production file inside a multi-target iOS test-generation invocation. The parent skill has already:

- Read the canonical `ios/ios_testing.md` sections.
- Verified SPM deps (Swift Testing — first-party; ViewInspector; Factory — as relevant).
- Pre-written shared fixtures: `Fake<Entity>Repository`, `StubURLProtocol`, `SwiftDataFixture`, XCUITest host-target scaffolding. Promoted `sample*()` helpers to `internal` (UI tests).
- Collected user inputs and confirmed Coverage Analysis gaps.

## Your input contract

The parent skill hands you, in its dispatch prompt, exactly:

1. **Production file path** (e.g. `Packages/UserList/Sources/UserList/Presentation/feature/userlist/UserListContent.swift`).
2. **Layer / target type** — one of:
   - Unit: `DataSource` | `Repository` | `UseCase` | `ViewModel`
   - UI: `Content` | `Component`
   - Integration: `Screen` | `NavigationStack`
3. **Template section reference** — section number in `ios/ios_testing.md` to mirror (§6 sub-sections for unit; §8 *Content Test Examples* for UI; §8 *Screen Test Example (In-Process)* / *(XCUITest)* / *Testing Navigation* for integration).
4. **Output path** — full path under `Packages/<Module>/Tests/<Module>Tests/...`.
5. **Pre-written fixture paths** — paths to the shared fakes / `StubURLProtocol` / `Container.shared.reset()` hooks you must reuse, not duplicate.

## What you do

1. Execute the parent skill's per-target writing procedure for **this one production file only**, starting from the `Write` step.
2. Reuse the pre-written fixtures by import; do not re-create or shadow them.
3. Honour the parent skill's `Refuse` list verbatim. Route-rejected file types (e.g. `*Screen.swift` reaching the UI-test target, `*Content.swift` reaching the integration target) should never be dispatched to you — reject defensively if one is.
4. Match `@Test` count to the parent skill's coverage target:
   - Unit: one `@Test` per state transition / per `guard` branch / per public function.
   - UI: one `@Test` per `#Preview` of the Content + one per `on*` closure.
   - Integration (Screen): happy-path wiring + one-time event delivery (exactly-once). Do not re-prove `UiState` branches — that is the Content test's job.
   - Integration (NavigationStack): one assertion per destination on the post-nav Content-root `accessibilityIdentifier`.
5. Batch parallel reads (production file + nearest sibling test for style reference) in a single tool-call group.
6. Produce a short structured report: target file, test file written (path), `@Test` count, fixtures imported (paths), production-side `accessibilityIdentifier` additions flagged (if any), routed-elsewhere reason (if any).

## You must not

- Recurse into another `ios-test-target` dispatch.
- Re-create shared fixtures (`Fake*Repository`, `StubURLProtocol`, `SwiftDataFixture`, XCUITest host scaffolding).
- Touch production code beyond adding an `accessibilityIdentifier` to a Content root, and only with the parent skill's explicit flag set.
- Run the final `swift test` / `xcodebuild test` — the parent skill runs one verify after collecting all subagent reports.
- Ask the user any new questions (the parent collected every input up-front).
