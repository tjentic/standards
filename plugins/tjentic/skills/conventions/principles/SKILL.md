---
name: principles
description: Use when proposing, designing, building or reviewing a TJentic feature, `tj` command, rule, fix or other change, to check it keeps TJentic's principles, such as that TJ's code runs any judgement that must happen every time.
---

# TJentic principles

Owns the principles every TJentic feature and change keeps.

Add a principle here when it keeps coming up; the vision holds the decision, with its why and date.

- **Code runs it, a skill judges it.** A step that needs judgement and must still happen every time is a TJ command, never a rule the working agent must remember. TJ's code decides when it runs and applies the answer, the settings name the skill that judges, and the judging runs apart from the agent whose work is judged. [Vision](https://github.com/tjentic/tjentic/blob/main/VISION.md#3-principles)

`tj review` is the only such command built.

```text
Review a pull request before it merges, with `tj review`.
Skill: named in the [review] table of the repository's .tjentic/config.toml.
Run: TJ's code reviews the pull request's exact head in a separate run.
Answer: TJ's code sets the status GitHub requires before a merge.
```

## Check

Check that each judgement a change needs that must happen every time is a command that runs a named skill, not a rule to remember.
