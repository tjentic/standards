# TJentic standards

Standards for developing TJentic's own repositories, such as `tjentic`, `tjshell` and `voice`, published as the `tjentic` plugin for Claude Code and Codex. Only those repositories select it. TJ itself works without it and never names it.

## Using the standards

Each standard lives in full in the skill that applies it, so invoking the skill loads the whole rule.

| Skill | What it covers |
| --- | --- |
| [`tjentic:mistakes`](plugins/tjentic/skills/tasks/mistakes/SKILL.md) | Task: tracing a mistake in TJentic development to a skill's rule, its wording, its description, its loading or a step TJ should enforce, and routing each fix |

### Load the standards in an agent session

Every tjentic plugin is installed from one marketplace, `tjentic/marketplace`, as `<name>@tjentic`, at the commit it pins. This repository publishes no marketplace of its own. Once `tjentic` is listed in the marketplace's [`plugins.toml`](https://github.com/tjentic/marketplace/blob/main/plugins.toml), a TJentic repository selects it with `repo-standards apply . --select tjentic` from [plugin-template](https://github.com/tjentic/plugin-template#set-up-a-repository), and every `tj claude` or `tj codex` session there loads it.

## Layout

The one plugin, `tjentic`, lives at `plugins/tjentic/` and keeps its skills in `skills/conventions/<name>/SKILL.md` and `skills/tasks/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list the folders it uses. [plugin-template](https://github.com/tjentic/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md).
