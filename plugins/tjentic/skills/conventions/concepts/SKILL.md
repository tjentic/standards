---
name: concepts
description: Use when designing, writing, reviewing or explaining anything about TJ's sessions, work items, handoffs, tabs, checks, priorities, lanes or plugin loading, to know what each one is and how they fit together.
metadata:
  always-on: true
---

# TJentic's concepts

Owns what each of TJentic's concepts is and how they fit together.

- **Session:** one Claude or Codex conversation, opened with `tj claude` or `tj codex` and reopened with `tj recover`, never with the client's own command.
- **Work item:** an issue in the tracker the repository selects, GitHub Issues or another. Any session can create or take one, however the session was started. One session owns it and its work stays in that session's tab, whose name starts with the item.
- **Handoff:** a new tab with a prompt, or a new thread in an app that has those, and nothing more. What a session may own, do or be checked for is the same whether a handoff or a person started it.
- **Check:** belongs to the work item, so it runs for whichever session takes the item.
- **Priority:** P1, P2 or P3. A more important item that breaks a part holds back only work that needs that part, counting the parts the repository's `needs` lists for all its work. Unrelated work goes ahead.
- **Lane:** the capability a piece of work needs. When a lane's model reaches its usage limit, run that one piece on the next best model and say so, unless only the lane's own model will do. The `[lanes]` settings stay as they are.
- **Loading:** a session has the plugins its own repository selected, at the marketplace's pins, when it started. A skill merged, selected or pinned later reaches the next session, or this one once `tj recover` reopens it, so call it live only for those.

Where TJ's code, docs or a design contradicts one of these, tell Tommy and build on the concept, not on the contradiction.

```text
Work is checked against broken parts.
Instead of: the check runs in `tj handoff`, with an `--item` option to name the work.
Write: the check runs when a session takes a work item, however the session started.
```

## Check

Check that nothing depends on a handoff having started the session, that each check hangs on the work item, that priority holds back only work needing the broken part, and that no skill was called live for a session that started before its pin.
