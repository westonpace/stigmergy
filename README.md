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
  run plans around it. Answer a question in an issue and remove its `gate:human`
  label, and the next run folds the answer into the plan and re-scopes the queue.
  Add `hold` to the loop-control issue and everything stops.

A session takes exactly one role per run — **Curator** (owns the plan), **Triage**
(owns every open PR), or **Builder** (opens new work) — and the role decides what
it may touch. The boundaries are what keep two sessions off one branch.

Unattended, a colony is driven by two scheduled routines: a cheap hourly
**dispatcher** that only asks *is there work?*, and an expensive **worker** it
fires when the answer is yes. An idle week costs almost nothing.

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

To found a new colony, point the command at a repo with no `COLONY.md` and it
will offer to set one up: plan documents, labels, the loop-control issue, and the
two routines.

## What's in here

| Path | What it is |
|---|---|
| `skills/stigmergy/SKILL.md` | The protocol: the one rule, the roles, claiming, the hard rules |
| `skills/stigmergy/references/roles.md` | Full definition of Curator, Triage, Builder |
| `skills/stigmergy/references/dispatcher.md` | The two-routine design and the dispatcher's decision procedure |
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
