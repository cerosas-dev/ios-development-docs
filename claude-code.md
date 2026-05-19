# Claude Code for iOS Development

> A guide to installing Claude Code, wiring this repository's iOS skills into any iOS project, and using them to scaffold features that match `ios_clean_architecture.md` and `ios_testing.md`.

## Table of Contents

1. [What is Claude Code?](#1-what-is-claude-code)
2. [Installing Claude Code](#2-installing-claude-code)
3. [The Skills in This Repository](#3-the-skills-in-this-repository)
4. [Installing the Skills in Another Project](#4-installing-the-skills-in-another-project)
5. [Using the Skills](#5-using-the-skills)

---

## 1. What is Claude Code?

Claude Code is Anthropic's official command-line interface for Claude. It runs in your terminal, can read and edit files in your working directory, execute shell commands on your behalf, and load project-scoped configuration — including **skills**, the procedural recipes that this repository ships under `./ios/claude-skills/`. Without Claude Code installed, the markdown files in `./ios/claude-skills/` are just documents; with Claude Code installed and pointed at an iOS project, they become executable scaffolding for Clean Architecture features, tests, and Swift Package Manager bootstraps.

The skills in this repo are deliberately *narrow and procedural* — each one encodes a single, repeatable task (add a ViewModel, add a Repository, add an integration test) and cross-references specific section numbers in `ios/ios_clean_architecture.md` and `ios/ios_testing.md`. They turn this docs repository into a working Swift / SwiftUI code-generation toolkit.

---

## 2. Installing Claude Code

### 2.1 System Requirements

| Item | Requirement |
|------|-------------|
| **macOS** | 13 Ventura or later — required for Xcode 15+ and the iOS 17 SDK. Both Intel and Apple Silicon supported. |
| **Linux / Windows** | Claude Code itself runs on Ubuntu 20.04+, Fedora 36+, Arch (rolling), and Windows 10+. *Xcode is macOS-only*, so use Linux/Windows only for Swift-on-server (Vapor, Hummingbird) or cross-platform tooling that doesn't need the iOS SDK. |
| **Disk** | ~150 MB for the Claude Code binary; ~50 GB for a full Xcode + simulator runtime install. |
| **Network** | Outbound HTTPS to `claude.ai` and `api.anthropic.com`. |
| **Node.js** | 18+ — only required for the `npm` installation path. The native installer needs no prerequisite. |
| **Xcode** | 15+ — required for iOS 17 SDK, SwiftData, the `@Observable` macro, and Swift Testing. Install via the Mac App Store or `xcodes install`. |
| **Account** | A free or paid Anthropic account (sign-in completes in the browser on first launch). |

### 2.2 macOS (Primary Platform)

The official native installer is the recommended path on macOS — it ships a self-updating binary and adds it to `PATH` automatically. The `npm` route is an alternative for engineers who already manage tooling through a global Node setup.

```bash
# Recommended — official native installer
curl -fsSL https://claude.ai/install.sh | bash

# Alternative — via npm (requires Node.js 18+)
npm install -g @anthropic-ai/claude-code
```

The native installer drops the binary into `~/.local/bin` and patches your shell profile (`~/.zshrc` on modern macOS, `~/.bash_profile` if you still run Bash) to add that directory to `PATH`. Restart your terminal or run `source ~/.zshrc` afterwards. Apple Silicon vs Intel architecture is detected automatically — there is no separate binary to choose.

### 2.3 Linux

Linux is supported for Swift-on-server work or cross-platform tooling that doesn't need Xcode. For full iOS app development you still need a Mac somewhere in your build chain (Xcode is macOS-only), but you can absolutely write Swift packages, run `swift build`, and exercise Swift Testing suites from Linux.

```bash
# Recommended — official native installer
curl -fsSL https://claude.ai/install.sh | bash

# Alternative — via npm (requires Node.js 18+)
npm install -g @anthropic-ai/claude-code
```

If `~/.local/bin` is missing from your `PATH` after installation, append the following to your shell profile and restart the terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 2.4 Windows

Same caveat as Linux: Xcode does not run on Windows. Use this path for Swift-on-server / cross-platform / SPM-library development; for app work you need a Mac (or a remote build agent over SSH).

```powershell
# Recommended — official native installer (PowerShell)
irm https://claude.ai/install.ps1 | iex

# Alternative — via npm (requires Node.js 18+)
npm install -g @anthropic-ai/claude-code
```

**PowerShell execution-policy gotcha.** If `irm ... | iex` fails with a signing error, your current user's execution policy is too restrictive. Run this once and retry:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 2.5 Verifying the Installation

Regardless of platform or method, the same two commands prove the install is healthy:

```bash
claude --version    # Prints the installed CLI version
claude doctor       # Diagnoses PATH, authentication, and config issues
```

If `claude --version` is not found, your shell has not picked up the new `PATH` entry — open a fresh terminal window or `source` your shell profile.

### 2.6 Authenticating

The first time you run `claude` in any directory, it opens your default browser and walks you through sign-in to your Anthropic account. The resulting token is cached under `~/.claude/` and reused by every subsequent session on the same machine. Tokens are **not** synchronised across machines — if you switch laptops, re-authenticate from the new one.

---

## 3. The Skills in This Repository

### 3.1 What is a Skill?

A **skill** is a procedural recipe stored as `./ios/claude-skills/<name>/SKILL.md`, consisting of YAML frontmatter (`name`, `description`, `allowed-tools`) plus a markdown body that tells Claude exactly *how* to perform a single concrete task. When the user's request matches the skill's `description`, or when the user types `/<skill-name>` directly, Claude loads the body and follows it step by step.

Skills are distinct from two adjacent concepts:

- **`CLAUDE.md`** files are *always loaded* into the conversation as background context — repository conventions, architectural guardrails, things you want Claude to know without being asked.
- **Agents** are separate sub-Claude instances spawned for parallel or sandboxed work, each with their own tools and context.

Skills sit between the two: they are *on-demand* (loaded only when the description matches the request) and *narrow* (one concrete repeatable task per skill).

### 3.2 How the Skills Are Organised

Every skill in this repo is a single `SKILL.md` file inside `./ios/claude-skills/<skill-name>/` — no auxiliary `references/`, `scripts/`, or `assets/` directories, because these skills are pure procedure. Each one cross-references specific section numbers in `ios/ios_clean_architecture.md` and `ios/ios_testing.md` so the generated code matches the canonical patterns exactly.

The ten skills divide cleanly into three groups:

- **Scaffolding (1 skill).** `ios-create-module` bootstraps the Clean Architecture folder layout as a Swift Package Manager package or a feature folder.
- **Layer generators (6 skills).** One per architectural layer — HTTP DataSource, Repository, UseCase, ViewModel, Content, Screen — applied in dependency order.
- **Test generators (3 skills).** Unit tests (Swift Testing), UI tests (ViewInspector for Content + components), Integration tests (Factory reset + fakes for Screen + NavigationStack).

### 3.3 Skill Catalogue

The table below lists every skill in the order you would typically invoke them while building a new feature — bottom-up through the architecture, then the matching tests at the end. Each row maps to a level-4 detail block immediately afterwards.

| # | Skill | Slash command | Generates |
|---|-------|--------------|-----------|
| 1 | `ios-create-module` | `/ios-create-module` | Clean Architecture folder layout (`DI/`, `Domain/`, `Data/`, `Presentation/`) as a local SPM package or a feature folder inside an existing target. |
| 2 | `ios-add-http-datasource` | `/ios-add-http-datasource` | `URLSession`-based endpoint enum, `RemoteDataSource` protocol + impl, `Codable` DTOs, Factory `Container` registration. |
| 3 | `ios-add-repository` | `/ios-add-repository` | Domain-layer protocol, data-layer implementation, Factory `Container` binding. |
| 4 | `ios-add-use-case` | `/ios-add-use-case` | Business-operation conforming to `UseCase` / `FlowUseCase` / `NoParamsUseCase` (the latter two return `AsyncSequence`). |
| 5 | `ios-add-view-model` | `/ios-add-view-model` | `@Observable` `@MainActor` class + `UiState` + `Event` enum surfaced as `AsyncStream`. |
| 6 | `ios-add-content` | `/ios-add-content` | Stateless `XxxContent: View` with `#Preview` per state. |
| 7 | `ios-add-screen` | `/ios-add-screen` | Stateful `XxxScreen: View` wiring ViewModel via Factory → Content. |
| 8 | `ios-add-unit-test` | `/ios-add-unit-test` | Swift Testing unit tests for DataSources, Repositories, UseCases, ViewModels. |
| 9 | `ios-add-ui-test` | `/ios-add-ui-test` | ViewInspector-based UI tests for `XxxContent` and reusable SwiftUI components. |
| 10 | `ios-add-integration-test` | `/ios-add-integration-test` | Integration tests for `XxxScreen` and `NavigationStack` flows via Factory `Container.reset()` + fakes, plus XCUITest variants. |

---

#### `ios-create-module`

**What it generates.** A complete Clean Architecture folder skeleton — `DI/`, `Domain/{model,repository,usecase}/`, `Data/{remote/{api,dto,datasource},local/{model,datasource},mapper,repository}/`, `Presentation/feature/<feature>/` — with placeholder Swift files matching the documented naming conventions.

**Inputs it asks for.** Module name (lowercase, e.g. `userlist`, `checkout`), and whether to scaffold as a local Swift Package Manager package (with its own `Package.swift`) or as a feature folder inside an existing target.

**What it intentionally does not do.** It does not generate actual business code — no concrete repositories, ViewModels, or screens. Use the layer-generator skills below for those, in dependency order.

**Canonical reference.** `ios/ios_clean_architecture.md` §2 *Recommended Codebase Structure* and *File Naming Conventions*.

---

#### `ios-add-http-datasource`

**What it generates.** A complete remote slice — a `URLSession`-based endpoint `enum` (`case list`, `case detail(UUID)`, …) with an `urlRequest()` builder, a `RemoteDataSource` protocol in `Data/remote/datasource/`, its implementation, the `Codable` DTOs under `Data/remote/dto/`, and a Factory `Container` extension binding the data source.

**Inputs it asks for.** Server base URL (must include scheme and a trailing slash, e.g. `https://api.example.com/v1/`), entity name, and the list of REST operations the data source will expose.

**What it intentionally does not do.** It does not generate the repository on top of the data source — that is `ios-add-repository`'s job. It does not configure a new shared `URLSession` if one is already provided through Factory; it reuses it.

**Canonical reference.** `ios/ios_clean_architecture.md` §7 *Data Sources*, §12 *Network Operations with URLSession*, §13 *Dependency Injection with Factory*.

---

#### `ios-add-repository`

**What it generates.** Three coordinated artefacts — the **domain-layer protocol** in `Domain/repository/`, the **data-layer implementation** in `Data/repository/` (with `@Injected`-resolved `RemoteDataSource`, optional `LocalDataSource`, optional in-memory cache actor), and the **Factory `Container` binding** that connects them.

**Inputs it asks for.** Domain entity name (drives the `<Entity>Repository.swift` / `<Entity>RepositoryImpl.swift` names), the list of REST endpoints (or data sources) the repository will consume, and the cache strategy (cache-first vs network-first vs no cache).

**What it intentionally does not do.** Mappers live in `Data/mapper/`, not the repository — the skill enforces that boundary. It does not introduce blanket `do/catch` blocks; failures propagate through `throws` per the canonical doc.

**Canonical reference.** `ios/ios_clean_architecture.md` §8 *Repositories*, §13 *Factory*.

---

#### `ios-add-use-case`

**What it generates.** A single business-operation in `Domain/usecase/` conforming to one of the documented base protocols — `UseCase<Params, Output>`, `FlowUseCase<Params, Output>` (returning `AsyncSequence`), or `NoParamsUseCase<Output>` — with a nested `Params` struct (when applicable) and Factory `@Injected` dependencies. The Use Case exposes `callAsFunction` so callers invoke it as `try await getFeed()` rather than `try await getFeed.execute()`.

**Inputs it asks for.** Use case name (verb-first, e.g. `GetUserById`), the repositories or other use cases it depends on, whether it returns a one-shot value (`async throws`) or a stream (`AsyncSequence`), and whether it needs `Params` at all.

**What it intentionally does not do.** It refuses to generate a use case that is a thin pass-through to a single repository call — the doc is explicit that if the ViewModel just calls `repository.fetch(id:)`, a use case is overkill. The skill will push back and ask you to invoke the repository directly from the ViewModel.

**Canonical reference.** `ios/ios_clean_architecture.md` §9 *Use Cases*.

---

#### `ios-add-view-model`

**What it generates.** A complete ViewModel slice — the **`<Feature>ViewModel`** marked `@Observable` and `@MainActor`, the **`<Feature>UiState`** (enum for clean loading/success/error lifecycles, or struct with `AsyncData<T>` sections for screens with independent async regions), and the **`<Feature>Event`** enum for one-time effects (snackbars, navigation, dismissals). State is exposed via `private(set) var state`; events flow through a buffered `AsyncStream<Event>`.

**Inputs it asks for.** Feature name, the use cases the ViewModel will invoke, whether `UiState` is an enum or a struct-with-sections, and whether the screen has user-typed input requiring debounce plumbing.

**What it intentionally does not do.** It does not generate the Screen or Content views that consume it — those belong to `ios-add-screen` and `ios-add-content`. It does not expose mutable state to the View; everything observable is read-only from outside.

**Canonical reference.** `ios/ios_clean_architecture.md` §10 *ViewModel*, §11 *SwiftUI Screen / Content Pattern*.

---

#### `ios-add-content`

**What it generates.** A stateless `<Feature>Content: View` — the **rendering half** of the Screen / Content pattern. It is a pure function of a `state: UiState` parameter plus event closures: it contains **no** `@Injected` calls, **no** `Task { }` lifecycle bound to view appearance, **no** `NavigationStack` references, and **no** `.task { }` modifiers bound to view-model lifecycle. One `#Preview` is generated per meaningful `UiState` branch, mirroring how `ios/ios_testing.md` §8 *Screen vs Content Tests* uses them as the basis for Content tests.

**Inputs it asks for.** Feature name, the matching `UiState` type, the list of event closures the Content exposes (`onRetry`, `onSelect`, `onQueryChanged`…), and the list of meaningful states to preview.

**What it intentionally does not do.** It does not wire the ViewModel — that is `ios-add-screen`'s job. It does not pass the ViewModel itself as a parameter, because doing so would defeat the point of the split.

**Canonical reference.** `ios/ios_clean_architecture.md` §11 *Screen / Content Pattern → How to Use It*; §11 *State Hoisting*; §11 *Performance Best Practices*.

---

#### `ios-add-screen`

**What it generates.** A stateful `<Feature>Screen: View` — the **wiring half** of the Screen / Content pattern. It resolves the ViewModel via `@State` + Factory (`@Injected`), reads `viewModel.state` via the `@Observable` macro, drains one-time events inside a `.task { for await event in viewModel.events { … } }` block, and forwards everything to the matching `<Feature>Content`. Navigation arguments arrive through closures (`onNavigateToDetail`, `onNavigateBack`); the Screen never sees a `NavigationPath` directly.

**Inputs it asks for.** Feature name, which `<Feature>Content` to delegate to, which `<Feature>ViewModel` to inject, and the list of navigation closures.

**What it intentionally does not do.** It does not render UI itself — every branch, layout, or styling decision lives in the Content. It does not own a `NavigationPath`; routing flows up to the host via the navigation closures.

**Canonical reference.** `ios/ios_clean_architecture.md` §11 *Screen / Content Pattern*, §11 *Side Effects*, §11 *Navigation*, §13 *Factory*.

---

#### `ios-add-unit-test`

**What it generates.** Swift Testing test files under `Tests/<Module>Tests/...` for the four documented unit-testable layers — **DataSources**, **Repositories**, **UseCases**, and **ViewModels** — using `@Suite(.serialized) @MainActor` for VM tests, `Container.shared.reset()` in `init`, and either hand-rolled fakes (preferred per `ios/ios_testing.md` §3 *Fakes vs Mocks*) or scripted stubs for collaborators. Uses `#expect` for assertions, `for await event in stream.prefix(n)` for `AsyncStream` events, and `#expect(throws: SomeError.self)` for typed error assertions.

**Inputs it asks for.** Either one or more source files to test, or a module path — in which case the skill identifies which classes in `Data/`, `Domain/usecase/`, and `Presentation/feature/*/` lack coverage and adds tests for those. It also asks whether to use hand-rolled fakes or scripted stubs for collaborators.

**What it intentionally does not do.** It never writes UI tests — SwiftUI rendering, ViewInspector trees, NavigationStack flows, and XCUITest scenarios are out of scope and belong to `ios-add-ui-test` or `ios-add-integration-test`.

**Canonical reference.** `ios/ios_testing.md` §6 *Unit Tests*, §3 *Stubbing and Mocking*, §4 *Robot Pattern*, §5 *Test Fixtures*.

---

#### `ios-add-ui-test`

**What it generates.** ViewInspector-based Swift Testing files under `Tests/<Module>Tests/Content/...` for the **stateless** half of the Screen / Content pattern — `XxxContent` views and reusable leaf components (`FeedRow`, `RatingStars`, `ErrorBanner`, …). Tests construct the View with a hand-built `UiState` literal, inspect the rendered tree via `try sut.inspect()`, and assert on rendered nodes and closure invocations. No Factory reset, no `@Suite(.serialized)`, no simulator boot.

**Inputs it asks for.** Either one or more `*Content.swift` files (or component files), or a module path — in which case the skill identifies Content views and reusable components that lack coverage.

**What it intentionally does not do.** It never writes tests for `XxxScreen` views — those belong to `ios-add-integration-test`. `ios/ios_testing.md` §8 *Screen vs Content Tests* is explicit: *"Default to Content tests. Push all `UiState`-coverage assertions down to the Content layer. Reserve Screen tests for the wiring you cannot verify any other way."*

**Canonical reference.** `ios/ios_testing.md` §8 *UI Tests with SwiftUI → Screen vs Content Tests*, §4 *Robot Pattern*, §5 *Test Fixtures*.

---

#### `ios-add-integration-test`

**What it generates.** Integration tests under `Tests/<Module>Tests/Screen/...` (in-process) or `Tests/<Module>UITests/...` (XCUITest) that prove the **wiring layer** of a SwiftUI app works end-to-end. Two kinds of tests:

- **`XxxScreen` views** — verified by `Container.shared.reset()` + registering fake repositories, then driving the Screen through ViewInspector's `.task` lifecycle.
- **`NavigationStack` / route-level navigation** — verified with XCUITest + launch-argument-controlled fakes that boot the host app with a predetermined state.

**Inputs it asks for.** Either one or more `*Screen.swift` / `*NavHost.swift` files, or a module path — in which case the skill scans for Screens and navigation hosts lacking coverage.

**What it intentionally does not do.** It never writes tests for `XxxContent`, leaf components (`FeedRow`, …), or pure logic. Those belong to `ios-add-ui-test` and `ios-add-unit-test` respectively. It does not re-prove `UiState` rendering branches that the Content test already covers — it focuses on wiring.

**Canonical reference.** `ios/ios_testing.md` §7 *Integration Tests*, §8 *Screen vs Content Tests*, §4 *Robot Pattern*, §5 *Test Fixtures*.

---

## 4. Installing the Skills in Another Project

### 4.1 Scope: Project vs User

Claude Code resolves skills from two locations, and both can coexist:

| Scope | Path | Visible to | When to use |
|-------|------|-----------|-------------|
| **Project** | `<other-project>/.claude/skills/<skill-name>/SKILL.md` | Anyone running Claude Code from that project's working directory | The skills should travel with the repo — checked into git, reviewed via PR, versioned alongside the codebase. |
| **User** | `~/.claude/skills/<skill-name>/SKILL.md` | You only, in every project on this machine | You want the skills available everywhere without committing them to each repo. Personal toolkit. |

When a skill exists in both scopes with the same name, the project copy wins.

### 4.2 Per-Project Installation

The simplest installation is a clone-and-copy. Replace `<owner>/android-development-docs` with the actual GitHub path of your fork or mirror of this repository.

```bash
# Clone this docs repo to a scratch location
git clone https://github.com/<owner>/android-development-docs.git /tmp/mobile-docs

# Copy the skills into the target iOS project
mkdir -p <your-ios-project>/.claude/skills
cp -R /tmp/mobile-docs/ios/claude-skills/* <your-ios-project>/.claude/skills/

# Also copy the canonical reference docs — skills cite them by section number
cp /tmp/mobile-docs/ios/ios_clean_architecture.md <your-ios-project>/
cp /tmp/mobile-docs/ios/ios_testing.md           <your-ios-project>/

# Commit alongside the project
cd <your-ios-project>
git add .claude/skills ios_clean_architecture.md ios_testing.md
git commit -m "Add iOS Clean Architecture skills + canonical references"
```

Why copy the markdown references too: the skills explicitly cite section numbers in `ios_clean_architecture.md` and `ios_testing.md` (e.g. *"follows §11 *Screen / Content Pattern*"*). Without those files present, the skills still function but will generate slightly less context-aware code. Treat the two markdowns as part of the install bundle.

### 4.3 User-Wide Installation

To make the skills available in every project on your machine, install them under `~/.claude/skills/` and keep the reference docs somewhere stable:

```bash
git clone https://github.com/<owner>/android-development-docs.git /tmp/mobile-docs

# Install skills user-wide
mkdir -p ~/.claude/skills
cp -R /tmp/mobile-docs/ios/claude-skills/* ~/.claude/skills/

# Park the canonical references where the skills can find them
mkdir -p ~/.claude/docs
cp /tmp/mobile-docs/ios/ios_clean_architecture.md ~/.claude/docs/
cp /tmp/mobile-docs/ios/ios_testing.md           ~/.claude/docs/
```

To help the skills find those references when invoked from any project, drop a one-line user-scope `~/.claude/CLAUDE.md`:

```markdown
# User-wide iOS references

When working on an iOS project, treat `~/.claude/docs/ios_clean_architecture.md`
and `~/.claude/docs/ios_testing.md` as canonical when their section numbers are cited.
```

### 4.4 Git Submodule / Sparse-Checkout Alternatives

For teams that want skills to track upstream automatically rather than be re-copied on each update, two heavier-weight options exist:

```bash
# Option A — git submodule (pulls full repo into a subdir)
cd <your-ios-project>
git submodule add https://github.com/<owner>/android-development-docs.git docs/mobile-docs
ln -s ../docs/mobile-docs/ios/claude-skills .claude/skills

# Option B — git sparse-checkout (clone only what you need)
git clone --filter=blob:none --no-checkout https://github.com/<owner>/android-development-docs.git
cd android-development-docs
git sparse-checkout init --cone
git sparse-checkout set ios/claude-skills ios/ios_clean_architecture.md ios/ios_testing.md
git checkout
```

**Tradeoffs.** Submodules are the cleanest way to stay on the latest version — `git submodule update --remote` is a one-shot upgrade — but they add the usual submodule cognitive tax (cloning with `--recurse-submodules`, separate commit history, CI gotchas). Sparse-checkout produces a smaller working tree but is heavier to set up and harder to update non-interactively.

### 4.5 Updating the Skills Later

```bash
# Cloned-and-copied (§4.2 or §4.3): re-run the copy after a pull
cd /tmp/mobile-docs && git pull
cp -R ios/claude-skills/* <target>/.claude/skills/

# Submodule
cd <your-ios-project>
git submodule update --remote docs/mobile-docs
git commit -am "Update iOS skills to latest"
```

### 4.6 Verifying the Skills Are Loaded

Open Claude Code from the target project's root directory and check that all ten skills surface in autocomplete:

```bash
cd <your-ios-project>
claude
```

Once inside, start typing `/ios-` — autocomplete should list every skill in §3.3. If they do not appear:

1. Confirm you launched `claude` from the project root, not a subdirectory. Project-scoped skills are only resolved when the current working directory is the project root or a child of it.
2. Run `claude doctor` to surface any config or path issues.
3. Verify each `SKILL.md` parses by running `head -5 .claude/skills/ios-add-content/SKILL.md` and checking the YAML frontmatter has `name`, `description`, and `allowed-tools` keys.

---

## 5. Using the Skills

### 5.1 Slash-Command Invocation

The most predictable way to trigger a skill is to type its name with a leading slash. The slash command always matches the frontmatter `name:` field, which always matches the directory name:

```
/ios-create-module
/ios-add-http-datasource
/ios-add-repository
/ios-add-use-case
/ios-add-view-model
/ios-add-content
/ios-add-screen
/ios-add-unit-test
/ios-add-ui-test
/ios-add-integration-test
```

Each skill is explicit about the inputs it needs, and most use a single `AskUserQuestion` call to collect everything up-front (feature name, base URL, dependencies, etc.) rather than asking question by question.

### 5.2 Natural-Language Invocation

Every skill's `description:` field lists trigger phrases that auto-activate it without typing the slash command. For example, saying *"add a screen for user list"* triggers `ios-add-screen`, and *"add an integration test for UserDetailScreen"* triggers `ios-add-integration-test`. The skills are tuned aggressively for natural-language match — when in doubt, the slash command guarantees the exact one you want.

### 5.3 Recommended Workflow for a New Feature

The skills are most effective when invoked in dependency order, bottom-up through the architecture, then horizontally across the test pyramid:

1. `/ios-create-module` — scaffold the feature folder (or SPM package).
2. `/ios-add-http-datasource` — add the network slice (skip if reusing an existing one).
3. `/ios-add-repository` — wire data sources behind a domain-layer protocol.
4. `/ios-add-use-case` — extract business rules (one use case per operation, only when justified per §9).
5. `/ios-add-view-model` — design `UiState` + `Event`, inject the use cases.
6. `/ios-add-content` — render every state as a pure function of `UiState`.
7. `/ios-add-screen` — wire the ViewModel to the Content.
8. `/ios-add-unit-test` — cover ViewModel, UseCases, Repository (and DataSource if non-trivial).
9. `/ios-add-ui-test` — cover every Content state branch.
10. `/ios-add-integration-test` — one Screen test per destination, plus NavigationStack route tests.

You can also start higher up the stack (e.g. begin with `/ios-add-content` and a hand-written `UiState`) when prototyping, then fill in the layers below afterwards.

### 5.4 Troubleshooting

- **"My skill does not trigger when I type its slash command."** Confirm the directory name (`.claude/skills/<name>/` in the target project, or `./ios/claude-skills/<name>/` in this source repo) matches the `name:` field in the frontmatter exactly — case-sensitive — and that there are no stray characters in the filename (not `SKILL.MD`, not `Skill.md`).
- **"The skill cites a section that does not exist in my project."** Copy `ios_clean_architecture.md` and `ios_testing.md` into the target project (or symlink them). The skills reference these files by section number and degrade silently when they are missing.
- **"Claude does not see my `.claude/skills/` at all."** You probably launched `claude` from a subdirectory. Skills are resolved relative to the project root — `cd` to the root first, or use the user-wide install in §4.3 to make them path-independent.
- **"I want to disable a skill temporarily."** Either move its directory out of `.claude/skills/`, or rename `SKILL.md` to `SKILL.md.bak`. Claude only loads files whose name is exactly `SKILL.md`.
- **"The generated code references a `DesignSystem` token / fake repository / Factory `Container.shared.reset()` setup that does not exist."** Those are placeholders from the canonical docs. The skill assumes you have a `DesignSystem` package (per `ios_clean_architecture.md` §11), a Factory `Container` configured (per §13), and at least one fake repository for tests (per `ios_testing.md` §3 *Fakes vs Mocks*). Add them once at the project level; every generated file will pick them up.

---

## License

This document is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

```
Claude Code for iOS Development Documentation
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
