# 11 — Launch readiness

[Documentation index](README.md) · [Roadmap](09-development-roadmap.md) · [Development status](10-development-status.md)

Baseline: 23 December 2026, `security/auth-invitation-hardening` at `5ee1719` with existing uncommitted application changes. Initial release scope and approval criteria remain unresolved. This backlog records verification needs for the observed application, including the historical Phase 1–4 hardening commit and subsequent local work. No application checks were executed during the documentation phases.

## Verification states

| State | Meaning |
| --- | --- |
| Not verified | Applicable check has no recorded outcome. |
| Verification deferred | Check execution is intentionally postponed until an approved verification phase. |
| Passed with recorded evidence | Check executed successfully against an identified revision and environment, with evidence recorded. |
| Failed | Executed check has a recorded unsuccessful outcome. |
| Requires further investigation | Evidence, applicability, expected behaviour or operational state must be clarified. |
| Not applicable | Check is outside the confirmed scope, with a documented reason. |

Update each item with the check, revision (including working-tree changes when relevant), environment, date, outcome and evidence reference once verification is authorized. Commit messages and implementation reports alone cannot establish passing checks.

## Verification backlog

Test filenames below are relative to `tests/` and identify existing representative sources. Additional checks describe required evidence outside the current automated coverage. Working-tree tests and mechanisms are explicitly identified.

| Area | Verification requirement and representative evidence | State |
| --- | --- | --- |
| Authentication and authorization | Verify protected routes, signed-out requests, verified email, identity conflicts, role enforcement and account changes. `auth-proxy.test.ts`, `auth-context.test.ts`, `auth-boundary.test.tsx`, `wedding-member.actions.test.ts`; local `auth-redirect-pages.test.tsx`. | Verification deferred |
| Tenant isolation | Verify current membership, active workspace selection, cross-wedding IDs in reads/mutations and role restrictions. `active-wedding-context.test.ts`, `query-read-boundaries.test.ts`, `wedding-page-context.test.ts`, `guest-household-integrity.test.ts`. | Verification deferred |
| Client cache isolation | Verify sign-out, account switches, membership removal and access-denied responses do not expose stale workspace data. `query-cache.test.ts`, `sign-out-control.test.tsx`, `client-first-query-views.test.tsx`. | Verification deferred |
| Workspace invitations | Verify create, resend, revoke, expiry, verified recipient matching, acceptance and decline, legacy redirects, duplicate prevention and delivery failure. `workspace-invitation.actions.test.ts`, `workspace-invitation.service.test.ts`, `workspace-invitation.repository.test.ts`, `workspace-invitation-email.service.test.ts`, `workspace-invitation-page.test.tsx`; local `received-workspace-invitation.actions.test.ts`, `received-workspace-invitation.repository.test.ts`, `workspace-invitation-creation.test.ts`. | Verification deferred |
| Rate limiting | Verify local database-backed operation and delivery limits, concurrent consumption, expiry, correct scopes, HTTP retry responses and fail-closed behaviour. Local `rate-limit.test.ts`, `rate-limit-authorization.test.ts` and changed read/action tests. | Verification deferred |
| Data integrity | Verify household and plus-one relationships, independent section assignments, checklist changes, membership/account deletion and cascading behaviour. `guest-household-actions.test.ts`, `guest-household-integrity.test.ts`, `guest-section-assignment.test.ts`, `wedding-section.cascade.test.ts`, `account-deletion.service.test.ts`, `checklist-repository.test.ts`; local `wedding-deletion.repository.test.ts`. | Verification deferred |
| Database migrations | Verify Prisma schema/client generation, migration consistency, existing data compatibility and new rate-limit bucket creation on a suitable database. Review `prisma/schema.prisma`, `prisma/migrations/`, and the QA and production migration workflows. | Verification deferred |
| Error handling and response headers | Verify authentication and domain errors, safe generic failures, cache controls, limits (429/503), loading/error states and local security headers. Local `security-headers.test.ts`, changed `query-read-boundaries.test.ts`, `rate-limit.test.ts` and `delayed-loading.test.tsx`. | Verification deferred |
| Functional regression | Execute the standard Vitest suite and verify end-to-end behaviour for approved workflows including onboarding, dashboard, checklist, guest management, wedding switching, settings and invitations. Representative `smoke.test.ts`, `onboarding-actions.test.ts`, `dashboard-repository.test.ts`, `checklist-task.actions.test.ts`, `guest-section-ui.test.tsx`, `wedding-switcher.test.tsx`, `wedding-members-ui.test.tsx`. Confirm feature scope before final acceptance. | Verification deferred |
| PostgreSQL integration | Execute local `integration/workspace-invitation-concurrency.postgres.ts` and `integration/account-deletion-concurrency.postgres.ts` using the separate PostgreSQL Vitest configuration and an explicitly authorized disposable `TF_POSTGRES_TEST_URL`. Confirm migration and cleanup behaviour and concurrency outcomes. | Verification deferred |
| Static quality and build | Execute lint, TypeScript checking and the Prisma-generating Next.js build in an approved verification phase. Record tooling/environment requirements and actual results. | Verification deferred |
| Dependency advisories | Reassess dependencies after remediation commit `5ee1719`; establish current advisory results and outstanding exposure. | Not verified |
| Deployment and external services | Establish QA and production deployment configuration, Clerk and Resend settings, migration ordering, rollback arrangements, GitHub protections and smoke-check evidence. Inspect environment configuration without disclosing secrets. | Requires further investigation |
| Initial release acceptance | Confirm approved modules, acceptance criteria, placeholder treatment and any scope exclusions. | Requires further investigation |

The committed test configuration is `vitest.config.mts`; the local PostgreSQL configuration is `vitest.postgres.config.mts`. Existing npm scripts are defined in `package.json`. The repository contains `.github/workflows/migrate-qa.yml` and `.github/workflows/migrate-production.yml`, which target `develop` and `main` respectively. See the [architecture guide](08-architecture.md) for the implementation boundaries and deployment evidence.

## Risks and unresolved decisions

| Category | Current evidence |
| --- | --- |
| Known defects | No specific unresolved runtime defect or failed check was established during the documentation phases. Recover any outstanding defect records from the original hardening task before acceptance. |
| Unverified changes | Identity and deletion concurrency, invitation inbox, rate limits and migration, cache clearing and headers are present locally. Their operational behaviour requires the backlog checks. |
| Unresolved release scope | Several documented product modules remain placeholders. Their initial release priority and required acceptance criteria are unconfirmed. See the [roadmap](09-development-roadmap.md). |
| Operational uncertainty | Actual hosted configuration, applied migrations, required GitHub checks, data isolation controls beyond the application layer, rollback arrangements and deployment state are unverified. |

## Release decision

Release readiness remains unestablished. Confirm scope and required safeguards, resolve relevant known defects, complete approved verification, and record the release decision and supporting evidence. Update this document when risks, release requirements or verification outcomes change.
