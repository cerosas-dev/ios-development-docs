---
name: ios-create-module
description: Use when asked to create, scaffold, or bootstrap a new iOS module, feature package, or folder skeleton. Triggers on "create ios module", "new ios module", "scaffold spm package", "bootstrap module", "new feature package", "/ios-create-module". Generates the Clean Architecture folder layout (DI / Domain / Data / Presentation) documented in ios/ios_clean_architecture.md §2, with placeholder Swift files following the documented naming conventions. Asks user whether to scaffold as a local Swift Package Manager package or a feature folder inside an existing target.
paths:
  - "**/*.swift"
  - "**/Package.swift"
  - "**/Package.resolved"
disable-model-invocation: false
---

# Create iOS Module

> **Tool names note.** `Read` / `Write` / `Edit` / `Bash` / `Grep` / `Glob` below refer to Cursor's equivalent file, shell, and search operations. The instructions communicate batching discipline — Cursor's agent batches independent tool calls the same way.

**Doc contract.** Source of truth = `ios/ios_clean_architecture.md` §2 (Codebase Structure + File Naming). `Read` it before generating; doc wins on any drift.

## Deps
When adding any: declare in `Packages/Dependencies/Package.swift` only (never inline in a feature `Package.swift`) and pick the **latest stable** from SPM — skip `-alpha*`/`-beta*`/`-rc*` pre-release tags. Create the `Dependencies` package if absent. Run `swift build` from the package root after edits.

## Inputs (ask in one message)
Ask the user for all of the following in a single message; do not proceed until every input is provided.

- **Module name** — lowercase (`userlist`, `checkout`).
- **Style** — `SPM package` (multi-package workspace) **or** `Feature folder` (single-target app).
- **Base namespace** — infer from existing `Package.swift` `name:` or Xcode project bundle id, then confirm.
- **Primary entity** — PascalCase (`User`, `Order`) — seeds placeholder names.

## Folder layout (mirror doc §2 *Single-Package Feature Structure*, verbatim)

```
Packages/<Feature>/Sources/<Feature>/
├── DI/<Feature>Container+Registrations.swift
├── Domain/
│   ├── model/<Entity>.swift
│   ├── repository/<Entity>Repository.swift     # protocol
│   └── usecase/                                  # empty — filled by /ios-add-use-case
├── Data/
│   ├── remote/{api,dto,datasource}/...
│   ├── local/{model,datasource}/...
│   ├── mapper/<Entity>Mappers.swift
│   └── repository/<Entity>RepositoryImpl.swift
└── Presentation/feature/<feature>/
    ├── <Feature>Screen.swift
    ├── <Feature>Content.swift
    ├── <Feature>ViewModel.swift
    ├── <Feature>UiState.swift
    └── <Feature>Event.swift
```

SPM-package mode additionally produces `Packages/<Feature>/Package.swift` (library product `<Feature>` + sibling `Tests/<Feature>Tests/`) and adds `.package(path: "Packages/<Feature>")` to the host app's package graph.

## Naming (doc §2 table — exact, no improvising)

| Layer | Suffix | Layer | Suffix |
|---|---|---|---|
| Domain model | *(none)* | Use case | `UseCase` |
| Remote DTO | `Dto` | ViewModel | `ViewModel` |
| SwiftData model | `Model` | Screen | `Screen` |
| Remote DS protocol | `RemoteDataSource` | Content | `Content` |
| Remote DS impl | `RemoteDataSourceImpl` | UI state | `UiState` |
| Local DS protocol | `LocalDataSource` | Event | `Event` |
| Local DS impl | `LocalDataSourceImpl` | Factory ext | `Container+...` |
| Repo protocol | `Repository` |  |  |
| Repo impl | `RepositoryImpl` |  |  |

## Placeholder content rule

Every generated file MUST compile against the project's Swift 5.10+ / iOS 17+ baseline. No `// TODO` empty stubs. Seed each with the minimal documented pattern from doc §7 / §8 / §9 / §10 / §11 / §13. Domain models must be `Sendable`; protocols on shared boundaries must be `Sendable`.

## Parallelism (mandatory)
- **All `Write`s for the tree → single message** (independent files).
- **Detection scans** (`find Package.swift`, `grep "name:"`, locate `Packages/Dependencies/Package.swift`) → single message.
- **Multiple feature names in one invocation** → dispatch one `ios-feature-target` subagent per feature, single message.
- Sequential only: input prompt + final `swift build`.

## Workflow

1. **Read `ios/ios_clean_architecture.md` §2** at repo root (fall back to this skill's tables if absent and say so in report).
2. **Detect project layout** (parallel scans above). If no Swift project, stop.
3. **Ask the 4 inputs** in one message.
4. **List target paths** for approval.
5. **Write the tree** (parallel `Write`s). SPM-package mode: also update host `Package.swift`, copy dep versions from `Packages/Dependencies/Package.swift` — never invent versions.
6. **Verify:** `swift build` (from feature package root) or `xcodebuild -workspace ... -scheme <Feature> build`.
7. **Next-step pointer** to user: `/ios-add-http-datasource` → `/ios-add-repository` → `/ios-add-use-case` → `/ios-add-view-model` → `/ios-add-content` → `/ios-add-screen`.

## Refuse
- Cross-layer leak (`Domain/` importing `SwiftUI` or `Data/`).
- Renamed suffixes (`UserRepo` instead of `UserRepository`).
- Registering owned types as multiple Factory bindings when one suffices.
- Multiple public types in one file.
- Empty `// TODO` files that don't compile.
- Missing `Sendable` conformance on domain models.
