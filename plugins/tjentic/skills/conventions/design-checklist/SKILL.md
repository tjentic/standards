---
name: design-checklist
description: Use when writing or reviewing the design of a TJentic feature or `tj` command, to check that it decides what TJ's code does, what a skill judges and how each judgement that must happen every time is run, before any code.
---

# TJentic design checklist

Owns what the design of a TJentic feature or command must answer before any code.

Answer each in the design, or say why it doesn't apply. The vision's [principles](https://github.com/tjentic/tjentic/blob/main/VISION.md#3-principles) govern the answers.

- **Fixed and judged parts.** Which parts have one right result, which TJ's code does, and which need judgement, which a skill does.
- **Judgements that must happen every time.** Each is a command that runs a named skill, not a rule the working agent must remember. For each, name:
  - the command
  - the moments TJ's code runs it
  - the setting that names the skill, and the settings file that holds it
  - that the judging runs apart from the agent whose work is judged
  - what TJ's code does with the answer
  - what a repository that names no skill gets: TJ's default, or the step off

```text
Review a pull request before it merges, with `tj review`.
Skill: named in the [review] table of the repository's .tjentic/config.toml.
Run: TJ's code reviews the pull request's exact head in a separate run.
Answer: TJ's code sets the status GitHub requires before a merge.
```

## Check

Check that the design says which parts TJ's code does and which a skill does, and that each judgement that must happen every time has its command, moments, setting and file, separate run, use of the answer and result with no skill named, or that the design says why an item doesn't apply.
