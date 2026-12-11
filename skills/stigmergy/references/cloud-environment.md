# Running in a cloud routine environment

**This is about the scheduled-routine shape only.** If the loop is running on
rex on a machine of yours — the default — none of it applies: read
`references/rex.md` instead, and use `gh` normally.

A colony driven by scheduled cloud routines runs in a sandbox that is not a
developer laptop. These constraints have bitten real colonies; check them before
blaming your own commands.

## GitHub GraphQL is blocked

`gh issue view`, `gh pr list`, `gh pr view` and most other porcelain commands go
through GraphQL and fail with **HTTP 403**. Use the REST API instead:

```bash
gh api -X GET "repos/{owner}/{repo}/issues?state=open&per_page=100"
```

`-X GET` is required whenever you pass query parameters. Without it `gh` POSTs,
and a POST to an issues endpoint creates an issue.

Common equivalents:

| Want | REST |
|---|---|
| open issues | `gh api -X GET "repos/{o}/{r}/issues?state=open&per_page=100"` |
| one issue's labels | `gh api repos/{o}/{r}/issues/{n} --jq '.labels[].name'` |
| comment on an issue | `gh api -X POST repos/{o}/{r}/issues/{n}/comments -f body='...'` |
| claim an issue | `gh api -X POST repos/{o}/{r}/issues/{n}/assignees -f 'assignees[]=<login>'` |
| open PRs | `gh api -X GET "repos/{o}/{r}/pulls?state=open&per_page=100"` |
| open a PR | `gh api repos/{o}/{r}/pulls -f title='...' -f head='<branch>' -f base=main -f body='...'` |

## Review threads have no GraphQL path either

```bash
# list
gh api repos/{o}/{r}/pulls/{n}/ccr/review_threads
# reply to a review comment
gh api -X POST repos/{o}/{r}/pulls/{n}/comments/{comment_id}/replies -f body='...'
# resolve
gh api -X POST repos/{o}/{r}/pulls/{n}/ccr/comments/{comment_id}/resolve
```

## The target repo is not attached by default

The routine checks out the coordination repo only — which is what you want, since
most runs find no work and should never pay to clone the target. To reach the
target repo at all, attach it first:

```
add_repo(owner=<owner>, repo=<repo>, access="read")   # to inspect
add_repo(owner=<owner>, repo=<repo>, access="push")   # when you will open a PR
```

(The tool is `mcp__Claude_Code_Remote__add_repo`.) Attach it only once you know
you have work, and ask for `read` unless you are about to push.

## codex is not here

The Reviewer role runs codex, and the routine sandbox has neither codex
installed nor its vendor's host on the network allowlist. A colony in this shape
either arranges both in its environment or declares `Review: no` in `COLONY.md`,
which makes the dispatcher skip the review check entirely.

Do not substitute a Claude review and post it as the colony's. The point of the
role is a second model; a colony reviewing its own work with the model that
wrote it should at least know that is what it is doing. See
`references/review.md`.

Posting a review is REST and works here if you do get codex running:

```bash
gh api -X POST repos/{o}/{r}/pulls/{n}/reviews --input -   # {event, body, comments}
```

## Keep the cheap path cheap

The first thing a run does is decide whether there is work, using only the
coordination repo. Nothing in that decision justifies cloning or building the
target. A run that finds nothing should finish in under a minute.
