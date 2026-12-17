# People

`jumpto` can take you to a person by name:

```
jumpto lydia
jumpto teldryn sero
jumpto npc ulfric
```

You land about 120 units in front of them, facing them, on the floor, with a clear line and room for your body. The mod never moves, enables or changes the person.

> People are new in 0.4 and have been tried in game on 1.7.104. The plugin reading was also checked against a database of the five base plugins.

## How names are matched

The name is the one the game shows (the NPC record's name, so translations work). Matching ignores case, spaces, hyphens and apostrophes, and goes in three steps; the first step that finds anyone is used:

1. the whole name: `teldryn sero`
2. the words you typed are whole words of the name: `lydia`, `ulfric`, `teldryn`
3. the words you typed begin words of the name: `teld`, `ulf stormc`

`jumpto <text>` tries people after X,Y, places, cells, map markers, interiors by name and before a worldspace alone (see [[Places]] for the order). `jumpto npc <text>` searches only people.

With `*` and `?` the name is a pattern, new in 0.5 and not tried in game yet: `jumpto dinya*` matches Dinya Balu, `jumpto npc *balu` too, `jumpto npcs *balu` lists. One match: you go. Several: the numbered list. Searching also looks at the place a person is in (`jumpto dinya temple`), see [[Searching]].

You can also use a form ID of exactly eight hex digits, of the placed actor (the reference) or of the NPC (the base): `jumpto npc 0x00013BBF`.

## Only unique NPCs

The NPC must have the game's **unique** flag. That leaves out guards, bandits, animals and other NPCs the game places many times. If a name only matches such NPCs, the console says `jumpto: '<text>' only matches NPCs that aren't flagged unique (like guards and bandits); jumpto goes to unique NPCs`.

A few named characters are not flagged unique in the game's own data, for example Illia, Eriana and Golldir. They can't be found by name. The same goes for mod characters whose author didn't set the flag. Go to their cell or to a map marker near them instead.

## When several people match

- If there is exactly one match, or exactly one enabled, living, unique actor among them, you go there. So `jumpto cicero` and `jumpto ulfric` take you to the one that is active, although the game places Cicero three times and Ulfric four.
- Otherwise the mod prints a numbered list (since 0.5 the shared list of [[Searching]], 20 per page, `jumpto next` for more), nearest first (people in other worldspaces after those with a known distance), with the name, the place, and `(dead)` or `(disabled)`.

```
jumpto: 5 people match 'captain'; pick one with 'jumpto --N--'
  1. Captain Aldis  (person, Solitude (Tamriel -16,25))
  2. ...
```

- Pick one with `--N--`: `jumpto --2--` (the last list, whatever kind), or `jumpto npc captain --2--`. The number means the list as it was shown last.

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

Without text: every unique NPC, one line each, sorted by name; with text: those whose name matches (a pattern with `*` or `?` works), one line per person. 20 per page, `next` and `prev` for the other pages (`jumpto next` and `jumpto prev` do the same). The lines are in the shared format of [[Searching]], so `jumpto --3--` picks number 3 of the list.

## Things to know

- The base game and its DLC have 956 different names of unique NPCs. 56 of those names are on more than one actor: Cicero is placed three times, for example.
- A first name alone identifies one unique NPC for almost every unique NPC.
- The mod reads only plugin files that are in your load order, and only reads them.
