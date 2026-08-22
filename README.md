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

## Composing with other skills

If you already use skills that generate plans or task lists — spec
writers, planners, reviewers — those lists normally evaporate when the
session ends. `track-work` is designed to sit underneath them: it lets the
other skill do its job, then persists what it produced, keeping its wording
and linking the issues so the structure survives too.

It is the memory layer, never a replacement for the skill that did the
thinking.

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
the full connector — all 50 tools, unlimited projects and issues, no
credit card.

## Development

```bash
claude --plugin-dir ./plugins/elixion   # load locally
claude plugin validate ./plugins/elixion
```

## Licence

MIT — see [LICENSE](LICENSE).
