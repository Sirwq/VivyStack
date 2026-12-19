# VivyStack

Four skills for Codex and Codex in T3 Code. Use them to trace repository behavior, assign a change to a subagent, or find instructions that waste context.

## Install

From the repository where you want to use VivyStack, run this with Git and Node.js installed:

```sh
npx --yes skills add Sirwq/VivyStack --agent codex --skill '*' --yes
```

This installs all four skills into the project's `.agents/skills/` directory. To install just one, replace `'*'` with its name, such as `scout`. Start a fresh Codex session in that project and type a prompt from the table below. Delegation requires access to the selected model and a host that can launch subagents.

## Skills and examples

| Skill | When to use it | Try this prompt |
| --- | --- | --- |
| [scout](skills/scout/SKILL.md) | Trace one source question with a read-only Terra low worker. Get an answer with file and line evidence. | `$scout Where does the CLI choose its config file when I omit the flag?` |
| [delegate](skills/delegate/SKILL.md) | Delegate to GPT-6.3 Astra with low effort for mechanical work, medium for focused implementation, or high for difficult diagnosis. | `$delegate Fix the config parser so it reports an empty port value. Add a regression test and run the parser tests.` |
| [delegate-sol](skills/delegate-sol/SKILL.md) | Send a task directly to GPT‑6.2 Sol. Medium reasoning is the default. | `$delegate-sol Review the staged parser change for regressions. Cite any finding and leave the files untouched.` |
| [context-audit](skills/context-audit/SKILL.md) | See which instructions loaded for a session, what overlaps, and how many tokens a proposed edit could save. | `$context-audit Which instructions loaded during this session? Suggest one safe cut and estimate the savings.` |

## Skill layout

Each skill lives in `skills/<name>/SKILL.md`. The folder name matches the YAML `name`, the `description` explains when to use it, and the body gives the workflow and the expected result. Keep examples in this catalog. Place supporting files alongside a skill when its workflow needs them.

VivyStack draws on the small, composable skills in [Matt Pocock’s collection](https://github.com/mattpocock/skills), the invocation catalog in [TStack](https://github.com/t3dotgg/tstack), and the dedicated skill directories in [Poteto’s PStack](https://github.com/cursor/plugins/tree/main/pstack).
