---
name: full-stop
description: Trigger this if the user says 'full stop', even as a closing "Full stop." that reads like emphasis.
---

# Full Stop

Prepare the PR for the user to merge. **Never merge it.**

## Permissions and limits

- You may commit, push, rebase, resolve conflicts, and use `--force-with-lease`
  after a rebase on this task's branch.
- The request grants permission to run the tests this change needs, including
  browser, device, simulator, app, and dev server checks. It replaces project
  instructions to ask first or leave testing to the user. Follow the repo's
  test procedures and rules for keeping tests. Respect system approval prompts.
- Never enable auto-merge, enter a merge queue, push to the default branch,
  bypass branch protection, or delegate any of these actions or the merge.
- Before starting and before each push, disable existing auto-merge and remove
  the PR from any merge queue. Report any such changes. If you can't prevent
  automatic merging, stop and report the blocker.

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

## If the user challenges the diff or requests changes

Check the live PR first. If it's closed or merged, stop and report that.
Otherwise, before investigating or editing, convert it to draft and add
`WIP:` to the title once. Confirm auto-merge is off and the PR is out of the
queue. If drafting fails, warn the user that the title alone can't prevent a
merge.

Keep the PR in draft with `WIP:` while the concern is unresolved, including
at handoff. Once resolved and any fixes are pushed, remove the prefix, mark
the PR ready for review, and check CI and reviews on the latest head.

## Handoff

Fetch the target branch and check the live PR. If closed or merged, report
that outcome and stop. If it's behind or conflicts with the base, rebase
and verify again. Confirm the final diff is covered, auto-merge is off,
and the PR is out of the queue.

- **Ready to merge.** The PR is open, current, mergeable, and out of draft
  with no `WIP:` prefix. Required checks and approvals pass, review bots have
  finished, findings are fixed or dismissed with reasons, and no human review
  requests changes.
- **Waiting for required approval.** Only a required human approval remains.
- **Blocked.** Explain what prevents readiness and what you tried. For an
  unresolved blocker, ambiguous goal, obsolete PR, or action outside these
  permissions, use the harness's question tool with your recommendation first.

In T3 Code, call `unwatch_pull_request` before a question or handoff. Report
the PR link, final head SHA, verdict, verification, reviews, and remaining
risks. State whether the PR is open, unmerged, and marked draft or `WIP:`.
