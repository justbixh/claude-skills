# claude-skills

My [Claude Code](https://claude.com/claude-code) skills. One folder per skill under `skills/`.

![Install the plugin in one command, ask for an explainer, explore it in the browser](docs/demo.gif)

[Full-quality video (MP4)](docs/demo.mp4)

| Skill | What it does |
|---|---|
| [`isometric-explainer`](skills/isometric-explainer) | Builds an interactive 3D isometric explainer of how a system works (single HTML file, Three.js): chapters, camera flights between them, live controls and free orbit/zoom. Works for any topic; ships with a load-balancing demo and a full Kafka example. |

## 1. Install Claude Code

Skip this if `claude --version` already works. You need a Claude Pro, Max, Ultra, Team, Enterprise or Console account (the free plan doesn't include Claude Code).

```sh
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

Other options: `brew install --cask claude-code`, or `npm install -g @anthropic-ai/claude-code@latest` (Node.js 18+). Then run `claude` once and follow the browser prompts to log in. Full guide: [code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup).

## 2. Install the skills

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
