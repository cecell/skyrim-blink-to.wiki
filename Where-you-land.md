# Where you land

This page explains what `jumpto` does after you press Enter, and how it picks where to put you. The numbers here are what the code uses at the moment. The mod is an alpha, so they may change.

## The steps of a jump

1. **The game moves you.** For an interior, the mod asks the game to put you in the cell, the way `coc` does. For an exterior reached from an interior or from another worldspace (or to a known spot such as a saved jump or Raven Rock), the mod first checks that the worldspace has a cell at those coordinates (`jumpto: <worldspace> has no cell <x>,<y>` otherwise, and nothing happens). Then it hands the game one complete destination through the function the game's load doors and fast travel use. The game does one normal loading screen, including into a worldspace you have not entered yet this session. Within the worldspace you are in, the mod uses the game's `cow` command.

   *Which height is asked for.* The terrain's height isn't known before the load. A jump to a cell asks for the worldspace's default land height, which is at or below any ground: the game itself raises a player queued below loaded terrain to the terrain plus 32 units, so you end up standing on the ground, or on the sea floor. A jump to a known spot (saved jump, marker) asks for that spot, 8 units higher. If you fall below such a spot while it loads (the floor's collision is not loaded yet), you are put back, at most 4 times.

   *Older way.* This direct move is used on game 1.6.1130 and later, and only if the game's code is what the mod expects. Otherwise (Special Edition, other versions) it works the old way: from an interior or another worldspace it first moves you to a reference inside the target worldspace (a map marker if there is one, otherwise any enabled reference in the worldspace's persistent cell), the way a door or boat would, waits 1.5 seconds after you arrive, and then runs `cow`. That is needed because plain `cow` can't enter a worldspace you haven't entered yet this session (black screen, then back). The log says which way a jump used.

   **Not tried in game yet.** The direct move was worked out from the game's code and from the way another mod uses it for doors. It has not been tried in game in this mod.
2. **It waits for the cell to be ready.** The cell must be loaded and have collision. Then the mod waits until the objects in the cell have had time to load their collision: at least 1.5 seconds after the cell attaches, and until no new object has loaded for 0.5 seconds. It never waits more than 8 seconds for this.
3. **It places you.** Exterior: it searches for the spot (below). Interior: you stay where the game put you. `jumpto back` and a worldspace given alone (Raven Rock and the like): you go to the exact spot, 8 units higher, at the saved heading.
4. **God mode stays on until you land.** When you land, god mode goes back to how it was.

If the cell has not loaded within 30 seconds (60 in the older way), the mod says so and takes you back to where you started, with the same kind of move, once. If that does not arrive either, you stay where you are.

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

If the cell has water, and the water surface is higher than the ground at your chosen spot, you are placed on the water surface (plus the same 40 units), and the console says `on the water`. You then fall in and swim. A cell that has water but no height of its own uses the worldspace's default water height.

**Open sea.** A worldspace's grid goes much further than its land: Solstheim's covers 192 by 192 cells (-64 to 127) of sea around a small island. From the game's data every one of those squares has a cell and a land record, so a jump to open sea such as `5,-3:DLC2SolstheimWorld` should load, and you land on the water. If you were placed on water and the cell holds no objects at all, the console adds `jumpto: this looks like open sea`. A cell with no ground at all but with water puts you on the water too (`no ground in this cell; placed on the water`). Squares that have no cell at all are refused before the jump (`has no cell`). This has not been tried in game yet.

## Open cities mods

In vanilla, each walled city is its own worldspace and you reach it through a gate in Tamriel. "Open Cities Skyrim" and "SR Exterior Cities" put the city into Tamriel and leave the city worldspace as an empty leftover. The mod does not look at plugin names: for each of the five cities it looks at the gate door in Tamriel as the game has it now. A gate works only if it exists, is not deleted or disabled, has teleport data whose linked door stands in the city's worldspace, and stands within 1000 units of the outside arrival marker. Open Cities Skyrim removes the gate's teleport data. Exterior Cities moves the gate 2,000 to 10,000 units underground. If no gate of the city works, the city is open. Solitude has two gates (a quest swaps which one is enabled); the enabled one counts.

For an open city, every way of naming its worldspace (the city alone, `X,Y:WhiterunWorld`, a cell in it, `jumpto back` to a spot saved there) takes you to the same position in Tamriel, since the two share coordinates. The console says `jumpto: <city> is an open city in this game; going to its place in Tamriel`. A point (the gate marker, a saved spot) is checked after the cell has loaded: if it is buried or blocked now, you are put on the nearest open spot to that point, not to the cell's center.

**Neither open cities mod has been tested in game.** The decision was made from the mods' records only.

A jump saved in Tamriel while an open cities mod was on, used after you removed the mod, lands in the empty distant version of the city. The mod does not try to fix that.

## Interiors

You land where the game's own `coc` would put you (the game's "center on cell" spot). There is no search. The console says `jumpto: in <cell>`.

## Saved jumps

`jumpto back` skips the search entirely. It takes you to the saved position, 8 units higher so that you are never below the floor, and turns you to the saved heading. The console says `jumpto: at x, y, z` with the saved coordinates.

## God mode

- It is turned on at the very start of the jump, while you are still on the loading screen. So you are protected from the fall.
- It is turned off when you have landed. If god mode was already on before the jump (you used `tgm`), it stays on. The console says which:
  - `jumpto: landed; god mode off`
  - `jumpto: landed (god mode stays on, as it was before)`
- Swimming counts as landed, because in water you are never on the ground.
- If you start another jump while one is running, the original state is remembered, not the temporary one.
- After a jump that failed (see the timeouts below) god mode is not kept for the normal 30 seconds: it ends as soon as you are safely on the ground or swimming, and in any case within 3 seconds.
- If you load a save or start a new game while a jump is running, the jump is dropped and god mode is put back to what it was, so it can never carry over into another save.

## Waits and timeouts

| What | Time |
| --- | --- |
| Pause after arriving in another worldspace, before moving on to the cell | 1.5 seconds |
| Wait for objects to load after the cell attaches | at least 1.5 seconds, and 0.5 seconds with nothing new loading |
| Longest wait for that | 8 seconds |
| Moving into another worldspace (older way) | gives up after 60 seconds |
| Cell to load, direct move | gives up after 30 seconds, then returns you to where you started |
| Cell to load, older way | gives up after 60 seconds (counted from when the jump, or the move on from the worldspace, started) |
| Landing | You count as landed after 5 frames on the ground (or swimming) and at least 0.3 seconds after being placed; it gives up waiting and ends god mode after 30 seconds (3 seconds after a failed jump) |

If a cell doesn't load in time, the console says so and the mod takes you back to where you started:

```
jumpto: the cell didn't load within 30 seconds; taking you back to where you started
```

If the way back fails too, or on the older way, you stay where the game put you:

```
jumpto: the cell didn't load within 30 seconds (and couldn't take you back either); staying where the game put you
jumpto: couldn't enter <worldspace> within 60 seconds; staying where the game put you
jumpto: the cell didn't load within 60 seconds; staying where the game put you
```

God mode ends within 3 seconds after any of these.

While a jump waits, the log file gets a status line every 2 seconds (what the game is doing, which cell, and so on). The console does not. These lines help when a jump is slow or stuck. See [[Troubleshooting]].
