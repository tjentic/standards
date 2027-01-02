---
name: ownership
description: Use when pushing to, editing, commenting on, rebasing, merging, closing, deleting or taking over a branch, pull request, design or issue this session didn't start, fixing a fault that blocks your work, closing a tab or ending a process.
metadata:
  covers-commands: ["git push", "git rebase", "gh pr edit", "gh pr comment", "gh pr merge", "gh pr close", "gh issue edit", "gh issue comment", "gh issue close", "git branch -D", "kill", "pkill", "killall"]
  loads-on: {run: kill -9 4242}
  not-on: {run: git status}
---

# Work another session owns

Owns what a session leaves alone because another session owns it.

- Before touching a branch, pull request, design or issue you didn't start, find its owner: `tj item list` names the session on this machine that owns each open item. Give every subagent the same rule.
- An open item is free to take when it has no owner, no assignee and no open pull request or pushed branch. A comment that records a fault, a decision or an acceptance case may go on any item. A branch, pull request or design with no owner found isn't free: change it only when Tommy asked for that.
- When another session owns it, change nothing there, even when its fault blocks your work, and don't offer Tommy the change as an option. Record the fault as an item with that session as its `owner`, which tells it, name the owner to Tommy, and go back to your own goal.
- When another session, its tab or one of its processes is in the way, such as by holding a lock, name it to Tommy. End one only when he asks for that and the session has no work left: it is active while it has work left, not only while it replies. TJ refuses an agent that closes another session's tab or stops its `tj`, and names the session. It can't refuse `kill -9`, ending a client's own process, or `kill` on macOS or Windows, so keep to this rule there yourself.

```text
`tj review` fails on a store fault, and an open design by another session covers the store.
Instead of: pushing a fix to that design's branch, or closing the tabs that hold the store.
Do: file the fault with that session as owner, tell Tommy, and go on with what the fault doesn't stop.
```

## Check

Check that every branch, pull request, design and issue you or a subagent changed, beyond a comment recording something on an item, is this session's own or one Tommy asked it to change, that each fault found in another's work is an item its owner was given and Tommy was told of, and that no other session, its tab or its processes were ended unless Tommy asked for it and it had no work left.
