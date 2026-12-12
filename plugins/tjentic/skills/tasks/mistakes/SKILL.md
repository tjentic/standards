---
name: mistakes
description: Use when handling a mistake in agent work on a TJentic repository, one the user points out or one you find, such as a skipped standard, a wrong lane or a step done by hand, to find whether a skill, its loading or a missing TJ check caused it.
---

# Mistakes in TJentic development

Apply `agent:mistakes`, with its skill defect, agent error and tool gap split into the causes below. Collect each cause's evidence from the session that made the mistake before naming the cause.

| Cause | Evidence | Fix | Regression check |
| --- | --- | --- | --- |
| **Rule wrong or missing**: the skill, read as written, led there, or no skill covers the case | The rule quoted from the skill at the commit `tj selection` names, or the skill that should own it | Fix the rule in its publisher, as `template:update-skill` or `template:new-skill` says | The publisher's checker, where it can test the rule |
| **Misread**: the skill reached the agent and its text allows the reading taken | The skill's text in the session's instructions or its `Skill` call, and the sentence that allows both readings | Reword that sentence so it allows one reading | A fresh session given the same task follows the rule |
| **Not invoked**: the skill was listed but not called before the mistaken step | Its entry in the session's skill listing, and no `Skill` call or `SKILL.md` read before that step | Rewrite its description from the missed moment, as `template:writing` says | A fresh session doing an ordinary task in that moment loads it, as `template:new-skill` tests |
| **Never reached**: the agent was never offered the skill | No listing entry or instructions text for it; the launch arguments, Claude's `--plugin-dir` folders or Codex's `-c` settings; `tj selection`; `tj report` | Fix TJ's loading in `tjentic/tjentic`, or select the plugin in the repository that lacks it | A TJ test that a session launched there is offered the skill |
| **Deterministic**: the step has one right result that code can produce or check | The step, and why no judgement chooses its result | Make TJ perform or enforce it, then remove the step from every rule that asks agents to do it | The TJ test of that enforcement |

Find the evidence here:

- **Claude Code**: the transcript is `projects/<folder>/<session>.jsonl` under `CLAUDE_CONFIG_DIR`, normally `~/.claude`. Its `skill_listing` attachment lists the skills offered; a `tool_use` named `Skill` loads one.
- **Codex**: the rollout is under `$CODEX_HOME/sessions/`, normally `~/.codex`. Its developer instructions list the skills offered; a read of a `SKILL.md` loads one.
- **Running session**: `ps -o args= -p <pid>` shows its launch arguments.

A gap in Claude Code or Codex that TJ could close is TJ's: fix it in TJ, not through the client's vendor. Fix a TJ cause now or record it with `tj item create` from a `tjentic/tjentic` checkout, and add the mistake as an acceptance case to the plan step that gives TJ that control.

## Check

Check that each cause has its evidence from the session's own transcript, launch or selection, that each fix went to the owner the table names with its regression check where one fits, and that every TJ cause is fixed or recorded in `tjentic/tjentic` with an acceptance case in the plan.
