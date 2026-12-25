# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Personal Claude Code skills, published publicly at github.com/justbixh/claude-skills. Each skill is a folder `skills/<name>/` containing a `SKILL.md` (YAML frontmatter `name` + `description`, then instructions) plus any assets it ships.

This clone is the source of truth. Each skill folder is symlinked into `~/.claude/skills/<name>`, so edits here are live for Claude immediately; a new Claude Code session is needed to pick up a newly added skill. To add a skill:

```sh
mkdir skills/<name>   # write skills/<name>/SKILL.md
ln -s ~/projects/claude-skills/skills/<name> ~/.claude/skills/<name>
```

Then add a row to the skills table in `README.md`, add the skill's path to the `skills` list in `.claude-plugin/plugin.json`, and bump that file's `version`.

The repo is also a Claude Code plugin marketplace (marketplace `justbixh`, one plugin `justbixh-skills` whose source is the repo root, the same shape as mattpocock/skills). Users install it with the one-liner in `README.md`, and skills are invoked as `/justbixh-skills:<name>`. Check a manifest change locally before pushing: `claude plugin marketplace add "$PWD" && claude plugin install justbixh-skills@justbixh && claude plugin details justbixh-skills`, then `claude plugin uninstall justbixh-skills@justbixh && claude plugin marketplace remove justbixh`; your symlinked copy is what you use day to day.

Only skills authored here belong in the repo. The other entries in `~/.claude/skills` (`ardia`, `cua-driver`, `rex`, `synced/`, `.trash/`) are tool- or app-managed; never copy them in.

The repo is public, so scan tracked files before every push:

```sh
git ls-files -z | xargs -0 grep -niE "gh[o]_|api[_-]?key|tok[e]n|$USER|@gmai[l]"   # brackets stop the pattern matching this line
```

## isometric-explainer

`skills/isometric-explainer/template.html` is both the skill's starter file and a runnable 6-chapter topic-neutral demo ("Load balancing"). `examples/kafka.html` is a frozen snapshot of the original Kafka explainer on older helper names (`node`, `broker`, colour-named `C` keys). Don't update it to match engine changes; that drift is intentional. `GLOSSARY.md` (listed in the root `GLOSSARY-MAP.md`) is the skill's vocabulary; keep the template's code names in line with it. It's one self-contained HTML file: Three.js `0.160.0` pinned via an importmap from unpkg, with no build step, no package.json and no dependencies to install. `SKILL.md` documents the visual spec (measured from the reference video) and every primitive; keep it in sync when you change helper signatures in the template.

How the template fits together (read in this order):

- **Error hook (top `<script>`).** Any error, including a failed CDN import, is written to `<html data-err>`; `data-ready="1"` is set once the module has run.
- **`C` palette + CSS `:root` variables.** These are the only places to restyle. `C` keys are roles (`item`, `itemDone`, `accent`, `source`, `sink`, `panel`, `failure`, `idle`), never colour names.
- **Primitives (`box`, `actor`, `log`, `flow`, `hop`, `arc`, `zone`, `panel`, `building`, …).** All take the chapter group `g` first and register their own per-frame work with `tick(g, fn)`.
- **`status()` / `ui.*`.** These add HUD pills and bottom-bar controls.
- **`chapters` array.** Entries look like `{eyebrow, title, center?, big?, cam:[P(pos), P(target)], build(g)}`; `build` may return `update(dt, t)`.
- **Chapter engine (`go`).** It discards the previous group, its labels, the status pills and the bar on every chapter change, which is why chapters need no cleanup code.

Invariants that the tests rely on:

- No `Math.random()`. Use the seeded `rnd()`, which is reseeded per chapter.
- Movement uses `dt` only. Together these make `?t=` screenshots reproducible.

## isometric-explainer-keep-view

A copy of `isometric-explainer` with one behaviour change in the chapter engine: `go()` skips `flyTo()` when `moved()` says the viewer has changed the camera, and `Reset view` turns flights back on. The two skills are self-contained, so apply engine fixes to both templates.

## Testing the template

The page needs no server: open it via `file://`. Don't start a local HTTP server; the permission classifier has blocked that before.

- `?t=SECONDS` fast-forwards a chapter's simulation deterministically and freezes it; adding `&play` keeps it running.
- `#N` deep-links chapter N.
- Headless Chrome barely advances time on its own, so always pass `?t` for screenshots.

```sh
CH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
FLAGS="--headless=new --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --window-size=1280,720 --virtual-time-budget=9000 --hide-scrollbars"
F="file://$PWD/skills/isometric-explainer/template.html"

"$CH" $FLAGS --screenshot=/tmp/ch3.png "$F?t=4#3"                              # screenshot one chapter
"$CH" $FLAGS --dump-dom "$F?t=4#3" | grep -oE 'data-(ready|err)="[^"]*"'       # pass = data-ready="1" and no data-err
```

**Motion check.** Test both `template.html` (chapters 0–5) and `examples/kafka.html` (chapters 0–7). Screenshots at `?t=1` and `?t=4` of the same chapter must differ, and two runs at the same `t` must be identical. Compare them with:

```sh
ffmpeg -i a.png -i b.png -lavfi psnr -f null -
```

It prints `inf` when the images are identical. Look at the screenshots yourself; passing these checks doesn't prove the framing is right.
