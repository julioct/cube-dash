# Session 1: build a level someone else has to beat

You build a level. Somebody else plays it. They have to beat it, but not on the first try.

**Your playtester has to beat your level in 3 to 10 attempts.** First try means it's too easy. If they give up, it's too unfair. Either way, you fix the level.

## What you're working with

| In the project | What it is |
|---|---|
| `ExampleLevel` | A finished 20-second level with every kind of obstacle. Play it first and steal ideas from it. |
| `MyLevel` | Your level. 3 sample obstacles, then empty ground up to the finish line, 10 seconds in. |
| "Level pieces" folder | `Block`, `Spike`, `Ground`, `Finish` and `Player`. Build with these. 1 grid square is 1 block. |
| "Game engine (do not delete)" folder | Everything that makes the game work. Don't touch it. |

Never delete `Player`, `Finish` or `Ground`. You can move them, stretch them and add more.

## Learn the editor

[![Get Familiar With GDevelop: Engine Layout](https://img.youtube.com/vi/OsPTdjhqur8/mqdefault.jpg)](https://www.youtube.com/watch?v=OsPTdjhqur8)

[Get Familiar With GDevelop: Engine Layout](https://www.youtube.com/watch?v=OsPTdjhqur8) (5 min). The first 3 minutes cover the scene editor, which is all you need today.

Docs:
- [The scene editor](https://wiki.gdevelop.io/gdevelop5/interface/scene-editor/): adding pieces, moving and resizing them, the grid
- [Previewing your game](https://wiki.gdevelop.io/gdevelop5/interface/preview/): F4 starts it, F5 sends your changes to a preview that's already open

## What fits in a jump

These are measured from this game.

- A jump is about 4 blocks long and 2 blocks high.
- 1 spike is easy, 2 is medium, 3 is hard. Use 3 once, if at all.
- Pits can be up to 4 blocks wide. Nobody will clear 5. (A pit is a gap between 2 `Ground` pieces.)
- Steps can be up to 2 blocks tall. 3 is a wall.
- Running into the side of a block crashes you. Landing on top is fine.
- A spike turned to angle 180 under a block hangs from the ceiling.
- Obstacles 5 blocks apart match the beat of the music.

## Game controls for testing

| Key | What it does |
|---|---|
| Space or mouse button | Jump (hold to keep jumping) |
| R | Restart: attempts go back to 1, crash marks disappear |
| H | Show hitboxes |

Where you put `Player` in the editor is where the game starts. Move it to the middle of your level to practice a hard part, then move it back.

## Done when

1. You've beaten your own level. Same rule as uploading a level in Geometry Dash.
2. You press R, hand the keyboard to someone else and say nothing.
3. They beat it in 3 to 10 attempts. The red X marks show where they crashed, so you know what to fix.

## Make it yours

Change the background color, redraw the cube, rename your level, or replace `assets/music.mp3` with your own MP3 (pick one at 125 BPM to keep the 5-blocks-per-beat rule).
