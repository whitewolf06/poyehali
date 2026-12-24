# Product versions and build identity

Find the project's source of truth in manifests, tags, build scripts, package metadata, CI, and release history. Identify which components ship together. Keep independent release lines separate. Record where the version is set, which copies are derived, and how to check they agree. The revision of Poyehali recorded in onboarding docs is independent of all product versions.

## Choose a release scheme

Keep an established policy. For a new product with a compatibility contract, recommend [SemVer](https://semver.org/). Explain the contract to the user, such as a library API, CLI flags, or saved format. For stable versions, propose the highest impact among changes actually shipping.

| Impact since the last release on this line | Example from `1.4.0` |
| --- | --- |
| Compatible fixes only, whether one or fifty | `1.4.1` |
| Compatible functionality, including any fixes | `1.5.0` |
| Incompatible change to the public contract | `2.0.0` |

Review behavior and migration needs even when commit labels suggest a smaller change. Agree on compatibility expectations during `0.x`. For a first release, establish the initial version instead of inventing a previous tag.

Offer [CalVer](https://calver.org/) when the release period matters, sequential numbers when ordering alone matters, or a [Git-derived identifier](https://git-scm.com/docs/git-describe) for source snapshots. Explain the tradeoff that these numbers alone do not describe compatibility. Match the package registry and updater's ordering rules.

## Identify test builds

- Keep the public version stable during ordinary tasks. For a known target and a compatible version format, use a prerelease such as `1.5.0-dev.52` or `1.5.0-rc.1`. When the target is unknown, display a development label and build ID separately. SemVer ignores `+metadata` when ordering versions.
- Assign a distinct build ID at build time. Use a local counter or unique timestamp with a revision and dirty indicator for local work, and a scoped CI run ID including retries for shared builds. Parallel branches must not compete over a tracked counter. A commit alone cannot identify uncommitted changes or distinguish rebuilds. For builds without a clean revision, retain a source snapshot or digest when reproducibility matters.
- Make the build easy for a tester to report. Offer a copyable version, channel, build ID, and short revision with the [environment](environments.md) when useful. Use About in desktop apps, a diagnostics view for web, `--version` for CLIs, existing authorized diagnostics for services, or package metadata for libraries. Omit sensitive details. In rules mode document the agreed location as planned if missing.

## Write the public changelog at release time

Under the default policy, keep task history in Git, issues, and reviews. Update the public `CHANGELOG.md` only during an authorized [release](releases.md). Compare the last published revision for this product with the exact candidate. Check merged work against the actual diff, excluding reversions, duplicates, and changes outside the release. For a first release, describe the initial capabilities.

Group related commits into one user-visible outcome. Highlight fixes, breaking changes, migration steps, and known limitations where relevant. Use one dated section per published version and preserve older entries. A retry reuses the same draft. Keep a failed or pending publication distinguishable from a shipped version. Preserve an existing changelog or release notes workflow unless the user requests a change.
