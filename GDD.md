# Sokoban — Game Design Document

## 1. Overview
A polished, tactile Sokoban where you push crates onto glowing beacons. **Core hook:** "Every push feels like a satisfying, physical impact." Target emotion: calm mastery — tension from tight spaces, achievement from solving spatial puzzles.

## 2. Objective & Win Condition
Push all crates onto beacons. Win when all beacons are covered. Lose: no lives — instead, "Reset Level" is instant (one click/swipe). Score based on pushes + time bonus.

## 3. Core Mechanics
- **Push/Pull:** Move player; push crates (never pull). One crate at a time.
- **Core loop:** Input (arrow/swipe) → movement (fast, 0.15s) → collision check → crate slides with squash/stretch + impact particles + sound → check win → score popup.
- **Feedback speed:** <100ms — movement is instant, crate impact has immediate shake + sound.

## 4. Controls
- **Desktop:** Arrows/WASD (move), R (reset), M (mute).
- **Mobile:** Swipe in any direction (prevent default scroll). Tap = reset button on HUD.

## 5. Difficulty & Balance
- **Curve:** Levels ramp from 1-crate open rooms to multi-crate mazes with dead-ends. Each level introduces one new pattern (corner, wall-trap, multi-crate synergy).
- **Flow:** Player can replay any unlocked level (autonomy). No time pressure — challenge is spatial, not reflex.
- **Fairness:** Every dead-end is visible before pushing. Reset is instant, so failure is cheap and educational.

## 6. Reward Design
- **Intrinsic:** "Aha!" moment of solving; mastery of spatial logic.
- **Extrinsic:** Score (push count + time bonus), stars (1–3 per level based on efficiency), streak bonus for solving levels without reset.
- **Milestones:** Every 5 levels = "Level Pack Cleared" text slam + confetti burst.

## 7. Art & Visual Direction
- **Palette:** Background #F6F4FB, walls #6C2BD9 (primary), crates #FF6B2C (accent), player #1A1A2E (text), muted #5A5A72 for inactive elements.
- **Atmosphere:** Soft gradient background with slow-drifting ambient particles (dust motes). Tiles have subtle inset shadows. Beacons glow with pulsing primary color.
- **Style:** Flat, geometric, high-contrast. Player is a rounded square with eyes (relatedness). Crates are chunky with bold outlines.

## 8. UI & Feedback
- **HUD:** Top-left: Level #, Score, Stars. Top-right: Mute, Reset. Bottom: "Push count" (muted).
- **States:** Title → Level Select → Playing → Level Complete (overlay) → Next Level. All transitions fade (0.3s).
- **Feedback principles:** Every push = screen shake (small) + crate squash + particle burst + sound. Every win = big shake + confetti + victory jingle. Every reset = fade + "Level Reset" toast.

## 9. Audio (WebAudio)
- **Click:** Short, high-pitched blip (button).
- **Push:** Low thud (filtered noise burst).
- **Win:** Rising arpeggio (3 notes).
- **Victory:** 5-note jingle.
- **Mute:** Toggles master gain. No overlapping sounds — each action cancels previous.

## 10. Juice / Game Feel
- **Squash & stretch:** Crates compress on impact, stretch on slide. Player bobs slightly when idle.
- **Particles:** 10–15 per push (impact dust), 20 for win (confetti). Capped for mobile.
- **Screen shake:** 2px on push, 6px on win.
- **Floating text:** "+50" floats up on crate placement; red "Blocked!" on invalid push.
- **Text slams:** "LEVEL CLEAR!" scales in with overshoot.
- **Opening moment:** Title screen has ambient particles + player/crate slide-in animation before input.

## 11. Architecture
- **Game loop:** `requestAnimationFrame` → `delta = (t - lastTick) / 1000` → update(delta) → render(). Always set `lastTick = t`.
- **State machine:** `title`, `levelSelect`, `playing`, `levelComplete`, `gameOver` (never used — reset instead). Each has entry/exit hooks.
- **Collision:** AABB for player/walls/crates. Movement clamped to tile grid (no tunneling).
- **Input:** Keyboard listener + touch swipe (threshold 30px). Prevent default on touch.

## 12. Scope & Build Plan
Single `index.html` with:
1. **CSS:** Variables, button states, HUD, transitions.
2. **JS Modules (inline):** `Audio.js` (WebAudio), `Particles.js`, `Levels.js` (array of tilemaps), `Game.js` (state + loop), `Input.js`, `Render.js`.
3. **Order:** Audio → Input → Levels → Render → Game loop → Polish.

## 13. QA Checklist
- [ ] Game does NOT end immediately when PLAY is clicked (start, then 2+ seconds of playable movement).
- [ ] Every action has visible feedback (push = shake + particles; invalid = red flash).
- [ ] Mute toggle works and persists across levels.
- [ ] Touch swipe works on mobile without page scroll.
- [ ] Reset (R or button) restarts level instantly.
- [ ] Win condition triggers only when all beacons covered.
- [ ] Score updates correctly; stars awarded based on push efficiency.
- [ ] No overlapping sounds; audio initializes on first click.
- [ ] FPS stable on mobile (no per-frame allocations).
- [ ] All button states (hover, pressed, disabled) visually distinct.