# Rollout and recovery

Use this guide for deployed services or staged client distribution. Confirm the platform's capabilities, acceptable interruption, affected users, and how quickly a problem must be reversible. Keep existing infrastructure and choose the simplest strategy that meets those constraints.

| Strategy | When to recommend it | Verify before proceeding |
| --- | --- | --- |
| Standard | A single rollout is acceptable and recovery is straightforward | Allowed downtime and a known-good previous artifact |
| Rolling update | Multiple instances can be replaced in batches | Old and new versions can coexist, with enough healthy capacity |
| Blue-green | Traffic can switch between two complete environments | Spare capacity, routing, and data compatibility in both directions |
| Canary | A limited group can exercise the change before wider exposure | Representative traffic, a comparison baseline, and explicit stop criteria |

Promote the same verified artifact between targets where possible. Inject environment-specific configuration separately. If a different build is necessary, record its identity and revalidate it. Feature flags can separate code delivery from activation. For each flag identify its owner, safe default, audience, and removal plan.

## Make the decision to continue observable

- Identify the responsible person or automation, rollout steps, critical smoke scenario, health signals, observation period, and conditions to proceed, pause, or recover. Derive limits from service objectives and observed behavior. Avoid universal percentages or wait times.
- On a regression, pause expansion and verify the affected build and scope. Follow the approved recovery plan, such as disabling the feature, switching traffic back, restoring a known-good artifact, or issuing a corrective release. Recheck service health and user-visible behavior.
- For schema or data changes, verify whether the old application can still read and write the new format. Plan backward-compatible migration steps, backup and restore checks, or a forward fix before destructive changes. Reverting application code alone cannot restore lost data.
- For installed clients, define how to halt distribution, handle clients already updated, and preserve user data. Check updater downgrade restrictions before proposing rollback.

See [Google SRE on canary releases](https://sre.google/workbook/canarying-releases/) and [safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments).
