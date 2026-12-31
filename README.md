# Real Sandbox

A single-file Three.js voxel sandbox where blocks behave a little more like the real thing: sand and gravel fall, every surface has its own friction, water settles, and your body has a **heart** and **lungs** (oxygen runs out when you dive).

Play online: **https://is.gd/realsandbox** (mirror: https://brandonzjg-ctrl.github.io/real-sandbox/)

## World

- 96 × 40 × 96 blocks: grass, dirt, stone, sand, oak wood, leaves, water, coal, iron and diamond ore, glass, ice, snow, gravel and brick.
- Gravity blocks (sand, gravel) drop straight down when undermined.
- Per-surface friction (ice is slippery, grass grips, brick is firm) and water you can swim in.
- Fullscreen button and a HUD you can hide (`nohud`).

## Controls

| Action | Keys |
|---|---|
| Move | W A S D |
| Look | Mouse |
| Jump / fly | Space |
| Mine / place | Left click / right click |
| Fullscreen | F or the ⛶ button |
| Hide HUD | H |
| Help | the help text in the top-left bar |

`window.__real` exposes debug hooks (`step(n)` advances the simulation, `errs()` lists page errors).

Built by Brandon (`brandonzjg-ctrl`). `index.html` here is the self-contained build of `~/real-sandbox/fullscreen.html` (with three.js inlined).

## Entry gate

The page opens with the same one-time entry gate as the hub (brandonzjg-ctrl.github.io): player
name, birthdate, parent/guardian's Gmail when under 13, the Valley Policies tick, then a 6-digit
seal code shown on the slip. The card lives in `localStorage` `sandbox-hub-card-v1`, shared with the
hub and the other sandboxes on GitHub Pages, so entering on any one of them signs you in everywhere.
`window.__gate.status()` → `'passed' | 'pending'`, `window.__gate.state()`, `window.__gatePass()`.
