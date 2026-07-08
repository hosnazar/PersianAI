# Installed Skills

Project-level Claude Code skills installed from the following upstream repositories.
Claude Code auto-discovers any `.claude/skills/<name>/SKILL.md` in this repo.

| Skill(s) | Source | License |
|---|---|---|
| `find-skills` | [vercel-labs/skills](https://github.com/vercel-labs/skills) | see repo |
| `brainstorming`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `test-driven-development`, `systematic-debugging`, `receiving-code-review`, `requesting-code-review`, `verification-before-completion`, `using-git-worktrees`, `finishing-a-development-branch`, `writing-skills`, `using-superpowers` | [obra/superpowers](https://github.com/obra/superpowers) | MIT |
| `babysit`, `design-is`, `do`, `how-it-works`, `knowledge-agent`, `learn-codebase`, `make-plan`, `mem-search`, `oh-my-issues`, `pathfinder`, `smart-explore`, `standup`, `timeline-report`, `version-bump`, `weekly-digests`, `what-the`, `wowerpoint` | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) (plugin skills) | Apache-2.0 |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 |
| `task-observer` | [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) ("One Skill to Rule Them All") | CC BY 4.0 |

## Notes / caveats

- **claude-mem skills** (`mem-search`, `how-it-works`, `knowledge-agent`, `timeline-report`,
  `weekly-digests`, etc.) assume the actual `claude-mem` worker service and SQLite
  observation database are installed and running (`npx claude-mem@latest install` or the
  claude-mem plugin marketplace). Only the skill definitions were copied here — the
  background memory service was **not** installed, since that requires a persistent
  daemon/global install outside the scope of this repo. Skills that call out to the
  worker will not have data until that service is set up separately.
- **impeccable** ships its own scripts/reference docs under `.claude/skills/impeccable/`;
  it expects `node`/`npx` to be available to run `scripts/context.mjs` and friends.
- **superpowers** (`using-superpowers`) is designed to be checked at the start of every
  conversation/task and will actively suggest itself for matching work — that's by design
  from the upstream project, not a bug.
