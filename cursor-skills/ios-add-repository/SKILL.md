---
name: ios-add-repository
description: Use when asked to create or add a repository for an iOS module. Triggers on "add repository", "create repository", "new repo", "/ios-add-repository". Generates the domain-layer protocol, the data-layer implementation, and the Factory Container registration exactly as documented in ios/ios_clean_architecture.md §8 (Repositories) and §13 (Factory). Always asks the user which REST endpoints (or data sources) the repository should consume.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add Repository

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_clean_architecture.md` §1 (UDF / layering), §2 (naming), §7 (data sources), §8 *Repository Protocol* + *Repository Implementation* + *Cache Strategies*, §13 *Factory Container Registration*. `Read` first; doc wins on drift.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits.

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Entity** — PascalCase (`User`).
- **Endpoints / data sources** *(required)* — list of `<op> → methodName` and per-read cache flag (default cache-first for `fetch(id:)` + `list()`; network-first only if user flags volatility).
- **Backing stores** — multi-select: `Remote`, `Local` (SwiftData), `In-memory cache` (actor), `Keychain`. Default: Remote + Local + In-memory cache.
- **Reactive APIs?** — yes/no. Yes → `observe<Entity>()` / `observe<Entity>s()` returning `AsyncStream<...>` (default yes when Local is selected).

## Files produced
- `Domain/repository/<Entity>Repository.swift` — protocol (zero `SwiftUI` / `Data` imports).
- `Data/repository/<Entity>RepositoryImpl.swift` — `struct` conforming to the protocol with `@Injected` collaborators.
- `Data/mapper/<Entity>Mappers.swift` — created if missing (`toDomain(dto:)`, `toDomain(model:)`, `toModel(domain:)`).
- `DI/Container+<Entity>Repository.swift` — appended (Factory binding `protocol → impl`).

## Canonical templates (doc §8)

**Protocol** (`Domain/`, no framework imports):
```swift
protocol UserRepository: Sendable {
    func user(id: UUID) async throws -> User
    func save(_ user: User) async throws
    func refreshUsers() async throws
    func observeUsers() -> AsyncStream<[User]>
    func observeUser(id: UUID) -> AsyncStream<User>
}
```

Rules: one-shot ops `async throws` (never return `Result<T, Error>` at this layer); writes return `Void` (never `Bool`); reactive ops named `observe*` returning `AsyncStream`; never returns DTO / SwiftData `@Model` types.

**Impl** (cache-first, doc §8 *Repository Implementation*):
```swift
struct UserRepositoryImpl: UserRepository {
    @Injected(\.userRemoteDataSource) private var remote
    @Injected(\.userLocalDataSource)  private var local
    @Injected(\.userInMemoryCache)    private var cache

    func user(id: UUID) async throws -> User {
        if let hit = await cache.get(id) { return hit }
        if let model = try? await local.user(id: id) {
            let user = UserMappers.toDomain(model: model)
            await cache.put(user)
            return user
        }
        let dto  = try await remote.fetch(id: id)
        let user = UserMappers.toDomain(dto: dto)
        try? await local.upsert([UserMappers.toModel(domain: user)])
        await cache.put(user)
        return user
    }
    // save / refreshUsers / observeUsers / observeUser — follow doc §8 verbatim
}
```

Network-first vs cache-first: doc §8 *Cache Strategies* — pick from there; do not invent.

**Factory** (doc §13):
```swift
extension Container {
    var userRepository: Factory<UserRepository> {
        self { UserRepositoryImpl() }
    }
}
```

Plain Factory binding (no `.singleton` unless the repository owns long-lived state). Never use `.cached` for entity repositories.

## Parallelism (mandatory)
- **All slice `Write`s in one message** (protocol + impl + mappers + Factory binding).
- **Prerequisite scans** (`*RemoteDataSource`, `*LocalDataSource`, existing `Container+*Repository`, existing mappers) → one message of parallel `Grep`s.
- **Multiple entities in one invocation** → dispatch one `ios-feature-target` subagent per repository, single message.
- Sequential only: input prompt + final `swift build`.

## Workflow

1. **Read `ios/ios_clean_architecture.md` §1, §2, §7, §8, §13.**
2. **Verify prerequisites:** `<Entity>RemoteDataSource` + `<Entity>LocalDataSource` exist; if not, route to `/ios-add-http-datasource`. Don't auto-generate them.
3. **Ask inputs** (one message).
4. **Detect existing Factory binding** for the repo — append, don't duplicate.
5. **Resolve mappers** — read existing or create from doc §7.
6. **List target paths** for approval.
7. **Write slice** (parallel `Write`s, order: protocol → mappers (if new) → impl → Factory binding).
8. **Verify:** `swift build`.
9. **Suggest:** `/ios-add-use-case`.

## Refuse
- Protocol in `Data/` (must live in `Domain/repository/`).
- Returning DTO / SwiftData `@Model` (only domain models).
- Swallowing errors at this layer (let `throws` propagate; map only when domain-meaningful).
- Registering with `.singleton` for stateless repositories.
- Mapping inlined inside repository methods (push to `Data/mapper/`).
- `Bool` return for writes (use `Void`).
- One repo spanning two domains (split).
- Calling `URLSession` / `ModelContext` directly (call the data source).
