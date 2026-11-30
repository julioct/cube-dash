# Cube Dash

A one-button auto-runner made in GDevelop 5. The cube runs right on its own, and you hold Space (or the mouse button) to jump. Spikes, the side of a block and pits all crash you. Reach the finish line to win.

## Open it

1. Install [GDevelop 5](https://gdevelop.io) (version 5.6 or newer).
2. File, Open, then pick `CubeDash.json` from this folder.
3. In the Project manager, open `ExampleLevel` and press F4 to play.

## Sessions

Do these in order, one per session:

1. [Session 1: build a level someone else has to beat](session1.md)
2. [Session 2: invent a jump pad](session2.md)
3. [Session 3: invent a speed portal](session3.md)

## What's in here

| Path | What |
|---|---|
| `CubeDash.json` | The game. This is the file GDevelop opens. |
| `assets/` | Pictures, music and sound effects |
| `session1.md` to `session3.md` | What to do in each session |

## Save your work

Your levels are saved inside `CubeDash.json`. After every session, commit it:

```
git add CubeDash.json
git commit -m "Session 1 level"
```

If something breaks and Ctrl+Z can't fix it, `git restore CubeDash.json` brings back your last commit.
