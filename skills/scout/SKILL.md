---
name: scout
description: Use $scout to delegate a small, read-only source investigation and return a concise answer with file and line evidence. Use it to trace behavior, locate an implementation, or check a specific claim in a repository.
---

# Scout

Turn the request into one focused question. Give the child the workspace path, the relevant scope or starting clue, and any revision the user specified. Use the current checkout when no revision is specified. Read a pinned revision in place with Git, for example with `git show <revision>:<path>`.

## Send one child

Default to exactly `gpt-6.1-terra` with `low` reasoning. Honor explicit user overrides.

- **T3 Code** — Use `orchestrator_capabilities` as directed by the host to resolve the exact model and reasoning option. Start one `delegate_task` with the resolved provider and model in `target` and the selected reasoning option in `target.options`. Pass the brief in `task` and follow the tool's returned continuation.
- **Native Codex** — Use `spawn_agent` with `fork_turns: "none"`, `model: "gpt-6.1-terra"`, and `reasoning_effort: "low"` unless the user overrides the model or effort. Wait for that child.

Use the route the host permits. If the route, exact model, or reasoning setting is unavailable or rejected, report what failed and which setting was requested. Stop and let the user choose a different setting or authorize a local lookup. Use the host's reported assignment when available. If it differs from the requested assignment, stop the child with the host's cancellation control if it is still running and report the mismatch.

## Keep the brief small

Send a self-contained question and include these instructions in the child brief:

> You are the scout child. Investigate directly and read only. Do not invoke Scout again, delegate, edit files, run builds or tests, or change the checkout. Start with the named path, symbol, or error string. Run up to three targeted searches and read the relevant portions of up to six files. Follow the active caller, fallback, or error branch when it affects the answer. Stop when you have enough evidence or reach the limit. In at most 90 words, answer the question with repository-relative file and line references for each claim. State which part you could not verify and what evidence is missing.

If you receive the child brief, do the investigation yourself and return the evidence to the parent.

## Return the answer

Check that the cited lines exist in the requested revision or checkout and support each material claim. Preserve details the question depends on, including precedence, order, and error conditions. Aim for 90 words. Lead with the answer and place citations beside the claims they support. Use clickable file links when supported and include the revision when the answer is pinned. End with any unresolved point and the missing evidence. If the child returned no usable evidence, report the gap within the original scope.
