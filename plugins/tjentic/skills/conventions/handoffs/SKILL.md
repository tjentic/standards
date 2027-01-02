---
name: handoffs
description: Use when handing work to another session with `tj handoff`, `tj fork`, or a `lane` or `create_item` call that opens a tab, or planning or ordering work for several sessions, to decide whether each starts now, on another branch or later.
metadata:
  covers-commands: ["tj handoff", "tj fork"]
  loads-on: {run: "tj handoff \"Fix exports\" --title exports"}
  not-on: {run: tj item list}
---

# Handoffs

Owns the order in which work handed to other sessions starts, until [TJ's code decides it](https://github.com/tjentic/tjentic/issues/632).

- Before each handoff opens, compare what the new work will change with every running session's item, branch, uncommitted changes and open pull request, and with the other work you are handing off. Then check whether each design and item it depends on is accepted or merged.
- Choose its start from that:
  - **Now**, when it changes none of the same code and all it needs is accepted or merged.
  - **On top of the other branch**, as `dev:branching` says, and also whenever it changes the same code as that branch or needs code committed there.
  - **Later**, when it needs a design not yet accepted, wherever that design is, or code not yet committed to a branch, or changes the same code as uncommitted work or another handoff. Its research may start now; its build waits until the design is accepted or the code is merged or on a branch it can start from.
- Put that order in the handoff's prompt and on the work's item, where it has one: the branch it starts from, or what its build waits for, and the session that owns it. Tell each running session the order affects.

```sh
tj item list        # open items, with the session on this machine that owns each
git worktree list   # this clone's folders and branches: repeat in each clone a session works in
git -C <folder> status --short
git -C <folder> diff --name-only origin/<default>...HEAD
gh pr diff <number> --name-only   # for each open pull request
```

## Check

Check that, before each handoff opened, its work was compared with every running session's, with the other work being handed off and with what it depends on, that no build started before each design it needs was accepted and all the code it needs or shares was merged or on the branch it starts from, and that its prompt and its item state the order and each session it affects was told.
