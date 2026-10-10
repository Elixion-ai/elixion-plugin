---
name: setup-tracker
description: "Make Elixion this repo's issue tracker for engineering skills that read docs/agents/issue-tracker.md (Matt Pocock's to-tickets, wayfinder, triage, to-spec and friends). Writes that file from a seed and records it in CLAUDE.md or AGENTS.md. Run once per repo."
disable-model-invocation: true
---

# Set up Elixion as the issue tracker

Skills such as `/to-tickets`, `/wayfinder` and `/triage` do not talk to a
tracker directly. They read `docs/agents/issue-tracker.md`, which
`/setup-matt-pocock-skills` writes, and follow whatever workflow it
describes. That setup offers GitHub, GitLab and local markdown as named
options and an **Other** option where the user describes any other tracker
in prose.

This skill writes the Elixion version of that file, so the user never has to
describe the connector by hand, and the downstream skills operate the
Elixion board through it.

## Process

### 1. Explore

Read before writing:

- `docs/agents/issue-tracker.md`: does it exist? If it already describes
  Elixion, this skill has run before; offer to refresh it from the seed and
  stop if the user declines. If it describes another tracker, say which one
  and ask before replacing it.
- `CLAUDE.md` and `AGENTS.md` at the repo root: which exists, and does either
  already hold an `## Agent skills` section with an `### Issue tracker`
  sub-block?
- `docs/agents/triage-labels.md`: present or not. Elixion labels are free
  strings, so the default vocabulary works unchanged; this skill never edits
  that file.

### 2. Find the project

`list_projects` through the Elixion connector. If the connector is not
available, stop and tell the user to install the `elixion` plugin and run
`/mcp` to sign in; nothing can be written without it.

With exactly one project, use it. With several, ask which one this repo
tracks work in. Keep the project's key and name.

### 3. Show the draft

Build `docs/agents/issue-tracker.md` from
[issue-tracker-elixion.md](./issue-tracker-elixion.md), replacing every
`<PROJECT_KEY>` and `<PROJECT_NAME>` with the project chosen in step 2.
Change nothing else: the sections and their headings are what the
downstream skills look for.

Show the user the file and the `### Issue tracker` block that will go into
`CLAUDE.md` or `AGENTS.md`:

```markdown
### Issue tracker

Issues live on the Elixion board for project `<PROJECT_KEY>`, operated through the Elixion connector. See `docs/agents/issue-tracker.md`.
```

Let them edit before writing.

### 4. Write

Write `docs/agents/issue-tracker.md`, creating the directory if needed.

Then record it:

- If `CLAUDE.md` exists, edit it. Otherwise, if `AGENTS.md` exists, edit it.
  If neither exists, ask which one to create.
- If the file already has an `## Agent skills` section, replace only its
  `### Issue tracker` sub-block in place, or add that sub-block at the top of
  the section when it is missing. Leave `### Triage labels` and
  `### Domain docs` exactly as they are.
- If there is no `## Agent skills` section, append one holding just the
  `### Issue tracker` sub-block. `/setup-matt-pocock-skills` fills in the
  rest when it runs, and treats this file as its own prior output.

### 5. Done

Tell the user which skills now read this file, and that
`/setup-matt-pocock-skills` can still be run for triage labels and domain
docs. Its exploration step reads `docs/agents/` first, so it should find
Elixion already configured; if it still asks for a tracker, the answer is
**Other**, pointing at the file this skill just wrote.
