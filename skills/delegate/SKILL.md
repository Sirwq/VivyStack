---
name: delegate
description: Use whenever the user asks to delegate work or launch subagents, including “delegate 6.3”, “use agents”, “делегируй” and “подключи агентов”. Default to GPT-6.3 Astra with effort matched to the task.
---

# Delegate

Keep simple work local when delegation is optional. Treat `$delegate` as an explicit request to delegate. If you received a worker brief, do the assigned work directly and return the evidence to the parent.

## Choose the assignment

Default to GPT-6.3 Astra. Resolve “6.3” to `gpt-6.3-astra`. Choose the lowest effort that fits the deliverable. Apply explicit user settings first and fill in missing settings from these defaults.

| Work | Model | Effort |
| --- | --- | --- |
| Bounded fact gathering, candidate scouting, or mechanical work with a clear check | `gpt-6.3-astra` | `low` |
| Focused implementation or debugging with known boundaries and checks | `gpt-6.3-astra` | `medium` |
| Difficult diagnosis, cross-module changes, or review with significant ambiguity or risk | `gpt-6.3-astra` | `high` |

When `$scout` is requested, use its dedicated read-only workflow and its `gpt-6.1-terra` / `low` default. Keep any explicitly requested scouting model or effort.

## Run and verify

1. Give each deliverable one owner. Send a self-contained brief with the workspace, base revision, allowed files or artifacts, constraints, verification commands or evidence, and a stop condition. Tell the worker to do the work directly without delegating and report the outcome, checks, and gaps.
2. Run independent assignments in parallel. Serialize overlapping writes and checks on shared hardware. Use the host's checkout mechanism when isolation is needed and choose a base that includes any required commits.
3. Use native delegation and wait when the host permits the exact provider, model, effort, and settings. In T3 Code, use `delegate_task` when required by the host, including for another provider, a managed worktree, or background work. Follow host rules for `orchestrator_capabilities`, pass the resolved settings in `target` and `target.options`, and follow the returned continuation.
4. Check the host-reported assignment when available. If a route, model, or effort is unavailable or rejected, report the exact requested setting and the host's error. If the assignment differs, cancel it when still running and report the mismatch. Wait for authorization before substituting a setting or doing that assignment locally. If the host omits the assignment, say it could not be verified.
5. Check the result against the brief. Inspect the changed files or cited lines and confirm the reported checks apply to the delivered revision. Report the outcome, verified evidence, and remaining gaps.
