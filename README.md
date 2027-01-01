# Breath of the Wild

An open-world adventure game in the spirit of Zelda: Breath of the Wild, where you can go anywhere and solve problems with the world itself.

**Status:** Phase 0 white-room prototype. One gray room and one short trial. Walk, climb, glide, use a magnet, use fire, fight one guard, and hear simple sound.

## What is here

- [White-room prototype](white-room/index.html): a playable single-file prototype. Open it in a browser. Use the keyboard.
- [White-room production plan](docs/white-room-plan.md): game summary, pillars, tools and rules, team, and the full 64-week build plan in five phases (Phase 0 to Phase 4).

## Play the prototype

Play online: https://dcminer-80.github.io/breath-of-the-wild/

You can also open `white-room/index.html` in a web browser. No install and no server needed.

| Key | Action |
|---|---|
| A / D | Move left and right |
| W or Space | Jump |
| E | Hold near a wall to climb. W / S go up or down. Space jumps off. |
| Space | Hold in the air to glide |
| F | Grab or drop the metal box with the magnet |
| G | Near the brazier: take fire. With a flame: set fire to grass, thorns, or wood in front of you. With a flame near the guard: set him on fire. |
| J | Attack. A hit from behind while the guard is calm is a sneak hit. |
| M | Turn sound on or off |
| R | Reset the room |

## Goals

- **High ledge:** climb the tall wall, glide across the gap, and reach the high ledge.
- **Box shelf (bonus):** pull the metal box under the high shelf, stand on it, and jump onto the shelf.
- **Fire ledge:** take fire at the brazier, light the grass, wait for the thorns and the wood door to burn away, then light the tall grass under the fire ledge. Jump and hold Space to ride the hot air up.
- **Trial:** walk right past the fire ledge to the sign "TRIAL". Climb the block, pull the metal box onto the floor plate to open the gate, get past the guard, and reach the exit.

Climbing and gliding use stamina. The ring above the player shows it.
A taken flame lasts 25 seconds. The bar above the player shows the time left.
You have three hearts. They show at the top right.

## Fire rules (week 4)

- Fire spreads on grass and wood. A burning patch lights its neighbors after a short time.
- Grass, thorns, and wood burn out after a few seconds. Burnt thorns and burnt wood can be passed.
- Burning things make hot air. Hot air lifts the open glider while you are above the fire.

## Trial and guard (week 5)

- The trial is a short room at the right end of the world. It has a short climb, a box puzzle, a gate, one guard, water, and an exit.
- The timer starts when you enter the trial. It stops when you reach the exit. The time shows at the top right, and the result shows in the banner.
- Pull the metal box onto the floor plate to open the gate. If the box leaves the plate, the gate closes again.
- The guard walks back and forth. The yellow cone shows what he can see. He also hears running steps or jumps close by.
- A hit from behind while the guard is calm is a sneak hit. It defeats him in one hit. A hit from the front takes three hits.
- A guard hit takes one heart and knocks you back. If you lose all hearts, the room resets.
- The guard is afraid of fire. A carried flame makes him back away. Press G with a flame next to him to set him on fire.
- The guard does not go into water. Water slows you down and puts out your carried flame.

## Sound

The prototype makes its own simple sounds in the browser. It needs no sound files.

- Steps when you walk on the ground.
- Fire crackle when a fire burns or when you carry a flame.
- Wind in the room. The wind gets louder when you glide and in hot air.
- A burn-out sound when a burning thing turns to ash.
- A short chime when you reach a goal.
- An alert tone when the guard sees or hears you.
- A hit thud when a strike lands.
- A splash when you step into water.

Sound starts after you press a key. Press M to turn it on or off.

## Plan at a glance

| Phase | Weeks | Goal |
|---|---|---|
| Phase 0: White room | 1-6 | Prove moving and solving puzzles is fun in a gray box. |
| Phase 1: Vertical slice | 7-16 | One small area that feels like the final game for 30 minutes. |
| Phase 2: Systems complete | 17-28 | Finish all tools, rules, and build tools. Build one full region. |
| Phase 3: Content build | 29-52 | Build the other 4 regions, 52 trials, 4 dungeons, story, and quests. |
| Phase 4: Polish and launch | 53-64 | Balance, fix bugs, tune speed, test, and launch. |

## What is in the prototype so far

Weeks 1 to 5 of the plan are built: walk, jump, climb, stamina, glide, the magnet, fire, and one short trial with one guard. Simple sound is also in.
Fire spreads on grass and wood. Hot air lifts the glider.
The guard has sight and hearing, a sneak hit, and reacts to fire and water.
Week 6 (combine and judge) is next.

## License

This project is licensed under the [MIT License](LICENSE).
