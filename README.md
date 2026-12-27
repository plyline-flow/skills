# Plyline skills

Skills for AI coding agents that work in a repo with [Plyline](https://github.com/plyline-flow/Plyline), which merges the work of several agents one task at a time and keeps a merge only if the checks pass.

| Skill | What it does |
|---|---|
| [`plyline-long-task`](skills/plyline-long-task/SKILL.md) | A lead agent splits a long job into tasks, hands them to subagents, reviews each one before it merges and tests the result. A plan file outside the repo lets a new session pick up where the last one stopped. |

## Before you install

- Plyline 0.6.6 or later. The skill relies on `plyline wait --head`, which came with that version.
- A repo set up with [`plyline init`](https://github.com/plyline-flow/Plyline#set-up-a-repo).
- An agent that can start subagents and message them again later. The skill is written for Claude Code; other agents haven't been tried.

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI, for Claude Code in all your repos:

```bash
npx skills add plyline-flow/skills@plyline-long-task -g -a claude-code
```

Or copy the file:

```bash
curl -fsSL --create-dirs -o ~/.claude/skills/plyline-long-task/SKILL.md \
  https://raw.githubusercontent.com/plyline-flow/skills/main/skills/plyline-long-task/SKILL.md
```

Then give Claude Code a long job in a repo that uses Plyline, or type `/plyline-long-task` followed by the job. It shows you a plan and starts once you confirm it.

## License

[MIT](LICENSE)
