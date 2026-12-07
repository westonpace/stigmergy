# Founding a colony

Do this once, with the human present. A colony founded without a plan is a loop
that burns money producing nothing — the queue, not the agent, is what makes the
work good.

## 1. The coordination repo

A repository that holds the plan and the queue and **no source code**. Separate
from the target repo, for three reasons:

- Plan changes and code changes are reviewed by different people.
- The dispatcher can read the whole thing for almost nothing.
- There is no in-tree copy to keep in sync, so there is exactly one answer to
  "what is the plan".

```bash
gh repo create <owner>/<repo> --public \
  --description "Coordination repo for <effort>: roadmap, task queue, open questions."
```

## 2. The plan documents

Before any agent runs. At minimum:

- **`ROADMAP.md`** — the target shape, the decisions that shape the migration,
  and the order the work happens in. It describes a destination, not current
  behaviour. Agents do not argue with it; a human edits it to change course.
- **`DECISIONS.md`** — newest first. Each entry says what was decided, by whom,
  when, **and what it rules out**. The last part is what keeps a later session
  from re-opening a settled question.
- **`README.md`** — what the effort is, how to read the repo, and how a human
  steers it.

Seed the roadmap with measured ground truth — sizes, dependency edges, call-site
counts — and date it. Every later run can then check its assumptions against
something real instead of re-deriving them.

## 3. `COLONY.md`

Copy `colony-template.md` and fill it in. This is what points a session at the
right repos, labels and rules.

## 4. Labels

```bash
gh label create gate:human --description "Blocked on a human decision" --color B60205
gh label create blocked    --description "Blocked on another issue"    --color D93F0B
gh label create hold       --description "Stop the loop"               --color 000000
```

Add whatever stage and kind labels the effort needs, and record them in
`COLONY.md`.

## 5. The loop-control issue

Open issue #1, titled **Loop control**, labelled `loop-control`. It is two
things at once:

- the kill switch — add `hold` to it and both routines stop;
- the run log — every run appends one line, including runs that do nothing.

Pin it.

## 6. The task queue

Open one issue per task. A good task issue is one PR's worth of work, names the
files it expects to touch, and says how to tell it is done. Label anything that
needs a human decision `gate:human` from the start — an unasked question
surfaces later as a wrong PR.

## 7. The routines

Create the dispatcher and the worker as described in `dispatcher.md`, with the
prompts given there. Record their IDs, schedules and environments in
`COLONY.md`, so a human reading the repo knows what is running without leaving
it.

Give the dispatcher the cheaper model and the smaller environment. It is making
one decision from a handful of API calls, not building anything.

## 8. First run

Fire the dispatcher by hand and read its log line. It should either name the work
it found or say precisely why there is none. If it says something vague, the
colony's state is not legible yet — fix the issues or `COLONY.md`, not the
prompt.
