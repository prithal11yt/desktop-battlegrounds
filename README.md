# Desktop Battlegrounds

A single-file, browser-based battle royale inspired by PUBG. No build step, no dependencies to install — three.js is loaded from a CDN.

## Run it

```bash
python3 -m http.server 4180 -d pubg-desktop
```

Then open http://localhost:4180 (or use the `pubg-desktop` launch config in `.claude/launch.json`).

## How to play

- 24 players fly in on the plane (you + 23 AI bots). Press **F** to jump, steer with WASD; bots visibly jump and parachute in too. Last one standing wins.
- The map has rolling hills (ridgelines block sight — yours and theirs) and towns with **enterable houses**: doors, windows you can shoot through, and guaranteed loot inside.
- Loot: AKM, S686 shotgun, Kar98K sniper, ammo, medkits, plus vests and helmets (Lv.1–3) that absorb 30/40/55% of damage until their durability breaks.
- Bots fight each other for real — tracers, kills, and kill-feed entries from actual duels, not scripted eliminations. Every death drops loot.
- The blue zone shrinks in 6 phases — stay inside the white circle on the minimap or take increasing damage (armor doesn't help against the zone).
- When shot, a red arc around your crosshair shows the direction the fire came from.
- **Controls:** WASD move, Shift sprint, Space jump, C crouch, Z prone (harder to hit, steadier aim), click shoot, right-click ADS (sniper gets a scope), R reload, E pick up, 1/2 switch weapons, H medkit, F jump from plane.

## Notes

- Everything lives in `index.html`: heightfield terrain with analytic ray tests, house generator (wall segments with door/window openings), plane fly-over, bot AI (parachute drop, wander/attack states, bot-vs-bot target acquisition with LOS checks), zone phases, armor model, real-time shadows that follow the player, procedural WebAudio sound effects, HUD, minimap.
- Rendering: ACES filmic tone mapping, atmospheric Sky shader with a real sun, textured surfaces (brick/hardwood via jsDelivr's three.js GitHub assets — the npm package doesn't ship them).
- Characters: every bot is a rigged, skinned soldier model (three.js Soldier.glb) with skeletal Idle/Run animations crossfaded from AI movement, per-bot uniform tinting, a rifle in hand, and frozen ragdoll-ish death poses. Invisible primitive hitboxes preserve exact shooting mechanics.
- Weapons: distinct first-person viewmodels per gun — AKM with wooden furniture and curved magazine, over-under S686, scoped Kar98K, and P92 — swapped automatically on pickup/switch, held by camo-sleeved arms with procedural sway and walk bob.
- AAA pass: HDRI image-based lighting (real sky reflections on metal), post-processing with ambient occlusion + bloom + SMAA, muzzle flash, smoke, dirt/blood impact puffs, and ejected brass shell casings.
- Forest world (assets/ holds CC0 Poly Haven photoscans): mossy terrain with normal maps, ~320 instanced firs built from real bark textures + photographic branch cards UV-mapped from the fir twig atlas, 450 shrubs, fallen logs, and ~45k wind-swaying instanced grass clumps (world-up normals so they shade like the ground). All vegetation renders in a handful of instanced draw calls; trunks and logs still block bullets and bot line-of-sight.
- `window.__dbg` exposes game internals for automated testing.
