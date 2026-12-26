# 10 — Development status

[Documentation index](README.md) · [Roadmap](09-development-roadmap.md) · [Launch readiness](11-launch-readiness.md) · [Handoff](HANDOFF.md)

Last updated: 23 December 2026.

## Current focus

- **Agent workflow setup** is complete through the Phase 8 independent review. The workflow is approved for adoption. The workflow-only Git checkpoint awaits separate authorization.
- **Application development:** existing work on `security/auth-invitation-hardening`, based on commit `5ee1719` (dependency advisory remediation). The working tree contains uncommitted application changes, new test sources and a rate-limit migration alongside the documentation work.

## Recent milestones

Committed work includes core planning and guest workflows, membership invitations, account deletion hardening, client query views and the historical Phase 1–4 release-readiness hardening (`dc22f18`). See the [roadmap](09-development-roadmap.md) for milestone evidence and product coverage.

## Application checkpoint

| Area | Current state |
| --- | --- |
| Auth, account lifecycle and invitations | Local hardening includes identity locking, a deletion guard and recipient inbox replacing token acceptance. |
| Workspace security and error handling | Local changes include rate-limit enforcement, cache access handling, response errors and security headers. |
| Data integrity | Rate-limit bucket migration and invitation/account concurrency work are present locally. |
| Remaining product features | Placeholder modules and outstanding requirements are recorded in the roadmap; initial release priority is unresolved. |

Implementation completion and full review of the in-progress application task are unconfirmed. The [architecture guide](08-architecture.md) records the observed implementation; relevant source and test files remain the evidence for current behaviour.

## Development states

| State | Agent workflow setup (Phase 8) | Application hardening |
| --- | --- | --- |
| Implementation complete | Repository workflow setup complete and approved for adoption. | Unconfirmed. Further implementation is blocked pending plan recovery. |
| Code reviewed | Phase 8 independent static workflow review complete. | Prior inspection established architecture; full change review is unconfirmed. |
| Verification complete | Partial. Static checks covered links, ignore rules, skills and templates. Operational confirmations remain open. | No passing verification evidence established; execution deferred. |
| Release ready | Not applicable. | Unestablished; release scope and required verification remain outstanding. |

## Outstanding decisions and blockers

- Before further application implementation, restore the original application hardening plan and approved acceptance criteria in a [task record](tasks/README.md).
- Follow the [manual integration guidance](README.md#manual-integration-setup) to confirm explicit discovery of all six custom skills in a fresh Codex session and ChatGPT read access to the intended repository and published revision. Both remain unverified.
- Local Obsidian settings show Templates enabled with the `templates` folder. Relative Markdown link preferences and interactive vault navigation remain unconfirmed.
- Confirm GitHub template availability after publication. CI and branch protection proposals still require separate approval.
- Recover or confirm the approved initial release scope and historical phase acceptance criteria. Arrange separately approved verification with a disposable PostgreSQL environment for integration checks.
- Establish live GitHub release safeguards, deployment and migration state before making release claims.
- No confirmed failing check or specific runtime defect was established during the documentation phases. The [release backlog](11-launch-readiness.md) records remaining evidence needs.

Update this snapshot after significant task progress. The [handoff](HANDOFF.md) records the immediate continuation context; [task records](tasks/README.md) provide approved task details when needed.
