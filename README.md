# TJentic standards

The `tjentic` plugin gives Claude Code and Codex the shared principles for developing [TJentic](https://github.com/tjentic/tjentic) across its repositories, including `tjentic`, `tjshell` and `voice`.

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    maintainer(["Maintainer"]):::outside
    subgraph boundary["standards"]
        plugin["tjentic plugin"]:::inside
        ci["Plugin check"]:::inside
    end
    marketplace["tommystandards/marketplace"]:::outside
    repos[("TJentic's repositories")]:::outside
    clients["Claude Code and Codex"]:::outside

    maintainer -->|"1 writes a skill"| plugin
    ci -->|"2 checks the plugin"| plugin
    marketplace -->|"3 pins a commit"| plugin
    repos -->|"4 select<br>tjentic@tommystandards"| marketplace
    clients -->|"5 load the skills"| plugin

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | A maintainer adds or changes a skill under plugins/tjentic/ |
| 2 | plugin-template's check runs on every pull request |
| 3 | The marketplace records which commit of the plugin to use |
| 4 | Only TJentic's own repositories select the plugin, in their client settings |
| 5 | Claude Code and Codex install the plugin at the marketplace pin. When you start a session through TJentic, it supplies its own copy at that pin |

<details>
<summary>Diagram spec</summary>

```toml
kind = "boundary"
name = "standards"
inside.plugin = { name = "tjentic plugin" }
inside.ci = { name = "Plugin check" }
outside.maintainer = { name = "Maintainer", kind = "person" }
outside.marketplace = { name = "tommystandards/marketplace" }
outside.repos = { name = "TJentic's repositories", kind = "store" }
outside.clients = { name = "Claude Code and Codex" }
moves = [
    { source = "maintainer", target = "plugin", what = "writes a skill", detail = "A maintainer adds or changes a skill under plugins/tjentic/" },
    { source = "ci", target = "plugin", what = "checks the plugin", detail = "plugin-template's check runs on every pull request" },
    { source = "marketplace", target = "plugin", what = "pins a commit", detail = "The marketplace records which commit of the plugin to use" },
    { source = "repos", target = "marketplace", what = "select tjentic@tommystandards", detail = "Only TJentic's own repositories select the plugin, in their client settings" },
    { source = "clients", target = "plugin", what = "load the skills", detail = "Claude Code and Codex install the plugin at the marketplace pin. When you start a session through TJentic, it supplies its own copy at that pin" },
]
```

</details>

## Load the standards in an agent session

Codex reads the repository's [plugin selection](https://github.com/tjentic/tjentic/blob/main/docs/project-standards/README.md#what-a-session-loads) only in a trusted folder. This applies whether you start Codex directly or through TJentic.

**Without TJentic**, run `claude` or `codex` in a TJentic repository with `tjentic@tommystandards` installed and selected. See the [marketplace installation guide](https://github.com/tommystandards/marketplace#install-a-plugin) for the client commands. Codex needs the plugin's dependencies installed separately, `design@tommystandards` and `dev@tommystandards`.

**With TJentic**, the runtime for coding agents, [install its `tj` command](https://github.com/tjentic/tjentic/blob/main/docs/sessions/README.md#install-tjentic).

Run `tj selection` in a TJentic repository to see the commit pinned for `tjentic@tommystandards`. Start `tj claude` or `tj codex` to open the client with the [overview](plugins/tjentic/skills/conventions/overview/SKILL.md) and [concepts](plugins/tjentic/skills/conventions/concepts/SKILL.md) already in its instructions. Other skills are available on demand.

To add the plugin to another TJentic repository, install [`repo-standards` from plugin-template](https://github.com/tommystandards/plugin-template#set-up-a-repository) and run `repo-standards apply . --select tjentic` there. This selects the plugin for both clients. The [marketplace](https://github.com/tommystandards/marketplace) lists it in [`plugins.toml`](https://github.com/tommystandards/marketplace/blob/main/plugins.toml) and pins the same commit in both client manifests.

## What the runtime adds

TJentic keeps track of work across sessions so agents don't have to remember every step. When you start a client through `tj`, a repository can, for example, [prevent one session from taking another's work](https://github.com/tjentic/tjentic/blob/main/docs/items/README.md#keep-an-item-with-its-owner).

Today you start these sessions in a terminal. [Support for chats started by an editor or an app such as T3 Code](https://github.com/tjentic/tjentic/blob/main/designs/anywhere/requirements.md) is planned.

Each repository chooses its own standards. TJentic can run with no standards selected.

## Why some rules need code

Deciding what a skill should teach takes judgement. AI agents are non-deterministic, so two agents can read the same skill and reach different conclusions. TJentic can load the guidance, but it can't guarantee an agent will follow it.

Checking whether a skill has a description is deterministic. This repository's automated check rejects a missing description on every pull request. The [placement skill](plugins/tjentic/skills/conventions/placement/SKILL.md) explains how contributors decide which checks belong in the runtime, a repository's CI or a publisher's own tools.

## Using the standards

The skills here are the source of the contributor principles shared across TJentic's repositories. Each skill contains its full rule.

| Skill | What it covers |
| --- | --- |
| [`tjentic:overview`](plugins/tjentic/skills/conventions/overview/SKILL.md) | Convention, always on under TJ: what TJentic is, who owns what and what it never does |
| [`tjentic:concepts`](plugins/tjentic/skills/conventions/concepts/SKILL.md) | Convention, always on under TJ: what a session, work item, handoff, check, priority, lane and plugin loading are, and how they fit together |
| [`tjentic:decisions`](plugins/tjentic/skills/conventions/decisions/SKILL.md) | Convention: finding Tommy's decisions about TJentic, keeping to them and recording new ones |
| [`tjentic:ownership`](plugins/tjentic/skills/conventions/ownership/SKILL.md) | Convention: leaving alone the branches, pull requests, designs, tabs and processes another session owns |
| [`tjentic:placement`](plugins/tjentic/skills/conventions/placement/SKILL.md) | Convention: whether a feature, rule, skill, fix or note goes in TJ's code, CI, this plugin or another publisher |
| [`tjentic:clients`](plugins/tjentic/skills/conventions/clients/SKILL.md) | Convention: controlling Claude Code and Codex from outside, with a hook only as a last resort, and recording what a client doesn't offer |
| [`tjentic:layout`](plugins/tjentic/skills/conventions/layout/SKILL.md) | Convention: where new code goes in tjentic/tjentic's `src/`, and what differs between agents, terminals and apps |
| [`tjentic:upgrades`](plugins/tjentic/skills/conventions/upgrades/SKILL.md) | Convention: checking a new Claude Code or Codex version against what TJ works around, and telling the user what can go |
| [`tjentic:legacy`](plugins/tjentic/skills/conventions/legacy/SKILL.md) | Convention: using TJ Agents as a reference, and what to leave behind |
| [`tjentic:mistakes`](plugins/tjentic/skills/tasks/mistakes/SKILL.md) | Task: tracing a mistake in TJentic development to a TJentic defect, a skill defect or a misunderstanding of TJentic, and routing each fix |

## Layout

The one plugin, `tjentic`, lives at `plugins/tjentic/` and keeps its skills in `skills/conventions/<name>/SKILL.md` and `skills/tasks/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list the folders it uses. [plugin-template](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md).
