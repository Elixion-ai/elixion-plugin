# Elixion for Claude

Give Claude a project tracker it can actually operate.

Claude plans your work, finds your bugs, and finishes your tasks — and then
the session ends and all of it disappears. This plugin connects Claude to
your [Elixion](https://elixion.ai) board so the work gets recorded as it
happens: issues filed, updated and closed by Claude, without you typing
tickets.

## Install

```
/plugin marketplace add Elixion-ai/elixion-plugin
/plugin install elixion@elixion-plugins
```

Then authenticate once:

```
/mcp
```

Pick **elixion**, sign in, and approve. That's it — the connector is
configured by the plugin, so there is nothing to paste and no config file
to edit.

> If the install summary says `Run /reload-plugins to activate.`, run it.

## What you get

**`track-work`** — Claude keeps your board in sync as work happens. Plans
become issues, bugs get filed the moment they're spotted, and finished work
moves to review. It searches before filing so you don't get duplicates, and
it deliberately files *less* than it could: a board with ten real issues is
useful, one with a hundred generated ones gets abandoned.

**`standup`** — ask "what did I do this week" or "what should I work on"
and get an answer from the board rather than from Claude's memory of the
conversation.

Both are model-invoked: you don't call them, Claude uses them when the
work calls for it.

**`/elixion:setup-tracker`** — make Elixion the issue tracker for skills
that read `docs/agents/issue-tracker.md`, such as
[Matt Pocock's](https://github.com/mattpocock/skills) `/to-tickets`,
`/wayfinder` and `/triage`. Run it once per repo; see below.

## Composing with other skills

If you already use skills that generate plans or task lists — spec
writers, planners, reviewers — those lists normally evaporate when the
session ends. `track-work` is designed to sit underneath them: it lets the
other skill do its job, then persists what it produced, keeping its wording
and linking the issues so the structure survives too.

It is the memory layer, never a replacement for the skill that did the
thinking. It also stays out of the way: if a repo's
`docs/agents/issue-tracker.md` says work is tracked somewhere else, such as
GitHub issues, `track-work` leaves the Elixion board alone rather than
filing everything twice.

### Using Elixion with Matt Pocock's engineering skills

Those skills support GitHub, GitLab and local markdown as named trackers and
take any other tracker through the **Other** option of
`/setup-matt-pocock-skills`, which records a workflow you describe in
`docs/agents/issue-tracker.md`. Instead of describing the connector by hand:

```
/elixion:setup-tracker
```

It picks your project, writes `docs/agents/issue-tracker.md` from
[a ready-made seed](plugins/elixion/skills/setup-tracker/issue-tracker-elixion.md)
written in connector tool names, and records the choice in `CLAUDE.md` or
`AGENTS.md` the way the upstream setup does. From then on `/to-tickets`
publishes tickets to your board with native blocking links, `/wayfinder`
keeps its map as an epic with child tickets, and `/triage` works the queue
with the default label vocabulary.

Run `/setup-matt-pocock-skills` afterwards if you also want its triage
labels and domain docs; it finds the tracker already configured.

One difference from GitHub: "closing" a ticket through the connector moves
it to **IN_REVIEW** with a resolution comment, because acceptance stays a
human step (see below). The seed accounts for this everywhere a skill
expects a closed ticket, including the wayfinder frontier.

## What Claude deliberately cannot do

These are refusals by design, not gaps:

- **It cannot mark an issue TESTING or DONE.** Acceptance is the reporter's
  call, so automation stops at IN_REVIEW.
- **It won't silently overwrite a rich description.** If an issue has
  formatting, images or @-mentions, Claude shows you what would be lost
  before replacing it.
- **It cannot see or touch anything you can't.** Claude acts as you, with
  exactly your Elixion permissions.

## Requirements

An Elixion account. The [free plan](https://elixion.ai/pricing) includes
the full connector with every tool, unlimited projects and issues, no
credit card.

## Development

```bash
claude --plugin-dir ./plugins/elixion   # load locally
claude plugin validate ./plugins/elixion
```

## Licence

MIT — see [LICENSE](LICENSE).
