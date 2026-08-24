# Game Design Document: Sokoban — Cozy Warehouse

## 1. Overview
A cozy, endless Sokoban where you push crates to warm lanterns in a hand-drawn warehouse. **Core hook:** "Push crates, light the warehouse, keep moving." Target emotion: methodical satisfaction — calm tension that rewards careful planning. MDA: mechanics (grid movement, crate pushing) → dynamics (spatial puzzles, escalating layouts) → aesthetics (achievement, tranquility).

## 2. Objective & Endless Progression
The game never ends. Each level: push all crates onto lantern pads to light them. Completing a level triggers a 0.8s celebration, then auto-generates the next with increased complexity (more crates, obstacles, larger grid). A persistent score accumulates. Difficulty scales via crate count, wall density, and corridor complexity — procedurally generated with a seeded algorithm ensuring solvability.

## 3. Challenges (Milestones)
- **First Light** — complete Level 1
- **Warehouse Warm** — light 50 lanterns total
- **Master Mover** — reach Level 10
- **Speed Stacker** — complete a level in under 15 seconds
- **Zen Master** — complete 3 levels with zero undo

Each awards a badge (displayed on the end screen) and +100 bonus score.

## 4. Core Mechanics
- Grid-based movement: player moves one cell per input (instant, 0.05s).
- Push: if a crate is adjacent and the cell beyond is empty, both move.
- Undo (one step back, limited to 3 per level).
- **Core loop:** input → immediate movement (0.05s) → collision check → crate slides (0.15s) → lantern lights (flash + chime) → score popup (+10 per crate) → next puzzle.

## 5. Controls (Mobile-First)
- **Touch:** swipe anywhere to move (44px minimum, one-handed). Tap a direction button (on-screen D-pad) as alternative.
- **Keyboard:** WASD/Arrows.
- **Mouse:** click on-screen D-pad.
- Undo button (bottom-left), Restart (top-right), Mute (top-left).

## 6. Difficulty & Balance
- **Flow channel:** Level 1–2 teach pushing; 3–5 introduce obstacles; 6+ add multi-crate puzzles. Each level is solvable (generator validates).
- **Fair deaths:** No deaths — failure is a stuck state. Undo (3/level) + instant restart make retries cheap.
- **Risk/reward:** Undo is scarce; using it strategically preserves flow. Score bonuses for no-undo streaks.

## 7. Reward Design
- **Intrinsic:** mastery of spatial logic, calm satisfaction.
- **Extrinsic:** score, badges, level counter.
- **Milestones:** every 5 levels, a "Level Up!" text slam + bonus 50 points. Streak: consecutive no-undo levels multiply score ×1.5.

## 8. Art & Visual Direction
**FINISH: MATTE.** Flat fills, no glow, no gradients, no gloss. Soft warm shading via subtle darker overlays on crate sides. Background: layered flat rectangles (#2B1D12 base, #3D2B1C panels). Crates: #E8A33D with #5A4229 wood-grain lines. Lanterns: #FFD166 when lit, #D4B48C unlit. Player: #F2D0A4 rounded square with eyes. Gentle vignette (dark edge, flat alpha). Palette strictly enforced.

## 9. UI & Feedback
- **HUD:** Score (top-center), Level (top-left), Undo count (bottom-left), Mute (top-left).
- **States:** Title → Playing → Paused → Level Complete → Endless continues.
- **Feedback principles:** Every action shows result (crate slides, lantern flashes, score pops). Disabled buttons are 50% opacity. Safe-area aware padding.

## 10. Audio (WebAudio)
- **Click:** short 0.08s square blip (buttons).
- **Push:** 0.12s low thud (triangle).
- **Lantern light:** 0.2s rising chime (sine).
- **Victory jingle:** 0.8s arpeggio (3 notes).
- **Mute toggle** stops all audio. No overlapping sounds (single AudioContext, reset per trigger).

## 11. Juice / Game Feel
- **Squash/stretch:** crate squashes 0.9× on push, stretches 1.1× on land.
- **Particles:** 8–12 dust puffs on push (flat circles, fade 0.3s).
- **Screen shake:** 2px on crate collision with wall.
- **Floating text:** "+10" rises and fades (green #FFD166).
- **Text slams:** "Level Up!" scales in 0.6s, fades.
- **Opening moment:** crates slam in with 0.2s bounce, lanterns flicker once.

## 12. Architecture
- **Loop:** `requestAnimationFrame`, delta time (`(t - lastTick)/1000`), update then render.
- **State:** `title`, `playing`, `levelComplete`, `paused`. Clear entry/exit.
- **Collision:** AABB grid checks; movement clamped to grid cells.
- **Input:** touch swipe (threshold 20px), keyboard, mouse. `preventDefault` on touch.

## 13. Mobile & Responsive
- Full viewport: `100dvh` with `100vh` fallback, no scrollbars.
- Canvas scales via `devicePixelRatio`, HUD in safe areas.
- Landscape: grid centers, D-pad bottom-right. Portrait: grid top, D-pad bottom.
- Performance: particle pool (max 20), no per-frame allocations.

## 14. Scope & Build Plan
Single `index.html`:
1. HTML skeleton + CSS (responsive, safe-area).
2. Canvas renderer (grid, entities, particles).
3. Game logic (state, movement, generation).
4. Audio module (WebAudio).
5. Input handler (touch/keyboard/mouse).
6. Juice system (squash, shake, float text).

## 15. QA Checklist
- [ ] Game does NOT end when PLAY is clicked (title → playing).
- [ ] Difficulty rises; no hard end — endless