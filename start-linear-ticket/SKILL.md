---
name: start-linear-ticket
description: Use when the user says "start ticket", "work on ENG-123", or provides a Linear ticket ID to begin work on. Fetches context and creates an implementation plan with setup instructions.
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
---

Gather full context for a Linear ticket (identifier like `ENG-123`, from the user's prompt) and produce an implementation plan with workspace setup instructions. Context gathering and setup only — do not start writing code. Take the Linear workspace and team from the ticket identifier and from the user's or project's instructions.

**Never stop to ask the user anything.** These sessions run unattended, so a question parks the ticket until someone looks. Resolve each fork from evidence, record anything decided on thin evidence as an `**Assumption**:` line in the plan (consequential ones also as a ticket comment), and carry on. A ticket that turns out genuinely unstartable is *reported* — comment on the ticket, reason in your summary, state left alone — because reporting doesn't wait.

## Steps

1. **Fetch the ticket** with its relations: title, description, priority, status, assignee, project, parent, blocking/blocked-by, and sub-issues. Sub-issues mean it is a **parent** — see below.

2. **Fetch its comments** — where the project's discussion and findings live.

3. **Gather project context** if it belongs to a project: the project with its resources and milestones, then all its issues. Summarize the goal and list sibling tickets by status.

4. **Fetch the parent issue** if it has one, and its sub-issues, to see this ticket's siblings.

5. **Identify the target repository** from the ticket's team, labels, title and description, plus the architecture overview in `AGENTS.md` or `CLAUDE.md`. When more than one candidate survives, resolve it by reading the code, and record the choice and runner-up as an `**Assumption**:`. If no candidate holds the code, the ticket is unstartable: comment which repos you searched and for what, and report it.

   **Resolve the PR target before workspace setup.** Take the first that applies: the target the ticket or user names, the base of an existing PR for this work, the target the project documents, the remote's default branch. Fetch, and check that `origin/<base>` matches the live branch. Start new work there. For a takeover, start from the verified feature head and keep the original PR's base. If a required repo or target is missing, report it and leave the ticket unstarted.

6. **Locate the workspace.** The session may **already be in a worktree**, often on an auto-created branch. Check before creating anything — `git rev-parse --path-format=absolute --git-dir --git-common-dir` prints one path twice in a primary checkout, two different paths in a worktree:

   - **In a worktree of the target repo** — reuse it. On a fresh, clean auto-created branch with no work of its own, use the starting revision selected above and name a new feature branch `<TICKET-ID>-<short-description>`. For continuing work verify the intended feature head, PR base and `git diff origin/<base>...HEAD` before editing. Preserve existing work. Report a mismatched or occupied workspace instead of resetting it.
   - **In a worktree of a different repo** — this session cannot deliver the ticket: its working directory is pinned and the PR flow runs cwd-relative git commands. Comment that it needs a session rooted in the target repo, and report it.
   - **Not in a worktree** — create one in the target repo at that same selected revision (feature head for a takeover, base for new work).

7. **Present the summary below.** Its "Before starting", "Plan" and "When done" sections must appear verbatim in every plan: once context is cleared mid-implementation, the plan is the only surviving source of them.

```
## <TICKET-ID>: <title>

**Status**: <status> → In Progress
**Priority**: <priority>
**Project**: <project name> (if any)

### Description
<ticket description>

### Project context (if applicable)
<project goal summary>
<sibling tickets grouped by status>

### Workspace
- **Repo**: <repo-name>
- **Repo path**: <absolute-path-to-repo>
- **Branch**: <TICKET-ID>-<short-desc> (e.g. `ENG-123-fix-calendar-overlap`)
- **PR target**: <resolved base branch>
- **Worktree path**: <absolute path of the worktree the work happens in>

### Assumptions (omit if there were none)
**Assumption**: <what was decided> over <what it was decided against> — <the evidence>

### Before starting
- [ ] Move the ticket to In Progress in Linear — first, before any setup, and never skipped: a ticket being worked while showing Todo reads as one nobody picked up
- [ ] Confirm you are in the Worktree path above on the Branch above — creating it only if it does not exist yet, never a second one
- [ ] Set up the environment in the worktree:
  - Copy `.envrc.example` → `.envrc` (if it exists), then `direnv allow`
  - Install dependencies: `pnpm-lock.yaml` → `pnpm install`, `yarn.lock` → `yarn install`, `package-lock.json` → `npm install`, `go.mod` → `go mod download`

### Plan
<Initial investigation steps, from the ticket description, project context, and related tickets>

### When done
- [ ] Open the PR against the PR target above, with the `create-pr` skill if it is available
- [ ] Do NOT add `Co-Authored-By` trailers
- [ ] Leave the closing Linear status to the GitHub integration if the project uses one
```

## When the started ticket is a parent

Sub-issues make it a mini-project, not a unit of work, and they are the authoritative breakdown: read each for its concrete scope rather than assuming the parent body restates them. That body is what states the intended execution; where it is genuinely ambiguous, decide from how the sub-issues decompose and record it as an `**Assumption**:`.

1. **Determine runtime reach.** Confirm with `git rev-parse --show-toplevel`, not `test -d .git` — in a worktree `.git` is a *file*, which a directory test misreads as "no repo here".
   - **Single-project** — the cwd is inside one repo checkout; only sub-issues targeting THIS repo are in reach.
   - **Multi-repo** — the cwd holds sibling repos, or is an empty workspace where repos can be cloned freely. Every sub-issue's repo is in reach; clone what is missing and open a PR per repo.

2. **Read the tree**: the parent for intent and acceptance criteria, then each sub-issue's full description and relations.

3. **Identify each sub-issue's repo** (Step 5) and resolve each in-reach workspace (Step 6) — the session's own worktree serves whichever targets its repo.

4. **Partition by reach.** In-reach sub-issues get planned and worked. Out-of-reach ones are neither attempted nor silently skipped: report each with the project folder a worker must be rooted in.

5. **Order the in-reach sub-issues** by their `blockedBy`/`blocks` relations — some sequential, some parallel, some cross-repo where reach allows.

6. **Present a parent plan** extending the Step 7 template: the parent summary, the ordered in-reach sub-issues each with repo, branch and workspace, then the out-of-reach remainder with handback notes. It must also carry:
   - **PR granularity** — from the parent's intended execution first, then from how the work decomposes. Default to one PR per sub-issue that stands alone, commits on one branch where they only make sense merged together, and a PR per repo when the parent crosses repos.
   - Mark the parent In Progress when its implementation begins, and each sub-issue as its own work begins. Let the merge-and-done flow close them — never force a ticket to Done.
   - The parent is complete only when every in-reach sub-issue is delivered and the remainder handed back. Report on the parent, not just the children.

This skill builds the parent plan; driving the ordered sub-issues belongs to whoever runs it.
