# Untangle the Nexus — Playtest BOT report

BOT version 1.0 · game 0.99.21 · 46 findings · updated 2026-11-29T03:52:57.877Z

Each finding: what happened, with numbers; the BOT does not judge whether it is acceptable. "BOT Issue #N" jumps put you
in the BOT's world at that moment (Creator Console → Jump to a game stage).

## Confirmed game bug (1)

### #46 — the Supply Port cannot be powered (Goal 13 cannot be finished)

- **When:** 2026-11-29T03:52:57.872Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 12 of 13 goals done · 122 buildings · research: power-1, production-1, automation-1, supply-port
- **Story objective:** Goal 13: Help the Ship (step "Power the supply port")
- **What happened:** After the crew attached the Supply Port module, the last step of the last story goal asks for power at the port. A Power Pole powers what lies within 3 tiles of it, but every tile within 3 tiles of the port refuses a pole.
- **Expected:** Somewhere a Power Pole can stand within reach of the Supply Port, so the step can be done.
- **Actual:** Of the 100 tiles within a pole's reach of the port, 57 say "Keep this ground clear: the crew needs it to repair the ship" and 43 say "Too close to the ship: the ground here is rocky". None takes a pole.
- **Resources and quantities:** A working power line already reached the ship's door (Goal 10 done); 22 poles from a Wind Turbine in a Cloud Seeder's wind.
- **Waiting times / durations:** The BOT tried for 33 minutes (and kept the wind going) before stopping.
- **Actions leading up to it:** 
  1. 03:21:04 gather 1 copper-ore
  2. 03:23:06 gather 5 coal
  3. 03:23:33 refused: {"t":"gather","x":-79,"y":41} (Move your engineer closer to gather) — gather coal
  4. 03:25:36 gather 10 coal
  5. 03:32:28 no wind right now: reloading the Cloud Seeder
  6. 03:33:11 gather 2 iron-ore
  7. 03:36:00 gather 1 copper-ore
  8. 03:38:31 gather 20 vexium
  9. 03:43:35 gather 4 coal
  10. 03:45:41 gather 1 copper-ore
  11. 03:48:04 gather 2 wood
  12. 03:50:20 no spot for the next Power Pole toward the supply port
- **To reproduce:** 
  1. Jump to "BOT Issue #46" (or play to Goal 13 and deliver the Supply Port module).
  2. Pick up a Power Pole and move its placement preview around the Supply Port on the ship's left wing.
  3. Every spot within 3 tiles of the port shows red with one of the two messages above.
- **Other approaches tried:** 
  1. Poles on every side of the port (none placeable).
  2. Checked 3 brand-new worlds (seeds alpha, beta, gamma): the same 0 tiles in each, so it is not this world only.
- **Stopped progress:** yes
- **Possible cause (read-only look at the code, after the fact):** Found afterwards by reading the code (not used in play): the rocky band of version 0.59 keeps all ground within 5 tiles of the ship (the port included) clear of buildings, while a pole only powers 3 tiles around it, and the port is not otherwise linked to the grid. Only the path out from the door was left clear. Every world is affected since 0.59/0.60.
- **Jump in:** BOT Issue #46 for the Supply Port cannot be powered (Goal 13 cannot be finished)

![#46](shots/issue-44.png)

## Potential game bug (0)

None so far.

## Gameplay bottleneck / balance observation (23)

### #2 — Goal 1 (Make Your First Iron) took 1.4 min

- **When:** 2026-11-28T19:47:20.827Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 1 of 13 goals done · 78 buildings · research: none
- **Story objective:** Goal 2: Automate Iron Extraction
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 1 coal, 1 chest, 1 iron-ore, 1 iron-plate
- **Waiting times / durations:** total 1.4 min · walking: 0.8 min · gathering stone by hand: 0.4 min · waiting for stone-furnace: 0.3 min · exploring: 0.2 min · gathering iron-ore by hand: 0.1 min · gathering coal by hand: 0.1 min · hand crafting: 0.1 min
- **Actions leading up to it:** 
  1. 19:46:02 gather 6 stone
  2. 19:46:02 exploring toward patch -9,1 (no stone known nearby)
  3. 19:46:47 gather 3 coal
  4. 19:46:53 gather 2 iron-ore
- **Stopped progress:** no
- **Jump in:** BOT Issue #2 for Goal 1 (Make Your First Iron) took 1.4 min

![#2](shots/issue-2.png)

### #3 — Goal 2 (Automate Iron Extraction) took 4.3 min

- **When:** 2026-11-28T19:51:42.002Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 2 of 13 goals done · 81 buildings · research: none
- **Story objective:** Goal 3: Smelt Iron, Stone and Copper
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 1 coal
- **Waiting times / durations:** total 4.3 min · waiting for automation: 2.2 min · walking: 1.2 min · gathering stone by hand: 0.6 min · waiting for stone-furnace: 0.6 min · gathering coal by hand: 0.4 min · hand crafting: 0.2 min · gathering iron-ore by hand: 0.1 min
- **Actions leading up to it:** 
  1. 19:46:02 gather 6 stone
  2. 19:46:02 exploring toward patch -9,1 (no stone known nearby)
  3. 19:46:47 gather 3 coal
  4. 19:46:53 gather 2 iron-ore
  5. 19:47:21 gather 6 stone
  6. 19:47:47 gather 1 iron-ore
  7. 19:48:31 gather 4 coal
  8. 19:49:39 gather 6 stone
  9. 19:50:08 gather 5 coal
  10. 19:51:25 gather 5 coal
- **Stopped progress:** no
- **Jump in:** BOT Issue #3 for Goal 2 (Automate Iron Extraction) took 4.3 min

![#3](shots/issue-3.png)

### #11 — Goal 3 (Smelt Iron, Stone and Copper) took 5.7 min

- **When:** 2026-11-28T20:16:41.697Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 3 of 13 goals done · 84 buildings · research: none
- **Story objective:** Goal 4: The Ship Needs Power
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 12 iron-ore
- **Waiting times / durations:** total 5.7 min · waiting for automation: 3.1 min · walking: 1.5 min · gathering coal by hand: 1.1 min · waiting for stone-furnace: 0.7 min · hand crafting: 0.1 min · gathering iron-ore by hand: 0.0 min
- **Actions leading up to it:** 
  1. 20:11:05 gather 2 iron-ore
  2. 20:12:03 gather 5 coal
  3. 20:13:26 gather 4 coal
  4. 20:14:55 gather 5 coal
  5. 20:15:08 refused: {"t":"gather","x":-78,"y":42} (refused) — gather coal
  6. 20:15:09 refused: {"t":"gather","x":-77,"y":42} (refused) — gather coal
  7. 20:15:09 refused: {"t":"gather","x":-79,"y":41} (refused) — gather coal
  8. 20:15:10 refused: {"t":"gather","x":-78,"y":41} (refused) — gather coal
  9. 20:15:10 refused: {"t":"gather","x":-77,"y":41} (refused) — gather coal
  10. 20:15:35 refused: {"t":"gatherStop"} (refused) — done gathering
- **Stopped progress:** no
- **Jump in:** BOT Issue #11 for Goal 3 (Smelt Iron, Stone and Copper) took 5.7 min

![#11](shots/issue-11.png)

### #12 — Goal 4 (The Ship Needs Power) took 14.2 min

- **When:** 2026-11-28T20:30:52.131Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 4 of 13 goals done · 86 buildings · research: none
- **Story objective:** Goal 5: Research Power Level 1
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 5 wire, 2 iron-plate, 1 coal
- **Waiting times / durations:** total 14.2 min · waiting for stone-furnace: 12.1 min · waiting for assembler: 9.6 min · walking: 4.7 min · gathering stone by hand: 1.2 min · gathering coal by hand: 1.0 min · gathering copper-ore by hand: 0.9 min · gathering iron-ore by hand: 0.3 min · hand crafting: 0.1 min
- **Actions leading up to it:** 
  1. 20:18:50 gather 5 coal
  2. 20:20:18 gather 8 stone
  3. 20:22:01 gather 4 coal
  4. 20:22:08 gather 5 iron-ore
  5. 20:23:05 gather 1 copper-ore
  6. 20:23:19 gather 5 coal
  7. 20:25:02 gather 2 iron-ore
  8. 20:25:46 gather 10 iron-ore
  9. 20:27:28 gather 5 copper-ore
  10. 20:28:43 gather 8 stone
  11. 20:29:18 gather 5 coal
  12. 20:30:44 gather 5 coal
- **Stopped progress:** no
- **Jump in:** BOT Issue #12 for Goal 4 (The Ship Needs Power) took 14.2 min

![#12](shots/issue-12.png)

### #13 — "Research Power Level 1" did not move for 22.6 min

- **When:** 2026-11-28T20:53:28.223Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 4 of 13 goals done · 86 buildings · research: none
- **Story objective:** Goal 5: Research Power Level 1
- **What happened:** The BOT worked on this goal step for 22.6 min without its counter moving (0 of 1).
- **Resources and quantities:** 1 coal, 5 wire, 111 silica, 55 vexium, 2 iron-plate
- **Waiting times / durations:** waiting for assembler: 18.7 min · walking: 7.6 min · gathering vexium by hand: 6.6 min · gathering silica by hand: 4.4 min · exploring: 3.7 min
- **Actions leading up to it:** 
  1. 20:31:46 exploring toward patch -13,6 (no vexium known nearby)
  2. 20:32:02 exploring toward patch -13,1 (no vexium known nearby)
  3. 20:32:18 exploring toward patch -13,-2 (no vexium known nearby)
  4. 20:32:40 exploring toward patch -13,-5 (no vexium known nearby)
  5. 20:32:59 exploring toward patch -13,-8 (no vexium known nearby)
  6. 20:33:13 exploring toward patch -18,-6 (no vexium known nearby)
  7. 20:33:28 exploring toward patch -18,-1 (no vexium known nearby)
  8. 20:33:47 exploring toward patch -18,2 (no vexium known nearby)
  9. 20:34:29 gather 200 silica
  10. 20:34:29 exploring toward patch -17,6 (no silica known nearby)
  11. 20:38:53 gather 90 vexium
  12. 20:38:53 exploring toward patch -8,-5 (no vexium known nearby)
- **Stopped progress:** yes
- **Jump in:** BOT Issue #13 for "Research Power Level 1" did not move for 22.6 min

![#13](shots/issue-13.png)

### #14 — Goal 5 (Research Power Level 1) took 39.8 min

- **When:** 2026-11-28T21:10:40.635Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 5 of 13 goals done · 86 buildings · research: power-1
- **Story objective:** Goal 6: Gears and the Water Wheel
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 5 wire, 70 silica, 2 iron-plate, 35 vexium, 3 tech-potion
- **Waiting times / durations:** total 39.8 min · waiting for assembler: 34.4 min · walking: 12.4 min · gathering vexium by hand: 9.6 min · gathering silica by hand: 6.3 min · exploring: 4.7 min · gathering coal by hand: 0.3 min
- **Actions leading up to it:** 
  1. 20:33:13 exploring toward patch -18,-6 (no vexium known nearby)
  2. 20:33:28 exploring toward patch -18,-1 (no vexium known nearby)
  3. 20:33:47 exploring toward patch -18,2 (no vexium known nearby)
  4. 20:34:29 gather 200 silica
  5. 20:34:29 exploring toward patch -17,6 (no silica known nearby)
  6. 20:38:53 gather 90 vexium
  7. 20:38:53 exploring toward patch -8,-5 (no vexium known nearby)
  8. 20:55:57 gather 4 coal
  9. 21:00:20 gather 5 coal
  10. 21:01:40 gather 99 silica
  11. 21:03:38 gather 50 vexium
  12. 21:03:38 exploring toward patch -9,-8 (no vexium known nearby)
- **Stopped progress:** no
- **Jump in:** BOT Issue #14 for Goal 5 (Research Power Level 1) took 39.8 min

![#14](shots/issue-14.png)

### #15 — Goal 6 (Gears and the Water Wheel) took 5.6 min

- **When:** 2026-11-28T21:19:18.707Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 2 gear, 11 wire, 70 silica, 35 vexium, 3 tech-potion, 1 wood, 1 iron-plate
- **Waiting times / durations:** total 5.6 min · waiting for assembler: 6.5 min · walking: 4.2 min · waiting for stone-furnace: 1.9 min · gathering coal by hand: 0.8 min · gathering copper-ore by hand: 0.5 min · gathering wood by hand: 0.2 min · gathering iron-ore by hand: 0.1 min
- **Actions leading up to it:** 
  1. 21:13:45 gather 15 wood
  2. 21:14:00 gather 1 iron-ore
  3. 21:14:50 gather 1 copper-ore
  4. 21:17:36 gather 5 coal
- **Stopped progress:** no
- **Jump in:** BOT Issue #15 for Goal 6 (Gears and the Water Wheel) took 5.6 min

![#15](shots/issue-15.png)

### #19 — Nearest silica field the BOT knows is 102 tiles from the ship

- **When:** 2026-11-28T21:43:11.912Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** The first time it needed silica in this run, the nearest silica its map showed was at -106,12, 102 tiles from the ship's door (0 min into the run).
- **Actual:** 102 tiles
- **Actions leading up to it:** 
  1. 21:43:11 gather 7 silica
- **Stopped progress:** no
- **Jump in:** BOT Issue #19 for Nearest silica field the BOT knows is 102 tiles from the ship

![#19](shots/issue-19.png)

### #20 — Nearest vexium field the BOT knows is 251 tiles from the ship

- **When:** 2026-11-28T21:43:18.753Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** The first time it needed vexium in this run, the nearest vexium its map showed was at -252,40, 251 tiles from the ship's door (0 min into the run).
- **Actual:** 251 tiles
- **Actions leading up to it:** 
  1. 21:43:11 gather 7 silica
  2. 21:43:17 gather 15 vexium
- **Stopped progress:** no
- **Jump in:** BOT Issue #20 for Nearest vexium field the BOT knows is 251 tiles from the ship

![#20](shots/issue-20.png)

### #21 — Nearest coal field the BOT knows is 84 tiles from the ship

- **When:** 2026-11-28T21:51:15.441Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** The first time it needed coal in this run, the nearest coal its map showed was at -79,40, 84 tiles from the ship's door (8 min into the run).
- **Actual:** 84 tiles
- **Actions leading up to it:** 
  1. 21:43:11 gather 7 silica
  2. 21:43:17 gather 15 vexium
  3. 21:48:27 gather 30 silica
  4. 21:49:31 gather 15 vexium
  5. 21:51:15 gather 5 coal
- **Stopped progress:** no
- **Jump in:** BOT Issue #21 for Nearest coal field the BOT knows is 84 tiles from the ship

![#21](shots/issue-21.png)

### #23 — Nearest iron-ore field the BOT knows is 95 tiles from the ship

- **When:** 2026-11-28T22:08:12.803Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1, production-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** The first time it needed iron-ore in this run, the nearest iron-ore its map showed was at -92,37, 95 tiles from the ship's door (25 min into the run).
- **Actual:** 95 tiles
- **Actions leading up to it:** 
  1. 22:01:31 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  2. 22:01:31 no machine I can build makes vexium-cell
  3. 22:01:33 refused: {"t":"phase","beast":33} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  4. 22:01:33 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  5. 22:01:33 no machine I can build makes vexium-cell
  6. 22:01:34 refused: {"t":"phase","beast":33} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  7. 22:01:35 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  8. 22:01:36 gather 30 silica
  9. 22:02:32 gather 15 vexium
  10. 22:08:11 refused: {"t":"phase","beast":33} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  11. 22:08:12 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  12. 22:08:12 gather 7 iron-ore
- **Stopped progress:** no
- **Jump in:** BOT Issue #23 for Nearest iron-ore field the BOT knows is 95 tiles from the ship

![#23](shots/issue-23.png)

### #24 — Nearest stone field the BOT knows is 123 tiles from the ship

- **When:** 2026-11-28T22:12:34.616Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1, production-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** The first time it needed stone in this run, the nearest stone its map showed was at -124,31, 123 tiles from the ship's door (29 min into the run).
- **Actual:** 123 tiles
- **Actions leading up to it:** 
  1. 22:01:33 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  2. 22:01:33 no machine I can build makes vexium-cell
  3. 22:01:34 refused: {"t":"phase","beast":33} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  4. 22:01:35 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  5. 22:01:36 gather 30 silica
  6. 22:02:32 gather 15 vexium
  7. 22:08:11 refused: {"t":"phase","beast":33} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  8. 22:08:12 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  9. 22:08:12 gather 7 iron-ore
  10. 22:10:14 gather 5 iron-ore
  11. 22:10:49 gather 5 coal
  12. 22:12:34 gather 6 stone
- **Stopped progress:** no
- **Jump in:** BOT Issue #24 for Nearest stone field the BOT knows is 123 tiles from the ship

![#24](shots/issue-24.png)

### #25 — Goal 7 (Production Level 1: the Smelter) took 36.8 min

- **When:** 2026-11-28T22:19:56.842Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 7 of 13 goals done · 89 buildings · research: power-1, production-1
- **Story objective:** Goal 8: The Brew Boiler and Storm Potion
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 2 gear, 11 wire, 1 wood, 40 silica, 12 vexium, 1 iron-ore, 4 tech-potion, 4 vexium-cell
- **Waiting times / durations:** total 36.8 min · waiting for assembler: 24.5 min · walking: 20.9 min · waiting for stone-furnace: 9.7 min · gathering vexium by hand: 7.3 min · gathering coal by hand: 3.7 min · gathering silica by hand: 3.5 min · gathering stone by hand: 2.3 min · waiting for smelter: 0.8 min · gathering iron-ore by hand: 0.7 min · hand crafting: 0.2 min
- **Actions leading up to it:** 
  1. 22:01:36 gather 30 silica
  2. 22:02:32 gather 15 vexium
  3. 22:08:11 refused: {"t":"phase","beast":33} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  4. 22:08:12 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  5. 22:08:12 gather 7 iron-ore
  6. 22:10:14 gather 5 iron-ore
  7. 22:10:49 gather 5 coal
  8. 22:12:34 gather 6 stone
  9. 22:14:12 gather 11 stone
  10. 22:14:37 gather 5 coal
  11. 22:17:23 gather 2 stone
  12. 22:18:15 gather 5 coal
- **Stopped progress:** no
- **Jump in:** BOT Issue #25 for Goal 7 (Production Level 1: the Smelter) took 36.8 min

![#25](shots/issue-25.png)

### #26 — Nearest copper-ore field the BOT knows is 103 tiles from the ship

- **When:** 2026-11-28T22:26:23.204Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 7 of 13 goals done · 89 buildings · research: power-1, production-1
- **Story objective:** Goal 8: The Brew Boiler and Storm Potion
- **What happened:** The first time it needed copper-ore in this run, the nearest copper-ore its map showed was at -94,52, 103 tiles from the ship's door (43 min into the run).
- **Actual:** 103 tiles
- **Actions leading up to it:** 
  1. 22:12:34 gather 6 stone
  2. 22:14:12 gather 11 stone
  3. 22:14:37 gather 5 coal
  4. 22:17:23 gather 2 stone
  5. 22:18:15 gather 5 coal
  6. 22:19:59 gather 3 iron-ore
  7. 22:20:42 gather 5 coal
  8. 22:22:07 gather 11 iron-ore
  9. 22:22:22 gather 5 coal
  10. 22:25:05 gather 3 iron-ore
  11. 22:25:24 gather 4 coal
  12. 22:26:23 gather 8 copper-ore
- **Stopped progress:** no
- **Jump in:** BOT Issue #26 for Nearest copper-ore field the BOT knows is 103 tiles from the ship

![#26](shots/issue-26.png)

### #29 — Goal 8 (The Brew Boiler and Storm Potion) took 5.1 min

- **When:** 2026-11-28T23:02:04.231Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 8 of 13 goals done · 91 buildings · research: power-1, production-1
- **Story objective:** Goal 9: Make Wind: the Cloud Seeder
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 6 gear, 9 wire, 1 wood, 16 silica, 12 vexium, 5 iron-plate, 4 vexium-cell, 3 glass-panel, 1 storm-potion
- **Waiting times / durations:** total 5.1 min · waiting for brew-boiler: 5.1 min · walking: 3.1 min · waiting for assembler: 2.6 min · waiting for smelter: 2.2 min · gathering coal by hand: 0.8 min · gathering copper-ore by hand: 0.6 min
- **Actions leading up to it:** 
  1. 22:58:05 gather 1 copper-ore
  2. 22:59:27 gather 10 coal
  3. 23:01:12 refused: {"t":"insert","id":96,"item":"glass-panel","n":3} (Brew Boiler cannot take Glass Panel right now) — feed brew-boiler
  4. 23:01:12 refused: {"t":"insert","id":96,"item":"gear","n":2} (Brew Boiler cannot take Gear right now) — feed brew-boiler
- **Stopped progress:** no
- **Jump in:** BOT Issue #29 for Goal 8 (The Brew Boiler and Storm Potion) took 5.1 min

![#29](shots/issue-29.png)

### #31 — Goal 9 (Make Wind: the Cloud Seeder) took 27.9 min

- **When:** 2026-11-28T23:53:21.101Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 9 of 13 goals done · 93 buildings · research: power-1, production-1
- **Story objective:** Goal 10: Power to the Ship
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 1 gear, 9 wire, 1 wood, 3 glass-panel, 1 stone
- **Waiting times / durations:** total 27.9 min · waiting for assembler: 18.5 min · waiting for smelter: 17.0 min · walking: 12.4 min · waiting for the Cloud Seeder: 6.1 min · gathering coal by hand: 2.9 min · gathering copper-ore by hand: 1.9 min · gathering vexium by hand: 1.4 min · gathering stone by hand: 0.7 min · gathering iron-ore by hand: 0.3 min · hand crafting: 0.1 min
- **Actions leading up to it:** 
  1. 23:26:56 gather 1 iron-ore
  2. 23:28:23 gather 1 iron-ore
  3. 23:28:37 gather 11 iron-ore
  4. 23:30:25 gather 8 copper-ore
  5. 23:31:13 gather 4 coal
  6. 23:33:05 gather 8 stone
  7. 23:34:39 gather 1 copper-ore
  8. 23:36:11 gather 5 coal
  9. 23:37:02 refused: {"t":"insert","id":95,"item":"iron-plate","n":1} (Fabricator 1 cannot take Iron Plate right now) — feed assembler
  10. 23:38:25 gather 1 copper-ore
  11. 23:41:05 gather 12 vexium
  12. 23:42:30 gather 5 coal
- **Stopped progress:** no
- **Jump in:** BOT Issue #31 for Goal 9 (Make Wind: the Cloud Seeder) took 27.9 min

![#31](shots/issue-31.png)

### #32 — Nearest wood field the BOT knows is 143 tiles from the ship

- **When:** 2026-11-29T00:00:33.177Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 9 of 13 goals done · 94 buildings · research: power-1, production-1
- **Story objective:** Goal 10: Power to the Ship
- **What happened:** The first time it needed wood in this run, the nearest wood its map showed was at -130,69, 143 tiles from the ship's door (35 min into the run).
- **Actual:** 143 tiles
- **Actions leading up to it:** 
  1. 23:31:13 gather 4 coal
  2. 23:33:05 gather 8 stone
  3. 23:34:39 gather 1 copper-ore
  4. 23:36:11 gather 5 coal
  5. 23:37:02 refused: {"t":"insert","id":95,"item":"iron-plate","n":1} (Fabricator 1 cannot take Iron Plate right now) — feed assembler
  6. 23:38:25 gather 1 copper-ore
  7. 23:41:05 gather 12 vexium
  8. 23:42:30 gather 5 coal
  9. 23:53:25 gather 10 iron-ore
  10. 23:56:56 gather 1 iron-ore
  11. 23:57:10 gather 5 copper-ore
  12. 00:00:33 gather 1 wood
- **Stopped progress:** no
- **Jump in:** BOT Issue #32 for Nearest wood field the BOT knows is 143 tiles from the ship

![#32](shots/issue-32.png)

### #33 — "Get a working Power Pole next to the ship" did not move for 23.1 min

- **When:** 2026-11-29T00:25:04.875Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 9 of 13 goals done · 116 buildings · research: power-1, production-1
- **Story objective:** Goal 10: Power to the Ship
- **What happened:** The BOT worked on this goal step for 23.1 min without its counter moving (0 of 1).
- **Resources and quantities:** 1 gear, 9 wire, 1 stone, 3 glass-panel, 1 coal, 2 wood
- **Waiting times / durations:** walking: 24.4 min · waiting for smelter: 19.8 min · gathering copper-ore by hand: 4.6 min · gathering iron-ore by hand: 0.9 min · gathering wood by hand: 0.6 min · hand crafting: 0.5 min · gathering coal by hand: 0.1 min
- **Actions leading up to it:** 
  1. 00:05:10 gather 1 copper-ore
  2. 00:06:56 gather 1 copper-ore
  3. 00:08:30 gather 2 wood
  4. 00:09:42 gather 1 copper-ore
  5. 00:11:23 gather 2 wood
  6. 00:11:27 gather 5 coal
  7. 00:13:08 gather 1 copper-ore
  8. 00:15:35 gather 2 wood
  9. 00:15:37 gather 1 copper-ore
  10. 00:18:14 gather 1 copper-ore
  11. 00:21:17 gather 2 wood
  12. 00:21:20 gather 1 copper-ore
- **Stopped progress:** yes
- **Jump in:** BOT Issue #33 for "Get a working Power Pole next to the ship" did not move for 23.1 min

![#33](shots/issue-33.png)

### #36 — Goal 10 (Power to the Ship) took 44.5 min

- **When:** 2026-11-29T01:10:32.345Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 10 of 13 goals done · 116 buildings · research: power-1, production-1
- **Story objective:** Goal 11: Repair the Ship's Habitat
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 1 gear, 1 wire, 2 wood, 1 stone
- **Waiting times / durations:** total 44.5 min · walking: 30.2 min · waiting for assembler: 17.9 min · waiting for brew-boiler: 16.0 min · waiting for smelter: 10.6 min · gathering coal by hand: 6.4 min · gathering vexium by hand: 5.5 min · gathering silica by hand: 5.2 min · waiting for stone-furnace: 3.0 min · gathering copper-ore by hand: 0.4 min · gathering iron-ore by hand: 0.1 min · waiting for the Cloud Seeder: 0.1 min
- **Actions leading up to it:** 
  1. 00:39:27 gather 5 coal
  2. 00:40:03 refused: {"t":"insert","id":95,"item":"iron-plate","n":2} (Fabricator 1 cannot take Iron Plate right now) — feed assembler
  3. 00:40:16 gather 9 coal
  4. 00:43:10 gather 4 coal
  5. 00:45:41 no wind right now: reloading the Cloud Seeder
  6. 00:45:42 gather 10 silica
  7. 00:48:27 gather 5 vexium
  8. 00:51:50 gather 9 coal
  9. 00:57:27 gather 1 copper-ore
  10. 01:00:10 gather 20 vexium
  11. 01:01:50 gather 5 coal
  12. 01:07:57 gather 5 coal
- **Stopped progress:** no
- **Jump in:** BOT Issue #36 for Goal 10 (Power to the Ship) took 44.5 min

![#36](shots/issue-36.png)

### #38 — Goal 11 (Repair the Ship's Habitat) took 14.1 min

- **When:** 2026-11-29T01:47:32.275Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 11 of 13 goals done · 116 buildings · research: power-1, production-1
- **Story objective:** Goal 12: Automation Level 1
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 1 coal, 1 gear, 1 wire, 2 wood, 1 stone, 1 iron-ore, 6 iron-plate, 1 silica, 1 copper-ore
- **Waiting times / durations:** total 14.1 min · waiting for assembler: 13.5 min · walking: 9.5 min · waiting for smelter: 3.8 min · gathering copper-ore by hand: 1.6 min · gathering silica by hand: 0.6 min · waiting for stone-furnace: 0.3 min
- **Actions leading up to it:** 
  1. 01:33:58 gather 4 silica
  2. 01:37:59 gather 2 copper-ore
  3. 01:39:31 gather 3 silica
  4. 01:43:52 gather 1 copper-ore
  5. 01:44:33 refused: {"t":"gather","x":-95,"y":52} (Move your engineer closer to gather) — gather copper-ore
  6. 01:45:17 gather 3 silica
- **Stopped progress:** no
- **Jump in:** BOT Issue #38 for Goal 11 (Repair the Ship's Habitat) took 14.1 min

![#38](shots/issue-38.png)

### #41 — Goal 12 (Automation Level 1) took 23.6 min

- **When:** 2026-11-29T02:23:01.445Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 12 of 13 goals done · 119 buildings · research: power-1, production-1, automation-1
- **Story objective:** Goal 13: Help the Ship
- **What happened:** Real time from the start of this goal to its end for the BOT (which walks and gathers like a player, without hurrying or idling).
- **Resources and quantities:** 1 gear, 1 wire, 2 wood, 1 stone, 1 iron-ore, 1 copper-ore, 2 iron-plate, 71 silica, 35 vexium, 3 tech-potion, 1 belt
- **Waiting times / durations:** total 23.6 min · waiting for assembler: 18.9 min · walking: 8.2 min · gathering vexium by hand: 5.0 min · gathering silica by hand: 3.5 min · gathering coal by hand: 0.9 min · hand crafting: 0.1 min
- **Actions leading up to it:** 
  1. 02:01:25 gather 100 silica
  2. 02:03:12 gather 50 vexium
  3. 02:09:09 gather 4 coal
  4. 02:14:56 gather 99 silica
  5. 02:16:38 gather 50 vexium
- **Stopped progress:** no
- **Jump in:** BOT Issue #41 for Goal 12 (Automation Level 1) took 23.6 min

![#41](shots/issue-41.png)

### #42 — "Research Advanced Ship Repairs" did not move for 24.1 min

- **When:** 2026-11-29T02:50:10.618Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 12 of 13 goals done · 119 buildings · research: power-1, production-1, automation-1
- **Story objective:** Goal 13: Help the Ship
- **What happened:** The BOT worked on this goal step for 24.1 min without its counter moving (0 of 1).
- **Resources and quantities:** 1 belt, 1 gear, 1 wire, 2 wood, 1 stone, 70 silica, 1 iron-ore, 1 copper-ore, 2 iron-plate, 35 vexium, 3 tech-potion
- **Waiting times / durations:** waiting for assembler: 22.2 min · walking: 8.3 min · gathering vexium by hand: 5.0 min · gathering silica by hand: 3.8 min · gathering coal by hand: 1.1 min
- **Actions leading up to it:** 
  1. 02:01:25 gather 100 silica
  2. 02:03:12 gather 50 vexium
  3. 02:09:09 gather 4 coal
  4. 02:14:56 gather 99 silica
  5. 02:16:38 gather 50 vexium
  6. 02:23:04 gather 5 coal
  7. 02:23:55 gather 5 coal
  8. 02:29:11 gather 99 silica
  9. 02:30:59 gather 50 vexium
  10. 02:41:55 gather 4 coal
  11. 02:42:21 gather 99 silica
  12. 02:44:19 gather 50 vexium
- **Stopped progress:** yes
- **Jump in:** BOT Issue #42 for "Research Advanced Ship Repairs" did not move for 24.1 min

![#42](shots/issue-42.png)

### #44 — "Power the supply port" did not move for 33.3 min

- **When:** 2026-11-29T03:50:20.744Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 12 of 13 goals done · 122 buildings · research: power-1, production-1, automation-1, supply-port
- **Story objective:** Goal 13: Help the Ship
- **What happened:** The BOT worked on this goal step for 33.3 min without its counter moving (0 of 1).
- **Resources and quantities:** 1 belt, 3 gear, 4 wire, 15 stone, 1 tech-potion, 3 glass-panel, 1 coal, 2 wood, 1 power-pole
- **Waiting times / durations:** walking: 29.9 min · waiting for assembler: 18.4 min · waiting for smelter: 16.0 min · waiting for brew-boiler: 12.4 min · gathering coal by hand: 3.8 min · gathering vexium by hand: 3.6 min · gathering silica by hand: 3.3 min · gathering copper-ore by hand: 1.7 min · gathering iron-ore by hand: 1.0 min · hand crafting: 0.1 min · waiting for the Cloud Seeder: 0.1 min · gathering wood by hand: 0.0 min
- **Actions leading up to it:** 
  1. 03:21:04 gather 1 copper-ore
  2. 03:23:06 gather 5 coal
  3. 03:23:33 refused: {"t":"gather","x":-79,"y":41} (Move your engineer closer to gather) — gather coal
  4. 03:25:36 gather 10 coal
  5. 03:32:28 no wind right now: reloading the Cloud Seeder
  6. 03:33:11 gather 2 iron-ore
  7. 03:36:00 gather 1 copper-ore
  8. 03:38:31 gather 20 vexium
  9. 03:43:35 gather 4 coal
  10. 03:45:41 gather 1 copper-ore
  11. 03:48:04 gather 2 wood
  12. 03:50:20 no spot for the next Power Pole toward the supply port
- **Stopped progress:** yes
- **Jump in:** BOT Issue #44 for "Power the supply port" did not move for 33.3 min

![#44](shots/issue-44.png)

## Visual, audio or interface issue (0)

None so far.

## Technical or performance issue (2)

### #1 — Slow drawing: 15 frames a second with 77 buildings

- **When:** 2026-11-28T19:46:01.648Z (seen 36 times, last 2026-11-29T00:00:32.476Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 0 of 13 goals done · 77 buildings · research: none
- **Story objective:** Goal 1: Make Your First Iron
- **What happened:** The game drew 15 frames a second (measured for 2 s in the BOT's headless browser, which is slower than a normal one) with 77 buildings placed.
- **Actual:** 15 fps
- **Stopped progress:** no
- **Jump in:** BOT Issue #1 for Slow drawing: 15 frames a second with 77 buildings

![#1](shots/issue-1.png)

### #34 — Slow drawing: 9 frames a second with 116 buildings

- **When:** 2026-11-29T00:25:07.678Z (seen 23 times, last 2026-11-29T03:50:23.726Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 9 of 13 goals done · 116 buildings · research: power-1, production-1
- **Story objective:** Goal 10: Power to the Ship
- **What happened:** The game drew 9 frames a second (measured for 2 s in the BOT's headless browser, which is slower than a normal one) with 116 buildings placed.
- **Actual:** 9 fps
- **Actions leading up to it:** 
  1. 00:05:10 gather 1 copper-ore
  2. 00:06:56 gather 1 copper-ore
  3. 00:08:30 gather 2 wood
  4. 00:09:42 gather 1 copper-ore
  5. 00:11:23 gather 2 wood
  6. 00:11:27 gather 5 coal
  7. 00:13:08 gather 1 copper-ore
  8. 00:15:35 gather 2 wood
  9. 00:15:37 gather 1 copper-ore
  10. 00:18:14 gather 1 copper-ore
  11. 00:21:17 gather 2 wood
  12. 00:21:20 gather 1 copper-ore
- **Stopped progress:** no
- **Jump in:** BOT Issue #34 for Slow drawing: 9 frames a second with 116 buildings

![#34](shots/issue-34.png)

## BOT error or limitation (not a game problem) (20)

### #4 — The game keeps refusing "insert": Stone Furnace cannot take Stone right now

- **When:** 2026-11-28T19:53:58.014Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 2 of 13 goals done · 81 buildings · research: none
- **Story objective:** Goal 3: Smelt Iron, Stone and Copper
- **What happened:** The BOT tried "feed stone-furnace" and the game refused it 3 times with the message "Stone Furnace cannot take Stone right now". Most often this is the BOT asking for something the game rightly does not allow; it is listed so the message can be checked.
- **Actual:** Refused: {"t":"insert","id":85,"item":"stone","n":4} — "Stone Furnace cannot take Stone right now"
- **Actions leading up to it:** 
  1. 19:47:21 gather 6 stone
  2. 19:47:47 gather 1 iron-ore
  3. 19:48:31 gather 4 coal
  4. 19:49:39 gather 6 stone
  5. 19:50:08 gather 5 coal
  6. 19:51:25 gather 5 coal
  7. 19:51:43 gather 4 wood
  8. 19:51:45 gather 4 stone
  9. 19:52:04 gather 4 coal
  10. 19:52:29 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  11. 19:53:13 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  12. 19:53:58 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
- **Stopped progress:** no
- **Jump in:** BOT Issue #4 for The game keeps refusing "insert": Stone Furnace cannot take Stone right now

![#4](shots/issue-4.png)

### #5 — The BOT could not make progress on "Smelt stone blocks in a furnace"

- **When:** 2026-11-28T19:54:41.580Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 2 of 13 goals done · 81 buildings · research: none
- **Story objective:** Goal 3: Smelt Iron, Stone and Copper
- **What happened:** Three tries at "Smelt stone blocks in a furnace" left it at 0 of 2. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 1 coal, 4 wood, 4 stone
- **Waiting times / durations:** waiting for stone-furnace: 2.9 min · walking: 0.6 min · gathering coal by hand: 0.4 min · gathering stone by hand: 0.3 min · gathering wood by hand: 0.0 min
- **Actions leading up to it:** 
  1. 19:47:21 gather 6 stone
  2. 19:47:47 gather 1 iron-ore
  3. 19:48:31 gather 4 coal
  4. 19:49:39 gather 6 stone
  5. 19:50:08 gather 5 coal
  6. 19:51:25 gather 5 coal
  7. 19:51:43 gather 4 wood
  8. 19:51:45 gather 4 stone
  9. 19:52:04 gather 4 coal
  10. 19:52:29 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  11. 19:53:13 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  12. 19:53:58 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
- **Stopped progress:** yes
- **Jump in:** BOT Issue #5 for The BOT could not make progress on "Smelt stone blocks in a furnace"

![#5](shots/issue-5.png)

### #6 — The game keeps refusing "insert": Stone Furnace cannot take Iron Ore right now

- **When:** 2026-11-28T19:57:45.913Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 2 of 13 goals done · 81 buildings · research: none
- **Story objective:** Goal 3: Smelt Iron, Stone and Copper
- **What happened:** The BOT tried "feed stone-furnace" and the game refused it 3 times with the message "Stone Furnace cannot take Iron Ore right now". Most often this is the BOT asking for something the game rightly does not allow; it is listed so the message can be checked.
- **Actual:** Refused: {"t":"insert","id":85,"item":"iron-ore","n":3} — "Stone Furnace cannot take Iron Ore right now"
- **Actions leading up to it:** 
  1. 19:51:45 gather 4 stone
  2. 19:52:04 gather 4 coal
  3. 19:52:29 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  4. 19:53:13 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  5. 19:53:58 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  6. 19:54:43 gather 2 stone
  7. 19:55:03 gather 3 iron-ore
  8. 19:55:10 gather 4 coal
  9. 19:55:43 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
  10. 19:56:41 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
  11. 19:57:37 gather 5 coal
  12. 19:57:45 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
- **Stopped progress:** no
- **Jump in:** BOT Issue #6 for The game keeps refusing "insert": Stone Furnace cannot take Iron Ore right now

![#6](shots/issue-6.png)

### #7 — The BOT could not make progress on "Run a coal-burning extractor on copper"

- **When:** 2026-11-28T19:58:40.241Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 2 of 13 goals done · 81 buildings · research: none
- **Story objective:** Goal 3: Smelt Iron, Stone and Copper
- **What happened:** Three tries at "Run a coal-burning extractor on copper" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 4 wood, 1 stone-furnace, 3 iron-ore
- **Waiting times / durations:** waiting for stone-furnace: 6.5 min · walking: 1.4 min · gathering coal by hand: 1.0 min · gathering stone by hand: 0.6 min · gathering iron-ore by hand: 0.1 min · hand crafting: 0.1 min · gathering wood by hand: 0.0 min
- **Actions leading up to it:** 
  1. 19:51:45 gather 4 stone
  2. 19:52:04 gather 4 coal
  3. 19:52:29 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  4. 19:53:13 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  5. 19:53:58 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  6. 19:54:43 gather 2 stone
  7. 19:55:03 gather 3 iron-ore
  8. 19:55:10 gather 4 coal
  9. 19:55:43 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
  10. 19:56:41 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
  11. 19:57:37 gather 5 coal
  12. 19:57:45 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
- **Stopped progress:** yes
- **Jump in:** BOT Issue #7 for The BOT could not make progress on "Run a coal-burning extractor on copper"

![#7](shots/issue-7.png)

### #8 — The BOT could not make progress on "Produce 10 copper plates automatically"

- **When:** 2026-11-28T20:01:46.717Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 2 of 13 goals done · 81 buildings · research: none
- **Story objective:** Goal 3: Smelt Iron, Stone and Copper
- **What happened:** Three tries at "Produce 10 copper plates automatically" left it at 0 of 10. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 4 wood, 1 stone-furnace
- **Waiting times / durations:** waiting for stone-furnace: 9.5 min · walking: 1.6 min · gathering coal by hand: 1.1 min · gathering stone by hand: 0.6 min · gathering iron-ore by hand: 0.2 min · hand crafting: 0.1 min · gathering wood by hand: 0.0 min
- **Actions leading up to it:** 
  1. 19:53:13 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  2. 19:53:58 refused: {"t":"insert","id":85,"item":"stone","n":4} (Stone Furnace cannot take Stone right now) — feed stone-furnace
  3. 19:54:43 gather 2 stone
  4. 19:55:03 gather 3 iron-ore
  5. 19:55:10 gather 4 coal
  6. 19:55:43 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
  7. 19:56:41 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
  8. 19:57:37 gather 5 coal
  9. 19:57:45 refused: {"t":"insert","id":85,"item":"iron-ore","n":3} (Stone Furnace cannot take Iron Ore right now) — feed stone-furnace
  10. 19:59:39 gather 2 iron-ore
  11. 20:00:39 gather 3 iron-ore
  12. 20:00:43 gather 5 coal
- **Stopped progress:** yes
- **Jump in:** BOT Issue #8 for The BOT could not make progress on "Produce 10 copper plates automatically"

![#8](shots/issue-8.png)

### #9 — BOT error: page.evaluate: Target page, context or browser has been closed

- **When:** 2026-11-28T20:10:52.415Z (seen 3 times, last 2026-11-28T21:42:53.395Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 2 of 13 goals done · 81 buildings · research: none
- **Story objective:** Goal 3: Smelt Iron, Stone and Copper
- **What happened:** The BOT itself hit an error (its own problem, not the game's). It restarted its browser and carried on.
- **Actions leading up to it:** 
  1. 20:00:39 gather 3 iron-ore
  2. 20:00:43 gather 5 coal
  3. 20:01:50 gather 4 stone
  4. 20:03:08 gather 3 iron-ore
  5. 20:04:08 gather 3 iron-ore
  6. 20:04:11 gather 5 coal
  7. 20:05:20 gather 3 iron-ore
  8. 20:06:22 gather 3 iron-ore
  9. 20:07:24 gather 2 iron-ore
  10. 20:08:22 gather 3 iron-ore
  11. 20:09:22 gather 2 iron-ore
  12. 20:10:22 gather 3 iron-ore
- **Stopped progress:** no
- **Error messages / logs:** 
  1. page.evaluate: Target page, context or browser has been closed
    at Session.raw (/home/user/untangle-the-nexus/tools/playtest-bot/lib/session.mts:65:22)
    at Brain.look (/home/user/untangle-the-nexus/tools/playtest-bot/lib/brain.mts:37:33)
    at Brain.makeInMachine (/home/user/untangle-the-nexus/tools/playtest-bot/lib/brain.mts:275:37)
    at async Brain.obtain (/home/user/untangle-the-nexus/tools/playtest-bot/lib/brain.mts:225:56)
    at async minerChain (/home/user/untangle-the-nexus/tools/playtest-bot/lib/goals.mts:99:11)
    at async workOn (/home/user/untangle-the-nexus/tools/playtest-bot/lib/goals.mts:64:42)
    at async main (/home/user/untangle-the-nexus/tools/playtest-bot/bot.mts:113:17)

![#9](shots/issue-9.png)

### #10 — The game keeps refusing "gather": refused

- **When:** 2026-11-28T20:15:09.596Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 2 of 13 goals done · 84 buildings · research: none
- **Story objective:** Goal 3: Smelt Iron, Stone and Copper
- **What happened:** The BOT tried "gather coal" and the game refused it 3 times with the message "refused". Most often this is the BOT asking for something the game rightly does not allow; it is listed so the message can be checked.
- **Actual:** Refused: {"t":"gather","x":-79,"y":41} — "refused"
- **Actions leading up to it:** 
  1. 20:11:05 gather 2 iron-ore
  2. 20:12:03 gather 5 coal
  3. 20:13:26 gather 4 coal
  4. 20:14:55 gather 5 coal
  5. 20:15:08 refused: {"t":"gather","x":-78,"y":42} (refused) — gather coal
  6. 20:15:09 refused: {"t":"gather","x":-77,"y":42} (refused) — gather coal
  7. 20:15:09 refused: {"t":"gather","x":-79,"y":41} (refused) — gather coal
- **Stopped progress:** no
- **Jump in:** BOT Issue #10 for The game keeps refusing "gather": refused

![#10](shots/issue-10.png)

### #16 — The BOT could not make progress on "Research Production Level 1"

- **When:** 2026-11-28T21:41:32.659Z (seen 2 times, last 2026-11-28T22:01:20.959Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** Three tries at "Research Production Level 1" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 2 gear, 11 wire, 41 silica, 20 vexium, 3 tech-potion, 1 wood, 1 iron-plate, 1 coal
- **Waiting times / durations:** waiting for assembler: 21.0 min · walking: 15.2 min · gathering vexium by hand: 10.4 min · exploring: 7.2 min · gathering silica by hand: 1.8 min · gathering coal by hand: 1.0 min
- **Actions leading up to it:** 
  1. 21:26:08 exploring toward patch -1,16 (no vexium known nearby)
  2. 21:26:26 exploring toward patch -4,15 (no vexium known nearby)
  3. 21:26:48 exploring toward patch -7,12 (no vexium known nearby)
  4. 21:27:12 exploring toward patch -10,12 (no vexium known nearby)
  5. 21:32:48 gather 30 silica
  6. 21:33:49 gather 15 vexium
  7. 21:33:49 exploring toward patch -9,-11 (no vexium known nearby)
  8. 21:35:08 exploring toward patch -14,-11 (no vexium known nearby)
  9. 21:35:26 exploring toward patch -17,-11 (no vexium known nearby)
  10. 21:35:48 exploring toward patch -20,-11 (no vexium known nearby)
  11. 21:36:08 exploring toward patch -22,-7 (no vexium known nearby)
  12. 21:36:25 exploring toward patch -22,-4 (no vexium known nearby)
- **Stopped progress:** yes
- **Jump in:** BOT Issue #16 for The BOT could not make progress on "Research Production Level 1"

![#16](shots/issue-16.png)

### #17 — The BOT could not make progress on "Place a Smelter"

- **When:** 2026-11-28T21:41:41.488Z (seen 2 times, last 2026-11-28T22:01:28.738Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** Three tries at "Place a Smelter" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 2 gear, 11 wire, 41 silica, 20 vexium, 3 tech-potion, 1 wood, 1 iron-plate, 1 coal
- **Waiting times / durations:** waiting for assembler: 21.0 min · walking: 15.2 min · gathering vexium by hand: 10.4 min · exploring: 7.2 min · gathering silica by hand: 1.8 min · gathering coal by hand: 1.0 min
- **Actions leading up to it:** 
  1. 21:27:12 exploring toward patch -10,12 (no vexium known nearby)
  2. 21:32:48 gather 30 silica
  3. 21:33:49 gather 15 vexium
  4. 21:33:49 exploring toward patch -9,-11 (no vexium known nearby)
  5. 21:35:08 exploring toward patch -14,-11 (no vexium known nearby)
  6. 21:35:26 exploring toward patch -17,-11 (no vexium known nearby)
  7. 21:35:48 exploring toward patch -20,-11 (no vexium known nearby)
  8. 21:36:08 exploring toward patch -22,-7 (no vexium known nearby)
  9. 21:36:25 exploring toward patch -22,-4 (no vexium known nearby)
  10. 21:41:38 no unlocked recipe makes smelter
  11. 21:41:39 no unlocked recipe makes smelter
  12. 21:41:41 no unlocked recipe makes smelter
- **Stopped progress:** yes
- **Jump in:** BOT Issue #17 for The BOT could not make progress on "Place a Smelter"

![#17](shots/issue-17.png)

### #18 — The BOT could not make progress on "Make 4 Vexium Cells"

- **When:** 2026-11-28T21:41:47.821Z (seen 2 times, last 2026-11-28T22:01:33.815Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** Three tries at "Make 4 Vexium Cells" left it at 0 of 4. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 2 gear, 11 wire, 41 silica, 20 vexium, 3 tech-potion, 1 wood, 1 iron-plate, 1 coal
- **Waiting times / durations:** waiting for assembler: 21.0 min · walking: 15.2 min · gathering vexium by hand: 10.4 min · exploring: 7.2 min · gathering silica by hand: 1.8 min · gathering coal by hand: 1.0 min
- **Actions leading up to it:** 
  1. 21:33:49 exploring toward patch -9,-11 (no vexium known nearby)
  2. 21:35:08 exploring toward patch -14,-11 (no vexium known nearby)
  3. 21:35:26 exploring toward patch -17,-11 (no vexium known nearby)
  4. 21:35:48 exploring toward patch -20,-11 (no vexium known nearby)
  5. 21:36:08 exploring toward patch -22,-7 (no vexium known nearby)
  6. 21:36:25 exploring toward patch -22,-4 (no vexium known nearby)
  7. 21:41:38 no unlocked recipe makes smelter
  8. 21:41:39 no unlocked recipe makes smelter
  9. 21:41:41 no unlocked recipe makes smelter
  10. 21:41:44 no machine I can build makes vexium-cell
  11. 21:41:46 no machine I can build makes vexium-cell
  12. 21:41:47 no machine I can build makes vexium-cell
- **Stopped progress:** yes
- **Jump in:** BOT Issue #18 for The BOT could not make progress on "Make 4 Vexium Cells"

![#18](shots/issue-18.png)

### #22 — The game keeps refusing "phase": Too far away: move closer

- **When:** 2026-11-28T22:01:27.944Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 6 of 13 goals done · 87 buildings · research: power-1
- **Story objective:** Goal 7: Production Level 1: the Smelter
- **What happened:** The BOT tried "Phase Beamer at a nearby Echo Beast" and the game refused it 3 times with the message "Too far away: move closer". Most often this is the BOT asking for something the game rightly does not allow; it is listed so the message can be checked.
- **Actual:** Refused: {"t":"phase","beast":33} — "Too far away: move closer"
- **Actions leading up to it:** 
  1. 21:43:11 gather 7 silica
  2. 21:43:17 gather 15 vexium
  3. 21:48:27 gather 30 silica
  4. 21:49:31 gather 15 vexium
  5. 21:51:15 gather 5 coal
  6. 21:54:55 gather 29 silica
  7. 21:56:22 gather 15 vexium
  8. 22:01:24 no unlocked recipe makes smelter
  9. 22:01:26 refused: {"t":"phase","beast":33} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  10. 22:01:26 refused: {"t":"phase","beast":35} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
  11. 22:01:26 no unlocked recipe makes smelter
  12. 22:01:27 refused: {"t":"phase","beast":33} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
- **Stopped progress:** no
- **Jump in:** BOT Issue #22 for The game keeps refusing "phase": Too far away: move closer

![#22](shots/issue-22.png)

### #27 — The BOT could not make progress on "Place a Brew Boiler touching the Water Wheel"

- **When:** 2026-11-28T22:34:23.531Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 7 of 13 goals done · 90 buildings · research: power-1, production-1
- **Story objective:** Goal 8: The Brew Boiler and Storm Potion
- **What happened:** Three tries at "Place a Brew Boiler touching the Water Wheel" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 22 gear, 13 wire, 1 wood, 40 silica, 12 vexium, 4 tech-potion, 4 vexium-cell, 1 copper-ore
- **Waiting times / durations:** waiting for assembler: 10.3 min · waiting for smelter: 7.5 min · walking: 5.4 min · waiting for stone-furnace: 4.2 min · gathering coal by hand: 2.1 min · gathering copper-ore by hand: 1.0 min · gathering iron-ore by hand: 0.8 min · gathering stone by hand: 0.4 min · hand crafting: 0.1 min
- **Actions leading up to it:** 
  1. 22:20:42 gather 5 coal
  2. 22:22:07 gather 11 iron-ore
  3. 22:22:22 gather 5 coal
  4. 22:25:05 gather 3 iron-ore
  5. 22:25:24 gather 4 coal
  6. 22:26:23 gather 8 copper-ore
  7. 22:28:33 gather 8 stone
  8. 22:28:55 gather 5 coal
  9. 22:30:45 gather 1 copper-ore
  10. 22:31:53 gather 5 coal
  11. 22:32:54 gather 1 iron-ore
  12. 22:33:15 gather 4 iron-ore
- **Stopped progress:** yes
- **Jump in:** BOT Issue #27 for The BOT could not make progress on "Place a Brew Boiler touching the Water Wheel"

![#27](shots/issue-27.png)

### #28 — The BOT could not make progress on "Make a Storm Potion"

- **When:** 2026-11-28T22:56:20.777Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 7 of 13 goals done · 91 buildings · research: power-1, production-1
- **Story objective:** Goal 8: The Brew Boiler and Storm Potion
- **What happened:** Three tries at "Make a Storm Potion" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 1 wire, 1 wood, 22 silica, 12 vexium, 6 iron-plate, 1 tech-potion, 4 vexium-cell, 1 gear
- **Waiting times / durations:** walking: 13.6 min · waiting for brew-boiler: 13.0 min · waiting for smelter: 6.6 min · waiting for stone-furnace: 2.5 min · waiting for assembler: 1.4 min · gathering coal by hand: 1.3 min · gathering copper-ore by hand: 0.5 min · gathering iron-ore by hand: 0.1 min
- **Actions leading up to it:** 
  1. 22:35:27 gather 3 iron-ore
  2. 22:35:50 gather 3 copper-ore
  3. 22:38:20 gather 5 coal
  4. 22:41:21 gather 5 coal
- **Stopped progress:** yes
- **Jump in:** BOT Issue #28 for The BOT could not make progress on "Make a Storm Potion"

![#28](shots/issue-28.png)

### #30 — The BOT could not make progress on "Launch a Storm Potion"

- **When:** 2026-11-28T23:24:43.082Z (seen 2 times, last 2026-11-28T23:27:39.831Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 8 of 13 goals done · 92 buildings · research: power-1, production-1
- **Story objective:** Goal 9: Make Wind: the Cloud Seeder
- **What happened:** Three tries at "Launch a Storm Potion" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 6 gear, 1 wire, 1 wood, 4 vexium-cell, 3 glass-panel, 1 coal, 1 iron-ore
- **Waiting times / durations:** walking: 14.9 min · waiting for assembler: 8.5 min · waiting for smelter: 7.5 min · waiting for brew-boiler: 5.5 min · gathering coal by hand: 3.5 min · gathering silica by hand: 1.8 min · gathering vexium by hand: 1.4 min · gathering iron-ore by hand: 0.7 min · gathering copper-ore by hand: 0.6 min
- **Actions leading up to it:** 
  1. 22:59:27 gather 10 coal
  2. 23:01:12 refused: {"t":"insert","id":96,"item":"glass-panel","n":3} (Brew Boiler cannot take Glass Panel right now) — feed brew-boiler
  3. 23:01:12 refused: {"t":"insert","id":96,"item":"gear","n":2} (Brew Boiler cannot take Gear right now) — feed brew-boiler
  4. 23:02:07 gather 3 copper-ore
  5. 23:05:57 gather 5 coal
  6. 23:08:19 gather 24 silica
  7. 23:09:46 gather 8 vexium
  8. 23:14:01 gather 24 silica
  9. 23:15:51 gather 4 coal
  10. 23:17:39 gather 5 coal
  11. 23:19:10 gather 10 coal
  12. 23:22:54 gather 1 iron-ore
- **Stopped progress:** yes
- **Jump in:** BOT Issue #30 for The BOT could not make progress on "Launch a Storm Potion"

![#30](shots/issue-30.png)

### #35 — The BOT could not make progress on "Get a working Power Pole next to the ship"

- **When:** 2026-11-29T00:25:09.227Z (seen 2 times, last 2026-11-29T00:38:20.630Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 9 of 13 goals done · 116 buildings · research: power-1, production-1
- **Story objective:** Goal 10: Power to the Ship
- **What happened:** Three tries at "Get a working Power Pole next to the ship" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 1 gear, 9 wire, 1 stone, 3 glass-panel, 1 coal, 2 wood
- **Waiting times / durations:** walking: 24.4 min · waiting for smelter: 19.8 min · gathering copper-ore by hand: 4.6 min · gathering iron-ore by hand: 0.9 min · gathering wood by hand: 0.6 min · hand crafting: 0.5 min · gathering coal by hand: 0.1 min
- **Actions leading up to it:** 
  1. 00:06:56 gather 1 copper-ore
  2. 00:08:30 gather 2 wood
  3. 00:09:42 gather 1 copper-ore
  4. 00:11:23 gather 2 wood
  5. 00:11:27 gather 5 coal
  6. 00:13:08 gather 1 copper-ore
  7. 00:15:35 gather 2 wood
  8. 00:15:37 gather 1 copper-ore
  9. 00:18:14 gather 1 copper-ore
  10. 00:21:17 gather 2 wood
  11. 00:21:20 gather 1 copper-ore
  12. 00:25:08 refused: {"t":"phase","beast":10} (Too far away: move closer) — Phase Beamer at a nearby Echo Beast
- **Stopped progress:** yes
- **Jump in:** BOT Issue #35 for The BOT could not make progress on "Get a working Power Pole next to the ship"

![#35](shots/issue-35.png)

### #37 — The game keeps refusing "take": Too far from your engineer

- **When:** 2026-11-29T01:33:04.922Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 10 of 13 goals done · 116 buildings · research: power-1, production-1
- **Story objective:** Goal 11: Repair the Ship's Habitat
- **What happened:** The BOT tried "collect copper-plate" and the game refused it 3 times with the message "Too far from your engineer". Most often this is the BOT asking for something the game rightly does not allow; it is listed so the message can be checked.
- **Actual:** Refused: {"t":"take","id":93,"item":"copper-plate","n":1} — "Too far from your engineer"
- **Actions leading up to it:** 
  1. 01:26:36 gather 1 copper-ore
  2. 01:28:00 gather 2 silica
  3. 01:30:10 gather 1 copper-ore
  4. 01:32:58 refused: {"t":"insert","id":93,"item":"copper-ore","n":2} (Too far from your engineer) — feed stone-furnace
  5. 01:33:00 refused: {"t":"take","id":93,"item":"copper-plate","n":1} (Too far from your engineer) — collect copper-plate
  6. 01:33:02 refused: {"t":"take","id":93,"item":"copper-plate","n":1} (Too far from your engineer) — collect copper-plate
  7. 01:33:04 refused: {"t":"take","id":93,"item":"copper-plate","n":1} (Too far from your engineer) — collect copper-plate
- **Stopped progress:** no
- **Jump in:** BOT Issue #37 for The game keeps refusing "take": Too far from your engineer

![#37](shots/issue-37.png)

### #39 — The BOT could not make progress on "Research Automation Level 1"

- **When:** 2026-11-29T01:58:48.794Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 11 of 13 goals done · 116 buildings · research: power-1, production-1
- **Story objective:** Goal 12: Automation Level 1
- **What happened:** Three tries at "Research Automation Level 1" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 1 coal, 1 gear, 1 wire, 2 wood, 1 stone, 1 iron-ore, 6 iron-plate, 10 silica, 1 copper-ore, 5 vexium, 9 tech-potion
- **Waiting times / durations:** waiting for assembler: 10.3 min · walking: 3.7 min · gathering vexium by hand: 2.2 min · gathering silica by hand: 1.8 min · gathering coal by hand: 0.5 min
- **Actions leading up to it:** 
  1. 01:33:58 gather 4 silica
  2. 01:37:59 gather 2 copper-ore
  3. 01:39:31 gather 3 silica
  4. 01:43:52 gather 1 copper-ore
  5. 01:44:33 refused: {"t":"gather","x":-95,"y":52} (Move your engineer closer to gather) — gather copper-ore
  6. 01:45:17 gather 3 silica
  7. 01:47:33 gather 4 coal
  8. 01:48:25 gather 99 silica
  9. 01:50:13 gather 50 vexium
- **Stopped progress:** yes
- **Jump in:** BOT Issue #39 for The BOT could not make progress on "Research Automation Level 1"

![#39](shots/issue-39.png)

### #40 — The BOT does not know how to do "Lay 3 Conveyor Belts" yet

- **When:** 2026-11-29T01:58:51.264Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 11 of 13 goals done · 116 buildings · research: power-1, production-1
- **Story objective:** Goal 12: Automation Level 1
- **What happened:** Goal step "Lay 3 Conveyor Belts" (placed-kind:belt) is not taught to the BOT yet.
- **Actions leading up to it:** 
  1. 01:33:58 gather 4 silica
  2. 01:37:59 gather 2 copper-ore
  3. 01:39:31 gather 3 silica
  4. 01:43:52 gather 1 copper-ore
  5. 01:44:33 refused: {"t":"gather","x":-95,"y":52} (Move your engineer closer to gather) — gather copper-ore
  6. 01:45:17 gather 3 silica
  7. 01:47:33 gather 4 coal
  8. 01:48:25 gather 99 silica
  9. 01:50:13 gather 50 vexium
- **Stopped progress:** yes
- **Jump in:** BOT Issue #40 for The BOT does not know how to do "Lay 3 Conveyor Belts" yet

![#40](shots/issue-40.png)

### #43 — The BOT could not make progress on "Deliver the Supply Port module to the crew"

- **When:** 2026-11-29T03:04:48.175Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 12 of 13 goals done · 119 buildings · research: power-1, production-1, automation-1, supply-port
- **Story objective:** Goal 13: Help the Ship
- **What happened:** Three tries at "Deliver the Supply Port module to the crew" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 1 belt, 1 gear, 6 wire, 2 wood, 1 stone, 20 iron-plate, 10 copper-plate, 5 basic-circuit, 1 silica, 2 glass-panel
- **Waiting times / durations:** waiting for assembler: 26.5 min · walking: 11.4 min · waiting for smelter: 8.6 min · gathering vexium by hand: 5.0 min · gathering silica by hand: 4.2 min · research supply-port: 1.7 min · gathering coal by hand: 1.4 min · gathering copper-ore by hand: 1.1 min · gathering iron-ore by hand: 0.5 min
- **Actions leading up to it:** 
  1. 02:30:59 gather 50 vexium
  2. 02:41:55 gather 4 coal
  3. 02:42:21 gather 99 silica
  4. 02:44:19 gather 50 vexium
  5. 02:54:54 gather 17 iron-ore
  6. 02:56:46 gather 9 copper-ore
  7. 02:57:18 gather 5 coal
  8. 02:59:57 gather 4 iron-ore
  9. 03:00:27 gather 1 copper-ore
  10. 03:01:56 gather 8 silica
  11. 03:03:14 gather 2 iron-ore
  12. 03:03:32 gather 8 silica
- **Stopped progress:** yes
- **Jump in:** BOT Issue #43 for The BOT could not make progress on "Deliver the Supply Port module to the crew"

![#43](shots/issue-43.png)

### #45 — The BOT could not make progress on "Power the supply port"

- **When:** 2026-11-29T03:50:34.155Z
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 12 of 13 goals done · 122 buildings · research: power-1, production-1, automation-1, supply-port
- **Story objective:** Goal 13: Help the Ship
- **What happened:** Three tries at "Power the supply port" left it at 0 of 1. This is listed as a BOT limitation unless a game problem is found behind it.
- **Resources and quantities:** 1 belt, 1 coal, 3 gear, 4 wire, 2 wood, 15 stone, 1 power-pole, 3 glass-panel, 1 tech-potion
- **Waiting times / durations:** walking: 29.9 min · waiting for assembler: 18.4 min · waiting for smelter: 16.0 min · waiting for brew-boiler: 12.4 min · gathering coal by hand: 3.8 min · gathering vexium by hand: 3.6 min · gathering silica by hand: 3.3 min · gathering copper-ore by hand: 1.7 min · gathering iron-ore by hand: 1.0 min · hand crafting: 0.1 min · waiting for the Cloud Seeder: 0.1 min · gathering wood by hand: 0.0 min
- **Actions leading up to it:** 
  1. 03:23:33 refused: {"t":"gather","x":-79,"y":41} (Move your engineer closer to gather) — gather coal
  2. 03:25:36 gather 10 coal
  3. 03:32:28 no wind right now: reloading the Cloud Seeder
  4. 03:33:11 gather 2 iron-ore
  5. 03:36:00 gather 1 copper-ore
  6. 03:38:31 gather 20 vexium
  7. 03:43:35 gather 4 coal
  8. 03:45:41 gather 1 copper-ore
  9. 03:48:04 gather 2 wood
  10. 03:50:20 no spot for the next Power Pole toward the supply port
  11. 03:50:33 no spot for the next Power Pole toward the supply port
  12. 03:50:34 no spot for the next Power Pole toward the supply port
- **Stopped progress:** yes
- **Jump in:** BOT Issue #45 for The BOT could not make progress on "Power the supply port"

![#45](shots/issue-45.png)
