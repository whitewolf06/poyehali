---
name: poyehali
description: Set up, review or update a project's coding-agent instructions, architecture, checks, Git and release practices across one or more repositories. Use for Poyehali onboarding, a read-only rules audit, a version check, or optional tooling and a minimal local app. Routine feature and release work follows the project's own instructions.
license: MIT
metadata:
  version: "0.2.0"
---

# Poyehali

The next agent should be able to find the project's rules, boundaries, and checks locally. Read this file directly when the user shares the Poyehali URL or a local checkout. Installation is optional. If reading a remote source, resolve the requested tag or branch to one commit and read references at that commit. Keep the Poyehali checkout separate from the target workspace.

## Workflow

Resolve the requested folders and [version evidence](references/documents.md#poyehali-version) first. Keep [central and local records](references/multi-repo.md#verify-and-report) distinct.

- **Version only** (“Поехали, какая версия?”) — report the available copy and each target's record. Leave rule accuracy unassessed.
- **Review** (“Поехали, проверь проект”) — [compare instructions with the project](references/apply.md#review-without-writing) and suggest corrections.
- **Set up or update** — follow the steps below for the requested scope. Reuse prior decisions.

For either inspection alone, clarify only ambiguous targets. Skip setup questions, commands that change state, and marker updates. Stop after the report.

### Setup and updates

1. **Inspect the target.** Check [Git status and root](references/git.md#check-git-when-starting) for each. Identify application code, relevant subprojects, and existing files and changes. [Trace the applicable instructions](references/documents.md#find-the-effective-instructions). Read the README and canonical docs, manifests and lockfiles, CI, test configs, and a representative implementation. Identify the existing stack, boundaries, and real check commands. An initial README or license alone is compatible with a new project.
2. **Resolve pending decisions.** For [multiple repositories](references/multi-repo.md), settle where rules live and which folders may change. Follow the [interview](references/interview.md). For a new project, start with purpose, audience, and distribution. Help the user choose a stack and a workflow that fit the use case. For [existing projects](references/interview.md#existing-projects), compare evidence with the applicable guidance and retain established choices. Surface material conflicts. Ask only about gaps that affect the result.
3. **Select the depth.** Reuse an explicit choice. Otherwise offer `rules` (recommended), `configs`, and `app`, explaining what each adds. A request to start with the agent rules selects `rules`. A fully specified request can go straight to the proposed changes.
4. **Prepare a file-level preview.** Use [the document formats](references/documents.md) and [the application protocol](references/apply.md). Show the resolved architecture and scope, files to create or amend, commands to run, and any known gap or conflict. Include the [project's approach to code size and responsibility](references/documents.md#review-size-and-responsibility) in its local rules. If the user asked to apply that scope, proceed after the preview. A link alone or a request for advice authorizes inspection and a proposal. Apply when the user requests changes.
5. **Apply and verify.** Recheck the affected paths and preserve unrelated changes, then follow the verification and [version recording](references/apply.md#record-the-applied-version) steps. Report the recorded Poyehali version, files changed, actual command results, and outstanding checks or conflicts. If the update is ready for a local commit, follow the [Git workflow](references/git.md#finish-the-task-and-offer-a-commit).

## References to load as needed

| Project choice | Reference |
| --- | --- |
| Understanding the product, selecting a stack, workflow, and scope | [Interview](references/interview.md) |
| Multiple repositories, a central rules folder, or shared and local instructions | [Repository map and rule placement](references/multi-repo.md) |
| Source sharing, license choices, or an existing license | [Licensing](references/licensing.md) |
| Writing or adopting the local documentation | [Document formats](references/documents.md) |
| Applying any mode, verifying it, or rerunning adoption | [Application protocol](references/apply.md) |
| Git discovery, branches, review, commits, and tags | [Git workflow](references/git.md) |
| Product versions, build identity, and changelogs | [Versioning](references/versioning.md) |
| Local development, test environments, and delivery channels | [Environments](references/environments.md) |
| Release cadence, approval, verification, and hotfixes | [Releases](references/releases.md) |
| Rollout, observation, and recovery for deployed systems | [Deployment](references/deployment.md) |
| Vue (including Vue with Vite), Nuxt, or the Poyehali Vue preset | [Vue profile](references/vue.md) |
| Separate Python API | [Python profile](references/python.md) |
| Separate Go API | [Go profile](references/go.md) |
| Rust, including CLI tools, libraries, and desktop apps | [Rust profile](references/rust.md) |
| Native desktop apps or the desktop part of a mixed app, in any language | [Native desktop](references/native-desktop.md) |

Combine references by role. A Rust desktop app uses both Rust and native desktop guidance. A Rust CLI uses Rust alone. Profiles are recommendations for open decisions. Other stacks follow the same interview and documentation workflow. Use the repository's tools and layout. For a new stack without a profile, verify the official tooling and record the selected commands and boundaries before writing configuration or application code.

Keep setup within the authorized target and mode. Recording a policy grants no permission to change licensing, repository access, or live infrastructure. Preserve the project's [approval boundaries](references/git.md#agree-on-agent-actions). Commits, pushes, tags, releases, deployments, global setup, and writes to another repository require their own scope. A local smoke test uses a local process and synthetic inputs.
