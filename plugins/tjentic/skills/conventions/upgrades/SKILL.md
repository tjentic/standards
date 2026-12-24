---
name: upgrades
description: Use when Claude Code or Codex has a new version or release notes, clients.toml moves, the installed client is newer than its pin, or a client now does something TJ works around, to tell the user which gaps and workarounds TJ no longer needs.
---

# Client upgrades

Owns what a new version of Claude Code or Codex lets TJentic drop. It applies `dev:workarounds` with the client as the dependency.

- List what TJ does only because of that client: the gaps in the [plan](https://github.com/tjentic/tjentic/blob/main/plans/migration/PLAN.md#full-control-of-claude-and-codex), the open items in [tjentic/tjentic](https://github.com/tjentic/tjentic/issues) that record a gap in it, and the `WORKAROUND(` labels that name it.
- Read the client's release notes from the version `clients.toml` pins to the new one, and match each change to that list. Confirm a match on the new version, with the gap's acceptance case where it has one, before saying it is fixed.
- Tell the user each match, unasked and first in the reply: the client and version, what it now does, what TJ can delete, and what stays because the user wants it either way. With no match, say in one line which versions you compared.
- Once the user agrees, delete the replaced code with its tests, docs, plan entry and item. Where an accepted design decided it, change the design first.

```text
"Claude Code 2.1.360 can now unload a plugin folder; I tried it. TJ no longer needs to restart
the session to reload plugins, so that code can go. Choosing which plugins load stays yours."
```

## Check

Check that every gap, item and label naming the client was compared with every version between the pin and the new one, that each match was confirmed on the new version, and that the user was told what can go and what stays.
