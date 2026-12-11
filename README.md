# stigmergy

A Claude Code plugin for running long software efforts as a loop of short agent
sessions that **never talk to each other**.

> *Stigmergy* — coordination through traces left in a shared environment. An ant
> changes the ground; the next ant reads the changed ground and changes it again;
> a structure appears that no ant planned and no ant remembers building.

## The idea

A **colony** is a GitHub repository holding a plan and a task queue, and no
source code. Agent sessions take turns at it. Everything a session needs, it
reads from the repo — the roadmap, the open issues, the labels, the assignees,
what the last run wrote. Everything it wants the next session to know, it writes
back there before it ends.

Two consequences make the loop worth running:

- **It survives anything.** A session can die mid-run, run twice, or run a week
  later. The next one reads the repo and knows exactly where things stand.
- **A human steers by editing, not by chatting.** Change the roadmap and the next
  run plans around it. Comment on an issue and the next run answers you — even a
  blocked one, because `gate:human` stops work on an issue and not talk about
  it. Answer a question and remove its `gate:human` label, and the next run folds
  the answer into the plan and re-scopes the queue. Add `hold` to the
  loop-control issue and everything stops.

Work runs in **phases**, in order. Every task belongs to one, and only the
current phase gets built — but any phase can be planned for, so a question that
surfaces in phase 1 about phase 3 gets asked, answered and written into the
roadmap while phase 1 is still running. A phase ends when its tasks are done
*and* a human agrees: the colony posts what landed, what was deferred and which
exit criteria are met, and waits for the human to close the phase issue. That
click is the only thing in the loop a human must do to keep it moving.

A session takes exactly one role per run — **Curator** (owns the plan and the
colony's replies), **Triage** (owns every open PR), **Reviewer** (reviews every
PR the colony opens) or **Builder** (opens new work) — and the role decides what
it may touch. The boundaries are what keep two sessions off one branch.

The Reviewer runs the review through [codex](https://developers.openai.com/codex),
not Claude, and then checks every finding against the source before posting it.
A review written by the model that wrote the branch agrees with it — the same
machine produced both halves. A second model is wrong in different places, and
the disagreements are the yield. It comments and never approves: merging stays a
human's call, and an approval an agent can write is a signature an agent can
forge.

A colony is driven by a cheap **dispatcher** that only asks *is there work?* and
an expensive **worker** it fires when the answer is yes. An idle week costs
almost nothing.

By default the loop lives in a [rex](https://www.superlogical.com/rex/docs/what-is-rex)
session on a machine of yours. You open the session and start the dispatcher in
its first window; it stays there deciding, and each worker it fires is another
window beside it, which you can watch, scroll back through, or take over.

## Install

```bash
claude
```

Then, in the session:

```
/plugin marketplace add westonpace/stigmergy
/plugin install stigmergy@stigmergy
```

## Use

Take one turn at a colony:

```
/stigmergy westonpace/lance-index-plugins
```

Or run it with no argument from inside a clone of the coordination repo.

Run the same command inside a rex terminal and it takes over that window as the
colony's dispatcher instead, looping until you stop it.

To found a new colony, point the command at a repo with no `COLONY.md` and it
will offer to set one up: plan documents, labels, the loop-control issue, and the
loop itself.

## What's in here

| Path | What it is |
|---|---|
| `skills/stigmergy/SKILL.md` | The protocol: the one rule, the roles, claiming, the hard rules |
| `skills/stigmergy/references/roles.md` | Full definition of Curator, Triage, Reviewer, Builder |
| `skills/stigmergy/references/review.md` | Reviewing with codex: when a PR is reviewable, the call, verifying findings, posting |
| `skills/stigmergy/references/phases.md` | Phases: the current phase, what may be planned vs built, how a phase completes |
| `skills/stigmergy/references/dispatcher.md` | The dispatcher/worker split and the decision procedure |
| `skills/stigmergy/references/rex.md` | Running the loop on rex: the dispatcher's pass, firing a worker, stopping |
| `skills/stigmergy/references/setup.md` | Founding a colony |
| `skills/stigmergy/references/colony-template.md` | The `COLONY.md` template |
| `commands/stigmergy.md` | `/stigmergy` |

Nothing here is specific to any one effort. Everything that is lives in the
colony's own `COLONY.md`.

## Colonies in the wild

- [westonpace/lance-index-plugins](https://github.com/westonpace/lance-index-plugins)
  — turning Lance's secondary indexes into plugins.

## License

Apache-2.0
