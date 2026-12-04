---
name: delegate-sol
description: Use $delegate-sol to send a task, including an easy task, to a gpt-6.2-sol subagent with medium reasoning by default.
---

# Delegate to Sol

Delegate the task even if it is easy. Use `gpt-6.2-sol` with `medium` reasoning by default. Honor explicitly requested settings, including a different effort. If you received a worker brief, do the work directly without delegating again.

Read the [shared Run and verify instructions](../delegate/SKILL.md#run-and-verify) relative to this skill. Apply them using the settings above.

If the sibling skill is absent in a standalone install, use this workflow:

1. Give each deliverable one owner and a brief with the workspace, base revision, scope, verification, and stop condition. Tell the worker to do the work directly. Run independent work in parallel and serialize overlapping writes or shared hardware.
2. Use native delegation and wait when the host permits the exact settings. If T3 Code requires `delegate_task`, follow host rules for `orchestrator_capabilities`, pass the resolved settings in `target` and `target.options`, and follow the returned continuation.
3. Check the reported assignment and cancel a running mismatch. Report the exact unavailable or mismatched setting and any host error. Wait for authorization before substituting or doing the assignment locally. If the assignment is hidden, report that it could not be verified.
4. Verify the delivered files or evidence and checks against the brief and revision. Report the outcome, checks, and gaps.
