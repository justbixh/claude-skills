# claude-skills

My [Claude Code](https://claude.com/claude-code) skills. One folder per skill under `skills/`.

| Skill | What it does |
|---|---|
| [`isometric-explainer`](skills/isometric-explainer) | Builds an interactive 3D isometric explainer of how a system works (single HTML file, Three.js): chapters, camera flights between them, live controls and free orbit/zoom. Works for any topic; ships with a load-balancing demo and a full Kafka example. |

## Install

One command, in your terminal:

```sh
claude plugin marketplace add justbixh/claude-skills && claude plugin install justbixh-skills@justbixh
```

Or inside Claude Code: `/plugin marketplace add justbixh/claude-skills`, then `/plugin install justbixh-skills@justbixh`.

Start a new Claude Code session, then use a skill with its plugin prefix:

```
/justbixh-skills:isometric-explainer explain how Redis caching works
```

Update with `claude plugin marketplace update justbixh`. To hack on the skills, clone the repo and symlink `skills/<name>` into `~/.claude/skills/` instead.
