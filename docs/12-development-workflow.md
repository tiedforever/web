# 12 — Development workflow

[Documentation index](README.md) · [Deployment](13-deployment.md) · [Launch readiness](11-launch-readiness.md)

## Branching and task ownership

The existing branch strategy remains in place. Use `feature/<description>`, `fix/<description>` and `security/<description>` for scoped work; integrate approved changes into `develop` for QA and promote approved releases to `main` for production. Existing branches and work in progress must be preserved. Obtain approval for branch changes that would affect active work and follow the root `AGENTS.md` rules for Git operations.

GitHub Issues track requests, defects, priority, ownership and work status. The repository's [task records](tasks/README.md) hold detailed implementation context for approved or actively planned work. Link the issue and task record when both exist; keep tracking status in GitHub and the implementation specification in the task record. A lightweight request can be managed in an issue alone when it already establishes sufficient approved scope and acceptance criteria.

Use the [feature request](../.github/ISSUE_TEMPLATE/feature_request.md) and [bug report](../.github/ISSUE_TEMPLATE/bug_report.md) templates for new issues. Creating an issue or task proposal does not itself approve implementation.

## Development lifecycle

| Stage | Working agreement | Relevant skill |
| --- | --- | --- |
| Resume | Reconcile the [handoff](HANDOFF.md), actual branch and approved task. | `$tied-forever-resume` |
| Plan | Establish scope, acceptance criteria, exclusions, dependencies and verification. Obtain required decisions. | `$tied-forever-plan` |
| Implement | Change only approved functionality; update appropriate test sources and perform focused static review. Record deferred checks. | `$tied-forever-implement` |
| Independent review | Inspect a defined diff against acceptance criteria, record actionable findings and review limitations. Resolve material findings through approved implementation. | `$tied-forever-review` |
| Verify | Execute authorized targeted or release-wide checks, investigate failures and record evidence in [launch readiness](11-launch-readiness.md) and applicable task records. | `$tied-forever-verify` |
| Handoff | Save a concise checkpoint and next approved action. Update affected records at meaningful progress points. | `$tied-forever-handoff` |

Invoke skills independently, following the [skill index](README.md#repository-local-development-skills) and the repository working agreements. Implementation, static review, executable verification and release readiness remain distinct states.

### Git checkpoints and pull requests

- Keep commits focused on one approved change or meaningful checkpoint. Use descriptive commit messages and reference the task or issue when applicable. Review the intended staged diff and preserve unrelated working-tree changes.
- Obtain approval before staging as part of an approved commit, committing, pushing, merging or deploying. Confirm the target branch and expected consequences, including possible migration triggers, before an integration or release action.
- Use draft pull requests to share incomplete work and outstanding decisions. Use the [pull request template](../.github/pull_request_template.md) to record scope, acceptance criteria, review findings, verification evidence or deferrals, and migration or release implications. A ready-for-review PR invites review; it establishes neither verification completion nor release approval.
- Arrange an independent focused review of the relevant change set. Revisit affected code after substantive fixes; avoid reviewing unchanged code repeatedly. Record the review and material findings. An AI-assisted static review can inform the human decision, but GitHub approval status must reflect actual eligible reviewers and repository rules.

### Verification and integration

During implementation, do not automatically execute local tests, builds, linting, type-checking or development servers. Create or update test sources as appropriate and document outstanding verification. If immediate execution is necessary for safe continuation, request approval first. Existing required checks and release safeguards continue to apply.

Before integration into `develop`, resolve material review findings, establish the required integration verification and migration safety, and obtain approval to merge. The existing QA migration workflow may run on the resulting push. Confirm QA behaviour and record any deployment or migration outcomes before approving promotion.

Before merging to `main` or deploying a release, confirm the approved initial release scope, complete required verification against the candidate revision and environment, resolve material findings, establish migration and recovery readiness, and obtain explicit release approval. Deferred checks that are required for release must be completed before the release decision. After authorized release, record actual migration, deployment and smoke-check results. See [deployment](13-deployment.md) for observed triggers and operational unknowns.

## ChatGPT, Codex and Obsidian collaboration

The repository is the shared knowledge base. ChatGPT supports product planning, requirements clarification, architectural discussions, review of implementation reports and focused Codex task prompts. Codex handles repository investigation, implementation, independent code review, authorized verification and persistent documentation updates. Obsidian edits the same Markdown files locally; GitHub tracks work and hosts the repository revisions that have been published with approval.

ChatGPT Projects can organize planning conversations and use authorized GitHub content when the connection is available. Repository-local Codex skills are not automatically installed as ChatGPT web skills. GitHub access does not include uncommitted local changes or unpublished commits. For local progress, provide the current [HANDOFF.md](HANDOFF.md) and only relevant task records, excerpts or diffs. Identify the branch and revision and distinguish local state from published evidence. Avoid uploading credentials or maintaining a second copy of the specifications as an ongoing knowledge base.

### Context transfer

| Transition | Include or update |
| --- | --- |
| ChatGPT plan → Codex | Approved outcome, task reference, relevant requirements, scope/exclusions, acceptance criteria, decisions and verification authorization. Use the [task template](templates/task.md) when detailed task context is needed. |
| Codex report → ChatGPT | Current handoff, task reference, files changed, material decisions, findings, blockers and separate implementation/review/verification/release states. |
| Fresh session | Start with [HANDOFF.md](HANDOFF.md) and relevant approved task; reconcile Git state before continuing. |
| Obsidian documentation update | Edit the existing canonical file under `docs/`, follow the [maintenance policy](README.md#documentation-maintenance), and preserve relative links. Record material decisions with the existing decision template. |
| Independent review → implementation | Transfer review scope/revision, severity, file locations, actionable findings and limitations; arrange approved remediation and record unresolved findings. |
| Approved verification | State explicit permission to execute, targeted or release-wide scope, applicable checks and environment. Return actual evidence and update [launch readiness](11-launch-readiness.md) and the handoff as applicable. |

Use the [manual integration setup](README.md#manual-integration-setup) and existing skill guidance for each environment. Account configuration and runtime skill discovery require separate confirmation.

## Proposed CI quality gates — approval required

The repository currently contains migration workflows for `develop` and `main`. The following CI proposal is documentation only. Existing workflows and checks remain in effect. Final job definitions, triggers, required status names and GitHub rules require explicit approval before implementation.

### Checks and dependencies

The commands below describe candidate checks, using the existing scripts where available. None were executed during this phase.

| Gate | Candidate execution | Dependencies and purpose |
| --- | --- | --- |
| Dependency setup | `npm ci` | Pinned lockfile and an agreed compatible Node.js version. Migration workflows currently use Node.js 20. Cache downloaded npm packages. |
| Prisma client preparation | `npx prisma generate` | Prisma configuration requires a suitable `DIRECT_URL` value at configuration time; use isolated CI configuration. Generate the client before checks that import it. The build script also generates it. |
| Lint | `npm run lint` | Existing ESLint configuration. |
| Type checking | `npx tsc --noEmit` | Existing TypeScript configuration and generated types. There is no dedicated type-check script. |
| Unit and functional tests | `npm test` | Existing Vitest suite, including action, repository and UI tests. Additional end-to-end/manual acceptance may be necessary for release. |
| PostgreSQL integration | `npx vitest run --config vitest.postgres.config.mts` | Separate local configuration and new concurrency tests currently present in the uncommitted working tree; CI adoption depends on their approved integration. Use an explicitly disposable PostgreSQL instance and the required `TF_POSTGRES_TEST_URL`; no QA or production database credentials. |
| Production build | `npm run build` | Existing Prisma-generating Next.js build. Identify required build-time Clerk, database and application-origin configuration; use appropriate non-production values or isolated services. |
| Migration verification | Review schema and migration changes; exercise `prisma migrate deploy` on an isolated database with an appropriate prior schema/data baseline | Verify applicable clean-install and upgrade paths, constraints and data compatibility, and migration ordering. This check must never use the QA or production migration secrets. Exact fixture and upgrade procedure need approval. |

### Suggested trigger strategy

| Event | Proposed checks |
| --- | --- |
| Feature, fix or security branch push without ready PR | No new automatic full suite. Optional explicitly requested targeted CI when useful, subject to existing checks. |
| Draft PR | Defer routine expensive checks during active implementation; allow explicitly requested targeted checks. |
| PR becomes ready for review targeting `develop`, or new candidate changes arrive | Run lint, type checking and standard tests. Run production build for the integration candidate; run PostgreSQL integration and migration verification when database, concurrency or related security changes require them. Ensure a result is reported for applicable required gates even when a draft or change filter excludes work. |
| Approved `develop` integration | Establish evidence for the integrated revision, reusing exact equivalent candidate results where valid; run affected gates again for materially changed code or integration context. Confirm QA migration and QA smoke/acceptance checks as applicable. |
| Release PR to `main` | Require lint, the type check, standard suite, PostgreSQL integration, production build, applicable migration verification and release acceptance evidence against the actual candidate. Require review and QA evidence. No full-suite rerun for an identical validated candidate and equivalent environment solely because approval is requested. |
| Production release approval | Review candidate-specific evidence, outstanding risks, migration safety and rollback/recovery readiness. Approve the merge explicitly; existing production migration triggers remain unchanged. Verify actual deployment outcome afterward. |

Run checks on the revision relevant to the merge, including merge-result effects where applicable. A previous check is reusable only when revision, configuration, dependencies and relevant environment are equivalent and the evidence remains valid under required branch rules. Changes to shared dependencies, Prisma configuration or security boundaries may require broader coverage than a narrow changed-path filter. Configure stable gate names and explicit applicable/skipped outcomes so required checks cannot be silently omitted or left pending. Existing required checks must not be bypassed.

### Cost, trade-offs and safeguards

- Deterministic CI consumes runner time, database service resources, dependency downloads and potential hosting/CI quota. It does not inherently consume AI model tokens. AI usage arises from agent sessions that inspect failures, plan fixes or interpret results; it is a separate cost.
- Draft deferral and cancellation of superseded pending CI runs reduce redundant execution. Cache dependencies and reuse artifacts only with appropriate revision and configuration keys. Do not cancel or interrupt the existing migration workflows as part of this proposal.
- Ready-PR checks detect failures before integration, while database and production build checks provide stronger coverage at greater runtime cost. Path-based selection saves time but can miss indirect changes, especially across shared authentication and data layers. Release-wide required checks should cover the final candidate.
- Use least-privilege runner permissions, isolated test services, non-production configuration and a strategy that keeps deployment secrets out of PR jobs and untrusted code. The current integration tests require disposable database access; verify that the eventual CI service and cleanup model meet that requirement.

Before enabling CI, approve the trigger matrix, exact required status names and skip semantics, Node.js and dependency caching strategy, safe build configuration, integration test availability and disposable database setup, migration verification fixtures, QA deployment ordering, and expected runner/AI usage. Verify any live existing checks before selecting final protections.

## Proposed branch protection — approval required

These are recommended settings for assessment against the live GitHub repository. Local branch and workflow evidence does not establish protection, ruleset or environment settings.

| Control | `develop` | `main` |
| --- | --- | --- |
| Direct pushes / pull requests | Require PRs for approved development integration; restrict direct pushes. | Require PRs for approved releases from `develop`; restrict direct pushes. Confirm source-branch policy enforcement separately. |
| Required checks | Require approved integration gates and applicable migration-safety evidence before merge. | Require approved release gates, QA acceptance evidence and applicable migration verification before merge. |
| History protection | Block force pushes and branch deletion. | Block force pushes and branch deletion. |
| Review | Require independent review if eligible reviewers are available; record an approved solo-developer process when needed. Require resolution of material findings. | Require explicit release approval and applicable independent review. Resolve review conversations and material findings. |
| Bypass permissions | Keep exceptions narrow and explicitly governed; do not use bypass to avoid a failed gate. | Restrict exceptional bypass to an agreed recovery procedure with separately authorized action. |
| Migration and environment safeguards | Confirm QA environment, secret access and migration/deployment order; require safe migration evidence. | Consider a protected production environment, restricted deployment branches and eligible approval before production jobs. Verify how existing workflows and external hosting actually interact with that environment. |

For a solo developer, requiring another eligible human review may block routine merge if no such reviewer exists. Evaluate an explicit human decision on adopting a documented independent static-review record plus required CI and owner merge approval, or arranging an eligible second reviewer. An AI review alone does not satisfy a configured human GitHub review requirement. Do not disable existing protections to accommodate the workflow.

Inspect live repository rulesets, branch protections, required status checks, reviewer eligibility, bypass permissions, environment protection and hosting integration in a separately authorized assessment. The existing migration workflow jobs declare no GitHub `environment` binding. Production environment protection proposals therefore require deliberate future integration design; merely recommending an environment does not establish a migration approval gate. Leave the current migration workflows unchanged during this documentation phase.
