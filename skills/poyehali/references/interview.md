# Project interview

Read existing rules and implementation before asking. Keep a working list of facts with file evidence, user choices, unresolved decisions, and recommendations. Existing decisions carry forward on adoption and on repeated runs. Ask about an inconsistency when resolving it would affect the work.

## How to ask

- Start each round with the known decisions and the number of questions in that round. Ask at most three independent or related questions at a time. Wait for the answer where the next decision depends on it.
- Ask in the user's language and accept free-form answers. For decisions with alternatives, give two or three plausible choices with tradeoffs and recommend one. Use an interactive question tool when available. A numbered chat message works in any client.
- Recalculate after each round. Drop a question once the prompt, the repository, or an answer settles it. A user can accept the recommendations for the remaining decisions.
- Use the sequence below as a decision guide. Reuse the requested mode from the start. Offer it last when open, or earlier if it would avoid irrelevant questions. Defer optional choices and identify what they block. Resolve only decisions needed for the planned writes. A complete prompt can go straight to preview.

## Where the rules belong

When the project spans multiple repositories, ask [where to keep the rules](multi-repo.md) as soon as the layout is known. Offer all three options together, recommend one with a reason, and reuse an explicit or recorded choice. This decision is independent of setup depth. Skip it for a single repository with several packages.

## New projects

Start with the product. Ask only for the parts missing from the brief. In an empty project with no answers yet, the first round might look like this.

> The project is empty. I have three questions. A short description in your own words is enough.
>
> 1. What should someone be able to do with it?
> 2. Who is it for? Yourself (B2Me), individual customers (B2C), businesses (B2B), an internal team, a community, or a mix?
> 3. How do you plan to share the product and its source? Private, open source, open core, visible with restrictions, or still undecided?

Accept a single answer covering multiple questions. Treat the audience labels as examples. A personal tool can be open source and a business can sell open source software. Clarify pricing or distribution channels only when they change the plan. Use the [licensing guide](licensing.md) if rights are relevant. An undecided license can wait while local work proceeds.

### Application and stack

Ask which kind of application the user wants. Reuse stated preferences. For a new web frontend, defer open framework and library choices to the [frontend question](#choose-a-frontend). Ask about other language or framework preferences where relevant. When open, explicitly include web, native, a combination, and other options like a CLI, API, or library. Accept “help me choose” and move directly to recommendations when the use case is clear.

- **Known choices.** Keep partial answers. Rust alone leaves the application type open. A desktop app alone leaves the language open. For a mixed project, clarify what runs where only if it changes the design. A web UI inside an installed app and two separately delivered clients have different needs.
- **Undecided.** If the brief is missing, ask for a sentence or two about who will use the product and what they need to do. Wait for the answer. Reuse an existing description. Ask about a constraint only if it changes the options. For example, establish the target OS before recommending a platform-specific toolkit.
- **Help choosing.** Offer two or three viable approaches to that task, including combinations and stacks outside the supplied profiles when useful. For each, name the application type and stack, why it fits, and one concrete cost or limitation. Recommend one based on the user's priorities. Keep fixed choices in every option. If only one approach meets a hard constraint, explain why.
- **Let the user decide.** Offer **Show more options** alongside the shortlist and accept a custom choice. On request, add alternatives using the same criteria and earlier answers. Expanding the list selects nothing. Wait for a choice unless the user delegated it. Carry the chosen stack into setup without asking for it again.

## Existing projects

Skip the opening survey. Identify the actual languages, entry points, clients, services, and tools in scope. Review applicable recommendations against project instructions, code, manifests, tests, and CI. Inspect available license and notice files, Git history and tags, version sources, release notes, deployment workflows, and existing runbooks. Distinguish intended targets from verified deployments. A missing file or inaccessible setting alone cannot establish a policy.

- Keep verified conventions and intentional differences. An alternative to a profile default can already meet the same need.
- In the preview, summarize what is covered, identify gaps with file evidence, and propose the smallest in-scope changes. Distinguish missing documentation from missing behavior. In `rules`, record a missing check as planned. Report implementation issues separately.
- Ask about conflicts only when they affect the requested result. A profile review alone does not authorize a migration, refactor, or change in setup depth. Use the new-project questions only for genuinely open choices in a requested new component.

## Architecture and tools

- **New frontend.** Use the [frontend question](#choose-a-frontend) once the application type is known, before asking for specific web tools. Skip it for an existing client and for settled or incompatible choices.
- **Browser rendering.** Only for browser-facing pages, determine which routes need indexing or link previews and when their data is available. For Vue, recommend Vite SPA for a closed UI, Nuxt prerender for build-time public content, Nuxt SSR for request-time public content, and route-specific rendering when both types coexist. A static-only host constrains rendering and server routes.
- **Desktop, CLI, or library.** For a desktop app, resolve relevant platforms, local integrations and what runs in the background using the [desktop guidance](native-desktop.md). For a CLI or library, identify its callers and input/output contract. Skip browser-specific questions for these targets.
- **Backend and layout.** When server logic is needed, determine whether the UI and API need independent delivery, and where data and contracts belong. For a small Vue fullstack with one runtime, propose Nuxt server routes. For a separate API with an open stack, offer Python/FastAPI first and Go/`net/http` as a full alternative. A Python-dependent workload favors FastAPI. An existing Go team or a self-contained Go service favors Go. Choose repository layout separately from the runtime layout. Default to one repository for a new split UI/API owned by the same team, with separate app folders. Accept separate repositories when the user chooses them and name the target of each change.

### Choose a frontend

For a new web frontend, offer one question with two answers when the choice is open and the preset fits. Ask in the user's language.

> Use the author's setup or choose another one? The preset includes Vue 3, strict TypeScript, pnpm, ESLint with Antfu's config, plain CSS and Legato UI, the author's component library.

- **Use the author's setup.** Adopt the [Poyehali Vue preset](vue.md#default-preset) including Legato UI in one answer. Preserve explicit overrides. Skip follow-up questions about the included tools or alternative UI kits. Show the resolved choices in the preview.
- **Choose another setup.** Keep any framework or design system already chosen. Ask only what is still open, such as the framework and whether a component library would help. Accept the team's components or no library. If the user wants advice, recommend an approach for the brief using the selected ecosystem's guidance. For example, PrimeVue is one option for Vue. A request to choose among frameworks can use the normal shortlist.

Reuse an explicit request or applicable user preference for the author's setup without asking again. If a different setup was requested, the preset conflicts with known choices, or the user asked you to compare or recommend frontend stacks, go directly to the second path. Vue alone leaves the question open. A request to help pick the application type does not imply acceptance of a UI kit. Never introduce dependencies, theme settings, or instructions for an unselected library. Keep existing projects on their current stack unless a change is requested.

## How changes reach users

If the workflow is unclear and affects setup, invite a description in the user's own words.

> How does an update reach users? Tell me who checks it, where they try it, and what happens if it goes wrong.

Use the answer to recommend one coherent plan. Start with the project's [Git workflow](git.md), [version and build identity](versioning.md), [local and target environments](environments.md), and [release process](releases.md) where there is a deliverable. Add [rollout and recovery](deployment.md) for deployed systems. Choose each practice independently based on the cost of failure, frequency of changes, and actual collaboration needs. Team size alone never selects a preset.

When choices remain, offer **Accept recommendations**, **Customize** or **Show alternatives**. Only revisit the choices the user wants to change. A new reviewer may warrant a pull request. A need to test migrations may warrant staging even for one developer. Neither decision automatically changes versioning or release cadence. When a project grows, update only the affected decisions.

Check [what the agent can do independently](git.md#agree-on-agent-actions). Reuse existing decisions about local commits, human acceptance and delivery. Clarify a missing boundary only if it changes this setup.

## Verification and depth

For an existing project, first [trace checks](documents.md#quality-guide) from manifests through tests and CI. Reuse established expectations. For a new project, if the main risk is unclear, ask one open question in the user's language.

> What would be most painful to break in the first version, and how would you know it still works?

Use the answer or the brief to recommend one proportionate plan and explain which failure it catches. Include relevant devices, contracts, migrations, DB or rendering dependencies. Explain when a test should be added and when it should run. If the user wants alternatives, offer a minimal smoke check plus critical logic, a balanced mix with integration and regression coverage, extended contract and end-to-end checks for higher risks, or their own approach. Skip the menu when the choice is clear.

Testing policy is independent of setup depth. Offer the modes below only if the deliverable is still open.

| Mode | Result |
| --- | --- |
| `rules` (recommended) | Write or extend the project-local agent and engineering docs. Document unavailable checks as planned. |
| `configs` | Add the docs plus agreed tooling and CI configuration where applicable. Use tooling-only manifests and lockfiles when needed. Leave application source and new test cases for a separate task. |
| `app` | Add the docs, applicable tooling, and a minimal local implementation of the chosen UI, API, CLI, library, or combination. Verify one observable scenario, such as a CLI result and exit status or a test calling a public library operation. In an established project, scaffold only a named new component the user requested in an unused location. |

## Customize the Vue preset

When customizing the author's preset, ask only about undecided preferences. Keep Legato UI unless the user explicitly chooses otherwise. Do not open a library survey for a change to another setting. For architecture changes, offer the three [architecture layouts](vue.md#choose-the-architecture) with their tradeoffs. For styling offer plain CSS or SCSS, for lint offer Antfu or the user's preferred ESLint setup, and for client state offer local state or Pinia according to who needs it. Keep strict TypeScript as the recommendation and ask about changes to it only if the project has a constraint. Carry over the defaults for choices the user leaves as recommended.

## Example

> I found a Vue/Vite app using pnpm, ESLint, and Vitest. Two decisions remain in this round.
>
> 1. How far should I go? **Agent rules** (recommended), rules plus configs, or a new local app scaffold.
> 2. Which path should be the first browser smoke check? **Sign-in to the dashboard** (recommended), the public search path, or another flow you specify.

A prompt such as “Rules only for a new internal inventory SPA. Use the Poyehali Vue preset, Vite, and no API” settles the preset, rendering, and scope. Derive the quality recommendations and proceed without a questionnaire.
