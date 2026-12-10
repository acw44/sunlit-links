# Sunlit: Links (game-jam prototype)

Play: https://acw44.github.io/sunlit-links/

Midnight Wave (separate tactics demo): https://acw44.github.io/sunlit-links/midnight-wave/

A tiny top-down roguelite built from the core loop of the Sunlit GDD. One HTML file plus a sun icon, plain JavaScript + `<canvas>`, no libraries.

**Run it:** open `index.html` in a modern browser (desktop or phone). On a phone, a local or HTTPS URL works more reliably than `file://` (Add to Home Screen needs a real page URL).

## The loop
Hub -> pick 3 of 6 offered **links** -> 3 events (choose a door: Skirmish or Duel) -> after each, pick 1 of 3 new links -> Boss Gate -> win or die -> results -> hub. Shards earned in a run (event rewards, +50 boss bonus, +1 per 3 kills) are kept even if you die. Spend them in the Wardrobe on player colors (10 / 20 / 30 / 40). Shards and your selected color are saved in `localStorage`.

## Desktop controls
| Input | Action |
|---|---|
| WASD | move |
| Mouse | aim |
| Hold left click | shoot sun bolt (short range) |
| Space | dash (brief invulnerability, cooldown) |
| 1 / 2 / 3 | use active links, in the order you own them |
| Click / number keys | pick cards and doors; Enter/Space on results |

## Mobile controls (iPhone / Safari)
Touch mode turns on automatically with the first touch. Desktop controls keep working.

- **Landscape:** the game is 16:10. In portrait, a "Rotate to landscape" overlay covers the screen.
- **Move:** hold the **left half** of the screen. A virtual joystick appears under your thumb.
- **Aim & fire:** the game auto-aims at the nearest enemy and auto-fires while one is in bolt range. You do not need a right stick or a fire button.
- **Right-side buttons:** a big **DASH** button, plus one button per active link you own (Sun Shield, Solar Flare) with a cooldown sweep.
- All menus (hub, wardrobe, link picks, doors, results) are tappable. Hit targets are at least 44 CSS pixels.
- **Add to Home Screen:** in Safari, tap Share → Add to Home Screen. The icon is a gold sun (`icon.png`).
- Sound: the first lift of your finger unlocks WebAudio (required by iOS).

Safari tips: pinch-zoom, page scroll, double-tap zoom, text selection, and the long-press callout are blocked. For the most reliable fullscreen-ish play, add it to your Home Screen.

## Links (10; duplicates are excluded from offers)
Twin Bolt, Piercing Light, Rapid Fire, Sun Shield (active), Solar Flare (active), Companion, Vampiric Rays, Swift Feet, Burn, Big Bolt.

## Enemies
Chaser (rushes), Shooter (keeps range, aimed bullets), Tank (slow, tough), Duel Elite (approach -> telegraph -> charge -> bullet fan), Boss (phase 1 radial ring -> phase 2 spiral -> phase 3 ring + telegraphed charge, switching at 66% / 33% HP).

## Code map (`index.html`, search for the `====` headers)
1. CONFIG & SAVE - sizes, wardrobe `COLORS`, localStorage
2. LINKS - the `LINKS` array (add a new link here, then use `hasLink('id')` where it should take effect)
3. INPUT / AUDIO / UI - key/mouse, touch + floating joystick, WebAudio `beep` (unlocked on `touchend`), canvas resize / `devicePixelRatio`, immediate-mode `button`/`linkCard` with 44px hit targets
4. GAME STATE - `state` machine: hub | pick | door | play | reward | results
5. PLAYER - movement, shooting, dash, actives; in touch mode, auto-aim + auto-fire
6. ENEMIES & BOSS - `makeEnemy` stats, AI per type, `updateElite`, `updateBoss`
7. EVENTS / FLOW - `rewardFor`, `startEvent`, waves, `clearEvent`, `beginEnd`, `finishRun`
8. UPDATE - per-frame update + particles
9. RENDER - screens, HUD, world, on-screen touch controls
10. MAIN LOOP - fixed-step update, `fitCanvas()`, plus debug hook `window.__sunlit` (e.g. `__sunlit.setTimeScale(4)`)

## Next tiny steps to tweak
- Balance: change numbers in `makeEnemy` (hp/speed), `rewardFor` (shards/heal), player `hp` in `newPlayer`.
- New link in 5 minutes: add an entry to `LINKS`, then check `hasLink('yourid')` in `fireBolt`/`playerShoot`/`updatePlayer`.
- Allow duplicate links to stack: remove the `owned` filter in `openReward` and scale effects by count.
- Add a third enemy-free event type (e.g. "Rest": heal) in `EVENT_INFO` / `startEvent` / `renderDoor`.
- More colors: append to `COLORS`. Add a hat/trail cosmetic by extending `drawPlayer`.
- Give the boss a 4th variation: add a branch in `updateBoss` and a new phase threshold.
- Add a pause (Esc) by skipping `update` when a `paused` flag is set.
- A permanent public URL: host this folder on GitHub Pages, Cloudflare Pages, or Netlify (needs an account). A trycloudflare.com tunnel, if one is running, only lasts while the box and `cloudflared` process stay up.
