---
name: mistakes
description: Use when handling a mistake an agent working on TJentic made, one you find or the user raises, such as "this can never happen again", "why did you do that?" or another complaint, to find whether TJ, a skill or a misunderstanding of TJentic caused it.
metadata:
  covers-phrases: ["why did you", "why didn't you", "why did the agent", "why didn't the agent", "why did nobody", "why did no one", "never happen again", "you broke"]
  loads-on: {say: "Why did you delete that?"}
  not-on: {say: "Why did we choose SQLite?"}
---

# Mistakes in TJentic development

Apply `agent:mistakes`, and trace the mistake to one or more of these three, each with its own home for the fix:

- **TJentic defect:** TJ could have prevented it. Fix TJ's code, through an item in [tjentic/tjentic](https://github.com/tjentic/tjentic/issues), or the CI or checker that [tjentic:placement](../../conventions/placement/SKILL.md) gives the step to.
- **Skill defect:** a tommystandards skill is wrong, unclear or not opened. Fix it in its publisher.
- **Misunderstanding of TJentic:** the agent had a concept, the codebase or one of Tommy's decisions wrong. Add or correct a skill of this plugin.

When Tommy points out a mistake in work on TJentic, such as by saying it can never happen again, write or correct its rule now, in the skill [tjentic:placement](../../conventions/placement/SKILL.md) gives. Where code could stop the mistake too, also file the item, and leave the code for that item's own turn unless the current work needs it or he asks for it now.

Collect each cause's evidence from the transcript of the agent that took the mistaken step, a subagent's own where a subagent took it, before naming the cause. When a clear rule reached the agent and it wasn't followed, say so plainly, as `agent:mistakes` does, and look for the TJ check that would have stopped it.

| Cause | Evidence | Fix | Regression check |
| --- | --- | --- | --- |
| **Misunderstood** (misunderstanding of TJentic): the agent believed something untrue about what TJentic is, how its code works or what Tommy decided | What it said or did that shows the belief, beside the code or Tommy's dated decision that says otherwise, and whether a skill of this plugin in its session said so | State it in the skill of this plugin that owns the subject, such as [tjentic:concepts](../../conventions/concepts/SKILL.md) or [tjentic:decisions](../../conventions/decisions/SKILL.md), or a new one, as `template:new-skill` says | A fresh session with the plugin, given the same question or task, gets it right |
| **Rule wrong or missing** (skill defect): the skill, read as written, led there, or no skill covers the case | The rule quoted from the skill at the commit the session loaded, or the skill that should own it | Fix the rule in its publisher, as `template:update-skill` says, or find a missing one's home with [tjentic:placement](../../conventions/placement/SKILL.md) | The publisher's checker, where it can test the rule |
| **Misread** (skill defect): the skill reached the agent and its text allows the reading taken | The skill's text in the session's instructions, its `Skill` call, its `SKILL.md` read or the user's command for it, and the sentence that allows both readings | Reword that sentence so it allows one reading | A fresh session given the same task follows the rule |
| **Not invoked** (skill defect): the skill was listed but not loaded before the mistaken step | Its entry in the session's skill listing, and before that step none of its text in the session's instructions and no `Skill` call, `SKILL.md` read or user command for it | Rewrite its description from the missed moment, as `template:writing` says | A fresh session doing an ordinary task in that moment loads it, as `template:new-skill` tests |
| **Never reached** (TJentic defect, or the owner of the part that failed): the agent was never offered the skill | No listing entry or instructions text for it; the launch arguments where they survive; the repository's selection on the session's branch and the clone's own settings; the plugin's manifests and the marketplace's listing and pin as they stood at the session's start | Fix whichever failed: TJ's loading in `tjentic/tjentic`, the repository's or the clone's selection, the publisher's manifests, or the marketplace's listing or pin | Where the fix lives: a TJ test that a session launched there is offered the skill, the plugin checker or `marketplace verify` |
| **Deterministic** (TJentic defect): the step has one right result that code can produce or check | The step, and why no judgement chooses its result | Make code perform or enforce it, in the home [tjentic:placement](../../conventions/placement/SKILL.md)'s first question gives. Name on its item the rule to drop or reword. Keep that rule until the code ships, then drop the step from rules only TJentic's repositories load, and word a shared publisher's rule so the agent's tooling may perform it | The test or CI check of that enforcement |

Find the evidence here:

- **Claude Code**: the transcript is `projects/<folder>/<session>.jsonl` under `CLAUDE_CONFIG_DIR`, normally `~/.claude`, and a subagent's is `projects/<folder>/<session>/subagents/agent-<id>.jsonl`. Its `skill_listing` attachment lists the skills offered. A `tool_use` named `Skill`, or the user's `<command-name>/<plugin>:<skill></command-name>`, loads one.
- **Codex**: the rollout is under `$CODEX_HOME/sessions/`, normally `~/.codex`. Its developer instructions list the skills offered; a read of a `SKILL.md`, or a skill body Codex inserts after the user names the skill, loads one.
- **Rule as loaded**: quote the skill's text from the session itself: for an always-on skill, the session's instructions; in Claude, the message after the `Skill` call or command that opens `Base directory for this skill:`; in Codex, the `SKILL.md` it read or the body it inserted. Without it, read the copy the session used: under TJ, the plugin at the pin the `tommystandards/marketplace` manifests held at the session's start, not today's `tj selection`; in a plain session, the client's installed copy.
- **Launch**: for a running session, `ps -o args= -p <pid>` shows Claude's `--plugin-dir` folders or Codex's `-c` settings. `tj report` lists the errors TJ recorded, with their session.

A gap in Claude Code or Codex that TJ could close is TJ's: fix it in TJ, not through the client's vendor. Record a TJ cause with `tj item create` from a `tjentic/tjentic` checkout, and fix it in the current work only when that work needs it or the user asks. Add the mistake as an acceptance case to the item, and to the design or plan step that gives TJ that control, where that design is this session's own. Otherwise the case on the item is enough, and you tell the design's owner when [tjentic:ownership](../../conventions/ownership/SKILL.md) finds one.

## Check

Check that each cause is one of the three, a failed part another owner fixes or an agent error said plainly, and has its evidence from the transcript of the agent that made the mistake, its launch or its selection, that each fix went to the owner the table names with its regression check where one fits, that every TJ cause is recorded in `tjentic/tjentic` with its acceptance case and the rule its code replaces, and that a mistake Tommy pointed out has its skill rule now.
