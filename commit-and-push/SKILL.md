---
name: commit-and-push
description: Commit the requested changes and push them safely. Use when the user asks to commit or push, or when another workflow needs its finished work committed or published.
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
---

Commit only the requested changes and publish them without losing anyone's work. Decide without asking, and report what you decided.

The repository's own commit rules win over the defaults here. When the calling workflow already shaped the commits, keep its split and order.

## Commit

1. Read `git status --short --branch`, `git diff` and `git diff --cached`. Identify the requested changes, untracked files included.
2. On the default or PR base branch, create a feature branch first.
3. Stage only the requested changes, by hunk where a file is mixed. Leave out unrelated edits and secrets. Review `git diff --cached`. If the index already holds someone else's work, or hooks would restage mixed files, commit from a clean worktree and leave the original index and files as they were.
4. Commit each logical change separately, so every commit makes sense on its own. A failing test may land before its fix.
   - Subject: `<type>(<scope>): <subject>`, scope optional, type one of `feat` `fix` `refactor` `chore` `docs` `style` `test` `perf`.
   - Imperative, lowercase, no trailing period, under 70 characters, specific.
   - Body only when the subject doesn't show why. No `Co-Authored-By` or other trailers.

## Push

Skip this section when asked only to commit.

1. If the branch has a PR, read `gh pr view <pr-or-branch> --json state,baseRefName,headRefName,headRefOid`.
   - **Merged:** new commits on that branch never reach the base. Save `tip=$(git rev-parse HEAD)`, check that `<headRefOid>` is its ancestor and that `<headRefOid>..$tip` holds only this work, then cherry-pick that range onto a new branch from the refreshed base and push the new branch. Stop if the history is unrelated.
   - **Open:** push to its head branch, never to its base.
2. Push new commits with `git push -u origin HEAD`. From a temporary branch or worktree, name the destination: `git push <remote> HEAD:refs/heads/<feature-branch>`.
3. After a rebase or amend, force-push only a feature branch this work owns:
   - Fetch, and check that every remote commit is one you made or took over. If any isn't, stop and report it.
   - Run `git push --force-with-lease=<branch>:<remote-sha-you-checked> <remote> HEAD:refs/heads/<branch>`.
   - Never use plain `--force`, and never force-push a default, base or shared branch.
4. Check that the remote branch SHA equals the commit you meant to publish.
