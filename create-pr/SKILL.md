---
name: create-pr
description: Open a pull request for finished work, or bring an open one up to date after new commits, with the right base, ticket, title and description. Use when the user asks to create, open or update a PR, when another workflow reaches its step for opening one, or when new work lands on a branch that already has an open PR.
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Agent
---

Publish finished work as a pull request, or bring its open pull request up to date, and return the URL. On an open PR, run every step against its whole diff, not only the new commits. This skill covers the PR itself. Design, implementation, bug hunting, watching and merging belong to the workflow that called it.

Run without asking. If the base can't be resolved or a check below fails and you can't fix it, report why and don't open the PR.

## 1. Resolve the base

Take the first that applies: the target the user named, the base of the branch's open PR, the target the project documents, the remote's default branch. Never replace a missing target with the default branch.

Fetch, and check that `origin/<base>` matches the live branch. Read `git diff origin/<base>...HEAD` and take out unrelated work.

## 2. Commit and push

Use the `commit-and-push` skill if it is available. Otherwise commit only the requested changes, in logical commits, on a feature branch.

Name a new branch `<TICKET-ID>-<short-summary>`, or `<short-summary>` without a ticket. Take the ticket from the branch name, then the task or plan, then the commit messages. With no ticket, go on without one.

## 3. Check the final diff

Record the base and head SHAs. Follow the repository's review and readiness rules first, including any required reviewers and clean rounds. Reuse checks and reviews only for the same revisions and scope.

- **Repository checks:** the project's typecheck, lint and tests for the touched code pass.
- **Conventions:** go through the root and nested `AGENTS.md` and `CLAUDE.md` rule by rule, and the project's skills for the touched areas.
- **Ticket:** every requirement has a change that implements it, and nothing extra came along.
- **User-facing screens:** loading, empty and error are separate states, failed actions reach the user, and wording matches nearby screens.
- **Translations.** Check the affected catalog's rules, locale configuration and parity tests. Match the source keys and placeholders in every required full locale. For declared variants, verify inherited values and keep only overrides. A runtime fallback alone never excuses a missing translation. Check removed keys for stale uses and overrides.
- **Size:** above about 500 changed lines or 15 files, without tests, locales and generated code, split the work into stacked PRs. Keep one PR when a split wouldn't make review easier, and say why under `Tradeoffs`.

Get a fresh reviewer, unless a written independent review of the same base and head SHAs shows a result for every point above. A bare "no findings" doesn't count. Give a read-only subagent both SHAs, the diff, the ticket and this list, without the author's reasoning. Ask for `file:line`, the quoted line and the concrete fix for each finding. If no separate review has looked for bugs, ask for those too. If you can't start one, review the diff yourself against this list, go on, and say in the PR's `Verification` that no independent review ran. Stop only when the repository itself requires an independent review.

**Stacked PRs:** before fixing a finding, check whether a PR higher in the stack already fixes it. If this PR is broken without that fix, bring the fix down. Don't update the other branches unless asked. Report which ones now need it.

Validate each finding against the requirements and fix the confirmed ones. Then commit, and match the recheck to the fix:

- **Logic or behavior changed:** recheck the affected workflow end to end, including callers and adjacent cases. Get a fresh review of the fix, and restart any clean-round count the repository requires.
- **Anything else,** such as wording, comments, formatting or a rename: rerun the repository checks. The earlier review still counts, unless the repository says otherwise.

Push the verified commits. If a check fails or a review the repository requires is missing, don't open the PR. Report the gap, or open a draft if the project or user allows one.

For every visible UI change, prepare the UI artifact from step 6 before opening or updating the PR.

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

Recheck the live base and head SHAs.

- **The head moved:** find out who moved it, and repeat step 3 for the new commits.
- **Only the base moved:** go on, unless its new commits conflict with this change or affect its behavior or checks. In those cases, update the branch and repeat the affected checks. Touching the same file is not enough on its own. If only the rules this PR must follow changed, recheck against them without updating the branch. Don't repeat anything for unrelated commits.

1. If the branch already has an open PR, update its text if it is out of date. Keep its draft or ready state and every bot `<!-- ... -->` block.
2. Otherwise write the body to a file outside the working tree and run `gh pr create --base <base> --title <title> --body-file <file>`. Open it ready only when the repository's readiness rules are met. Add `--draft` when requested or required.
3. Read the PR back and check that its base branch and head SHA are the ones you checked.

## 6. Publish a UI artifact

For every change a user can see on screen, choose one format based on what the reviewer needs to verify. Prepare it outside the working tree. Show the PR's merge base and reviewed head with matching synthetic data, viewport, locale, theme and user state. Label Before and After and record both revisions. For a new or removed screen, show the corresponding entry point on the missing side.

**Interactive HTML.** Choose this when trying the change helps a reviewer judge it, such as switching filters, triggering validation or stepping through a flow. Build a self-contained demo with local data and no external requests or real side effects. Include a short action to try. Check the interaction against the actual UI on both revisions. Label simulated behavior. If the demo cannot faithfully show the change, use screenshots.

```bash
gh pr-artifact publish "$PR_URL" --commit "$HEAD_SHA" 'preview.html#UI preview'
```

**Screenshots.** Use these when a side-by-side comparison answers the question, such as copy, spacing or styling. Capture each affected screen in the running app. Reference each PNG by filename in a Markdown report and repeat `--attach` for every image.

```bash
gh pr-artifact publish "$PR_URL" --commit "$HEAD_SHA" --name "UI screenshots" --body-file report.md --attach before.png --attach after.png
```

If `gh pr-artifact` is missing or fails, don't install it or hold the PR. Keep the files, give the user their paths, and say in the report that the artifact wasn't published.

Inspect the files for private data. Once the PR exists, run only the chosen command with its full verified head SHA. Refresh the same artifact by name on later pushes. When switching formats, use the other name because the artifact type is fixed.

Check the published commit with `gh pr-artifact view` and confirm the PR still has that head. In the PR's Artifacts tab, try the interaction or inspect every image. If the published HTML fails, publish and verify screenshots instead. Report any verification gap. A CI upload or PR comment does not satisfy this step.

Return the PR URL, the artifact link when applicable, what the review changed, and anything still unverified. Don't start watching or merge the PR.
