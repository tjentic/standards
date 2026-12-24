---
name: clients
description: Use when designing, writing or reviewing how TJ launches, configures, drives or reads Claude Code or Codex, such as plugins, hooks, environment variables, settings, terminal input or other features, or working around something a client can't do.
---

# Client control

Owns how TJ controls Claude Code and Codex.

- Control a client from outside first, through TJ's own driver for it and the interface the client offers programs, such as launch arguments, Codex's app-server, Claude's stream-json or a command that prints its state. Run the client unmodified.
- Use a hook, or other plugin code that runs inside the client, only as the last resort, when nothing outside can do the job, and say in the design or pull request what you checked. This outranks the vision's "never" on hooks. Keep hooks few, ship each with `tj` so none is updated separately, and record a failure for `tj report` instead of showing it in the session.
- Replace a hook whose job an outside interface can do, an injected `TJ_*` variable, text typed into the composer or an adapter inside the client with that interface. The `tj watch` monitor the [vision](https://github.com/tjentic/tjentic/blob/main/VISION.md#6-what-tj-never-does) allows carries notices only; give it no other work.
- Give each control to both clients, in sessions started with `tj claude` and `tj codex`.
- When a client offers no way, not even a hook, stop there and record the gap as an item in [tjentic/tjentic](https://github.com/tjentic/tjentic/issues): the client and version checked, what it doesn't offer, and the acceptance case that will close it. Do this instead of a workaround, a report to the client's vendor or a rule asking agents to compensate, other than one [tjentic:placement](../placement/SKILL.md) lets stand in.

```text
Reload plugins in a running Claude session.
Instead of: a SessionStart hook, or typing /reload-plugins into the composer.
Write: the driver resumes the session between turns with the new --plugin-dir.

Know when a Claude session waits on a permission prompt.
Instead of: a hook on the session's state.
Write: read `claude agents --json`.
```

## Check

Check that every control passes through TJ's driver and an interface the client offers, or is a hook whose design or pull request says why nothing outside the client can do the job, that both clients have it or an item records the gap with its version and acceptance case, and that each hook ships with `tj` and shows no failure in the session.
