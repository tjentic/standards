# TJentic standards

Standards for developing TJentic's own repositories, such as `tjentic`, `tjshell` and `voice`, published as the `tjentic` plugin for Claude Code and Codex.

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
    ci -->|"2 checks it"| plugin
    marketplace -->|"3 pins a commit"| plugin
    repos -->|"4 select<br>tjentic@tommystandards"| marketplace
    clients -->|"5 load its skills"| plugin

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | A maintainer adds or changes a skill under plugins/tjentic/ |
| 2 | plugin-template's check runs on every pull request |
| 3 | The marketplace pins the commit every session installs |
| 4 | Only TJentic's own repositories select the plugin, in their client settings |
| 5 | Claude Code and Codex, plain or under tj, load the pinned skills in those repositories |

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
    { source = "ci", target = "plugin", what = "checks it", detail = "plugin-template's check runs on every pull request" },
    { source = "marketplace", target = "plugin", what = "pins a commit", detail = "The marketplace pins the commit every session installs" },
    { source = "repos", target = "marketplace", what = "select tjentic@tommystandards", detail = "Only TJentic's own repositories select the plugin, in their client settings" },
    { source = "clients", target = "plugin", what = "load its skills", detail = "Claude Code and Codex, plain or under tj, load the pinned skills in those repositories" },
]
```

</details>

## Using the standards

Only TJentic's own repositories select the plugin. TJ itself works without it and never names it.

Each standard lives in full in the skill that applies it, so invoking the skill loads the whole rule.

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

Every tommystandards plugin is installed from one marketplace, `tommystandards/marketplace`, as `<name>@tommystandards`, at the commit it pins. This repository publishes no marketplace of its own. Once `tjentic` is listed in the marketplace's [`plugins.toml`](https://github.com/tommystandards/marketplace/blob/main/plugins.toml), a TJentic repository selects it with `repo-standards apply . --select tjentic` from [plugin-template](https://github.com/tommystandards/plugin-template#set-up-a-repository), and every `tj claude` or `tj codex` session there loads it.

## Layout

The one plugin, `tjentic`, lives at `plugins/tjentic/` and keeps its skills in `skills/conventions/<name>/SKILL.md` and `skills/tasks/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list the folders it uses. [plugin-template](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md).
