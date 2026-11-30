# Session 2: invent a jump pad

Last time you built a level out of pieces that already existed. This time you make a new piece and write the rule that makes it work.

**The goal: a jump pad.** When the cube runs over it, the cube launches much higher than a normal jump.

## What you're working with

| In the project | What it is |
|---|---|
| `GameRules` | The events sheet with every rule in the game (Project manager, External events). Both levels use it, so a rule you add there works in every level. |
| `PlayerHitbox` | The invisible square that actually runs, jumps and crashes. It has the Platformer character behavior. Your rule needs this one. |
| `Player` | Only the picture of the cube. It follows `PlayerHitbox` around. |
| `Spike` | A Sprite object. Your jump pad is the same kind of object. |
| "Level pieces" folder | Global objects, so both levels can use them. Your jump pad goes here. |

Normal jump speed is 1431.

## Learn it

[![No-Code Game Logic In GDevelop](https://img.youtube.com/vi/ZDo44sQsqZs/mqdefault.jpg)](https://www.youtube.com/watch?v=ZDo44sQsqZs)

[No-Code Game Logic In GDevelop](https://www.youtube.com/watch?v=ZDo44sQsqZs) (7 min). How events work: conditions on the left, actions on the right. Watch this one first.

[![All Objects In GDevelop Explained](https://img.youtube.com/vi/L9ybto94XSU/mqdefault.jpg)](https://www.youtube.com/watch?v=L9ybto94XSU&t=51s)

[All Objects In GDevelop Explained](https://www.youtube.com/watch?v=L9ybto94XSU&t=51s), from 0:51 to 2:14. Making a Sprite object.

[![Sprite Object: In Depth Tutorial](https://img.youtube.com/vi/2eOhvUIL4vg/mqdefault.jpg)](https://www.youtube.com/watch?v=2eOhvUIL4vg&t=80s)

[Sprite Object: In Depth Tutorial](https://www.youtube.com/watch?v=2eOhvUIL4vg&t=80s), from 1:20 to 3:05. Collision masks: which part of a picture counts as touching. This video is from 2022, so the buttons look a bit different from your editor.

[![Built-In Behaviors And Synergies](https://img.youtube.com/vi/u4Vh3geYlUo/mqdefault.jpg)](https://www.youtube.com/watch?v=u4Vh3geYlUo)

[Built-In Behaviors And Synergies](https://www.youtube.com/watch?v=u4Vh3geYlUo), from 0:00 to 1:51. The Platformer character behavior that `PlayerHitbox` uses.

[![External Events, External Layouts & Global Objects](https://img.youtube.com/vi/_VUwAfD_7zQ/mqdefault.jpg)](https://www.youtube.com/watch?v=_VUwAfD_7zQ&t=64s)

[External Events, External Layouts & Global Objects](https://www.youtube.com/watch?v=_VUwAfD_7zQ&t=64s), from 1:04 to 3:19. Why `GameRules` and the level pieces work in both levels. Also from 2022.

Docs:
- [Events](https://wiki.gdevelop.io/gdevelop5/events/) and [the events editor](https://wiki.gdevelop.io/gdevelop5/interface/events-editor/)
- [External events](https://wiki.gdevelop.io/gdevelop5/interface/events-editor/external-events/) (that's what `GameRules` is)
- [Global objects](https://wiki.gdevelop.io/gdevelop5/interface/scene-editor/global-objects/)
- [Sprite: adding an image](https://wiki.gdevelop.io/gdevelop5/objects/sprite/#adding-an-image-to-the-animation)
- [Collision masks](https://wiki.gdevelop.io/gdevelop5/objects/sprite/collision-mask/)
- [Platformer behavior: changing jump height](https://wiki.gdevelop.io/gdevelop5/behaviors/platformer/#change-characters-jump-height)

## Done when

- `JumpPad` is a global object in "Level pieces" and you can drag it into either level.
- The cube launches when it runs over the pad, not when it touches the pad's side.
- Normal jumps after the pad are still normal.
- You built a level that needs the jump pad to beat, and a playtester beat it in 3 to 10 attempts.

## If you get stuck

- **The cube launches before it reaches the pad.** The whole picture counts as the pad, including the empty part. Look at the collision mask.
- **Every jump is huge after the first pad.** The jump speed you set doesn't go back to normal by itself.
