---
name: ios-add-http-datasource
description: Use when asked to create an HTTP / REST / URLSession data source for an iOS module. Triggers on "add http datasource", "add remote datasource", "create urlsession datasource", "add api client", "/ios-add-http-datasource". Generates the endpoint enum (URLSession-based), the RemoteDataSource protocol + implementation, the Codable DTOs, and the Factory Container registration exactly as documented in ios/ios_clean_architecture.md §7 (Data Sources), §12 (Network Operations with URLSession), and §13 (Factory). Always asks the user for the server base URL.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Add HTTP Data Source

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_clean_architecture.md` §7 *Remote Data Source*, §12 *Configured URLSession* + *Endpoint Enum* + *Decoding & Error Handling*, §13 *Factory Container Registration*. `Read` first; doc wins on drift.

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Base URL** *(required)* — full URL with **trailing slash** (`https://api.example.com/v1/`). Reject if missing slash.
- **Resource** — PascalCase (`User`).
- **Endpoints** — list of `<VERB> path → caseName`, body DTO, response DTO. Default: `GET users/{id}` + `GET users?page=&per_page=`.
- **Auth required?** — yes/no. Yes → reuse project's `AuthURLProtocol` or shared `Authorization` header injection (doc §12), don't add inline per-call header construction.
- **Named session** *(optional)* — only when ≥2 base URLs coexist; produce a separate `Factory<URLSession>` binding with a distinct key per doc §13.

## Files produced
- `Data/remote/api/<Resource>API.swift`
- `Data/remote/dto/<Resource>Dto.swift`
- `Data/remote/datasource/<Resource>RemoteDataSource.swift` (protocol)
- `Data/remote/datasource/<Resource>RemoteDataSourceImpl.swift`
- `DI/Container+<Resource>RemoteDataSource.swift` — appended (Factory binding)

## Canonical templates (doc §7 + §12)

**Endpoint enum** (each case builds an `URLRequest`):
```swift
enum UserAPI {
    case detail(UUID)
    case list(page: Int, perPage: Int)
    case create(CreateUserRequest)
    case delete(UUID)

    func urlRequest() throws -> URLRequest {
        var components = URLComponents(string: "https://api.example.com/v1/")!
        switch self {
        case .detail(let id):              components.path += "users/\(id.uuidString)"
        case .list(let page, let perPage):
            components.path += "users"
            components.queryItems = [
                .init(name: "page",     value: "\(page)"),
                .init(name: "per_page", value: "\(perPage)"),
            ]
        case .create:                      components.path += "users"
        case .delete(let id):              components.path += "users/\(id.uuidString)"
        }
        guard let url = components.url else { throw NetworkError.invalidURL }
        var request = URLRequest(url: url)
        request.httpMethod = httpMethod
        if case .create(let body) = self {
            request.httpBody = try JSONEncoder.api.encode(body)
            request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        }
        return request
    }

    private var httpMethod: String {
        switch self {
        case .detail, .list: "GET"
        case .create:        "POST"
        case .delete:        "DELETE"
        }
    }
}
```

**RemoteDataSource + Impl** (doc §7 *Remote Data Source*):
```swift
protocol UserRemoteDataSource: Sendable {
    func fetch(id: UUID) async throws -> UserDto
    func list(page: Int, perPage: Int) async throws -> [UserDto]
}

struct UserRemoteDataSourceImpl: UserRemoteDataSource {
    @Injected(\.urlSession) private var session

    func fetch(id: UUID) async throws -> UserDto {
        let request = try UserAPI.detail(id).urlRequest()
        let (data, response) = try await session.data(for: request)
        try response.validateHTTPStatus()
        return try JSONDecoder.api.decode(UserDto.self, from: data)
    }

    func list(page: Int, perPage: Int) async throws -> [UserDto] {
        let request = try UserAPI.list(page: page, perPage: perPage).urlRequest()
        let (data, response) = try await session.data(for: request)
        try response.validateHTTPStatus()
        return try JSONDecoder.api.decode([UserDto].self, from: data)
    }
}
```

**DTO** — `Codable` with snake_case decoding via `JSONDecoder.api` (doc §12 *Decoding & Error Handling*). Optional fields → `String? = nil`.

**Factory binding** — append to `DI/Container+<Resource>RemoteDataSource.swift`:
```swift
extension Container {
    var userRemoteDataSource: Factory<UserRemoteDataSource> {
        self { UserRemoteDataSourceImpl() }
    }
}
```

Reuse the project's existing `urlSession` Factory binding. Never instantiate `URLSession.shared` directly. Never combine unrelated bindings in one extension.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Run `swift build` after edits. Required: `Factory` (already in `Dependencies`); no third-party HTTP dependency needed.

## Parallelism (mandatory)
- **All slice `Write`s in one message** (DTO + API + DS protocol + DS impl + Factory binding).
- **Detection scans** (existing `urlSession` Factory, existing DTOs, existing `JSONDecoder.api`) → one message of parallel `Grep`s.
- **Multiple resources in one invocation** (`User`, `Order`, `Invoice`) → dispatch one `ios-feature-target` subagent per resource, single message.
- Sequential only: input prompt + final `swift build`.

## Workflow

1. **Read `ios/ios_clean_architecture.md` §7, §12, §13.**
2. **Verify deps** (Factory present; `JSONDecoder.api` + `NetworkError` declared).
3. **Ask inputs** (one message).
4. **Detect existing wiring** (parallel `Grep`s).
5. **List target paths** for approval.
6. **Write slice** (parallel `Write`s).
7. **Verify:** `swift build`.
8. **Suggest:** `/ios-add-repository`.

## Refuse
- Base URL without trailing slash.
- Absolute URL hardcoded inside the impl (must live in the endpoint enum).
- DTO leaking past `Data/`.
- Returning raw `Data` / `URLResponse` from the data source (decode inside).
- Calling `URLSession.shared` (use the Factory-resolved configured session).
- Mixing DTO and Domain types in the same file.
- `async`-returning a `Result<T, Error>` instead of `throws`.
