---
name: tied-forever-handoff
description: Save a concise Tied Forever continuation checkpoint in repository documentation. Use when ending or transferring active work or reaching a meaningful development checkpoint.
---

# Save a development handoff

**Inputs:** Current Git context, approved task and its progress, decisions, constraints, verification evidence and blockers.

**Output:** Updated handoff and any materially affected continuity documents with the precise next action and approval status.

1. Follow [AGENTS.md](../../../AGENTS.md). Inspect current branch, HEAD and working-tree status; reconcile relevant task progress and prior findings.
2. Update [HANDOFF.md](../../../docs/HANDOFF.md) with the current objective, date, Git context, approved task, completed and outstanding work, decisions, constraints, relevant paths, verification performed or deferred, blockers and precise next action. Identify any approval or clarification needed before continuation.
3. Update [development status](../../../docs/10-development-status.md) when materially changed, the active task record when applicable, and [launch readiness](../../../docs/11-launch-readiness.md) when risks or verification requirements/results change. Follow the [maintenance policy](../../../docs/README.md#documentation-maintenance).
4. Keep the handoff short by linking detailed records and replacing obsolete context. Distinguish implementation, review, verification and release states; preserve uncertainty and avoid recording secrets.

Stop once the continuation checkpoint is accurately recorded. This skill saves context; application implementation, verification execution and automatic Git staging, commits or pushes are outside its scope.
