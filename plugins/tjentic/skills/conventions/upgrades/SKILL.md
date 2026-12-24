---
name: upgrades
description: Use when updating Claude Code or Codex, moving clients.toml, reading a client's release notes, or finding that a client is newer than its pin or now does something TJ works around, to tell the user which gaps and workarounds TJ no longer needs.
---

# Client upgrades

Owns what a new version of Claude Code or Codex lets TJentic drop. It applies `dev:workarounds` with the client as the dependency.

- List what TJentic does only because of that client: the gaps in it that [tjentic/tjentic](https://github.com/tjentic/tjentic) records in its open items, docs, designs and plans, and the `WORKAROUND(` labels that name it in that repository and the one you are in.
- Read the client's release notes from the version `clients.toml` in tjentic/tjentic pinned before the change to the new one, and match each change to that list. Confirm a match on the new version, with the gap's acceptance case where it has one, before saying it is fixed.
- Tell the user each match, unasked and first in the reply: the client and version, what it now does, what TJ can delete, and what stays because the user wants it either way. With no match, say in one line which versions you compared.
- Once the user agrees and `clients.toml` pins a version that has the fix, delete the replaced code and what documents it, and close its item with the evidence. Where an accepted design decided it, change the design first.

```text
"Claude Code 2.1.360 can now unload a plugin folder; I tried it. TJ no longer needs to restart
the session to reload plugins, so that code can go. Choosing which plugins load stays yours."
```

## Check

Check that every recorded gap and label naming the client was compared with every version from the earlier pin to the new one, that each match was confirmed on the new version, that the user was told what can go and what stays, and that nothing was deleted before `clients.toml` pinned the fix.
