# iOS Clean Architecture & Best Practices

> A comprehensive reference guide for professional iOS development using Swift, SwiftUI, Swift Concurrency, and industry-standard architectural patterns. Targets iOS 17+ / Swift 5.10+ / Xcode 15+.

## Table of Contents

1. [MVVM Architecture](#1-mvvm-architecture)
2. [Recommended Codebase Structure](#2-recommended-codebase-structure)
3. [SPM Dependencies & Version Pinning](#3-spm-dependencies--version-pinning)
4. [SOLID Principles](#4-solid-principles)
5. [Clean Code](#5-clean-code)
6. [Swift Concurrency](#6-swift-concurrency)
7. [Data Sources](#7-data-sources)
8. [Repositories](#8-repositories)
9. [Use Cases](#9-use-cases)
10. [ViewModel](#10-viewmodel)
11. [SwiftUI](#11-swiftui)
12. [Network Operations with URLSession](#12-network-operations-with-urlsession)
13. [Dependency Injection with Factory](#13-dependency-injection-with-factory)
14. [Data Storage](#14-data-storage)
    - [SwiftData](#swiftdata)
    - [UserDefaults & Keychain](#userdefaults--keychain)
15. [Image Loading with Nuke](#15-image-loading-with-nuke)
16. [iOS-Specific: ARC, Lifecycle & Property Wrappers](#16-ios-specific-arc-lifecycle--property-wrappers)

---

## 1. MVVM Architecture

### What is MVVM?

MVVM (**Model–View–ViewModel**) is the architectural pattern SwiftUI was built around: the **Model** owns the data and business rules, the **View** describes a screen as a pure function of state, and the **ViewModel** is the seam between them — it exposes an observable, immutable snapshot of UI state and the closures the View calls to ask for changes.

It is *not* a flavour of Clean Architecture; it is a UI-tier pattern that slots cleanly into the Presentation layer of a Clean Architecture app, sitting on top of Use Cases, Repositories, and Data Sources. Everything below the ViewModel knows nothing about SwiftUI — the same ViewModel could, in principle, be paired with a UIKit view or driven from a command-line interface.

### Why MVVM?

- **Testable presentation logic.** ViewModels are plain Swift classes you can drive from a Swift Testing target with no simulator, no SwiftUI rendering, no XCUI host.
- **Predictable rendering.** A SwiftUI View that is a pure function of its inputs renders identically for the same `UiState`, every time. Bugs collapse to one of two questions: *did the ViewModel produce the right state?* or *did the View render the state correctly?*
- **Independent evolution.** Designers change the View, engineers change the ViewModel, both ship without stepping on each other's diffs.
- **Concurrency-safe by construction.** Pinning the ViewModel to `@MainActor` and routing all mutations through `async` methods removes a class of races that haunted KVO/delegate-based architectures.

### When to Use MVVM?

Use MVVM for **every screen that owns non-trivial state, side effects, or async work**. A screen with one static label and no inputs doesn't need a ViewModel — write it directly as a SwiftUI View. The threshold is usually crossed as soon as the screen makes a network call, persists user input, or chooses between loading / success / error rendering.

### Unidirectional Data Flow (UDF)

In UDF, data flows in exactly one direction:

```
User input → ViewModel.action() → state mutation → SwiftUI re-render
```

The View **never** mutates state directly. It hands intent to the ViewModel through closures, and the ViewModel decides what the next state will be. This is the same loop Compose and React use, and it is the loop SwiftUI's `@Observable` macro is optimised for.

```swift
// View → ViewModel: intent
Button("Refresh") { Task { await viewModel.refresh() } }

// ViewModel → View: new state (re-renders observers automatically)
@Observable
@MainActor
final class FeedViewModel {
    private(set) var state: FeedUiState = .idle

    func refresh() async {
        state = .loading
        do {
            let items = try await getFeed()
            state = .success(items)
        } catch {
            state = .error(message: error.localizedDescription)
        }
    }
}
```

### Key Principles

1. **State is immutable from the View's perspective.** The ViewModel exposes `state` as `private(set) var`; the View reads it through the `@Observable` macro's automatic tracking.
2. **One source of truth.** The ViewModel owns the canonical state. Local `@State` in a View is allowed only for genuinely view-local concerns (focus, expanded-row toggles, scroll position).
3. **Events vs state.** Long-lived state (loading, success, error) lives in `state`. One-shot effects (show snackbar, navigate, dismiss) flow through a separate `AsyncStream<Event>` — replaying them on re-subscription is wrong.
4. **No UI types below the View.** No `Color`, no `Image`, no `View`, no `UIKit` import in a ViewModel, Use Case, Repository, or Data Source.
5. **Cancellation by structure.** The ViewModel's `Task`s are scoped to the View's lifetime via `.task { ... }` so they cancel automatically when the View disappears.

### Complete MVVM Example

A minimal but production-shaped feed screen, top to bottom:

```swift
// MARK: - Domain (no SwiftUI)
struct FeedItem: Identifiable, Equatable, Sendable {
    let id: UUID
    let title: String
}

protocol FeedRepository: Sendable {
    func feed() async throws -> [FeedItem]
}

struct GetFeedUseCase: Sendable {
    @Injected(\.feedRepository) private var repository
    func callAsFunction() async throws -> [FeedItem] {
        try await repository.feed()
    }
}

// MARK: - Presentation: UiState
enum FeedUiState: Equatable {
    case idle
    case loading
    case success([FeedItem])
    case error(message: String)
}

// MARK: - Presentation: Event
enum FeedEvent: Equatable {
    case showRetrySnackbar
}

// MARK: - Presentation: ViewModel
@Observable
@MainActor
final class FeedViewModel {
    private(set) var state: FeedUiState = .idle

    @ObservationIgnored @Injected(\.getFeedUseCase) private var getFeed

    private let eventsContinuation: AsyncStream<FeedEvent>.Continuation
    let events: AsyncStream<FeedEvent>

    init() {
        (events, eventsContinuation) = AsyncStream<FeedEvent>.makeStream(
            bufferingPolicy: .bufferingOldest(1)
        )
    }

    func onAppear() async { await refresh() }
    func onRetry()  async { await refresh() }

    private func refresh() async {
        state = .loading
        do {
            let items = try await getFeed()
            state = .success(items)
        } catch {
            state = .error(message: error.localizedDescription)
            eventsContinuation.yield(.showRetrySnackbar)
        }
    }
}

// MARK: - Presentation: Content (stateless)
struct FeedContent: View {
    let state: FeedUiState
    let onRetry: () -> Void

    var body: some View {
        switch state {
        case .idle, .loading:
            ProgressView()
        case .success(let items):
            List(items) { Text($0.title) }
        case .error(let message):
            VStack(spacing: 12) {
                Text(message)
                Button("Retry", action: onRetry)
            }
        }
    }
}

// MARK: - Presentation: Screen (stateful)
struct FeedScreen: View {
    @State private var viewModel = FeedViewModel()

    var body: some View {
        FeedContent(
            state: viewModel.state,
            onRetry: { Task { await viewModel.onRetry() } }
        )
        .task { await viewModel.onAppear() }
        .task {
            for await event in viewModel.events { handle(event) }
        }
    }

    private func handle(_ event: FeedEvent) {
        switch event {
        case .showRetrySnackbar: break  // defer to your snackbar coordinator
        }
    }
}
```

Everything below the View is plain Swift. The View is a pure function of `state` plus closures. The ViewModel is the only thing aware of *time* — `Task`, `async`, lifecycle.

### Unit Testing the ViewModel

```swift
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
    func onAppearTransitionsLoadingThenSuccess() async {
        let items = [FeedItem(id: UUID(), title: "Hello")]
        Container.shared.feedRepository.register { FakeRepo(result: .success(items)) }
        let sut = FeedViewModel()

        await sut.onAppear()

        #expect(sut.state == .success(items))
    }

    @Test
    func onAppearFailureEmitsErrorAndSnackbarEvent() async {
        Container.shared.feedRepository.register { FakeRepo(result: .failure(SampleError.boom)) }
        let sut = FeedViewModel()

        await sut.onAppear()

        guard case .error = sut.state else {
            Issue.record("expected .error state, got \(sut.state)")
            return
        }
        var received: [FeedEvent] = []
        for await event in sut.events.prefix(1) { received.append(event) }
        #expect(received == [.showRetrySnackbar])
    }

    private struct FakeRepo: FeedRepository {
        let result: Result<[FeedItem], Error>
        func feed() async throws -> [FeedItem] { try result.get() }
    }

    private enum SampleError: Error { case boom }
}
```

Two assertions, two tests, zero simulator. The ViewModel is exercisable as a unit precisely because none of its dependencies are `View`s or framework singletons.

---

## 2. Recommended Codebase Structure

### What is It?

A documented, predictable folder layout that every feature in the codebase follows. New engineers don't have to ask *where does this file go?* — the layer name dictates the folder, and the suffix on the type name dictates the file name.

### Why Structure Matters

- **Discoverability.** A repository for `Order` is at `Data/repository/OrderRepositoryImpl.swift` in every feature, every module. No spelunking.
- **Layer enforcement.** With layers as folders, a stray import is visible in code review — *"a file in `Domain/` is importing `SwiftUI`"* — without needing a separate architecture-fitness test.
- **Module portability.** When a feature outgrows its home and graduates to its own SPM package, the folder structure is already the package layout.

### When to Apply It

From the first commit. Even a two-screen app benefits from `Domain` / `Data` / `Presentation` as soon as a network call enters the picture. Retrofitting the structure later is always more painful than starting with it.

### Layer Dependency Rules

```
Presentation  ──depends on──▶  Domain
     │                            ▲
     │                            │
     ▼                            │
   Data  ─────depends on──────────┘
```

- `Domain` depends on **nothing** (no `SwiftUI`, no `UIKit`, no third-party SDKs). Only `Foundation` value types are acceptable.
- `Data` depends on `Domain` (it implements `Domain` protocols).
- `Presentation` depends on `Domain` (it consumes Use Cases that operate on Domain types) and on `SwiftUI`.
- `DI` is the only layer allowed to depend on all three — it wires them together.

### Single-Package Feature Structure

```
Packages/Feed/Sources/Feed/
├── DI/
│   └── FeedContainer+Registrations.swift
├── Domain/
│   ├── model/
│   │   └── FeedItem.swift
│   ├── repository/
│   │   └── FeedRepository.swift            // protocol
│   └── usecase/
│       ├── GetFeedUseCase.swift
│       └── RefreshFeedUseCase.swift
├── Data/
│   ├── remote/
│   │   ├── api/
│   │   │   └── FeedAPI.swift               // URLSession endpoint enum
│   │   ├── dto/
│   │   │   └── FeedItemDto.swift           // Codable
│   │   └── datasource/
│   │       ├── FeedRemoteDataSource.swift  // protocol
│   │       └── FeedRemoteDataSourceImpl.swift
│   ├── local/
│   │   ├── model/
│   │   │   └── FeedItemModel.swift         // SwiftData @Model
│   │   └── datasource/
│   │       ├── FeedLocalDataSource.swift
│   │       └── FeedLocalDataSourceImpl.swift
│   ├── mapper/
│   │   └── FeedItemMappers.swift           // dto/model ⇄ domain
│   └── repository/
│       └── FeedRepositoryImpl.swift
└── Presentation/
    └── feature/feed/
        ├── FeedScreen.swift                // stateful
        ├── FeedContent.swift               // stateless
        ├── FeedViewModel.swift
        ├── FeedUiState.swift
        └── FeedEvent.swift
```

`Tests/FeedTests/` mirrors that tree.

### Multi-Package Structure (Large Teams / Apps)

When a single SPM target becomes unwieldy — build times, ownership, accidental cross-feature coupling — split each feature into its own local SPM package:

```
ProjectRoot/
├── App/                              // .xcodeproj, host-app target only
├── Packages/
│   ├── Dependencies/                 // version catalogue (see §3)
│   ├── DesignSystem/                 // shared atoms & tokens
│   ├── Networking/                   // URLSession infra, interceptors
│   ├── Persistence/                  // SwiftData / Keychain wrappers
│   ├── Feed/                         // a feature package
│   │   ├── Package.swift
│   │   ├── Sources/Feed/{DI,Domain,Data,Presentation}/...
│   │   └── Tests/FeedTests/...
│   ├── Profile/
│   └── Checkout/
└── Workspace.xcworkspace
```

Feature packages depend on `DesignSystem`, `Networking`, `Persistence`. They do **not** depend on each other; cross-feature navigation flows through the App layer via routing protocols owned by `App`.

### File Naming Conventions

Strict — no improvising. The skill `/ios-create-module` enforces these.

| Layer | Type | Suffix | Example |
|-------|------|--------|---------|
| Domain | Model | *(none)* | `Order.swift` → `struct Order` |
| Domain | Repository protocol | `Repository` | `OrderRepository.swift` |
| Domain | Use case | `UseCase` | `PlaceOrderUseCase.swift` |
| Data | Remote DTO | `Dto` | `OrderDto.swift` |
| Data | SwiftData model | `Model` | `OrderModel.swift` |
| Data | Remote DS protocol | `RemoteDataSource` | `OrderRemoteDataSource.swift` |
| Data | Remote DS impl | `RemoteDataSourceImpl` | `OrderRemoteDataSourceImpl.swift` |
| Data | Local DS protocol | `LocalDataSource` | `OrderLocalDataSource.swift` |
| Data | Local DS impl | `LocalDataSourceImpl` | `OrderLocalDataSourceImpl.swift` |
| Data | Repository impl | `RepositoryImpl` | `OrderRepositoryImpl.swift` |
| Data | Mapper | `Mappers` | `OrderMappers.swift` |
| Presentation | Screen (stateful) | `Screen` | `OrderScreen.swift` |
| Presentation | Content (stateless) | `Content` | `OrderContent.swift` |
| Presentation | ViewModel | `ViewModel` | `OrderViewModel.swift` |
| Presentation | UI state | `UiState` | `OrderUiState.swift` |
| Presentation | One-shot event | `Event` | `OrderEvent.swift` |
| DI | Container extension | `Container+...` | `FeedContainer+Registrations.swift` |

Rules:
- **One public type per file.** A file named `OrderRepository.swift` contains exactly the `OrderRepository` protocol (nested types belonging to it are fine).
- **No abbreviations.** `UserRepo` instead of `UserRepository` is rejected.
- **`Tests` suffix on test files.** `OrderRepositoryImplTests.swift`, not `OrderRepositoryImplTest.swift`.

---

## 3. SPM Dependencies & Version Pinning

### What is a Version Catalogue on iOS?

Swift Package Manager does not ship a first-party version-catalogue concept the way Gradle does. The iOS-idiomatic substitute is **a single SPM target whose only job is to declare third-party versions**, paired with discipline about *never* hard-coding a version anywhere else. The Android version catalogue collapses to this on iOS:

```
ProjectRoot/
└── Packages/
    └── Dependencies/
        └── Package.swift          // every external version pinned here, once
```

Every other `Package.swift` in the workspace depends on `Dependencies` instead of duplicating `.package(url:, from:)` lines.

### Why Use a Catalogue?

- **Single source of truth.** Bumping Nuke from `12.6.0` to `12.7.0` happens once, in `Packages/Dependencies/Package.swift`, and every consumer picks it up on the next resolve.
- **Drift prevention.** Two feature packages can't accidentally pin Nuke to two different versions and break the linker at app-link time.
- **Review surface.** Every dependency change is a one-file diff your team can audit. No `Package.resolved` archaeology.

### When to Use It

From the moment the project has more than one local SPM package. For a single-package proof-of-concept, declaring versions inline is fine — but as soon as a `DesignSystem` or `Networking` package appears, lift the versions into a `Dependencies` package.

### File Structure

```swift
// Packages/Dependencies/Package.swift
// swift-tools-version: 5.10
import PackageDescription

let package = Package(
    name: "Dependencies",
    platforms: [.iOS(.v17)],
    products: [
        .library(name: "Dependencies",     targets: ["Dependencies"]),
        .library(name: "TestDependencies", targets: ["TestDependencies"]),
    ],
    dependencies: [
        .package(url: "https://github.com/hmlongco/Factory.git",                    from: "2.5.0"),
        .package(url: "https://github.com/kean/Nuke.git",                           from: "12.7.0"),
        .package(url: "https://github.com/pointfreeco/swift-snapshot-testing.git",  from: "1.17.0"),
        .package(url: "https://github.com/nalexn/ViewInspector.git",                from: "0.10.0"),
    ],
    targets: [
        .target(
            name: "Dependencies",
            dependencies: [
                .product(name: "Factory", package: "Factory"),
                .product(name: "Nuke",    package: "Nuke"),
                .product(name: "NukeUI",  package: "Nuke"),
            ]
        ),
        .target(
            name: "TestDependencies",
            dependencies: [
                .product(name: "SnapshotTesting", package: "swift-snapshot-testing"),
                .product(name: "ViewInspector",   package: "ViewInspector"),
            ]
        ),
    ]
)
```

### Consuming from Another Package

A feature package depends on `Dependencies` (and `TestDependencies` for its test target):

```swift
// Packages/Feed/Package.swift
let package = Package(
    name: "Feed",
    platforms: [.iOS(.v17)],
    products: [
        .library(name: "Feed", targets: ["Feed"]),
    ],
    dependencies: [
        .package(path: "../Dependencies"),
    ],
    targets: [
        .target(
            name: "Feed",
            dependencies: [
                .product(name: "Dependencies", package: "Dependencies"),
            ]
        ),
        .testTarget(
            name: "FeedTests",
            dependencies: [
                "Feed",
                .product(name: "TestDependencies", package: "Dependencies"),
            ]
        ),
    ]
)
```

Feature packages **never** declare third-party URLs directly. If a new dependency is needed, add it to `Dependencies` first.

### The Latest-Stable Rule

- Pick the **latest stable** release on each refresh. Skip `-alpha`, `-beta`, `-rc`, and other pre-release tags.
- Use `from: "X.Y.Z"` (open semantic range) by default — allows minor/patch updates within the same major.
- Use `.upToNextMajor(from: "X.Y.Z")` only when you specifically need to lock to a major.
- Pin with `.exact("X.Y.Z")` only as a temporary workaround for a known regression; document the reason in an inline comment.
- Every refresh: `swift package update` from `Packages/Dependencies/`, then run the full test suite before committing the new `Package.resolved`.

### Anti-Patterns

- ❌ Hard-coding a version inline in a feature package's `Package.swift`.
- ❌ Pinning the same package to different versions in two places.
- ❌ Pinning to a pre-release tag for convenience — sit on the previous stable until a stable release ships.
- ❌ Depending on a GitHub fork via `.branch("main")` — branches move under your feet.
- ❌ Committing `Package.resolved` files from feature packages — only the one inside `Dependencies/` is authoritative.

---

## 4. SOLID Principles

### What are SOLID Principles?

Five object-oriented design principles formulated by Robert C. Martin that, applied together, produce code that is easy to change, easy to test, and resistant to the bug classes that come from coupling.

- **S**ingle Responsibility Principle
- **O**pen/Closed Principle
- **L**iskov Substitution Principle
- **I**nterface Segregation Principle
- **D**ependency Inversion Principle

### Why Use SOLID?

Each principle removes a specific source of friction. Together they cut the cost of every future change, because the units they produce are small, replaceable, and depend on abstractions rather than concretions. SOLID is also the implicit contract behind every "easy to mock" claim — code that is hard to test is almost always code that violates SOLID.

### When to Apply SOLID?

Always — but pragmatically. Don't generate a protocol for a type that has exactly one implementation and will never need a second; that violates YAGNI more than it honours DIP. Apply each principle when the cost of *not* applying it is concrete, not theoretical.

### S — Single Responsibility Principle (SRP)

> A class should have only one reason to change.

A class with two responsibilities is two classes that happen to share an `init`. Split them.

```swift
// ❌ Two responsibilities: fetching AND formatting
final class FeedService {
    func fetchFeed() async throws -> [FeedItem] {
        let url = URL(string: "https://api.example.com/feed")!
        let (data, _) = try await URLSession.shared.data(from: url)
        let dtos = try JSONDecoder().decode([FeedItemDto].self, from: data)
        return dtos.map {
            FeedItem(
                id: $0.id,
                title: $0.title.uppercased(),                                      // ← formatting
                subtitle: DateFormatter.relative.string(from: $0.publishedAt)      // ← formatting
            )
        }
    }
}

// ✅ One responsibility each
struct FeedRemoteDataSource {
    let session: URLSession
    func fetch() async throws -> [FeedItemDto] { /* fetch + decode */ }
}

struct FeedItemMapper {
    let dateFormatter: DateFormatter
    func map(_ dto: FeedItemDto) -> FeedItem { /* format */ }
}
```

Now a change to the API URL touches only the data source, and a change to how subtitles render touches only the mapper.

### O — Open/Closed Principle (OCP)

> Software entities should be open for extension, closed for modification.

You add new behaviour by adding new types, not by editing existing ones.

```swift
protocol DiscountStrategy {
    func discount(for cart: Cart) -> Money
}

struct NoDiscount: DiscountStrategy {
    func discount(for cart: Cart) -> Money { .zero }
}

struct PercentageOff: DiscountStrategy {
    let percent: Decimal
    func discount(for cart: Cart) -> Money { cart.subtotal * percent }
}

// New rule? New type. Don't touch CheckoutService.
struct BlackFridayBundle: DiscountStrategy {
    func discount(for cart: Cart) -> Money { /* … */ }
}

final class CheckoutService {
    let strategy: DiscountStrategy
    init(strategy: DiscountStrategy) { self.strategy = strategy }
    func total(for cart: Cart) -> Money {
        cart.subtotal - strategy.discount(for: cart)
    }
}
```

### L — Liskov Substitution Principle (LSP)

> Subtypes must be substitutable for their base types without breaking correctness.

In Swift, the most common LSP violation is *strengthening preconditions in a conformance*:

```swift
protocol ImageLoader {
    func load(url: URL) async throws -> UIImage
}

// ❌ Strengthens precondition: rejects URLs the protocol said it would accept
struct HTTPSOnlyLoader: ImageLoader {
    func load(url: URL) async throws -> UIImage {
        guard url.scheme == "https" else { throw LoaderError.unsupportedScheme }
        // …
    }
}
```

Callers wrote `try await loader.load(url:)` trusting the protocol. The HTTPS-only loader silently breaks them. Fix by tightening the protocol, not the conformance — or by splitting the protocol with ISP.

### I — Interface Segregation Principle (ISP)

> Clients should not be forced to depend on protocols they do not use.

Fat protocols become coupling magnets.

```swift
// ❌ One mega-protocol that nobody fully implements
protocol UserService {
    func fetch(id: UUID) async throws -> User
    func update(_ user: User) async throws
    func delete(id: UUID) async throws
    func search(query: String) async throws -> [User]
    func uploadAvatar(_ data: Data, for id: UUID) async throws
    func subscribe() async throws -> User
}

// ✅ Slice by use-site needs
protocol UserReader   { func fetch(id: UUID) async throws -> User }
protocol UserSearcher { func search(query: String) async throws -> [User] }
protocol UserMutator {
    func update(_ user: User) async throws
    func delete(id: UUID) async throws
}
```

A profile screen depends on `UserReader`. A search screen depends on `UserSearcher`. Neither has to pretend to support upload.

### D — Dependency Inversion Principle (DIP)

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

The ViewModel (high-level) depends on a `FeedRepository` *protocol* (abstraction), not on `FeedRepositoryImpl` (low-level). In Swift + Factory:

```swift
// Domain (high-level, abstraction)
protocol FeedRepository: Sendable {
    func feed() async throws -> [FeedItem]
}

// Data (low-level, concretion)
struct FeedRepositoryImpl: FeedRepository {
    @Injected(\.feedRemoteDataSource) private var remote
    func feed() async throws -> [FeedItem] {
        try await remote.fetch().map(FeedItemMappers.toDomain)
    }
}

// DI seam (only place that knows both)
extension Container {
    var feedRepository: Factory<FeedRepository> {
        self { FeedRepositoryImpl() }
    }
}

// Presentation depends on the abstraction
@Observable
@MainActor
final class FeedViewModel {
    @ObservationIgnored @Injected(\.feedRepository) private var repository
    // …
}
```

Tests replace `feedRepository` with a fake in a `Container.shared.reset()` block. Production code stays untouched.

---

## 5. Clean Code

### What is Clean Code?

Code another engineer can read at full speed without reaching for a debugger. It reveals intent, hides accidental complexity, and lets the reader trust the names.

### Why Write Clean Code?

We read code far more than we write it. Every minute spent making a function clearer saves an hour of someone (often future-you) puzzling over it at 2am during an incident.

### When to Write Clean Code?

The first time. Cleanup-as-a-second-pass is a myth — by the time you "come back to clean it up" you've forgotten the context and shipped two more features on top.

### Naming

Names are 80% of clean code. Good Swift names answer *what is this* and *what is this measured in / shaped like*, never *how is it implemented*.

```swift
// ❌ Implementation-leaked, abbreviated, vague
let usrLst: [Usr] = fetchU()
let t = Date().timeIntervalSince1970
func calc(_ x: Int, _ y: Int) -> Int { /* … */ }

// ✅ Intent-revealing, full words, units in the name when they matter
let activeUsers: [User] = await fetchActiveUsers()
let nowEpochSeconds = Date().timeIntervalSince1970
func totalPriceInCents(quantity: Int, unitPriceInCents: Int) -> Int { /* … */ }
```

Pluralise collections (`users`, not `userArray`). Avoid type-encoded prefixes (`strName`). Booleans read as predicates (`isLoading`, `hasUnsavedChanges`).

### Functions

- **Small** — most functions fit on a screen. If yours doesn't, it's at least two functions pretending to be one.
- **One level of abstraction per body** — orchestration functions delegate; leaf functions do the work.
- **Few parameters** — three is comfortable, four is a smell, five+ is two parameter objects waiting to be born.
- **No flag parameters.** Replace `func send(_ msg: Message, asDraft: Bool)` with two functions: `func send(_ msg: Message)` and `func saveDraft(_ msg: Message)`.

```swift
// ❌ Six parameters, two unrelated jobs, flag parameter
func processOrder(_ order: Order, taxRate: Decimal, applyDiscount: Bool,
                  shippingMethod: ShippingMethod, notifyUser: Bool, dryRun: Bool) -> Receipt

// ✅ Smaller, focused, no flags
func price(for order: Order, taxRate: Decimal, discounts: [DiscountStrategy]) -> Money
func charge(_ order: Order, with method: PaymentMethod) async throws -> Receipt
func notifyCustomer(of receipt: Receipt) async throws
```

### Avoid Magic Numbers and Strings

Constants live in named declarations, not in literals scattered through the body.

```swift
// ❌
if attempts > 3 { throw NetworkError.tooManyRetries }
configuration.timeoutIntervalForRequest = 30

// ✅
private enum Network {
    static let maxRetries = 3
    static let requestTimeoutSeconds: TimeInterval = 30
}

if attempts > Network.maxRetries { throw NetworkError.tooManyRetries }
configuration.timeoutIntervalForRequest = Network.requestTimeoutSeconds
```

For user-visible strings, route through `String(localized:)`:

```swift
Text(String(localized: "feed.empty.title", defaultValue: "No items yet"))
```

### Optionals and `guard`

`guard` is the Swift idiom for early exit. It keeps the happy path flat and unambiguous.

```swift
// ❌ Pyramid of doom
func loadUser(id: UUID?) async throws -> User? {
    if let id = id {
        if let user = try? await repository.fetch(id: id) {
            if user.isActive { return user }
        }
    }
    return nil
}

// ✅ Flat happy path
func loadUser(id: UUID?) async throws -> User {
    guard let id else { throw UserError.missingId }
    let user = try await repository.fetch(id: id)
    guard user.isActive else { throw UserError.inactive }
    return user
}
```

Reach for `if let` only when you genuinely need both branches.

### Error Handling: `throws` and `Result`

Two idiomatic shapes; pick the one that matches the call site.

| Shape | When |
|-------|------|
| `func foo() async throws -> T` | The natural shape for a single async operation. Composes with `try await`. Use across most of the Data and Domain layers. |
| `func foo() async -> Result<T, FooError>` | Use when callers need to *inspect* errors as values without `do/catch`, typically at the ViewModel ↔ View boundary. |

```swift
// Domain: throws — propagates up, easy to chain.
func feed() async throws -> [FeedItem]

// ViewModel ↔ View: state captures the outcome.
private(set) var state: FeedUiState = .idle  // .success([…]) | .error(message:)
```

Avoid `throws` inside SwiftUI `body` — it's non-throwing by design. Capture the error in `state` and render it.

### Exhaustive `switch` on Enums

```swift
enum FeedUiState {
    case idle
    case loading
    case success([FeedItem])
    case error(message: String)
}

@ViewBuilder
func render(_ state: FeedUiState) -> some View {
    switch state {
    case .idle:                    EmptyView()
    case .loading:                 ProgressView()
    case .success(let items):      FeedList(items: items)
    case .error(let message):      ErrorBanner(message: message)
    }
}
```

No `@unknown default`, no fall-through — every case is explicit. Adding a new case becomes a compiler-enforced TODO list.

### Value Types vs Reference Types

- **`struct`** for `UiState`, `Event`, DTOs, domain models, fixtures — value semantics make state changes obvious and SwiftUI's diffing reliable.
- **`final class`** for ViewModels (they own mutable state and lifetime), data sources, repositories — anywhere identity matters or `@Observable` is used.
- **`actor`** when an object guards mutable state from concurrent access (e.g. an in-memory cache shared across `Task`s).

```swift
// Value: cheap to copy, fundamentally immutable view
struct FeedItem: Identifiable, Equatable, Sendable { /* … */ }

// Reference: owns mutable state + lifecycle
@Observable @MainActor
final class FeedViewModel { /* … */ }

// Actor: shared, mutable, concurrent
actor InMemoryFeedCache {
    private var items: [UUID: FeedItem] = [:]
    func get(_ id: UUID) -> FeedItem? { items[id] }
    func put(_ item: FeedItem) { items[item.id] = item }
}
```

### Comments

Default to **no comments**. Reach for them only when the *why* is non-obvious — a workaround for a known bug, a constraint that isn't expressible in code, behaviour that would surprise a reader:

```swift
// ✅ Documents a non-obvious "why"
// Apple's URLSession ignores `httpAdditionalHeaders` when the same key is set
// on a per-request basis, so we copy auth onto every URLRequest explicitly.
request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
```

Never paraphrase what the code already says. `// Loop through users` adds no information that `for user in users` doesn't already convey.

---

## 6. Swift Concurrency

### What is Threading on iOS?

iOS apps run on a host process with one foreground UI thread (the main thread) and a pool of background threads managed by libdispatch (GCD) and, since Swift 5.5, by the Swift concurrency runtime. **Anything that touches `UIView` / `SwiftUI.View` state must run on the main thread.** Long-running work (network, disk, decoding, JSON parsing) must move off it or the UI freezes.

### What is Swift Concurrency?

Swift Concurrency is the language-level system for asynchronous and concurrent code introduced in Swift 5.5 (2021) and matured in 5.10 (2024). The four primitives:

- **`async` functions** — declare that a function can suspend; the compiler enforces that you call them from inside another `async` context.
- **`await`** — the syntactic suspension point. The current task yields its thread while the awaited operation runs.
- **`Task`** — a unit of asynchronous work, with cancellation and priority.
- **Actors** — reference types that serialise access to their own mutable state.

It replaces the old `DispatchQueue.async + completionHandler` style. New code should use Swift Concurrency end-to-end; only interop with legacy APIs justifies falling back to GCD.

### `async` / `await`

```swift
// Old (callback): nested, error-prone
func loadFeed(completion: @escaping (Result<[FeedItem], Error>) -> Void) {
    URLSession.shared.dataTask(with: url) { data, _, error in
        if let error = error { completion(.failure(error)); return }
        guard let data = data else { /* … */ return }
        do {
            let items = try decoder.decode([FeedItem].self, from: data)
            completion(.success(items))
        } catch {
            completion(.failure(error))
        }
    }.resume()
}

// New: linear, throws
func loadFeed() async throws -> [FeedItem] {
    let (data, _) = try await URLSession.shared.data(from: url)
    return try decoder.decode([FeedItem].self, from: data)
}
```

`await` is a *suspension point*. While the operation runs, the thread is free to do other work; when the result is ready, the calling task resumes (often on a different thread). You don't need to know which thread — that's the runtime's job — but you do need to know your **actor isolation**.

### Structured Concurrency

When a `Task` is started inside another `Task`, it becomes a child. When the parent is cancelled, all children are cancelled. When the parent throws, all children are cancelled. This is *structured concurrency*: scope is the unit of lifetime.

```swift
// Sequential — total time = A + B
let a = try await fetchA()
let b = try await fetchB(using: a)

// Concurrent — total time = max(A, B); structured cancellation
async let a = fetchA()
async let b = fetchB()
let (resolvedA, resolvedB) = try await (a, b)
```

For dynamic counts, use `TaskGroup`:

```swift
func fetchAll(ids: [UUID]) async throws -> [User] {
    try await withThrowingTaskGroup(of: User.self) { group in
        for id in ids {
            group.addTask { try await fetchUser(id: id) }
        }
        var users: [User] = []
        for try await user in group { users.append(user) }
        return users
    }
}
```

If any child throws, the group cancels the rest. No leaks. No callback ladder.

### Actor Isolation and `@MainActor`

Actors serialise their mutable state. A pure data actor:

```swift
actor InMemoryCache<Key: Hashable, Value> {
    private var storage: [Key: Value] = [:]
    func get(_ key: Key) -> Value? { storage[key] }
    func put(_ key: Key, _ value: Value) { storage[key] = value }
}

let cache = InMemoryCache<UUID, FeedItem>()
let item = await cache.get(id)              // await — crossing actor boundary
```

`@MainActor` is the actor *every UI thing* runs on. SwiftUI Views, `UIView`s, ViewModels that publish UI state — all `@MainActor`:

```swift
@MainActor
@Observable
final class FeedViewModel {
    private(set) var state: FeedUiState = .idle

    func refresh() async {
        // We're on @MainActor here.
        state = .loading
        // `getFeed()` is non-isolated; the runtime hops off main while awaiting.
        let items = try? await getFeed()
        // Resumes back on @MainActor before mutating state.
        state = .success(items ?? [])
    }
}
```

Three rules:

1. **`@MainActor`-isolate every ViewModel.** SwiftUI reads `state` from the main thread; mutating it off-main is a runtime error.
2. **Don't `@MainActor`-isolate Use Cases, Repositories, Data Sources.** They should be free to run on any thread; the ViewModel hops back to main after `await`.
3. **`Sendable` conformance** is required for types passed across actor boundaries. Domain models should be `Sendable` (use `struct` + value types where possible).

### Cancellation

A `Task` is cancellable. Long-running work should *check* for cancellation:

```swift
func slowFilter(_ items: [Item]) async throws -> [Item] {
    var result: [Item] = []
    for item in items {
        try Task.checkCancellation()
        if await passes(item) { result.append(item) }
    }
    return result
}
```

`URLSession.data(for:)` checks cancellation natively. Manual loops, `Task.sleep`, and `withCheckedThrowingContinuation`-wrapped work need to check explicitly.

When a SwiftUI View's `.task { }` runs and the View disappears, the task is cancelled automatically — that's structured cancellation at the UI boundary.

### Common Patterns

#### Wrapping callback APIs

```swift
func legacyFetch() async throws -> Data {
    try await withCheckedThrowingContinuation { continuation in
        legacyLibrary.fetch { result in
            switch result {
            case .success(let data): continuation.resume(returning: data)
            case .failure(let err):  continuation.resume(throwing: err)
            }
        }
    }
}
```

#### Timeout

```swift
func withTimeout<T: Sendable>(
    _ seconds: TimeInterval,
    operation: @escaping @Sendable () async throws -> T
) async throws -> T {
    try await withThrowingTaskGroup(of: T.self) { group in
        group.addTask { try await operation() }
        group.addTask {
            try await Task.sleep(for: .seconds(seconds))
            throw TimeoutError()
        }
        let first = try await group.next()!
        group.cancelAll()
        return first
    }
}
```

#### Debounce (search-as-you-type)

See §10 *ViewModel — Debouncing User Input* for the full pattern using `AsyncStream`.

### `AsyncSequence`

The `for await` cousin of `Sequence`. Anything producing values over time can be modelled as an `AsyncSequence`:

```swift
struct Ticker: AsyncSequence {
    typealias Element = Date
    let interval: Duration

    struct AsyncIterator: AsyncIteratorProtocol {
        let interval: Duration
        mutating func next() async throws -> Date? {
            try await Task.sleep(for: interval)
            return Date()
        }
    }

    func makeAsyncIterator() -> AsyncIterator { AsyncIterator(interval: interval) }
}

let ticker = Ticker(interval: .seconds(1))
for try await tick in ticker { print("tick at \(tick)") }
```

For most ViewModel work, `AsyncStream` and `AsyncThrowingStream` are the practical shapes — see §10.

### Error Handling

Async work uses the same `throws` machinery as sync code:

```swift
do {
    let items = try await repository.feed()
    state = .success(items)
} catch let urlError as URLError where urlError.code == .notConnectedToInternet {
    state = .error(message: "You appear to be offline.")
} catch {
    state = .error(message: error.localizedDescription)
}
```

For `Result`-shaped APIs at boundaries, see §5 *Clean Code → Error Handling*.

### Best Practices

- **Default new code to `async`/`await`.** Don't add new callback APIs.
- **Mark ViewModels `@MainActor`.** Avoid sprinkling `await MainActor.run { }`.
- **Make domain models `Sendable`** so they cross actor boundaries cheaply.
- **Don't use `Task { }` inside View bodies.** Use `.task { }` — it ties lifetime to the View and cancels on disappear.
- **Avoid `DispatchQueue.main.async` in new code.** It bypasses Swift's actor checks.
- **No `runBlocking` equivalent.** If you need synchronous, the answer is *don't*; restructure callers to be `async`.

---

## 7. Data Sources

### What are Data Sources?

The thinnest layer over an external system — a network API, a SwiftData store, a Keychain item, an `UserDefaults` bucket. A data source has **one job**: get bytes in or bytes out, with no business interpretation.

### Why Separate Data Sources?

- **One reason to change.** When the API contract changes, only the remote data source moves; the repository's contract with the rest of the app is preserved through mappers.
- **Independent testability.** Stubbing a `URLProtocol` in the data source is far cheaper than stubbing the whole repository graph.
- **Multiple sources, one repository.** A repository can compose remote + local + in-memory sources without those sources knowing about each other.

### When to Create a Data Source?

Every time the repository talks to an external system. If the repository would otherwise hold a `URLSession` directly, you need a remote data source.

### Types of Data Sources

| Kind | Protocol suffix | Implementation suffix | Storage |
|------|-----------------|----------------------|---------|
| Remote | `RemoteDataSource` | `RemoteDataSourceImpl` | HTTP / URLSession |
| Local | `LocalDataSource` | `LocalDataSourceImpl` | SwiftData, file system |
| In-memory cache | `Cache` | `CacheImpl` (or `actor`) | RAM |

### Remote Data Source

```swift
// Domain stays clean — protocol lives in Data.
protocol FeedRemoteDataSource: Sendable {
    func fetch() async throws -> [FeedItemDto]
    func fetch(id: UUID) async throws -> FeedItemDto
}

struct FeedRemoteDataSourceImpl: FeedRemoteDataSource {
    @Injected(\.urlSession) private var session

    func fetch() async throws -> [FeedItemDto] {
        let request = try FeedAPI.list.urlRequest()
        let (data, response) = try await session.data(for: request)
        try response.validateHTTPStatus()
        return try JSONDecoder.api.decode([FeedItemDto].self, from: data)
    }

    func fetch(id: UUID) async throws -> FeedItemDto {
        let request = try FeedAPI.detail(id).urlRequest()
        let (data, response) = try await session.data(for: request)
        try response.validateHTTPStatus()
        return try JSONDecoder.api.decode(FeedItemDto.self, from: data)
    }
}
```

`FeedAPI` is the endpoint enum from §12. The data source converts that to a `URLRequest`, awaits the bytes, decodes the DTO, and returns. No business interpretation, no mapping to domain types, no caching.

### Local Data Source

```swift
protocol FeedLocalDataSource: Sendable {
    func cached() async throws -> [FeedItemModel]
    func upsert(_ items: [FeedItemModel]) async throws
    func clear() async throws
}

actor FeedLocalDataSourceImpl: FeedLocalDataSource {
    private let context: ModelContext

    init(context: ModelContext) { self.context = context }

    func cached() throws -> [FeedItemModel] {
        try context.fetch(FetchDescriptor<FeedItemModel>())
    }

    func upsert(_ items: [FeedItemModel]) throws {
        for item in items { context.insert(item) }
        try context.save()
    }

    func clear() throws {
        try context.delete(model: FeedItemModel.self)
    }
}
```

Note the `actor` — SwiftData's `ModelContext` is not thread-safe, so the data source serialises access. See §14 *SwiftData* for the full container/context setup.

### In-Memory Cache

```swift
actor FeedInMemoryCache {
    private var items: [UUID: FeedItem] = [:]
    private var lastFetched: Date?
    private let ttl: TimeInterval

    init(ttl: TimeInterval = 60) { self.ttl = ttl }

    func get() -> [FeedItem]? {
        guard let last = lastFetched,
              Date().timeIntervalSince(last) < ttl
        else { return nil }
        return Array(items.values)
    }

    func put(_ items: [FeedItem]) {
        self.items = Dictionary(uniqueKeysWithValues: items.map { ($0.id, $0) })
        self.lastFetched = Date()
    }

    func invalidate() {
        items.removeAll()
        lastFetched = nil
    }
}
```

A repository composes the three (see §8).

### DTOs vs Models vs Domain Models

Three shapes of the *same conceptual entity*, each owning a different concern:

| Shape | Owner | Purpose | Lives in |
|-------|-------|---------|----------|
| `FeedItemDto` | Remote DS | Wire format — `Codable`, matches API JSON exactly | `Data/remote/dto/` |
| `FeedItemModel` | Local DS | Storage format — SwiftData `@Model`, matches schema | `Data/local/model/` |
| `FeedItem` | Domain | Business format — `struct`, `Identifiable`, `Sendable` | `Domain/model/` |

Mappers (`Data/mapper/FeedItemMappers.swift`) translate between them:

```swift
enum FeedItemMappers {
    static func toDomain(_ dto: FeedItemDto) -> FeedItem {
        FeedItem(id: dto.id, title: dto.title, publishedAt: dto.publishedAt)
    }

    static func toDomain(_ model: FeedItemModel) -> FeedItem {
        FeedItem(id: model.id, title: model.title, publishedAt: model.publishedAt)
    }

    static func toModel(_ domain: FeedItem) -> FeedItemModel {
        FeedItemModel(id: domain.id, title: domain.title, publishedAt: domain.publishedAt)
    }
}
```

Three shapes feel like duplication; in practice they decouple your business logic from the volatile parts (wire and storage formats), and each becomes a one-file change when the API or schema evolves.

---

## 8. Repositories

### What is a Repository?

The single entry point for the rest of the app to read or write a *domain concept*. The Use Case asks the repository for "the feed"; the repository decides whether to serve it from memory, disk, network, or some combination, and returns *domain types* — never DTOs, never SwiftData models.

### Why Use a Repository?

- **Hides the data-source mix.** Use Cases shouldn't know that "the feed" comes from three sources behind a cache strategy.
- **Single mapper site.** All DTO↔Domain and Model↔Domain translation happens at the repository boundary, in one direction, with no surprises further up.
- **Cache strategy lives somewhere sensible.** Cache-first, network-first, time-windowed, refresh-on-mutation — all of it concentrates in the repository.

### When to Create a Repository?

One per **domain aggregate** (`FeedRepository`, `OrderRepository`, `UserRepository`). Not one per data source, not one per screen.

### Repository Protocol (Domain Layer)

```swift
protocol FeedRepository: Sendable {
    func feed() async throws -> [FeedItem]
    func item(id: UUID) async throws -> FeedItem
    func refresh() async throws
}
```

The protocol lives in `Domain/repository/`. Its parameters and returns are domain types. No `URLRequest`, no `Codable`, no `@Model`.

### Repository Implementation (Data Layer)

```swift
struct FeedRepositoryImpl: FeedRepository {
    @Injected(\.feedRemoteDataSource) private var remote
    @Injected(\.feedLocalDataSource)  private var local
    @Injected(\.feedInMemoryCache)    private var cache

    func feed() async throws -> [FeedItem] {
        // 1. memory hit
        if let items = await cache.get() { return items }

        // 2. disk warm (display while refreshing)
        let cached = (try? await local.cached()) ?? []
        let domainCached = cached.map(FeedItemMappers.toDomain)
        if !domainCached.isEmpty { await cache.put(domainCached) }

        // 3. network refresh (always — keeps cache warm)
        let dtos   = try await remote.fetch()
        let domain = dtos.map(FeedItemMappers.toDomain)
        try await local.upsert(domain.map(FeedItemMappers.toModel))
        await cache.put(domain)
        return domain
    }

    func item(id: UUID) async throws -> FeedItem {
        if let items = await cache.get(),
           let hit = items.first(where: { $0.id == id }) {
            return hit
        }
        let dto = try await remote.fetch(id: id)
        return FeedItemMappers.toDomain(dto)
    }

    func refresh() async throws {
        let dtos = try await remote.fetch()
        let domain = dtos.map(FeedItemMappers.toDomain)
        try await local.upsert(domain.map(FeedItemMappers.toModel))
        await cache.put(domain)
    }
}
```

The Hilt-equivalent binding happens in a `Container` extension (see §13).

### Cache Strategies

| Strategy | When |
|----------|------|
| **Cache-only** | Reference data that never changes during a session (country codes). |
| **Cache-first** | Data that's expensive to fetch and tolerable when slightly stale (feed list on app open). |
| **Network-first** | Data that's user-critical and time-sensitive (account balance). |
| **Time-windowed** | Cache valid for `T` seconds; refresh after. Most user-facing list screens. |
| **Refresh-on-mutation** | Mutations invalidate the cache; next read re-fetches. Order creation. |

The repository owns the strategy. Use Cases just call `feed()` — they shouldn't have to ask *which strategy am I getting?*

### Errors

Repositories propagate errors via `throws`. Don't catch and swallow at this layer — the ViewModel will surface them as `UiState.error`. Translate transport-specific errors (`URLError`) to domain errors *only* when there's a domain-meaningful mapping:

```swift
func feed() async throws -> [FeedItem] {
    do {
        return try await remote.fetch().map(FeedItemMappers.toDomain)
    } catch let urlError as URLError where urlError.code == .notConnectedToInternet {
        throw FeedError.offline
    }
}
```

Otherwise let `URLError` bubble — most ViewModels render `error.localizedDescription` directly.

---

## 9. Use Cases

### What is a Use Case?

A single business operation, named as a verb phrase. `GetFeed`, `PlaceOrder`, `SignOutUser`, `ObserveCurrentSession`. The Use Case sits between the ViewModel and the repository (or repositories), and contains *only* business orchestration — *"first refresh, then return the most recent five"* — not data plumbing.

### Why Use Cases?

- **One place per business rule.** Multiple ViewModels share the rule by calling the same Use Case, not by reimplementing it.
- **Independent of UI.** Use Cases run in any context (background fetch, widget, App Intent) with the same behaviour.
- **Easy to test.** A Use Case with two repository collaborators is two fakes and an assertion.

### When to Create a Use Case?

When the ViewModel would otherwise need to call **two or more** repositories, or apply a **non-trivial rule** between fetching and exposing data. Don't create a thin wrapper:

```swift
// ❌ Wraps one repository call — delete it.
struct GetUserUseCase {
    @Injected(\.userRepository) private var repository
    func callAsFunction(id: UUID) async throws -> User {
        try await repository.fetch(id: id)
    }
}
```

If the only thing your Use Case does is `repository.fetch(id:)`, let the ViewModel call the repository directly.

### Base Protocols

```swift
protocol UseCase<Params, Output> {
    associatedtype Params
    associatedtype Output
    func callAsFunction(_ params: Params) async throws -> Output
}

protocol NoParamsUseCase<Output> {
    associatedtype Output
    func callAsFunction() async throws -> Output
}

protocol FlowUseCase<Params, Output: Sendable> {
    associatedtype Params
    associatedtype Output: Sendable
    func callAsFunction(_ params: Params) -> AsyncStream<Output>
}
```

`callAsFunction` lets callers invoke the Use Case like a function (`try await getFeed()`), which reads better than `try await getFeed.execute()`.

### Concrete Use Cases

```swift
// One-shot, no parameters
struct GetFeedUseCase: NoParamsUseCase {
    @Injected(\.feedRepository) private var repository
    func callAsFunction() async throws -> [FeedItem] {
        try await repository.feed()
    }
}

// One-shot, with parameters
struct GetFeedItemUseCase: UseCase {
    struct Params { let id: UUID }
    @Injected(\.feedRepository) private var repository
    func callAsFunction(_ params: Params) async throws -> FeedItem {
        try await repository.item(id: params.id)
    }
}

// Real business orchestration
struct PlaceOrderUseCase: UseCase {
    struct Params {
        let cart: Cart
        let paymentMethod: PaymentMethod
    }
    @Injected(\.orderRepository)   private var orders
    @Injected(\.paymentRepository) private var payments
    @Injected(\.analyticsService)  private var analytics

    func callAsFunction(_ params: Params) async throws -> OrderReceipt {
        let order   = try await orders.create(cart: params.cart)
        let receipt = try await payments.charge(order: order, with: params.paymentMethod)
        analytics.track(.orderPlaced(orderId: order.id, total: order.total))
        return OrderReceipt(order: order, payment: receipt)
    }
}

// Reactive
struct ObserveActiveSessionUseCase: FlowUseCase {
    struct Params {}
    @Injected(\.sessionRepository) private var sessions
    func callAsFunction(_ params: Params) -> AsyncStream<Session?> {
        sessions.observeActive()
    }
}
```

### Composing Use Cases

A Use Case can call another Use Case when the dependency makes sense:

```swift
struct RefreshAndGetFeedUseCase: NoParamsUseCase {
    @Injected(\.refreshFeedUseCase) private var refresh
    @Injected(\.getFeedUseCase)     private var get

    func callAsFunction() async throws -> [FeedItem] {
        try await refresh()
        return try await get()
    }
}
```

Keep the composition shallow. If you find yourself composing more than three Use Cases inside another Use Case, the ViewModel probably belongs at that layer instead.

### Unit Testing a Use Case

```swift
@Suite struct PlaceOrderUseCaseTests {
    init() { Container.shared.reset() }

    @Test
    func happyPath() async throws {
        let cart = Cart.fixture
        let order = Order.fixture
        Container.shared.orderRepository.register { FakeOrders(createResult: .success(order)) }
        Container.shared.paymentRepository.register { FakePayments(chargeResult: .success(.fixture)) }
        Container.shared.analyticsService.register { FakeAnalytics() }
        let sut = PlaceOrderUseCase()

        let receipt = try await sut(.init(cart: cart, paymentMethod: .applePay))

        #expect(receipt.order.id == order.id)
    }
}
```

Two fakes, one assertion. No simulator, no `URLSession`.

---

## 10. ViewModel

### What is a ViewModel?

The owner of a screen's state and the interpreter of user intent. On iOS in 2026, it's an `@Observable` `@MainActor` reference type. It does not render UI, it does not contain `View` types, and it never imports `SwiftUI` for anything beyond `@MainActor` and (optionally) the `@Observable` macro.

### Why Use ViewModel?

- **Testable.** A pure Swift class is trivial to drive from Swift Testing.
- **Stable across UI changes.** The View is the volatile layer; the ViewModel survives every redesign.
- **Concurrency-safe.** `@MainActor` isolation removes a class of races.

### When to Use ViewModel?

Every screen with non-trivial state or async work. See §1 *When to Use MVVM?* for the threshold.

### UI State Design

Two idiomatic shapes — choose based on whether the screen's states are *mutually exclusive* or *independent sections*.

**Enum (mutually exclusive — most screens):**

```swift
enum FeedUiState: Equatable {
    case idle
    case loading
    case success([FeedItem])
    case error(message: String, isRetryable: Bool)
}
```

The screen shows *one* of: empty, spinner, content, error.

**Struct with `AsyncData<T>` sections (dashboards with independent regions):**

```swift
enum AsyncData<T: Equatable>: Equatable {
    case idle, loading
    case success(T)
    case error(message: String)
}

struct ProfileUiState: Equatable {
    var header: AsyncData<ProfileHeader> = .idle
    var posts:  AsyncData<[Post]>        = .idle
    var stats:  AsyncData<ProfileStats>  = .idle
}
```

The header can be `.success` while the posts are still `.loading` — independent rendering.

`AsyncData<T>` is general enough that it lives in a shared place: `Presentation/common/AsyncData.swift`.

### Full ViewModel with Events

```swift
enum FeedEvent: Equatable {
    case showRetrySnackbar
    case navigateToDetail(id: UUID)
}

@Observable
@MainActor
final class FeedViewModel {
    private(set) var state: FeedUiState = .idle

    @ObservationIgnored @Injected(\.getFeedUseCase)     private var getFeed
    @ObservationIgnored @Injected(\.refreshFeedUseCase) private var refreshFeed

    private let eventsContinuation: AsyncStream<FeedEvent>.Continuation
    let events: AsyncStream<FeedEvent>

    init() {
        (events, eventsContinuation) = AsyncStream<FeedEvent>.makeStream(
            bufferingPolicy: .bufferingOldest(1)
        )
    }

    func onAppear() async {
        guard case .idle = state else { return }
        await load()
    }

    func onRetry() async { await load() }

    func onSelect(_ id: UUID) {
        eventsContinuation.yield(.navigateToDetail(id: id))
    }

    private func load() async {
        state = .loading
        do {
            let items = try await getFeed()
            state = .success(items)
        } catch {
            state = .error(message: error.localizedDescription, isRetryable: true)
            eventsContinuation.yield(.showRetrySnackbar)
        }
    }
}
```

Rules:

- **`@ObservationIgnored` on injected dependencies.** They are not part of the observable surface.
- **`private(set) var state`.** Writes only from inside the ViewModel.
- **Two streams: `state` (long-lived) and `events` (one-shot).** Conflating them re-fires events on every re-render.
- **`bufferingOldest(1)`** for events — if a snackbar is requested twice before the View consumes the stream, drop the older one.

### Debouncing User Input

For search-as-you-type, throttle without losing the latest value:

```swift
@Observable
@MainActor
final class SearchViewModel {
    private(set) var state: SearchUiState = .idle
    var query: String = "" {
        didSet { queryContinuation.yield(query) }
    }

    @ObservationIgnored @Injected(\.searchUseCase) private var search

    private let queryContinuation: AsyncStream<String>.Continuation
    private let queryStream: AsyncStream<String>

    init() {
        (queryStream, queryContinuation) = AsyncStream<String>.makeStream()
        Task { @MainActor [weak self] in
            await self?.observeQuery()
        }
    }

    private func observeQuery() async {
        var debounceTask: Task<Void, Never>?
        for await q in queryStream {
            debounceTask?.cancel()
            debounceTask = Task { @MainActor [weak self] in
                try? await Task.sleep(for: .milliseconds(300))
                guard !Task.isCancelled else { return }
                await self?.runSearch(q)
            }
        }
    }

    private func runSearch(_ q: String) async {
        guard !q.isEmpty else { state = .idle; return }
        state = .loading
        do {
            let results = try await search(.init(query: q))
            state = .success(results)
        } catch {
            state = .error(message: error.localizedDescription)
        }
    }
}
```

The pattern: an `AsyncStream` of inputs, a task that sleeps 300ms after each input and runs the search only if it wasn't cancelled by a newer input.

### Combining Multiple Reactive Sources

When a screen depends on two or more long-lived streams (current user + feature flags + saved items), use a single `Task` and `merge`/`zip` semantics from `AsyncAlgorithms`, or compose them explicitly:

```swift
func observeAll() async {
    async let user  = currentUserStream.first(where: { _ in true })
    async let flags = featureFlagsStream.first(where: { _ in true })
    let (u, f) = await (user, flags)
    // … combine into UiState …
}
```

For genuine *combine-latest* semantics, use Combine's `Publisher.combineLatest` and bridge to `AsyncSequence` with `.values`:

```swift
let combined = user.combineLatest(flags).values
for await (u, f) in combined { /* update state */ }
```

### Unit Testing the ViewModel

Covered in §1 *Unit Testing the ViewModel* — every test resets `Container.shared`, registers fakes, drives the ViewModel, and asserts on `state` and events.

---

## 11. SwiftUI

### What is SwiftUI?

Apple's declarative UI framework, introduced in 2019 and Swift Concurrency-native since iOS 15. You describe the UI as a pure function of state; SwiftUI diffs old and new and applies the minimal animation. This is the opposite of UIKit's imperative `addSubview` / `setNeedsLayout` cycle.

### Why Use SwiftUI?

- **Less code.** A typical screen is 30–50% smaller than its UIKit equivalent.
- **Pure-function rendering.** Easier to reason about, test, and snapshot.
- **First-class concurrency.** `.task { }`, `@Observable`, `async`/`await` everywhere.
- **Cross-platform.** The same View runs on iPad, Mac, watchOS, and visionOS with platform-specific adaptations.

### When to Use SwiftUI?

For every new screen. UIKit interop is fine where needed (`UIViewControllerRepresentable`), but no new screens should be UIKit-first.

### Core Concepts

```swift
struct Greeting: View {
    let name: String
    var body: some View {
        Text("Hello, \(name)!")
            .font(.title)
            .padding()
    }
}
```

- **`View` is a protocol.** Every UI primitive (`Text`, `Image`, `VStack`) is a `View`.
- **`some View`** is an opaque return type — *some specific View, the compiler will infer it*.
- **Modifiers return new Views.** `.padding()` doesn't mutate; it wraps.
- **`body` is a value** — recomputed when state changes.

### Property Wrappers

| Wrapper | Owner | Purpose |
|---------|-------|---------|
| `@State` | The View | View-local mutable state. Value types only. |
| `@Binding` | Caller's `@State` | A two-way reference to someone else's `@State`. |
| `@Bindable` | An `@Observable` class | Lets the View write `$model.field` to bind to a property. |
| `@Environment` | The runtime | System-injected values (`\.colorScheme`, `\.dismiss`, `\.modelContext`). |
| `@AppStorage` | `UserDefaults` | A `@State`-shaped binding to a UserDefaults key. |
| `@SceneStorage` | Per-scene state | Survives scene restoration. |

```swift
struct LoginScreen: View {
    @State private var email: String = ""
    @State private var password: String = ""
    @State private var isLoading: Bool = false
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        Form {
            TextField("Email", text: $email)
            SecureField("Password", text: $password)
            Button("Sign in") { Task { await signIn() } }
                .disabled(isLoading || email.isEmpty || password.isEmpty)
        }
    }

    private func signIn() async { /* … */ }
}
```

### State Hoisting

Pure leaf Views accept their state from the outside and emit changes through closures. They don't own state:

```swift
// ❌ Leaf View owns state — not reusable, not testable
struct Counter: View {
    @State private var count = 0
    var body: some View {
        VStack {
            Text("\(count)")
            Button("+") { count += 1 }
        }
    }
}

// ✅ State lifted to caller — leaf is pure
struct Counter: View {
    let count: Int
    let onIncrement: () -> Void
    var body: some View {
        VStack {
            Text("\(count)")
            Button("+", action: onIncrement)
        }
    }
}
```

The hoisted version is testable, reusable, and previewable.

### Screen / Content Pattern

The single most important pattern in this document. Every screen is split into two Views:

- **`XxxScreen`** — *stateful*. Resolves the ViewModel, observes state, drains events, hands rendering off to `XxxContent`.
- **`XxxContent`** — *stateless*. Pure function of `UiState` plus closures. No `@Injected`, no `Task`, no `NavigationStack`.

Why split:

| Benefit | What it unlocks |
|---------|-----------------|
| Previews per state | `#Preview` blocks render `XxxContent` with hand-built `UiState` literals — no ViewModel, no fakes. |
| Snapshot tests are cheap | swift-snapshot-testing snapshots `XxxContent` with sample states; no app boot. |
| Unit-test the ViewModel | `state` is a value the test compares. |
| UI tests target Content | ViewInspector tests `XxxContent` in-process (see `ios_testing.md` §8). |
| Integration tests target Screen | XCUITest only when wiring needs verification. |

#### Anatomy

```swift
// FeedContent.swift — stateless
struct FeedContent: View {
    let state: FeedUiState
    let onRetry: () -> Void
    let onSelect: (UUID) -> Void

    var body: some View {
        switch state {
        case .idle, .loading:
            ProgressView()
        case .success(let items):
            List(items) { item in
                Button(action: { onSelect(item.id) }) {
                    FeedRow(item: item)
                }
            }
        case .error(let message, let isRetryable):
            ErrorBanner(message: message, retry: isRetryable ? onRetry : nil)
        }
    }
}

#Preview("loading") { FeedContent(state: .loading, onRetry: {}, onSelect: { _ in }) }
#Preview("success") {
    FeedContent(
        state: .success([.fixture, .fixture]),
        onRetry: {}, onSelect: { _ in }
    )
}
#Preview("error") {
    FeedContent(
        state: .error(message: "Offline", isRetryable: true),
        onRetry: {}, onSelect: { _ in }
    )
}
```

```swift
// FeedScreen.swift — stateful
struct FeedScreen: View {
    @State private var viewModel = FeedViewModel()
    let onNavigateToDetail: (UUID) -> Void

    var body: some View {
        FeedContent(
            state:    viewModel.state,
            onRetry:  { Task { await viewModel.onRetry() } },
            onSelect: viewModel.onSelect
        )
        .task { await viewModel.onAppear() }
        .task {
            for await event in viewModel.events {
                switch event {
                case .showRetrySnackbar:        break  // snackbar coordinator
                case .navigateToDetail(let id): onNavigateToDetail(id)
                }
            }
        }
    }
}
```

The Screen owns: ViewModel resolution, lifecycle (`.task`), event handling, navigation delegation.
The Content owns: rendering.

Anything that would be hard to write in the Content (a `Task`, a `NavigationStack`, a Factory injection, an `@Environment(\.modelContext)`) belongs in the Screen.

### Side Effects

| Modifier | When |
|----------|------|
| `.task { }` | Async work scoped to the View's lifetime. Cancels on disappear. **Default for ViewModel-load.** |
| `.task(id:)` | Re-runs when `id` changes. Useful for parameter-driven loads. |
| `.onAppear { }` | Synchronous-only; legacy. Avoid for new code. |
| `.onChange(of:)` | Reacts to a value change. |
| `.refreshable { }` | Pull-to-refresh handler. |

```swift
List(items) { row(for: $0) }
    .refreshable { await viewModel.onPullToRefresh() }
    .task(id: viewModel.userId) { await viewModel.loadProfile() }
```

### Theming with Design Tokens

iOS uses environment values rather than a `Theme` data class. A `DesignSystem` SPM package typically exposes:

```swift
public enum DS {
    public enum Colors {
        public static let primary    = Color("primary",   bundle: .module)
        public static let surface    = Color("surface",   bundle: .module)
        public static let onSurface  = Color("onSurface", bundle: .module)
    }
    public enum Spacing {
        public static let s:  CGFloat = 4
        public static let m:  CGFloat = 8
        public static let l:  CGFloat = 16
        public static let xl: CGFloat = 24
    }
}
```

Asset catalogs handle light/dark variants. Use Dynamic Type (`.font(.headline)`) rather than hard-coded sizes.

### Animations

```swift
withAnimation(.spring(duration: 0.3)) {
    showDetails.toggle()
}

Image(systemName: "star.fill")
    .symbolEffect(.bounce, value: tapCount)
```

Defaults are good; reach for explicit `withAnimation` blocks when you need a specific curve.

### Navigation with `NavigationStack`

```swift
struct AppNavHost: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            FeedScreen(onNavigateToDetail: { path.append(Route.detail($0)) })
                .navigationDestination(for: Route.self) { route in
                    switch route {
                    case .detail(let id): FeedDetailScreen(id: id)
                    }
                }
        }
    }
}

enum Route: Hashable {
    case detail(UUID)
}
```

Screens take navigation as closures (`onNavigateToDetail`), never a `NavigationPath` directly — keeps them testable without booting the stack.

### Performance Best Practices

- **Make domain types `Equatable`.** SwiftUI uses `==` to decide whether to re-render.
- **Use `LazyVStack` / `LazyHStack`** for long lists; reserve `VStack` for fixed-size composites.
- **Stable IDs.** `Identifiable` with a stable `id` lets SwiftUI diff incrementally.
- **`.id(...)` to force resets.** When state changes such that *all* internal state should reset (e.g. switching tabs), apply `.id(activeTab)`.
- **Avoid `AnyView`.** It erases type information and forces SwiftUI to fall back to full rebuilds.

### Testing Entry Points

- Content tests → `ios_testing.md` §8 (ViewInspector).
- Screen tests → `ios_testing.md` §7 + §8 (XCUITest or in-process with Factory reset).
- Snapshot tests → `ios_testing.md` §9 (swift-snapshot-testing).

---

## 12. Network Operations with URLSession

### What is URLSession?

Apple's HTTP / HTTPS client. Connection pooling, system-level cache, native cancellation, async/await out of the box. It's the iOS analogue of OkHttp on Android — first-party, full-featured, and the right default.

### Why URLSession?

- **First-party.** No third-party dependency for a problem Apple has already solved.
- **Async-native.** `URLSession.shared.data(for:)` is `async throws`.
- **Configurable.** Per-session configuration for caching, cookies, timeouts.
- **Interception via `URLProtocol`.** Auth and logging slot in without wrapping the API surface.

### When to Configure URLSession?

Every project. Don't ship `URLSession.shared` for production traffic — configure your own with sane timeouts, a named cache, and any custom protocols you need.

### Configured URLSession

```swift
extension URLSession {
    static let api: URLSession = {
        let config = URLSessionConfiguration.default
        config.timeoutIntervalForRequest  = 30
        config.timeoutIntervalForResource = 60
        config.httpAdditionalHeaders = [
            "Accept":     "application/json",
            "User-Agent": userAgent
        ]
        config.requestCachePolicy = .useProtocolCachePolicy
        config.urlCache = URLCache(
            memoryCapacity: 10 * 1024 * 1024,
            diskCapacity:   50 * 1024 * 1024,
            directory: URL.cachesDirectory.appending(path: "api")
        )
        config.protocolClasses = [AuthURLProtocol.self, LoggingURLProtocol.self]
        return URLSession(configuration: config)
    }()

    private static var userAgent: String {
        let bundle = Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "?"
        return "ExampleApp/\(bundle) iOS"
    }
}

extension Container {
    var urlSession: Factory<URLSession> {
        self { URLSession.api }.singleton
    }
}
```

### Endpoint Enum

A type-safe replacement for raw `URLRequest` construction:

```swift
enum FeedAPI {
    case list
    case detail(UUID)

    func urlRequest() throws -> URLRequest {
        var components = URLComponents(string: "https://api.example.com/v1/")!
        switch self {
        case .list:
            components.path += "feed"
        case .detail(let id):
            components.path += "feed/\(id.uuidString)"
        }
        guard let url = components.url else { throw NetworkError.invalidURL }
        var request = URLRequest(url: url)
        request.httpMethod = "GET"
        return request
    }
}
```

The remote data source consumes the enum (see §7).

### Authentication via URLProtocol

```swift
final class AuthURLProtocol: URLProtocol {
    override class func canInit(with request: URLRequest) -> Bool {
        request.url?.host?.contains("api.example.com") == true
    }
    override class func canonicalRequest(for request: URLRequest) -> URLRequest { request }

    override func startLoading() {
        Task {
            var mutable = request
            if let token = try? await TokenStore.shared.currentAccessToken() {
                mutable.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
            }
            let (data, response) = try await URLSession.shared.data(for: mutable)
            client?.urlProtocol(self, didReceive: response, cacheStoragePolicy: .notAllowed)
            client?.urlProtocol(self, didLoad: data)
            client?.urlProtocolDidFinishLoading(self)
        }
    }

    override func stopLoading() {}
}
```

For most apps, attaching auth directly to each `URLRequest` in the data source is simpler and easier to test — the `URLProtocol` route is for codebases where many data sources need to share interception logic.

### Token Refresh (Actor)

```swift
actor TokenStore {
    static let shared = TokenStore()

    private var current: AccessToken?
    private var refreshTask: Task<AccessToken, Error>?

    @Injected(\.keychainStore) private var keychain
    @Injected(\.authAPI)       private var authAPI

    func currentAccessToken() async throws -> String {
        if let token = current, !token.isExpired { return token.value }
        if let inFlight = refreshTask { return try await inFlight.value.value }
        let task = Task { try await refresh() }
        refreshTask = task
        defer { refreshTask = nil }
        let token = try await task.value
        self.current = token
        return token.value
    }

    private func refresh() async throws -> AccessToken { /* hit /auth/refresh */ }
}
```

Actor + single in-flight task = no thundering-herd refresh on a 401 burst.

### Certificate Pinning

```swift
final class PinningSessionDelegate: NSObject, URLSessionDelegate {
    func urlSession(
        _ session: URLSession,
        didReceive challenge: URLAuthenticationChallenge
    ) async -> (URLSession.AuthChallengeDisposition, URLCredential?) {
        guard let trust = challenge.protectionSpace.serverTrust,
              let leaf  = SecTrustGetCertificateAtIndex(trust, 0),
              let pinned = pinned(for: challenge.protectionSpace.host)
        else { return (.cancelAuthenticationChallenge, nil) }

        let serverHash = SecCertificateCopyData(leaf) as Data
        return serverHash == pinned
            ? (.useCredential, URLCredential(trust: trust))
            : (.cancelAuthenticationChallenge, nil)
    }

    private func pinned(for host: String) -> Data? { /* bundled .cer */ }
}
```

Wire the delegate when constructing the production session.

### Decoding & Error Handling

```swift
extension JSONDecoder {
    static let api: JSONDecoder = {
        let decoder = JSONDecoder()
        decoder.keyDecodingStrategy = .convertFromSnakeCase
        decoder.dateDecodingStrategy = .iso8601
        return decoder
    }()
}

enum NetworkError: LocalizedError {
    case invalidURL
    case http(status: Int, data: Data)
    case decoding(Error)
    case offline

    var errorDescription: String? {
        switch self {
        case .invalidURL:               "Internal error: invalid URL"
        case .http(let status, _):      "Server returned HTTP \(status)"
        case .decoding(let underlying): "Could not parse server response (\(underlying))"
        case .offline:                  "You appear to be offline."
        }
    }
}

extension URLResponse {
    func validateHTTPStatus() throws {
        guard let http = self as? HTTPURLResponse else { throw NetworkError.invalidURL }
        guard (200..<300).contains(http.statusCode) else {
            throw NetworkError.http(status: http.statusCode, data: Data())
        }
    }
}
```

### Paginated Endpoints

```swift
struct Page<T> {
    let items: [T]
    let nextCursor: String?
}

func fetchPage(cursor: String?) async throws -> Page<FeedItem> {
    var request = try FeedAPI.list.urlRequest()
    if let cursor {
        request.url?.append(queryItems: [.init(name: "cursor", value: cursor)])
    }
    let (data, response) = try await session.data(for: request)
    try response.validateHTTPStatus()
    let dto = try JSONDecoder.api.decode(PaginatedDto<FeedItemDto>.self, from: data)
    return Page(items: dto.items.map(FeedItemMappers.toDomain), nextCursor: dto.next)
}
```

---

## 13. Dependency Injection with Factory

### What is Factory?

A modern Swift DI library by Michael Long (`hmlongco`), built on property wrappers and a typed `Container`. It's the iOS analogue of Hilt: lightweight, container-based, supports scopes, and integrates with SwiftUI.

### Why Use Factory?

- **No reflection.** Pure Swift; no runtime type lookup, no surprises.
- **SwiftUI-friendly.** `@Injected` and `@LazyInjected` property wrappers read like `@StateObject`.
- **Easy test override.** `Container.shared.feedRepository.register { Fake() }` replaces the live binding for the duration of a test.
- **Scopes built in.** Singleton, cached, shared, unique — without manual wiring.

### When to Use Factory?

For every project beyond a single screen. The point at which you have a Repository + a Use Case + a ViewModel is the point at which init-injection by hand becomes tedious.

### Container Registration

```swift
import Factory

extension Container {
    // Singletons — same instance for the lifetime of the app
    var urlSession: Factory<URLSession> {
        self { URLSession.api }.singleton
    }

    // Plain — new instance per resolution
    var feedRemoteDataSource: Factory<FeedRemoteDataSource> {
        self { FeedRemoteDataSourceImpl() }
    }

    var feedRepository: Factory<FeedRepository> {
        self { FeedRepositoryImpl() }
    }

    var getFeedUseCase: Factory<GetFeedUseCase> {
        self { GetFeedUseCase() }
    }
}
```

Convention: one `Container+Registrations.swift` per feature package, holding only the bindings for types owned by that package. Shared infrastructure (URLSession, SwiftData container) lives in the host app's container extension.

### Injection at the Use Site

```swift
@Observable
@MainActor
final class FeedViewModel {
    @ObservationIgnored @Injected(\.getFeedUseCase) private var getFeed
}

struct FeedRepositoryImpl: FeedRepository {
    @Injected(\.feedRemoteDataSource) private var remote
}
```

`@Injected` resolves *eagerly* at property-access time. For circular references or heavy types, use `@LazyInjected`:

```swift
@LazyInjected(\.heavyDataProcessor) private var processor
```

### Scopes

| Scope | Behaviour | When |
|-------|-----------|------|
| *(default)* | New instance per resolution | Most stateless types — repositories, use cases. |
| `.singleton` | Single instance per `Container` for the app's lifetime | `URLSession`, SwiftData `ModelContainer`, analytics service. |
| `.cached` | One per resolution scope, recreated when the cache is cleared | Per-session services. |
| `.shared` | Weak-referenced singleton — kept alive while at least one consumer holds it | View-scoped services. |
| `.unique` | Always new — equivalent to default, but explicit | Documents intent when defaults change. |

```swift
var modelContainer: Factory<ModelContainer> {
    self { try! ModelContainer(for: FeedItemModel.self) }.singleton
}

var imagePipeline: Factory<ImagePipeline> {
    self { ImagePipeline.app }.singleton
}
```

### Assisted Injection (Parameters)

When a type needs runtime parameters at construction:

```swift
struct UserDetailViewModel {
    let userId: UUID
    @Injected(\.userRepository) private var repository

    init(userId: UUID) { self.userId = userId }
}

extension Container {
    var userDetailViewModel: ParameterFactory<UUID, UserDetailViewModel> {
        self { id in UserDetailViewModel(userId: id) }
    }
}

// Use site
@State private var viewModel = Container.shared.userDetailViewModel(userId)
```

### Test Overrides

Factory's killer feature for testing: `register` swaps a binding for the lifetime of the test, then `reset()` cleans up.

```swift
@Suite struct FeedViewModelTests {
    init() {
        Container.shared.reset()
    }

    @Test
    func successPath() async {
        Container.shared.feedRepository.register { FakeRepo(items: [.fixture]) }
        let sut = FeedViewModel()
        await sut.onAppear()
        #expect(sut.state == .success([.fixture]))
    }
}
```

For tests that need *all* bindings reset to defaults, the `init()` invocation of `Container.shared.reset()` is enough; for tests that should preserve some shared overrides, use scope-specific resets.

### Wiring at App Launch

```swift
@main
struct ExampleApp: App {
    init() {
        // Optional eager warm-up. Factory bindings are lazy by default.
        _ = Container.shared.urlSession()
        _ = Container.shared.modelContainer()
    }

    var body: some Scene {
        WindowGroup {
            AppNavHost()
                .modelContainer(Container.shared.modelContainer())
        }
    }
}
```

### Anti-Patterns

- ❌ Calling `Container.shared.feedRepository()` deep inside business logic — that's service-locator, not DI. Use `@Injected` at the property declaration site.
- ❌ Registering bindings inside `init()` of a non-test class — registrations belong in `Container` extensions.
- ❌ Marking a feature ViewModel as `.singleton` — it leaks across screens.
- ❌ Building parallel "fake" containers manually for tests — use `register` + `reset()`.

---

## 14. Data Storage

### SwiftData

#### What is SwiftData?

Apple's modern persistence framework (2023+, requires iOS 17+). It sits on top of Core Data but exposes a Swift-native API: `@Model`-annotated classes, typed queries, and an `async`-friendly `ModelContext`. It is the iOS analogue of Room.

#### Why Use SwiftData?

- **Type-safe schema.** Migrations are explicit; the schema is your code.
- **First-class Swift.** No managed-object subclasses, no Objective-C bridging.
- **iCloud sync.** Built in via CloudKit — opt-in per container.
- **Smaller surface than Core Data.** Easier to teach, fewer footguns.

#### When to Use SwiftData?

For most app-local persistence. Reach for Core Data only when you need a feature SwiftData doesn't yet support (heavy multi-store setups, custom value transformers, ordered relationships with sort indexes).

#### `@Model` Declaration

```swift
import SwiftData

@Model
final class FeedItemModel {
    @Attribute(.unique) var id: UUID
    var title: String
    var publishedAt: Date

    init(id: UUID, title: String, publishedAt: Date) {
        self.id = id
        self.title = title
        self.publishedAt = publishedAt
    }
}
```

SwiftData generates the schema from `@Model` class declarations at build time. `@Attribute(.unique)` is the iOS analogue of `@PrimaryKey`.

#### Relationships

```swift
@Model
final class AuthorModel {
    @Attribute(.unique) var id: UUID
    var name: String
    @Relationship(deleteRule: .cascade, inverse: \FeedItemModel.author) var items: [FeedItemModel] = []

    init(id: UUID, name: String) { self.id = id; self.name = name }
}

@Model
final class FeedItemModel {
    @Attribute(.unique) var id: UUID
    var title: String
    var author: AuthorModel?
    // …
}
```

#### `ModelContext` and Queries

```swift
let context = container.mainContext

// Insert
let item = FeedItemModel(id: UUID(), title: "Hello", publishedAt: .now)
context.insert(item)
try context.save()

// Query
let descriptor = FetchDescriptor<FeedItemModel>(
    predicate: #Predicate { $0.publishedAt > Date.distantPast },
    sortBy: [SortDescriptor(\.publishedAt, order: .reverse)]
)
let recent = try context.fetch(descriptor)

// Delete
try context.delete(model: FeedItemModel.self, where: #Predicate { $0.title.isEmpty })
```

`ModelContext` is **not** thread-safe. Use it from `@MainActor` for UI access, or wrap a private context in an `actor` for background work.

#### Factory-Injected Container

```swift
extension Container {
    var modelContainer: Factory<ModelContainer> {
        self {
            let schema = Schema([FeedItemModel.self, AuthorModel.self])
            let config = ModelConfiguration(schema: schema)
            return try! ModelContainer(for: schema, configurations: config)
        }
        .singleton
    }
}
```

Wire it into the SwiftUI tree at the app root:

```swift
@main
struct ExampleApp: App {
    var body: some Scene {
        WindowGroup {
            AppNavHost()
                .modelContainer(Container.shared.modelContainer())
        }
    }
}
```

#### Migrations

For non-breaking changes (add a new property), SwiftData migrates automatically. For destructive changes, define a versioned schema:

```swift
enum FeedSchemaV1: VersionedSchema {
    static var versionIdentifier: Schema.Version { .init(1, 0, 0) }
    static var models: [any PersistentModel.Type] { [FeedItemModelV1.self] }
}

enum FeedSchemaV2: VersionedSchema { /* … new shape … */ }

enum FeedMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] {
        [FeedSchemaV1.self, FeedSchemaV2.self]
    }
    static var stages: [MigrationStage] {
        [.lightweight(fromVersion: FeedSchemaV1.self, toVersion: FeedSchemaV2.self)]
    }
}
```

#### Testing with In-Memory Container

```swift
extension ModelContainer {
    static func inMemory() throws -> ModelContainer {
        let schema = Schema([FeedItemModel.self])
        let config = ModelConfiguration(isStoredInMemoryOnly: true)
        return try ModelContainer(for: schema, configurations: config)
    }
}
```

See `ios_testing.md` §7 for the full repository-plus-SwiftData integration test pattern.

### UserDefaults & Keychain

#### What are UserDefaults and Keychain?

- **`UserDefaults`** — plist-backed key/value store for **non-sensitive** preferences (last-seen tab, opt-in flags, sort order).
- **Keychain** — encrypted, OS-managed store for **sensitive** data (tokens, credentials). Survives app reinstall by default.

The Android analogues are SharedPreferences and EncryptedSharedPreferences.

#### Why Use Each?

| Question | UserDefaults | Keychain |
|----------|--------------|----------|
| Is the data sensitive? | No | Yes |
| Will it survive app uninstall? | No | Yes (configurable) |
| Synced across devices? | Optional via `NSUbiquitousKeyValueStore` | Optional via iCloud Keychain |
| Performance | Fast | Slightly slower (encrypted) |

#### `UserDefaults` Wrapper

```swift
@propertyWrapper
struct UserDefault<Value> {
    let key: String
    let defaultValue: Value
    let storage: UserDefaults

    init(key: String, defaultValue: Value, storage: UserDefaults = .standard) {
        self.key = key
        self.defaultValue = defaultValue
        self.storage = storage
    }

    var wrappedValue: Value {
        get { (storage.object(forKey: key) as? Value) ?? defaultValue }
        set { storage.set(newValue, forKey: key) }
    }
}

enum AppSettings {
    @UserDefault(key: "hasSeenOnboarding", defaultValue: false)
    static var hasSeenOnboarding: Bool

    @UserDefault(key: "lastSyncedAt", defaultValue: Date.distantPast)
    static var lastSyncedAt: Date
}
```

For SwiftUI Views, prefer `@AppStorage`:

```swift
struct SettingsScreen: View {
    @AppStorage("hasSeenOnboarding") private var hasSeenOnboarding = false
    var body: some View { /* … */ }
}
```

#### Keychain Wrapper

```swift
protocol KeychainStore: Sendable {
    func read(_ key: String) throws -> Data?
    func write(_ data: Data, for key: String) throws
    func delete(_ key: String) throws
}

struct KeychainStoreImpl: KeychainStore {
    private let service: String

    init(service: String = Bundle.main.bundleIdentifier ?? "app") {
        self.service = service
    }

    func read(_ key: String) throws -> Data? {
        var query: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: key,
            kSecReturnData as String:  true,
            kSecMatchLimit as String:  kSecMatchLimitOne,
        ]
        var item: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &item)
        guard status != errSecItemNotFound else { return nil }
        guard status == errSecSuccess else { throw KeychainError.osStatus(status) }
        return item as? Data
    }

    func write(_ data: Data, for key: String) throws {
        let baseQuery: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: key,
        ]
        let attrs: [String: Any] = [kSecValueData as String: data]
        let updateStatus = SecItemUpdate(baseQuery as CFDictionary, attrs as CFDictionary)
        if updateStatus == errSecSuccess { return }
        if updateStatus == errSecItemNotFound {
            var addQuery = baseQuery
            addQuery[kSecValueData as String] = data
            let addStatus = SecItemAdd(addQuery as CFDictionary, nil)
            guard addStatus == errSecSuccess else { throw KeychainError.osStatus(addStatus) }
        } else {
            throw KeychainError.osStatus(updateStatus)
        }
    }

    func delete(_ key: String) throws {
        let query: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: key,
        ]
        let status = SecItemDelete(query as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound
        else { throw KeychainError.osStatus(status) }
    }
}

enum KeychainError: Error {
    case osStatus(OSStatus)
}
```

Wire via Factory:

```swift
extension Container {
    var keychainStore: Factory<KeychainStore> {
        self { KeychainStoreImpl() }.singleton
    }
}
```

#### Session Manager Pattern

```swift
struct SessionManager: Sendable {
    @Injected(\.keychainStore) private var keychain
    private let tokenKey = "auth.accessToken"

    func currentToken() throws -> String? {
        try keychain.read(tokenKey).flatMap { String(data: $0, encoding: .utf8) }
    }

    func save(token: String) throws {
        try keychain.write(Data(token.utf8), for: tokenKey)
    }

    func clear() throws { try keychain.delete(tokenKey) }
}
```

Use the manager from anywhere; tests register a fake `KeychainStore`.

---

## 15. Image Loading with Nuke

### What is Nuke?

A small, performant, framework-grade image loading library by Alex Grebenyuk. It provides an `ImagePipeline` with memory + disk caching, transformations, prefetching, and a SwiftUI surface via `NukeUI`. It is the iOS feature-parity counterpart to COIL on Android.

### Why Use Nuke?

- **Configurable pipeline.** You own the cache, the request handling, and the decoders.
- **SwiftUI-native.** `LazyImage` integrates with the View lifecycle.
- **Prefetching.** First-class support for list scroll-ahead prefetch.
- **Tiny binary impact.** Comparable to SDWebImage with fewer footguns.

`AsyncImage` (Apple's built-in) is fine for prototypes; reach for Nuke as soon as you need transformations, prefetch, or a custom cache.

### When to Configure Nuke?

Once, at app start. The default pipeline is reasonable for most apps; reconfigure when you need custom cache sizing, an authenticated data loader, or specific image processors.

### Pipeline Configuration

```swift
import Nuke

extension ImagePipeline {
    static let app: ImagePipeline = {
        var configuration = ImagePipeline.Configuration.withDataCache(sizeLimit: 200 * 1024 * 1024)
        configuration.imageCache = ImageCache(costLimit: 100 * 1024 * 1024, countLimit: 200)
        configuration.dataLoader = DataLoader(configuration: {
            let config = URLSessionConfiguration.default
            config.timeoutIntervalForRequest = 30
            config.urlCache = nil  // Nuke owns the cache
            return config
        }())
        return ImagePipeline(configuration: configuration)
    }()
}

extension Container {
    var imagePipeline: Factory<ImagePipeline> {
        self { ImagePipeline.app }.singleton
    }
}

// Set the shared default once, in App.init:
ImagePipeline.shared = ImagePipeline.app
```

### Basic SwiftUI Usage

```swift
import NukeUI

struct AvatarView: View {
    let url: URL?

    var body: some View {
        LazyImage(url: url) { state in
            if let image = state.image {
                image.resizable().aspectRatio(contentMode: .fill)
            } else if state.error != nil {
                Image(systemName: "person.crop.circle.badge.exclamationmark")
            } else {
                Color.gray.opacity(0.2)
            }
        }
        .frame(width: 48, height: 48)
        .clipShape(Circle())
    }
}
```

`LazyImage` automatically cancels the request when the View disappears.

### Transformations

```swift
let request = ImageRequest(
    url: url,
    processors: [
        .resize(size: CGSize(width: 200, height: 200), contentMode: .aspectFill),
        .roundedCorners(radius: 12)
    ]
)

LazyImage(request: request) { state in /* … */ }
```

Custom processors conform to `ImageProcessing` — useful for blurhash placeholders, watermarks, or branded crops.

### Prefetching

```swift
struct FeedListView: View {
    let items: [FeedItem]
    private let prefetcher = ImagePrefetcher()

    var body: some View {
        List(items) { item in
            FeedRow(item: item)
                .onAppear {
                    let upcoming = items.dropFirst(item.id == items.last?.id ? 0 : 3).prefix(5)
                    prefetcher.startPrefetching(with: upcoming.map(\.imageURL))
                }
        }
        .onDisappear { prefetcher.stopPrefetching() }
    }
}
```

For more sophisticated prefetch, wrap a `UICollectionView` via `UIViewControllerRepresentable` or use `ScrollView` + a custom preference key.

### Non-SwiftUI Usage

```swift
// In a ViewModel or background task
let response = try await ImagePipeline.app.image(for: url)
let image: UIImage = response.image
```

For widgets and notification-service extensions, get bytes directly:

```swift
let response = try await ImagePipeline.app.data(for: url)
let data: Data = response.data
```

### Memory and Cache Management

- **`ImageCache.costLimit`** — RAM budget, in bytes. Default is 1/4 of process memory; cap explicitly to avoid OOMs on older devices.
- **`DataCache.sizeLimit`** — disk budget for raw bytes. Survives relaunches.
- **`ImagePipeline.shared.cache.removeAll()`** — call from a settings screen's "Clear cache" action.

### Authenticated Downloads

Custom `URLSession` with an `Authorization` header for image hosts:

```swift
let config = URLSessionConfiguration.default
config.httpAdditionalHeaders = ["Authorization": "Bearer \(token)"]
let pipeline = ImagePipeline {
    $0.dataLoader = DataLoader(configuration: config)
}
```

### Best Practices

- **Configure once.** Never instantiate `ImagePipeline` per request — every cache miss bypasses the cache.
- **Use `LazyImage` in lists.** It cancels on scroll-off; `AsyncImage` doesn't always.
- **Resize early.** A 4MB JPEG decoded into a 48×48 avatar wastes memory. Always pass `.resize(...)` to `processors`.
- **Cap your caches.** Mobile devices hit memory pressure faster than you think; default `costLimit` is often too generous.

---

## 16. iOS-Specific: ARC, Lifecycle & Property Wrappers

The previous sections cover concepts that map cleanly between Android and iOS. This section covers the iOS-only material a Swift engineer needs to be fluent in — and the bugs that come from getting it wrong.

### Automatic Reference Counting (ARC)

Swift manages object lifetimes by counting strong references. When the count drops to zero, the object is deallocated immediately — no garbage-collector pause, no finalizer surprises.

#### Strong, Weak, Unowned

| Reference | Semantics | When |
|-----------|-----------|------|
| `strong` (default) | Increments the count. Object lives as long as at least one strong reference exists. | Most relationships. |
| `weak` | Doesn't increment. Becomes `nil` when the object is freed. Always `Optional`. | Parent → child relationships where the child might outlive the parent; closures capturing `self` non-permanently. |
| `unowned` | Doesn't increment. Crashes if accessed after deallocation. Non-Optional. | Lifetime-bound back-references; closures where you guarantee the captured object outlives the closure. |

#### Retain Cycles in Closures

The single biggest source of iOS memory leaks: a closure captures `self` strongly, and the object holding the closure is owned by `self`.

```swift
// ❌ Retain cycle
final class FeedViewModel {
    var timer: Timer?
    func start() {
        timer = Timer.scheduledTimer(withTimeInterval: 1, repeats: true) { _ in
            self.refresh()   // captures self strongly
        }
    }
}

// ✅ Break the cycle
final class FeedViewModel {
    var timer: Timer?
    func start() {
        timer = Timer.scheduledTimer(withTimeInterval: 1, repeats: true) { [weak self] _ in
            self?.refresh()
        }
    }
}
```

Rules of thumb:
- `[weak self]` in async / long-lived closures (`Task`, `Timer`, `NotificationCenter`).
- `[unowned self]` only when the closure's lifetime is *strictly* bounded by `self`'s (rare; prefer `[weak self]`).
- No capture list needed when the closure runs synchronously and is not retained (`array.map { … }`).

#### `Task` Captures

`Task { }` and `.task { }` inherit the structured concurrency captures. With `@MainActor` ViewModels, capture lists are still required for cleanliness:

```swift
.task { [weak viewModel] in
    await viewModel?.load()
}
```

### App Lifecycle

#### The Modern Entry Point

```swift
@main
struct ExampleApp: App {
    @Environment(\.scenePhase) private var scenePhase

    init() {
        // App-launch wiring. Runs once.
        configureLogging()
        warmUpFactoryContainer()
    }

    var body: some Scene {
        WindowGroup {
            AppNavHost()
                .modelContainer(Container.shared.modelContainer())
        }
        .onChange(of: scenePhase) { _, newPhase in
            switch newPhase {
            case .active:     handleForeground()
            case .background: persistPendingState()
            case .inactive:   break
            @unknown default: break
            }
        }
    }
}
```

- **`App`** owns the global lifecycle hooks (`init`, `scenePhase` transitions).
- **`Scene`** owns multi-window state (`WindowGroup` on iOS is one scene per window/space).
- **`@Environment(\.scenePhase)`** replaces `applicationDidBecomeActive` / `applicationDidEnterBackground` callbacks.

`UIApplicationDelegate` is still legal — bridge with `@UIApplicationDelegateAdaptor(MyDelegate.self) private var delegate` when you need APIs SwiftUI hasn't exposed yet (push-notification registration, deep-link entry points).

#### State Restoration

For state that should survive a process relaunch (selected tab, scroll position, in-progress form):

```swift
struct AppNavHost: View {
    @SceneStorage("selectedTab") private var selectedTab: Tab = .feed
    var body: some View { /* … */ }
}
```

`@SceneStorage` persists per-scene; `@AppStorage` persists app-wide via `UserDefaults`.

### Property Wrapper Cheatsheet

| Wrapper | Provided by | Purpose |
|---------|-------------|---------|
| `@State` | SwiftUI | View-local mutable state. Value types only. |
| `@Binding` | SwiftUI | A reference to a `@State` owned by an ancestor. |
| `@Bindable` | SwiftUI + Observation | Lets you write `$model.field` against an `@Observable` class. |
| `@StateObject` *(legacy)* | SwiftUI | View-owned `ObservableObject`. Replace with `@State` + `@Observable`. |
| `@ObservedObject` *(legacy)* | SwiftUI | Externally-owned `ObservableObject`. Replace with plain `let` + `@Observable`. |
| `@EnvironmentObject` *(legacy)* | SwiftUI | Environment-injected `ObservableObject`. Replace with `@Environment(MyModel.self)`. |
| `@Environment` | SwiftUI | System-provided values: `\.colorScheme`, `\.dismiss`, `\.modelContext`. |
| `@AppStorage` | SwiftUI | A binding backed by `UserDefaults`. |
| `@SceneStorage` | SwiftUI | A binding scoped per scene; survives state restoration. |
| `@FocusState` | SwiftUI | Owns keyboard focus for `TextField` / `SecureField`. |
| `@Injected` / `@LazyInjected` | Factory | Resolves from the Factory container. |
| `@ObservationIgnored` | Observation | Marks a stored property as *not* part of the observable surface. |
| `@Model` | SwiftData | Marks a class as a persistent model. |
| `@Query` | SwiftData | View-level reactive query against a `ModelContainer`. |

### `@Observable` vs `ObservableObject` (Legacy)

iOS 17 introduced the `@Observable` macro, which generates `Observation` boilerplate for you and removes the need for `@Published` per property:

```swift
// ✅ Modern
@Observable
final class FeedViewModel {
    private(set) var state: FeedUiState = .idle
}

// ❌ Legacy — use only if you must support iOS 16
final class FeedViewModel: ObservableObject {
    @Published private(set) var state: FeedUiState = .idle
}
```

If your project's deployment target is iOS 17+, all new ViewModels should be `@Observable`. Mixed-codebase migration plans typically run section-by-section as old screens are touched for other reasons.

### Common Pitfalls

- **Mutating `@State` off the main thread.** Pin every UI-touching mutation to `@MainActor`.
- **Storing a `View` in a property.** `View` is a struct value, not a long-lived object; recreate it in `body`.
- **Forgetting `[weak self]` in long-lived `Task`s.** ViewModels are typically owned by a SwiftUI `.task { }`, but timers, `Notification` observers, and Combine subscribers can outlive them.
- **Holding a strong reference to a `ModelContext`.** The context is owned by the container; pass it down via `@Environment(\.modelContext)`.

### App Extensions, Widgets, App Intents

Out of scope for this document — but they share the same architecture: a Widget's timeline provider can call a Use Case, an App Intent can resolve a Repository through Factory. The boundary between "main app" and "extension" is process-level, not architectural.

---

## License

This document is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

```
iOS Clean Architecture & Best Practices Documentation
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
