# TJentic standards

This repository publishes the `tjentic` plugin for developing [TJentic](https://github.com/tjentic/tjentic), a runtime that can load a project's chosen skills into Claude Code and Codex in any codebase.

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    maintainer(["Maintainer"]):::outside
    subgraph boundary["TJentic standards"]
        plugin["tjentic plugin"]:::inside
        ci["Plugin check"]:::inside
    end
    marketplace["Plugin marketplace"]:::outside
    tj["TJentic runtime"]:::outside
    repo[("Any repository")]:::outside
    clients["Claude Code or Codex"]:::outside

    maintainer -->|"1 writes skills"| plugin
    ci -->|"2 checks skills"| plugin
    marketplace -->|"3 pins a commit"| plugin
    tj -->|"4 reads plugin<br>choices"| repo
    tj -->|"5 looks up pins"| marketplace
    tj -->|"6 gets pinned copy"| plugin
    tj -->|"7 supplies plugins<br>and skills"| clients
    clients -->|"8 opens project"| repo
    clients -->|"9 loads skills<br>without TJentic"| plugin

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | A maintainer writes a skill for developing TJentic under plugins/tjentic/ |
| 2 | The plugin-template check runs on every pull request |
| 3 | The marketplace pins a commit for each plugin it lists, including this one |
| 4 | TJentic reads the plugins chosen in .claude/settings.json and .codex/config.toml. In this example the TJentic codebase selects tjentic@tommystandards |
| 5 | TJentic looks up the selected plugin in the tommystandards marketplace |
| 6 | When this plugin is selected, TJentic prepares a copy of it at the pinned commit |
| 7 | TJentic supplies the selected plugins at their pinned commits. Each project gets its own choice of skills |
| 8 | The client opens in your project directory |
| 9 | Without TJentic, either client can install the plugin from the marketplace and load its skills |

<details>
<summary>Diagram spec</summary>

```toml
kind = "boundary"
name = "TJentic standards"
inside.plugin = { name = "tjentic plugin" }
inside.ci = { name = "Plugin check" }
outside.maintainer = { name = "Maintainer", kind = "person" }
outside.marketplace = { name = "Plugin marketplace" }
outside.repo = { name = "Any repository", kind = "store" }
outside.tj = { name = "TJentic runtime" }
outside.clients = { name = "Claude Code or Codex" }
moves = [
    { source = "maintainer", target = "plugin", what = "writes skills", detail = "A maintainer writes a skill for developing TJentic under plugins/tjentic/" },
    { source = "ci", target = "plugin", what = "checks skills", detail = "The plugin-template check runs on every pull request" },
    { source = "marketplace", target = "plugin", what = "pins a commit", detail = "The marketplace pins a commit for each plugin it lists, including this one" },
    { source = "tj", target = "repo", what = "reads plugin choices", detail = "TJentic reads the plugins chosen in .claude/settings.json and .codex/config.toml. In this example the TJentic codebase selects tjentic@tommystandards" },
    { source = "tj", target = "marketplace", what = "looks up pins", detail = "TJentic looks up the selected plugin in the tommystandards marketplace" },
    { source = "tj", target = "plugin", what = "gets pinned copy", detail = "When this plugin is selected, TJentic prepares a copy of it at the pinned commit" },
    { source = "tj", target = "clients", what = "supplies plugins and skills", detail = "TJentic supplies the selected plugins at their pinned commits. Each project gets its own choice of skills" },
    { source = "clients", target = "repo", what = "opens project", detail = "The client opens in your project directory" },
    { source = "clients", target = "plugin", what = "loads skills without TJentic", detail = "Without TJentic, either client can install the plugin from the marketplace and load its skills" },
]
```

</details>

## Load the standards in an agent session

Codex reads the repository's [plugin selection](https://github.com/tjentic/tjentic/blob/main/docs/project-standards/README.md#what-a-session-loads) only in a trusted folder. This applies whether you start Codex directly or through TJentic.

**Without TJentic**, run `claude` or `codex` in a repository with `tjentic@tommystandards` installed and selected. See the [marketplace installation guide](https://github.com/tommystandards/marketplace#install-a-plugin) for the client commands. Codex needs the plugin's dependencies installed separately, `agent@tommystandards`, `design@tommystandards` and `dev@tommystandards`.

**With TJentic**, the runtime for coding agents, [install its `tj` command](https://github.com/tjentic/tjentic/blob/main/docs/sessions/README.md#install-tjentic).

Run `tj selection` in your project to see its plugins and their pinned commits. If your project selects `tjentic@tommystandards`, start `tj claude` or `tj codex` to open the client with the [overview](plugins/tjentic/skills/conventions/overview/SKILL.md) and [concepts](plugins/tjentic/skills/conventions/concepts/SKILL.md) already in its instructions. Other skills are available on demand.

When setting up a repository for TJentic development, install [`repo-standards` from plugin-template](https://github.com/tommystandards/plugin-template#set-up-a-repository) and run `repo-standards apply . --select tjentic` in the project directory. This selects the plugin for both clients. The [marketplace](https://github.com/tommystandards/marketplace) lists the `tjentic` plugin in [`plugins.toml`](https://github.com/tommystandards/marketplace/blob/main/plugins.toml) and pins the same commit in both client manifests.

## What the runtime adds

TJentic keeps track of work across sessions so agents don't have to remember every step. When you start a client through `tj`, a repository can, for example, [prevent one session from taking another's work](https://github.com/tjentic/tjentic/blob/main/docs/items/README.md#keep-an-item-with-its-owner).

Today you start these sessions in a terminal. [Support for chats started by an editor or an app such as T3 Code](https://github.com/tjentic/tjentic/blob/main/designs/anywhere/requirements.md) is planned.

Each repository chooses its own standards. TJentic can run with no standards selected.

## Why some rules need code

Deciding what a skill should teach takes judgement. AI agents are non-deterministic, so two agents can read the same skill and reach different conclusions. TJentic can load the guidance, but it can't guarantee an agent will follow it.

Checking whether a skill has a description is deterministic. This repository's automated check rejects a missing description on every pull request. The [placement skill](plugins/tjentic/skills/conventions/placement/SKILL.md) explains how contributors decide which checks belong in the runtime, a repository's CI or a publisher's own tools.

## Using the standards

Any repository can use TJentic to load its chosen standards. The `tjentic` plugin contains the contributor principles for developing TJentic itself. Its repositories include `tjentic`, `tjshell` and `voice`. Each skill contains its full rule.

| Skill | What it covers |
| --- | --- |
| [`tjentic:overview`](plugins/tjentic/skills/conventions/overview/SKILL.md) | Convention, always on under TJ: what TJentic is, who owns what and what it never does |
| [`tjentic:concepts`](plugins/tjentic/skills/conventions/concepts/SKILL.md) | Convention, always on under TJ: what a session, work item, handoff, check, priority, lane and plugin loading are, and how they fit together |
| [`tjentic:handoffs`](plugins/tjentic/skills/conventions/handoffs/SKILL.md) | Convention: whether work handed to another session starts now, on top of another branch or later |
| [`tjentic:decisions`](plugins/tjentic/skills/conventions/decisions/SKILL.md) | Convention: finding Tommy's decisions about TJentic, keeping to them and recording new ones |
| [`tjentic:ownership`](plugins/tjentic/skills/conventions/ownership/SKILL.md) | Convention: leaving alone the branches, pull requests, designs, tabs and processes another session owns |
| [`tjentic:placement`](plugins/tjentic/skills/conventions/placement/SKILL.md) | Convention: whether a feature, rule, skill, fix or note goes in TJ's code, CI, this plugin or another publisher |
| [`tjentic:principles`](plugins/tjentic/skills/conventions/principles/SKILL.md) | Convention: the principles every TJentic feature and change keeps |
| [`tjentic:clients`](plugins/tjentic/skills/conventions/clients/SKILL.md) | Convention: controlling Claude Code and Codex from outside, with a hook only as a last resort, and recording what a client doesn't offer |
| [`tjentic:layout`](plugins/tjentic/skills/conventions/layout/SKILL.md) | Convention: where new code goes in tjentic/tjentic's `src/`, and what differs between agents, terminals and apps |
| [`tjentic:upgrades`](plugins/tjentic/skills/conventions/upgrades/SKILL.md) | Convention: checking a new Claude Code or Codex version against what TJ works around, and telling the user what can go |
| [`tjentic:legacy`](plugins/tjentic/skills/conventions/legacy/SKILL.md) | Convention: using TJ Agents as a reference, and what to leave behind |
| [`tjentic:mistakes`](plugins/tjentic/skills/tasks/mistakes/SKILL.md) | Task: tracing a mistake in TJentic development to a TJentic defect, a skill defect or a misunderstanding of TJentic, and routing each fix |

## Layout

The one plugin, `tjentic`, lives at `plugins/tjentic/` and keeps its skills in `skills/conventions/<name>/SKILL.md` and `skills/tasks/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list the folders it uses. [plugin-template](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md).
