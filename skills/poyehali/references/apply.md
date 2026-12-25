# Apply Poyehali

## Review without writing

Use this path on request, including after changes to the stack or delivery process. During setup reuse relevant findings. Do not schedule reviews or require the skill for everyday work.

1. Confirm the actual checkout, branch and [read-only Git status](git.md#check-git-when-starting) of each target. Flag unavailable folders and different copies of the same project. Never silently substitute a sibling checkout.
2. [Trace the instructions](documents.md#find-the-effective-instructions) for a representative task. Follow relevant links, anchors and imports. Check for conflicting scopes, duplicate guidance, stale paths and private notes exposed to Git.
3. Compare documented responsibilities, tools, [checks](documents.md#quality-guide) and [permissions](git.md#agree-on-agent-actions) with representative code, manifests, test files and CI jobs. Follow command wrappers to their actual working directories. Distinguish placeholders and future plans from broken instructions. Treat local variations as valid when they meet the need.
4. Report the [version evidence](documents.md#poyehali-version) separately from how well the rules fit. For each material gap cite a path or setting, consequence and smallest proposed correction. Note what is sound and what could not be verified. If everything fits, say so briefly.

Inspect files and metadata only. Do not run project scripts, tests, generators or installs, edit files, initialize Git, stage changes, or stamp a version. Show proposed edits in chat if requested. Only an explicit request to apply changes starts the write workflow.

## Prepare and preview

- Render the result for the decisions already made. Name the target, mode, and each intended create or edit. List the checks you can actually run and any prerequisites. Mention the Git workflow the target will use. Mark already-satisfied items as unchanged and omit them from the writes.
- Find the project-owned document serving each purpose in [the document formats](documents.md). In an existing `AGENTS.md`, add or amend at most one section using the markers defined there. Keep existing content and ordering outside it. When the agreed update adds a new review requirement, include it in the existing local guidance. Keep an already complete file byte-for-byte.
- Treat an existing managed section as project content. Preserve additions and update only text affected by a resolved decision. When upgrading, summarize the relevant changes since the recorded version using available release notes or source evidence. If history is unknown, compare with the actual rules instead. Preview any [version marker](documents.md#poyehali-version) change, including a first stamp on older rules. Avoid timestamps, generated progress logs, and formatting churn.
- For [multiple repositories](multi-repo.md), preview reads, writes and checks by folder. Apply the chosen placement to every document, adapter and version record. A read-only repository can supply evidence without receiving files.

## Separate setup from publication

- Include only the chosen practices in the preview. Show the proposed location of the release instructions when relevant. Identify which parts are documented, which will be configured, and which already work. Treat each extension independently on a rerun.
- A setup mode does not authorize a license grant, visibility change, live environment, repository protection change, secret, version bump, public changelog entry, release tag, publication, or deployment. For explicitly requested license additions follow the [licensing decision](licensing.md#record-the-decision). Inspect generated licenses, metadata, publish scripts, and workflow triggers before adopting any scaffold.
- In `rules`, describe the selected workflow and checks using existing evidence. In `configs`, limit tooling and CI edits to agreed steps. Check what runs on branch, tag, and release events. In `app`, keep any agreed version display local and derived from the selected version source. Leave release automation and external actions outside all three defaults.

## Write safely

1. Keep the exact contents or a digest of each file when preparing the preview. For a new file, record that the path was absent.
2. Before writing, compare the targeted file to that baseline and confirm the path is still inside the intended project. Use the editor's matching-content or patch-context support where available. Recheck absence before creation and use exclusive creation when supported. Preserve newline style and encoding for edits.
3. Treat an unexpected change, path collision, ambiguous marker pair, or irreconcilable instruction as a conflict. Keep the current contents. Continue independent changes only, and list the blocked paths and consequences. If an operation affects one file that is necessary for a coherent group of changes, skip the dependent group too.
4. Make the smallest edit. Use existing configuration, scripts, and CI jobs where applicable. Review the resulting diff, including new files, against the preview and the original dirty state. Verify internal links resolve. For a rerun, compare the working tree before and after the invocation, including untracked files and their contents. Existing dirt is compatible with a zero-diff rerun.

## Tooling and validation by mode

- **Rules.** Modify documentation and agreed instruction adapters. Verify the routes to project docs, verify references to existing commands against their manifests or CI, and label future checks `planned`. Document the relevant check for each kind of normal task.
- **Configs.** Prefer check-only lint, format, and type-check commands. Keep the existing package manager and unrelated dependency ranges. Update or create the lockfile through that manager for approved dependency changes. In a new project with no source or test target, configure only tooling that can be validated as configuration, record dependent gates as planned, and skip activating jobs that would fail or pass without doing meaningful work. When code and tests exist, link applicable CI checks to the same commands a developer can run locally.
- **App.** For a new app, use the selected profile or official tooling. If a generator requires an empty directory, generate separately and review the files before merging them into the target. Keep sample behavior small and deterministic. Verify a public library call, CLI output and exit status, or a visible desktop action for those targets. For an HTTP API, verify the response over HTTP. Where the UI calls the API, verify the request and user-visible result together. For SSR, verify initial HTML and hydration. Record the actual checks with their status.

When a prerequisite is missing, preserve valid independent work. Record a check that needs further project setup as `planned` in the quality guide, and use `blocked` in the execution report when a missing prerequisite prevents required verification. Run checks in the relevant package directory and isolate test inputs from production. Report local runs, CI runs, and any future deployment validation as distinct evidence.

## Record the applied version

- In all three modes, record the version after successfully applying and verifying the agreed setup. On first adoption or a verified reapplication to unversioned rules, stamp the version just used. Never infer a historical version from the current installation, target Git history, or product version.
- Preserve an existing marker and its source revision on a no-op, even if the available copy changed. A missing marker alone never authorizes an upgrade. Update them together for an explicit upgrade or an accepted substantive update. If the project records a newer version, flag it before applying and require an explicit downgrade decision.
- Leave the previous record intact on a preview, partial application, or failed or blocked required check. If the skill version is missing or invalid, report it and skip stamping. Recheck the affected files before recording, then verify the final diff and a single matching marker.
