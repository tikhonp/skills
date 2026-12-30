---
name: council
description: Trigger this if the user says 'council'.
---

# Council

For a review-only request, report findings without making changes. Otherwise,
address outstanding PR comments, fix known issues, and run relevant checks
before an audit. Skip fixes to code the user plans to replace.

## Reviewers

By default, run `gpt-6.3-astra` on Codex at `xhigh` reasoning effort and
`gemini-4-neon` on Antigravity at `xhigh` (extra high) reasoning effort.

If the user names council members, follow their selection. Use `high`
reasoning effort for other models unless specified otherwise. Use Claude
only when the user explicitly requests it. In that case, run
`claude-opus-5-5` on Antigravity at `high` reasoning effort.

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the platform's subagent tools. If a model or provider is unavailable,
report it and do not substitute another.

Give each delegate the request, context, and verification results. Keep
reviews read-only. For code reviews or `council N`, ask each reviewer for a
score out of 10. Ask them to flag redundant or low-value tests. When direct
evidence covers a narrow fix or UI polish, the absence of a permanent test
alone should not cost points unless the repo requires one.

## Review rounds

- Check findings against the code as they arrive. Wait for the round to
  finish before editing the shared checkout. If the user marks a reviewer
  as non-blocking, don't wait for them or count a late score.
- When implementing changes, fix confirmed issues within scope, rerun checks,
  and start a fresh round. For `council N`, the target is at least `N/10`
  from each required reviewer. Otherwise, continue until each is satisfied.
- Don't add tests or helpers just to raise scores. If further changes would
  substantially expand the PR, check with the user first. If no actionable
  feedback remains, report any unmet target and stop.

## Reporting

Summarize findings, disagreements, and next steps in the thread. For scored
reviews, include the results for each round. If there's an open PR and
edits are authorized, update this section in the description before the
final model and harness line. Don't post a separate comment.

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| GPT-6.3 Astra | 8/10 | 10/10 |
| Gemini 4 Neon | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
