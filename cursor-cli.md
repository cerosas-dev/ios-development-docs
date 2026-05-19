# Cursor CLI for iOS Development

> A guide to installing Cursor CLI, wiring this repository's iOS skills into any iOS project, and using them to scaffold features that match `ios_clean_architecture.md` and `ios_testing.md`.

## Table of Contents

1. [What is Cursor CLI?](#1-what-is-cursor-cli)
2. [Installing Cursor CLI](#2-installing-cursor-cli)
3. [The Skills in This Repository](#3-the-skills-in-this-repository)
4. [Installing the Skills in Another Project](#4-installing-the-skills-in-another-project)
5. [Using the Skills](#5-using-the-skills)

---

## 1. What is Cursor CLI?

Cursor CLI is Cursor's terminal-native coding agent. The binary is called `cursor-agent`. It runs in your shell, can read and edit files in your working directory, execute shell commands on your behalf, and load project-scoped configuration — including **skills**, the procedural recipes that this repository ships under `./ios/cursor-skills/`. Without Cursor CLI installed, the markdown files in `./ios/cursor-skills/` are just documents; with Cursor CLI installed and pointed at an iOS project, they become executable scaffolding for Clean Architecture features, tests, and Swift Package Manager bootstraps.

The skills in this repo are deliberately *narrow and procedural* — each one encodes a single, repeatable task (add a ViewModel, add a Repository, add an integration test) and cross-references specific section numbers in `ios/ios_clean_architecture.md` and `ios/ios_testing.md`. They turn this docs repository into a working Swift / SwiftUI code-generation toolkit, exactly the same way the Claude-Code-flavoured `./ios/claude-skills/` directory does — Cursor CLI and Claude Code are two engines that read different on-disk formats but invoke the same procedural intent.

Skills are a first-class concept in Cursor 2.4 and later. They live under `.cursor/skills/<name>/SKILL.md` (project scope) or `~/.cursor/skills/` (user scope), and they activate either by **slash command** (`/<skill-name>`) or by **natural-language description match** — same UX as Claude Code, different on-disk format.

---

## 2. Installing Cursor CLI

### 2.1 System Requirements

| Item | Requirement |
|------|-------------|
| **macOS** | 13 Ventura or later — required for Xcode 15+ and the iOS 17 SDK. Both Intel and Apple Silicon supported. |
| **Linux** | Ubuntu 20.04+ / Debian 11+ / Fedora 36+ / Arch (rolling). x86_64 or arm64. *Xcode is macOS-only*, so use Linux only for Swift-on-server (Vapor, Hummingbird) or cross-platform tooling that doesn't need the iOS SDK. |
| **Windows** | Windows 10 (build 19041+) or Windows 11 via WSL2. The native Windows shell is not the supported path for `cursor-agent`. *Same Xcode-only caveat as Linux* — for full iOS app work you need a Mac. |
| **Disk** | ~200 MB for the binary, models cache, and working directory. ~50 GB for a full Xcode + simulator runtime install. |
| **Network** | Outbound HTTPS to `cursor.com` and `api.cursor.com`. |
| **Node.js** | Not required for the official installer. Some optional MCP servers may require it. |
| **Xcode** | 15+ — required for iOS 17 SDK, SwiftData, the `@Observable` macro, and Swift Testing. Install via the Mac App Store or `xcodes install`. |
| **Account** | A Cursor account (Free, Pro, or Business). Sign-in completes in the browser on first launch. |

### 2.2 macOS (Primary Platform)

```bash
curl https://cursor.com/install -fsS | bash
```

The installer drops `cursor-agent` into `~/.local/bin` and patches your shell profile (`~/.zshrc`) to add that directory to `PATH`. Restart your terminal or run `source ~/.zshrc` afterwards. Apple Silicon vs Intel architecture is detected automatically.

### 2.3 Linux

Linux is supported for Swift-on-server work or cross-platform tooling that doesn't need Xcode. For full iOS app development you still need a Mac somewhere in your build chain (Xcode is macOS-only), but you can absolutely write Swift packages, run `swift build`, and exercise Swift Testing suites from Linux.

```bash
curl https://cursor.com/install -fsS | bash
```

On Debian/Ubuntu it edits `~/.bashrc`; on Fedora and Arch you may need to add `~/.local/bin` to `PATH` yourself if your distribution does not include it by default. Do **not** run the installer with `sudo` — it is a per-user install by design.

If `~/.local/bin` is missing from your `PATH` after installation, append the following to your shell profile and restart the terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 2.4 Windows

Same caveat as Linux: Xcode does not run on Windows. The supported path for using `cursor-agent` itself is **WSL2** with an Ubuntu distribution; for app work you still need a Mac (or a remote build agent over SSH).

```bash
# Inside your WSL2 Ubuntu shell:
curl https://cursor.com/install -fsS | bash
```

### 2.5 Verifying the Installation

```bash
cursor-agent --version    # Prints the installed CLI version
cursor-agent --help       # Surfaces the full flag catalogue and built-in slash commands
```

If `cursor-agent --version` is not found, your shell has not picked up the new `PATH` entry — open a fresh terminal window or `source` your shell profile.

### 2.6 Authenticating

The first time you run `cursor-agent` in any directory, it opens your default browser and walks you through sign-in to your Cursor account. The resulting token is cached under `~/.cursor/` and reused by every subsequent session on the same machine. Tokens are **not** synchronised across machines — if you switch laptops, re-authenticate from the new one.

For headless use (CI, scripts), authenticate once interactively on the machine, then invoke `cursor-agent -p "…" --force` non-interactively from the same user account.

---

## 3. The Skills in This Repository

### 3.1 What is a Skill?

A **skill** is a procedural recipe stored as `.cursor/skills/<name>/SKILL.md`, consisting of YAML frontmatter (`name`, `description`, optional `paths`, `disable-model-invocation`) plus a markdown body that tells the agent exactly *how* to perform a single concrete task. When the user's request matches the skill's `description`, or when the user types `/<skill-name>` directly, the agent loads the body and follows it step by step.

Skills are distinct from two adjacent concepts:

- **Rules** (`.cursor/rules/*.mdc`) are *always-on* context — repository conventions or architectural guardrails attached by glob to any matching file. They are the Cursor equivalent of `CLAUDE.md`.
- **Subagents** (`.cursor/agents/<name>.md`) are separate agent instances spawned by a parent skill or by you, each with their own tools and context. This repo ships two reusable iOS subagents under `ios/cursor-skills/.agents/` for per-target fan-out.

Skills sit between rules and subagents: they are *on-demand* (loaded only when the description matches the request or the slash command fires) and *narrow* (one concrete repeatable task per skill).

### 3.2 How the Skills Are Organised

Every skill in this repo is a single `SKILL.md` file inside `./ios/cursor-skills/<skill-name>/` — no auxiliary `references/`, `scripts/`, or `assets/` directories, because these skills are pure procedure. Each one cross-references specific section numbers in `ios/ios_clean_architecture.md` and `ios/ios_testing.md` so the generated code matches the canonical patterns exactly.

The ten skills divide cleanly into three groups:

- **Scaffolding (1 skill).** `ios-create-module` bootstraps the Clean Architecture folder layout as a Swift Package Manager package or a feature folder.
- **Layer generators (6 skills).** One per architectural layer — HTTP DataSource, Repository, UseCase, ViewModel, Content, Screen — applied in dependency order.
- **Test generators (3 skills).** Unit tests (Swift Testing), UI tests (ViewInspector for Content + components), Integration tests (Factory reset + fakes for Screen + NavigationStack).

Two **subagents** live alongside the skills under `./ios/cursor-skills/.agents/`:

- **`ios-feature-target`** — handles one feature inside a multi-feature scaffolding / layer-generator invocation (e.g. *"scaffold modules for userlist, checkout, and orders"*). Dispatched by the scaffolding and layer-generator skills.
- **`ios-test-target`** — handles one production file inside a multi-target test-generation invocation (e.g. *"add UI tests for every Content in `Packages/UserList`"*). Dispatched by the test-generation skills.

### 3.3 Skill Catalogue

The table below lists every skill in the order you would typically invoke them while building a new feature — bottom-up through the architecture, then the matching tests at the end.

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

The catalogue is intentionally identical to the Claude Code version (`ios/claude-code.md §3.3`) — same names, same procedural intent, same canonical doc references. The on-disk format and install path differ; the behaviour does not. For per-skill detail blocks (inputs, what each skill intentionally does *not* do, canonical doc references), refer to `ios/claude-code.md §3.3` immediately after the same table — those descriptions apply to both ports of the skills, and the Cursor `SKILL.md` files preserve every section heading from their Claude twins.

### 3.4 Differences from the Claude Code Format

The Cursor SKILL.md files in `./ios/cursor-skills/` are near-mechanical rewrites of the Claude skills in `./ios/claude-skills/`. Three surgical differences:

| Surface | Claude Code | Cursor CLI |
|---------|-------------|-----------|
| **Frontmatter — tool gating** | `allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion` | *Not supported.* Cursor has no per-skill tool gating. Tool restrictions are described in the body (the `Refuse` list and the `Tool names note` at the top of each skill) so the agent self-enforces. |
| **Frontmatter — auto-attach** | *(none)* | `paths:` glob list (`**/*.swift`, `**/Package.swift`, `**/Package.resolved`) — keeps the skill visible when relevant files are open. |
| **Structured input prompt** | Implicit `AskUserQuestion` tool call | Plain-language instruction *"Ask the user for all of the following in a single message; do not proceed until every input is provided"* — Cursor has no structured input tool, so the agent asks inline. |
| **Multi-target fan-out** | `Agent` tool spawning one general-purpose agent per target | `ios/cursor-skills/.agents/ios-feature-target` (scaffolding / layer-generator skills) or `ios/cursor-skills/.agents/ios-test-target` (test-generation skills) — purpose-built subagents that the parent skill dispatches in parallel. |

Everything else — the doc contract, the canonical Swift templates, the `Refuse` lists, the `Parallelism (mandatory)` discipline — is byte-identical between the two ports.

---

## 4. Installing the Skills in Another Project

### 4.1 Scope: Project vs User

Cursor CLI resolves skills from two locations, and both can coexist:

| Scope | Path | Visible to | When to use |
|-------|------|-----------|-------------|
| **Project** | `<other-project>/.cursor/skills/<skill-name>/SKILL.md` | Anyone running Cursor CLI from that project's working directory | The skills should travel with the repo — checked into git, reviewed via PR, versioned alongside the codebase. |
| **User** | `~/.cursor/skills/<skill-name>/SKILL.md` | You only, in every project on this machine | You want the skills available everywhere without committing them to each repo. Personal toolkit. |

When a skill exists in both scopes with the same name, the project copy wins.

Subagents follow the same rule: `<other-project>/.cursor/agents/<name>.md` (project) or `~/.cursor/agents/<name>.md` (user).

### 4.2 Per-Project Installation

The simplest installation is a clone-and-copy. Replace `<owner>/android-development-docs` with the actual GitHub path of your fork or mirror of this repository.

```bash
# Clone this docs repo to a scratch location
git clone https://github.com/<owner>/android-development-docs.git /tmp/mobile-docs

# Copy the skills into the target iOS project
mkdir -p <your-ios-project>/.cursor/skills
cp -R /tmp/mobile-docs/ios/cursor-skills/ios-* <your-ios-project>/.cursor/skills/

# Copy the subagents alongside the skills
mkdir -p <your-ios-project>/.cursor/agents
cp /tmp/mobile-docs/ios/cursor-skills/.agents/*.md <your-ios-project>/.cursor/agents/

# Also copy the canonical reference docs — skills cite them by section number
cp /tmp/mobile-docs/ios/ios_clean_architecture.md <your-ios-project>/
cp /tmp/mobile-docs/ios/ios_testing.md           <your-ios-project>/

# Commit alongside the project
cd <your-ios-project>
git add .cursor/skills .cursor/agents ios_clean_architecture.md ios_testing.md
git commit -m "Add iOS Clean Architecture Cursor skills + canonical references"
```

Why copy the markdown references too: the skills explicitly cite section numbers in `ios_clean_architecture.md` and `ios_testing.md` (e.g. *"follows §11 *Screen / Content Pattern*"*). Without those files present, the skills still function but will generate slightly less context-aware code. Treat the two markdowns as part of the install bundle.

### 4.3 User-Wide Installation

To make the skills available in every project on your machine:

```bash
git clone https://github.com/<owner>/android-development-docs.git /tmp/mobile-docs

# Install skills user-wide
mkdir -p ~/.cursor/skills ~/.cursor/agents
cp -R /tmp/mobile-docs/ios/cursor-skills/ios-* ~/.cursor/skills/
cp /tmp/mobile-docs/ios/cursor-skills/.agents/*.md ~/.cursor/agents/

# Park the canonical references where the skills can find them
mkdir -p ~/.cursor/docs
cp /tmp/mobile-docs/ios/ios_clean_architecture.md ~/.cursor/docs/
cp /tmp/mobile-docs/ios/ios_testing.md           ~/.cursor/docs/
```

To help the skills find those references when invoked from any project, drop a one-line user-scope `~/.cursor/rules/ios-references.mdc`:

```markdown
---
description: Pointers to user-wide iOS canonical reference docs
alwaysApply: false
---

When working on an iOS project, treat `~/.cursor/docs/ios_clean_architecture.md`
and `~/.cursor/docs/ios_testing.md` as canonical when their section numbers are cited.
```

### 4.4 Git Submodule / Sparse-Checkout Alternatives

For teams that want skills to track upstream automatically rather than be re-copied on each update:

```bash
# Option A — git submodule (pulls full repo into a subdir)
cd <your-ios-project>
git submodule add https://github.com/<owner>/android-development-docs.git docs/mobile-docs
ln -s ../docs/mobile-docs/ios/cursor-skills .cursor/skills

# Option B — git sparse-checkout (clone only what you need)
git clone --filter=blob:none --no-checkout https://github.com/<owner>/android-development-docs.git
cd android-development-docs
git sparse-checkout init --cone
git sparse-checkout set ios/cursor-skills ios/ios_clean_architecture.md ios/ios_testing.md
git checkout
```

**Tradeoffs.** Submodules are the cleanest way to stay on the latest version — `git submodule update --remote` is a one-shot upgrade. Sparse-checkout produces a smaller working tree but is heavier to set up and harder to update non-interactively.

### 4.5 Updating the Skills Later

```bash
# Cloned-and-copied (§4.2 or §4.3): re-run the copy after a pull
cd /tmp/mobile-docs && git pull
cp -R ios/cursor-skills/ios-* <target>/.cursor/skills/
cp ios/cursor-skills/.agents/*.md <target>/.cursor/agents/

# Submodule
cd <your-ios-project>
git submodule update --remote docs/mobile-docs
git commit -am "Update iOS Cursor skills to latest"
```

### 4.6 Verifying the Skills Are Loaded

From the target project's root directory, launch `cursor-agent` and check that all ten skills surface via slash-command completion:

```bash
cd <your-ios-project>
cursor-agent
```

Once inside, start typing `/ios-` — completion should list every skill in §3.3. If they do not appear:

1. Confirm you launched `cursor-agent` from the project root, not a subdirectory. Project-scoped skills are only resolved when the current working directory is the project root or a child of it.
2. Verify each `SKILL.md` parses by running `head -10 .cursor/skills/ios-add-content/SKILL.md` and checking the YAML frontmatter has `name` and `description` keys.
3. Confirm the subagents are in place: `ls .cursor/agents/ios-*-target.md` should list two files.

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

Each skill is explicit about the inputs it needs and asks for everything in a single message up-front (feature name, base URL, dependencies, etc.) rather than question by question.

### 5.2 Natural-Language Invocation

Every skill's `description:` field lists trigger phrases that auto-activate it without typing the slash command. For example, saying *"add a screen for user list"* triggers `ios-add-screen`, and *"add an integration test for UserDetailScreen"* triggers `ios-add-integration-test`. The skills are tuned aggressively for natural-language match — when in doubt, the slash command guarantees the exact one you want.

The `disable-model-invocation: false` line in each skill's frontmatter is what keeps natural-language activation on. Setting it to `true` would force callers to use the slash command — useful for skills you only want to fire when explicitly requested, but not the default here.

### 5.3 Headless / Scripted Invocation

For CI, scripts, or batch generation, `cursor-agent -p` runs a single prompt non-interactively:

```bash
cursor-agent -p "/ios-create-module — feature is userlist, style SPM package, base namespace com.example.app, primary entity User" \
             --force \
             --output-format json
```

Useful flags:

- `-p "…"` — the prompt to run (skill invocation, natural-language request, or both).
- `--force` (a.k.a. `--yolo`) — skip approval prompts for file edits and shell commands. Pair with `--sandbox` if you want a more conservative variant.
- `--output-format text|json|stream-json` — `stream-json` is useful for CI pipelines that consume tool-call events as they happen.
- `--model auto|<id>` — pin a model for reproducibility.
- `--worktree` — run inside an isolated git worktree (recommended for parallel batch runs over the same repo).
- `--resume <session-id>` — pick up a previous session.

### 5.4 Recommended Workflow for a New Feature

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

### 5.5 Troubleshooting

- **"My skill does not trigger when I type its slash command."** Confirm the directory name (`.cursor/skills/<name>/`) matches the `name:` field in the frontmatter exactly — case-sensitive — and that there are no stray characters in the filename (not `SKILL.MD`, not `Skill.md`). Cursor only loads files whose name is exactly `SKILL.md`.
- **"The skill cites a section that does not exist in my project."** Copy `ios_clean_architecture.md` and `ios_testing.md` into the target project (or symlink them). The skills reference these files by section number and degrade silently when they are missing.
- **"Cursor does not see my `.cursor/skills/` at all."** You probably launched `cursor-agent` from a subdirectory. Skills are resolved relative to the project root — `cd` to the root first, or use the user-wide install in §4.3 to make them path-independent.
- **"I want to disable a skill temporarily."** Either move its directory out of `.cursor/skills/`, or set `disable-model-invocation: true` in its frontmatter (the slash command still works, but description-based auto-activation is suppressed).
- **"A skill dispatched `ios-feature-target` / `ios-test-target` and the agent could not find it."** Confirm `.cursor/agents/ios-feature-target.md` and `.cursor/agents/ios-test-target.md` exist in the same project (or user-wide). Skills that fan out depend on these subagents being installed alongside them.
- **"The generated code references a `DesignSystem` token / fake repository / Factory `Container.shared.reset()` setup that does not exist."** Those are placeholders from the canonical docs. The skill assumes you have a `DesignSystem` package (per `ios_clean_architecture.md` §11), a Factory `Container` configured (per §13), and at least one fake repository for tests (per `ios_testing.md` §3 *Fakes vs Mocks*). Add them once at the project level; every generated file will pick them up.

---

## License

This document is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

```
Cursor CLI for iOS Development Documentation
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
