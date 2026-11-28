# Mission: Verified

You build a level. Somebody else plays it. They have to beat it, but not on the first try.

## The challenge

1. Build a level in `MyLevel` that's at least 10 seconds long. The finish line is already 10 seconds away, so keep it there or move it further right.
2. Verify it. Beat it yourself before anyone else plays it, same rule as uploading a level in Geometry Dash.
3. Hand over the keyboard. No hints, no talking. **Your playtester has to beat it in 3 to 10 attempts.**

Beaten on the first try? Too easy. They give up? Too unfair. Either way you fix the level, not the player.

## 6 editor moves

1. **Open your level.** In the Project manager, click `MyLevel` under Scenes.
2. **Add a piece.** Drag `Block`, `Spike` or `Ground` from the "Level pieces" folder into the scene. It snaps to the 64-pixel grid, and one grid square is one block.
3. **Stretch a Block.** Click it and drag its handles to make floors, pillars and stairs.
4. **Copy it.** Ctrl+C, then Ctrl+V. Ctrl+Z undoes a mistake.
5. **Delete it.** Click it and press Delete.
6. **Play it.** Press F4 (the Preview button). If the preview is already open, F5 sends your changes to it.

## Design facts

I measured all of these in the game, frame by frame. The game runs at 60 frames per second.

- **The cube runs 10.4 blocks per second.** A jump is about 4 blocks long and 2 blocks high, and it's in the air for 23 frames.
- **1 spike is easy, 2 is medium, 3 is hard.** You can press anywhere in a 14-frame window to clear 1 spike, an 8-frame window for 2, and only a 3-frame window for 3. Use the triple spike once, if at all.
- **Pits up to 4 blocks wide.** A 3-block pit gives you 13 frames, 4 blocks gives you 7, and 5 blocks gives you exactly 1. Nobody will beat a 5-block pit.
- **Steps up to 2 blocks tall.** You can jump onto a 1-block step easily (17 frames) and a 2-block step if you time it (6 frames). 3 blocks is a wall.
- **Hitting the side of a block crashes you,** the same as a spike. Landing on top is fine.
- **Holding the button jumps again every time you land.** Steps 4 blocks wide climb themselves while you hold.
- **Obstacles 5 blocks apart line up with the beat.** The music is 125 BPM, and the cube runs 5 blocks per beat.
- **Spikes can hang from a ceiling.** Set a Spike's angle to 180 and put it under a Block. Running under it is safe; jumping into it crashes.

To make a pit, shorten the `Ground` and put a second `Ground` piece after the gap.

## Tester tricks

- **Practice the hard part.** Drag `Player` to the middle of your level and the game starts there (a start position). Drag it back when you're done.
- **H shows hitboxes.** The cube's real hitbox is a square. A spike only kills from the small box at its bottom center.
- **Red X marks show where attempts ended.** If they pile up in one spot, that spot is the problem.

## The playtest

1. Press R. The attempt counter goes back to 1 and the X marks disappear.
2. Hand over the keyboard and say nothing.
3. When they finish, the win screen shows how many attempts it took.
4. Look at the X marks, fix your level, and find another tester.

## 2 rules

- Only touch the pieces in "Level pieces". Everything in "Game engine (do not delete)" makes the game work.
- Never delete `Player`, `Finish` or `Ground`. You can move them, stretch them and add more.

## Make it yours

- Change the background color: right-click `MyLevel` in the Project manager, choose "Edit scene properties", and pick a new color. The blocks and ground are see-through, so the whole level changes color with it.
- Redraw the cube: double-click `Player` in the objects list and edit its picture with Piskel.
- Rename your level: right-click `MyLevel` in the Project manager and choose "Rename".

Stuck for ideas? Play `ExampleLevel`. It has every obstacle in this list, and every idea in it is yours to steal.
