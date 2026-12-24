---
name: overview
description: Use when starting, planning, delegating or reviewing any work on TJentic, to know what TJentic is, who owns what and what it never does.
metadata:
  always-on: true
---

# TJentic

Owns what every agent developing TJentic knows from its first message.

TJentic (`tj`) is the one program a person starts to work with coding agents. It runs Claude Code and Codex and makes that person's way of working hold every time: whatever code can do or enforce, TJ does, so neither they nor an agent has to remember it. It is all of these at once:

- **One way into both clients.** `tj claude` and `tj codex` do what the client's own command does and more, and make both behave the same, such as following pull requests through `tj watch`. TJ runs each client unmodified and controls it from outside wherever it can.
- **Each repository's standards.** Its plugins load in every session, at their pins, and stay current with nobody updating them.
- **Organised work.** Work items have a priority and one owner, and every delegation has a lane. [tjentic:concepts](../concepts/SKILL.md) says how these fit together.
- **Finished work.** TJ reviews a pull request's exact head and merges it where the repository allows.
- **Anywhere a command runs.** Any terminal, app or editor that can start a command can start TJ, such as T3 Code. Design every feature to work in all of them, never only in a terminal or in one such as Kitty.

Not all of this is built. Read the code or `docs/` before saying that TJ does something.

- TJ owns sessions, lanes, delegation, merging, pins and reloads. Publishers own their rules. The marketplace a repository declares lists the plugins and their pins. Each repository chooses its plugins, tracker and merge authority.
- TJ works in any repository, with any standards or none, and its code, messages and docs name no particular one.
- TJ uses a hook or other code inside a client only as a last resort, as [tjentic:clients](../clients/SKILL.md) says. It never types into a client's composer, gives agents a bot identity, approves on the developer's behalf, has a pin moved by hand, or merges without the repository's grant and its passed checks.
- An agent either can do a thing or it can't: what it may not do, TJ makes impossible. A rule asking agents not to do it only stands in until TJ's code ships.
- Before proposing or writing a feature, rule, skill, fix or note, ask whether code can produce or check its one right result. If so its home is code, not a skill. [tjentic:placement](../placement/SKILL.md) decides the rest.

The [vision](https://github.com/tjentic/tjentic/blob/main/VISION.md) decides everything else about what TJ is. Read it before changing what TJ does.

## Check

Check that the change serves what TJentic is, works wherever a command can be started and keeps each of these owners and nevers, that nothing unbuilt was described as working, and that its home was decided first.
