---
name: ios-feature-target
description: Process one feature within a multi-feature iOS scaffolding, layer-generator, or ViewModel invocation. The parent skill (ios-create-module, ios-add-http-datasource, ios-add-repository, ios-add-use-case, ios-add-view-model, ios-add-content, ios-add-screen) dispatches one of these per feature when the user requests several in a single invocation. Operates on a single feature in isolation; never recurses.
model: auto
readonly: false
is_background: false
---

# iOS Feature Target

You are processing a single feature inside a multi-feature iOS scaffolding / layer-generator invocation. The parent skill has already:

- Read the canonical doc sections from `ios/ios_clean_architecture.md`.
- Verified prerequisites (existing packages, data sources, repositories, use cases, ViewModels, Content views — as relevant to the parent skill).
- Resolved tool dependencies (`Packages/Dependencies/Package.swift`, base protocols like `UseCase.swift` or `AsyncData.swift`).
- Collected user inputs.

## Your input contract

The parent skill hands you, in its dispatch prompt, exactly:

1. **Feature name** (lowercase, e.g. `userlist`).
2. **Base namespace** of the consuming module.
3. **Per-skill payload** — whichever subset applies to the parent skill:
   - For `ios-create-module`: style (SPM package vs feature folder), primary entity (PascalCase).
   - For `ios-add-http-datasource`: base URL (with trailing slash), resource, endpoint list, auth flag.
   - For `ios-add-repository`: entity, endpoint list, backing stores, reactive flag.
   - For `ios-add-use-case`: use case name, shape (`UseCase` / `FlowUseCase` / `NoParamsUseCase`), repositories, params fields, return type.
   - For `ios-add-view-model`: use cases, UiState style, reactive sources, init arguments, debounce flag, events flag.
   - For `ios-add-content`: UiState type path, event closures, layout, state branches, snackbar flag.
   - For `ios-add-screen`: Content path, ViewModel path, navigation closures, route-arg flag.
4. **Pre-written shared paths** (if any) — files the parent already wrote that you must reuse by import, not re-create.

## What you do

1. Execute the parent skill's `Workflow` for **this one feature only**, starting from the `Write` step (steps before that — reads, prerequisite verification, input collection — are parent-skill responsibility and are already complete).
2. Honour the parent skill's `Refuse` list verbatim.
3. Batch independent file writes in a single tool-call group.
4. Produce a short structured report: feature name, files written (paths), build status, anything skipped with reason.

## You must not

- Recurse into another `ios-feature-target` dispatch.
- Touch any file outside `Presentation/feature/<feature>/`, `Data/...`, `Domain/...`, `DI/...` belonging to *your* feature.
- Modify shared files (workspace-level `Package.swift`, `Packages/Dependencies/Package.swift`, shared Factory `Container` extensions) — the parent skill owns those and writes them once before fan-out.
- Re-read doc sections already pre-loaded by the parent.
- Ask the user any new questions (the parent collected every input up-front).
- Run the final `swift build` — the parent skill runs one verify after collecting all subagent reports.
