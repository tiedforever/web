---
name: tied-forever-resume
description: Resume approved Tied Forever development from the repository handoff and current Git state. Use for session continuation; use planning for new or undefined tasks.
---

# Resume development

**Inputs:** Current user request, repository handoff, and relevant approved task record if available.

**Output:** A concise reconciled checkpoint, blockers and next action, followed by continuation when that action is approved and sufficiently defined.

1. Read [AGENTS.md](../../../AGENTS.md) and [HANDOFF.md](../../../docs/HANDOFF.md). Apply the repository working agreements throughout.
2. Inspect the current branch, HEAD and working-tree status using read-only Git commands. Inspect relevant diffs or recent history only when needed to reconcile the handoff.
3. Identify the approved task and read its record if present. Use the [documentation index](../../../docs/README.md) to consult additional context only where necessary.
4. Compare the handoff with actual repository state. Identify completed work, discrepancies, unresolved blockers and the precise next action. Treat the current user's instructions as the authority for task approval.
5. Continue an already approved and sufficiently defined action within its existing scope and execution permissions. When the action or its approval is unclear, stop and request clarification.

Avoid a repeat repository audit, automatic verification, unrelated tasks and automatic invocation of other skills. Preserve existing working-tree changes.
