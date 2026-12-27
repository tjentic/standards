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
| 5 | Claude Code and Codex can load the skills directly. In managed sessions TJ supplies the pinned version |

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
    { source = "clients", target = "plugin", what = "load the skills", detail = "Claude Code and Codex can load the skills directly. In managed sessions TJ supplies the pinned version" },
]
```

</details>

## Start here

Read [the overview](plugins/tjentic/skills/conventions/overview/SKILL.md) for what TJentic does and [placement](plugins/tjentic/skills/conventions/placement/SKILL.md) for how contributors decide what belongs in a skill, the runtime or a check.

TJentic is a runtime for coding agents. It keeps track of work across sessions and enforces engineering rules while you use Claude Code or Codex in a terminal, editor or app such as T3 Code. **This repository publishes the skills for building that runtime.** Each repository chooses its own standards, and TJ can run with no standards selected.

## Why some rules need code

An AI agent's judgement is non-deterministic. A skill can guide a contributor deciding whether to keep, redesign or retire a feature from [TJ Agents](plugins/tjentic/skills/conventions/legacy/SKILL.md). TJ can load that skill, but it can't guarantee the agent will follow it.

Where the result is deterministic, code can enforce it. For example, a contributor decides what a new skill should teach. An automated check on every pull request rejects a skill with a missing description. If code could prevent a recurring mistake, the missing check is a gap in the software.

## Using the standards

The skills here are the source of the contributor principles shared across TJentic's repositories. Each skill contains its full rule. In a managed session with this plugin selected, TJ includes the overview and concepts from the start. The agent can load the other skills as it needs them.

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

### Load the standards in an agent session

The [marketplace](https://github.com/tommystandards/marketplace/blob/main/plugins.toml) pins a commit of this plugin as `tjentic@tommystandards`. This repository publishes no marketplace of its own.

With [`repo-standards` from plugin-template](https://github.com/tommystandards/plugin-template#set-up-a-repository) installed, run `repo-standards apply . --select tjentic` in a TJentic repository to select the plugin for both clients. Run `tj selection` to see the pinned commit, then start `tj claude` or `tj codex`. The skills also work in the native clients without TJ.

## Layout

The one plugin, `tjentic`, lives at `plugins/tjentic/` and keeps its skills in `skills/conventions/<name>/SKILL.md` and `skills/tasks/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list the folders it uses. [plugin-template](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md).
