# 09 — Development roadmap

[Documentation index](README.md) · [Development status](10-development-status.md) · [Launch readiness](11-launch-readiness.md)

Baseline: 23 December 2026. This roadmap records established implementation milestones and remaining scope from the product specifications, Git history and the [architecture inspection](08-architecture.md). Milestones describe implementation evidence; verification and deployment are tracked separately.

## Established milestones

| Milestone | Evidence |
| --- | --- |
| Authentication, onboarding and wedding database foundation | Existing Clerk integration, Prisma models, onboarding and workspace flows. |
| Guest and household integrity | `49cb495` — enforce household and plus-one integrity. |
| Wedding sections and guest assignments | `ed2e371` — wedding sections PR merge; `977e51a` — independent plus-one section assignments. |
| Checklist browsing and task management | `5ca0f37`, `223a625` — task editing, deletion and checklist browsing. |
| Account deletion and Tied Forever branding | `c2d176a` — account deletion hardening and branding refresh. |
| Workspace member invitations and membership UI | `6448946` — member invitations and members UI. |
| Client query workspace views | `2ec91da` — query-backed dashboard, checklist and guests. |
| Phase 1–4 release-readiness hardening | `dc22f18` — commit with this exact historical phase label, covering release-readiness changes across the application. |
| Dependency security advisory remediation | `5ee1719` — dependency remediation commit; current advisory status requires verification. |

The historical application Phase 1–4 plan is distinct from the current AI-assisted workflow setup phases. Individual historical phase names, deliverables, approval decisions and verification records are unavailable in the inspected evidence. The aggregate commit label is preserved without reconstructing individual phases.

## Current implementation progress

| Product area | Observed implementation state |
| --- | --- |
| Authentication, onboarding, wedding workspaces and membership | Working implementation exists in committed code; additional identity and access hardening is in progress. |
| Dashboard and checklist | Implemented views and data flows; regression verification and exact requirement coverage remain outstanding. |
| Guests, households, plus-ones, tags and sections | Implemented management flows; integrity and isolation verification remain outstanding. |
| Settings and account lifecycle | Existing general, location, member, section and account management flows; full settings coverage unresolved. |
| Workspace member invitations | Committed token-based workflow; recipient inbox and concurrency/security improvements are currently uncommitted. |
| Budget, suppliers, guest invitations, RSVPs, seating, timeline, registry, documents and notes | Placeholder routes; release priority unresolved. |
| Venue | Included in the product specifications; wedding location settings exist, and full venue management coverage requires assessment. |

Current application work focuses on authentication and invitation hardening, account lifecycle concurrency, access-aware cache behaviour, security headers and database-backed rate limiting. The changes and supporting test sources are present in the working tree. See [development status](10-development-status.md) for the current checkpoint.

## Release scope and future development

- **Full documented product scope:** [01 — Product overview](01-product-overview.md) defines the intended Version 1 MVP as dashboard, checklist, guests, RSVP management, budget, suppliers, venue, timeline, seating, registry, documents, notes and settings. [02 — Functional requirements](02-functional-requirements.md) and [03 — Page specifications](03-page-specifications.md) elaborate the requirements.
- **Approved initial release scope:** a confirmed initial release feature list and acceptance criteria have not been recovered from repository evidence. The historical release-readiness commit establishes prior hardening activity. It does not establish the approved feature list or launch decision.
- **Unresolved release priority:** the placeholder domains, venue coverage and remaining requirements within implemented modules need an explicit scope decision. Their inclusion in the documented MVP establishes intended product functionality. Initial release eligibility and sequencing remain unresolved.
- **Future development:** the product overview explicitly excludes online payments, supplier marketplace, AI planning assistance, calendar integrations, email automation, SMS and native mobile apps from the initial product release. Current transactional workspace invitation email is already part of the implementation. Broader integrations, guest-facing experiences and advanced collaboration are potential later capabilities; no delivery commitments are recorded.

## Outstanding technical requirements and dependencies

| Requirement | Dependency or unresolved information |
| --- | --- |
| Complete the current security-hardening work and establish its verification outcome | Approved review and verification scope; applicable intended behaviours and outstanding defects need confirmation. |
| Verify migrations and concurrent database operations | Explicit disposable PostgreSQL environment for the new integration tests, plus approved migration verification. |
| Establish release quality gates and operational readiness | [Launch readiness backlog](11-launch-readiness.md), confirmed CI and GitHub environment protections, deployment configuration and release authorization. |
| Complete initial release feature coverage | Approved release scope, requirement-level gap assessment and task approval. |
| Evaluate verified Clerk webhook synchronization | Identified future implementation direction in committed code; scope and delivery timing unresolved. |

No verified execution failure is established by the current documentation work. Missing release scope, historical context and verification evidence prevent a release-readiness determination. Dates, feature sequencing and new implementation decisions require approval.

## Maintenance

Update this roadmap when scope or meaningful milestones change. Record detailed active work in approved [task records](tasks/README.md) and current progress in [development status](10-development-status.md).
