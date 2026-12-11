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
  **Divide it into phases.** Each one gets a goal and a set of exit criteria
  concrete enough that a human can look at them and say yes. Three to six for a
  first colony; a phase you cannot describe the end of is two phases.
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
gh label create phase      --description "This issue is a phase"       --color 0E8A16
```

Then one `phase:<n>` label per phase:

```bash
for n in 1 2 3; do
  gh label create "phase:$n" --description "Belongs to phase $n" --color C5DEF5
done
```

Add whatever stage and kind labels the effort needs, and record them in
`COLONY.md`.

## 5. The loop-control issue

Open issue #1, titled **Loop control**, labelled `loop-control`. It is two
things at once:

- the kill switch — add `hold` to it and the loop stops;
- the run log — every run appends one line, including runs that do nothing.

Pin it.

## 6. The phase issues

One open issue per phase, labelled `phase` and its own `phase:<n>`, titled
`Phase <n>: <name>`. The body is the phase's goal and its exit criteria, copied
from the roadmap.

These are the only issues a human must act on to keep the colony moving: the
lowest-numbered open one is the current phase, and closing it is how a human
agrees the phase is done. Open them all at founding, even the ones months out —
later phases need somewhere to hang the work that earlier phases discover.

Record the number-to-issue mapping in `COLONY.md`. See `references/phases.md`.

## 7. The task queue

Open one issue per task. A good task issue is one PR's worth of work, names the
files it expects to touch, and says how to tell it is done. **Label every one
with its phase** — a task with no `phase:<n>` label is invisible to Builders.
Label anything that needs a human decision `gate:human` from the start — an
unasked question surfaces later as a wrong PR.

Phase 1 needs a real queue before the loop starts. Later phases can be a single
placeholder issue each; the colony will fill them in as it learns, which is most
of what it learns.

## 8. The loop

Decide where it runs and write that into `COLONY.md` — the shapes are in
`dispatcher.md`. On rex, which is the default, there is nothing to create: the
loop is a session you open when you want it running.

On the machine that will host it, once:

```bash
rex skill setup     # teach the agent the rex CLI; see rex.md
```

Clone the coordination repo there, fill in the working directory and the
intervals in `COLONY.md`, and give the dispatcher the cheaper model. It is making
one decision from a handful of API calls, not building anything.

If the colony is to review its own PRs, install codex on the same box and
authenticate it:

```bash
codex --version                    # it must be on PATH in a worker window
codex review --help                # record the flags this version takes
```

Write the command that works into `COLONY.md` under **Review**, along with the
target repo clone the Reviewer will check PRs out in. A colony with no codex
sets `Review: no` instead; a Reviewer whose command silently fails reports no
findings forever, which reads exactly like good code. See
`references/review.md`.

## 9. First run

Start the loop:

```bash
rex new "colony: <effort>" --cwd <working directory>
```

Then, in that window, `/stigmergy <owner>/<repo>`.

Watch the first pass. It should either name the work it found and open a worker
window, or say precisely why there is none. If it says something vague, the
colony's state is not legible yet — fix the issues or `COLONY.md`, not the
prompt.

Let the first worker finish before you walk away. The things that go wrong on run
one are a wrong working directory, a `gh` that is not authenticated on that box,
and a target repo the worker cannot push to — all three are obvious in the worker
window and invisible in the issue log.
