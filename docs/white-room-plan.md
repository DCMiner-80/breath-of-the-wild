# Breath of the Wild — White-Room Production Plan

A small-team plan to build an open-world adventure like Zelda: Breath of the Wild.
It starts in one empty gray room and grows to a finished game.
It has five phases: Phase 0 through Phase 4, weeks 1 to 64.

---

## Game summary

- You wake in a wide, quiet land with no memory. A slow, silent disaster is draining the land of life.
- You can go anywhere from the first minute. You choose your own path.
- The world is your tool. Fire, wind, water, ice, lightning, and time follow simple rules.
- You play a "Walker," a traveler who can wake the old machines.
- The goal is to understand the land and calm its regions, not to follow a list.
- The ending changes a little based on how much you explored and who you helped.

## Design pillars

- **Freedom first.** Every wall can be climbed. Every direction is allowed.
- **Rules, not scripts.** A few simple physics rules let players invent answers.
- **Curiosity pays.** Every strange shape on the horizon hides something.
- **Quiet mood.** Small sounds, long views, and soft music.
- **Failure is cheap.** You can always try again from a nearby point.

## World and content targets

- One open land of about 10 square kilometers at launch. Compact and full of things to find.
- Five regions, each with its own weather and one big idea:
  - Green Hills: learn to climb and glide.
  - Cold Peaks: manage heat and stamina.
  - Dry Desert: use metal, lightning, and mirages.
  - Wet Jungle: use water, rafts, and rain.
  - Ash Mountain: use fire, lava, and rising hot air.
- Every region has a tall tower. Climb it to fill in that part of the map.
- 60 small trials and 5 large dungeons across the land.
- 18 memory scenes and 16 side quests.
- 1 center area with the final dungeon and the ending.

## Tools and rules to build

- **Magnet:** lift and throw metal things. Build bridges, disarm traps, move cages.
- **Ice block:** make a block of ice on water. Use it as a step, wall, or platform.
- **Slow time:** freeze one object for a few seconds. Aim a shot, stop a fall, or hold a door.
- **Flame:** light fires, burn thorns, melt ice, and make hot air that lifts your glider.
- Rule set: fire burns grass and wood; hot air lifts gliders; water kills fire and carries electricity; metal pulls lightning and attracts magnets; ice floats, slides, and melts near fire.

## The white-room idea

The white room is one empty test space. Build the fun there first, then grow outward.
Use placeholders only. No real art, story, or music until a system passes its test.
Test every week with people who have not seen the game.
Keep one shared problem list. Fix the top three each week.

## Plan at a glance

| Phase | Weeks | Goal |
|---|---|---|
| Phase 0: White room | 1–6 | Prove moving and solving puzzles is fun in a gray box. |
| Phase 1: Vertical slice | 7–16 | One small area that feels like the final game for 30 minutes. |
| Phase 2: Systems complete | 17–28 | Finish all tools, rules, and tools for building. Build one full region. |
| Phase 3: Content build | 29–52 | Build the other 4 regions, 52 trials, 4 dungeons, story, and quests. |
| Phase 4: Polish and launch | 53–64 | Balance, fix bugs, tune speed, test, and launch. |

## Team

- 2 designers: systems, area layout, content, pacing.
- 2 programmers: movement, physics, tools, enemies, saves, level editor.
- 2 artists: regions, enemies, dungeons, effects, look.
- 1 sound designer: music, ambience, effects.
- 1 writer: story, characters, memories, quests, journals, text.
- 1 tester: weekly play tests and the problem list.
- Add 3 to 4 extra testers for the long tests in Phase 4.

---

# Phase 0: White room, weeks 1–6

One gray test room. No art, no story. The only question: is moving and solving puzzles just for fun?

## Team for this phase

- 2 programmers: movement and rules.
- 2 designers: room layout and test puzzles.
- 1 tester: runs the play tests.
- 2 artists and 1 sound designer: part-time helpers. They make simple stand-in shapes and sounds only.
- 1 writer: not needed yet. Keep notes only.

## What to build in this phase

- Walk, jump, and climb.
- Stamina and glide.
- Push, lift, and throw with a simple magnet.
- Fire spread and hot air.
- One enemy and one short trial.

## Week 1 — Walk and climb

- Goal: a player can walk, jump, and climb a gray wall.
- Programmers: basic controls, camera, flat floor, one climbable wall, one unclimbable overhang.
- Designer: one empty room with a wall, a ledge, and a slope.
- Artists: plain gray human shape and simple rock shapes. No detail.
- Test: 3 fresh players try to reach a high ledge. Watch where they get stuck.
- Pass: all 3 reach the ledge within 2 minutes without help.

## Week 2 — Stamina and glide

- Goal: climbing costs effort, and gliding feels good.
- Programmers: stamina ring, falling, glide button, simple wind push.
- Designer: add a tall tower and a gap that needs a glide.
- Sound designer: one short sound for grip, slip, and glide.
- Test: 3 players climb the tower and glide the gap. Ask: "Does the stamina feel fair?"
- Pass: players reach the far side. No one calls the stamina "annoying."

## Week 3 — Push, lift, throw

- Goal: the player can move objects with a simple magnet.
- Programmers: grab, hold, and throw one metal box. Add basic physics contact.
- Designer: a puzzle with a metal box, a gap, and a high button.
- Test: 3 players solve the box puzzle. Count how many solutions they find.
- Pass: at least 3 different solutions work.

## Week 4 — Fire rules

- Goal: fire spreads and makes hot air.
- Programmers: fire on grass, fire on wood, hot air lifting the glider.
- Designer: a puzzle with thorns, a wooden door, and a fire source.
- Sound designer: crackle, whoosh, and burn-out sounds.
- Test: 3 players must burn the thorns and use hot air to cross. Ask: "Did you guess the rule yourself?"
- Pass: at least 2 of 3 players work out the rule without a hint.

## Week 5 — One enemy and one trial

- Goal: combat and a full puzzle loop in one small space.
- Programmers: one enemy with sight and sound, sneak attack, enemy reacts to fire and water.
- Designer: one trial room: a short climb, a puzzle, an enemy, and an exit.
- Test: 3 players run the full trial. Time each run.
- Pass: runs take 2 to 5 minutes. Players say they want to try again.

## Week 6 — Combine and judge

- Goal: prove the core is fun, or stop and fix it.
- Programmers: small fixes only. No new systems.
- Designer: connect all rooms into one path. Add one hidden shortcut for clever players.
- Test: 6 fresh players, no instructions. Record what they do and where they get confused.
- Ask them: "Did you want to keep playing?"
- Decision: if 5 of 6 say yes, go to Phase 1. If not, spend 2 more weeks on the weakest system.

## Rules for the whole phase

- Use placeholders only. No real art, story, or music yet.
- Test every Friday with people who have not seen the game.
- Write down every problem in one shared list. Fix the top three each week.
- If a system is not fun in the white room, cut it or change it before Phase 1.

---

# Phase 1: Vertical slice, weeks 7–16

One small outdoor area, about 200 by 200 meters. It must feel like the final game in 30 minutes. Real art and sound go in this area only.

## Team for this phase

- 2 designers: area layout, trial, dungeon, pacing.
- 2 programmers: terrain, weather, cooking, save, map.
- 2 artists: terrain, plants, one enemy, the tower, the trial, the dungeon.
- 1 sound designer: wind, steps, music theme, effects.
- 1 writer: one memory scene, short names, and hints.
- 1 tester: weekly play tests and the problem list.

## The slice content (fixed on day 1)

- One starting hill.
- One tower on a higher hill.
- One trial with a real look.
- One mini-dungeon with a moving part.
- One cooking fire and 5 items.
- One enemy camp.
- One memory scene.
- One small lake and one glide gap.

## Week 7 — Real ground

- Goal: the white room moves onto real terrain.
- Programmers: terrain tools, simple grass and slope walking, faster level editing.
- Designers: block out the whole 200 by 200 meter area in gray.
- Artists: test one terrain style and one grass type.
- Test: 2 designers walk the full area and time it. Target: 5 minutes to cross walking.
- Pass: the path from start hill to tower is clear and takes about 3 minutes.

## Week 8 — Weather and saves

- Goal: the world changes, and progress is kept.
- Programmers: rain and wind, wet rock that is harder to climb, save and load, respawn at a campfire.
- Designers: place 3 campfires and 2 climbing routes that rain affects.
- Sound designer: wind loop, rain loop, footstep sounds on grass and rock.
- Test: 3 players play for 10 minutes, quit, and reload. Check that nothing is lost.
- Pass: every player can resume in under 10 seconds. Rain does not feel unfair.

## Week 9 — The tower and the map

- Goal: climbing high gives a clear reward.
- Programmers: map screen, fog that clears around the tower, pins the player can place.
- Designers: place 6 landmarks that can be seen from the tower.
- Artists: build the tower with a clear outline from far away. Add a lookout point on top.
- Test: 3 players climb the tower. Ask: "What did you see from the top?"
- Pass: each player names at least 3 places they want to visit.

## Week 10 — Cooking

- Goal: food is quick and fun to make.
- Programmers: item pickup, cooking menu, 5 items with 4 effects (warm, heal, speed, stealth).
- Designers: scatter items so players find them by looking, not by luck.
- Artists: simple icons and food models.
- Writer: short item names and one-line effect text.
- Test: 3 players gather and cook without help. Time the process.
- Pass: cooking takes under 30 seconds, and players name a favorite recipe.

## Week 11 — The trial

- Goal: one full trial with final art and sound.
- Programmers: trial entry, exit reward, a clean reset when the player restarts.
- Designers: build the trial around the ice block or magnet. Add two valid solutions.
- Artists: give the trial a strong single color and a clear entrance.
- Sound designer: entry sound, puzzle clicks, a short reward melody.
- Test: 4 players run the trial alone. Count the solutions they find.
- Pass: 3 of 4 finish without help. At least 2 different solutions work.

## Week 12 — The mini-dungeon, part 1

- Goal: the moving part works and is fun in gray.
- Programmers: the moving structure, doors, and a check point inside.
- Designers: block out 4 rooms around one big moving part.
- Artists: concept drawings for the dungeon look. Start the first room.
- Test: 3 players run the dungeon in gray. Time each room.
- Pass: each room takes 1 to 2 minutes. No room needs a hint.

## Week 13 — The mini-dungeon, part 2, and the memory

- Goal: the dungeon is complete and tied to the story.
- Artists: finish the dungeon look and a new tool reward.
- Programmers: the reward tool, the dungeon clear event, and the memory playback.
- Writer: write the memory scene. Keep it under 60 seconds.
- Designer: place the memory on a quiet spot that rewards exploring.
- Test: 4 players run dungeon and memory back to back. Ask: "Did you care about the scene?"
- Pass: players watch it to the end. The dungeon feels like a high point.

## Week 14 — Sound, look, and enemy camp

- Goal: the slice starts to feel like a finished game.
- Sound designer: one main theme that plays at the tower, plus quiet ambient sounds in between.
- Artists: finish grass, trees, the enemy camp, and the lake. Add weather effects.
- Programmers: day and night light, plus a small enemy camp event.
- Test: 3 players play 15 minutes. Ask: "Does it feel calm and alive?"
- Pass: players describe the mood without being told what it should be.

## Week 15 — The 30-minute path

- Goal: one clear first-time path through the slice.
- Designers: order the sights from the start hill. Make the tower, trial, camp, dungeon, and memory all visible or hinted.
- Writer: add short signs and hints. Never more than two lines each.
- Programmers: tune hint prompts and fix the top 10 problems.
- Test: 5 fresh players play for 30 minutes with no help.
- Pass: all 5 find and finish at least 4 of the 6 main activities.

## Week 16 — Review gate

- Goal: decide if the slice is ready to expand into Phase 2.
- Team: fix small problems only. No new features.
- Test: 6 fresh players, full 30 minutes. Record time spent, confusion, and fun score from 1 to 5.
- Ask: "Would you play more of this game?"
- Pass: average fun score 4 or more, and 5 of 6 say yes.
- If it fails: cut or fix the weakest one or two activities, then retest.

## Rules for the whole phase

- Only build this one area. No other regions yet.
- Every new system must pass its weekly test before the team moves on.
- Keep a shared problem list. Fix the top three each week.
- Fresh testers only. Never use the same tester twice in a row.
- Track a simple fun score each week so the team can see progress.

---

# Phase 2: Systems complete, weeks 17–28

Finish every core tool and rule. Build the map and save tools. Make one full region to prove the pace of exploration.

## Team for this phase

- 2 designers: systems, region layout, content, pacing.
- 2 programmers: tools, physics, map, save, level editor.
- 2 artists: region look, enemies, effects for new tools.
- 1 sound designer: effects for new tools and weather, region ambience.
- 1 writer: region names, quest text, hints, journals.
- 1 tester: weekly play tests and the problem list.

## Systems to finish (fixed list)

- Ice block tool.
- Slow-time tool.
- Full rule system with all combinations.
- Full weather set: sun, rain, storm, snow, heat, wind.
- Map tool for building regions.
- Full save system.
- One complete region: Green Hills, with 8 trials, 1 tower, 1 dungeon, and 3 side quests.

## Week 17 — Ice block

- Goal: the player can make and use ice blocks.
- Programmers: create an ice block on water, block collision, melting near fire, sliding on slopes.
- Designers: build 3 test rooms: a water step, a sliding path, and a fire-melt puzzle.
- Artists: ice look and a clear "it is melting" warning.
- Sound designer: freeze, slide, and melt sounds.
- Test: 3 players try all 3 rooms. Ask: "What else could you do with ice?"
- Pass: each room has at least 2 working solutions.

## Week 18 — Slow time

- Goal: freezing one object is easy to aim and feels powerful.
- Programmers: pick a target, freeze it for a few seconds, clear feedback on what is frozen.
- Designers: build 3 test rooms: aim a shot, stop a falling gate, hold a moving platform.
- Artists: a readable frozen effect. No confusion with the ice block.
- Sound designer: a short "time stops" sound and a "time returns" sound.
- Test: 4 players use slow time under pressure. Count missed aims.
- Pass: misses drop below one in five tries after 2 minutes of play.

## Week 19 — Full rules and weather

- Goal: every rule works with every other rule.
- Programmers: the full rule table. Fire, water, ice, metal, wind, heat, cold, and lightning all react.
- Programmers: the weather system with transitions and a forecast.
- Designers: write the rule table on one page and check it daily.
- Test: the team plays a sandbox room with no goal. Look for broken or strange pairs.
- Pass: the rule table has no unknown gaps. No rule breaks the fun.

## Week 20 — Map tool and save system

- Goal: designers can build a region without programmer help.
- Programmers: a simple map editor with terrain, objects, weather zones, and test markers.
- Programmers: save anything, anytime, in 3 slots. Warn the player on version change.
- Test: one designer builds a 100 by 100 meter test area alone. Time it.
- Pass: a designer builds and plays a test area in one day. Saves never break.

## Week 21 — Rule stress test

- Goal: find clever tricks and break the fun on purpose.
- Designers: make 10 "break it" puzzles that try to cheat the rules.
- Programmers: fix every exploit that skips a puzzle too easily. Keep tricks that are fun.
- Artists: small effects so players can read each rule at a glance.
- Test: 5 players try to break the game with allowed tools. Record every trick.
- Pass: no trick skips a whole puzzle in under 10 seconds. Fun tricks get a reward.

## Week 22 — Green Hills blockout

- Goal: the whole region exists in gray, with a clear path.
- Designers: block out the full region: start area, hills, forest edge, small lake, and the dungeon site.
- Programmers: region streaming so the world loads without long waits.
- Artists: pick the final color plan. Build one finished hill as a sample.
- Test: 2 designers walk the whole region. Time the main path and one side path.
- Pass: the main path takes about 20 minutes. 4 landmarks are visible from high ground.

## Week 23 — Region content, part 1

- Goal: the region is full of things to find.
- Designers: build 4 of the 8 trials, the tower, and 5 hidden spots.
- Writer: short names and hints for all of them. Keep each under two lines.
- Artists: finish the tower and trial entrances. Give each a clear look.
- Sound designer: region ambience: birds, wind, and water.
- Test: 4 players explore for 15 minutes. Ask: "What did you find?"
- Pass: each player finds at least 3 activities without a map marker.

## Week 24 — Region content, part 2

- Goal: the region is complete in playable form.
- Designers: build the last 4 trials, 3 side quests, and the dungeon blockout.
- Programmers: quest tracking and reward delivery.
- Writers: quest text and one journal entry per side quest.
- Test: 4 players play 30 minutes. Check that the trials get harder in a fair way.
- Pass: every player finishes 5 of 8 trials and finds one side quest.

## Week 25 — Dungeon and enemies

- Goal: the region has a strong finish and a living world.
- Designers: finish the dungeon with one big moving part and the tool reward.
- Programmers: 4 enemy types that use the rule system. One small boss.
- Artists: enemy models, animations, and the dungeon look.
- Sound designer: enemy sounds and the dungeon theme.
- Test: 4 players run the dungeon and fight every enemy type.
- Pass: no enemy is solved by only one trick. The boss takes 2 to 4 minutes.

## Week 26 — Look, sound, and weather pass

- Goal: the region feels alive and finished.
- Artists: final plants, rocks, water, and weather effects. Day and night light.
- Sound designer: music that changes with time and weather. A short theme for the tower.
- Programmers: tune the forecast so storms and cold are never surprises.
- Test: 3 players play 20 minutes across different weather. Ask: "Did the weather help or hurt?"
- Pass: players plan around the weather instead of feeling tricked by it.

## Week 27 — Pace and rewards

- Goal: the region pulls the player forward.
- Designers: check the order of rewards. Make sure each new thing opens 2 new places.
- Programmers: tune stamina, damage, weapon wear, and drop rates.
- Writer: add small notes near rewards so the player knows what they gained.
- Test: 5 fresh players play for 45 minutes. Track where they go and where they stop.
- Pass: no player stops for more than 5 minutes without a goal. All try the dungeon.

## Week 28 — Region test and gate

- Goal: decide if the region is ready to spread to the other 4.
- Team: fix small problems only. No new features.
- Test: 6 fresh players, full 45 minutes. Record time, confusion, deaths, and fun score from 1 to 5.
- Ask: "Would you want to see the next region?"
- Pass: fun score 4 or more, and 5 of 6 say yes. Build time for one region fits one month.
- If it fails: fix the weakest system or cut content, then retest.

## Rules for the whole phase

- Every tool must pass its weekly test before any region work uses it.
- The rule table is the main design document. Keep it on one page.
- Only one region is built in this phase. No other region art yet.
- Fresh testers each week. Log every problem in one shared list.
- Measure build time for one region. Phase 3 depends on it.

---

# Phase 3: Content build, weeks 29–52

Repeat the proven region process four times. Fill the world with trials, dungeons, enemies, story, and quests. Keep a weekly test with fresh players.

## Team for this phase

- 2 designers: region build, content, pacing. Split by region.
- 2 programmers: tools, enemies, systems, bug fixes.
- 2 artists: regions, enemies, dungeons, effects.
- 1 sound designer: music, ambience, effects for every region.
- 1 writer: story, characters, memories, quests, journals.
- 1 tester: weekly play tests and the problem list.

## Content targets for this phase

- 4 new regions: Cold Peaks, Dry Desert, Wet Jungle, Ash Mountain.
- 52 new trials. Green Hills has 8, so 13 per region makes 60 total.
- 4 new dungeons. One per region makes 5 total.
- 4 new enemy families and 4 new bosses.
- 18 memory scenes. 3 in Green Hills, 3 per new region, 3 in the center.
- 16 side quests. 4 per new region.
- 1 final center area with the last dungeon and the ending.

## The standard 5-week region pattern

- Week A: blockout the whole region in gray. Test the walk time and sight lines.
- Week B: build the tower and the first 7 trials. Test how players find them.
- Week C: build the last 6 trials and the side quests. Test the full list.
- Week D: build the dungeon, enemies, and boss. Test the fights and the dungeon.
- Week E: art, sound, weather, and pacing pass. Run the region gate test.

## Week 29 — Build tools and enemy roster

- Goal: the team can build faster than in Green Hills.
- Programmers: faster map editor, copy-and-change settings for trials, enemy spawn tool.
- Designers: write one page of rules for each region's twist. Agree the enemy list.
- Artists: test one enemy from each new family.
- Writer: finish the full story outline and the list of 18 memories.
- Test: build one trial in under 4 hours with the new tools.
- Pass: build time drops by at least 25% from Green Hills.

## Week 30 — Shared systems for story and quests

- Goal: stories and quests work in every region.
- Programmers: memory playback from any spot, quest log, quest rewards, region progress screen.
- Writer: write 3 memories and 2 side quests as samples.
- Designers: test the memory spot system in Green Hills.
- Test: 3 players find and watch a memory. Check the quest log is clear.
- Pass: players can name their current goal and where to go next.

## Cold Peaks (weeks 31–35)

- Region twist: cold drains health. Fire, warm food, and shelter keep you alive. Storms draw lightning to metal.
- Enemy family: snow wolves, ice bats, frost golems.
- Dungeon: "The Frozen Bell." Warm the machine to make it move.
- Boss: a frost guardian locked in ice.

### Week 31 — Cold Peaks blockout

- Designers: block out peaks, ice fields, hot springs, a frozen lake, and the dungeon site.
- Artists: snow, ice, and blue light plan. Build one finished peak.
- Programmers: cold damage zones and warm zones.
- Test: 2 designers cross the region. Time the path and count warm stops.
- Pass: path takes about 20 minutes. There is a warm stop at least every 4 minutes.

### Week 32 — Tower and first 7 trials

- Designers: build the tower and trials that teach cold, slipper ice, and lightning on metal.
- Artists: finish tower and trial entrances. Give each a clear look in snow.
- Sound designer: cold wind, crunching snow, hot spring bubbles.
- Test: 3 players find the tower and finish 4 of 7 trials.
- Pass: each player finds a warm stop before taking cold damage twice.

### Week 33 — Last 6 trials and side quests

- Designers: build the last 6 trials. Add 4 side quests.
- Writer: write 3 memories and all side quest text for the region.
- Programmers: tune cold damage and fire item duration.
- Test: 4 players play 30 minutes. Count trials finished and quests found.
- Pass: players finish 7 of 13 trials and find 2 side quests.

### Week 34 — Dungeon and enemies

- Designers: build "The Frozen Bell" with heat puzzles and a moving part.
- Programmers: snow wolves, ice bats, frost golems, and the boss.
- Artists: enemy models, animations, and dungeon look.
- Sound designer: enemy sounds and the dungeon theme.
- Test: 4 players run the dungeon and fight the boss.
- Pass: dungeon takes 15 to 25 minutes. Boss takes 2 to 4 minutes.

### Week 35 — Cold Peaks pass and gate

- Artists and sound: final plants, weather, light, and music.
- Designers: check rewards open new places. Tune the pace.
- Test: 6 fresh players, 45 minutes. Fun score 1 to 5.
- Pass: fun score 4 or more, and 5 of 6 want to see the next region.

## Dry Desert (weeks 36–40)

- Region twist: heat drains health in the day. Cold nights. Metal pulls lightning. Sand slides and hides paths.
- Enemy family: sand worms, metal scarabs, lightning hawks.
- Dungeon: "The Sunken Sundial." Turn a huge mirror to move the whole building.
- Boss: a metal beast that calls storms.

### Week 36 — Desert blockout

- Designers: block out dunes, dry river, ruins, oasis, and the dungeon site.
- Artists: sand, stone, and gold light plan. Build one finished ruin.
- Programmers: heat zones and shade zones. Wind shifts sand on dunes.
- Test: 2 designers cross the region. Time it and count shade stops.
- Pass: path takes about 20 minutes. Shade is never more than 4 minutes away.

### Week 37 — Tower and first 7 trials

- Designers: build the tower and trials that use metal, storms, sliding sand, and the magnet.
- Sound designer: hot wind, dry steps, storm build-up.
- Test: 3 players find the tower and finish 4 of 7 trials.
- Pass: players use storms as a tool, not just a danger.

### Week 38 — Last 6 trials and side quests

- Designers: build the last 6 trials and 4 side quests.
- Writer: write 3 memories and all side quest text for the region.
- Programmers: tune heat damage and storm timing.
- Test: 4 players play 30 minutes. Count trials finished and quests found.
- Pass: players finish 7 of 13 trials and find 2 side quests.

### Week 39 — Dungeon and enemies

- Designers: build "The Sunken Sundial" around one huge mirror and a lifting floor.
- Programmers: sand worms, metal scarabs, lightning hawks, and the boss.
- Artists: enemy models, animations, and dungeon look.
- Sound designer: enemy sounds and the dungeon theme.
- Test: 4 players run the dungeon and fight the boss.
- Pass: dungeon takes 15 to 25 minutes. Boss takes 2 to 4 minutes.

### Week 40 — Desert pass and gate

- Artists and sound: final ruins, weather, light, and music.
- Designers: check rewards and pace.
- Test: 6 fresh players, 45 minutes. Fun score 1 to 5.
- Pass: fun score 4 or more, and 5 of 6 want to see the next region.

## Wet Jungle (weeks 41–45)

- Region twist: heavy rain raises rivers and changes paths. Rafts, ice blocks, and climbing vines are key.
- Enemy family: river snakes, mud crabs, thorn vines.
- Dungeon: "The Root Pump." Drain and raise water to move the rooms.
- Boss: a great water beast that floods the floor.

### Week 41 — Jungle blockout

- Designers: block out a river system, tall trees, flooded ruins, and the dungeon site.
- Artists: wet green look, rain effects, giant roots. Build one finished river bend.
- Programmers: river levels that rise and fall with rain.
- Test: 2 designers cross the region. Time it in dry and wet weather.
- Pass: both paths are open and fair. Water changes the route, not the fun.

### Week 42 — Tower and first 7 trials

- Designers: build the tower and trials that use water levels, rafts, and climbing plants.
- Sound designer: rain, running water, jungle birds.
- Test: 3 players find the tower and finish 4 of 7 trials.
- Pass: players use rising water as a tool at least once.

### Week 43 — Last 6 trials and side quests

- Designers: build the last 6 trials and 4 side quests.
- Writer: write 3 memories and all side quest text for the region.
- Programmers: tune rain timing and river speed.
- Test: 4 players play 30 minutes. Count trials finished and quests found.
- Pass: players finish 7 of 13 trials and find 2 side quests.

### Keep scope flat

- No new systems in these weeks. Use only the rules already built.

### Week 44 — Dungeon and enemies

- Designers: build "The Root Pump" around moving water and floating rooms.
- Programmers: river snakes, mud crabs, thorn vines, and the boss.
- Artists: enemy models, animations, and dungeon look.
- Sound designer: enemy sounds and the dungeon theme.
- Test: 4 players run the dungeon and fight the boss.
- Pass: dungeon takes 15 to 25 minutes. Boss takes 2 to 4 minutes.

### Week 45 — Jungle pass and gate

- Artists and sound: final plants, rain, light, and music.
- Designers: check rewards and pace.
- Test: 6 fresh players, 45 minutes. Fun score 1 to 5.
- Pass: fun score 4 or more, and 5 of 6 want to see the final region.

## Ash Mountain (weeks 46–50)

- Region twist: lava burns, but hot air lifts you. Brittle rock breaks. Fire is both danger and transport.
- Enemy family: lava slugs, ash birds, fire lizards.
- Dungeon: "The Cinder Heart." Cool and heat the machine to move it.
- Boss: a magma giant that reshapes the floor.

### Week 46 — Mountain blockout

- Designers: block out ash slopes, lava rivers, hot vents, and the dungeon site.
- Artists: gray and orange look, glowing lava, rising heat. Build one finished vent field.
- Programmers: lava damage, hot air lifts, drifting ash.
- Test: 2 designers cross the region. Time it and count safe paths.
- Pass: path takes about 20 minutes. Players can always find a safe route.

### Week 47 — Tower and first 7 trials

- Designers: build the tower and trials that use lava, hot air, brittle rock, and slow time.
- Sound designer: lava bubbles, deep rumble, ash wind.
- Test: 3 players find the tower and finish 4 of 7 trials.
- Pass: players use hot air to cross at least once without a hint.

### Week 48 — Last 6 trials and side quests

- Designers: build the last 6 trials and 4 side quests.
- Writer: write 3 memories and all side quest text for the region.
- Programmers: tune lava damage, hot air strength, and ash weather.
- Test: 4 players play 30 minutes. Count trials finished and quests found.
- Pass: players finish 7 of 13 trials and find 2 side quests.

### Week 49 — Dungeon and enemies

- Designers: build "The Cinder Heart" around heating and cooling the moving part.
- Programmers: lava slugs, ash birds, fire lizards, and the boss.
- Artists: enemy models, animations, and dungeon look.
- Sound designer: enemy sounds and the dungeon theme.
- Test: 4 players run the dungeon and fight the boss.
- Pass: dungeon takes 15 to 25 minutes. Boss takes 2 to 4 minutes.

### Week 50 — Mountain pass and gate

- Artists and sound: final rocks, lava, weather, light, and music.
- Designers: check rewards and pace.
- Test: 6 fresh players, 45 minutes. Fun score 1 to 5.
- Pass: fun score 4 or more. All four regions share one fun level.

## Week 51 — The center and the final dungeon

- Goal: the last place and the ending are in the game.
- Designers: build the center area. Place the final dungeon around the silent threat.
- Programmers: final boss logic, ending trigger, and ending changes based on progress.
- Writer: write the 3 center memories and the ending text.
- Artists: final place look and the threat's design.
- Sound designer: final theme and ending sounds.
- Test: 4 players who have finished 2 regions enter the center.
- Pass: the final dungeon can be entered at any time. Its difficulty feels fair.

## Week 52 — Whole world in one build

- Goal: every region connects into one playable world.
- Designers: check travel routes and views between regions.
- Programmers: fix region loading and memory use. Run full-game save tests.
- Writer: finish all text and read it for tone.
- Test: 5 fresh players play for 2 hours. Check that progress is saved and clear.
- Ask: "Where do you want to go next?"
- Pass: no blocking bugs. All 60 trials and 5 dungeons are reachable. Players always have a goal.

## Rules for the whole phase

- Use only systems already built. Freeze new features until Phase 4.
- Each region follows the same 5-week pattern. Compare gates so quality stays level.
- Test with fresh players every week. Log every problem in one shared list.
- Measure build time each region. Keep it steady or faster.
- If a region fails its gate, fix it before the next region starts.

---

# Phase 4: Polish and launch, weeks 53–64

No new content. Fix bugs, balance the game, tune speed, and test the whole game. End with launch.

## Team for this phase

- 2 designers: balance, tuning, text review.
- 2 programmers: bugs, loading, frame rate, save safety.
- 2 artists: visual fixes, effects, final cleanup.
- 1 sound designer: mix, volume levels, final sounds.
- 1 writer: text fixes, names, credits, store text.
- 1 tester: test plans, bug list, release checks. Add 3 to 4 extra testers for the long tests.

## Bug severity levels

- **Blocker:** stops play or loses progress. Fix at once.
- **High:** breaks a trial, quest, or save. Fix in the same week.
- **Medium:** wrong behavior with a workaround. Fix before launch.
- **Low:** small look or text issue. Fix if time allows.

## Week 53 — Freeze and triage

- Goal: the game stops changing and the team sees the full bug list.
- Everyone: no new features or content from this week on.
- Tester: run a full pass of the whole game. Sort every bug by severity.
- Programmers: set up a fix schedule by severity. Fix blockers today.
- Designers: write the balance targets: time to clear, death rate, stamina use, weapon wear.
- Test: full game pass. Count bugs by severity.
- Pass: zero blockers known. Every high bug has an owner and a date.

## Week 54 — Balance part 1

- Goal: movement and combat feel fair.
- Designers: tune stamina costs, climb speed, glide, damage, health, and weapon wear.
- Programmers: add balance numbers to one easy-to-edit file. No code changes for tuning.
- Test: 5 players run 3 trials and 2 fights. Track deaths and time.
- Pass: players die less than once per trial on average. No fight takes over 4 minutes.

## Week 55 — Balance part 2

- Goal: rewards, food, and bosses feel right.
- Designers: tune item drops, cooking effects, shop prices, and boss health.
- Designers: check that no tool or food makes the game too easy.
- Programmers: fix any balance bug found in the long tests.
- Test: 5 players play 2 hours from the start. Track how fast they get strong.
- Pass: players feel stronger over time, and no single item wins every fight.

## Week 56 — Speed and loading

- Goal: the game runs smoothly on the target machine.
- Programmers: cut load times, hide loads behind doors and views, fix frame rate drops.
- Programmers: reduce memory use in the busiest places. Test the center and each dungeon.
- Artists: simplify heavy effects and models that slow the game.
- Test: measure frame rate and load time in 10 busy spots on the target machine.
- Pass: steady frame rate in every normal play area. Loads stay under 5 seconds.

## Week 57 — Stability and saves

- Goal: the game never crashes or loses progress.
- Programmers: fix crashes, freeze bugs, and save bugs.
- Programmers: test save and load in every region. Test saves from older versions.
- Tester: try to break saves on purpose: quit mid-dungeon, pull power, fill all slots.
- Test: 20 save and load rounds in different spots.
- Pass: zero lost saves. Zero crashes in a 2-hour session.

## Week 58 — First hour and text

- Goal: a new player understands the game with no help.
- Designers: watch new players in the first hour. Fix every confusing spot.
- Writer: final text pass. Fix typos, unclear hints, and long lines.
- Artists: make key objects easier to see: campfires, towers, trial entrances, exits.
- Test: 5 brand-new players play the first hour alone.
- Pass: all 5 climb the tower and finish one trial without asking for help.

## Week 59 — Long-game test

- Goal: find problems that only show up late in the game.
- Tester and extra testers: play 6 to 8 hours across different routes.
- Designers: check the order of rewards and the ending changes.
- Programmers: fix all high bugs from the long test.
- Test: 6 long sessions. Track bugs, slow spots, and boring parts.
- Pass: no player gets stuck for more than 10 minutes. Every ending path works.

## Week 60 — Options and access

- Goal: more people can play the game comfortably.
- Programmers: text size, subtitle size, volume sliders, control remapping, and camera speed.
- Programmers: add an easier mode with lower damage and no weapon wear.
- Writers and artists: check all text fits at the largest text size.
- Test: 4 players who need larger text or remapped controls play 30 minutes.
- Pass: every text box is readable at the largest size. All controls can be changed.

## Week 61 — Final look and sound

- Goal: the game looks and sounds clean everywhere.
- Artists: fix visible seams, floating objects, and wrong textures.
- Sound designer: final mix. Make music, effects, and speech levels even across regions.
- Sound designer: check no sound repeats too often or cuts off.
- Test: 3 players play 45 minutes with headphones and with speakers.
- Pass: no loud spikes. All key sounds are easy to hear in busy fights.

## Week 62 — Release candidate 1

- Goal: a build that could ship.
- Team: fix blockers and high bugs only.
- Tester: full game test on all target machines. Run the full trial, dungeon, and ending list.
- Programmers: package the build. Write the release checklist.
- Test: complete the game from start to both main endings.
- Pass: zero blockers, zero high bugs open. Checklist signed by tester and leads.

## Week 63 — Release candidate 2

- Goal: the final build for launch.
- Team: fix only bugs found in candidate 1.
- Tester: rerun the failed checks and the full game test.
- Writer: finish store text, credits, and version notes.
- Programmers: prepare the launch build and a rollback plan.
- Test: repeat the release checklist on the final build.
- Pass: checklist passes on every target machine. Build is frozen.

## Week 64 — Launch and watch

- Goal: release the game and respond fast.
- Team: launch the game. Watch crash reports, saves, and player feedback daily.
- Programmers: stand ready for one hotfix within 48 hours.
- Tester: test any reported blocker at once.
- Designers: collect feedback for a future update. Do not change the game this week.
- Test: monitor for 7 days. Check crash rate and early player progress.
- Pass: crash rate stays low. No save loss reported. Hotfix is ready if needed.

## Rules for the whole phase

- No new content. Only fixes, balance, speed, and cleanup.
- Fix by severity, not by who shouts loudest.
- Keep a visible bug chart. It must go down every week.
- From week 62, only blockers and high bugs may be fixed in the build.
- Launch only when the release checklist passes.
