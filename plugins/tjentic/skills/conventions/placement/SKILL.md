---
name: placement
description: Use when proposing, adding, moving or reviewing a feature, rule, skill, check, fix or note, or when the user says agents must always or never do something, to decide whether it belongs in TJ's code, CI, a skill or another publisher.
---

# Placement

Owns where a feature, rule, skill, fix or note goes.

Before writing it, ask these in order and stop at the first yes. On a yes to question 3, also ask what TJentic needs beyond the general rule, and put that in a skill of this plugin that applies the general one by name, as `tjentic:upgrades` does `dev:workarounds`. State the home and the question that chose it in one line, unasked.

1. **Can code produce or check its one right result?** TJ's code in [tjentic/tjentic](https://github.com/tjentic/tjentic), a repository's own CI when it concerns only that repository, or a publisher's own checker when it tests a rule that publisher owns.
2. **Is it only about developing TJentic, whoever works there: a judgement, what TJentic or one of its concepts is, or a fact about its codebase that an agent got wrong?** A skill of this plugin. When it holds in only one TJentic repository, the skill's description and rule name that repository. Any other account of how the code works goes in its repository's `docs/`.
3. **Is it a judgement that holds in any repository, whoever works there?** The tommystandards publisher that owns its subject, as `template:plugin-scope` says.
4. **Is it only about one user?** That user's personal publisher.

- Split what mixes both: the fixed step goes in code, and only the judgement in a skill.
- A judgement that must happen every time has both as its home: a TJ command whose code always runs it at fixed moments and applies its result, and a skill, placed by the questions above, that judges apart from the agent whose work is judged. The repository, never TJ, chooses that skill: it names it in `.tjentic/config.toml`, as `[review]` does for `tj review`, and one that names none gets TJ's default or has the step off. A rule the working agent must remember is never its home.
- When code should do it and doesn't yet, record it as an item in the repository that should. Write a rule to stand in for that code only for a mistake Tommy points out in work on TJentic: put it in the skill of this plugin that owns its subject, or a new one where none does, make that skill's description load it at the moment of the mistake, name it on the item, and delete it once the code ships, before the item closes.
- When the request names a different home, say which question decides otherwise and where it goes instead, before writing anything there.
- `AGENTS.md`, `CLAUDE.md` and agent memory are never the home. Question 2 takes a TJentic rule that `template:plugin-scope` would put in a project's `AGENTS.md`.

```text
"Always make links in replies clickable" -> TJ's code.
"Never kill a process by a pattern matching your own shell" -> TJ's code.
"Regenerate the store's schema file when a migration changes" -> tjentic/tjentic's CI.
"Decide what to keep, redesign or retire from TJ Agents" -> tjentic:legacy.
"A handoff is only a new tab with a prompt" -> tjentic:concepts.
"Never push to another session's pull request" -> TJ's code, with tjentic:ownership standing in until it ships.
"Review every pull request" -> tj review, running the skill [review] names.
"Judge whether work needs a design" -> the same shape, not built yet.
"Choose how work is run and on which lane" -> the same shape, not built yet.
"Test behaviour, not implementation" -> tommystandards/dev.
"Explain a new idea to me with an example first" -> that user's personal publisher.
```

## Check

Check that the home and its question were stated before anything was written, that no earlier question also answers yes, that a yes to question 3 came with what TJentic needs beyond the general rule, that nothing with one right result was left to an instruction file or memory, that each judgement that must happen every time got a command that runs it and a skill the repository names, and that each skill rule standing in for code answers a mistake Tommy pointed out and is named on the item for that code.
