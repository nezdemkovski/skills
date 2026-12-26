---
name: create-pr
description: Open a pull request for finished work, with the right base, ticket, title and description. Use when the user asks to create or open a PR, or when another workflow reaches its step for opening one.
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Agent
---

Publish finished work as a pull request and return its URL. This skill covers the PR itself. Design, implementation, bug hunting, watching and merging belong to the workflow that called it.

Run without asking. If the base can't be resolved or a check below fails and you can't fix it, report why and don't open the PR.

## 1. Resolve the base

Take the first that applies: the target the user named, the base of the branch's open PR, the target the project documents, the remote's default branch. Never replace a missing target with the default branch.

Fetch, and check that `origin/<base>` matches the live branch. Read `git diff origin/<base>...HEAD` and take out unrelated work.

## 2. Commit and push

Use the `commit-and-push` skill if it is available. Otherwise commit only the requested changes, in logical commits, on a feature branch.

Name a new branch `<TICKET-ID>-<short-summary>`, or `<short-summary>` without a ticket. Take the ticket from the branch name, then the task or plan, then the commit messages. With no ticket, go on without one.

## 3. Check the final diff

Check the exact commits the PR will contain. A check that already ran on this same diff counts, so don't repeat it.

- **Repository checks:** the project's typecheck, lint and tests for the touched code pass.
- **Conventions:** go through the root and nested `AGENTS.md` and `CLAUDE.md` rule by rule, and the project's skills for the touched areas.
- **Ticket:** every requirement has a change that implements it, and nothing extra came along.
- **User-facing screens:** loading, empty and error are separate states, failed actions reach the user, and wording matches nearby screens.
- **Translations:** each added or removed key is mirrored in every locale, and no removed key is still used.
- **Size:** above about 500 changed lines or 15 files, without tests, locales and generated code, split the work into stacked PRs. Keep one PR when a split wouldn't make review easier, and say why under `Tradeoffs`.

Then get one fresh pair of eyes, unless someone other than the author has already checked these points. Give a read-only subagent the diff, the ticket and this list, without the author's reasoning. Ask for `file:line`, the quoted line and the concrete fix for each finding. If no separate review has looked for bugs, ask for those too. Without subagents, do the pass yourself and say so in your report.

Fix what is right and drop what contradicts the ticket or a convention. Recheck only what the fixes touched, then push them.

## 4. Write the title and description

**Title:** use the format that the user's or project's instructions set for this repository. The default is `type(scope): subject`.

**Body:** at most 40 lines, with these headings in this order. Drop the empty ones.

- `## Why`: the goal, with the ticket if there is one
- `## What changed`
- `## Scope`: what is left out on purpose
- `## Tradeoffs`: only rejected options a reviewer would ask about
- `## Blast Radius`: what else this could affect, and why it is safe
- `## Verification`: what you ran and what it showed. Name anything unverified

If the calling workflow already wrote a description, keep it and fix only what breaks these rules.

Describe the net change against the base. A "previously" or "no longer" must refer to something on the base branch, not to an earlier commit of this one. Link long logs instead of pasting them.

## 5. Open it

1. If the branch already has an open PR, update its text if it is out of date. Keep its draft or ready state and every bot `<!-- ... -->` block.
2. Otherwise write the body to a file outside the working tree and run `gh pr create --base <base> --title <title> --body-file <file>`. Open it ready for review. Add `--draft` only when the user or project asks for a draft.
3. Read the PR back and check that its base and head SHA are the ones you checked.

Return the URL, what the review changed, and anything still unverified. Don't start watching or merge the PR.
