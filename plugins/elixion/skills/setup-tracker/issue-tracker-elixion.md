# Issue tracker: Elixion

Issues and specs for this repo live on the Elixion board of project **`<PROJECT_KEY>`** (`<PROJECT_NAME>`). Use the Elixion connector (the `elixion` MCP server the `elixion` plugin installs) for every operation. There is no CLI to shell out to; every tool named below is a connector tool.

Pass `<PROJECT_KEY>` as `project` wherever a tool takes one. Issue keys look like `<PROJECT_KEY>-123` and every tool accepts a key in place of a UUID. The exceptions are `assignee_id` and `sprint_id`, which take the ids that `whoami`, `list_project_members` and `list_sprints` return.

## Conventions

- **Create an issue**: `create_issue(project, title, type, description, priority, labels, epic_id)`. `type` is `TASK`, `STORY`, `BUG` or `EPIC`. The description is plain text or Markdown; the ticket template's sections (Context, Blocked by, Acceptance criteria) go in the description as headings.
- **Read an issue**: `get_issue(id, full=true)`. The default read clips long fields; read with `full=true` before quoting or rewriting a description. A long comment thread comes from `list_issue_comments(id)`.
- **List issues**: `list_issues(project, status=[...], labels=[...], epic_id, assignee_id, is_blocked)`. Rows are newest first and each carries `key`, `status`, `labels`, `epic_key`, `is_blocked`, `blocked_by` (keys of its open blockers) and `held_by_id`. For anything the filters cannot express use `search_issues(query)` with EQL, for example `project = "<PROJECT_KEY>" AND labels IN ("needs-triage") AND status != DONE`.
- **Make an issue a sub-issue of a parent**: the parent of a group of tickets is an **epic**. If the parent is an `EPIC`, pass its key as `epic_id` on `create_issue`, or move an existing issue under it with `update_issue(id, epic_id)`. If the parent is an ordinary issue, link them with `manage_issue_link(action="link", id=<child>, target=<parent>, type="RELATES_TO")` and put `Part of <parent key>` at the top of the child's description.
- **Comment on an issue**: `add_issue_comment(id, content)`.
- **Apply / remove labels**: labels are free strings on the issue; nothing has to be registered first. `update_issue(id, labels=[...])` **replaces** the whole list, so read the current `labels` from `get_issue` and write the union (to add) or the remainder (to remove).
- **Assign**: `claim_issue(id)` takes an unassigned issue for the connected user and moves it to `IN_PROGRESS` in one atomic step. `assign_issue(id, assignee_id)` hands it to someone else; `whoami` gives your own `user_id`.
- **Change status**: `transition_issue_status(id, status)` with `BACKLOG`, `TODO`, `IN_PROGRESS`, `IN_REVIEW` or `DEFERRED`, plus any status the project defines.
- **Close**: see **When a skill says "close"** below. The connector never sets `DONE`.
- **Link two issues**: `manage_issue_link(action="link", id, target, type)` with `BLOCKS`, `BLOCKED_BY`, `RELATES_TO`, `DUPLICATES` or `CAUSES`. The inverse is written automatically.

## The automation ceiling

`IN_REVIEW` is the highest status the connector can set. `DONE` (and any Done-group status the project defines) is the reporter's acceptance step and a request for it is refused. Skills that "close" a ticket therefore leave it in `IN_REVIEW` with a resolution comment, and a human moves it to `DONE`.

One consequence matters for dependency tracking: Elixion releases the issues a blocker holds only when the blocker reaches `DONE`. A ticket resolved through the connector still shows `is_blocked: true` on everything behind it until a human accepts it. The **Frontier query** below accounts for this by reading blocker statuses instead of trusting the flag.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

Elixion holds issues only; pull requests stay on the git host. When set to `yes`, read, comment on and close PRs with the host's CLI (`gh pr ...` on GitHub, `glab mr ...` on GitLab) and record each triage decision on the matching Elixion issue, creating one with `create_issue` if none exists. A bare `#42` is a git-host number; an Elixion ticket is always `<PROJECT_KEY>-42`.

## When a skill says "publish to the issue tracker"

Create an Elixion issue with `create_issue` in project `<PROJECT_KEY>`. Apply the triage label the skill names through `labels`. When publishing a set of tickets with blocking edges, create the blockers first so every edge can name a real key, then wire the edges in a second pass with `manage_issue_link(type="BLOCKED_BY")`. If the source was an existing epic, pass its key as `epic_id`; if it was an ordinary issue, use the sub-issue convention above.

## When a skill says "fetch the relevant ticket"

`get_issue(<key>, full=true)`. The user will normally pass the key directly; `search_issues` finds it from a title fragment otherwise.

## When a skill says "close"

- **Resolved** (the work or decision is done): post the resolution with `add_issue_comment`, then `transition_issue_status(id, "IN_REVIEW")`. Tell the user it is waiting for their acceptance.
- **Will not be actioned** (`wontfix`, out of scope, duplicate): post the reason with `add_issue_comment`, apply the `wontfix` label, then `transition_issue_status(id, "DEFERRED")`. For a duplicate also link it with `manage_issue_link(type="DUPLICATES")`.

Never move an issue to `DONE` and never archive one unless the user asks.

## Wayfinding operations

Used by `/wayfinder`. The **map** is an epic and the **child** tickets are the issues filed under it.

- **Map**: `create_issue(project, title, type="EPIC", labels=["wayfinder:map"], description=<Notes / Decisions-so-far / Fog body>)`.
- **Child ticket**: `create_issue(project, title, type="TASK", epic_id=<map key>, labels=["wayfinder:<type>"])` with `<type>` one of `research`, `prototype`, `grilling`, `task`, and the question in the description. Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: Elixion's native dependency link, visible on the board and in the issue. `manage_issue_link(action="link", id=<child>, target=<blocker>, type="BLOCKED_BY")`. No body convention is needed. A ticket is unblocked when every blocker has been resolved, meaning it is at `IN_REVIEW`, `DONE` or `DEFERRED`.
- **Frontier query**: `list_issues(project, epic_id=<map key>, status=["BACKLOG", "TODO"], page_size=100)`. Drop any row whose `held_by_id` is set. For each remaining row with a non-empty `blocked_by`, look up those keys' statuses (most are in the same listing; `get_issue` for the rest) and keep the row only if every blocker is at `IN_REVIEW`, `DONE` or `DEFERRED`. Do not use `is_blocked` alone: it stays true until a human accepts the blocker. Rows come newest first, so the first in map order is the **last** surviving row.
- **Claim**: `claim_issue(<key>)`, the session's first write. It assigns the ticket to you and moves it to `IN_PROGRESS`; a result of `lost` means another session has it, so take the next frontier ticket.
- **Resolve**: `add_issue_comment(<key>, <answer>)`, then `transition_issue_status(<key>, "IN_REVIEW")`, then append the context pointer (gist plus link) to the map's Decisions-so-far: read the map with `get_issue(<map key>, full=true)`, insert the line under that heading and write it back with `update_issue(<map key>, description=...)`. If the read was truncated, use `append_to_issue_description` instead of rewriting.
- **Out of scope**: comment with the reason, label `wontfix`, `transition_issue_status(<key>, "DEFERRED")`, and leave one line in the map's Out-of-scope section.

## Triage labels

Elixion labels are free strings, so the five canonical triage labels in `docs/agents/triage-labels.md` work as written and nothing has to be created ahead of time. Filter the triage queue with `list_issues(project, labels=["needs-triage"])` or an EQL query over `labels`. A `wontfix` decision follows **When a skill says "close"** above.
