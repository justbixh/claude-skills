# claude-skills

My [Claude Code](https://claude.com/claude-code) skills. One folder per skill under `skills/`.

| Skill | What it does |
|---|---|
| [`isometric-explainer`](skills/isometric-explainer) | Builds an interactive 3D isometric explainer of how a system works (single HTML file, Three.js): chapters, camera flights between them, live controls and free orbit/zoom. Works for any topic; ships with a load-balancing demo and a full Kafka example. |

## Install

```sh
git clone https://github.com/justbixh/claude-skills.git ~/projects/claude-skills
ln -s ~/projects/claude-skills/skills/isometric-explainer ~/.claude/skills/isometric-explainer
```

Or copy `skills/<name>` into `~/.claude/skills/`. Start a new Claude Code session so it picks the skill up, then run `/isometric-explainer`.
