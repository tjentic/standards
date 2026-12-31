---
name: concepts
description: Use when designing, writing, reviewing or explaining anything about TJ's sessions, work items, handoffs, tabs, checks, priorities, lanes or plugin loading, to know what each one is and how they fit together.
metadata:
  always-on: true
---

# TJentic's concepts

Owns what each of TJentic's concepts is and how they fit together.

- **Session:** one Claude or Codex conversation, opened with `tj claude` or `tj codex` and opened again with `tj recover`, or in its own tab with `tj restart`, never with the client's own command.
- **Work item:** an issue in the tracker the repository selects, GitHub Issues or another. Any session can create or take one, however the session was started. One session owns it and its work stays in that session, whose tab or thread has a name starting with the item.
- **Separate work:** work unrelated to the item, or filed as an item of its own. It has its own delivery and its own back and forth with Tommy, so it goes to a tab or thread of its own. Everything else related to the item stays in the item's session, which may give part of it, such as research, to a subagent. A session whose context is full is compacted and keeps its item.
- **Owner:** the one session that an item, its branch, pull request, design and tab belong to. Find it before changing, closing or deleting any of them, and leave another session's alone, as [tjentic:ownership](../ownership/SKILL.md) says.
- **Handoff:** a new tab with a prompt, or a new thread in an app that has those, and nothing more. What a session may own, do or be checked for is the same whether a handoff or a person started it.
- **Check:** belongs to the work item, so it runs for whichever session takes the item.
- **Priority:** P1, P2 or P3. A more important item that breaks a part holds back only work that needs that part, counting the parts the repository's `needs` lists for all its work. Unrelated work goes ahead.
- **Lane:** the capability a piece of work needs, which TJ turns into a model and effort. TJ asks the agent to judge it each time it would start work, before anything starts, with the skill the repository names in `[lanes]`. The agent answers with a lane and a place.
- **Place:** who does the judged work: `here`, this conversation, restarted on the lane's model between turns; `agents:l1` to `agents:l6`, a subagent TJ runs for a self-contained part; or `tab`, a new session, for separate work. A subagent or a tab can start as a fork, a copy of the conversation. What the original session owns stays its own.
- **Usage limit:** the next best model takes that one run, and the lane's `[lanes]` settings stay as they are.
- **Loading:** a session has the plugins its own repository, and the person's settings for that clone, selected, at the marketplace's pins, when it started. A skill merged, selected or pinned later reaches the next session, or this one once `tj restart` or `tj recover` opens it again, so call it live only for those.

Where TJ's code or docs contradict one of these, build on the concept and tell Tommy. Where an accepted design does, ask him which holds before building on either.

```text
Work is checked against broken parts.
Instead of: the check runs in `tj handoff`, with an `--item` option to name the work.
Write: the check runs when a session takes a work item, however the session started.
```

## Check

Check that nothing depends on a handoff having started the session, that work went to a new tab or thread only when it was unrelated to the item or an item of its own, that each check hangs on the work item, that priority holds back only work needing the broken part, and that no skill was called live for a session not started or opened again since it was merged, selected and pinned.
