---
name: handoffs
description: Use when handing work to another session with `tj handoff`, `tj fork`, or a `lane` or `create_item` call that opens a tab, or planning or ordering work for several sessions, to decide whether each starts now, on another branch or later.
metadata:
  covers-commands: ["tj handoff", "tj fork"]
---

# Handoffs

Owns the order in which work handed to other sessions starts, until [TJ's code decides it](https://github.com/tjentic/tjentic/issues/632).

- Before each handoff opens, compare what the new work will change with every running session's item, branch, uncommitted changes and open pull request, and with the other work you are handing off. Then check whether each design and item it depends on is accepted or merged.
- Choose its start from that:
  - **Now**, when it overlaps nothing and all it needs is accepted or merged.
  - **On top of the other branch**, when it changes the same code as that branch or needs what is on it.
  - **Later**, when it needs a design not yet accepted, or a change it can't be built on yet. Its research may start now; its build waits until the design is accepted or the change merged.
- Put that order in the handoff's prompt: the branch it starts from, or what its build waits for, and the session that owns it. Tell each running session the order affects.

```sh
tj item list        # the session that owns each open item
git worktree list   # each session's folder and branch, with or without a pull request
git -C <folder> status --short
git -C <folder> diff --name-only origin/<default>...HEAD
gh pr list --state open --limit 100 --json number,headRefName,files
```

## Check

Check that, before each handoff opened, its work was compared with every running session's, with the other work being handed off and with what it depends on, that no build started before what it needs was accepted, merged or on the branch it starts from, and that its prompt states the order and each session it affects was told.
