---
name: layout
description: Use when designing, writing, moving or reviewing Rust code in tjentic/tjentic, such as a new file, module or command, a match on Client, or anything that differs between agents such as Claude and Codex, terminals or apps, to put it in its place.
metadata:
  covers-files: ["src/**/*.rs"]
  loads-on: {write: src/export.rs}
  not-on: {write: tests/it/export.rs}
---

# Layout of tjentic/tjentic

Owns where code goes in the `src/` of [tjentic/tjentic](https://github.com/tjentic/tjentic). `rust:project-layout` owns what holds in any Rust package.

- Follow the accepted [file layout](https://github.com/tjentic/tjentic/blob/main/designs/anywhere/design.md#6-file-layout). Give a feature its own file or folder, with the code every agent shares flat in it, and add `claude.rs` or `codex.rs` there only for what that agent does differently.
- Put what is about one agent as a whole, such as starting it or speaking its protocol, in `agents/<agent>/`, and what only one terminal or app does in its own file in `terminal/` or `app/`.
- Keep a file in `cli/` to reading its arguments and printing the result. Its work goes in the library, beside what it works on, and takes plain values.
- Make each rule TJ holds sessions to a gate: a table under its feature, such as `[gates.items.ownership]`, and the file of that name, `gates/items/ownership.rs`, which gives what breaks the rule to `Mode::hold`. Ask it on every route to the step, instead of writing a check into one command.

Until the rest of this layout lands ([#592](https://github.com/tjentic/tjentic/issues/592), being built in [#749](https://github.com/tjentic/tjentic/pull/749)):

- Put a new difference between agents behind a method of `Driver` or `Transport`, instead of a new `match` on `Client`. Each agent's folder implements the method, by calling the feature's own file for that agent where it has one.
- Keep using `Client`, `Family` and today's settings where the code needs an agent's name, models or default lanes. That build replaces them, so add no replacement of your own.
- Leave existing files and `Client` branches where they are. That build moves them.

```text
A new command that reads each client's transcript:
Instead of: `match client { Client::Claude => …, Client::Codex => … }` in `cli/usage.rs`.
Write: `usage.rs` with what both share, `usage/claude.rs` and `usage/codex.rs` with each format,
reached through `Driver`, and a `cli/usage.rs` that only prints.
```

## Check

Check that each new file is where the accepted layout has it, that a file for one agent, terminal or app holds only what differs there, that `cli/` holds only arguments and printing, that each rule TJ holds sessions to is a gate asked on every route to its step, and that no new code outside an agent's own files branches on which agent it is, moves existing code, or replaces `Client`, `Family` or today's settings, before the rest of the layout lands.
