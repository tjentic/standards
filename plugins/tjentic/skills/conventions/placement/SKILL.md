---
name: placement
description: Use when proposing, adding, moving or reviewing a feature, rule, skill, check, fix or note, or when the user says agents must always or never do something, to decide whether it belongs in TJ's code, CI, a skill or another publisher.
---

# Placement

Owns where a feature, rule, skill, fix or note goes.

Before writing it, ask these in order and stop at the first yes. On a yes to question 3, also ask what TJentic needs beyond the general rule, and put that in a skill of this plugin that applies the general one by name, as `tjentic:upgrades` does `dev:workarounds`. State the home and the question that chose it in one line, unasked.

1. **Can code produce or check its one right result?** TJ's code in [tjentic/tjentic](https://github.com/tjentic/tjentic), a repository's own CI when it concerns only that repository, or a publisher's own checker when it tests a rule that publisher owns.
2. **Is it a judgement only about developing TJentic, whoever works there?** A skill of this plugin. When it holds in only one TJentic repository, the skill's description and rule name that repository.
3. **Is it a judgement that holds in any repository, whoever works there?** The tommystandards publisher that owns its subject, as `template:plugin-scope` says.
4. **Is it only about one user?** That user's personal publisher.

- Split what mixes both: the fixed step goes in code, and only the judgement in a skill.
- When code should do it and doesn't yet, record it as an item in the repository that should, and write no skill to stand in for it.
- When the request names a different home, say which question decides otherwise and where it goes instead, before writing anything there.
- `AGENTS.md`, `CLAUDE.md` and agent memory are never the home. Question 2 takes a TJentic rule that `template:plugin-scope` would put in a project's `AGENTS.md`.

```text
"Always make links in replies clickable" -> TJ's code.
"Never kill a process by a pattern matching your own shell" -> TJ's code.
"Regenerate the store's schema file when a migration changes" -> tjentic/tjentic's CI.
"Decide what to keep, redesign or retire from TJ Agents" -> tjentic:legacy.
"Test behaviour, not implementation" -> tommystandards/dev.
"Explain a new idea to me with an example first" -> that user's personal publisher.
```

## Check

Check that the home and its question were stated before anything was written, that no earlier question also answers yes, that a yes to question 3 came with what TJentic needs beyond the general rule, and that nothing with one right result was left to a skill, an instruction file or memory.
