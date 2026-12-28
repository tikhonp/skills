# skills

My own collection of [Claude Code](https://claude.com/claude-code) skills.

## What's inside

- [council](skills/council/SKILL.md) runs GPT-6.3 Astra on Codex and Gemini 4 Neon on Antigravity at xhigh reasoning effort by default. It uses Claude Opus 5.6 on the Anthropic provider at high reasoning effort only if you explicitly request Claude. It summarizes findings and tracks review scores across rounds.
- [full-send](skills/full-send/SKILL.md) finishes a branch and merges the PR once checks and reviews pass. It proves the change, opens and watches the PR, fixes CI failures and review findings, and stops to ask only when blocked.
- [full-stop](skills/full-stop/SKILL.md) finishes a branch, proves the change, and prepares the PR for handoff. It watches checks and reviews until the PR is ready, and never merges.
- [solve-browser-test](skills/solve-browser-test/SKILL.md) solves and saves answers in an open browser test, runs available coding checks, and verifies saved statuses. It leaves final submission to you unless you ask it to submit.
- [issue-maker](skills/issue-maker/SKILL.md) writes a Markdown issue file from a bug report, change request, or screenshot to a local or SSH folder you pick.
- [issue-fixer](skills/issue-fixer/SKILL.md) works through a folder of issue files. A fresh subagent fixes one issue at a time, and the skill checks each commit before clearing the issue. On the first run, it asks for your folder, repo, commit and cleanup rules, and polling mode, then saves those settings next to the issues.

## Install

In Claude Code:

```
/plugin marketplace add TikhonP/skills
/plugin install tikhon@tikhon-skills
```

Skills then show up as `/tikhon:issue-maker`. To get new skills later, update the plugin from `/plugin`.

## Adding a skill

Create `skills/<name>/SKILL.md` and push.

## License

[AGPL-3.0](LICENSE.md)
