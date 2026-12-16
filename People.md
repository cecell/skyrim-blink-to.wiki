# People

`jumpto` can take you to a person by name:

```
jumpto lydia
jumpto teldryn sero
jumpto npc ulfric
```

You land about 120 units in front of them, facing them, on the floor, with a clear line and room for your body. The mod never moves, enables or changes the person.

> **Not tried in game yet.** People are new in 0.4. The plugin reading was checked against a database of the five base plugins, but nothing here has been tried in the game.

## How names are matched

The name is the one the game shows (the NPC record's name, so translations work). Matching ignores case, spaces, hyphens and apostrophes, and goes in three steps; the first step that finds anyone is used:

1. the whole name: `teldryn sero`
2. the words you typed are whole words of the name: `lydia`, `ulfric`, `teldryn`
3. the words you typed begin words of the name: `teld`, `ulf stormc`

`jumpto <text>` tries people after X,Y, places, cells, map markers and before a worldspace alone (see [[Places]] for the order). `jumpto npc <text>` searches only people.

You can also use a form ID of exactly eight hex digits, of the placed actor (the reference) or of the NPC (the base): `jumpto npc 0x00013BBF`.

## When several people match

- If there is exactly one match, or exactly one enabled, living, unique actor among them, you go there. So `jumpto cicero` and `jumpto ulfric` take you to the one that is active, although the game places Cicero three times and Ulfric four.
- Otherwise the mod prints a numbered list, at most 20, nearest first (people in other worldspaces after those with a known distance), with the name, the place, the distance when you are in the same worldspace or cell, and `(dead)` or `(disabled)`. It says how many more there are.

```
jumpto: 3 people match 'guard'; pick one with 'jumpto npc guard --N--'
  1. Whiterun Guard  Whiterun (Tamriel 5,-3)  210 units
  2. ...
```

- Pick one with `--N--`: `jumpto npc guard --2--`. The number means the list as it was shown last for that name.
- `nearest` takes the nearest: `jumpto npc bandit nearest` (also useful for crowds of more than 20).

## Where they are

Two sources are merged, by the reference's form ID:

- **Live:** every actor reference in memory, with its current cell and position. This wins: people walk around, follow you, or are moved by mods and quests.
- **Plugins:** the placed actors of your load order that are not in memory. A temporary actor's form does not exist until its cell loads (Teldryn Sero, Argis the Bulwark and 400 other named people are like that), so the mod reads the plugin files in the background when the game starts, with skqe (the author's plugin reader; see [[Troubleshooting]]). Only the winning override of each placement counts, and a deleted one is gone. Reading the five base plugins takes under a second; with a large load order a few seconds. If you ask before it is done the mod says so and uses the live part.

Placements of leveled actors have no name until they are loaded, so they only appear through the live part.

## Arriving

- A person in a cell that is not loaded: you go to the cell, and once it has loaded the mod looks the actor up by form ID and uses their real position, which may have changed. If they are not there (moved, dead and cleaned up, replaced by a follower mod), you stay at the placed spot and the console says `jumpto: <name> isn't here now; this is where they're placed`.
- Already in the same loaded cell: you are moved beside them, with no loading.
- Dead: you go to the body, and the console says so.
- Disabled, or in a holding cell: no jump. `jumpto: <name> isn't in the world right now (disabled); 'jumpto npc <name> force' goes to their spot anyway`. Add `force` to go anyway.
- If no clear spot is found around them, the mod looks for the nearest open spot to them.
- A person in the leftover worldspace of an open city goes by the open cities rule ([[Where you land]]); the live position wins.
- You yourself are never listed.

## Listing people

```
jumpto npcs
jumpto npcs <text>
jumpto npcs next
jumpto npcs prev
```

Without text: the unique people (not "Bandit" or "Skeleton"), one line each, sorted by name; with text: everyone whose name matches, each actor on a line. 20 per page, `next` and `prev` for the other pages.

## Things to know

- Several people share names. In the base game and its DLC there are 1,414 different names on 12,850 placed actors; "Skeleton" alone has 507 and "Bandit" 135.
- A first name alone identifies one unique NPC for almost every unique NPC.
- The mod reads only plugin files that are in your load order, and only reads them.
