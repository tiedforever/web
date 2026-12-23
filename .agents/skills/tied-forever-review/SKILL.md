---
name: tied-forever-review
description: Independently review scoped Tied Forever code changes through read-only static inspection. Use for actionable findings against acceptance criteria and existing behaviour.
---

# Review code changes

**Inputs:** Review scope, relevant diff or revision range, and task acceptance criteria or intended behaviour.

**Output:** Prioritized actionable findings with severity, file and line, explanation, recommended correction, and review limitations.

1. Follow [AGENTS.md](../../../AGENTS.md). Establish the intended scope; ask for clarification if the target or criteria are materially unclear.
2. Inspect the relevant changes and surrounding code using read-only operations. Consult relevant requirements and [architecture](../../../docs/08-architecture.md) via the [documentation index](../../../docs/README.md) as needed.
3. Compare implementation with acceptance criteria and existing behaviour. Evaluate correctness, security, authorization, tenant isolation, concurrency and regression risks.
4. Prioritize findings by practical impact. Distinguish defects supported by source evidence from possible risks requiring further investigation. Include severity, location, explanation and recommended correction. Omit style-only or speculative findings unless they have significant practical consequences.
5. Report findings and limitations, including any missing evidence or unexecuted checks. If no actionable findings are identified, state the reviewed scope and remaining uncertainty.

Stop at the review report. Keep the entire review read-only; do not modify application or documentation files, execute tests or builds, repeat reviews of unchanged code, or claim static review proves runtime correctness. Remediation requires separately approved implementation work.
