---
name: placement
description: Use when proposing, adding, moving or reviewing a feature, rule, skill, check, fix or note, or when the user says agents must always or never do something, to decide whether it belongs in TJ's code, CI, a skill or another publisher.
---

# Placement

Owns where a feature, rule, skill, fix or note goes.

Before writing it, ask these in order and stop at the first yes. State the home and the question that chose it in one line, unasked.

1. **Can code produce or check its one right result?** TJ's code in [tjentic/tjentic](https://github.com/tjentic/tjentic), or a repository's own CI when it concerns only that repository.
2. **Is it a judgement only about developing TJentic?** A skill of this plugin.
3. **Is it a judgement that holds in any repository, whoever works there?** The tommystandards publisher that owns its subject, as `template:plugin-scope` says.
4. **Is it only about one user?** That user's personal publisher.

- Split what mixes both: the fixed step goes in code, and only the judgement in a skill.
- When code should do it and doesn't yet, record it as an item in the repository that should, and write no skill to stand in for it.
- When the request names a different home, say which question decides otherwise and where it goes instead, before writing anything there.
- `AGENTS.md`, `CLAUDE.md` and agent memory are never the home. Question 2 takes a TJentic rule that `template:plugin-scope` would put in a project's `AGENTS.md`.

```text
"Always make links in replies clickable" -> TJ's code. It was once put in a wellbeing standard.
"Never kill a process by a pattern matching your own shell" -> TJ's code. It was once drafted as a skill.
"Fail a design page under docs/" -> tjentic/tjentic's CI.
"Decide what to keep, redesign or retire from TJ Agents" -> tjentic:legacy.
"Test behaviour, not implementation" -> tommystandards/dev.
"Give me times in 24-hour format" -> that user's personal publisher.
```

## Check

Check that the home and its question were stated before anything was written, that no earlier question also answers yes, and that nothing with one right result was left to a skill, an instruction file or memory.
