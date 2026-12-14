---
name: isometric-explainer
description: Build an interactive 3D isometric explainer animation (a single HTML file with Three.js) that teaches how a system works, in the style of the "Kafka explained" video. Chapters with a camera flight between them, a live simulation with controls, and free orbit/zoom navigation. Use when the user wants an animated explainer, system-design visual, architecture walkthrough, "isometric animation", or wants to recreate/vary that Kafka-video look for any topic (queues, load balancers, DB replication, CI/CD, auth flow, caching, Git, etc.).
---

# Isometric explainer

Output: **one self-contained `index.html`** (Three.js from a CDN importmap, no build step, no GSAP). Start from `template.html` in this skill directory: copy it, then replace the chapters. It already has the renderer, theme, camera tween, labels, HUD, chapter dots, pause/speed/reset, and "Reset view".

## What the reference looks like

It is not a pre-rendered video. It is a live 3D page, screen-recorded, with a webcam bubble in a corner (leave the bottom-right free of important content).

- **World:** white background, a faint field of low pale-grey "city" blocks, very soft shadows, no textures. Low-FOV perspective camera at roughly 35° pitch, so it reads as isometric. Everything is boxes.
- **Palette:** messages are orange (new) and cream (already consumed). Services or consumers are blue or purple slabs. Producers are black slabs. Errors are red. Containers (brokers, groups) are white or purple floor panels, sometimes a translucent blue zone.
- **Type:** a small blue uppercase eyebrow ("THE PROBLEM", "INSIDE KAFKA", "CONSUMERS") above a large title at top-left. Labels are white or black pills pinned to 3D objects. Mono text for code-like labels (`poll()`, `ALL`, `P0`).
- **HUD:** top-right status pill (`7 msg/s`, `Queue` / `Pub/Sub` toggle badge, red `Processed twice`). Bottom bar with sliders, `− / +` buttons, `Pause`, `Reset`. A `Reset view` button appears only after the user orbits.
- **Motion:** cubes slide along rails; a blue "pin" (lollipop) marks the read offset on a log and turns consumed cubes from orange to cream; dots travel along thin grey lines; counters and lag numbers update live; the camera flies between chapters in ~1.4 s with ease-in-out while the title cross-fades.
- **Navigation:** drag to orbit, scroll to zoom, chapters stepped with arrows or dots. The user can move the camera anywhere, then return.
- **Narrative order (reuse for any topic):** Problem → why it hurts (breakage, red state) → Solution → Internals (one concept per chapter, zooming in) → how data flows → bottleneck → scale out → variants/modes → recap ("One log. Many readers.").

## Workflow

1. **Storyboard first, as a table:** chapter | eyebrow | title | what appears or moves | camera pose | live control. 8–12 chapters. One idea per chapter. Show the user and adjust before coding if the topic is ambiguous. Otherwise proceed.
2. **Map the topic onto the primitives** (below). Every concept should be a box, a rail, a row of cubes, or a pin. Don't invent new shapes.
3. **Copy `template.html` to the user's project as `index.html`** and write the chapters. Each chapter is `{eyebrow, title, cam:[pos,target], badge?, build(g)}`. `build` adds meshes to the group `g` and returns `update(dt, t)`. Groups are discarded on chapter change, so there is no cleanup code.
4. **Add interactivity** only where the idea is about trade-offs. Put a slider or +/- button in `#bar`, wire it in `build`, and show the consequence in a badge (lag, `Processed twice`, `Idle`, `Data lost`).
5. **Check it visually.** Render each chapter with the `#N` hash (see "Verifying"), look at the screenshot, and fix framing (camera too close, labels overlapping, the bottom-right corner covered).
6. **Offer recording** (below).

## Primitives (all in the template)

| Concept | Helper |
|---|---|
| Service, producer, consumer, building | `node(g, name, x, z, color, labelClass)` |
| Big container, data centre, broker | `box(w,h,d,color,x,y,z)` + `label()` |
| Connection with traffic | `link(g,a,b)` + `packet(g,link)` + `movePacket()` |
| Stream, queue, log, partition | `log(g,x,z,n)` (row of cubes) |
| Read position / cursor | a thin tall `box` pin, moved in `update` |
| 3D-pinned text | `label(obj,text,'dark'\|'blue'\|'mono')` |

Restyle everything by editing the `C` palette object. Reuse the same colour for the same meaning across chapters (orange = unread message, cream = consumed, red = failure).

## Variations (this is how to get a different video)

- **Different topic:** keep the template and engine, replace the chapters. Entities become nodes, data becomes cubes or packets, and state changes become colour changes.
- **Different look:** change `C`, the fog and background, camera FOV (smaller is flatter and more isometric), and the shadow opacity. For a dark mode, set the background and fog dark and lower the hemisphere light.
- **Different length:** add or remove chapter objects. The dots and keyboard navigation adapt automatically.
- **Different format:** vertical 9:16 for Shorts means a taller window and a larger FOV. Do a loop-only version by adding an auto-advance timer.
- **More interactive:** add buttons that mutate scene state (add a consumer, kill a node), and keep the failure visible in red.

## Rules that keep it good

- One file, CDN importmap, no build step. Keep the template's pinned `three@0.160.0`.
- Frame-rate independent: move things by `dt`, never per frame.
- Seeded randomness only (see the city blocks), so every take looks identical.
- Text goes in HTML labels and the HUD (crisp). Don't use 3D text.
- Camera positions are in world units (the stage is about 30 wide). If something looks tiny or huge, change the camera distance, not the models.
- Don't put important content in the bottom-right corner.

## Verifying

Headless Chrome (WebGL via SwiftShader) can screenshot a chapter:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader \
  --window-size=1280,720 --virtual-time-budget=9000 \
  --screenshot=/path/out.png "file:///path/index.html#2"
```

`#N` opens chapter N. Known limit: headless time barely advances, so this checks layout, camera and colours but not motion. Packets and logs appear near their start state. Check motion by opening the page in a real browser.

## Recording

- Quick: QuickTime (Cmd+Shift+5) or OBS on a 1920×1080 window, then add the webcam bubble in an editor.
- Deterministic: Playwright with `recordVideo`, or have the user ask for a Playwright script that steps chapters with `ArrowRight` on a timer.
