# claude-skills

My [Claude Code](https://claude.com/claude-code) skills. One folder per skill under `skills/`.

| Skill | What it does |
|---|---|
| [`isometric-explainer`](skills/isometric-explainer) | Builds an interactive 3D isometric explainer animation (single HTML file, Three.js) with chapters, a camera flight between them, live controls and free orbit/zoom. Inspired by the "What is Kafka?" explainer video. |

## Install

```sh
git clone https://github.com/justbixh/claude-skills.git ~/projects/claude-skills
ln -s ~/projects/claude-skills/skills/isometric-explainer ~/.claude/skills/isometric-explainer
```

Or copy `skills/<name>` into `~/.claude/skills/`. Start a new Claude Code session so it picks the skill up, then run `/isometric-explainer`.

## Status

`isometric-explainer`: layout, camera and labels were checked in headless Chrome. The motion (moving packets and cubes) has not been checked in a real browser yet.
