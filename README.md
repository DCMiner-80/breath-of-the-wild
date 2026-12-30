# Breath of the Wild

An open-world adventure game in the spirit of Zelda: Breath of the Wild, where you can go anywhere and solve problems with the world itself.

**Status:** Phase 0 white-room prototype. One gray room. Walk, climb, glide, use a magnet, use fire, and hear simple sound.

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
| G | Near the brazier: take fire. With a flame: set fire to grass, thorns, or wood in front of you. |
| M | Turn sound on or off |
| R | Reset the room |

## Goals

- **High ledge:** climb the tall wall, glide across the gap, and reach the high ledge.
- **Box shelf (bonus):** pull the metal box under the high shelf, stand on it, and jump onto the shelf.
- **Fire ledge:** take fire at the brazier, light the grass, wait for the thorns and the wood door to burn away, then light the tall grass under the fire ledge. Jump and hold Space to ride the hot air up.

Climbing and gliding use stamina. The ring above the player shows it.
A taken flame lasts 25 seconds. The bar above the player shows the time left.

## Fire rules (week 4)

- Fire spreads on grass and wood. A burning patch lights its neighbors after a short time.
- Grass, thorns, and wood burn out after a few seconds. Burnt thorns and burnt wood can be passed.
- Burning things make hot air. Hot air lifts the open glider while you are above the fire.

## Sound

The prototype makes its own simple sounds in the browser. It needs no sound files.

- Steps when you walk on the ground.
- Fire crackle when a fire burns or when you carry a flame.
- Wind in the room. The wind gets louder when you glide and in hot air.
- A burn-out sound when a burning thing turns to ash.
- A short chime when you reach a goal.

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

Weeks 1 to 4 of the plan are built: walk, jump, climb, stamina, glide, the magnet, and fire. Simple sound is also in.
Fire spreads on grass and wood. Hot air lifts the glider.
Week 5 (one enemy and one short trial) is next. Enemies and the trial are not built yet.

## License

This project is licensed under the [MIT License](LICENSE).
