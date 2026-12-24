# Environments and distribution channels

Start with how a developer runs the project locally and where users receive it. Inspect existing scripts, documented configuration names, CI jobs, deployment records, and distribution settings. Keep project names and aliases. Distinguish configured, observed, and planned environments. Never copy secret values into onboarding documents.

## Choose only the environments that serve a purpose

| Need | Recommendation |
| --- | --- |
| Run and test on a developer's machine | Document LOCAL, including when the framework calls it development. Use isolated data and safe local defaults. |
| Check integrated changes together | Add shared DEV when it helps collaboration. Use a separate DEV per team or developer if deployments or data would interfere. |
| Review one branch or merge request | Consider a temporary preview with an owner, isolated data, and cleanup on close or expiry. |
| Run repeatable acceptance tests | Add QA or TEST for a dedicated test baseline when shared DEV changes too often. |
| Rehearse a release | Add STAGE when production-like integrations, permissions, performance, or migrations warrant it. |
| Serve real users | Identify the production target, who approves changes, and how to verify the deployed build. |

LOCAL alone can cover a private tool. A deployed service can go from LOCAL to PROD when its checks and recovery plan cover the risks. Use a separate environment only when it changes what can be tested or who can access it.

For each selected target, record its purpose, access or approval owner, configuration source, data isolation, and how to identify the build running there. Keep live deployment values in the deployment system. For disposable targets, account for shared dependencies and teardown.

## Distinguish a channel from an environment

An offline app may ship a stable installer and development builds on the same machine. Use only relevant channels, such as development, alpha, beta, release candidate, or stable. Keep test update feeds and data separate where needed. If a client calls a service, identify the service environment independently. A channel controls who receives a [build](versioning.md). A deployment target identifies where software runs.
