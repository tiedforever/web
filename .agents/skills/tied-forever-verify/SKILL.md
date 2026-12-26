---
name: tied-forever-verify
description: Execute explicitly authorized targeted or release-wide verification for Tied Forever and record actual results. Use when the user has approved check execution.
---

# Verify development or release readiness

**Inputs:** Explicit authorization to execute checks, targeted or release-wide scope, relevant acceptance criteria, and any required safe environment or test data.

**Output:** A concise evidence-based verification report and relevant documentation updates with check outcomes, failures and remaining requirements.

1. Follow [AGENTS.md](../../../AGENTS.md). Confirm execution authorization and scope. Invocation or implementation completion alone does not authorize additional checks. Stop and clarify missing authorization, scope or essential environment requirements.
2. Read the relevant approved task criteria and [launch readiness](../../../docs/11-launch-readiness.md). Identify actual existing commands from repository configuration. Confirm a suitably isolated, explicitly authorized disposable database for PostgreSQL integration or destructive database checks.
3. Establish an efficient execution order based on prerequisites and the authorized checks. Execute the required checks within scope, reusing valid evidence for unchanged checks where applicable.
4. Investigate actual failures using relevant logs and source. If fixes are already authorized, implement them within that scope and rerun affected checks; otherwise record the failure and remediation needed. Stop for approval when a fix, environment change or additional check would exceed scope.
5. Record actual outcomes with revision, working-tree context, environment, date, command and evidence. Update the applicable [launch readiness](../../../docs/11-launch-readiness.md), task, status or handoff records according to the [maintenance policy](../../../docs/README.md#documentation-maintenance). Distinguish deferred, failed and passed checks accurately.

Do not initiate verification automatically after implementation, invent results, bypass CI, deploy, merge or modify production systems. Report release readiness only when required release criteria and safeguards are satisfied with recorded evidence. Stop after authorized checks and evidence updates, or when blocked by an unresolved prerequisite.
