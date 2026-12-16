# Where you land

This page explains what `jumpto` does after you press Enter, and how it picks where to put you. The numbers here are what the code uses at the moment. The mod is an alpha, so they may change.

## The steps of a jump

1. **The game moves you.** For an interior, the mod asks the game to put you in the cell, the way `coc` does. For an exterior, it runs the game's `cow` command for you. If you are in an interior or in a different worldspace, it first moves you to a reference inside the target worldspace (a map marker if there is one, otherwise any enabled reference in the worldspace's persistent cell), the way a door or boat would. When you have arrived, and the loading screen is gone, it waits 1.5 seconds and then runs `cow`. According to the notes in the code, this extra step is needed because plain `cow` can't enter a worldspace you haven't entered yet this session (you get a black screen and are moved back).
2. **It waits for the cell to be ready.** The cell must be loaded and have collision. Then the mod waits until the objects in the cell have had time to load their collision: at least 1.5 seconds after the cell attaches, and until no new object has loaded for 0.5 seconds. It never waits more than 8 seconds for this.
3. **It places you.** Exterior: it searches for the spot (below). Interior: you stay where the game put you. `jumpto back`: you go to the exact saved spot, 8 units higher, at the saved heading.
4. **God mode stays on until you land.** When you land, god mode goes back to how it was.

## How the spot in an exterior is chosen

The cell is 4096 units wide. The mod lays a grid over it with a point every 128 units (32 by 32 points) and sorts the points by distance from the cell's center. Starting with the nearest, at each point it:

1. Fires a ray straight down from very high above and takes the first thing the ray hits. That is the highest thing at that point: ground, or a roof, a bridge or the like. Things the player would walk through (the ray uses the player's own collision filter) are ignored.
2. Accepts the point only if:
   - the surface is not a tree,
   - it is flat enough to stand on (the surface leans less than about 45 degrees), and
   - it has room around it: nothing within 70 units in eight directions, at two heights (60 and 120 units above the surface).

The first point that passes is where you land, **40 units above** the surface. Then you fall to the ground.

If no point passes, you land on the highest surface at the point nearest the center that had any surface at all. The console tells you: `(no open spot found; this is the highest point nearest the center)`. In a crowded cell (a city, a big ruin) that can be a roof or a tree. If the cell has no surface at all you get `jumpto: no ground found in the cell; staying where the game put you`. If the cell has no collision loaded you get `jumpto: the cell has no collision loaded; staying where the game put you`.

The message after placing:

```
jumpto: placed 91 units from the cell's center, on the ground at 22464, -10304, 1203
```

(Those numbers are an example.) `on` says what you were placed on: `the ground`, `a structure`, `a tree`, `an object` or `the water`.

Because the search can fire many rays, a crowded cell can cause a short hitch.

## Water

If the cell has water, and the water surface is higher than the ground at your chosen spot, you are placed on the water surface (plus the same 40 units), and the console says `on the water`. You then fall in and swim.

Open sea far from land is different. A worldspace's grid goes much further than its land: Solstheim's covers 192 by 192 cells of sea around a small island. Jumping to open sea far from land can give a black screen, and the game may move you back to where you came from.

## Interiors

You land where the game's own `coc` would put you (the game's "center on cell" spot). There is no search. The console says `jumpto: in <cell>`.

## Saved jumps

`jumpto back` skips the search entirely. It takes you to the saved position, 8 units higher so that you are never below the floor, and turns you to the saved heading. The console says `jumpto: back at x, y, z` with the saved coordinates.

## God mode

- It is turned on at the very start of the jump, while you are still on the loading screen. So you are protected from the fall.
- It is turned off when you have landed. If god mode was already on before the jump (you used `tgm`), it stays on. The console says which:
  - `jumpto: landed; god mode off`
  - `jumpto: landed (god mode stays on, as it was before)`
- Swimming counts as landed, because in water you are never on the ground.
- If you start another jump while one is running, the original state is remembered, not the temporary one.

## Waits and timeouts

| What | Time |
| --- | --- |
| Pause after arriving in another worldspace, before moving on to the cell | 1.5 seconds |
| Wait for objects to load after the cell attaches | at least 1.5 seconds, and 0.5 seconds with nothing new loading |
| Longest wait for that | 8 seconds |
| Moving into another worldspace | gives up after 60 seconds |
| Cell to load | gives up after 60 seconds (counted from when the jump, or the move on from the worldspace, started) |
| Landing | You count as landed after 5 frames on the ground (or swimming) and at least 0.3 seconds after being placed; it gives up waiting and ends god mode after 30 seconds |

If a worldspace or cell doesn't load in time, you stay where the game put you:

```
jumpto: couldn't enter <worldspace> within 60 seconds; staying where the game put you
jumpto: the cell didn't load within 60 seconds; staying where the game put you
```

Even then, god mode stays on until the landing step ends, as above.

While a jump waits, the log file gets a status line every 2 seconds (what the game is doing, which cell, and so on). The console does not. These lines help when a jump is slow or stuck. See [[Troubleshooting]].
