# Branch Flow in Ideavo

## Purpose

Keep a predictable branch flow: the Ideavo sandbox loads the working branch `desarrollo` in projects adopting this flow, the preview environment loads the `preview` branch and production loads the `production` branch.

## Branch rule

- Work happens on `desarrollo` (or on feature branches merged into `desarrollo`). Complete all iterative verification there, using the existing development database or provisioning an isolated one when needed.
- Promotion: `desarrollo` - `preview` - `production`, always through a PR.
- Preview deploys from the `preview` branch, with its CI/CD and migrations on the hosting (Atlas/OpenShip), only after the candidate has passed all development checks. Use Preview for the complete final verification before production, not for iterative tests or per-milestone checks.
- If final verification in Preview fails, return the fixes to `desarrollo`, complete the tests there, and use Preview again only when a complete candidate is ready for the next final pass.
- `production` only receives what was validated in Preview, with the project owner's authorization for that version.
- `master` is not a mandatory step of this chain. If it exists, keep it; do not overwrite or delete it without explicit approval.
- If `desarrollo` does not exist, identify the current base (`main`, `master` or another branch) and prepare its creation from the agreed SHA, only with authority to change branches. Do not assume `master` contains all current work.

## Circuit autonomy

The circuit does not wait for the owner on every round: the only stop that needs their authorization is promotion to `production`.

- Work is implemented and tested in `desarrollo` until the scope is finished; nothing is promoted half-done.
- When promotion to `preview` is due under the project's current rule, it is tested there on the candidate's exact SHA.
- If a failure appears in Preview, it is fixed back in `desarrollo`, the test is repeated and it is promoted again through the same path, without waiting for an answer. The owner receives the report of what failed, what was fixed and on which SHA, and work continues.
- If a Preview failure needs an owner decision (scope, expected behaviour, cost or permissions), ask only about that decision and continue with everything that does not depend on it.
- `production` is never touched without their authorization for that version and scope.

## Check before promoting

- Configured branch, deployed SHA and last deployment of each environment, read live in Atlas.
- Evidence that the full test matrix passes in development, using an existing or provisioned isolated development database; reserve Preview for the candidate's complete final pass before production.
- Pending migration ledger and a database backup of the environment (see `openship-project-environments`).
- Auto-deploy of an environment only points at its stable branch (`preview` or `production`), never at a working branch.
- A repository document does not grant deployment authorization.

## Disjoint-history branches

Do not assume histories are disjoint because a project uses Ideavo. First check `git merge-base` between the exact branches and retain their SHAs. An old date does not prove that content is integrated or that a branch is obsolete.

1. Compare commits and content with `git log` and `git diff`; also check unpublished changes before moving work.
2. With a common ancestor, use the normal PR and integration flow with its checks.
3. Without a common ancestor, inventory unique changes and prepare a reviewed application of those changes to `desarrollo`. Do not force unrelated histories or lose work to make a merge pass.
4. Propose a branch as obsolete only after verifying its work is integrated, replaced or explicitly discarded. Propose any deletion with name, SHA, date, reason and coverage evidence, then wait for approval.

## When to Use

- When creating, promoting, integrating or cleaning branches in an Ideavo project whose working branch is `desarrollo`.

## When Not to Use

- Repos without branch-based deployment or projects that do not follow the desarrollo - preview - production flow.

## Required Information

- Repo URL, existing branches (`git ls-remote`) and which branch each environment loads.

## Procedure

1. Clone or update the repo, check the actual refspec and fetch the required references. Do not assume only `master` is fetched.
2. Verify the state with evidence: `git ls-remote`, `git log --oneline`.
3. Apply the branch rule and complete all iterative tests in development, using an existing or provisioned isolated development database as needed; handle disjoint histories only when the check confirms they are disjoint. Use Preview only for the complete final verification of the candidate before production.
4. Push only authorized branches.

## Validation

- `git ls-remote` shows `desarrollo` up to date with the integrated work.
- The acceptance matrix passes in development and the complete candidate has its final Preview verification before production.
- No current work is lost; obsolete branches are listed for decision.

## Expected Result

A working desarrollo - preview - production flow, with all iterative verification in development and Preview reserved for the complete final verification before production, with no ambiguous branches.

## Safety

Risk level: **medium**. No force-push to `master` and no deletions without approval.
