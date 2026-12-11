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

- `ROADMAP.md` — the architecture, the phases, and the order the work happens in.
- `DECISIONS.md` — what was decided, when, and what it ruled out.

## Phases

| | |
|---|---|
| Phases | yes — build only the current one; plan any of them |
| Phase issues | one per phase, labelled `phase` and `phase:<n>`, titled `Phase <n>: <name>` |
| Current phase | the lowest-numbered phase issue still open |
| Completion | a human closes the phase issue; the colony only proposes |
| Described in | `ROADMAP.md` — goal and exit criteria per phase |

| Phase | Name | Issue |
|---|---|---|
| 1 | `<name>` | #`<n>` |
| 2 | `<name>` | #`<n>` |

A colony that does not run in phases replaces this whole section with one line —
`Phases: no — every unblocked task is eligible.` — and drops the phase labels
below.

## Labels

| Label | Meaning |
|---|---|
| `gate:human` | Blocked on a human: no claim, no branch, no PR. Still answer its comments. Never remove the label. |
| `blocked` | Blocked on another issue. Name which one in the body. |
| `hold` | On the loop-control issue only: stop the loop. |
| `phase` | This issue *is* a phase. Open means live; a human closing it completes the phase. |
| `phase:<n>` | Which phase this task belongs to. On the phase issue too, so it sorts. |
| `<...>` | Effort-specific stage or kind labels. |

## Review

| | |
|---|---|
| Review | yes — a Reviewer runs codex over every settled PR |
| Review command | `codex exec --sandbox read-only --cd "$TARGET" "$PROMPT"` |
| Review rounds per PR | 3 |
| Target repo clone for review | `<absolute path, or "the reviewer clones it">` |
| Credentials | `CODEX_API_KEY` is set on the box that runs workers |

A colony that does not review replaces this whole section with one line —
`Review: no.` — and the dispatcher skips the review check. Do that if codex is
not installed where the workers run, or if the loop runs as a scheduled cloud
routine, where it is not.

Verify the command on the box before writing it here: run `codex --help` and
`codex review --help`, and record what that version actually accepts. A command
with a rejected flag produces a Reviewer that reports no findings forever.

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

## The loop

Running on **rex**, as a live dispatcher window. See `references/rex.md`.

| | |
|---|---|
| Rex session label | `colony: <effort>` |
| Rex server | local, or a host label from `rex hosts` |
| Worker working directory | `<absolute path to the coordination repo clone>` |
| Target repo clone | `<absolute path, or "the worker clones it">` |
| Worker command | `claude --dangerously-skip-permissions -p "$PROMPT"` |
| Reviewer needs | `codex` on `PATH` in the worker window |
| Max workers at once | 1 |
| Poll interval, idle | 10m |
| Heartbeat log interval | 6h |
| Worker wait bound | 45m |
| Consecutive failures before stopping | 3 |
| Finished worker windows kept | 3 |

Start it by hand: `rex new "colony: <effort>" --cwd <working directory>`, then
`/stigmergy <owner>/<repo>` in that window.
```
