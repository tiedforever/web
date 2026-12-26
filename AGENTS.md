<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Tied Forever

These working agreements apply throughout the `tied-forever` repository.

## Development

- Work within the approved task scope and preserve unrelated functionality. Do not implement unrelated improvements.
- Follow the existing application architecture and coding conventions. Reuse existing logic and avoid unnecessary abstractions or dependencies.
- Ask for approval before significant architectural changes.

## Context and resource efficiency

- Inspect relevant files and reuse previous findings while they remain applicable. Avoid repeated repository-wide scans and repeating completed planning or investigations.
- Treat the existing numbered specifications in `docs/` as the canonical product requirements. Consult only the documents relevant to the current task.
- Use [the documentation index](docs/README.md) to locate relevant specifications, and consult [the architecture guide](docs/08-architecture.md) when working across application layers or boundaries.
- Keep persistent instructions and implementation reports concise. Avoid repeated reviews without a material reason.

## Development continuity

- Start normal continuation sessions with [HANDOFF.md](docs/HANDOFF.md) and any relevant approved task record. Consult status, roadmap, launch readiness, architecture and product specifications when the task needs them.
- Keep persistent project state current using the [documentation maintenance policy](docs/README.md#documentation-maintenance). Refresh the handoff when ending or transferring active work or reaching a meaningful checkpoint, and update only other records materially affected by the task.

## Verification

During implementation phases:

- Do not automatically run tests, builds, linting, type-checking or development servers. Create or update appropriate tests without executing them.
- Perform focused static review of relevant changes and document outstanding verification requirements. Avoid repeatedly reviewing unchanged code.
- If immediate verification is necessary for safe continuation, stop and request approval.

During explicitly approved verification phases:

- Execute the required checks, investigate actual failures and rerun affected checks after fixes.
- Record accurate results and identify outstanding checks. Never claim that an unexecuted check passed.

Report development states separately:

- **Implementation complete** — the agreed implementation scope is complete.
- **Code reviewed** — relevant changes have undergone static review.
- **Verification complete** — required verification checks have been executed and passed.
- **Release ready** — applicable release criteria and safeguards have been satisfied.

## Git and security

- Preserve existing uncommitted and untracked changes. Never revert, overwrite or discard unrelated work.
- Preserve the existing `develop` and `main` branching strategy. Do not automatically switch branches or stash changes.
- Obtain explicit approval before staging, committing, pushing, merging or deploying.
- Protect credentials and secrets. Preserve existing authentication, authorization and data isolation requirements.
- Do not bypass existing CI or release safeguards.

## Repository-local agent infrastructure

- Retain `CLAUDE.md` and its reference to `AGENTS.md`, the existing nine Prisma skills, `skills-lock.json` and existing skill symlinks. Keep the existing Prisma skills unchanged.
- Create all new custom skills exclusively in `.agents/skills/`. Keep custom agent instructions within this repository.
- Do not create or modify global skills, global agent instructions or user-level configuration.
- Keep this file focused on persistent working agreements. Place detailed reusable workflows in repository-local skills when introduced.
