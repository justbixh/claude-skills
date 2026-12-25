---
name: isometric-explainer
description: Build an interactive 3D isometric explainer (single HTML file) of how a system or process works, with chapters, a live simulation and orbit/zoom. Use for animated explainers, architecture walkthroughs, or visualising how something flows (queues, caching, CI/CD, supply chains).
---

# Isometric explainer

Output: **one self-contained `index.html`**. Three.js comes from a pinned CDN importmap; there is no build step and no GSAP. Start from `template.html` in this skill directory: copy it, keep the engine and primitives, and replace the `site()` scene and the `chapters` array.

- `template.html` is a working 6-chapter demo ("Load balancing": users → load balancer → servers → database). It exercises every primitive. Read it before writing; it is about 400 lines.
- `examples/kafka.html` is the full 8-chapter Kafka explainer that set the style. It's frozen and built on older helper names, so copy ideas from it (chapter pacing, layouts, the lag simulation), not code.
- `GLOSSARY.md` is the vocabulary. Talk and name things in those terms (actor, source, sink, item, log, panel, zone), and keep topic words (broker, partition, pod…) in the explainer's own labels.

The style reference is the "What is Kafka?" explainer by Piyush Garg; the colours, sizes and timings below were measured from it.

## The look (measured from the reference video)

The reference is a live 3D web page, screen-recorded at 1280×720 with a webcam bubble at the bottom right. Keep roughly the bottom-right 300×180 px free of important content.

- **World:** white city blocks on a pale street grid (`#f5f5f7`), with low white buildings away from the stage. Everything is a box with flat colour and no textures. Shading is very flat: top faces show the exact palette colour, and front and side faces are about 85% of it. Shadows are soft light grey (≈`#dadada`) and fall to the right and toward the viewer, because the sun is at the back left.
- **Camera:** perspective, FOV 30°, pitch about 40–50°, usually facing straight down −z. A tilted view is used only when it helps, e.g. looking down a row of actors. The stage is about 30 units wide. `ROOM` (default 1.2) pulls every chapter's camera back from its target by that factor; change it to zoom all chapters in or out at once.
- **Palette** (Apple system colours). `C` is keyed by role, never by colour, so restyling one role can't silently change another:

  | Role (`C.` key) | Colour |
  |---|---|
  | `item`: an item, new | orange `#ff9500` |
  | `itemDone`: an item, handled | cream `#ffdcaa` |
  | `accent`: highlighted actor, cursor, trim, zone | blue `#0071e3` |
  | `sink`: actors items go to | purple `#5856d6` |
  | `panel`: panel edge | purple `#5856d6` |
  | `source`: actors items come from, people | black `#1d1d1f` |
  | `failure` | red `#ff3b30` (pills `#e3001b`) |
  | `idle` | grey `#aeaeb2` |
  | `ground` / `white` / `concrete` | `#f5f5f7` / white / `#e8e8ed` (floors, buildings) |

- **Type:** system font (SF Pro on Mac). At the top left there is a blue uppercase eyebrow (`#0066cc`, letter-spaced) over a 52 px title with weight 500 and tight tracking. The opening hero and the recap are centred; only the hero is huge. Monospace is for code-like labels (`orders`, `P0`, `poll()`).
- **Labels:** HTML pills pinned to 3D points. White with a soft shadow (default), `dark`, `blue`, `purple`, `red`, `ghost` (grey text), `plain` (no pill), `mono`, `big`.
- **HUD:**
  - Status pills sit at the top right (`7 msg/s` dark, `Processed twice` red, a round counter).
  - `Reset view` appears at the top-right corner only after the user orbits. It flies back to the current chapter's camera and turns the chapter flights back on.
  - Controls sit in a white rounded bar at the bottom left: a blue-thumb slider, round `−`/`+` buttons, then `Pause` and `Reset`. The bar appears only when a chapter has controls.
  - There are no visible chapter numbers; the faint dots on the right edge are optional.
- **Motion:**
  - An item flies from its source on an arc (`hop`) and lands at the tail of a log. The row slides left, and the oldest cube shrinks away at the head.
  - A blue lollipop pin glides to the read position, and handled items turn cream.
  - Small cubes stream along rails and wires.
  - Counters and lag update live.
- **Chapter change:**
  - The old scene fades out and sinks into the floor (0.45 s) while the new one fades in and grows up from it (0.7 s).
  - The camera flies to the new pose (1.3 s, ease-in-out cubic), but only if the viewer hasn't moved it. After an orbit, pan or zoom, every following chapter opens in the viewer's own view until they press `Reset view`.
  - The titles cross-fade with a blur.
- **Narrative order (works for most topics):**
  1. Hero
  2. Problem
  3. Why it hurts (red failure)
  4. Solution
  5. Internals, one concept per chapter, zooming in
  6. How data flows
  7. Bottleneck
  8. Scale out
  9. Modes and variants
  10. Recap one-liner

## Workflow

1. **Storyboard as a table** with the columns chapter | eyebrow | title | what appears or moves | camera | control. Aim for 8–14 chapters with one idea each. If the topic is ambiguous, show the table to the user first; otherwise proceed.
2. **Map every concept to a primitive** (table below): things that send or receive become `actor`s, what flows becomes items (cubes), state becomes colour, homes become `panel`s and groupings become `zone`s. Don't invent new shapes unless the topic really needs one, and build it from `box()` if it does.
3. **Write the chapters.** Centre every chapter's scene near the same spot (x and z within about 5 units), because a kept view doesn't re-aim at the next chapter. Each chapter is `{ eyebrow, title, center?, big?, cam:[P(position), P(target)], build(g) }`.
   - `build` adds everything to group `g`, and may return `update(dt, t)` for chapter logic.
   - Helpers register their own per-frame work with `tick(g, fn)`.
   - The engine discards the group, its labels, the status pills and the bar on chapter change, so there is no cleanup code.
   - Reuse a builder function for chapters that share a scene (`site()` in the template).
4. **Add controls only for trade-offs.** Use `ui.slider`, `ui.stepper` or `ui.button` inside `build`, and show the consequence through `status()` pills and labels (lag, `Idle`, `Data lost`, a counter).
5. **Verify** (below): screenshot every chapter, check for errors, prove the motion, compare with the reference, and fix the framing.
6. **Offer recording** (below).

## Primitives (all take the chapter group `g` first; `P(x,y,z)` makes a vector; y = 0 is the floor)

| Concept | Call |
|---|---|
| Any block | `box(g, w, h, d, color, x, y, z)`; y is the bottom |
| Actor (service, server, source, sink) | `actor(g, name, x, z, color, labelCls)`: coloured cap on a stacked white plinth |
| Failure state | `fail(g, actor, on, ['Down','Data lost'])`: red cap plus red pills; `on=false` recovers |
| Users | `people(g, x, z, n, w, d)`: crowd of black capsules |
| Data centre, cluster, server | `building(g, x, z, {w, d, h, name})`: roof vents, blue trim, windows, blue name pill |
| Stage floor | `plate(g, w, d, x, z)`: grey floor with a low white rim |
| Panel (machine, region, team) | `panel(g, w, d, x, z, name)`: white floor with a purple edge, name pill in front |
| Zone (autoscaling group, subscription) | `zone(g, w, d, x, z, color)`: translucent tinted floor overlay |
| Track with traffic | `rail(g, a, b, color?)` (grey ground strip, optional coloured beam) → path |
| Many-to-many lines | `wire(g, a, b, color)` (1 px line) → path |
| Thick link you can re-aim | `beam(g, a, b, color)`, then `.set(a, b)` |
| Traffic on a path | `flow(g, path, {color, n, speed, size, onArrive})` → the moving cubes |
| One item in flight | `hop(g, from, to, {color, dur, h, onLand})` |
| Log (queue, stream, timeline, backlog) | `log(g, x, z, {n, numbered, withPin})` → `L.append(color)`, `L.landing()`, `L.head`, set `L.read` |
| Replication, heartbeat, curved link | `arc(g, a, b, {color, h, packet})` |
| Read cursor | `pin(g, x, z)` (made for you by `log({withPin})`) |
| 3D-pinned text | `label(g, objOrVector, text, cls, offset)` → element (set `.textContent` and `.hidden`) |
| HUD status | `status(text, 'dark'\|'red'\|'blue'\|'count'\|'plain')` → element |
| Controls | `ui.slider(name, min, max, value, fn)`, `ui.stepper(name, fn(±1))`, `ui.button(text, fn(btn))` |

Use one meaning per colour across all chapters. To restyle, edit `C` and the CSS `:root` variables only.

## Variations

- **Different topic:** keep the engine and replace `site()` and the chapters. For a message queue: a `log` per partition and a `zone` per consumer group (see `examples/kafka.html`). For DB replication: `panel`s plus `arc`s. For a cache: a `zone` with hit/miss `status` pills. For CI/CD: a `log` of build cubes coloured by result.
- **Keyed or coloured data:** `L.append(C.accent)` etc. gives per-key colours (one colour per user, region or priority).
- **Different look:** change `C`, the background and fog, and the light intensities. Keep `ambient : sun ≈ 2.2 : 1.05` for the flat look. For dark mode, use a dark background, fog and ground, darker blocks, and keep the accents.
- **Vertical 9:16:** use a taller window, move the cameras back, and lower the title size.
- **Loop or kiosk:** add `setInterval(() => go(cur + 1), 6000)`.

## Rules that keep it good

- One file, CDN importmap, no build step. Keep the pinned `three@0.160.0`.
- Move things by `dt` (`approach(k, dt)` for smoothing), never per frame.
- No `Math.random()`. Use the seeded `rnd()`, which is reseeded per chapter so every take and every `?t=` screenshot is identical.
- Text lives in HTML labels and the HUD, never 3D text. Numbers printed on cubes use `number()`, a canvas texture.
- If something looks tiny or huge, move the camera, not the models.
- Keep the bottom-right corner and the title area clear. Check for labels colliding with the title at 1280×720.

## Verifying

Add `?t=SECONDS` to fast-forward a chapter's simulation deterministically and freeze it (`&play` keeps it running). `#N` deep-links chapter N. Headless Chrome otherwise barely advances time, so always use `?t` for screenshots.

```
CH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
FLAGS="--headless=new --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --window-size=1280,720 --virtual-time-budget=9000 --hide-scrollbars"
"$CH" $FLAGS --screenshot=ch3_t4.png "file:///abs/path/index.html?t=4#3"
"$CH" $FLAGS --dump-dom "file:///abs/path/index.html?t=4#3" | head -c 400   # expect data-ready="1" and no data-err
```

- **Errors:** the page writes every error, including a failed CDN import, into `<html data-err>`, and sets `data-ready="1"` when the module has run. Check both for every chapter.
- **Motion:** screenshots at `?t=1` and `?t=4` must differ, and two runs at the same `t` must be identical:
  `ffmpeg -i a.png -i b.png -lavfi psnr -f null -` gives `inf` when identical and a finite value when the frames differ.
- **Look at every screenshot yourself.** Compare side by side with a reference frame if you have one:
  `ffmpeg -i ref.png -i shot.png -filter_complex "[0]scale=640:360[a];[1]scale=640:360[b];[a][b]hstack" cmp.png`.
- **Real-time transitions and controls (optional):** drive headless Chrome over CDP with `--remote-debugging-port=0` and Node's built-in `WebSocket`. Send `Input.dispatchKeyEvent` ArrowRight and `Runtime.evaluate` to click `#bar` buttons, then take `Page.captureScreenshot`. Or open the file in a normal browser.

## Recording

- **Quick:** QuickTime (Cmd+Shift+5) or OBS on a 1920×1080 browser window, then add the webcam bubble in an editor. All sizes scale with the window width (`1rem = 1.25vw`).
- **Scripted:** Playwright with `recordVideo` (or a CDP screencast) that presses ArrowRight on a timer. Use `?t=4&play` to start a chapter mid-simulation.
