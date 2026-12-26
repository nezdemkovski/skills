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

Gather full context for a Linear ticket (identifier like `ENG-123`, from the user's prompt) and produce an implementation plan with workspace setup instructions. Plan only. Leave the ticket status, branches and worktrees unchanged until implementation begins. Take the Linear workspace and team from the ticket identifier and from the user's or project's instructions.

**Never stop to ask the user anything.** These sessions run unattended, so a question parks the ticket until someone looks. Resolve each fork from evidence, record anything decided on thin evidence as an `**Assumption**:` line in the plan (consequential ones also as a ticket comment), and carry on. A ticket that turns out genuinely unstartable is *reported* — comment on the ticket, reason in your summary, state left alone — because reporting doesn't wait.

## Steps

1. **Fetch the ticket** with its relations: title, description, priority, status, assignee, project, parent, blocking/blocked-by, and sub-issues. Sub-issues mean it is a **parent** — see below.

2. **Fetch its comments** — where the project's discussion and findings live.

3. **Gather project context** if it belongs to a project: the project with its resources and milestones, then all its issues. Summarize the goal and list sibling tickets by status.

4. **Fetch the parent issue** if it has one, and its sub-issues, to see this ticket's siblings.

5. **Identify the target repository** from the ticket's team, labels, title and description, plus the architecture overview in `AGENTS.md` or `CLAUDE.md`. When more than one candidate survives, resolve it by reading the code, and record the choice and runner-up as an `**Assumption**:`. If no candidate holds the code, the ticket is unstartable: comment which repos you searched and for what, and report it.

   **Resolve the PR target before workspace setup.** Take the first that applies: the target the ticket or user names, the base of an existing PR for this work, the target the project documents, the remote's default branch. Fetch, and check that `origin/<base>` matches the live branch. Record that SHA for new work. For a takeover, record the verified feature head and keep the original PR's base. If a required repo or target is missing, report it and leave the ticket unstarted.

6. **Plan the workspace.** Inspect `git worktree list --porcelain` and the current checkout. Record the repository, branch, path and starting SHA in the plan. For new work, name the branch `<TICKET-ID>-<short-description>`. For a takeover, keep the existing feature branch.

   - Plan to reuse a clean, available worktree at the verified feature head for a takeover. For new work, prefer a clean, unused session worktree.
   - From a primary checkout, reserve a path in the plan for a new worktree. Check for an existing worktree for this task first.
   - If the session is pinned to another repo or the required workspace is occupied, report the conflict and leave the ticket unstarted.

7. **Present the summary below.** Its "Before starting", "Plan" and "When done" sections must appear verbatim in every plan: once context is cleared mid-implementation, the plan is the only surviving source of them.

```
## <TICKET-ID>: <title>

**Status**: <current status>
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
- **Branch**: <planned or existing feature branch>
- **Starting SHA**: <verified base or feature head>
- **PR target**: <resolved base branch>
- **Worktree path**: <absolute path of the worktree the work happens in>

### Assumptions (omit if there were none)
**Assumption**: <what was decided> over <what it was decided against> — <the evidence>

### Before starting
- [ ] When implementation starts, recheck the starting SHA and workspace availability. Refresh a stale plan before proceeding.
- [ ] Recheck the ticket. If still actionable, move it to In Progress before setup. Skip the transition if already In Progress. Leave closed or blocked tickets untouched and report the blocker.
- [ ] Reuse or create the planned worktree and feature branch once at the starting SHA. Confirm the path, branch and HEAD before setup. Preserve existing work.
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
   - **Multi-repo** — the cwd holds sibling repos, or is an empty workspace where repos can be cloned freely. Plan missing clones and a PR per repo. Clone only when implementation starts.

2. **Read the tree**: the parent for intent and acceptance criteria, then each sub-issue's full description and relations.

3. **Identify each sub-issue's repo** (Step 5) and plan each in-reach workspace (Step 6). Allocate separate paths for work that will run in parallel.

4. **Partition by reach.** In-reach sub-issues get planned and worked. Out-of-reach ones are neither attempted nor silently skipped: report each with the project folder a worker must be rooted in.

5. **Order the in-reach sub-issues** by their `blockedBy`/`blocks` relations — some sequential, some parallel, some cross-repo where reach allows.

6. **Present a parent plan** extending the Step 7 template: the parent summary, the ordered in-reach sub-issues each with repo, branch and workspace, then the out-of-reach remainder with handback notes. It must also carry:
   - **PR granularity** — from the parent's intended execution first, then from how the work decomposes. Default to one PR per sub-issue that stands alone, commits on one branch where they only make sense merged together, and a PR per repo when the parent crosses repos.
   - Apply “Before starting” to each sub-issue as its work begins. Move the parent to In Progress when the first sub-issue starts. Let the merge-and-done flow close them — never force a ticket to Done.
   - The parent is complete only when every in-reach sub-issue is delivered and the remainder handed back. Report on the parent, not just the children.

This skill builds the parent plan; driving the ordered sub-issues belongs to whoever runs it.
