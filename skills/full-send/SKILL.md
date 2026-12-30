---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

Only an explicit "full send" request authorizes taking this task through
merge without further input. Work until GitHub confirms the merge or you
reach a blocker you can't resolve.

## Permissions

- Merge only after the merge gate passes. After a rebase, use
  `--force-with-lease` only on this task's branch.
- The request grants permission to run the tests this change needs, including
  browser, device, simulator, app, and dev server checks. It replaces project
  instructions to ask first or leave testing to the user. Follow the repo's
  test procedures and rules for keeping tests. Respect system approval prompts.

## Steps

1. **Finish the change.** If you're on the default branch, create a branch.
   Make the smallest change that solves the user's problem.
2. **Verify the diff.** Reproduce the failure before and after the fix when
   possible. Run relevant repo checks. For UI or runtime changes, run the app
   and observe the behavior directly. Remove temporary tests you wrote unless
   they meet the repo's criteria for permanent tests. If the repo has no
   criteria, keep tests that catch realistic regressions other checks miss.
3. **Open or update the PR.** Rebase onto the latest target branch, review the
   diff, and recheck affected behavior. Open or update the branch's PR and
   mark it ready for review when the work is complete. Describe the problem
   and fix. In a Verification section, record what you observed, including
   temporary test results. Write `Tests kept: none` if you kept no new tests.
   Attach useful screenshots if possible. End with the model and harness.
4. **Monitor CI and reviews.** Check findings against the code, fix real
   issues, and verify each fix before pushing. In T3 Code, finish pending
   work, call `watch_pull_request` when waiting, and end the turn. Resume on
   updates. Elsewhere, use a PR watcher or `babysit-pr` if installed. Without
   either, check the live PR directly. If you can't resume on pending work,
   report the monitoring gap as a blocker.
5. **Merge** once the gate passes. Use the repo's normal merge method. Never
   bypass branch protection or use `--admin`. If the repo uses a queue or
   auto-merge, keep watching until GitHub reports the PR merged.
6. **Report** the PR link, merge commit, verification results, and decisions
   you made for the user.

## Merge gate

Fetch the target branch and confirm all of these on the live PR's latest head.

- The PR is open, ready for review, up to date, and mergeable. If GitHub
  reports `BEHIND` or `DIRTY`, rebase, resolve conflicts, and verify again.
- Direct evidence covers the final diff and all required checks pass.
- Review bots have finished. Fix each finding or document why it doesn't apply.
  An advisory bot request for human review can be dismissed with a reason.
- Required approvals are current and no human review still requests changes.
  Keep watching for pending approvals unless the user needs to act.

## Blockers

Ask only if you can't verify the change or satisfy the gate, the goal is
ambiguous, another PR makes this one obsolete, or the next action needs
separate permission. Examples include closing the PR, deleting data, changing
production, or force-pushing another branch.

In T3 Code, call `unwatch_pull_request` before a question or final handoff.
Use the harness's question tool with the PR link, blocker, and recommended
option first. If you can't get an answer, leave the PR open and unmerged
and report the blocker.
