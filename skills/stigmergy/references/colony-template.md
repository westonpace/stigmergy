# `COLONY.md` template

Copy this to the root of the coordination repo and fill it in. It is the only
file the skill requires, and it holds everything the skill does not: the names,
the numbers, and the local rules of one particular effort.

Keep it short. If a rule would be true of any colony, it belongs in the skill,
not here.

---

```markdown
# Colony

Configuration for the [stigmergy](https://github.com/westonpace/stigmergy) loop.
The protocol lives in that skill; this file holds only what is specific to this
effort.

## Identity

| | |
|---|---|
| Coordination repo | `<owner>/<repo>` — this one. Plan and queue; no source. |
| Target repo | `<owner>/<repo>` — where code PRs land. |
| Branch prefix | `<prefix>` — only these count toward the PR cap. |
| Open PR cap | `<n>` |
| Loop-control issue | #1 |

## Plan documents

Read these at the start of every run:

- `ROADMAP.md` — the architecture and the order the work happens in.
- `DECISIONS.md` — what was decided, when, and what it ruled out.

## Labels

| Label | Meaning |
|---|---|
| `gate:human` | Blocked on a human. Never work it; never remove the label. |
| `blocked` | Blocked on another issue. Name which one in the body. |
| `hold` | On the loop-control issue only: stop the loop. |
| `<...>` | Effort-specific stage or kind labels. |

## Working in the target repo

Rules that are true of this codebase and not of others — how to verify a change
cheaply, what not to run, what a search will miss.

- <verification command, and anything that must not be run>
- <files that must stay in sync>
- <known traps when reading dependencies>
- Follow the target repo's own contributor docs for style and testing.

## Escalate on

In addition to the skill's triggers:

- <effort-specific decisions that need a human>

## Routines

| Routine | ID | Schedule | Environment | Model |
|---|---|---|---|---|
| dispatcher | `<id>` | `<cron>` | `<env>` | `<model>` |
| worker | `<id>` | fired on demand | `<env>` | `<model>` |

Managed at <https://claude.ai/code/routines>.
```
