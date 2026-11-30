# Session 3: invent a speed portal

In session 2 you made a piece that changes how the cube jumps. This time you make one that changes how fast it runs, like the speed portals in Geometry Dash.

**The goal: a speed portal.** When the cube runs through it, the cube speeds up (or slows down) for the rest of the attempt.

## What you're working with

| In the project | What it is |
|---|---|
| `PlayerHitbox` | Its Platformer character behavior has the settings below. Changing them with an event only lasts until the next crash: every attempt starts with a fresh `PlayerHitbox`. |
| `GameRules` | Where your jump pad rule is. The portal rule goes here too. |
| "Level pieces" folder | Where `SpeedPortal` goes, so both levels can use it. |

| Setting on `PlayerHitbox` | Now | What it does |
|---|---|---|
| Max speed | 665 | How fast the cube runs (10.4 blocks per second) |
| Jump speed | 1431 | How hard it jumps |
| Gravity | 3680 | How fast it falls |
| Max falling speed | 1920 | The fastest it can fall |
| Acceleration | 100000 | Keep it high so speed changes happen right away |

The music is 125 BPM. At 665 the cube runs 5 blocks per beat.

## Learn it

You already know how to make a piece and write a rule from session 2. The new part is the speed.

[![Platform(er): In Depth Tutorial](https://img.youtube.com/vi/V0d93elLHkQ/mqdefault.jpg)](https://www.youtube.com/watch?v=V0d93elLHkQ&t=17s)

[Platform(er): In Depth Tutorial](https://www.youtube.com/watch?v=V0d93elLHkQ&t=17s), from 0:17 to 3:58. What each platformer setting does. From 2022, so the editor looks a bit different.

[![Variables In GDevelop Explained](https://img.youtube.com/vi/ZZmsSUokbtg/mqdefault.jpg)](https://www.youtube.com/watch?v=ZZmsSUokbtg&t=338s)

[Variables In GDevelop Explained](https://www.youtube.com/watch?v=ZZmsSUokbtg&t=338s), from 5:38 to 9:44. Instance variables, for the bonus challenge.

Docs:
- [Platformer behavior](https://wiki.gdevelop.io/gdevelop5/behaviors/platformer/)
- [Instance variables](https://wiki.gdevelop.io/gdevelop5/all-features/variables/instance-variables/)

## Done when

- `SpeedPortal` is a global object in "Level pieces".
- Running through it changes the cube's speed, and the next attempt starts at normal speed again.
- You built a level with a fast part, and a playtester beat it in 3 to 10 attempts.

## Things to find out

Your "what fits in a jump" facts from session 1 are only true at normal speed. After a portal, measure them again:

- How long is a jump now? Does the height change too?
- How wide a pit can you clear?
- How far apart do obstacles need to be to match the beat?

## Bonus: one portal, any speed

Geometry Dash has a different portal for each speed. You can do it with a single `SpeedPortal` object: give each portal you place its own speed in an instance variable, and make the rule use that number. Then a slow portal and a fast portal are the same piece with different numbers.

## Something weird to know

GDevelop uses gravity twice during a jump: it slows the cube on the way up and speeds it up on the way down. Falling off a ledge only uses it once. So falling off a ledge feels a bit floatier than coming down from a jump.
