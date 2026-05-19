# iOS Development Docs

### A curated reference set for professional iOS development with Swift, SwiftUI, and Clean Architecture — plus companion guides for using Claude Code *and* Cursor CLI to scaffold features that match these standards.

## Welcome

Hey there, and thanks for dropping by the iOS wing. Whether you're a first-week Swift engineer wondering where `@Observable` ViewModels are supposed to live, a seasoned dev hunting for a refresher on Factory scopes, or a tech lead onboarding a brand-new team to SwiftUI + Clean Architecture — this folder is for you. Pour yourself a coffee, pick a doc, and dive in. There's no required reading order, no quiz at the end, and no judgment if you ⌘-F your way straight to the Screen / Content pattern.

This folder collects the docs that an iOS engineer at any level can use as a single source of truth: the architecture and patterns to follow, the testing strategy to apply at each layer, and the AI-assisted workflows that tie the two together. Each document stands on its own and is written to be read end-to-end or jumped into via its table of contents.

## Why standards, guidelines, and patterns?

Software is a team sport. The moment two engineers touch the same codebase, every decision either *compounds* — through shared vocabulary, predictable structure, and reviewable diffs — or it *fragments*, leaving everyone to relearn the rules every Monday morning. Standards are how we stop relearning and start shipping.

A good standard does three things at once:

- **It frees up brain cells.** When the shape of a `Repository`, a `UseCase`, or a `<Feature>Content` view is already decided, you spend your thinking on the feature instead of the file layout. Less yak-shaving, more building.
- **It makes onboarding humane.** A new teammate can read one doc, recognise themselves in the codebase by Friday, and contribute meaningfully the week after — instead of pattern-matching across dozens of subtly different SwiftUI examples and quietly losing confidence.
- **It makes code review about the work, not the wallpaper.** When everyone agrees on naming, packaging, and testing conventions, reviews focus on real things — logic, edge cases, user impact — instead of bikeshedding `@State` vs `@StateObject` for the thousandth time.

Patterns aren't rules to be obeyed; they're **agreements between teammates** so we can move faster, together. They're also a kindness to your future self: the you who returns to a module six months from now should find a friendly, familiar layout — not a treasure map written by a stranger.

## Contents

This folder covers two iOS AI coding-agent engines side-by-side. The two engine guides apply to the same canonical reference docs below — pick the engine you use, and the canonical docs are shared.

| Document | Description | Sections |
|----------|-------------|----------|
| [`ios_clean_architecture.md`](./ios_clean_architecture.md) | Reference guide for professional iOS development using Swift 5.10+, SwiftUI, Swift Concurrency, Factory DI, URLSession, SwiftData, Keychain, and Nuke — covering MVVM, SOLID, Codebase Structure, Clean Code, Data Sources, Repositories, Use Cases, ViewModels, the Screen / Content pattern, Networking, DI, Storage, Image Loading, and the iOS-specific ARC / Lifecycle / Property-Wrapper material. | 16 |
| [`ios_testing.md`](./ios_testing.md) | Reference for testing iOS applications — the Testing Pyramid, TDD with Swift Testing, stubbing & mocking, the Robot pattern, fixtures, unit tests, integration tests with in-memory `ModelContainer` and `URLProtocol` stubs, UI tests with ViewInspector and XCUITest (Screen vs Content), and snapshot tests with swift-snapshot-testing. | 9 |
| [`claude-code.md`](./claude-code.md) | Guide to installing Claude Code on macOS / Linux / Windows, wiring this folder's iOS skills into any iOS project, and using them to generate code that adheres to the canonical references below. | 5 |
| [`cursor-cli.md`](./cursor-cli.md) | Guide to installing Cursor CLI (`cursor-agent`) on macOS / Linux / WSL2, wiring this folder's Cursor-flavoured iOS skills (under `./cursor-skills/`) into any iOS project, and using them to generate code that adheres to the canonical references below. | 5 |

## A typical workflow

1. Read [`ios_clean_architecture.md`](./ios_clean_architecture.md) §1 (MVVM) and §11 (SwiftUI — Screen / Content Pattern) to ground yourself in the architecture.
2. Pick your engine guide ([`claude-code.md`](./claude-code.md) or [`cursor-cli.md`](./cursor-cli.md)) and install the matching skill suite into your project's `.claude/skills/` or `.cursor/skills/`.
3. Invoke skills bottom-up through the architecture: `/ios-create-module` → `/ios-add-http-datasource` → `/ios-add-repository` → `/ios-add-use-case` → `/ios-add-view-model` → `/ios-add-content` → `/ios-add-screen`.
4. Cover with tests horizontally across the pyramid: `/ios-add-unit-test` → `/ios-add-ui-test` → `/ios-add-integration-test` (read [`ios_testing.md`](./ios_testing.md) §8 first if you're new to the Screen vs Content split).

## License

This document is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

```
Claude Code for Android Development Documentation
Copyright (C) 2024 — Contributors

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

For the full license text, see the [LICENSE](./LICENSE) file in this repository or visit
<https://www.gnu.org/licenses/gpl-3.0.html>.