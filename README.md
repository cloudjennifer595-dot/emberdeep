# Emberdeep

[![make.fun · best-dungeon-crawler-game-20261226-1200](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![rank](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/cloudjennifer595-dot/emberdeep/rank.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![reward](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/cloudjennifer595-dot/emberdeep/reward.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200)'s "Make the best dungeon crawler game" bounty. Run: open `game/index.html` in a desktop browser, or `node main.ts` to build the entry dossier.


A tiny, original top-down dungeon crawler in **one self-contained HTML file**
(`game/index.html`, ~97 KB). No network requests, no external assets, no
libraries: every sprite is drawn with canvas shapes and every sound effect is
a WebAudio oscillator.

## Systems

- **Rarity gear**: Common/Rare/Epic/Legendary weapons, armor and charms drop
  from chests, monsters and gatekeepers with rarity light beams; stronger
  finds auto-equip, Tab opens the backpack to swap (damage, crit, armor,
  burn/freeze/lifesteal effects).
- **Gatekeeper bosses**: named bosses with intro banners; below half health
  they enrage — faster, red-hot, ring bullet patterns and charge attacks.
- **Dash & combos**: Shift dash with i-frames and a cooldown icon; chained
  kills build a hit combo counter.
- **Levels & boons**: kills grant XP; each level pauses the dungeon and
  offers a choice of 3 boons (damage, max HP, crit, speed/dash, armor,
  regeneration) so every run builds differently.
- **Shrine of Embers**: one room per floor holds a shrine — spend gold on
  healing, mystery rarity gear, or a random blessing.
- **Six monster types + elites**: slimes, skeletons, bats, brutes, hooded
  **archers** that keep their distance and loose telegraphed arrows, and
  **bombers** that rush in, light their fuse and detonate (blast ring
  shown). Random **elites** (Brutal/Swift/Gilded) glow, hit harder and
  always drop gear.
- **Room-clear rewards & hit-stop**: clearing a room pays bonus gold;
  impacts freeze a few frames, crits shake harder, kills send shockwave
  rings — combat reads loud and clear.

## How to play

Open `game/index.html` in any modern desktop browser (double-click works —
it's a plain `file://` page). The canvas is 1280×720 internally and scales to
fit the window.

| Input | Action |
|---|---|
| **WASD / Arrow keys** | Move |
| **Mouse aim + Click** (hold to keep swinging) | Attack toward cursor |
| **Space** | Attack toward facing |
| **E** | Shrine offering / open chest / use the stairs (nearest wins) |
| **1 – 3** | Choose a boon or shrine offering (or click the card) |
| **Shift** | Dash (brief invincibility) |
| **Tab / I** | Gear & backpack (1–9 to equip) |
| **Q** | Drink a potion (+45 HP) |
| **M** | Mute / unmute |
| **Esc / P** | Pause |
| **Enter / Click** | Start, restart after death, continue endless after victory |
| **R** | Restart run (from pause / death / victory screens) |

**Goal:** each floor's locked stairs are guarded by a **gatekeeper brute**
wearing an ember crown. Slay it, take the **brass key** it drops, unlock the
stairs, and descend. Clear **3 floors** to win — then keep going in endless
mode if you like. Death ends the run; Enter starts a fresh dungeon.

## What's in it

- **Procedural dungeons** — 11 rooms per floor joined by 2-wide corridors
  (with loop connections), door frames, pillars, barrels, crates, glowing
  crystals, bones, rugs in the start/boss rooms. New layout every run and
  every floor; monster HP/damage scale with depth.
- **Atmosphere** — stone floor tiles with cracks, pebbles, moss and faint
  runes; brick walls with top/front faces and drop shadows; flickering
  wall torches with radial light; a darkness layer with soft light holes
  around the player, torches, chests and stairs; warm additive glow,
  drifting embers, vignette, hurt flash and screen shake.
- **Six monster types + elites**, all hand-drawn in code with
  walk/flap/squash animation (see Systems). AI: wander until they see you
  (line-of-sight check), then chase, kite, shoot or detonate by type.
- **Combat feel** — directional sword swings with slash arcs, crits, damage
  numbers, hit-flash, knockback, death particle bursts, stamina cost.
- **Loot & progression** — gold, gems, potions and hearts drop from monsters
  and fly to you on pickup; chests give gold plus weapon upgrades
  (Rusty Blade → Ember Sword → Frostbrand → Voidreaver, each with its own
  glow) or potions; spike traps cycle up and down and hurt.
- **HUD** — heart row + HP readout, stamina bar, floor banner and live
  objective line, explored-area **minimap** (player, stairs once found/key
  held, aggro'd boss), gold/gem/kill counters, and a bottom hotbar showing
  weapon, potions, key and gems.
- **Screens** — animated title over a slow pan of the generated dungeon,
  pause, death, and victory (with endless continue).
- **Sound** — synthesized swing/hit/hurt/death/coin/potion/chest/key/stairs/
  boss-growl effects; `M` mutes. Audio starts on first input (browser rule).

## Verification done

- `node --check` on the extracted script: clean.
- A Node smoke harness (stubbed DOM/canvas) simulated real frames and input:
  title → start → movement/attacks → boss kill → key drop & pickup → chest
  open → descend floors 1→2→3 → victory → endless floor 4 → pause/resume →
  death → restart, plus a BFS check that spawn can always reach the stairs.
  **15/15 random-seed runs passed** after fixing one bug it caught (a chest
  next to the stairs used to swallow the `E` press; nearest interactable
  now wins). The v3 harness also asserts XP/boon choices, shrine purchases,
  archer arrows, bomber detonation, elite drops, room-clear rewards and
  hit-stop, plus BFS reachability of stairs and shrine on 15 seeds × 3
  floors.

## Honest limitations

- Screenshots are real renders of the game's own drawing code executed
  headlessly (node-canvas), unedited and uncomposited.
- Desktop keyboard + mouse only; no touch controls.
- No save/persistence between sessions; each load is a fresh run.
- Balance (boss HP, damage, drop rates) was sanity-tuned on paper, not
  playtested by a human. Expect it to be a bit easy or a bit spiky.
- Monsters path by steering, not real pathfinding — they can hug walls when
  chasing around corners (they only aggro with line-of-sight, which keeps
  this mostly invisible).
- Single difficulty, no settings menu, no gamepad.

