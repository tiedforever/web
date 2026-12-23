# 13 — Deployment and release operations

[Documentation index](README.md) · [Development workflow](12-development-workflow.md) · [Launch readiness](11-launch-readiness.md)

## Observed repository behaviour

Baseline: 23 December 2026. The following describes the local workflow definitions and package configuration. Actual GitHub execution, hosted deployment and database state have not been verified.

| Environment | Workflow | Observed trigger |
| --- | --- | --- |
| QA | [migrate-qa.yml](../.github/workflows/migrate-qa.yml) | Push to `develop` affecting the Prisma directory, `prisma.config.ts`, `package.json`, `package-lock.json` or the QA workflow file. |
| Production | [migrate-production.yml](../.github/workflows/migrate-production.yml) | Push to `main` affecting the Prisma directory, `prisma.config.ts`, `package.json`, `package-lock.json` or the production workflow file. |

Both workflows use Ubuntu runners, checkout, Node.js 20 with npm caching, `npm ci`, and `npx prisma migrate deploy`. Each supplies `DIRECT_URL` from its respective QA or production GitHub secret (`QA_DIRECT_URL` or `PROD_DIRECT_URL`); secret values are not inspected. Neither workflow declares an environment binding, a manual approval job or an application deployment step. They apply migrations on qualifying pushes, including merges that cause such pushes.

The application's `build` script runs `prisma generate && next build`. `vercel-build` delegates to that script, and `start` runs `next start`. This supports a Vercel-oriented deployment, but the actual hosting project, branch-to-environment mapping, automatic build hooks and sequencing relative to migration jobs are unverified. A documentation-only commit outside the migration path filters would not match these migration triggers by itself; actual application hosting may use different triggers.

## Database and release considerations

Prisma uses PostgreSQL. Runtime access uses `DATABASE_URL`, and migration tooling uses `DIRECT_URL` with an optional shadow database URL for development operations. The schema and migration history are maintained under `prisma/`. The current application working tree includes an uncommitted rate-limit bucket migration. Its application to QA or production has not been established.

Before approving a release that changes persistence, assess the migration against the actual target schema and compatible application revision, including data constraints, upgrade path, locking, partial failures and rollback/recovery options. Use an authorized isolated database for migration verification. Never use QA or production migration credentials for disposable integration testing.

## Proposed release procedure

These are proposed operating steps to apply after approval and confirmation of the live infrastructure. They do not activate or change a workflow.

1. Identify the candidate commit or merge result, approved release scope, review outcome and outstanding risks. Confirm required verification using the [launch-readiness backlog](11-launch-readiness.md) and [development workflow](12-development-workflow.md).
2. Establish migration readiness and compatibility. Confirm the current target database state, backup/recovery arrangements, deployment ordering, environment configuration and handling of failures before applying a migration.
3. Obtain explicit approval for QA integration, acknowledging that a qualifying push to `develop` can trigger the existing QA migration workflow. Record the actual QA migration outcome, hosted version and acceptance/smoke-check evidence before promotion.
4. Obtain explicit production release and merge approval for the verified candidate, including migration implications. A qualifying push to `main` can trigger the production migration workflow, and external hosting may have its own deployment automation. Treat the approval as covering the known downstream side effects of the authorized action.
5. After the authorized release, record actual migration and application deployment status, revision, environment and smoke-check results. Investigate failures and follow the approved recovery plan instead of proceeding with further promotion.

## Recovery and rollback

The local migration workflow definitions contain forward migration deployment steps. No automated rollback job, application rollback procedure, backup restore runbook or documented historical recovery outcome has been identified in the inspected repository evidence. Previous Git commits and Prisma migration files provide version and schema history; their presence does not establish that reverting code is compatible with an already migrated database.

Proposed recovery planning should establish the available application rollback capability, backup or point-in-time recovery availability, database migration failure procedure, compatibility of prior application revisions with the migrated schema, recovery access and responsible approver. Determine whether a forward repair, application rollback or database recovery is appropriate based on the actual failure and verified infrastructure. Do not assume a reverse migration or use destructive recovery commands without a separately approved, evidenced procedure.

## Infrastructure information requiring verification

- Live GitHub branch rules, required checks, environment approval settings, workflow histories and actual secret presence (without exposing secret values).
- Actual hosting provider/project configuration, preview and QA mappings, production branch and automatic deployment triggers, and coordination between hosting and migrations.
- PostgreSQL hosting, QA/production separation, applied migration state, backup retention, restoration capabilities and target access.
- Clerk, Resend, application origin and other environment configuration required for the release; verify their target-environment setup without recording credentials.
- Health checks, smoke tests, operational monitoring, release owner, rollback capability and recovery instructions.

Record verified information as it becomes available, keeping credentials in the appropriate secret store. Current launch status and verification results belong in [launch readiness](11-launch-readiness.md). No deployment or migration was triggered during this documentation phase.
