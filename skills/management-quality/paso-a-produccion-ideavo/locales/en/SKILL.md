# Going to production from Ideavo

## Purpose

Define how a version built in Ideavo goes to production in three mandatory phases, in this order: verification, routine checks in production, and configuration of the new features and options. Development and the complete Preview verification are already closed under proceso-estandar-desarrollo-ideavo; this skill covers the period from the promotion authorization until production is configured, checked and documented.

## When to Use

- A version has completed its Preview verification and the owner authorizes its promotion to production.
- Production must be deployed, the service checked, or already-deployed new features and options configured.
- A project's production runbook is being prepared or reviewed.

## When Not to Use

- Development, verification in development or Preview acceptance is still open: that belongs to proceso-estandar-desarrollo-ideavo.
- There is no owner with authority to authorize the promotion, the window or the spend.
- Someone intends to use production as a functional test environment or to fix code live.

## Required Information

- Version, PR batch, exact candidate SHA and authorized scope.
- Result of the complete Preview verification, with evidence per case.
- CI on the candidate SHA, versioned and rehearsed migrations, backup with checksum and rehearsed isolated restore, and rollback plan.
- Inventory of the new features and options to configure in production, with who owns each one.
- Access to the production panel and to the authorized secret store. Never credentials over chat, email or the repository.

## Procedure

The three phases run in this order. None overlaps the next: nothing is configured while verification is open, and the transition is not complete until configuration is done and tested.

### Phase 1. Verification before opening production

1. Freeze version, batch, PRs, SHA and scope, and confirm the owner's authorization covers exactly that version and environment. An earlier authorization does not cover a different version.
2. Check on the exact SHA: green CI, approved complete Preview verification with no pending cases, reviewed diff without secrets or unrelated changes.
3. Review migrations: versioned, rehearsed from scratch and from the previous schema, in a known order, with no improvised SQL.
4. Confirm backup with checksum, rehearsed isolated restore, and an application and data rollback plan. Image rollback is not data rollback.
5. Review the environment configuration that must exist before deploying: variables, secrets and real credentials loaded from the panel, domains, certificates, outbound mail and observability. None of it lives in the code.
6. Check that new features arrive with their switch or flag in the intended state, that seed data does not travel to production, and that production will hold real data only.
7. Record the go, no-go or conditional-go decision with accepted risks and owners. If any point fails, stop the promotion and return to development.

### Phase 2. Routine checks in production

They run after every deployment and at the cadence the project runbook sets; by default 24 hours after the deployment and then weekly. They are operational and smoke checks, not a functional QA campaign.

1. Verify the deployment: deployed version and SHA match the candidate, clean start, migrations applied, temporary resources cleaned up.
2. Check service health: availability, response times, errors in logs and in the error system, queues, scheduled jobs and resource consumption.
3. Walk the critical smoke paths with the project's own accounts or data: sign-in, main create or read flow, payment and mail where they exist. No real client data and no destructive operations.
4. Where real payments exist, a test charge only with the owner's express authorization, minimum amount and planned refund.
5. Review outbound mail and deliverability, certificates and expiries, the day's backups and active alerts.
6. Check role access without autologin or development shortcuts, and confirm no test users, debug flags or seed data are left behind.
7. Record every check with date, SHA, environment, result and evidence. A failed check opens an incident, stops further production changes and returns to development; the full phase is repeated after the fix.

### Phase 3. Configuring the new features and options

1. Start from the version inventory: each new feature and each configurable option, with who owns it and what value it must have in production.
2. Configure from the production panel, never in code or by manual SQL: real provider credentials and accounts, senders and mailboxes, catalogs, prices, templates, roles and permissions, legal texts, integrations, and business verification where the provider requires it.
3. Keep test credentials in development and Preview and real ones only in production. Real configuration is not versioned and is not copied from a test environment.
4. Switch each feature on only when it is complete and tested: nothing half-built, nothing visible that cannot be used. If a feature cannot be completed, leave it off and say so.
5. Verify every configured point with evidence: applied value, who applied it, when, and confirmation that the effect is the expected one.
6. Update the project runbook and the living plan with what is configured, what is pending, who owns it and the date. No unmeasured percentages.

### Nesting and updating in Ideavo

- The project startup file (AGENTS.md or Ideavo's native equivalent) links this skill together with proceso-estandar-desarrollo-ideavo and desarrollo-ideavo-opencode, from a reviewed Skills-Master SHA. A catalog link, an old copy or an open PR does not prove effective loading.
- The project's living plan in Ideavo keeps a production section with the three phases, their state and their evidence, so the session can continue from the plan without depending on the conversation history.
- Maintain the per-project inventory with actual branch, pin, startup path and loading status. When this skill changes, update the pin and the project's production runbook with its own review; merging here does not install the change in the applications.

## Validation

- Promotion authorized for that version, scope and environment, with the authorization recorded.
- Green CI on the exact SHA, approved Preview with no pending cases, rehearsed migrations, restorable backup and tested rollback.
- Routine checks executed and recorded with date, SHA and evidence, with no open failures.
- Configuration inventory closed: every new feature configured and verified, or switched off and declared.
- Runbook and living plan updated; no seed data, test users or secrets outside the authorized store.

## Expected Result

Production running the authorized version, checked and working, the new features and options configured and verified, and the project documented so another person can operate it and continue without asking.

## Safety

This skill is a procedure, not an authorization: it grants no permission to deploy, merge, touch servers, secrets, data, production variables, payments or third-party communications. Apply the owner's limits per project, version and environment, and do not infer them from another project or a previous promotion. Secrets only in the authorized store, never in chat, logs, email or versioned files. No real production data in development or Preview, and no client data in test evidence. Any destructive or irreversible operation requires explicit authorization, a recoverable copy and a rollback plan.
