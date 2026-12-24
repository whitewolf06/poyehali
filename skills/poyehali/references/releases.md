# Release cycle

During onboarding, document the selected process for future releases. A setup run never publishes software. Reuse existing release jobs, calendars, owners, and support commitments. For a first release, identify what will be shipped and who can approve it.

## Choose timing and automation independently

- **Timing.** Recommend release on demand when a change is ready. A scheduled release train fits coordinated launches, maintenance windows, or customer commitments. Define the cutoff, how unfinished work is excluded, and when urgent fixes can ship outside the schedule.
- **Automation.** Start with a short reproducible checklist. With continuous delivery, the pipeline keeps a verified candidate ready for an approved release. With continuous deployment, qualifying changes ship automatically under an agreed policy. Recommend that only when automated checks, production signals, and recovery support it. A scheduled product launch can coexist with frequent deployments behind a feature flag. [DORA on continuous delivery](https://dora.dev/capabilities/continuous-delivery/)

## Checklist for a future authorized release

1. **Select the contents.** Identify the product, release line, previous published version, candidate revision, and intended audience. Check outstanding work, reversions, and dependencies. Propose the [version and changelog](versioning.md) based on what is included.
2. **Establish readiness.** Confirm applicable checks, platform coverage, distribution rights, compatibility, migration order, and recovery. Resolve missing required evidence or report the blocked step. Use a release candidate when it enables testing or sign-off.
3. **Verify the exact build.** Finalize the approved version and notes in the project's required order. Record the source revision, [tag](git.md#connect-changes-to-releases), build ID, and artifact identifier or digest. Verify the artifact intended for users. If embedding a stable version, signing, or rebuilding changes the artifact, repeat the affected checks.
4. **Deliver within scope.** Follow the actual trigger and approval path. A tag push can trigger publication. Check for existing tags and artifacts before retrying. Use the chosen [rollout](deployment.md) for a service or the selected distribution channel for a package or app. Avoid repeating successful steps after partial failure.
5. **Verify delivery.** Check the published or deployed version from the recipient's side and exercise a critical flow. For an installer or package, consider fresh installation and upgrade from the supported version. For a service, inspect health and errors. Report what was built, published, deployed, and verified separately, including any failed or pending steps.

## Hotfixes

For an urgent production fix, start from the affected published revision or maintained branch. Isolate the change, run the relevant regression and compatibility checks, and follow the project's emergency approval path. Issue a fresh version and release note. Carry the fix into ongoing development and other affected supported lines. Verify recovery before announcing success.
