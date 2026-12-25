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

TJentic is for Tommy's own projects first, then the employer repositories Tommy works in. Whether it is for anyone else isn't decided, so nothing may depend on Tommy's machine, accounts or plugins.

Not all of this is built. Read the code or `docs/` before saying that TJ does something.

- TJ owns sessions, lanes, delegation, merging, pins and reloads. Publishers own their rules, which work in the plain clients without TJ. The marketplace a repository declares lists the plugins and their pins. Each repository chooses its plugins, tracker and merge authority.
- Plugins load only where a repository, or a person's own settings for one clone of it, selects them, never for a whole profile. TJ adds no standards plugin of its own.
- TJ works in any repository, with any standards or none, and its code, messages and docs name no particular one.
- TJ uses a hook or other code inside a client only as a last resort, as [tjentic:clients](../clients/SKILL.md) says. It never types into a client's composer, gives agents a bot identity, approves on the developer's behalf, has a pin moved by hand, or merges without the repository's grant and its passed checks.
- An agent either can do a thing or it can't: what it may not do, TJ makes impossible. A rule asking agents not to do it only stands in until TJ's code ships.
- Before proposing or writing a feature, rule, skill, fix or note, ask whether code can produce or check its one right result. If so its home is code, not a skill. [tjentic:placement](../placement/SKILL.md) decides the rest.

Before changing what TJ does, look for Tommy's decision on it as [tjentic:decisions](../decisions/SKILL.md) says.

## Check

Check that the change serves what TJentic is, works wherever a command can be started and keeps each of these owners and nevers, that nothing unbuilt was described as working, and that its home was decided first.
