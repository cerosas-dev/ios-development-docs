# iOS Testing Guide

> A comprehensive reference for testing iOS applications using industry-standard tools and practices — covering the testing pyramid, TDD, unit tests, integration tests, UI tests with SwiftUI and XCUITest, and snapshot tests with swift-snapshot-testing. Standardised on the **Swift Testing** framework (`@Test` / `#expect`) for unit and integration tests.

## Table of Contents

1. [The Testing Pyramid](#1-the-testing-pyramid)
2. [Test-Driven Development (TDD)](#2-test-driven-development-tdd)
3. [Stubbing and Mocking](#3-stubbing-and-mocking)
4. [Robot Pattern](#4-robot-pattern)
5. [Test Fixtures](#5-test-fixtures)
6. [Unit Tests](#6-unit-tests)
7. [Integration Tests](#7-integration-tests)
8. [UI Tests with SwiftUI](#8-ui-tests-with-swiftui)
9. [Snapshot Tests](#9-snapshot-tests)

---

## 1. The Testing Pyramid

### What is the Testing Pyramid?

The Testing Pyramid is a framework for thinking about how many tests to write at each level of abstraction. Coined by Mike Cohn and later refined by every mobile platform's testing community, it arranges tests into three tiers — Unit, Integration, and UI — ordered from fastest/cheapest at the bottom to slowest/most expensive at the top.

```
         ╱─────╲          UI tests (XCUITest)
        ╱       ╲         Few, slow, brittle, end-to-end
       ╱─────────╲
      ╱           ╲       Integration tests (Swift Testing + ModelContainer + URLProtocol)
     ╱             ╲      Some, mid-speed, wire two or more units together
    ╱───────────────╲
   ╱                 ╲    Unit tests (Swift Testing)
  ╱                   ╲   Many, fast, isolated, pure logic
 ╱─────────────────────╲
```

The lower the tier, the more tests you should have. A healthy iOS project might land at ~70% unit, ~20% integration, ~10% UI by count.

### Why Follow the Pyramid?

- **Feedback speed.** Unit tests run in milliseconds; UI tests run in seconds-to-minutes. Inverting the pyramid (lots of UI tests, few unit tests) means catching regressions only after long CI cycles.
- **Failure clarity.** A failing unit test points at one class. A failing UI test could be anywhere in the system.
- **Stability.** UI tests are sensitive to animation timing, simulator state, and screen sizes. Unit tests aren't.
- **Cost.** A unit test suite of 10,000 tests can finish in under a minute. A UI test suite of 10,000 tests would take a working day.

### When to Write Which Test?

| Layer | What to test | Tool | Why |
|-------|--------------|------|-----|
| Domain (UseCases) | Business rules, orchestration | Swift Testing | Pure Swift, sub-millisecond execution |
| Data (DataSources, Repositories) | Mapping, caching, error translation | Swift Testing + URLProtocol stub or in-memory `ModelContainer` | Boundary contracts |
| Presentation (ViewModels) | State transitions, event emission | Swift Testing + Factory reset + fakes | Verifies UDF loop |
| UI (Content views) | Rendering given UiState | Swift Testing + ViewInspector | In-process, no simulator |
| End-to-end | Navigation flows, deep links | XCUITest | Real user paths |
| Visual regression | Per-state pixel diffs | swift-snapshot-testing | Catch UI drift |

### iOS-Specific Pyramid

iOS hosts two test-runner shapes — *unit-style* (`@Test`, in-process) and *UI-style* (XCUITest, out-of-process via a host app). Swift Testing covers the first three tiers; XCUITest covers the top. Snapshot tests sit alongside as a parallel "visual" track that pairs with any of the three tiers.

Avoid mixing concerns across tiers: a unit test should never need a simulator; a UI test should never assert on a `URLSession` mock.

---

## 2. Test-Driven Development (TDD)

### What is TDD?

A discipline: write the failing test first, write only enough code to make it pass, then refactor. Three steps, sometimes called Red-Green-Refactor:

1. **Red** — write a test that fails because the production code doesn't exist (or does the wrong thing).
2. **Green** — write the simplest code that makes the test pass.
3. **Refactor** — clean up duplication and naming with the test as a safety net.

TDD is not about *covering* code with tests; it's about using tests to drive the design.

### Why Use TDD?

- **Design feedback.** Hard-to-test code is hard-to-use code. TDD surfaces that pain early.
- **Confidence to refactor.** A regression breaks a red test; you fix it without fear.
- **Documentation.** The test suite reads as a specification.
- **Pace.** Counter-intuitively, TDD often *speeds up* feature work by eliminating the long debugging tail.

### When to Use TDD?

For business logic with predictable inputs and outputs — Use Cases, Repositories, ViewModels, mappers. For exploratory UI work or one-off scripts, classical test-after is fine.

### The TDD Cycle in Swift — Full Example

We'll add a `CalculatePriceUseCase` that totals a cart, applies a discount strategy, and caps the result at `$1000`.

#### Red

```swift
import Testing
@testable import Checkout

@Suite struct CalculatePriceUseCaseTests {

    @Test
    func totalsLineItemsWithoutDiscount() throws {
        let sut = CalculatePriceUseCase()
        let cart = Cart(items: [
            CartItem(unitPriceCents: 1_000, quantity: 2),
            CartItem(unitPriceCents:   500, quantity: 1),
        ])

        let total = try sut(.init(cart: cart, discount: NoDiscount()))

        #expect(total == Money(cents: 2_500))
    }
}
```

Compile fails — `CalculatePriceUseCase` doesn't exist. That's red.

#### Green

```swift
struct CalculatePriceUseCase {
    struct Params {
        let cart: Cart
        let discount: DiscountStrategy
    }
    func callAsFunction(_ params: Params) throws -> Money {
        Money(cents: params.cart.items.reduce(0) { $0 + $1.unitPriceCents * $1.quantity })
    }
}
```

The simplest thing that works. The test passes. Green.

#### Red (add the next behaviour)

```swift
@Test
func appliesDiscount() throws {
    let sut = CalculatePriceUseCase()
    let cart = Cart(items: [CartItem(unitPriceCents: 1_000, quantity: 1)])

    let total = try sut(.init(cart: cart, discount: PercentageOff(percent: 0.10)))

    #expect(total == Money(cents: 900))
}
```

Run — fails. Discount isn't applied. Red.

#### Green

```swift
func callAsFunction(_ params: Params) throws -> Money {
    let subtotal = params.cart.items.reduce(0) { $0 + $1.unitPriceCents * $1.quantity }
    let discountCents = params.discount.discountCents(forSubtotalCents: subtotal)
    return Money(cents: subtotal - discountCents)
}
```

#### Red (cap at $1000)

```swift
@Test
func capsAtOneThousandDollars() throws {
    let sut = CalculatePriceUseCase()
    let cart = Cart(items: [CartItem(unitPriceCents: 200_000, quantity: 1)])

    let total = try sut(.init(cart: cart, discount: NoDiscount()))

    #expect(total == Money(cents: 100_000))
}
```

#### Green + Refactor

```swift
private enum Limits {
    static let maxCents = 100_000
}

func callAsFunction(_ params: Params) throws -> Money {
    let subtotal = params.cart.items.reduce(0) { $0 + $1.unitPriceCents * $1.quantity }
    let discounted = subtotal - params.discount.discountCents(forSubtotalCents: subtotal)
    return Money(cents: min(discounted, Limits.maxCents))
}
```

Three tests, three behaviours, no untested edge case. The cap, the discount, and the totalling are each pinned to a specific test that fails if a future refactor breaks the rule.

### Swift Testing Cheatsheet

| Construct | Purpose |
|-----------|---------|
| `@Test` | Marks a function as a test. |
| `@Test(arguments: …)` | Parameterised test — one row per argument. |
| `@Suite` | Marks a struct/class as a test suite, optionally with traits. |
| `@Suite(.serialized)` | Runs tests in the suite one at a time. Required when sharing global state. |
| `#expect(condition)` | Records a failure if false, continues. |
| `#require(condition)` | Throws and aborts the test if false. |
| `#expect(throws: SomeError.self) { … }` | Asserts that the closure throws an error of the given type. |
| `Issue.record("message")` | Records a custom failure without an `#expect`. |

### Common Mistakes

- **Writing five tests before any production code.** That's batching reds — you lose the feedback loop. One red, one green, one refactor at a time.
- **Skipping refactor.** Green is not the end — duplication and naming get worse without it.
- **Testing implementation details.** A test that breaks when you rename a private function is a test that owns a knob it shouldn't.
- **Tautological tests.** `#expect(sut.value == 5)` after `sut.value = 5` proves nothing.

---

## 3. Stubbing and Mocking

### What are Stubbing and Mocking?

Both are ways of replacing a collaborator in a test with a controlled stand-in. They differ in *what they observe*:

- **Stub** — pre-programmed responses to method calls. *"When asked for the user, return this fixture."*
- **Mock** — same pre-programmed responses, plus assertions on how the collaborator was called. *"When asked for the user, return this fixture, and the test fails if the call wasn't made."*
- **Fake** — a working alternate implementation. *"Use an in-memory dictionary instead of SwiftData."* No pre-programming.

In Swift, all three are usually hand-written conformances of a protocol owned by your code.

### Why Use Them?

Real dependencies make tests slow, flaky, or both. Replacing them with stubs/mocks/fakes:

- Removes the network, the filesystem, and the simulator from the test path.
- Lets you control edge cases (errors, empty data) that real systems make hard to reproduce.
- Cuts test execution time from seconds to microseconds.

### Stub vs Mock vs Fake — When to Use Which

| Use | When |
|-----|------|
| **Stub** | The collaborator's *output* matters, not the call pattern. (`return [item]` → assert ViewModel state.) |
| **Mock** | The fact of the call *is* the assertion. (Analytics tracker; navigation router.) Use sparingly. |
| **Fake** | The collaborator has logic worth exercising. (In-memory repository that supports add/remove/query.) |

Default to **fakes** for repositories, data sources, and services with non-trivial logic. Reach for stubs when fakes would be overkill. Reach for mocks only when *call-occurred-ness* is the property under test.

### Hand-Rolled Stubs

```swift
struct StubFeedRepository: FeedRepository {
    let result: Result<[FeedItem], Error>
    func feed() async throws -> [FeedItem] { try result.get() }
    func item(id: UUID) async throws -> FeedItem { fatalError("not used in this test") }
    func refresh() async throws { fatalError("not used in this test") }
}

@Test
func successPathRendersItems() async {
    Container.shared.feedRepository.register {
        StubFeedRepository(result: .success([.fixture, .fixture]))
    }
    let sut = FeedViewModel()
    await sut.onAppear()
    #expect(sut.state == .success([.fixture, .fixture]))
}
```

Methods that aren't exercised in the test `fatalError` — an explicit signal if a future refactor accidentally calls them.

### Throwing from Stubs

```swift
struct StubFeedRepository: FeedRepository {
    enum StubError: Error { case offline }
    func feed() async throws -> [FeedItem] { throw StubError.offline }
    func item(id: UUID) async throws -> FeedItem { fatalError() }
    func refresh() async throws { fatalError() }
}

@Test
func errorPathRendersError() async {
    Container.shared.feedRepository.register { StubFeedRepository() }
    let sut = FeedViewModel()
    await sut.onAppear()
    if case .error = sut.state { } else {
        Issue.record("expected .error, got \(sut.state)")
    }
}
```

### Spies / Hand-Rolled Mocks

```swift
final class SpyAnalytics: AnalyticsService {
    private(set) var trackedEvents: [AnalyticsEvent] = []
    func track(_ event: AnalyticsEvent) {
        trackedEvents.append(event)
    }
}

@Test
func placingOrderTracksAnalytics() async throws {
    let spy = SpyAnalytics()
    Container.shared.analyticsService.register { spy }
    // … exercise the use case …

    #expect(spy.trackedEvents == [.orderPlaced(orderId: order.id, total: order.total)])
}
```

A spy is a mock that records rather than verifying inline. It's the most flexible "mock" shape and the easiest to read after the fact.

### Verifying Arguments and Call Counts

```swift
final class CountingFeedRemoteDataSource: FeedRemoteDataSource {
    private(set) var fetchCallCount = 0
    private(set) var fetchedIds: [UUID] = []
    var stubbedDetail: FeedItemDto = .fixture

    func fetch() async throws -> [FeedItemDto] {
        fetchCallCount += 1
        return [.fixture]
    }

    func fetch(id: UUID) async throws -> FeedItemDto {
        fetchedIds.append(id)
        return stubbedDetail
    }
}

@Test
func repositoryDeduplicatesIdLookups() async throws {
    let spy = CountingFeedRemoteDataSource()
    Container.shared.feedRemoteDataSource.register { spy }
    let sut = FeedRepositoryImpl()

    _ = try await sut.item(id: testId)
    _ = try await sut.item(id: testId)

    #expect(spy.fetchedIds == [testId])  // dedup — only one network call
}
```

### Common Patterns

#### Result-by-call

When a stub needs to vary across calls in a single test:

```swift
final class ScriptedFeedRepository: FeedRepository {
    var feedResults: [Result<[FeedItem], Error>]
    func feed() async throws -> [FeedItem] {
        defer { if feedResults.count > 1 { feedResults.removeFirst() } }
        return try feedResults[0].get()
    }
    func item(id: UUID) async throws -> FeedItem { fatalError() }
    func refresh() async throws { fatalError() }
}

@Test
func retrySucceedsAfterTransientFailure() async {
    let repo = ScriptedFeedRepository(feedResults: [
        .failure(URLError(.timedOut)),
        .success([.fixture])
    ])
    Container.shared.feedRepository.register { repo }
    let sut = FeedViewModel()

    await sut.onAppear()   // fails
    await sut.onRetry()    // succeeds

    #expect(sut.state == .success([.fixture]))
}
```

#### Async sequences

```swift
final class StubObserveSession: ObserveSessionUseCase {
    let sessions: [Session?]
    func callAsFunction(_ params: Params) -> AsyncStream<Session?> {
        AsyncStream { continuation in
            Task {
                for s in sessions { continuation.yield(s) }
                continuation.finish()
            }
        }
    }
}
```

### Prefer State Assertions Over Interaction Assertions

A common smell: tests that assert *"call X happened with args Y"* when they could assert *"the observable result of the call is Z"*. State assertions are far more refactor-robust:

```swift
// ❌ Interaction — breaks when you refactor the call path
#expect(repo.fetchCallCount == 1)

// ✅ State — survives refactors, captures real outcome
#expect(viewModel.state == .success(items))
```

Reserve interaction assertions for cases where *the call is the side effect being tested* (analytics, push notifications, deep-link emission).

### Avoid Mocking What You Own Too Early

Don't generate a stub for every protocol on first sight. If your `UserRepository` has one implementation and zero strong reason to vary, a fake might be premature. Build the production code, find the seam your test actually needs, then add the protocol.

### Fake vs Stub vs Mock — Worked Example

```swift
// Fake: working alternate implementation
final class InMemoryFeedRepository: FeedRepository {
    private var items: [UUID: FeedItem] = [:]
    init(items: [FeedItem] = []) { items.forEach { self.items[$0.id] = $0 } }
    func feed() async throws -> [FeedItem] { Array(items.values) }
    func item(id: UUID) async throws -> FeedItem {
        guard let item = items[id] else { throw FeedError.notFound }
        return item
    }
    func refresh() async throws { /* no-op */ }
    func seed(_ items: [FeedItem]) { items.forEach { self.items[$0.id] = $0 } }
}

// Stub: canned response
struct StubFeedRepository: FeedRepository {
    let stubbed: Result<[FeedItem], Error>
    func feed() async throws -> [FeedItem] { try stubbed.get() }
    func item(id: UUID) async throws -> FeedItem { fatalError() }
    func refresh() async throws { fatalError() }
}

// Mock/spy: records calls
final class RecordingFeedRepository: FeedRepository {
    private(set) var feedCalls = 0
    private(set) var itemCalls: [UUID] = []
    private(set) var refreshCalls = 0
    func feed() async throws -> [FeedItem] { feedCalls += 1; return [] }
    func item(id: UUID) async throws -> FeedItem { itemCalls.append(id); return .fixture }
    func refresh() async throws { refreshCalls += 1 }
}
```

### Mockingbird / Cuckoo (Briefly)

For projects with a large protocol surface, mock-generation libraries (Mockingbird, Cuckoo) can save typing. Trade-offs:

- ➕ Less boilerplate.
- ➕ Auto-generated argument capture.
- ➖ Extra build-time step and dependency.
- ➖ Generated mocks are interaction-oriented by default — encourages the wrong style.
- ➖ Hides the test-double type from your codebase, hurting discoverability.

This doc's recommendation: prefer hand-rolled fakes; reach for a generator only when the typing cost is genuinely painful (3+ large protocols per feature).

### Best Practices

- One fake per protocol, in `Tests/<Module>Tests/Fakes/`. Reuse across tests.
- Make `register { ... }` the only place a fake is wired in — never inject by hand into a production ctor.
- Reset the Factory container in each suite's `init`: `Container.shared.reset()`.
- Default missing methods to `fatalError("not used in this test")` — documents what *is* used.

---

## 4. Robot Pattern

### What is the Robot Pattern?

A test-author abstraction over the *act of interacting with a screen*. Instead of writing `app.buttons["Sign in"].tap()` in every test, you write:

```swift
LoginRobot(app).enterCredentials(email: "x@y.com", password: "secret").tapSignIn()
```

The robot owns the "what selector identifies the sign-in button"; your tests own *the user intent*. When the button gets re-skinned with a different accessibility identifier, you fix the robot, not 30 tests.

### Why Use the Robot Pattern?

- **DRY.** Selectors, sleeps, and tap sequences live once.
- **Readable.** A test reads as a story: *"sign in, see the feed, tap an item, see the detail."*
- **Refactor-safe.** Selector changes touch one file.
- **Two-flavour reuse.** The same robot abstraction works in-process (ViewInspector) and out-of-process (XCUITest).

### When to Use the Robot Pattern?

For every Content / Screen test that does more than one action. A one-tap test gets clutter from a robot; a four-step sign-in flow gets relief.

### How to Design a Good Robot

- **One robot per screen.** `LoginRobot`, `FeedRobot`, `FeedDetailRobot`.
- **Verbs do, nouns assert.** `tapSignIn()` performs; `assertErrorBanner(showing message: String)` checks.
- **Method chaining.** Each action returns `Self` (or the next robot if it navigates) so calls compose into a single expression.
- **No XCTest/ViewInspector primitives leak.** The test file shouldn't import `XCTest` for selectors — only the robot does.

### Defining a Robot — XCUITest Flavour

```swift
final class LoginRobot {
    private let app: XCUIApplication

    init(_ app: XCUIApplication) { self.app = app }

    @discardableResult
    func enterEmail(_ value: String) -> Self {
        let field = app.textFields["loginEmailField"]
        field.tap()
        field.typeText(value)
        return self
    }

    @discardableResult
    func enterPassword(_ value: String) -> Self {
        let field = app.secureTextFields["loginPasswordField"]
        field.tap()
        field.typeText(value)
        return self
    }

    @discardableResult
    func tapSignIn() -> FeedRobot {
        app.buttons["loginSignInButton"].tap()
        return FeedRobot(app)
    }

    @discardableResult
    func assertSignInDisabled(_ disabled: Bool = true) -> Self {
        let button = app.buttons["loginSignInButton"]
        #expect(button.isEnabled == !disabled)
        return self
    }
}
```

Notes:
- The robot exposes `enterEmail`, `enterPassword`, `tapSignIn` — verbs the test uses.
- `tapSignIn()` returns `FeedRobot` because tapping it navigates to the feed.
- Assertion methods chain with `Self` so they can be inlined in flows.

### Using a Robot in a Test

```swift
@Suite(.serialized) @MainActor
final class LoginFlowTests {
    var app: XCUIApplication!

    init() {
        app = XCUIApplication()
        app.launchArguments = ["UITEST_MODE"]
        app.launch()
    }

    @Test
    func signInWithValidCredentialsLandsOnFeed() async throws {
        LoginRobot(app)
            .enterEmail("user@example.com")
            .enterPassword("hunter2")
            .tapSignIn()
            .assertFeedVisible()
    }

    @Test
    func signInButtonDisabledUntilFormValid() async throws {
        LoginRobot(app)
            .assertSignInDisabled()
            .enterEmail("user@example.com")
            .assertSignInDisabled()
            .enterPassword("hunter2")
            .assertSignInDisabled(false)
    }
}
```

The test reads as English. Selectors don't appear; failure timing doesn't appear; sleeps don't appear.

### Chaining Robots for Multi-Screen Flows

```swift
@Test
func feedToDetailToBack() async throws {
    LoginRobot(app)
        .enterEmail("user@example.com")
        .enterPassword("hunter2")
        .tapSignIn()                            // → FeedRobot
        .assertItemsVisible(count: 10)
        .tapItem(at: 0)                         // → FeedDetailRobot
        .assertTitleVisible("First post")
        .tapBack()                              // → FeedRobot
        .assertItemsVisible(count: 10)
}
```

When a robot returns a different robot, you encode the screen graph in the type system.

### In-Process Robot — ViewInspector Flavour

The same shape, applied to a stateless Content View:

```swift
import ViewInspector

final class FeedContentRobot {
    private let view: InspectableView<ViewType.View<FeedContent>>

    init(_ content: FeedContent) throws {
        self.view = try content.inspect()
    }

    @discardableResult
    func assertRendersLoading() throws -> Self {
        _ = try view.find(ViewType.ProgressView.self)
        return self
    }

    @discardableResult
    func assertRendersItems(count: Int) throws -> Self {
        let list = try view.find(ViewType.List.self)
        #expect(try list.count == count)
        return self
    }

    @discardableResult
    func tapRetry() throws -> Self {
        try view
            .find(ViewType.Button.self) { try $0.labelView().text().string() == "Retry" }
            .tap()
        return self
    }
}
```

Used like:

```swift
@Test
func contentRendersErrorWithRetry() throws {
    var retried = false
    let content = FeedContent(
        state: .error(message: "Offline", isRetryable: true),
        onRetry: { retried = true },
        onSelect: { _ in }
    )

    try FeedContentRobot(content).tapRetry()

    #expect(retried)
}
```

### Common Mistakes

- **Robot returns `Void` from actions.** Breaks chaining; tests get verbose. Always return `Self` or the next robot.
- **Selectors leak into tests.** The whole point is that they don't.
- **Putting assertions on private robot state.** Assertions belong in robot methods (`assertX`) so they read like the actions do.
- **One mega-robot for the whole app.** Per-screen robots stay small; mega-robots become spaghetti.

### Best Practices

- Robot files live in `Tests/<Module>Tests/Robots/<Screen>Robot.swift`.
- Pair every accessibility identifier in production (`.accessibilityIdentifier("loginSignInButton")`) with a robot constant — keep the strings in one named place.
- Robots should expose *user-meaningful* methods. `enterEmail` is good; `tapTextField(at: 0)` is not.

---

## 5. Test Fixtures

### What are Test Fixtures?

Reusable, named test data. Instead of constructing a `FeedItem` from scratch in every test, you have `FeedItem.fixture` that returns a sensible default; instead of seeding a SwiftData store inline, you have a `SwiftDataFixture` that produces an in-memory `ModelContainer` with a known set of rows.

### Why Use Test Fixtures?

- **Less noise.** Tests focus on the *delta* — what's different about this scenario — rather than the boilerplate of building a complete object.
- **One place to evolve.** When `FeedItem` gains a new required field, you add the default to the fixture once, not in every test.
- **Readable scenarios.** Fixtures named for what they *represent* (`Order.pendingFixture`, `Order.refundedFixture`) document business cases.

### When to Use Test Fixtures?

For any value type or persistent entity you instantiate in three or more tests. Below that, inline construction is fine.

### How to Choose the Right Fixture Type

| Fixture style | When |
|---------------|------|
| **Static property** (`Order.fixture`) | Single canonical instance is enough for most tests. |
| **Builder method** (`Order.fixture(quantity: 3)`) | Tests vary one or two fields. |
| **Object-mother enum** (`OrderFixtures.refunded`) | Multiple named variants. |
| **Suite trait** (`@Suite(.feedFixtures)`) | The whole suite shares a setup. |
| **In-memory container** (`SwiftDataFixture.empty()`) | Persistence tests. |
| **`URLProtocol` stub** | Network tests. |

### Object-Mother Pattern

```swift
extension FeedItem {
    static let fixture = FeedItem(
        id: UUID(uuidString: "11111111-1111-1111-1111-111111111111")!,
        title: "Hello, world",
        publishedAt: Date(timeIntervalSince1970: 0)
    )

    static func fixture(
        id: UUID = fixture.id,
        title: String = fixture.title,
        publishedAt: Date = fixture.publishedAt
    ) -> FeedItem {
        FeedItem(id: id, title: title, publishedAt: publishedAt)
    }
}
```

Used as:

```swift
let one = FeedItem.fixture
let withTitle = FeedItem.fixture(title: "Different")
```

The default `fixture` is the *most boring* possible value; specific tests override only the fields they care about.

#### Object-Mother for Business Variants

```swift
enum OrderFixtures {
    static let pending = Order(
        id: UUID(),
        state: .pending,
        items: [.fixture],
        total: Money(cents: 1_000)
    )

    static let refunded = Order(
        id: UUID(),
        state: .refunded,
        items: [.fixture],
        total: Money(cents: 1_000),
        refundedAt: Date(timeIntervalSince1970: 0)
    )

    static let large = Order(
        id: UUID(),
        state: .completed,
        items: Array(repeating: .fixture, count: 50),
        total: Money(cents: 50_000)
    )
}
```

Tests read as `OrderFixtures.refunded` — the name carries the business meaning.

### Fixture Naming and Structure

- Files live in `Tests/<Module>Tests/Fixtures/<Type>+Fixtures.swift`.
- Static defaults use the name `fixture` (singular).
- Builders take the same parameters as the type's `init`, defaulting to `fixture`'s values.
- Named variants use *what they represent*, not *what they contain*.
  - ✅ `OrderFixtures.refunded`
  - ❌ `OrderFixtures.orderWithRefundedAtDateAndRefundReason`

### `@Suite` Traits as Reusable Setup

Swift Testing's `SuiteTrait` mechanism lets a suite carry shared setup:

```swift
struct FeedRepositoryFixtureTrait: SuiteTrait {
    func prepare(for suite: Suite) async throws {
        Container.shared.reset()
        let repo = InMemoryFeedRepository(items: [.fixture, .fixture(title: "Second")])
        Container.shared.feedRepository.register { repo }
    }
}

extension Trait where Self == FeedRepositoryFixtureTrait {
    static var withFeedFixtures: Self { Self() }
}

@Suite(.withFeedFixtures)
struct FeedViewModelTests {
    @Test
    func onAppearRendersSeededItems() async {
        let sut = FeedViewModel()
        await sut.onAppear()
        if case .success(let items) = sut.state {
            #expect(items.count == 2)
        }
    }
}
```

### In-Memory SwiftData Container Fixture

```swift
import SwiftData

enum SwiftDataFixture {
    static func empty() throws -> ModelContainer {
        let schema = Schema([FeedItemModel.self, AuthorModel.self])
        let config = ModelConfiguration(isStoredInMemoryOnly: true)
        return try ModelContainer(for: schema, configurations: config)
    }

    static func seeded(items: [FeedItem]) throws -> ModelContainer {
        let container = try empty()
        let context = container.mainContext
        for item in items {
            context.insert(FeedItemMappers.toModel(item))
        }
        try context.save()
        return container
    }
}
```

Used in integration tests (see §7).

### URLProtocol Stub Fixture

```swift
final class StubURLProtocol: URLProtocol {
    nonisolated(unsafe) static var stubbed: [URL: Result<(Data, HTTPURLResponse), Error>] = [:]

    override class func canInit(with request: URLRequest) -> Bool { true }
    override class func canonicalRequest(for request: URLRequest) -> URLRequest { request }

    override func startLoading() {
        guard let url = request.url, let result = Self.stubbed[url] else {
            client?.urlProtocol(self, didFailWithError: URLError(.fileDoesNotExist))
            return
        }
        switch result {
        case .success(let (data, response)):
            client?.urlProtocol(self, didReceive: response, cacheStoragePolicy: .notAllowed)
            client?.urlProtocol(self, didLoad: data)
            client?.urlProtocolDidFinishLoading(self)
        case .failure(let error):
            client?.urlProtocol(self, didFailWithError: error)
        }
    }

    override func stopLoading() {}

    static func register(_ url: URL, returning data: Data, status: Int = 200) {
        let response = HTTPURLResponse(
            url: url, statusCode: status, httpVersion: nil, headerFields: nil
        )!
        stubbed[url] = .success((data, response))
    }

    static func reset() { stubbed.removeAll() }
}

enum URLSessionFixture {
    static func make() -> URLSession {
        let config = URLSessionConfiguration.ephemeral
        config.protocolClasses = [StubURLProtocol.self]
        return URLSession(configuration: config)
    }
}
```

Used in §7 *Network Layer Integration Test*.

### Combining Fixtures and Robots

```swift
@Suite(.withFeedFixtures)
struct FeedContentRobotTests {
    @Test
    func renders10SeededItems() throws {
        let view = FeedContent(
            state: .success(Array(repeating: .fixture, count: 10)),
            onRetry: {}, onSelect: { _ in }
        )
        try FeedContentRobot(view).assertRendersItems(count: 10)
    }
}
```

The suite trait seeds the in-memory repository; the test only declares *what shape of state* it wants to assert on.

### Common Mistakes

- **Shared mutable fixtures.** `static var` shared instances bleed state across tests. Use `static let` for value types, `static func` for builders.
- **Time-dependent fixtures.** `Date()` in a fixture varies; use `Date(timeIntervalSince1970: 0)` or an injected `Clock`.
- **Fixture sprawl.** When the same fixture has 30 named variants, your domain model is probably too big. Split it.

### Best Practices

- Use value types where possible — fixtures become trivially safe to share.
- Keep one canonical default per type (`Type.fixture`).
- Name business variants after their *meaning* (`refunded`, `large`, `expired`), not their *composition*.
- Pair fixtures with robots in tests: fixtures construct state, robots exercise it, assertions verify the result.

---

## 6. Unit Tests

### What are Unit Tests?

Tests that exercise one class (or struct, or actor) in isolation, with all collaborators replaced by stubs/fakes/mocks. They run in milliseconds, in the test process, without a simulator. On iOS in 2026, the framework is **Swift Testing**, not XCTest.

### Why Write Unit Tests?

- **Fastest feedback loop.** A 200-test unit suite runs in under a second.
- **Pinpoint failures.** A failing unit test names the class and the behaviour, not the screen.
- **Refactor safety.** They catch regressions in the code you didn't intend to change.
- **Design pressure.** Hard-to-unit-test code is hard-to-use code.

### When to Write Unit Tests?

For every Use Case, every Repository, every Data Source, every ViewModel. As a rule: any class with branching logic, async work, or state transitions.

### Swift Testing Setup

```swift
// Tests/FeedTests/FeedViewModelTests.swift
import Testing
import Factory
@testable import Feed

@Suite(.serialized)
@MainActor
struct FeedViewModelTests {
    init() {
        Container.shared.reset()
    }

    @Test
    func onAppearRendersSuccess() async {
        Container.shared.feedRepository.register {
            StubFeedRepository(stubbed: .success([.fixture]))
        }
        let sut = FeedViewModel()

        await sut.onAppear()

        #expect(sut.state == .success([.fixture]))
    }
}
```

Notes:
- `@Suite(.serialized)` runs tests in the suite one at a time — required when they share global state (Factory's `Container.shared`).
- `@MainActor` on the suite isolates ViewModel access to the main actor.
- `Container.shared.reset()` in `init` runs before every test.
- `@Test` marks a function as a test. No `test` prefix needed.
- `#expect` is the assertion macro. `#require` throws and aborts; `#expect` records and continues.

### `@MainActor` Discipline for ViewModel Tests

Since SwiftUI ViewModels are `@MainActor`-isolated, every test that touches one must also run on the main actor:

```swift
@Suite(.serialized) @MainActor
struct FeedViewModelTests { /* … */ }
```

For tests of *non-MainActor* code (Use Cases, Repositories, Data Sources), drop `@MainActor`:

```swift
@Suite struct PlaceOrderUseCaseTests {
    // … no @MainActor
}
```

### Fakes vs Mocks — Recap

Default to **hand-rolled fakes** that conform to your protocols. See §3 for the full discussion. Each fake lives in `Tests/<Module>Tests/Fakes/`.

### Testing ViewModels

ViewModels are the most-tested layer of an iOS app. They have state, async work, events, and dependencies — exactly the surface unit tests are designed for.

#### State assertions

The simplest pattern is *drive then assert final state*:

```swift
@Test
func successPath() async {
    Container.shared.feedRepository.register {
        StubFeedRepository(stubbed: .success([.fixture]))
    }
    let sut = FeedViewModel()

    await sut.onAppear()

    #expect(sut.state == .success([.fixture]))
}

@Test
func errorPath() async {
    Container.shared.feedRepository.register {
        StubFeedRepository(stubbed: .failure(URLError(.notConnectedToInternet)))
    }
    let sut = FeedViewModel()

    await sut.onAppear()

    guard case .error = sut.state else {
        Issue.record("expected .error state, got \(sut.state)")
        return
    }
}
```

For tests that need to assert *intermediate* states (loading, then success), drive the ViewModel asynchronously and snapshot:

```swift
@Test
func loadingPrecedesSuccess() async {
    let slow = SlowStubFeedRepository(stubbed: .success([.fixture]), delay: .milliseconds(50))
    Container.shared.feedRepository.register { slow }
    let sut = FeedViewModel()

    async let appear: Void = sut.onAppear()
    try? await Task.sleep(for: .milliseconds(10))
    #expect(sut.state == .loading)

    await appear
    #expect(sut.state == .success([.fixture]))
}
```

(The `Task.sleep` here is acceptable because it's *the test pacing the SUT*, not waiting for an unknown completion.)

#### Event assertions

```swift
@Test
func failureEmitsSnackbarEvent() async {
    Container.shared.feedRepository.register {
        StubFeedRepository(stubbed: .failure(URLError(.notConnectedToInternet)))
    }
    let sut = FeedViewModel()

    await sut.onAppear()

    var captured: [FeedEvent] = []
    for await event in sut.events.prefix(1) {
        captured.append(event)
    }
    #expect(captured == [.showRetrySnackbar])
}
```

`sut.events.prefix(1)` reads exactly one event then completes — preventing the test from hanging if the ViewModel never emits.

#### Multiple emissions

```swift
@Test
func twoFailuresEmitTwoSnackbars() async {
    Container.shared.feedRepository.register {
        StubFeedRepository(stubbed: .failure(URLError(.timedOut)))
    }
    let sut = FeedViewModel()

    await sut.onAppear()
    await sut.onRetry()

    var captured: [FeedEvent] = []
    for await event in sut.events.prefix(2) {
        captured.append(event)
    }
    #expect(captured == [.showRetrySnackbar, .showRetrySnackbar])
}
```

### Testing Use Cases

```swift
@Suite struct PlaceOrderUseCaseTests {
    init() { Container.shared.reset() }

    @Test
    func happyPathChargesAndEmitsAnalytics() async throws {
        let order = Order.fixture
        let analytics = SpyAnalytics()
        Container.shared.orderRepository.register {
            FakeOrderRepository(createResult: .success(order))
        }
        Container.shared.paymentRepository.register {
            FakePaymentRepository(chargeResult: .success(.fixture))
        }
        Container.shared.analyticsService.register { analytics }
        let sut = PlaceOrderUseCase()

        let receipt = try await sut(.init(cart: .fixture, paymentMethod: .applePay))

        #expect(receipt.order.id == order.id)
        #expect(analytics.trackedEvents.contains(.orderPlaced(orderId: order.id, total: order.total)))
    }

    @Test
    func paymentFailurePropagates() async {
        Container.shared.orderRepository.register {
            FakeOrderRepository(createResult: .success(.fixture))
        }
        Container.shared.paymentRepository.register {
            FakePaymentRepository(chargeResult: .failure(PaymentError.declined))
        }
        Container.shared.analyticsService.register { SpyAnalytics() }
        let sut = PlaceOrderUseCase()

        await #expect(throws: PaymentError.self) {
            try await sut(.init(cart: .fixture, paymentMethod: .applePay))
        }
    }
}
```

`#expect(throws: PaymentError.self)` is Swift Testing's typed throwing assertion. It both checks that an error was thrown *and* that it was of the expected type.

### Testing Repositories

```swift
@Suite struct FeedRepositoryImplTests {
    init() { Container.shared.reset() }

    @Test
    func feedReturnsFromMemoryWhenWarm() async throws {
        Container.shared.feedInMemoryCache.register {
            FakeInMemoryCache(items: [.fixture])
        }
        Container.shared.feedRemoteDataSource.register {
            FailIfCalledRemoteDataSource()
        }
        let sut = FeedRepositoryImpl()

        let items = try await sut.feed()

        #expect(items == [.fixture])
    }

    @Test
    func feedHitsNetworkOnColdCache() async throws {
        Container.shared.feedInMemoryCache.register { FakeInMemoryCache(items: nil) }
        Container.shared.feedLocalDataSource.register { EmptyLocalDataSource() }
        let remote = CountingFeedRemoteDataSource()
        Container.shared.feedRemoteDataSource.register { remote }
        let sut = FeedRepositoryImpl()

        _ = try await sut.feed()

        #expect(remote.fetchCallCount == 1)
    }
}
```

### Testing AsyncSequence

For `FlowUseCase`s and ViewModels that consume an `AsyncStream`, the canonical pattern is `for await … in stream.prefix(n)`:

```swift
@Test
func observeSessionEmitsActiveThenNil() async {
    let stub = StubObserveSessionUseCase(sessions: [.fixture, nil])
    Container.shared.observeSessionUseCase.register { stub }
    let sut = SessionWatcherViewModel()

    await sut.start()

    var captured: [Session?] = []
    for await session in sut.sessionStream.prefix(2) {
        captured.append(session)
    }
    #expect(captured.count == 2)
    #expect(captured[1] == nil)
}
```

### Parameterised Tests

Swift Testing supports parameterised inputs via `arguments:`:

```swift
@Test(arguments: [
    (0,    0),
    (1000, 900),    // 10% off
    (5000, 4500),
])
func percentageOffApplies10Percent(subtotal: Int, expected: Int) {
    let sut = PercentageOff(percent: 0.10)
    #expect(subtotal - sut.discountCents(forSubtotalCents: subtotal) == expected)
}
```

Each row runs as a separate test case with its own pass/fail.

### Common Mistakes

- **Forgetting `Container.shared.reset()`.** Tests start picking up state from sibling tests; failure mode is order-dependent.
- **Asserting on intermediate state without observation.** SwiftUI's `@Observable` updates are synchronous on `@MainActor`, but the *next* state hasn't happened until your method returns.
- **Sleeping in tests as a substitute for awaiting.** `try await Task.sleep(...)` for "waiting for async work" is a smell. Use `prefix(n)` for streams or `for await …` for sequences. Sleeps are acceptable only when *the test* is pacing the SUT.
- **Mocking value types.** `struct`s with no protocol need no mock — just instantiate them.

### Best Practices

- Use the `@Suite(.serialized) @MainActor` combo for any suite that touches the Factory container.
- Prefer `#expect` over `#require` unless a subsequent line genuinely cannot proceed.
- One assertion per test? No — group related assertions, but split unrelated scenarios into separate `@Test`s.
- Tests should be deterministic. If a test depends on time, inject a `Clock`.

---

## 7. Integration Tests

### What are Integration Tests?

Tests that exercise **two or more units together**, with their real wiring intact. A Repository plus its Data Source plus its mapper; a ViewModel plus a real (in-memory) SwiftData store; a network layer plus a `URLProtocol` stub. They are slower than unit tests (tens of milliseconds), but they catch the *wiring* bugs unit tests can't.

### Why Write Integration Tests?

- **Catch contract drift.** A mapper that loses a field, a SwiftData migration that drops a column — unit tests with stubs can't see these.
- **Verify the boundary.** The DTO ↔ Domain mapping, the SwiftData query predicate, the URLProtocol response handling — all of these live at boundaries.
- **Confidence in real code paths.** When 95% of your tests are stubs, an integration test grounds the suite in real behaviour.

### When to Write Integration Tests?

For every Repository (it composes a Data Source and a mapper); for every SwiftData query (you only know it's correct by running it); for every network DTO (the JSON has to round-trip). Skip integration tests for pure logic that's already covered at the unit level.

### Swift Testing Setup

Identical to unit tests, plus typically a `ModelContainer` or stubbed `URLProtocol`. Integration tests share Factory container with unit tests; reset in `init`.

### SwiftData Integration Test

```swift
@Suite struct FeedLocalDataSourceImplTests {
    let container: ModelContainer

    init() throws {
        Container.shared.reset()
        container = try SwiftDataFixture.empty()
        Container.shared.modelContainer.register { self.container }
    }

    @Test
    func upsertAndCachedRoundTrip() async throws {
        let sut = FeedLocalDataSourceImpl(context: container.mainContext)
        let items = [FeedItem.fixture, .fixture(title: "Second")].map(FeedItemMappers.toModel)

        try await sut.upsert(items)
        let cached = try await sut.cached()

        #expect(cached.count == 2)
        #expect(cached.map(\.title).sorted() == ["Hello, world", "Second"])
    }

    @Test
    func clearEmptiesTheStore() async throws {
        let sut = FeedLocalDataSourceImpl(context: container.mainContext)
        try await sut.upsert([.init(id: UUID(), title: "Hi", publishedAt: .now)])

        try await sut.clear()

        let cached = try await sut.cached()
        #expect(cached.isEmpty)
    }
}
```

The container lives for the duration of one test (init creates a fresh in-memory store every time), so tests don't bleed.

### Repository + SwiftData

```swift
@Suite struct FeedRepositoryIntegrationTests {
    init() throws {
        Container.shared.reset()
        Container.shared.modelContainer.register { try! SwiftDataFixture.empty() }
        // Local + cache use real impls; remote is stubbed.
        Container.shared.feedRemoteDataSource.register {
            StubFeedRemoteDataSource(items: [.fixture, .fixture(title: "Second")])
        }
    }

    @Test
    func feedPopulatesLocalStoreOnFirstFetch() async throws {
        let sut = FeedRepositoryImpl()
        let local = Container.shared.feedLocalDataSource()

        _ = try await sut.feed()

        let persisted = try await local.cached()
        #expect(persisted.count == 2)
    }
}
```

The remote is the only stub; everything else is real. A failure here points at the *integration* — a mapper bug, a missing `try save()`, a wrong predicate.

### Network Layer with `URLProtocol`

The iOS equivalent of MockWebServer is a custom `URLProtocol` registered into a test `URLSession`:

```swift
@Suite struct FeedRemoteDataSourceImplTests {
    let session: URLSession

    init() {
        Container.shared.reset()
        StubURLProtocol.reset()
        session = URLSessionFixture.make()
        Container.shared.urlSession.register { self.session }
    }

    @Test
    func fetchDecodesValidResponse() async throws {
        let json = """
        [
          { "id": "11111111-1111-1111-1111-111111111111", "title": "Hello, world", "published_at": "1970-01-01T00:00:00Z" }
        ]
        """.data(using: .utf8)!
        let url = URL(string: "https://api.example.com/v1/feed")!
        StubURLProtocol.register(url, returning: json)
        let sut = FeedRemoteDataSourceImpl()

        let dtos = try await sut.fetch()

        #expect(dtos.count == 1)
        #expect(dtos[0].title == "Hello, world")
    }

    @Test
    func fetchPropagates500AsHttpError() async {
        let url = URL(string: "https://api.example.com/v1/feed")!
        StubURLProtocol.register(url, returning: Data(), status: 500)
        let sut = FeedRemoteDataSourceImpl()

        await #expect(throws: NetworkError.self) {
            try await sut.fetch()
        }
    }
}
```

`StubURLProtocol` is the fixture from §5.

### Factory Graph Tests

For verifying that the *Factory graph itself* resolves without crashing:

```swift
@Test
func factoryGraphResolvesAllProductionBindings() {
    // No reset — exercise the real container.
    let urlSession   = Container.shared.urlSession()
    let repository   = Container.shared.feedRepository()
    let getFeed      = Container.shared.getFeedUseCase()
    let modelContainer = Container.shared.modelContainer()

    #expect(urlSession.configuration.timeoutIntervalForRequest == 30)
    #expect(modelContainer.schema.entities.contains { $0.name == "FeedItemModel" })
    _ = repository    // resolves without crashing
    _ = getFeed
}
```

These tests catch typos in registration (forgot to add the binding) and circular dependencies (Factory throws at resolution time).

### Integration vs Unit — The Boundary

| Test asserts that… | Tier |
|--------------------|------|
| `PlaceOrderUseCase` calls `payments.charge` then `analytics.track` in order | Unit |
| `FeedRepositoryImpl` returns memory hits before going to network | Unit |
| `FeedLocalDataSourceImpl` round-trips items through a real `ModelContainer` | Integration |
| `FeedRemoteDataSourceImpl` decodes a fixture JSON into the right DTO | Integration |
| The full app, from tap to feed display, works end-to-end | UI (XCUITest) |

Pick the lowest tier that proves the property. Lower tiers are faster and easier to keep green.

### Common Mistakes

- **Hitting the real network in an integration test.** Integration ≠ end-to-end. Always stub at the `URLProtocol` boundary.
- **Sharing the `ModelContainer` across tests.** Every test should get a fresh in-memory container — anything else is a bleed waiting to happen.
- **Asserting on third-party library internals.** Don't test that `URLSession.shared.dataTask` was called; test that *your wrapper* produces the right output for the right input.

### Best Practices

- Integration tests live in `Tests/<Module>IntegrationTests/` (sibling to unit tests). Some projects keep them in the same target; either is fine.
- Always `Container.shared.reset()` in `init`.
- For SwiftData tests, use `SwiftDataFixture.empty()` or `.seeded(items:)`.
- For network tests, use `URLSessionFixture.make()` + `StubURLProtocol.register(...)`.
- Don't let integration tests grow into full e2e tests. If you need a real screen rendered, it's a UI test.

---

## 8. UI Tests with SwiftUI

### What are UI Tests?

Tests that exercise rendered SwiftUI views and assert on observable UI properties. They come in two flavours on iOS:

- **In-process** — `ViewInspector` runs inside the test process, inspects the SwiftUI tree, and asserts directly. Fast (~tens of ms), no simulator.
- **Out-of-process** — XCUITest launches the host app in a simulator and drives it through the Accessibility API. Slow (~seconds), high-fidelity.

### Why Write UI Tests?

- **Catch rendering regressions.** A `switch` in a Content View that forgets a case can only be caught by a test that renders that case.
- **Verify wiring.** A Screen test verifies that ViewModel → Content → action wiring works.
- **Document UI contract.** "Empty state shows ‘No items yet’ and a refresh button" lives as a test.

### When to Write UI Tests?

For every `XxxContent` View — they're stateless, cheap to test, and cover the bulk of rendering branches. For every navigation flow — they're the only check that NavigationStack routing works. **Not** for every `XxxScreen` rendering branch; those duplicate Content-test coverage. See *Screen vs Content* below.

### ViewInspector Setup

```swift
// In Package.swift
.testTarget(
    name: "FeedTests",
    dependencies: [
        "Feed",
        .product(name: "ViewInspector", package: "ViewInspector"),
    ]
)
```

```swift
// Tests/FeedTests/FeedContentTests.swift
import Testing
import ViewInspector
@testable import Feed

@Suite @MainActor
struct FeedContentTests {

    @Test
    func loadingStateRendersProgressView() throws {
        let sut = FeedContent(state: .loading, onRetry: {}, onSelect: { _ in })

        let view = try sut.inspect()
        #expect(throws: Never.self) {
            _ = try view.find(ViewType.ProgressView.self)
        }
    }
}
```

### Finders, Actions, Assertions

```swift
// Find by type
let progress = try view.find(ViewType.ProgressView.self)

// Find by accessibility id
let button = try view.find(ViewType.Button.self, where: {
    try $0.accessibilityIdentifier() == "feedRetryButton"
})

// Find by text
let label = try view.find(text: "Retry")

// Trigger an action
try view.find(ViewType.Button.self).tap()

// Assert
#expect(try view.find(ViewType.List.self).count == 5)
```

### Screen vs Content Tests

The single most important testing discipline this document codifies.

**Content tests** (in-process, ViewInspector): assert on rendering given a `UiState` literal. No ViewModel, no Factory, no simulator.

**Screen tests** (out-of-process via XCUITest, or in-process with `Container.shared.reset()`): assert on the *wiring* — that the ViewModel resolves, that state updates render, that one-time events fire exactly once.

The rule: **default to Content tests**. Push all `UiState`-coverage assertions down to the Content layer. Reserve Screen tests for the wiring you cannot verify any other way (NavigationStack route changes, `.task` lifecycle, Factory resolution).

| Property | Content test | Screen test |
|----------|--------------|-------------|
| Does loading render a `ProgressView`? | ✅ | ❌ (duplicates Content) |
| Does success render a `List` with N items? | ✅ | ❌ |
| Does error render the message and a retry button? | ✅ | ❌ |
| Does tapping Retry call the closure? | ✅ | ❌ |
| Does the Screen wire the ViewModel correctly? | ❌ | ✅ |
| Does the Screen drain `events` and navigate on `.navigateToDetail`? | ❌ | ✅ |
| Does pull-to-refresh trigger a real fetch? | ❌ | ✅ |

#### Content Test Examples

```swift
@Suite @MainActor
struct FeedContentTests {

    @Test
    func successStateRendersOneRowPerItem() throws {
        let items = [FeedItem.fixture, .fixture(title: "Second"), .fixture(title: "Third")]
        let sut = FeedContent(state: .success(items), onRetry: {}, onSelect: { _ in })

        let view = try sut.inspect()
        let list = try view.find(ViewType.List.self)
        #expect(try list.count == 3)
    }

    @Test
    func errorStateShowsMessageAndRetry() throws {
        let sut = FeedContent(
            state: .error(message: "Offline", isRetryable: true),
            onRetry: {}, onSelect: { _ in }
        )

        let view = try sut.inspect()
        #expect(try view.find(text: "Offline").string() == "Offline")
        #expect(throws: Never.self) {
            _ = try view.find(ViewType.Button.self) {
                try $0.labelView().text().string() == "Retry"
            }
        }
    }

    @Test
    func tappingRetryInvokesClosure() throws {
        var retried = false
        let sut = FeedContent(
            state: .error(message: "Offline", isRetryable: true),
            onRetry: { retried = true },
            onSelect: { _ in }
        )

        let view = try sut.inspect()
        try view.find(ViewType.Button.self).tap()

        #expect(retried)
    }

    @Test
    func errorStateWithIsRetryableFalseDoesNotShowRetry() throws {
        let sut = FeedContent(
            state: .error(message: "Forbidden", isRetryable: false),
            onRetry: {}, onSelect: { _ in }
        )

        let view = try sut.inspect()
        #expect(throws: (any Error).self) {
            _ = try view.find(ViewType.Button.self) {
                try $0.labelView().text().string() == "Retry"
            }
        }
    }
}
```

Four tests, four UiState branches, zero simulator boot.

#### Screen Test Example (In-Process)

```swift
@Suite(.serialized) @MainActor
struct FeedScreenTests {

    init() {
        Container.shared.reset()
        Container.shared.feedRepository.register {
            InMemoryFeedRepository(items: [.fixture, .fixture(title: "Second")])
        }
    }

    @Test
    func screenRendersFeedFromInjectedRepository() async throws {
        var navigatedTo: UUID?
        let sut = FeedScreen(onNavigateToDetail: { navigatedTo = $0 })

        // ViewInspector can drive .task in 0.10+
        let view = try sut.inspect()
        try await view.callOnAppear()

        let list = try view.find(ViewType.List.self)
        #expect(try list.count == 2)

        try view.find(ViewType.Button.self) { _ in true }.tap()
        #expect(navigatedTo != nil)
    }
}
```

#### Screen Test Example (XCUITest)

For genuine end-to-end flow coverage:

```swift
@Suite(.serialized) @MainActor
final class FeedScreenUITests {
    var app: XCUIApplication!

    init() {
        app = XCUIApplication()
        app.launchArguments = ["UITEST_MODE", "UITEST_FAKES_FEED_TWO_ITEMS"]
        app.launch()
    }

    @Test
    func feedShowsItemsFromLaunchArgFakes() async throws {
        FeedRobot(app)
            .assertItemsVisible(count: 2)
            .tapItem(at: 0)
            .assertDetailVisible(title: "Hello, world")
    }
}
```

The launch argument tells the app to register a `FakeFeedRepository` with two items at startup — same Factory pattern, but invoked at process boot:

```swift
@main
struct ExampleApp: App {
    init() {
        if ProcessInfo.processInfo.arguments.contains("UITEST_FAKES_FEED_TWO_ITEMS") {
            Container.shared.feedRepository.register {
                InMemoryFeedRepository(items: [.fixture, .fixture(title: "Second")])
            }
        }
    }
    // …
}
```

### Testing Navigation

NavigationStack route assertions live exclusively at the Screen/integration tier — they cannot be tested by Content tests because Content doesn't know about navigation.

#### In-Process (NavigationPath inspection)

```swift
@Test
func navigatingToDetailPushesOnPath() async throws {
    Container.shared.reset()
    Container.shared.feedRepository.register {
        InMemoryFeedRepository(items: [.fixture])
    }
    let sut = AppNavHost()

    let view = try sut.inspect()
    // Simulate the tap and assert that path includes Route.detail(id).
    // Exact API depends on ViewInspector version; modern versions expose
    // .navigationDestination introspection.
}
```

#### Out-of-Process (XCUITest)

```swift
@Test
func tapItemThenBackReturnsToFeed() async throws {
    FeedRobot(app)
        .tapItem(at: 0)
        .assertDetailVisible(title: "Hello, world")
        .tapBack()
        .assertItemsVisible(count: 2)
}
```

### Handling Asynchronous State

For Views that load via `.task { }`, the in-process pattern is to await the load explicitly:

```swift
@Test
func screenShowsLoadingThenSuccess() async throws {
    let viewModel = FeedViewModel()
    // … inject a slow fake repository …

    await viewModel.onAppear()

    #expect(viewModel.state == .success([.fixture]))
}
```

For XCUITest, the `XCUIElement` API has implicit waits:

```swift
let item = app.cells["feedItem-0"]
#expect(item.waitForExistence(timeout: 5))
```

### Common Mistakes

- **Testing Screens with ViewInspector when Content tests suffice.** Doubles coverage; doubles maintenance.
- **Accessibility identifiers not set on production Views.** Tests fail with no way to find the element. Add `.accessibilityIdentifier("feedRetryButton")` at the Content layer.
- **Sleeping in tests.** Use `waitForExistence(timeout:)` for XCUITest, `await` for in-process.
- **Asserting on layout metrics.** UI tests should assert on *behaviour*, not pixel positions. Use snapshot tests (§9) for visual regression.

### Best Practices

- Content tests live in `Tests/<Module>Tests/Content/<Feature>ContentTests.swift`.
- Screen tests live in `Tests/<Module>UITests/<Feature>ScreenUITests.swift` for XCUITest, or `Tests/<Module>Tests/Screen/<Feature>ScreenTests.swift` for in-process.
- Pair every UI test with a robot (see §4). It's optional for one-step tests, mandatory for multi-step.
- Add accessibility identifiers as you build Content views, not as an afterthought.
- Keep XCUITest suite small — every test there is a multi-second cost on CI.

---

## 9. Snapshot Tests

### What are Snapshot Tests?

Tests that render a SwiftUI View under specific traits, save the rendered image to disk as a *golden*, and on subsequent runs compare new renders against the golden. Any pixel-level drift fails the test. The library standardised on for this document is **swift-snapshot-testing** by Point-Free.

### Why Write Snapshot Tests?

- **Catch visual regressions.** A typography change, an inadvertent padding bump, a colour-token miswiring — none of these break compile or ViewInspector tests, but all change pixels.
- **Multi-trait coverage.** Light/dark, dynamic type sizes, locales, screen sizes — one test source, N goldens.
- **Diff readability.** Failure produces a side-by-side image, which reviewers can see in the PR.

### When to Write Snapshot Tests?

For every reusable Component (`FeedRow`, `ErrorBanner`, `AvatarView`) and every Content View. Skip for trivial wrappers (a `Text` over a `Color`).

### Setup

```swift
// Packages/Dependencies/Package.swift already pins swift-snapshot-testing.
// Add to the Feed test target:
.testTarget(
    name: "FeedSnapshotTests",
    dependencies: [
        "Feed",
        .product(name: "TestDependencies", package: "Dependencies"),
    ]
)
```

### Basic Snapshot

```swift
import SnapshotTesting
import Testing
@testable import Feed

@Suite @MainActor
struct FeedContentSnapshots {

    @Test
    func successState() {
        let view = FeedContent(
            state: .success([.fixture, .fixture(title: "Second")]),
            onRetry: {},
            onSelect: { _ in }
        )
        assertSnapshot(of: view, as: .image)
    }
}
```

### Record vs Verify Modes

```swift
// One-shot record (run once, commit the golden, then delete this line)
withSnapshotTesting(record: .all) {
    assertSnapshot(of: view, as: .image)
}

// Default: verify. Fails the test if the golden doesn't match.
assertSnapshot(of: view, as: .image)
```

The CI default is verify; record mode is for the engineer authoring the test. Goldens land at `Tests/FeedSnapshotTests/__Snapshots__/FeedContentSnapshots/successState.1.png` and are committed.

### Per-Trait Variants

The same View, multiple traits, one test source:

```swift
@Test
func successState_lightAndDark() {
    let view = FeedContent(
        state: .success([.fixture, .fixture(title: "Second")]),
        onRetry: {}, onSelect: { _ in }
    )
    assertSnapshot(
        of: view,
        as: .image(traits: .init(userInterfaceStyle: .light)),
        named: "light"
    )
    assertSnapshot(
        of: view,
        as: .image(traits: .init(userInterfaceStyle: .dark)),
        named: "dark"
    )
}

@Test
func successState_dynamicType() {
    let view = FeedContent(
        state: .success([.fixture]),
        onRetry: {}, onSelect: { _ in }
    )
    let sizes: [(UIContentSizeCategory, String)] = [
        (.small,             "small"),
        (.large,             "large"),
        (.accessibilityXXXL, "axxxl"),
    ]
    for (category, name) in sizes {
        assertSnapshot(
            of: view,
            as: .image(traits: .init(preferredContentSizeCategory: category)),
            named: name
        )
    }
}
```

Each `named:` produces a distinct golden file; failures point at exactly which trait drifted.

### Multi-State Snapshot Pattern

The Content test suite snapshots each UiState branch:

```swift
@Suite @MainActor
struct FeedContentSnapshots {
    @Test func loading() { assertSnapshot(of: viewState(.loading), as: .image) }
    @Test func empty()   { assertSnapshot(of: viewState(.success([])), as: .image) }
    @Test func success() {
        assertSnapshot(
            of: viewState(.success([.fixture, .fixture(title: "Second")])),
            as: .image
        )
    }
    @Test func error() {
        assertSnapshot(
            of: viewState(.error(message: "Offline", isRetryable: true)),
            as: .image
        )
    }

    private func viewState(_ state: FeedUiState) -> some View {
        FeedContent(state: state, onRetry: {}, onSelect: { _ in })
            .frame(width: 390, height: 844)
    }
}
```

The fixed `.frame(width:height:)` is important — without it, snapshots size to content and drift unpredictably across goldens.

### What Happens When a Test Fails

The runner writes a `failure_*.png` next to the golden and prints a diff path. Open both in Preview, decide:

- The change is **intentional** (you updated the design) → re-record by running once with `record: .all`, then commit the new golden.
- The change is **unintentional** (bug) → fix the code, re-run, snapshot now matches.

Never blanket-record snapshots in CI; that defeats the whole point.

### Locale Variants

```swift
@Test
func successState_germanLocale() {
    let view = FeedContent(state: .success([.fixture]), onRetry: {}, onSelect: { _ in })
        .environment(\.locale, Locale(identifier: "de_DE"))
    assertSnapshot(of: view, as: .image, named: "de")
}
```

Useful for catching truncation when long localised strings break the layout.

### CI Gating

Snapshot tests should run on every PR build with **no** `record: .all` in code. If `Tests/<Module>SnapshotTests/__Snapshots__/` has uncommitted changes after a CI run, the diff is the failure — reviewers see exactly what changed pixel-for-pixel.

### Snapshot vs Visual Test Frameworks

| Tool | When |
|------|------|
| **swift-snapshot-testing** | Per-View, per-state pixel diffs. Default. |
| **iOSSnapshotTestCase (FBSnapshotTestCase, deprecated)** | Legacy projects only — Apple's tooling has moved on. |
| **XCUI screenshots** | End-to-end, full-screen captures. Useful for marketing assets; too high-variance for regression gating. |

### Common Mistakes

- **Snapshotting full Screens.** They render too much variability (status bar, time, animations). Snapshot Content; leave Screen verification to integration tests.
- **Not pinning the frame size.** The same Content under `.padding()` produces a different image every refactor.
- **Time-dependent inputs.** `Date()` in a fixture causes drift. Use deterministic fixtures.
- **Animations mid-snapshot.** Disable animations in snapshot tests: `.transaction { $0.disablesAnimations = true }`.
- **Re-recording on green CI.** A test that records on CI never fails.

### Best Practices

- One snapshot test per Content + state + relevant trait combination.
- Pair with the per-state `#Preview` macros — preview-driven development means the snapshot test is almost free.
- Commit goldens to git LFS if the repo grows past ~200 PNG files; otherwise plain git is fine.
- Run snapshot tests on a single canonical simulator (iPhone 15 Pro, iOS 17) — multi-device variance is its own snapshot suite.
- Review golden image changes like code changes. They *are* code changes.

---

## License

This document is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

```
iOS Testing Guide Documentation
Copyright (C) 2026 — Contributors

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
```

For the full license text, see the [LICENSE](../LICENSE) file in this repository or visit
<https://www.gnu.org/licenses/gpl-3.0.html>.
