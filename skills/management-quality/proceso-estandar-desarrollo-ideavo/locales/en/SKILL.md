# Standard development process with Ideavo

## Phases, sprints and release batches (2026-12-19 revision)

This section replaces any guidance in this document that permits closure with a partial smoke test, iterative milestone testing in Preview, shipping every phase separately, or promotion without the owner's current authorization. It does not change the project's CI platform, actual branches or permissions.

- Keep a living phase and sprint plan with dependencies, scope, PRs and acceptance criteria. Finish and validate each milestone before closing it; PR and commit counts are not delivered features.
Test every change in full, not only the fixed point: what changed, its effects on anything that depends on it, and its regressions. Before production, also run a general test of the whole application, walking its main flows end to end with their roles and error states. The order is always development first, then Preview, recording the result and evidence per environment; the agent runs these tests rather than asking the owner to do them.
- Development never stops: while authorized work remains, no round ends without a development turn still running. The agent checks progress every 15 minutes and, if the turn has finished or has shown no new steps for more than 15 minutes while authorized work remains, launches the next instruction at that moment, without waiting for the report. It reports progress every 30 minutes. If it cannot leave anything running, it says what blocks it and why.
- Develop in Ideavo using the project's approved branch flow. Keep the selected session and model. Documentation changes do not authorize environment, data or CI changes.
- For projects worked in Ideavo, complete all iterative verification in development. Use the existing development database or provision an isolated development database when needed. 100% means ALL acceptance cases defined for each milestone were executed and passed on the exact-SHA candidate in development. Preview is used only for the complete final verification of the already-tested candidate, before production. This does not mean universal coverage or a guarantee that no bugs exist.
- The matrix covers complete flows, roles and permissions, error states, regressions and, where relevant, multiple users, persistence and real test integrations. Green CI, test doubles and partial smokes are separate evidence, not substitutes for acceptance. The agent runs the tests rather than asking the owner to do them.
- Record each case's result, environment, SHA, date and evidence. Pending, failed or blocked cases prevent claiming milestone acceptance. Fix in development and repeat the affected cases and their regressions there. Do not use Preview for iterative testing; use it only once the complete candidate is ready for its final verification. If it fails, return to development and prepare a new complete candidate before the next final pass.
- Returning from the Preview final pass to `desarrollo` does not wait for the owner: fix it, repeat the test in development and prepare a complete candidate for the next final pass, reporting what failed and what was fixed. Only production promotion requires their authorization for that version and scope.
- Group a considerable number of completed PRs into a coherent release batch based on dependencies, value and risk, without inventing a minimum count. Validate the integrated batch in development too; isolated PR results do not certify their combination. Once all verification is complete there, use Preview for the batch's final check before production.
- Before production, freeze the batch PRs, SHA and scope, verify candidate CI, complete final Preview verification, a restorable backup and rehearsed rollback. Obtain the promotion authorization required for that version and environment. Never bypass Preview or treat this guide as permission to merge or deploy.
- Report written code, development verification, CI, final Preview acceptance and production separately. Update the plan with delivered and pending work, without unmeasured percentages. After an authorized promotion, perform only minimal operational verification in production, never functional QA there.

### Loading in every project

The project startup file (AGENTS.md or Ideavo's native equivalent) must link proceso-estandar-desarrollo-ideavo, desarrollo-ideavo-opencode, ideavo-instructions-setup and paso-a-produccion-ideavo from a reviewed Skills-Master SHA. Record version, paths and evidence of reading at startup. A catalog link, old copy or open PR does not prove effective loading. Maintain a project inventory with actual branch, pin, startup path and status: proposed, merged or loading verified. Check drift and conflicts before updating the pin; preserve the owner's project-specific limits.

The production transition follows paso-a-produccion-ideavo in its order: verification, routine checks in production, and configuration of the new features and options. The project's living plan keeps that section with its state and evidence.



## Purpose

Deliver phases and sprints with traceability from the request through complete iterative verification in development and final Preview verification before the authorized release batches. Compilation alone does not prove functionality.

## When to Use

Any new or existing Ideavo development project, including fixes, tracking and release preparation.

## When Not to Use

Research without implementation or a release path. If current owner instructions conflict, document the conflict and stop the affected action.

## Required Information

Living plan, repository, actual development and integration branches, protections, authorized CI, isolated Preview and autonomy limits. Do not assume every application uses the same branches or platform.

## Procedure

1. Inventory scope, dependencies and acceptance by phase and sprint in docs/project or its equivalent.
2. Develop in the authorized Ideavo session and model. Before each prompt verify branch, SHA, working tree and autosave effects. Preserve work with commits and pushes on the authorized branch; preserve unrelated changes.
3. Review diff, secrets, tests and migrations. Run risk-appropriate gates on the candidate SHA using the project's authorized compute, without activating new pipelines.
4. Prepare the PR and obtain the required acceptance before merge or promotion. This document does not replace the owner.
5. Execute the complete milestone and integrated batch matrix in development using the existing database or a provisioned isolated one as needed. Use Preview only for the complete final verification of the already-tested candidate. External blockers remain pending, never passed.
6. Freeze batch, version, SHA and PRs; verify backup checksum and rehearsed isolated restore, application and data recovery, and destination authorization. Version and rehearse migrations from scratch and from the prior schema; do not improvise SQL or confuse image rollback with data rollback.
7. Promote only the authorized version and environment through the approved pipeline. If autosave or autocommit changes the SHA, repeat affected gates before promotion. Announce the window opening and closing.
8. Verify deployment operation, record evidence and clean up authorized temporary resources. Update plan, state, risks and next milestone without deleting history.

## Validation

- Reviewed diff without secrets or unrelated changes; exact-SHA CI and appropriate tests pass.
- All milestone and integrated-batch acceptance cases pass in development with evidence; the complete candidate also has its final Preview verification before production.
- Promotion and destination authorized; restorable backup and rehearsed rollback.
- Written code, development verification, CI, final Preview verification and production reported separately; no invented percentages.
- Per-project source loading verified, not assumed from links or PRs.

## Expected Result

Milestones fully tested in development and grouped into coherent releases. Each release passes one complete final verification in Preview before production. Production only after authorization; remaining work stays visible and is not called done.

## Safety

This skill is a procedure, not authorization. It grants no permission to merge PRs, deploy, change servers, secrets, data or production variables, spend money or communicate with third parties. Apply owner limits for each project, PR, version and environment; never infer them from another project or earlier PR. Secrets belong only in the authorized secret manager, never chat, logs or versioned files. No production data for QA or real external effects during tests.

## Compatibility with other proposals

The desarrollo-ideavo-opencode guide adds technical detail and ideavo-instructions-setup covers startup instructions. Open CI, branch or new desarrollo-ideavo entry proposals are not integrated by this change. Reconcile them separately without changing CI, infrastructure or permissions as an effect of this review. Each project pin needs its own review; merging this guide does not automatically install it in applications.
