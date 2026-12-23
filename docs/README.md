# Tied Forever documentation

Tied Forever is a collaborative wedding planning workspace for couples and the people helping them plan. This index connects the product requirements, application architecture and architectural decisions in the `tied-forever` repository.

## Product specifications

The seven numbered specifications are the canonical requirements and design references for the product.

| Document | Authority and purpose |
| --- | --- |
| [01 — Product overview](01-product-overview.md) | Product vision, target audience, scope and MVP success criteria. |
| [02 — Functional requirements](02-functional-requirements.md) | Intended functionality and capabilities across product areas. |
| [03 — Page specifications](03-page-specifications.md) | Intended page behaviour, navigation, user actions and access. |
| [04 — Data model](04-data-model.md) | Logical domain design, ownership and core entities. |
| [05 — Entity specifications](05-entity-specifications.md) | Entity-level business rules, fields and validation. |
| [06 — Database schema](06-database-schema.md) | Intended database design, constraints and storage relationships. |
| [07 — Entity relationship diagram](07-entity-relationship-diagram.md) | Relationships between entities, including ownership and cardinality. |

## Technical documentation

| Document | Purpose |
| --- | --- |
| [08 — Application architecture](08-architecture.md) | Current application structure, technology, security boundaries and implementation patterns. |
| [09 — Development roadmap](09-development-roadmap.md) | Established milestones, remaining product scope and unresolved release priorities. |
| [10 — Development status](10-development-status.md) | Concise project snapshot and development states. |
| [11 — Launch readiness](11-launch-readiness.md) | Release risks, verification requirements and recorded outcomes. |
| [12 — Development workflow](12-development-workflow.md) | GitHub task, branch, PR and release conventions, with proposed CI and branch protections awaiting approval. |
| [13 — Deployment and release operations](13-deployment.md) | Observed migration triggers, proposed release procedure and operational evidence needs. |
| [Development handoff](HANDOFF.md) | Rolling session continuity and the next approved-work checkpoint. |
| [Development task records](tasks/README.md) | Convention for detailed approved or actively planned task context. |
| [Task template](templates/task.md) | Reusable task scope, acceptance and verification format. |
| [Architectural decision records](decisions/README.md) | Index and convention for recording architectural decisions as they are made. |
| [Decision template](templates/decision.md) | Reusable format for new architectural decision records. |

## Documentation authority

The specifications describe intended requirements and design. Application code, the Prisma schema and migrations establish what is implemented in the relevant repository revision. Configuration describes intended execution and deployment behaviour. Actual runtime and deployed state require separate evidence.

When requirements and implementation differ, record the intended behaviour, observed implementation, evidence and any unresolved decision in the relevant task or documentation. Determine whether a change to the specification or implementation is warranted before resolving the discrepancy.

## Where to start

| Development task | Relevant references |
| --- | --- |
| Product scope or feature planning | 01 and 02 |
| UI, navigation or page permissions | 03 and relevant requirements in 02 |
| Business rules and validation | 05 and relevant domain information in 04 |
| Database relationships or migrations | 04–07 as applicable, plus the actual Prisma schema and migrations |
| Authentication, caching, service boundaries or deployment | 08 and the relevant implementation |
| Significant architecture change | 08, existing decisions and the decision template |
| Continue active work | Handoff and the relevant task record, if present |
| Project milestones or current progress | 09 or 10 |
| Release risks and verification | 11 and the relevant task |
| GitHub issues, PRs, integration or CI planning | 12 and the relevant task |
| Deployment, migration operations or recovery planning | 13 and 11 |

Consult the relevant documents for the task at hand. The repository's root `AGENTS.md` contains the persistent development agreements.

## Repository-local development skills

The six Tied Forever instruction-only skills live under `.agents/skills/` in the repository. Invoke one explicitly in a Codex session using `$skill-name` followed by the task details. Each skill follows `AGENTS.md` and uses the relevant persistent documentation for its own responsibility.

| Skill | When to use | Example invocation |
| --- | --- | --- |
| [tied-forever-resume](../.agents/skills/tied-forever-resume/SKILL.md) | Reconcile the handoff and continue approved work. | `$tied-forever-resume Continue the approved task from HANDOFF.md.` |
| [tied-forever-plan](../.agents/skills/tied-forever-plan/SKILL.md) | Define scope, acceptance criteria and verification needs in a task specification. | `$tied-forever-plan Draft a task for the requested guest filter change.` |
| [tied-forever-implement](../.agents/skills/tied-forever-implement/SKILL.md) | Implement a defined, approved task using static review and deferred verification. | `$tied-forever-implement Implement the approved task in the active task record.` |
| [tied-forever-review](../.agents/skills/tied-forever-review/SKILL.md) | Independently inspect changes against task criteria without modifying files. | `$tied-forever-review Review the invitation hardening diff against the agreed scope.` |
| [tied-forever-handoff](../.agents/skills/tied-forever-handoff/SKILL.md) | Save a concise continuation checkpoint and update affected records. | `$tied-forever-handoff Record the current checkpoint and next action.` |
| [tied-forever-verify](../.agents/skills/tied-forever-verify/SKILL.md) | Execute expressly authorized checks and record actual results in the verification backlog. | `$tied-forever-verify Run the approved targeted invitation tests and record results.` |

Use the skills independently as needed. Their repository-local `agents/openai.yaml` metadata disables implicit invocation in clients that support the setting. Skill selection does not grant additional scope or execution authorization.

Codex CLI and ChatGPT can differ in repository access, skill discovery and invocation support. Use a Codex session opened in this repository for local skill discovery. In ChatGPT or another environment without local skill discovery, provide the relevant skill file and task context explicitly if repository access is available, or attach the required documents. Skill links point outside the `docs/` vault and are intended for repository navigation; access to external vault files depends on the Obsidian environment.

## Documentation maintenance

| Document | Update when |
| --- | --- |
| Roadmap | Development scope or milestones change. |
| Development status | Significant task progress occurs. |
| Launch readiness | Release risks, requirements or verification results change. |
| Development workflow | Approved GitHub conventions, CI strategy or integration safeguards change. |
| Deployment | Observed infrastructure, deployment or recovery procedures change. |
| Handoff | Active work ends, transfers or reaches a meaningful checkpoint. Replace outdated session context. |
| Task records | Approved task state or scope changes. |
| Architecture and decision records | Architecture changes or a relevant decision is recorded or superseded. |
| Product specifications | Approved requirements change. |
| Documentation index | Navigation or document responsibilities change. |

Keep status and handoff concise and link to detailed records. Update only the documents affected by the change. A normal continuation session starts with the handoff and relevant task context; consult other documents as needed.

## Manual integration setup

Repository preparation is complete through Phase 7. The following steps require the user's device or account access and have not been performed or verified during this phase.

### Obsidian

1. In Obsidian, choose the option to open an existing folder as a vault and select `tied-forever/docs/`. Open this `README.md` as the dashboard.
2. In Files and links settings, choose Markdown links and relative link paths for new links.
3. Enable the built-in Templates core feature if needed, and set its template folder to `templates` (relative to the vault root). Use the existing [task](templates/task.md) and [decision](templates/decision.md) templates.
4. Use the same repository Markdown files for all updates. Git ignores `docs/.obsidian/` and `docs/.trash/`; project documentation remains eligible for version control. Skill and GitHub template links outside the vault can be opened in the repository instead.

### ChatGPT

1. Create a dedicated ChatGPT Project named **Tied Forever** for planning discussions. Keep canonical instructions and knowledge here in the repository; use chat prompts to point to current repository documents.
2. If GitHub access is available on your account, open ChatGPT Settings, find GitHub under Plugins, and follow the GitHub authorization flow. Select only the intended `tied-forever` repository. Use the connection in the Project when supported and confirm access with a read-only request for the published documentation index and its revision. See [GitHub connection guidance](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt) and [ChatGPT Projects guidance](https://help.openai.com/en/articles/10169521-projects-in-chatgpt).
3. For local unpublished work, supply the latest handoff and relevant task context directly. Replace stale snapshots when transferring context. Follow the [collaboration and context transfer conventions](12-development-workflow.md#chatgpt-codex-and-obsidian-collaboration).

Access varies by account, plan and interface. No account-level installation, permanent repository copy, synchronization service or global instructions are required for this workflow.

### Fresh Codex session

1. From the local `tied-forever` repository root, start a new session with `codex` using your existing installation.
2. Open `/skills` if supported, or use the `$` skill selector. Confirm all six names listed in the [skill index](#repository-local-development-skills) are available, along with the existing Prisma skills. If unavailable, check the current working directory, local skill paths, and client version before considering any changes. See [Codex skill invocation guidance](https://developers.openai.com/blog/eval-skills).
3. Confirm read-only discovery and context transfer with `$tied-forever-resume Read the handoff, reconcile Git state and report the next action only. Do not implement or execute checks.` Record missing skills or limitations for the final review. Runtime availability has not yet been verified.
