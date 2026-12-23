# Development handoff

Last updated: 23 December 2026.

## Current objective

Repository workflow setup and the Phase 8 independent review are complete. The workflow is approved for adoption. The next step is a separately authorized workflow-only Git checkpoint.

## Git context

- Branch `security/auth-invitation-hardening`, HEAD `5ee1719` (dependency advisory remediation), following `dc22f18` (historical Phase 1–4 release-readiness hardening).
- At finalization, the original working tree contained uncommitted authentication, account deletion, invitation inbox, rate limiting, cache, header, Prisma migration and test changes. Preserve them separately from the 29 workflow files. Reconcile the actual branch and working tree before continuing.
- Existing `develop`/`main` QA/production migration strategy applies. No live remote or deployed state has been verified.

## Approved task and progress

Phase 8 completed the independent static review. Finalization aligned staging approval with the Git checkpoint policy and identified the workflow-only files. The [development status](10-development-status.md#outstanding-decisions-and-blockers) records pending operational confirmations, including runtime discovery of the six skills and ChatGPT repository access.

Further application implementation is blocked until the original application hardening plan and its approved acceptance criteria are restored. Link the recovered [task record](tasks/README.md) here. Do not infer approved scope from the working-tree changes.

## Relevant context

- [Documentation index](README.md) — locate specifications and document authority.
- [Development status](10-development-status.md) — project checkpoint and distinct development states.
- [Roadmap](09-development-roadmap.md) — milestone evidence and unresolved release scope.
- [Launch readiness](11-launch-readiness.md) — deferred verification requirements.
- [Architecture](08-architecture.md) — committed implementation and local hardening differences.
- [Task convention](tasks/README.md) — record approved work when detailed context is needed.
- [Development workflow](12-development-workflow.md) — GitHub conventions, proposed quality gates and protections.
- [Deployment](13-deployment.md) — existing migration triggers, proposed release procedure and unresolved infrastructure details.

For application hardening, relevant source paths include `src/server/auth/`, `src/server/security/`, `src/server/services/workspace-invitation.service.ts`, `src/server/services/account-deletion.service.ts`, `app/account/invitations/`, `src/components/providers/query-provider.tsx`, `prisma/migrations/20261223140000_add_rate_limit_buckets/` and `tests/integration/`. Inspect only the files pertinent to the next approved task.

## Constraints and verification

Follow root `AGENTS.md`. Workflow review was static. Existing migration workflows are unchanged and new CI remains a proposal. Application tests, builds, linting and type-checking remain deferred pending separate authorization. Application verification and release readiness are unestablished.

## Next action

Await explicit approval for the [workflow-only checkpoint](12-development-workflow.md#git-checkpoints-and-pull-requests), including any worktree creation, staging and commit. Recheck the selected paths and diffs before staging. Preserve the application branch and working tree.
