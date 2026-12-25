# Project documents

Use the discovery and version guidance during inspection. Write documents only after resolving scope, stack and setup mode. Write in the language already used by the project's engineering docs, or the language of the onboarding request for a new project. Keep the rules specific enough that an agent can follow them in a new session using only the target checkout.

## Find the effective instructions

Start at the actual workspace entry point. Trace the root and path-specific instructions for the affected files, including redirects, client adapters and any agreed [central map](multi-repo.md#make-the-next-task-work). Follow explicit references within scope. Flag cycles, outdated links, inconsistent copies and missing destinations. Check exact filename case. Only claim automatic loading when verified for this client.

For each relevant instruction file, distinguish team policy from personal preferences and machine constraints. Within a Git worktree, check tracked paths with `git ls-files --stage -- <path>`, status for staged and untracked files, and `git check-ignore -v -- <path>` for ignored ones. Git visibility alone does not determine ownership. Warn when private notes could be staged or are already tracked, without disclosing their contents. Keep personal details out of shared files. Do not move, untrack, delete or change ignore rules as a side effect. Where ownership matters and is unclear, resolve it before writing.

## Choose the canonical files

For [multiple repositories](multi-repo.md), apply these paths and markers only in the chosen rules folders. Reference existing project guides from the central folder by repository label and path. Keep private paths and notes out of shared repositories.

| Subject | Default path for a new project | Look for in an existing project |
| --- | --- | --- |
| Agent instructions and reading order | `AGENTS.md` | Root and scoped agent instructions |
| Responsibilities and architecture decisions | `docs/architecture.md` | Architecture overview, module map, or active decision records |
| Implementation conventions | `docs/coding-standards.md` | Development guide, contributing guide, or stack-specific rules |
| Commands, acceptance criteria, and Git workflow | `docs/quality.md` | Test guide, contributor guide, or CI documentation |
| Build identity, release and recovery when applicable | A section of `docs/quality.md` | Release guide, operations runbook, or relevant sections of an existing guide |

Keep an existing document as the canonical source when it already serves the purpose. One existing guide may cover several subjects. Link directly to its relevant sections and add missing information there. Use the default path when the subject has no suitable home and the path is available. Change only the sections relevant to the agreed scope.

Use repository-relative links to real files and headings. Record facts from the repository as current. In an empty repository, record agreed architecture as planned and label proposed paths and commands accordingly. Omit unused headings, sample text, and placeholder paths from generated files. When an unresolved decision affects how agents should work, record the open question and what it blocks.

## Agent instructions

In an existing `AGENTS.md`, put Poyehali's additions in a single section bounded by `<!-- poyehali:start -->` and `<!-- poyehali:end -->` on separate lines. An existing pair of `<!-- agent-starter:start -->` and `<!-- agent-starter:end -->` marks the same section. Reuse that pair in place when present. Treat mixed or duplicated pairs as a conflict. Preserve instructions outside the section and omit rules already covered elsewhere in the file. In a new project put the section under a single `# Agent instructions` heading.

Use the root as a short entry point. Test it against an ordinary task. Can the agent locate the affected area, choose the right check and see where approval is needed without reading an entire release guide? Link to the owning section with a trigger for reading it. Count required reading through imports and redirects when looking for duplication. Keep useful project rules regardless of line count. Propose removals separately. The example assumes the default paths.

```markdown
<!-- poyehali:start -->
<!-- poyehali:version={version} -->
## Working in this project

- Read scoped instructions for the paths you edit. Consult [architecture](docs/architecture.md) when changing a boundary.
- Keep changes within the requested feature and preserve unrelated work. Agree changes to shared interfaces, ownership, or the requested scope before implementing them.
- Review changed code for independent responsibilities and follow the [project's size rules](docs/coding-standards.md).
- Choose [checks](docs/quality.md) for the behavior at risk. Report what ran, the outcome, and what still needs verification.
- Check Git status before editing. Follow [local approval rules](docs/quality.md#git-workflow) before staging, committing or publishing.
<!-- poyehali:end -->
```

Add one or two essential project-specific rules when an agent needs them on every task. Keep details and examples in the owning document. A scoped `AGENTS.md` makes sense when a service or package has a distinct owner, constraints, or check commands. Link it from the root when needed for discovery. In the scoped file, name its directory and add only the relevant differences, using links relative to that file. Check how the selected client loads nested instructions and have the root direct agents to read them before editing when needed.

For Claude Code, leave a working instruction setup in place. When the selected client needs an adapter and a root `CLAUDE.md` is absent, create it with `@AGENTS.md` as its only line. If a committed Claude instructions file is already used, add the appropriate relative `@` import only if it does not already load the same rules. Preserve the file's existing guidance and surface incompatible instructions before adding an import. Treat user-local configuration as read-only. [Claude Code imports](https://code.claude.com/docs/en/memory#import-additional-files)

### Poyehali version

Place one version comment on the line after the opening marker in the target root's `AGENTS.md`. Replace `{version}` with the exact SemVer string from `metadata.version` in the [skill being applied](../SKILL.md). Keep the existing boundary lines, including legacy pairs. If the rules already live elsewhere, the block can contain just the comment. Do not duplicate it in adapters or nested instructions.

When the comment is absent, an existing block or an explicit Poyehali source record in the architecture guide indicates earlier adoption with an unknown skill version. Report any known revision separately. Without evidence, report “no record found”. An installed skill alone says nothing about adoption. Treat duplicate, misplaced or malformed version comments as conflicts.

Report the target path, last recorded application, known source revision and the version of the copy being used. Identify a working-tree marker as local when it differs from the index or committed version. Do not stage it. If a separate installation is relevant and accessible, identify its path and metadata separately. Keep “no record found” distinct from an unknown version or an invalid record. A commit ID, installed copy or product version cannot fill a missing marker. Compare valid versions by SemVer precedence. A newer copy does not prove that rules are stale, and a matching version does not prove they still fit. Only [record a version after verification](apply.md#record-the-applied-version).

## Architecture

Use the following headings where the corresponding decisions apply.

- **Purpose and scope** — State the outcome, audience, and intended distribution in plain language. Name important external dependencies or existing interfaces. Link to confirmed [license terms](licensing.md) when relevant. Capture an unresolved rights question only where it affects distribution.
- **Current or planned shape** — Record the selected stack, layout, entry points, and roles of UI, state, application or domain code, and I/O where applicable. Record why shared state needs a store when one is chosen. For browser pages, name the routes that need indexing and their rendering mode. For combined applications, distinguish repository layout from runtime boundaries.
- **Module and data boundaries** — List the main components with their responsibilities, allowed dependencies, shared interfaces, and data owners. For split projects, spell out which side owns API validation and which side consumes the contract. Name the code directories only when known or explicitly planned.
- **Decisions** — Record choices and why they matter. Link to any existing decision records. Mark each relevant planned decision or undecided boundary explicitly. Record the Poyehali source tag or commit alongside the decisions. Use `local checkout` for a copied skill with unknown revision or uncommitted source changes. Follow the [same update rules as the version marker](apply.md#record-the-applied-version).

## Coding standards

Include rules an agent can apply to a concrete edit. Choose the sections and rules that match the actual stack. Point to existing representative code, conventions, and tool configuration where available.

- **Location and ownership** — Explain where a route, reusable UI component, state transition, request handler, or persistence change belongs. Name the established interface used to cross a module boundary.
- **Change conventions** — Cover typing and validation at boundaries, error handling, dependency additions, and behavior changes. Record the lint preset, styling approach, and any stack-specific expectations such as accessible UI states, SSR-safe code, isolated domain logic, or migrations.
- **Interfaces and compatibility** — State how API or data contract changes get versioned, tested, or agreed when the project has that contract. Keep executable commands in the quality guide, linking to it from here as needed.

Use the selected stack references as a starting point and preserve verified local conventions. Where the project is still planned, express selected decisions as rules for the first implementation and avoid invented examples of existing code.

### Review size and responsibility

Keep a short reminder in `AGENTS.md` and the actual criteria in the coding standards. Preserve project limits, their scope, counting method, exceptions and enforcement. Check lint and CI configuration against the written policy. Surface conflicts instead of quietly relaxing a limit.

During setup or review, inspect comparable files in the chosen stack. For unfamiliar or contested practices, check first-party guidance for the relevant version when available. Record a useful source alongside a decision. Offline, rely on local examples and label uncertain advice. Reuse this decision during normal edits. Distinguish a limit on functions, methods or statements from a limit on a whole file.

**What to measure.** For changed handwritten code and UI components, compare physical lines before and after, including blanks and comments. Include backend modules, workers, CLIs and scripts. Note the name and size of a substantial function or class when it drives a finding. Skip generated, vendor, bundle and lock files. Apply a project's own counting method separately when needed.

- Count a Vue single-file component as a whole and explain the share of template, logic and styles when relevant. Likewise, account for inline Rust tests or declarative UI without subtracting them. Keep related parts together when they change together.
- Review static HTML, standalone CSS or SCSS, dictionaries, locales and data-only fixtures by structure and cohesion outside the numeric levels, regardless of extension. Inspect embedded executable blocks separately. JSON-LD is data.

**Default review levels.** Use these only where the project has no applicable rule. They guide judgment and do not create a CI gate. A project may select the [Rust Desktop alternative](rust.md#optional-rust-desktop-review-levels) for its Rust desktop modules. Apply only one scale per file.

| Physical lines | Review |
| --- | --- |
| Up to 300 | Review correctness and responsibilities as usual. |
| 301–499 | Look more closely at growth, branching and unrelated changes. Report concrete concerns only. |
| 500–999 | Explicitly assess whether a split would improve maintenance or testing. For new or substantially expanded code, briefly explain the decision. |
| 1000+ | Perform the same assessment. To keep the unit intact, give a concrete reason why the parts belong together and what a split would cost. For a narrow fix, distinguish existing debt and identify any follow-up separately. |

**What to change.** Give each module, component, class and function a clear responsibility. At any size, look for independent reasons to change, especially mixed rendering, orchestration, domain rules and I/O. Flag correctness problems even in a short helper. Name the boundary and benefit before extracting anything. A local function may suffice. Split where it helps and fits the task, then recheck size and behavior. Otherwise keep cohesive code intact or identify the refactor that needs separate scope. Preserve readable formatting. Never compress code, create numbered fragments or wrappers, or relocate tests and styles solely to hit a number.

## Quality guide

Organize checks by the behavior at risk. For each relevant stage (during an edit, before commit, before review, before release), name the smallest meaningful checks and when to expand them. Reuse the project's test or contribution guide. For the manual completion check, link to the project's own [size and responsibility rules](#review-size-and-responsibility) using a target-local path.

- For a bug, reproduce it when feasible, repeat the same check after the fix and add a regression test when useful. For a contract change, verify both producer and consumer. Cover migrations, rendering or devices where relevant.
- Separate isolated tests, integration with real dependencies, critical user journeys, manual acceptance and profiling. State expected outcomes and who confirms any manual step. Respect resource limits and external access requirements. A passing build alone cannot establish usability or acceptance.
- Check scripts, underlying test targets and CI job steps, including their working directories. A placeholder script, empty suite or deploy-only workflow is insufficient evidence. Record exact commands, prerequisites and applicable CI jobs. Keep checks proportionate to risk. Avoid imposing full runs after every edit, arbitrary coverage targets or mandatory TDD.

Use this form for each applicable check.

```markdown
| Behavior and expected result | Command or manual steps, location and prerequisites | Availability | When required and where it runs |
| --- | --- | --- | --- |
```

- `existing` — A check already had the required command, configuration and test surface or a defined manual procedure.
- `configured` — This setup made the check runnable through the listed command or procedure. Name any known tool or runtime prerequisites.
- `planned` — A required setup, test surface, or implementation is still missing. Name what is missing and label any suggested command as planned.

Availability describes the project. Execution results belong in the setup report as `passed`, `failed`, `blocked`, or `not run`, supported by commands actually attempted and the relevant output. Preserve existing failing checks and report them separately from any regression caused by setup. Keep transient logs and run results out of the standing rules.

### Git workflow

Write the project-specific [Git workflow](git.md) into the local quality or contributor guide and link to it from `AGENTS.md`. Record the [agreed permissions](git.md#agree-on-agent-actions), including the point of human acceptance. Preserve established rules. For the default workflow, persist the initial worktree check, the choice to commit or review the diff, explicit approval after review, and the exception for a task that already includes commit authorization. Record selective staging, the message format, and separate authorization for push. The local rules must be usable without reading Poyehali again.

Include the chosen integration branch, review requirements, and release tag convention where applicable. State which actions can trigger automation and which require separate authorization.

### Builds and releases

Keep a short procedure in the existing guide. Use `docs/release.md` when the process needs a dedicated runbook and no existing document serves that purpose. Link the chosen section from the local reading order. Include only applicable decisions.

- **Identification** — Record the [version source](versioning.md), how to select the next version, how to identify a development build and its revision, and where testers can find that information.
- **Delivery** — Describe local use, selected [environments and channels](environments.md), the [release cycle](releases.md), approval owner, checks, and when to update the public changelog. Distinguish routine development from publishing a version.
- **Recovery** — Give the chosen [rollout](deployment.md), success and stop criteria, verification after delivery, and recovery or hotfix steps. Link real workflows and commands where known. Mark prerequisites still needed.

Write the selected procedure in the target's own terms. Omit unused options, team-size labels, live build numbers, and guessed infrastructure. Keep the product version distinct from the onboarding source revision.

## Maintain the rules

When a later change affects a boundary, convention, or check, update its canonical document in the same change. Update the links in `AGENTS.md` when relevant routes move. Convert planned instructions to current after the capability exists and its command has been verified. Reuse verified decisions and inspect the existing managed section before proposing any new edits.
