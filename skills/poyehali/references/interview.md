# Project interview

Read existing rules and implementation before asking. Keep a working list of facts with file evidence, user choices, unresolved decisions, and recommendations. Existing decisions carry forward on adoption and on repeated runs. Ask about an inconsistency when resolving it would affect the work.

## How to ask

- Start each round with the known decisions and the number of questions in that round. Ask at most three independent or related questions at a time. Wait for the answer where the next decision depends on it.
- Ask in the user's language and accept free-form answers. For decisions with alternatives, give two or three plausible choices with tradeoffs and recommend one. Use an interactive question tool when available. A numbered chat message works in any client.
- Recalculate after each round. Drop a question once the prompt, the repository, or an answer settles it. A user can accept the recommendations for the remaining decisions.
- An optional choice can remain deferred if it affects no files or commands in the selected mode. Label it as open in the proposed architecture. Resolve scope, the relevant stack and topology, and other choices that affect the planned writes before applying.

## New projects

Start with the kind of application and any stack preferences, before setup depth or a preset. Ask only the missing parts. When the application type is open, include web, native, and a combination explicitly. If the user has already asked for help choosing, go straight to the use case.

> The project is empty. I have two questions.
>
> 1. What are we building? A web app, a native app, a combination, or something else like a CLI, API, or library?
> 2. Do you already prefer a language, framework, or combination? “I'm not sure yet” is fine.

- **Known choices.** Keep partial answers. Rust alone leaves the application type open. A desktop app alone leaves the language open. For a mixed project, clarify what runs where only if it changes the design. A web UI inside an installed app and two separately delivered clients have different needs.
- **Undecided.** If the brief is missing, ask for a sentence or two about who will use the product and what they need to do. Wait for the answer. Reuse an existing description. Ask about a constraint only if it changes the options. For example, establish the target OS before recommending a platform-specific toolkit.
- **Help choosing.** Offer two or three viable approaches to that task, including combinations and stacks outside the supplied profiles when useful. For each, name the application type and stack, why it fits, and one concrete cost or limitation. Recommend one based on the user's priorities. Keep fixed choices in every option. If only one approach meets a hard constraint, explain why.
- **Let the user decide.** Offer **Show more options** alongside the shortlist and accept a custom choice. On request, add alternatives using the same criteria and earlier answers. Expanding the list selects nothing. Wait for a choice unless the user delegated it. Carry the chosen stack into setup without asking for it again.

## Existing projects

Skip the opening survey. Identify the actual languages, entry points, clients, services, and tools in scope. For each relevant part, review every applicable recommendation in the matching profiles against project instructions, code, manifests, tests, and CI. Use the general document guidance for stacks without a profile.

- Keep verified conventions and intentional differences. An alternative to a profile default can already meet the same need.
- In the preview, summarize what is covered, identify gaps with file evidence, and propose the smallest in-scope changes. Distinguish missing documentation from missing behavior. In `rules`, record a missing check as planned. Report implementation issues separately.
- Ask about conflicts only when they affect the requested result. A profile review alone does not authorize a migration, refactor, or change in setup depth. Use the new-project questions only for genuinely open choices in a requested new component.

## Remaining decisions

1. **Depth.** Offer the modes below if the user has left the deliverable open.
2. **Vue preset.** For a new web frontend using Vue or a requested default web preset, offer **Use the preset** (recommended) or **Customize** if conventions remain open. Preview the [Vue preset](vue.md#default-preset) including Vue 3, strict TypeScript, pnpm, Legato UI, Antfu's ESLint preset, plain CSS, the recommended architecture and when Pinia would be used. Accepting the preset or requesting defaults resolves those choices in one answer. Preserve any explicit overrides.
3. **Browser rendering.** Only for browser-facing pages, determine which routes need indexing or link previews and when their data is available. For Vue, recommend Vite SPA for a closed UI, Nuxt prerender for build-time public content, Nuxt SSR for request-time public content, and route-specific rendering when both types coexist. A static-only host constrains rendering and server routes.
4. **Desktop, CLI, or library.** For a desktop app, resolve relevant platforms, local integrations and what runs in the background using the [desktop guidance](native-desktop.md). For a CLI or library, identify its callers and input/output contract. Skip browser-specific questions for these targets.
5. **Backend and layout.** When server logic is needed, determine whether the UI and API need independent delivery, and where data and contracts belong. For a small Vue fullstack with one runtime, propose Nuxt server routes. For a separate API with an open stack, offer Python/FastAPI first and Go/`net/http` as a full alternative. A Python-dependent workload favors FastAPI. An existing Go team or a self-contained Go service favors Go. Choose repository layout separately from the runtime layout. Default to one repository for a new split UI/API owned by the same team, with separate app folders. Accept separate repositories when the user chooses them and name the target of each change.
6. **Verification.** Derive the baseline from real scripts and CI. Determine the first critical operation, plus any device, DB, migration, contract, or SSR check that changes the requirements. Use applicable profile defaults for a new project. Ask only when the answer affects the selected mode or a rule the agent must follow.

| Mode | Result |
| --- | --- |
| `rules` (recommended) | Write or extend the project-local agent and engineering docs. Document unavailable checks as planned. |
| `configs` | Add the docs plus agreed tooling and CI configuration where applicable. Use tooling-only manifests and lockfiles when needed. Leave application source and new test cases for a separate task. |
| `app` | Add the docs, applicable tooling, and a minimal local implementation of the chosen UI, API, CLI, library, or combination. Verify one observable scenario, such as a CLI result and exit status or a test calling a public library operation. In an established project, scaffold only a named new component the user requested in an unused location. |

## Customize the Vue preset

When the user chooses customization, ask only about undecided preferences. Offer the three [architecture layouts](vue.md#choose-the-architecture) with their tradeoffs. For styling offer plain CSS or SCSS, for lint offer Antfu or the user's preferred ESLint setup, and for client state offer local state or Pinia according to who needs it. Keep strict TypeScript as the recommendation and ask about changes to it only if the project has a constraint. Carry over the defaults for choices the user leaves as recommended.

## Example

> I found a Vue/Vite app using pnpm, ESLint, and Vitest. Two decisions remain in this round.
>
> 1. How far should I go? **Agent rules** (recommended), rules plus configs, or a new local app scaffold.
> 2. Which path should be the first browser smoke check? **Sign-in to the dashboard** (recommended), the public search path, or another flow you specify.

A prompt such as “Rules only for a new internal inventory SPA. Use the default frontend preset, Vite, and no API” settles the preset, rendering, and scope. Derive the quality recommendations and proceed without a questionnaire.
