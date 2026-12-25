# Multiple repositories

Use this when one project spans repositories or the user names a separate rules folder. Work within the folders the user put in scope. Check each [Git root and worktree](git.md#check-git-when-starting), including the proposed rules folder. Several paths in one worktree can be a monorepo. A list of open folders alone establishes neither project membership nor write access. Clarify ambiguous membership before inspecting unrelated code.

[Trace existing rules and Git visibility](documents.md#find-the-effective-instructions) in each scoped checkout and the central folder. Verify the map against actual paths and worktrees. Highlight a personal file exposed to staging even if a central copy already exists. Preserve team and nested rules. For a review, describe current placement and stop before requesting a new choice.

## Choose where rules live

If placement is open, ask in the user's language and wait for the choice before writing. Recommend the option that fits how people work. Accept a description in the user's own words.

> Where should I keep the rules for these repositories? I recommend one central folder because your notes are private and the repositories are shared.
>
> 1. **Per repository** — Each repository carries its own instructions and checks. Good for independent checkouts. Common rules can drift.
> 2. **Centralized** — One folder holds the instructions, repository map and checks. Good for personal guidance across shared projects. A new session may need an explicit starting path.
> 3. **Combined** — One folder holds shared guidance. Selected repositories carry their own specific rules. Good when teams also need local instructions. Decide which guidance belongs in each place.

For central or combined storage, resolve the exact central path. For per-repository or combined storage, identify which repositories may receive local rules. Reuse a clear prior decision. Verify the resolved paths, including symlinks. If the folder is unavailable, inside a read-only repository or outside the permitted scope, explain the conflict. Confirm a new destination or the creation of a missing folder unless already requested. Never fall back to writing into another repository.

## Apply the choice

- **Per repository.** Use the [document formats](documents.md) independently in each approved root. Make the rules usable from that checkout alone. Avoid creating a workspace folder just for this mode.
- **Centralized.** Put all setup documents, adapters and the version marker in the central folder. Keep the repositories read-only during setup, including their existing guides, Git configuration, ignore files and untracked files. Avoid commands that write caches or generated files there. A plain folder can hold the rules without Git.
- **Combined.** Keep the shared procedures and map centrally. Add only approved local differences and essential standalone instructions in each selected repository. Leave other repositories untouched. Never make a shared checkout depend on access to a private folder.

Keep `rules`, `configs` and `app` separate from placement. If tooling or an app would require writing to a read-only location, explain the conflict and resolve that scope first. Do not scaffold inside the notes folder as a workaround. Changing placement does not authorize moving or removing existing rules.

## Make the next task work

In the central `AGENTS.md`, record the placement, link the map in the architecture guide and explain how to choose a repository. Map each logical name to its workspace location, responsibility, relevant dependencies, local instructions, and checks with working directories. Prefer relative paths or stable folder names. Mark unavailable evidence as unverified. Keep checks in the quality guide when the map links there.

For a later task, match the affected behavior to the map, confirm the actual Git root, and read its applicable local instructions before editing. Repository rules take precedence over central preferences. Clarify ambiguous targets and report any conflict. Recheck the task's authorization separately for every repository.

Give the user a short prompt for a fresh session, for example “Read `workspace-notes/AGENTS.md`, identify the service responsible for invoice exports, then investigate the failure.” Only claim automatic discovery after observing it in that client. Do not add pointers to private notes in shared files.

## Verify and report

Compare the baseline and final state per folder, including staged, unstaged and untracked files. Verify routes from the central map. Report changed, untouched and unavailable locations separately. Apply the [version protocol](apply.md#record-the-applied-version) once per rules destination. Distinguish central coverage from a repository's own marker or lack of one. Never infer local adoption from a map entry. Reuse the recorded placement on a rerun and preserve unchanged files byte-for-byte.
