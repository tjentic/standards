---
name: legacy
description: Use when porting, rebuilding or reviewing anything TJ Agents did, reading or copying its code, or meeting a TJ Agents command, skill, rule, path or setting, such as .agents/repository.json, in a TJentic repository.
metadata:
  covers-files: ["**/.agents/repository.json"]
  covers-phrases: ["tj agents"]
  loads-on: {say: Port this from TJ Agents}
  not-on: {write: .agents/skills/tides/SKILL.md}
---

# TJ Agents code

Owns how TJentic uses TJ Agents, the tooling it replaces.

- Treat its code as a reference, not a template. Before rebuilding a capability, read its behaviour, tests, research and incidents, and keep what they proved.
- Decide for each part, its structure as well as its behaviour, whether to keep, redesign or retire it, and state each decision in the design or pull request.
- Treat a rule, design or citation whose only source is TJ Agents as unproven. Keep it only where a decision of Tommy's agrees, found as [tjentic:decisions](../decisions/SKILL.md) says, and list it for him where none settles it.
- Refactor code that moves to the repository's selected standards in the same change.
- Leave behind its hooks, injected environment, bot identity, `gh` and `git` wrappers, `tj approve`, configuration and data. Agents use the developer's own `gh` login, and a repository's settings live in `.tjentic/`. TJentic's own `tj approve` is separate, and only the developer approves with it.
- Flag a leftover TJ Agents command, skill or path for removal, naming its file, instead of following or repairing it.
- Delete this skill once no TJ Agents code is left.

```text
Porting the session reader:
keep      the transcript formats it handles, and their tests
redesign  its module layout and errors, to the selected Rust standards
retire    its session hooks

Asked to carry over "copy a module unchanged, then refactor it":
Instead of: a reworded version of the rule.
Answer: "Not carried over: `tjentic:legacy` says its code is a reference, not a template."
```

## Check

Check that each ported part has a stated keep, redesign or retire decision covering its structure, that no rule was kept on TJ Agents' word alone, that moved code meets the selected standards in this change, and that every TJ Agents leftover met was flagged and none was followed.
