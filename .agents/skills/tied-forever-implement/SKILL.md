---
name: tied-forever-implement
description: Implement an approved Tied Forever development task with focused static review and deferred executable verification. Use when scope and acceptance criteria are sufficiently defined.
---

# Implement an approved task

**Inputs:** Approved task scope, acceptance criteria and relevant task specification or explicit user instructions.

**Output:** Scoped implementation changes, appropriate test source changes, concise static-review findings, known defects and outstanding verification requirements.

1. Follow [AGENTS.md](../../../AGENTS.md). Read the approved task specification when present and confirm the implementation boundaries. Stop for clarification if approval or material scope is missing.
2. Inspect relevant source, tests and working-tree changes. Consult [architecture](../../../docs/08-architecture.md) and the relevant requirements via the [documentation index](../../../docs/README.md) when the task needs them.
3. Implement the approved scope using existing conventions. Preserve unrelated changes and functionality. Add or update appropriate test sources without executing them.
4. Perform a focused static review against the acceptance criteria. Address in-scope issues; record known defects, limitations and outstanding verification.
5. Update affected documentation according to the [maintenance policy](../../../docs/README.md#documentation-maintenance), including the active task or handoff when applicable. Summarize implementation, review, verification and release states separately.

Do not automatically run tests, builds, linting, type-checking or development servers. If safe continuation requires immediate execution, stop and request verification approval. Do not expand scope, start an independent review or automatically invoke other skills.
