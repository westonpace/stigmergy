# Phases

Work in a colony happens in **phases**, run strictly in order. Every task issue
belongs to exactly one phase. The queue is still the state; a phase is just a
gate across it, saying which part of the queue may be *built* right now.

A phase ends in a human's hands. Everything inside a phase can run unattended for
days; the boundary between two phases is where the colony stops and asks.

Phases are optional. A colony whose `COLONY.md` declares no phases runs exactly
as it did before this file existed: every unblocked task is eligible. If
`COLONY.md` has a **Phases** section saying the colony uses them, everything here
applies.

## The one rule about phases

**Build only the current phase. Plan any phase.**

Claiming, branching, pushing and opening a PR are confined to the current phase.
Thinking is not. Discovering mid-phase that a phase-3 task is bigger than the
roadmap says, opening an issue for it, asking a human a question about it,
getting an answer and folding that answer into the plan — all of that is normal
work and none of it waits. What waits is the code.

That split is the point. The expensive, hard-to-undo thing is a branch; the cheap
thing is a sentence in the roadmap. A colony that cannot write anything down
about phase 3 until phase 2 closes throws away everything it learned while phase
2 was running.

## The pieces

| Piece | Is |
|---|---|
| **phase issue** | one open issue per phase in the coordination repo, labelled `phase` and `phase:<n>`, titled `Phase <n>: <name>`. Its body holds the phase's goal and its exit criteria. |
| **`phase:<n>` label** | on every task issue, saying which phase it belongs to. `<n>` is a bare number so it sorts numerically. |
| **the current phase** | the lowest `<n>` whose phase issue is still **open**. |
| **completion** | a human **closing** the phase issue. Nothing else completes a phase. |

The phase issue being open is what makes the phase live, and closing it is the
human's agreement that the phase is done. That is why an agent never closes one:
closing is the signature, and a signature you can forge is not one.

Phase names and content live in `ROADMAP.md`, which is where a human edits them.
The issues exist so the loop has something atomic to read.

Two markers do the bookkeeping, both invisible in rendered markdown:

| Marker | Means |
|---|---|
| `<!-- stigmergy:phase-open -->` | the Curator has opened this phase; its tasks may now be claimed. Written once per phase. |
| `<!-- stigmergy:phase-complete -->` | the colony has proposed this phase done and is waiting on a human to close the issue. |

A phase comment is a colony comment like any other, so it also ends with
`<!-- stigmergy:reply -->`. Without that, the dispatcher's correspondence check
reads the colony's own proposal as a human waiting for an answer and fires on it
forever.

### Finding the current phase

```sh
gh issue list --label phase --state open --json number,title,labels \
  --jq '[ .[] | {number, title,
                 n: ([ .labels[].name
                       | select(startswith("phase:"))
                       | ltrimstr("phase:") | tonumber ] | first) } ]
        | sort_by(.n) | first'
```

Empty result → every phase issue is closed. The colony has no current phase and
nothing may be built. Say so in the log, with the ask: a human opens the next
phase issue, or stops the loop.

Phases closed out of order are not an error to repair. The lowest open one is the
current one, full stop. If a human closes phase 2 while phase 1 is open, phase 1
is still current and phase 2 is simply gone.

## The lifecycle

```
          opened in setup, or by the Curator while planning
                              │
                              ▼
   ┌──────────────┐   all lower phase issues closed   ┌─────────┐
   │  queued      │ ────────────────────────────────▶ │ current │
   └──────────────┘                                   └────┬────┘
      plan freely                                          │
      build nothing                   Curator opens it: re-scopes the queue
                                      against what earlier phases taught,
                                      comments <!-- stigmergy:phase-open -->
                                                           │
                                                           ▼
                                                  Builders work its tasks
                                                           │
                                 queue drained, no open effort PRs
                                                           │
                                                           ▼
                                      Curator proposes completion:
                                      comments <!-- stigmergy:phase-complete -->
                                                           │
                                              a human closes the issue
                                                           │
                                                           ▼
                                                     next phase
```

### 1. Opening the current phase

A phase that has just become current has a queue written before the previous
phase ran. The first thing that happens to it is a Curator pass, not a build.

A phase is **opened** when its issue carries a comment marked
`<!-- stigmergy:phase-open -->`. Until then, no task in it may be claimed. The
Curator:

1. Reads the phase issue, the roadmap, and the decision log entries written since
   the phase was first planned.
2. Re-examines every task issue labelled `phase:<n>` against what the earlier
   phases actually produced. Re-scope, split, close, or re-phase as the evidence
   requires — this is the same work as folding an answered gate into the plan,
   and for the same reason.
3. Opens issues for the work the earlier phases turned up and gates for the
   questions they raised, if they are not open already.
4. Comments on the phase issue: what the phase is for, the tasks now in scope,
   the gates standing in its way, and anything the previous phase changed about
   it. End with `<!-- stigmergy:phase-open -->` and the usual
   `<!-- stigmergy:reply -->`.

The marker is what makes this idempotent. It is written once per phase and never
removed, so a dispatcher can tell an unopened phase from an opened one without
remembering anything.

### 2. Working the phase

Builders claim only tasks labelled with the current phase. Everything else in the
protocol is unchanged — the PR cap, claiming by assignment, the smallest
reviewable PR, `gate:human`.

Work discovered mid-phase gets an issue immediately, labelled with the phase it
belongs to:

- **Belongs to this phase, separable** → a new task issue in the current phase.
  It joins the queue and may be claimed like any other.
- **Belongs to this phase, inseparable** → finish it in the PR you are already
  writing, unless that breaks the size rule, in which case split the PR.
- **Belongs to a later phase** → open the issue, label it `phase:<m>`, say in the
  body which phase-`<n>` work turned it up and what it learned. Then leave it.
  Do not claim it, do not start it, do not "just stub it in" on your branch.
- **A question about a later phase** → open a `gate:human` issue labelled
  `phase:<m>` and ask. Questions do not wait for phases. An answer that arrives
  now is folded into the roadmap now, and phase `<m>` starts from a plan that
  already knows it.

A current-phase task that is `blocked` by a later-phase task is mis-phased, not
blocked: the two are in the wrong order. Curator work — move one of them.

### 3. Proposing completion

When the current phase has **no open task issues** and **no open PRs on the
effort's branch prefix**, the Curator proposes that the phase is done. It
proposes; it does not decide.

The proposal is a comment on the phase issue carrying
`<!-- stigmergy:phase-complete -->`, and it must contain:

- **what landed** — the closed issues and the merged PRs, as a list;
- **what was deferred** — every task moved out of this phase since it opened,
  where it went, and why. A phase can always be drained by re-phasing the hard
  half of it, so the punts have to be in front of the human agreeing to the
  completion;
- **exit criteria, checked** — each one from the phase issue body, with the
  evidence that it is met, or a plain statement that it is not;
- **what is still open against the phase** — anything gated, anything unmerged,
  anything a human still owes;
- **what phase `<n+1>` starts with**, so the agreement is informed by what it
  unlocks;
- **one line saying that closing this issue is what completes the phase**, and
  that the colony will not close it.

Then stop. The colony has nothing further to do on this phase. A human closing
the issue is the next event.

Write it so it can be read on a phone. This is the message the whole phase was
building toward, and it is the one a human is most likely to read in a queue of
notifications rather than at a desk.

### 4. After the close

Closing the phase issue makes the next phase current, and step 1 runs again
against it. The Curator that opens the next phase is the one that carries what
the last phase learned into it — that is why opening a phase is a Curator pass
and not a formality.

## Hard rules

- **Never close a phase issue.** Only a human does. Propose, then wait.
- **Never reopen a closed phase issue.** A phase a human closed is closed; work
  that turns out to be missing goes into the current phase or a later one as a
  new task issue, with a line saying which phase it escaped from.
- **Never claim, branch or open a PR for a task outside the current phase**, even
  when it is unassigned, unblocked and obviously ready. Especially then.
- **Never build an unphased task.** A task issue with no `phase:<n>` label is not
  eligible for a Builder. Placing it in a phase is Curator work.
- **Re-phasing is a planning act and belongs in a comment.** Moving a task out of
  the current phase changes what completion means, so say why on the issue, and
  list it in the completion proposal when it comes.
- **A phase boundary does not pause Triage.** Open PRs belong to Triage whatever
  phase they came from — including the straggler that a human leaves behind by
  closing a phase early.

## Why a human closes the phase

Everything else in this protocol is designed so a session can die, repeat, or run
a week late without consequence. A phase boundary is the one place where that is
not enough, because the question it asks is not "is the queue empty" — the queue
is a thing the colony wrote itself, and a colony that both writes the queue and
decides when the queue is finished grades its own homework.

So the boundary takes a human. It is the cheapest possible intervention — one
click, from a phone, on an issue that already explains itself — and it is the
point at which a wrong direction costs a phase instead of a project.
