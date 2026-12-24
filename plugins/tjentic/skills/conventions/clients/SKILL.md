---
name: clients
description: Use when designing, writing or reviewing how TJ launches, configures, drives or reads Claude Code or Codex, such as plugins, hooks, environment variables, settings, tools or terminal input, or working around something a client can't do.
---

# Client control

Owns how TJ controls Claude Code and Codex.

- Control a client only from outside, through TJ's own driver for it and the interface the client offers programs, such as launch arguments, Codex's app-server or Claude's stream-json. Run the client unmodified.
- Replace a hook, an injected `TJ_*` variable, text typed into the composer or an adapter inside the client with that interface. The `tj watch` monitor the [vision](https://github.com/tjentic/tjentic/blob/main/VISION.md#6-what-tj-never-does) allows carries notices only; give it no other work.
- Give each control to both clients, in sessions started with `tj claude` and `tj codex`.
- When a client offers no way, stop there and record the gap in the plan's [full control section](https://github.com/tjentic/tjentic/blob/main/plans/migration/PLAN.md#full-control-of-claude-and-codex): the client and version checked, what it doesn't offer, and the acceptance case that will close it. Do this instead of a workaround, a rule asking agents to compensate or a report to the client's vendor.

```text
Reload plugins in a running Claude session.
Instead of: a SessionStart hook, or typing /reload-plugins into the composer.
Write: the driver resumes the session between turns with the new --plugin-dir.
```

## Check

Check that every control passes through TJ's driver and an interface the client offers, that both clients have it or the plan records the gap with its version and acceptance case, and that nothing new runs inside a client.
