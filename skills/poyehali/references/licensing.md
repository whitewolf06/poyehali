# Distribution and licensing

Use this guide when source sharing, reuse, or distribution affects the project. Explain the practical consequences in the user's language. Keep the license of Poyehali itself separate from the target's license.

## Establish what is shared

- Check the root and relevant subdirectories for license texts, notices, contributor terms, package metadata, and distribution instructions. Identify which terms cover code, bundled assets, and third-party components. Preserve existing terms and flag inconsistencies with file evidence.
- Separate who uses the product, who can see the source, and what others may do with it. A [public repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) alone gives no general reuse license. [Open source](https://opensource.org/osd) permits commercial use. Restrictions such as “no commercial use” belong under source-available terms.
- For open core or multiple packages, identify the boundary between components and verify rights for each. Selling a hosted service and distributing copies may have different consequences.

## Help the user choose

If the user wants to share code but is unsure about licensing, ask what others should be able to do. For example, “Could someone sell a product based on your code? If they distribute a modified version, should recipients have access to its source?” Recommend only the options that fit.

| Intent | Explain in plain language |
| --- | --- |
| Permit reuse, including closed products | [MIT](https://opensource.org/license/mit) allows modification, redistribution, and sale. Keep the copyright and permission notices in copies or substantial portions. |
| Permit reuse with explicit contributor patent terms | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) includes a defined patent grant and redistribution conditions covering the license, changed files, and applicable notices. |
| Keep distributed derivatives under the same terms | [GPLv3](https://opensource.org/license/gpl-3.0) requires covered derivatives to remain under the GPL when conveyed. Recipients of binaries must have access to corresponding source under its terms. Clarify the exact version and whether later versions are permitted. |
| Private, proprietary, or undecided | Keep existing restrictions. Defer a new grant until the rights holder decides. Identify what must be settled before external distribution. |

## Record the decision

Document the confirmed choice and scope, or the unresolved distribution question. Never infer a rights holder from a Git account. Adding a license requires an explicit choice covering the terms, scope, rights holder, and file change. General acceptance of engineering defaults cannot grant those rights. For an authorized addition, use the canonical text and verified attribution, then check matching package declarations and notices. Escalate unclear ownership, incompatible obligations, or proposed relicensing to the project owner for appropriate review. Continue independent local work.
