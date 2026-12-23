# Working Mode in Ideavo

## Purpose

Fix how work happens inside Ideavo so nothing is lost, duplicated, overwritten or left on the wrong branch. It complements the branch-flow and development-process skills; it does not replace them.

## When to Use

- When starting new work on a project developed inside Ideavo.
- When splitting a large assignment into blocks and tasks.
- When a session nears the context limit or fails to open.
- Before pushing changes or promoting a release.

## When Not to Use

- Work that does not go through Ideavo: repositories edited by hand or with another editor.
- Branch and environment decisions already covered by the branch-flow skill; this skill only links to it.
- Read-only or research tasks that produce no commits.

## Required Information

- Repository, working branch and current SHA.
- Ideavo session and sandbox state.
- The project's verification commands (test suite and type check).
- The owner's authority to promote or merge.

## Procedure

1. One task per block of work. A block is a unit with a start and an end: a feature, a fix with its test, a migration, a prepared deployment. Name the task after the result, not the activity. When a block closes, record what was done, what was verified and what remains open. Never mix two blocks in one task.
2. Continuity inside the live session. While a working session is up, the work continues inside it. Open a new task only when the previous block is closed, the session died, or the work needs another environment. Every new task starts its own sandbox, and that is where session creation gets stuck.
3. Compaction at the context limit warning. Compact when the system warns, not before. Before compacting, write down in the thread what is done, what is missing and which decisions were made. If the session compacts in a loop, cut the active MCP tools down to the ones in use.
4. When the sandbox does not open a session. If the task stays at "Almost ready": restart the sandbox development server, resend the assignment with the same text, and if it is still stuck after two attempts, stop and report. Never open another task to try.
5. Verification before push. Run the test suite and the type check. Green means the full suite passes and types are clean; a known, documented failure is not green. If something fails, fix it or leave it out of the commit. Verify in development; Preview is reserved for the final pass.
6. Integration of each block. The working branch is the trunk where Ideavo commits: each block is integrated there when it closes, with its verification done, without opening one branch per block. The stable branch receives only closed releases, merged from GitHub with squash, one commit per release signed by GitHub. Preview and production receive no commits: they advance from the stable branch and point at a frozen SHA.
7. Rules that prevent conflicts across hundreds of files: one live session per repository and area; bring the working branch in at the start of each block; short blocks; pause Ideavo conversations during promotion; regenerate generated files instead of merging them; separate parallel blocks by directory.
8. Push only to the development branch, unless the owner says otherwise. Pull requests stay open and unmerged until the owner asks. Production is never touched without explicit approval, with a prior backup and a written rollback. Ideavo auto-commits when a session closes and can push to the default branch: check the branch before starting and after closing.
9. Reporting. When a block closes: what was done, what was verified and what remains. When something blocks: the exact symptom, what was tried and the decision needed. Do not report every intermediate step.

## Validation

- Every closed block has its verification recorded, with the suite and type-check result.
- The branch checked before and after each session matches the agreed working branch.
- There is never more than one live session per repository and area.
- Releases reach the stable branch through a squash merge, one commit per release.

## Expected Result

Blocks closed and verified on the working branch, with documented integration and promotion authorized release by release.

## Safety

- Never merge into the stable branch or touch production without the owner's authorization.
- Pause Ideavo before promoting so no further commits land.
- A failing verification is never hidden or postponed with an intermediate commit.
- Never store secrets or credentials in the work thread.

## Stop conditions

- Two failed attempts to recover the sandbox.
- A red verification that cannot be resolved without changing the block's scope.
- Any need to touch production or to merge without the owner's authorization.
