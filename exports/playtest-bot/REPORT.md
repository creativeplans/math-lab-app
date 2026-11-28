# Untangle the Nexus — Playtest BOT report

BOT version 1.0 · game 0.99.21 · 14 findings · updated 2026-11-28T21:10:44.728Z

Each finding: what happened, with numbers; the BOT does not judge whether it is acceptable. "BOT Issue #N" jumps put you
in the BOT's world at that moment (Creator Console → Jump to a game stage).

## Confirmed game bug (0)

None so far.

## Potential game bug (0)

None so far.

## Gameplay bottleneck / balance observation (6)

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

## Visual, audio or interface issue (0)

None so far.

## Technical or performance issue (1)

### #1 — Slow drawing: 15 frames a second with 77 buildings

- **When:** 2026-11-28T19:46:01.648Z (seen 13 times, last 2026-11-28T21:10:44.727Z)
- **BOT / game version:** 1.0 / 0.99.21
- **Stage of play:** 0 of 13 goals done · 77 buildings · research: none
- **Story objective:** Goal 1: Make Your First Iron
- **What happened:** The game drew 15 frames a second (measured for 2 s in the BOT's headless browser, which is slower than a normal one) with 77 buildings placed.
- **Actual:** 15 fps
- **Stopped progress:** no
- **Jump in:** BOT Issue #1 for Slow drawing: 15 frames a second with 77 buildings

![#1](shots/issue-1.png)

## BOT error or limitation (not a game problem) (7)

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

- **When:** 2026-11-28T20:10:52.415Z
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
