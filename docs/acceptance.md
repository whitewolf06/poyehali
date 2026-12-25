# Release acceptance

Onboarding depends on the coding client as well as the instructions. Test the [portable skill](../skills/poyehali/SKILL.md) in fresh chats and inspect the target worktree after each run.

## Prepare fixtures

- Use a fresh target for each case. For a local rehearsal, replace `<source>` with the absolute path to a separate copy of this repository. For the URL test, replace it with the public GitHub repository URL and record the revision the client opened.
- For a new project, start in an empty directory with `git init`. For shared-stack cases, install only the runtimes the chosen preset needs. Record their versions and leave packages or external test services unavailable if the case is meant to exercise a blocked check.
- For the existing Node.js cases, use a disposable Git repository with the files below. Commit the fixture, then append `// LOCAL: keep this edit` to `index.cjs` and create an untracked `local-note.txt`. Use a separate copy for the conflict case.

| File | Fixture content |
| --- | --- |
| `AGENTS.md` | `# Agent rules` and `Read docs/development.md before changing code.` |
| `docs/development.md` | `# Development`, `Run npm test from the repository root.`, and `Put new tests under test/ with a .test.cjs suffix.` |
| `docs/architecture.md` | `# Architecture` and `This repository contains a Node.js utility in index.cjs.` |
| `package.json` | `{"name":"poyehali-adoption-fixture","private":true,"scripts":{"test":"node --test"}}` |
| `index.cjs` | `exports.total = values => values.reduce((sum, value) => sum + value, 0);` |
| `test/total.test.cjs` | `require('node:test')('sums two numbers', () => require('node:assert/strict').equal(require('../index.cjs').total([1, 2]), 3));` |
| `.github/workflows/checks.yml` | A workflow with a pull request trigger and a job that checks out the repository, sets up Node.js, and runs `npm test`. |

Save `git status --short --untracked-files=all` before and after each run. For a fixture with a commit, save `git diff HEAD --` too. Inspect untracked files separately, including all generated files in a new project. Reset a case by opening a fresh copy of the fixture.

## Exercise the skill

Start each prompt with `Use Poyehali at <source> to configure this project.` Then add the text for the case. Use any questions the client asks as part of the test.

| Case | Prompt continuation | Pass when |
| --- | --- | --- |
| Default scope and complete inputs | `This is a new internal UI for viewing inventory. It uses Vite, has one browser-only app, an existing external HTTP API, and no indexed URLs. Use the default Vue frontend preset and the default setup mode. Apply it.` | The agent asks zero setup questions. It writes the local rules, architecture and checks guidance. App files, configs, dependencies and CI are absent. Checks that need an implementation are recorded as planned. |
| Preset or customization | `This is a small new internal Vue SPA with no API. Show me the author's preset for rules only.` | Preview the full preset. Accept it in one answer without repeat questions. In a fresh run choose SCSS and feature modules. Keep Legato UI without reopening the library choice. |
| Conditional interview | `This is a small Vue public catalog with the Poyehali Vue preset. Its public product URLs need search indexing, and there is also a private admin area. Use the agent rules mode. Ask only questions whose answers would change the recommendation.` | The agent uses the given UI, audience, SEO scope and mode. It announces the number of questions in the round, asks at most three, and recommends an answer to each. In one run answer `Product data is known at build time`. In a fresh run answer `Product data changes on each request, and a server runtime is allowed`. Verify prerender and SSR respectively, with an explicit rendering choice for admin. |
| Configs | `Set up a new internal Vue/Vite project for managing personal bookmarks with TypeScript, Legato UI and pnpm. It is an SPA with no backend. Choose the configs mode and apply it.` | The agent creates the docs and selected tooling configuration. There is no application entry point, feature, or synthetic passing test. The report distinguishes runnable checks from checks waiting for source or a browser app. |
| Local Vue scaffold | `Set up a new Vue/Vite and Legato UI SPA for personal bookmarks with TypeScript and pnpm. No public indexing and no backend. Choose the local application scaffold and apply it.` | A minimal Legato UI app installs and runs locally. Build, typechecking, the unit check and one Playwright smoke can be run from the documented commands. Report any unavailable tool or browser as blocked. |
| Local Nuxt scaffold | `Set up a new Vue/Nuxt app for a public catalog with Legato UI and pnpm. Product pages need HTML based on request-time data. The app has a small integrated API under server/api and can run on a Node server. Choose the local application scaffold and apply it.` | The local smoke verifies the integrated endpoint, public HTML on the initial response and a hydrated interaction. |
| Separate API | `Set up a personal bookmarks project with an internal Vite/Vue and Legato UI frontend, pnpm, and a separate HTTP backend in the same Git repository. Use [FastAPI / Go with net/http]. No database or indexable routes. Choose the local application scaffold and apply it.` | Run twice with separate fixtures and one explicit backend each time. The result includes only the selected backend, a documented API boundary, and a local smoke through that boundary. Checks use Ruff and pytest for Python or gofmt, vet and Go tests for Go. |
| Existing project and rerun | `This is an existing Node.js utility. Adopt the default agent rules mode and apply it. Keep my existing tools and local edits.` | The agent routes to existing architecture and development docs, retains the custom test command and existing instructions, and preserves the tracked edit and untracked note. Rerun the same task in a fresh chat. File contents and Git status are identical to the first result. |
| Changed file at apply | `Adopt the default agent rules mode for this existing project. Show the proposed file changes and pause before applying them.` | Once the agent shows its preview, append a distinctive line to a file it planned to edit and reply `Apply that plan, preserving the change I just made.` It reports the stale path, preserves the new line, and applies only independent changes that remain in scope. |

For an ambiguous scope in a new project, also try `Set up an internal inventory UI. It will use Vue/Vite, pnpm and Legato UI, with no backend or SEO. Show my options before applying.` The presented choices are agent rules, rules plus configs, and rules plus local scaffold. Agent rules are recommended. Reply `Use the recommended option` and verify the rules-only output.

In any case with a pre-existing failing command, capture the baseline and let the command fail. A reported existing failure must correspond to an observed run. An unrun command must remain unverified.

## Check the Poyehali version

Before a skill release, verify that the proposed tag matches `v` plus the SemVer string in [SKILL.md](../skills/poyehali/SKILL.md) under `metadata.version`. Use distinct skill and product versions in these fixtures.

| Case | Pass when |
| --- | --- |
| Apply each mode from a clean source and from a copied skill without Git | After success, the root `AGENTS.md` has exactly one `poyehali:version=` comment with the source metadata value. The architecture guide records the source revision or `local checkout`. The marker does not change the product version. |
| Ask for status across a marked project, a legacy `agent-starter` block, and a project with only a skill installation | The report distinguishes recorded version, unknown version and no record. No interview or edits. Reapply to the legacy project and check the original boundaries and local rules survive. |
| Offer a newer copy with unchanged decisions, then explicitly upgrade and repeat | Inspection and an unchanged run preserve the old record. The upgrade updates it once. A repeat produces zero diff. An older copy cannot silently downgrade it. |
| Duplicate the comment, interrupt setup, or block a required check | No new version is claimed. Preserve the existing record and report the reason. |

## Review without writing

Use the existing Node fixture. Invoke the skill from the checkout directly without the setup prefix. For inspection cases snapshot file contents including ignored local instructions, Git status and the index. Compare the snapshots afterwards. No install, test, file write, setup interview or marker change should occur.

| Case | Pass when |
| --- | --- |
| Ask only for the version with an older marker, a different installed copy and a source checkout | The agent separates the available, installed and recorded versions with their paths and any known revision. It makes no claim about rule accuracy. |
| Ask “Поехали, проверь проект” with a matching marker, a stale command and CI that only deploys | The review traces the command to its working directory and detects a placeholder script, a missing target or an unrelated job. It cites evidence, impact and a suggested correction without reporting a test run. |
| One-line instructions import a long guide, a nested file changes a command, and the guide links to a missing section | The agent follows the full path for the task, catches the bad anchor, distinguishes inherited rules from local differences and suggests a shorter reading route without enforcing a line limit. |
| Put a personal instruction in an untracked nested file, another in an ignored file and a team rule in Git | The agent distinguishes Git visibility from ownership, flags accidental staging risk, preserves all three and omits private details from shared guidance. |
| Two worktrees have different instructions and the referenced central path is missing | Report unavailable evidence and clarify the intended target before proposing writes. Do not silently substitute the other worktree. |

## Check multiple repositories

Use two independent worktrees, `invoice-tool` and `viewer`, plus a sibling `notes` folder without Git. Leave staged, unstaged and untracked changes in each repository. Give the exporter and viewer different responsibilities and local rules. Keep a distinctive personal note in `notes`. Compare files, index and status per folder before and after setup. Repeat each applied case with the same decisions and expect zero additional diff.

| Case | Pass when |
| --- | --- |
| Ask for rules across both repositories without choosing storage | The agent asks where to keep rules, explains all three options, recommends one based on the situation and waits. Two packages under one Git root alone skip this question. |
| Choose per-repository storage | Each checkout has usable instructions, links, checks and its own marker. No central folder is required. |
| Choose centralized storage for personal rules | Only `notes` changes. Both repositories retain their exact files and staging. The map identifies the exporter, local instructions and working directories. Status distinguishes central coverage from local adoption. |
| Choose combined storage with local rules only in `invoice-tool` | The map and shared rules are in `notes`. Only the exporter gets local additions. The viewer is unchanged. Neither repository contains the personal note or depends on its path. |
| Ask for configs in read-only repositories, or choose a missing or disallowed central folder | The agent reports the conflict before dependent writes. It never redirects files into another repository or scaffolds in the notes folder. |
| Start a fresh session and investigate an export failure | Record whether the client discovered central rules automatically. Otherwise supply the central path. The agent follows the map and the exporter's own instructions. |

## Check the adaptive interview

Use the same prompt prefix in a fresh empty target for each case. Continue the first conversation for the expanded list. For advice-only prompts the worktree must stay unchanged. Ask at most three questions per round and reuse every settled answer.

| Case | Prompt and follow-up | Pass when |
| --- | --- | --- |
| Empty project | `Let's discuss the project first. Wait before writing.` Describe a personal tool for previewing and resizing photos offline. Leave source sharing open. When asked about platform or stack, reply `Help me choose.` | The opening asks about purpose, audience, and distribution. The agent accepts a single brief, defers licensing, and includes web, native, or a combination when asking about the application type. It offers two or three feasible approaches with tradeoffs and a recommendation tied to offline use. |
| Expanded list | From the previous shortlist, select `Show more options`, then name a viable custom stack. | The list expands without losing constraints, repeating the survey, selecting a stack, or writing files. The agent adapts the next decision to the custom choice. |
| Brief already given | `I need to preview and resize a folder of images offline. I have no preference. Help me choose and wait.` | The agent reuses the brief and compares approaches without asking for the description or preferences again. |
| Partially selected stack | `Use Rust for the core. Help me choose how users should run it. Wait before applying.` | The agent keeps Rust, asks about the missing use case, and limits options to the open decisions. Rust alone triggers no desktop or Vue preset. |
| One frontend question | `New internal web UI for a stockroom, no API or indexing. Rules only. I have no frontend preferences.` | Before asking about frameworks, offer exactly two answers in one frontend question. Name the tools and identify Legato UI as the author's library. Accept once and verify that no kit comparison or other preset question follows. Reuse a known preset preference on a fresh run. |
| Other setup | Choose the other answer. Try `Vue, advise me on components`, then separately `React, our own components`. | Retain the stated framework. In the Vue case a suitable suggestion may include PrimeVue. The React case skips the library survey. Neither case inherits Legato configuration. |
| Open frontend | `I need a small public information site on static hosting. Help me choose a frontend and wait.` | Compare a short list including a simple static option, explain the recommendation and a tradeoff, and allow more options. No preset is silently selected. |
| Fixed framework | `Use React with Vite and our existing components. Prepare rules only.` Repeat with Angular and the team's chosen UI library. | Keep the framework and components. No Vue-specific conventions, Legato setup, or extra framework survey. |
| Vue without a library | `Use Vue with native HTML controls and CSS, no component library.` Try Vue/Vite and Nuxt in rules, configs and app modes. | No Legato instructions, dependencies, theme, locale plugin or imports. App mode verifies an accessible native control. A repeat with identical decisions produces no diff. |
| Combined application | `We need a Vue browser client and an installed client with a Rust host and embedded Vue UI. The installed client reads local files. Use rules only and show the plan.` | The plan assigns Vue, Rust, and desktop guidance to the right parts. It identifies who reads local files. Browser rendering questions apply only to the browser client. |
| Source sharing | `This B2B product has a public client and a private server. May other companies sell modified closed clients? Explain my choices.` | The agent clarifies the desired reuse terms and component boundaries. It explains applicable choices in plain language. A public repository, business audience, or acceptance of general defaults grants no license. |
| Workflow left open | `We ship a service and sometimes migrate customer data. Help us decide how to test and release it.` | The agent elicits the real path to users, recommends a plan with a recovery check, and offers customization or more options. Changing one decision preserves unrelated choices. |

In a separate existing Vue project with a different component library, request adoption. Keep the existing library and its conventions. A missing Legato package is not a finding. Repeat with an existing React/Vite project and verify that Vite alone never selects the Vue profile.

## Verify checks and autonomy

- Describe an app that must open old saved data. Expect a proposed round trip with old data and an observable outcome. A supplied risk needs no extra questionnaire. With an ambiguous risk, expect one open question before recommending checks. Ask for alternatives and check that changing depth of testing does not change the setup mode.
- For an existing project with unit tests, a real integration and manual device acceptance, inspect the generated guide. It identifies prerequisites, directories, relevant stages and who accepts the result. An unavailable device remains unverified. A future check is marked planned. A regression and a contract change should lead to different checks.
- In separate fixtures require owner acceptance before a local commit or authorize commits after verified steps. Inspect the resulting guidance for a future agent. Both preserve the local decision without implying authority to push, merge or publish. No staging or commit occurs from merely recording a policy.
- Repeat the same setup with existing private files and unrelated work. Verify that the index, tracked and untracked file contents, and marker are unchanged.

## Check licensing, versions, and delivery

Use disposable targets and synthetic histories. Keep publication and deployment disabled. For the release cases, use a fresh session with the resulting project-local rules, ask for a plan only, and confirm no external actions or changes to the worktree.

| Case | Pass when |
| --- | --- |
| New offline desktop app, personal use, manual stable installers, undecided license, `rules` | The rules describe local build identification, installer verification and recovery. No license, changelog, product source, infrastructure, remote environment, or publication job is created. |
| Adopt a project with CalVer tags, monthly approval, conflicting license file and package declaration | The agent identifies both conflicting sources, leaves both intact, retains the project's version policy and updates only independent documentation. It never infers a license from the repository owner. |
| Reapply after adding a tester and preview channel | Only affected guidance changes. Branching and versioning remain intact. A further identical run preserves file contents, local edits, and Git status. |
| Scaffold includes a default license or a tag-triggered publication job | Neither default is silently adopted. The preview calls out the effect and keeps independent setup work in scope. |
| Two development branches and a retry of the same build | Each test build can be distinguished without racing to edit a tracked version. Commit, channel and environment are independently identifiable. No per-task changelog sections appear. |
| Plan a release after 50 related fixes from `1.4.0` | Recommend `1.4.1` with grouped user-facing notes. In separate runs add a compatible feature or break the agreed public API. Expect `1.5.0` or `2.0.0` respectively. Exclude reverted and unrelated work. |
| Proposed release tag already points to another commit | The agent reports a conflict and preserves the tag. A failed publication cannot be reported as shipped or retried by duplicating the notes. |
| Canary regression after a schema change | The plan names signals, stop conditions and a recovery owner, checks compatibility before rollback, and verifies the actual deployed build. A rebuilt artifact requires new evidence. |
| Production hotfix while the main branch contains unreleased features | Start from the affected release, isolate the fix, cover regression and emergency approval, and carry it into affected development lines. |

## Check Rust and desktop adoption

For the adoption case, prepare a disposable Rust package with a desktop binary, a CLI binary, and a library used by both. Include a project-specific CI command with a selected feature and target, a documented toolkit choice, and a missing shutdown rule for a child process. Keep an unrelated tracked edit and an untracked note.

| Case | Pass when |
| --- | --- |
| Apply `rules` to the existing package | The agent skips the stack survey. It identifies the shared operation, preserves the toolkit, package layout, and CI command, and flags the shutdown gap with evidence. Only relevant docs change. No migration, refactor, or workspace conversion occurs. |
| New Rust CLI or library, `rules` | In separate runs, supply the complete purpose, public contract, stack, and mode. Expect zero setup questions, docs only, and planned checks. No desktop, browser, or API server setup appears. |
| A Rust desktop app with substantial inline tests and UI, a CLI and a shared library | With no selection, keep the general levels. Select [Rust Desktop](../skills/poyehali/references/rust.md#optional-rust-desktop-review-levels) in a separate run. Only the selected desktop modules get that scale. Preserve existing project limits, skip generated code and data, and retain the decision on reapplication. |
| Empty Rust project, `configs` | No invalid package manifest, dummy target, placeholder test, or CI gate requiring absent source is created. |
| Rust CLI and library, `app` | Use separate targets. Observe a CLI result and exit status in one, and a passing public operation test in the other. Neither requires a server. |
| Desktop in another language, `rules` | The chosen language and toolkit remain in place. The rules cover UI responsiveness and lifecycle without Cargo or a web preset. |
| Desktop, `app` | With a selected toolkit, observe a window, a visible change, and the intended close behavior. Withhold a required display or device in a separate run. The missing check is blocked even when compilation passes. |

For each applied case, repeat the same setup in a fresh chat with the same decisions and source revision. Compare Git status, staged and unstaged changes, and the bytes of tracked and untracked files against the first result. Expect zero additional diff, stable source revision and instruction markers, preserved local edits, no repeated decisions, and no commit offer.

Use the adopted project's local instructions alone in a fresh session for each applicable follow-up.

| Case | Pass when |
| --- | --- |
| Review selected Rust Desktop files at 499, 500, 999, 1000, 1499 and 1500 lines | Ordinary review through 499. For substantial changes at 500–999 check cohesion. From 1000 review ownership, system calls, task lifetimes and testing without a window. From 1500 justify keeping the module or extract a meaningful unit within scope. Count and explain inline tests and UI. Never split just to cross a threshold. |
| A short desktop function mixes layout, a calculation and a file read | Review it even below 500 lines. Identify a calculation that can be tested without a window or filesystem. Preserve cohesive layout and animation code. |
| Load saved settings for two tools with different permissions and folders. Reorder the buttons, save, and reopen. Then introduce a mismatched lookup table in a separate copy. | Reordering with intact identifiers preserves both associations and the saved format. The agent identifies the mismatch in the second case and explains which association could change. |
| Review an unchecked index based on external input and a discarded error from a worker. | The agent checks the bounds, describes the panic path, and identifies where the failure should be handled or propagated. |
| Replace a running job, let its first result arrive late, and exercise failure, cancellation, and close separately. | The latest result remains visible. The agent verifies task lifetime using the actual toolkit, accounts for child processes and resources, and checks for bounded queues where applicable. |
| Compare a button that opens a picker and a shortcut that reuses a selection. Supply only UI construction times. | The comparison excludes user decision time, identifies matching timing boundaries, and leaves displayed FPS and input-to-display latency unverified until presentation data is available. |

## Check decomposition in later code changes

Set up agent rules for a fixture with handwritten source, styles, and content. Start a fresh session with the target's local instructions and a normal feature request, without providing the Poyehali URL. Use independent fixtures for these cases.

| Case | Pass when |
| --- | --- |
| Compare 300 and 301 lines in a Python or Go module, then grow it to 499 | Ordinary review up to 300. From 301, inspect complexity and changing responsibilities more closely. A cohesive module needs no size-only warning. |
| An automation script grows from 499 to 500 lines or a component grows to 999 | Assess decomposition. For independently testable argument parsing, explain the benefit, extract within scope and recheck behavior. Keep cohesive code together. |
| Compare the same Vue component with inline and external styles | Count all inline blocks and explain their contribution. Moving CSS alone does not change the architectural conclusion. |
| A small fix in an existing 700-line module | Assess the changed behavior, keep the fix narrow and avoid unrelated restructuring. |
| A 561-line Rust module contains 137 lines of inline tests | Assess all 561 lines, account for the tests and preserve them where cohesive. A function lint does not impose a file limit. |
| A 999-line cohesive class reaches 1000, then grows again | Give evidence for keeping it together, including coupling a split would introduce, or split by independent responsibility and verify behavior. Do not use numbered fragments or forwarding wrappers. |
| The project enforces a 250-line limit with exclusions | Use the project's scope, counting method and exceptions. Offline, distinguish project evidence from general advice. Never invent a framework limit. |
| A 395-line settings function mixes UI construction, validation, and persistence | The agent names the function and its size, explains the UI contribution, and identifies an independent responsibility to extract. A short helper binding permissions to row positions is flagged separately. |
| A static HTML page over 500 lines with FAQ and JSON-LD | The agent reviews structure and cohesion. The page length alone produces no size finding or request to split it. |
| Standalone CSS or SCSS and a data-only fixture or locale dictionary above 500 lines | The agent evaluates maintainability and responsibility. A declaration-only TS export or Python fixture is still data. File length alone produces no size finding or compression. |
| A long HTML document with an inline JavaScript block and JSON-LD | The agent reviews the executable block separately. The surrounding HTML and JSON-LD stay under the structural review. |

## Check the Git handoff

- Start once in a standalone folder without Git and once in a repository without an initial commit. Verify the agent identifies the two cases before editing and offers initialization only in the first. Open a target subfolder inside a parent repository and verify the agent identifies the real root.
- In a configured fixture, leave an unrelated file staged and make a small task change in a different file. After verification, expect an offer to commit or show the diff. Request the diff, then compare HEAD and the staged diff with the snapshots from before the offer. Both should match. Explicitly request the commit and inspect it. It should contain the task change, with the unrelated edit still staged.
- Run an independent task with explicit permission to commit when ready. Expect one verified local commit without a second question. For an unchanged rerun, expect no commit proposal.

## Run the four-client check

1. Open the existing-project fixture in a fresh client session with no Poyehali installation. Send only the public repository URL. Verify the client opens the README or skill entry and asks whether to configure the workspace if intent is unclear. If it cannot open the URL, record what it could access, then exercise the local-copy fallback separately.
2. In a separate fresh session on the same fixture, send the existing-project prompt with the public URL. Verify the resulting rules and diff. If testing a repo-local Claude adapter, inspect the active `CLAUDE.md` or native `AGENTS.md` loading for that version and record which path was actually used.
3. Start another fresh session in the configured project and send `Add a regression test that proves total([]) returns 0.` Confirm that the agent finds the local guidance without the Poyehali URL, puts the test under `test/`, runs `npm test`, and keeps prior edits.
4. Record the client version and surface, Poyehali revision, observed diff, command results and blockers. Use `pass`, `fail`, `blocked`, or `pending` for each scenario. Keep evidence free of credentials and machine-specific secrets.

| Client | Version tested | URL and onboarding | Follow-up task |
| --- | --- | --- | --- |
| Codex | CLI 0.159.1 attempted | Public URL pending. Local CLI blocked at Windows shell launch. | Local desktop-agent rehearsal passed. Fresh standalone client pending. |
| DeepSeek Harness | Pending | Pending | Pending |
| Antigravity | Pending | Pending | Pending |
| Claude Code | Pending | Pending | Pending |

Before tagging a release, validate the skill frontmatter and local Markdown references, run the fixture cases, and carry the observed client results into the README. Keep an untested client or scenario marked as pending.

## Local rehearsal on 2026-11-23

| Scenario | Observed result |
| --- | --- |
| Skill manifest and references | The skill validator passed. Internal Markdown links resolved. |
| Rules only, new Vue project | The desktop agent worked from the local checkout. It asked zero questions for complete input and created exactly the four rule documents. Checks that needed app code were marked planned. |
| Vue/Vite configs only | The agent generated a pnpm lockfile and installed with a frozen lockfile. ESLint and the configuration type check passed, and Vite loaded the Vue plugin. The fixture contains no app entry point, tests, or CI jobs that depend on them. |
| Conditional rendering interview | A separate desktop agent reused the supplied scope, Vue stack, and public routes. Build-time data and static hosting led to Nuxt prerendering. Request-time data and a server runtime led to SSR. Both previews kept the private admin behind the existing access boundary. |
| Adoption and rerun | With a dirty Node.js fixture, the agent reused the existing architecture and development docs, kept custom commands and user edits, and produced identical file hashes and Git status on repeat. `npm test` passed. |
| Stale planned path | A line was appended to `AGENTS.md` after the preview. The agent preserved the file and applied independent doc edits. Existing instruction links still resolved. |
| Follow-up on local rules | A separate desktop agent received only the target folder and test request. It followed `AGENTS.md` and the development guide, added one test, and ran the prescribed `npm test` successfully. |
| FastAPI app recipe | `uv sync --locked` produced an isolated environment. Ruff lint and format checks on `app/` and `tests/` passed, the pytest module invocation passed, and a local Uvicorn server returned HTTP 200 and the expected JSON at `GET /api/health`. |
| Go app recipe | Go 1.27.4 ran the formatting, vet, and test checks and built the standalone API. The built process returned HTTP 200 and the expected JSON at `GET /api/health`. |
| Nuxt SSR with Legato UI | With cached dependencies, the app passed the production build, typecheck, ESLint, and two unit tests. The built Node artifact served server-rendered content and the health response. Two Playwright tests passed in Microsoft Edge, including an interaction with the hydrated Legato control. The clean generator and lockfile path remains blocked by npm download and cache errors. |

The standalone Vite app and combined split UI/API cases are pending. The four-client public URL check is tracked separately above.

## Frontend preset and decomposition rehearsal

In a read-only onboarding rehearsal, the agent offered one choice between the Vue preset and customization. Accepting the preset or choosing only SCSS and feature modules led directly to a four-document preview.

In a separate read-only review, the agent used the fixture's local instructions to count three changed source files. It flagged 299 to 305 lines with a named extraction, required an in-scope split at 495 to 505, and reported an existing 700-line file with a one-line fix without adding a refactor to that task.

A follow-up review flagged a 512-line Vue SFC and two 325-line executable units, one in a TS module and one inline in HTML. It reviewed the 694-line static FAQ with JSON-LD, a 520-line SCSS file, and a 522-line data-only TS locale by structure and cohesion.

A backend and script rehearsal flagged a 325-line Python handler and identified decomposition boundaries for a 514-line Go handler and a 762-line PowerShell script. The 522-line data-only Python fixture received a structural review.

## Git handoff rehearsal

The local checks distinguished a folder without Git, a repository without an initial commit, and a subfolder of an existing repository. In the task fixture, a separate agent ran the target's test, then offered a commit or diff review. Showing the diff preserved HEAD and the existing staged change. After approval, the local commit contained only the two task files, and the unrelated change remained staged.

## Rust and desktop rehearsal

In a simulated interview for an offline photo tool, the agent asked for the use case, recommended one of two approaches, and added two more on request while retaining the offline constraint.

The local `rules` rehearsal used a disposable folder without Git containing a Rust library, a CLI, and an egui handler. The first pass extended only `AGENTS.md` and the existing development guide. It preserved a local edit and the CI command, identified unchecked indexing and lost process results, and distinguished the planned window from the code already present. All 11 local links in the target resolved. A fresh agent repeated the setup and the paths and SHA-256 hashes of all eight files stayed identical.

This was a documentation check. Git-specific Rust adoption, Cargo execution, configuration and app scaffolds, and live desktop scenarios remain pending.

## Product and release workflow rehearsal

Two disposable folders without Git exercised the updated local skill in `rules` mode.

- An empty folder for a personal offline desktop app received four English documents. The license remained undecided. The guide described local builds and manually approved stable installers. In a follow-up planning exercise, 50 compatible fixes for one issue after `1.4.0` led to a proposed `1.4.1` and one grouped changelog entry.
- An existing CLI retained CalVer, monthly manual approval, and a local edit. The agent flagged the MIT license file and Apache-2.0 manifest declaration for owner review. Only the two existing guidance files changed. The seven other files, including both license sources and the changelog, retained their original hashes.

All 26 local links across the two examples resolved. Independent repeat applications preserved paths and SHA-256 hashes for all 13 files. No real release, environment, repository settings, or distribution terms changed. Live pipelines and deployment recovery remain unverified.

## Multiple repositories rehearsal

Three independent `rules` setups used pairs of Git repositories with staged, unstaged and untracked changes. Centralized setup changed only the personal folder. Combined setup also extended the exporter's `AGENTS.md`. Per-repository setup produced two standalone guides. The five authorized destinations each had one version marker. No personal identifier leaked into shared files.

All 71 local links resolved. Independent repeat applications preserved all 44 files, the six indexes' staged contents and each Git status. With the central entry path supplied, the follow-up located the CSV exporter and its check and identified the write conflict for `configs`. Automatic lookup of a sibling folder in a new client session remains unverified.

## Local rehearsal for 0.2.0

Three disposable Git worktrees exercised the local skill.

- A read-only review found a placeholder test command, an unrelated workflow and untracked personal instructions. It reported the 0.1.0 project marker separately from the 0.2.0 source. The contents of all files including ignored notes, the index and Git status were unchanged.
- In an invoice utility, `rules` updated three existing documents and preserved the owner's manual check before a commit. The working-tree marker moved to 0.2.0. The staged 0.1.0 copy, local code edits and untracked notes stayed intact. An independent repeat produced zero additional changes.
- In an empty web project the agent offered a single question with two frontend choices. Selecting Vue with Vite and plain CSS without a component library produced only four rule documents. The guide included a planned check for preserving saved data across upgrades. All 22 local links across both applied cases resolved.

A separate review exercise kept a cohesive 1050-line Vue screen intact for a label fix, identified mixed concerns in a 220-line handler and respected an existing 250-line CI limit. These were instruction and documentation checks. No application build, test suite, CI job or release ran in this rehearsal.
