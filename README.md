# claude-skills

My [Claude Code](https://claude.com/claude-code) skills. One folder per skill under `skills/`.

![Install the plugin in one command, ask for an explainer, explore it in the browser](docs/demo.gif)

[Full-quality video (MP4)](docs/demo.mp4)

| Skill | What it does |
|---|---|
| [`isometric-explainer`](skills/isometric-explainer) | Builds an interactive 3D isometric explainer of how a system works (single HTML file, Three.js): chapters, camera flights between them, live controls and free orbit/zoom. Move the view and it stays put across chapters until you press **Reset view**. Works for any topic; ships with a load-balancing demo and a full Kafka example. |

## Install

**From your terminal** (one line):

```sh
claude plugin marketplace add justbixh/claude-skills && claude plugin install justbixh-skills@justbixh
```

**From inside Claude Code** (run these two slash commands, one after the other):

```
/plugin marketplace add justbixh/claude-skills
/plugin install justbixh-skills@justbixh
```

Start a new Claude Code session, then use a skill with its plugin prefix:

```
/justbixh-skills:isometric-explainer explain how Redis caching works
```

Update with `claude plugin marketplace update justbixh`. To hack on the skills, clone the repo and symlink `skills/<name>` into `~/.claude/skills/` instead.
