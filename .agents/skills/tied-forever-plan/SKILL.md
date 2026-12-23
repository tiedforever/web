---
name: tied-forever-plan
description: Turn a Tied Forever requirement or user request into a bounded implementation task. Use for planning, acceptance criteria and scope decisions before implementation.
---

# Plan a development task

**Inputs:** Requested outcome, relevant requirements, known constraints and available task or issue context.

**Output:** A concise implementation task proposal or approved task record with scope, exclusions, acceptance criteria, dependencies, verification and outstanding decisions.

1. Follow [AGENTS.md](../../../AGENTS.md). Establish the desired outcome, approval status and constraints from the user's request.
2. Use the [documentation index](../../../docs/README.md) to locate relevant product specifications. Consult [architecture](../../../docs/08-architecture.md) and relevant existing implementation to establish dependencies, boundaries and existing functionality.
3. Evaluate architectural implications and material risks. Identify discrepancies between requirements and implementation and decisions needing approval, including significant architectural changes.
4. Define a bounded scope, explicit exclusions, measurable acceptance criteria, dependencies and required verification. Keep implementation and verification authorization distinct.
5. Use the [task template](../../../docs/templates/task.md) and [task convention](../../../docs/tasks/README.md) when creating an approved task document. Link an existing GitHub issue if available. Record the approval state accurately.

Stop at the planning outcome and outstanding approval questions. Application implementation, verification execution, invented requirements and unrelated documentation changes are outside this skill's scope.
