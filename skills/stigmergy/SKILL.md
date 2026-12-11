---
name: stigmergy
description: Run a long-lived, repo-driven agent loop — a "colony" — in which short-lived sessions take turns at a GitHub coordination repo and coordinate only through it (issues, labels, assignments, committed plan documents) rather than by talking to each other. Use when taking a turn at a coordination repo that has a COLONY.md, when work is organised into phases that complete one at a time, when running the dispatcher loop that asks "is there work?" and fires workers, when triaging, reviewing, building or curating for such an effort, or when setting up a new colony.
---

# Stigmergy

Stigmergy is coordination without conversation. An ant changes the ground; the
next ant reads the changed ground and changes it again; a structure appears that
no ant planned and no ant remembers building.

This skill runs software work the same way. A **colony** is a GitHub repository
that holds a plan and a task queue and no source code. Short-lived agent sessions
take turns at it. They never message each other. Everything a session needs, it
reads from the repo — the plan, the open issues, the labels, the assignees, what
the last run wrote. Everything it wants the next session to know, it writes back
there before it ends.

That constraint is the whole design. A session can die mid-run, run twice, or run
a week later, and the next one still knows exactly where things stand. It also
means a human steers by editing the repo rather than by talking to an agent:
change the plan, and the next run plans around it.

## The one rule

**Coordinate through the repo.** Never rely on another session's memory, and
never leave state only in your own.

## Starting a run

1. **Read `COLONY.md`** at the root of the coordination repo. It names the target
   repository, the branch prefix, the label vocabulary, the PR cap, the
   loop-control issue, and the local rules for working in the target. Nothing in
   this skill is specific to any one effort; everything that is lives there.
   No `COLONY.md`? See `references/setup.md` — the colony needs founding first.
2. **Read the plan documents** `COLONY.md` points to, in full. Typically a
   roadmap and a decision log.
3. **Read the open issues**, with their labels, assignees, and the newest
   comment on each. The queue is the state; nothing else is. A comment of
   someone else's sitting newer than any reply of the colony's is a question
   waiting on you.
4. **Check the loop-control issue for the `hold` label.** If it is there, stop
   immediately. Do not log, do not act.
5. **Find the current phase**, if the colony runs in phases: the lowest-numbered
   phase issue still open. It decides which part of the queue may be built.
   See `references/phases.md`.
6. **Take exactly one role**, and do only that role's work.

## Roles

An agent takes exactly one role per run, and the role decides what it may touch.

| Role | Owns | Runs when |
|---|---|---|
| **Curator** | the plan, the phase boundaries, and the colony's half of every issue conversation | a human has answered a gate or commented and not been answered, or a phase has become current or run dry |
| **Triage** | every open PR in the effort | a PR has an unresolved review thread or red CI |
| **Reviewer** | the review of every open PR | a settled PR has not been reviewed at its current head |
| **Builder** | new work | an unblocked, unassigned task in the current phase exists and a PR slot is free |

When more than one role has work, take them in that order. A curated plan can
invalidate work in flight, and triage frees the PR slots a builder needs, so
curating before triaging before building wastes the least. The Reviewer sits
between them because a review is only worth writing against a PR that has
settled: a PR with red CI or an open thread is about to be pushed to, and a
review of the commit before that push is a review of code that no longer
exists.

Read `references/roles.md` before acting in a role. It holds the full definition
of each, and the boundaries between them are load-bearing: Triage owns every
branch with an open PR, so a Builder never touches one; a Curator writes prose,
never code, because a plan change and a code change are reviewed by different
people and must not share a pull request; a Reviewer writes findings and never
touches the branch at all, because the agent that decides a finding is real must
not be the agent whose job is to make it go away.

## Phases

Work runs in **phases**, in order, and every task issue belongs to one. A phase
is one open issue in the coordination repo labelled `phase`; the **current
phase** is the lowest-numbered one still open; a phase completes when a **human
closes that issue**.

**Build only the current phase. Plan any phase.** Discovering a later-phase task
while working an early one is normal: open the issue, label it with its phase,
and leave it. Asking a human a question about a later phase is normal too, and
the answer gets folded into the plan the moment it arrives. What waits for the
phase is the code — no claim, no branch, no PR.

When the current phase has no open task issues and no open PRs left, the colony
does not declare it finished. It comments on the phase issue proposing
completion — what landed, what was deferred, which exit criteria are met — and
waits for a human to close the issue. Proposing is the colony's job; agreeing is
not.

A colony whose `COLONY.md` declares no phases skips all of this and treats every
unblocked task as eligible. Read `references/phases.md` before acting on a phase
in one that does.

## Claiming

The task queue is the coordination repo's issues. A claim is an **assignment**,
which the GitHub API makes atomic — two sessions racing for the same issue cannot
both win.

- **Claim**: assign yourself. If it is already assigned, pick another issue.
- **Release**: unassign when the PR is open, or when the work is abandoned.
- A claim older than 24 hours with no PR link is stale; anyone may take it.

Never work a task you have not claimed. Never hold more than one claim at a time.

## Hard rules

- **Respect the PR cap.** `COLONY.md` sets it. Count only branches on the
  effort's prefix; unrelated PRs by the same author do not count. The cap exists
  because review capacity, not agent capacity, is the bottleneck.
- **A human gate blocks work, not conversation.** An issue labelled
  `gate:human` may not be claimed, branched, or turned into a PR, and nothing
  that depends on it may be started either. Everything else is still open to
  you: answer its comments, sharpen the question, correct a wrong premise. An
  unanswered comment on a gated issue is work for the Curator like any other.
  **Never remove the label yourself** — only a human does that, and removing it
  is how they say the question is answered. Say so in every reply you leave
  under a gate; the human who asked a follow-up may not know the loop is waiting
  on the label rather than on them.
- **Build only the current phase.** A task in a later phase may be written
  down, questioned, gated, answered and planned for; it may not be claimed,
  branched or turned into a PR, however ready it looks. A task with no phase
  label at all may not be built either — placing it is Curator work.
- **Never close a phase issue, and never reopen a closed one.** Closing it is
  how a human says the phase is done, and a signature you can forge is not one.
  The colony proposes completion and waits.
- **A decision issue delivers prose, not code.** If an issue's job is to settle a
  question, finishing it means the plan documents changed. Take the Curator role.
- **Smallest reviewable PR wins.** Past roughly 800 changed lines of
  non-mechanical code, split it.
- **A move is a move.** File relocations, re-exports, and dependency edits go in
  one PR; behaviour changes go in another. A PR that does both is reviewable as
  neither.
- **Check the claim, not the claimant.** Before acting on any review comment,
  confirm it against the source. Reviewers, human and bot, are sometimes wrong,
  and a wrong claim accepted becomes a wrong plan. This binds the Reviewer
  hardest, because the Reviewer is where a wrong claim gets in: every finding
  codex raises is verified against the code before it is posted, and the ones
  that do not hold are dropped and named.
- **Never approve, request changes on, or merge a PR.** The colony reviews with
  event `COMMENT` and leaves the verdict to a human. An approval an agent can
  write is a signature an agent can forge, and it is how a human comes to merge
  something nobody read.
- **Measure before escalating.** Ask a human only what measurement cannot answer.

## Escalating

Open an issue labelled `gate:human` when you hit a decision that:

- changes a persisted format or a public API,
- changes a contract other work is being built against,
- contradicts something in the plan documents, or
- you cannot settle by reading the code.

`COLONY.md` may add effort-specific triggers. Escalating is cheap and being wrong
in public is expensive, but an escalation you could have resolved by reading for
ten minutes stalls the loop until a human notices it — which may be days.

Write the gate so it can be answered from a phone: the decision, the options you
can see, what you would do with no answer at all, and one line saying that
removing `gate:human` is what unblocks it. Then keep answering on it. A human
who replies without taking the label off has not said "go" — reply to what they
asked and ask again for the label.

## Ending a run

Leave the state better than you found it. Every run ends by writing what it did
where the next run will see it:

1. Update the issue you touched — a comment saying what happened, the claim
   released, the PR linked. **End every comment the colony leaves on an issue
   with the marker `<!-- stigmergy:reply -->`.** It is invisible in rendered
   markdown, and it is how the next dispatcher tells a comment of yours from a
   comment of a human's — which it cannot do by author, because the colony
   usually posts as its human's own GitHub account. An unmarked newest comment
   means someone is waiting for an answer.
2. If the run was a review, the artifact is the review itself: one `COMMENT`
   review on the PR, ending with `<!-- stigmergy:reviewed:<head sha> -->`.
   Post it even when nothing was found — the marker is what stops the colony
   reviewing that commit again, forever, at full price.
3. If the plan changed, commit that change to the plan documents.
4. **Append one line to the loop-control issue, including on runs that did
   nothing.** A run that reports "no work; state identical to the last run" is
   how a human sees that the loop is alive and stalled rather than dead. Say what
   each role found and why it had nothing to do, and end with what a human could
   do to unstick it.

This is how a **role** run ends. A dispatcher takes no role and logs on a
different rhythm; see `references/dispatcher.md`.

## Running the loop

A colony is driven by two kinds of run: a cheap **dispatcher** that only asks "is
there work?", and an expensive **worker** that it fires when the answer is yes.
The dispatcher takes no role and touches nothing; it decides, and the worker it
fires decides which role to take.

By default both run on [rex](https://www.superlogical.com/rex/docs/what-is-rex):
a human opens a rex session and starts the dispatcher in its first window, where
it loops until told to stop, and every worker it fires is another window in that
same session. Read `references/rex.md` before running or wiring up that loop.

See `references/dispatcher.md` for the decision procedure, the prompts, and how
to stop the loop whichever shape it is running in.

## Reference files

| File | Read it when |
|---|---|
| `references/roles.md` | before acting in any role |
| `references/review.md` | before acting as Reviewer — when a PR is reviewable, calling codex, verifying findings, posting the review |
| `references/phases.md` | before building, proposing a phase complete, or placing new work in a phase |
| `references/rex.md` | running the loop on rex — **read it first**, it owns the dispatcher's pass, firing a worker, and stopping |
| `references/dispatcher.md` | running as a dispatcher in any shape: the decision procedure and the prompts |
| `references/cloud-environment.md` | running inside a scheduled cloud routine instead — GraphQL is blocked there and `gh` porcelain fails with 403 |
| `references/setup.md` | founding a new colony |
| `references/colony-template.md` | writing a `COLONY.md` |
