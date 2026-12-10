# Midnight Wave: MVP demo

A samurai-cyberpunk tactics game. You plan moves on a grid, and every attack plays out as a 15-second platform-fighter duel that you control. The whole game is one file (`index.html`): plain JavaScript and `<canvas>`, procedural pixel-art sprites, and WebAudio sound effects. It has no build step and no external assets.

Play it: open `index.html` in a browser, or serve the folder (`python3 -m http.server`) and open it on a phone in landscape.

## Controls
| | Desktop | iPhone (landscape) |
|---|---|---|
| Map | Click a unit, a tile, or a button. `Esc` cancels/undoes, `E` ends the turn | Tap |
| Duel move | `A`/`D` or arrow keys | Floating joystick (left side) |
| Jump / drop | `W`, `Space`, or `Up` to jump. `S`/`Down` drops through a platform | Push the stick up to jump, down to drop |
| Attack | `J` (or `Z`) | ATTACK button |
| Element special | `K` (or `X`), 3 s cooldown | Element button (cooldown sweep) |

## What's in
- **Title, one mission ("Rooftop Ambush"), and a win/lose screen with Restart.**
- **8x6 tactical map** with crates, two electric hazard tiles, and buildable rock walls.
- **Units:** your Samurai (Fire), Ashigaru (Earth), and Ninja (Air) against an enemy Samurai (Water), Ashigaru (Void), and Ninja (Void).
- **Classes:**

  | Class | HP | Move | Duel style |
  |---|---|---|---|
  | Samurai | 10 | 3 | Balanced |
  | Ninja | 7 | 4 | Fastest, highest jump, quick strikes |
  | Ashigaru | 13 | 2 | Slow, long spear reach, heavy hits |

- **Class advantage (rock-paper-scissors):** Samurai beats Ashigaru, Ashigaru beats Ninja, and Ninja beats Samurai. The winning class deals +50% duel damage. The pre-attack preview marks this with ▲ (you have the edge) or ▼ (the enemy does).
- **Turn flow:** select a unit, move it (cyan tiles), then pick ATTACK, ELEMENT, WAIT, or BACK (undo the move). Use END TURN at any time.
- **Duel preview:** both units' class, element, and HP, plus the advantage arrow.
- **Enemy AI:** each enemy moves toward your nearest unit and prefers targets it has the class edge on or that are already hurt. If it ends up adjacent, it starts a duel, and you still control your fighter.
- **Duel:** a side-view arena with three one-way platforms. Each fighter's duel HP is their map HP × 20. Duel damage carries back to the map (rounded up, so a unit survives with at least 1 HP unless it's knocked out). A KO in the duel removes the unit from the map. Hits have hitstop, a white flash, knockback, screen shake, and damage numbers (green when boosted by advantage).
- **Elements:**

  | Element | Map skill (2-turn recharge) | Duel special |
  |---|---|---|
  | Fire | BURN: clears a crate or deals 2 damage, range 2 | Fireball |
  | Air | GUST: pushes an adjacent enemy 2 tiles. Hitting a crate, wall, or unit deals 1 damage. Pushing it onto a hazard deals 3 | Gust with big knockback |
  | Earth | ROCK: raises a rock wall, or covers a hazard to make it walkable, range 2 | Ground shockwave that launches the target |
  | Water (enemy) | FREEZE: the target skips its next turn, range 2 | Slowing orb (half speed for 2.2 s) |
  | Void (enemy) | Color only, no skill | None |

- **Tutorial:** a one-line hint for each step, shown in the bottom bar.
- **Mobile:** the same touch handling as Sunlit, meaning a floating joystick, touch buttons with at least 44 pt hit areas, ghost-click suppression, a rotate-to-landscape overlay, no scrolling or zooming, iOS web-app meta tags, and audio unlocked on the first touch.
- **Debug hook `window.__mw`:**
  - `state`, `phase`, `units()`, `grid()`, `duel()`, `buttons()`, `tileCenter(x,y)`
  - `forceWinDuel()`, `forceLoseDuel()`, `killAllEnemies()`, `setUnit(id, props)`, `endTurn()`
  - `simDuel(cls, el, cls, el, n)`: headless AI-vs-AI duel balance runs
  - `errors`

## Deferred (not built)
Story and dialogue, relationships, customization, levels and XP, multiple missions, Void element gameplay, and saving.

## Code map (search for the `====` headers in index.html)
1. **CONFIG:** classes, elements, map layout, and tuning constants (`HP_SCALE`, `DUEL_TIME`, `SPECIAL_CD`).
2. **INPUT / AUDIO / CANVAS:** mouse, touch and joystick, keys, `fitCanvas`, and the sound effects.
3. **SPRITES:** 12×16 character templates recolored per team and element, a weapon overlay, and the skyline.
4. **MISSION STATE:** units, setup, and helpers.
5. **TACTICAL RULES:** reachable tiles (BFS), the player turn state machine, element skills, enemy AI, and win/lose checks.
6. **DUEL:** fighters, physics, melee hitboxes, specials and projectiles, AI, and the duel-to-map damage transfer, plus `simDuel`.
7. **UPDATE:** timers, map animation, and particles.
8. **RENDER:** title, map and side panel, duel preview, duel and HUD, touch controls, and the end screen.
9. **DEBUG HOOK + MAIN LOOP**

Tests: `test/play.js` is a Playwright run on desktop and iPhone 15 landscape that saves screenshots to `shots/`. `test/smoke.js` runs the duel balance matrix. With a server on port 8777, run `node test/play.js`.

## 3 tiny next steps
1. **Duel arena from the map:** if a unit stands next to a hazard tile, add an electric floor patch to the duel arena, so map position matters in the fight.
2. **Make duels hit harder over time:** give each fighter one dodge or parry (a short invulnerable dash). Then compare what skilled human play does to the damage numbers.
3. **Show the difference between classes:** draw a different duel portrait and an "ADVANTAGE!" flash at the start of each duel.
