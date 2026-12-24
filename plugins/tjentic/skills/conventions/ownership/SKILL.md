---
name: ownership
description: Use when pushing to, editing, commenting on, rebasing, merging, closing, deleting or taking over a branch, pull request, design or issue this session didn't start, fixing a fault that blocks your work, closing a tab or ending a process.
---

# Work another session owns

Owns what a session leaves alone because another session owns it.

- Before touching a branch, pull request, design or issue you didn't start, find its owner: `tj item list` names the session on this machine that owns each open item. Give every subagent the same rule.
- An open item is free to take when it has no owner, no assignee and no open pull request or pushed branch, any of which can show work on another machine. A comment that records a fault, a decision or an acceptance case may go on any item. A branch, pull request or design with no owner found isn't free, since its session may be on another machine or hold no item: change it only when Tommy asked for that.
- When another session owns it, change nothing there, even when its fault blocks your work, and don't offer Tommy the change as an option. Record the fault as an item with that session as its `owner`, which tells it, name the owner to Tommy, and go back to your own goal.
- Leave every other session, its tab and its `tj` processes running. A session is active while it has work left, not only while it replies. When one is in the way, such as by holding a lock, name it to Tommy. Close one only when he asks for that and it has no work left.

```text
`tj review` fails on a store fault, and an open design by another session covers the store.
Instead of: pushing a fix to that design's branch, or closing the tabs that hold the store.
Do: file the fault with that session as owner, tell Tommy, and go on with what the fault doesn't stop.
```

## Check

Check that every branch, pull request, design and issue you or a subagent changed, beyond a comment recording something on an item, is this session's own or one Tommy asked it to change, that each fault found in another's work is an item its owner was given and Tommy was told of, and that no session, tab or `tj` process with work left was ended.
