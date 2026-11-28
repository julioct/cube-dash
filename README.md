# Cube Dash

A one-button auto-runner for GDevelop 5, made as a first level editor for a kid who plays a lot of Geometry Dash. The cube runs right, jumps while the button is held, crashes on spikes, walls and pits, and wins at the finish line.

The first session has 3 parts: your kid builds a level, verifies it, then watches someone else play it. `MISSION.md` is their one-page brief for that. This file is for you, the adult running the session.

## What's in the repo

| Path | What |
|---|---|
| `CubeDash.json` | The GDevelop project. Open this one in GDevelop 5.6. |
| `assets/` | Images, music and sound effects, all original and made for this project |
| `MISSION.md` | The challenge, the editor moves and the measured design facts, written for the kid |

Open `CubeDash.json` from GDevelop (File, Open). There's no login and nothing to install.

## First session runbook

1. **Play `ExampleLevel` together.** Open it in the Project manager and press F4. It's 20 seconds long and has every obstacle type: single, double and triple spikes, a staircase, a pit, a pillar hop and a spike sitting on a block. Let them crash on it a few times.
2. **Build in `MyLevel`.** It opens with 3 samples (1 spike, 2 spikes, a block to jump on) and an empty stretch after them. That stretch is the canvas. The finish line is 10.4 seconds from the start.
3. **Verify.** They beat their own level. F4 starts a preview, F5 sends edits to a preview that's already running, and dragging `Player` somewhere else in the level makes the game start there.
4. **Playtest.** They press R (attempts back to 1, crash marks cleared), hand you the keyboard and stay quiet. The target is a clear in 3 to 10 attempts. The red X marks show where you died, so they know what to fix.

## How the game works

- Every object is global and shared by both scenes, split into 2 folders: "Level pieces" (what the kid places) and "Game engine (do not delete)".
- All the logic lives in one external events sheet, `GameRules`. Each scene's own events are 1 comment and a link to it, so a rule changed there changes every level.
- `MyLevel` is the kid's level and `ExampleLevel` is the finished one to learn from.
- A global `State` variable drives everything: `waiting`, `respawn`, `playing`, `crashed`, `crash pause`, `finished`, `celebrating`. Each group in `GameRules` handles one of them.
- The cube on screen (`Player`) is only a picture. The physics body is a hidden `PlayerHitbox` that the events create fresh on every attempt, which is why the cube can spin in the air without its collision box spinning.

## The MakeCode bridge

If your kid knows MakeCode Arcade, this mapping helps:

- A scene is the tilemap. Pieces go on a grid the same way.
- An object is a sprite kind. `Spike` is one kind, and every spike placed is one sprite of that kind.
- `GameRules` is the "on overlap" blocks. "If `PlayerHitbox` collides with `Spike`, crash" is the same idea as `on sprite of kind Player overlaps Spike`.

## The physics, measured

These come from gameplay tests run on the project. `MISSION.md` uses the same numbers.

| | Value |
|---|---|
| Run speed | 665 px/s, 10.4 blocks per second |
| Jump | 139 px high (2.2 blocks), 266 px long (4.2 blocks), 23 frames in the air |
| Platformer settings | max speed 665, gravity 3680, jump speed 1431, max falling speed 1920, acceleration 100000 |
| 1 beat at 125 BPM | 319 px, 5.0 blocks |

One thing to know before anyone changes these: GDevelop's platformer applies gravity twice during a jump (the jump speed goes down and the fall speed goes up, both by `gravity`). So a jump arcs as if gravity were 7360, while falling off a ledge uses 3680. Drops off ledges are a little floatier than the way down from a jump.

## Swapping the music

The music is an original 69-second loop made for this project (125 BPM, A minor).

To replace it, overwrite `assets/music.mp3` with any MP3. The game loops it and restarts it on every attempt. If you want the "5 blocks per beat" rule from `MISSION.md` to stay true, pick a track at 125 BPM.

## Later sessions

1. **A jump pad, as the first rule your kid writes.** Add a new object, then one event in `GameRules`: if `PlayerHitbox` collides with it, launch the cube up (the platformer behavior has an action to set the jump speed and simulate a jump). Small enough for one session, and the rule works in every level at once.
2. **A second level, chained to the first.** Duplicate `MyLevel`, build a new layout, and change group 6 of `GameRules` so the win screen goes to the next scene.
3. **Change the physics.** The numbers are on `PlayerHitbox`'s PlatformerObject behavior. Warn them first: every level they've already built changes with them, and a level that was fair at 10.4 blocks per second might not be at 12.

## Things to know

- Renaming a scene keeps everything working in previews, because R restarts whatever scene is running. If you ever export the game, check which scene it starts on (Project properties) after a rename.
