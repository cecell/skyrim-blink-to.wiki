# Searching

You often don't remember the whole name, or where a place is. `jumpto` can search for part of a name:

```
jumpto *retching*
jumpto dinya*
jumpto ivarstead inn
jumpto *skeever*
```

If one thing matches, you go there. If several match, you get a numbered list and pick one.

> **Searching is new in 0.5 and has not been tried in game yet.** The matching (wildcards, words, close spellings, ranking, paging) is checked by unit tests and against the names of the base game and its DLC, but the part that reads the live game (the interiors and their locations) has not been played. Please report what you find.

## Wildcards

- `*` stands for any text, also none.
- `?` stands for exactly one character.
- The whole name must match the pattern. `dinya*` means "starts with dinya", `*balu` "ends with balu", `*retching*` "contains retching", `the*netch` "starts with the and ends with netch".
- Case, spaces, hyphens and apostrophes are ignored, as everywhere in `jumpto` (so `*haelgas*` finds Haelga's Bunkhouse). `&` counts as "and" (`*bee & barb*`).
- A leading "The" is optional: `retching*` finds The Retching Netch.
- A pattern needs at least 2 letters besides the wildcards. `jumpto *` and `jumpto *a*` ask for more letters. (`jumpto ?` alone still prints the help.)
- A long pattern with many stars, like `*a*a*a*a*`, is not slow.

Patterns work in `jumpto <pattern>` (everything below), `jumpto npc <pattern>` and `jumpto npcs <pattern>` (people only), `jumpto places <pattern>` (places and map markers) and `jumpto listjumps <pattern>` (your saved jumps).

## What is searched

1. The built-in places ([[Places]]), and your own spots for them.
2. Your other saved jumps ([[Saved jumps]]).
3. Map markers, by the name the map shows.
4. Interior cells: the name the game shows (**The Retching Netch**) and the editor ID (`DLC2RRTheRetchingNetch`), read from the game as it is now, so mods and translations work.
5. Unique NPCs ([[People]]; the same rule as before: only NPCs with the unique flag).
6. Worldspaces, by display name and editor ID.

Exterior cells are not searched by name: the game only has them in memory while they are loaded. Use `X,Y`, or the name of a place or map marker near them.

## When you type no stars

Names that are exact still work the way they did, in this order (see [[Places]]): `X,Y`; your own spot for a place; any of your saved jumps, by its exact name; a built-in place; a cell by form ID or editor ID; a map marker; **an interior by its name** (new); a person; a worldspace.

An interior's name works as typed, with or without a leading "The": `jumpto the retching netch`, `jumpto retching netch`, `jumpto bee and barb` and `jumpto bee & barb` all go inside. Where several interiors have the same name (Hall of the Dead is the name of six, Apocrypha of several), you get a list.

If nothing matched, instead of an error the mod searches:

1. **By words.** Every word you typed has to appear in a name, an editor ID or a location, in any order. `jumpto ivarstead inn` finds the Vilemyr Inn (its editor ID is `IvarsteadVilemyrInn`, and its location is Ivarstead Vilemyr Inn); `jumpto riften bee` finds The Bee and Barb. `jumpto retching` finds The Retching Netch. Editor IDs are split into words (`IvarsteadVilemyrInn` is ivarstead vilemyr inn), and a typed word may also be inside a longer one. One result: you go there. Several: a list.
2. **By close spelling.** If still nothing, names that are one or two letters off are offered, as a list (one edit for 4 or 5 letters, two for longer text): `jumpto mnzulft` offers Mzulft. This is never an automatic jump; you pick from the list.
3. **The error.** `jumpto: nothing matches 'text' ... put stars around it: jumpto *text*`.

If you type something that looks like a regular expression (`.*beebarb.*`, `^whiterun$`), the mod adds a line saying that `*` and `?` are the wildcards, and what to type instead (`jumpto *beebarb*`). Regular expressions are not supported.

## The list

```
jumpto Hall of the Dead
jumpto: 6 interiors are called 'Hall of the Dead'; pick one with 'jumpto --N--'
  1. Hall of the Dead  (interior, Riften Hall of the Dead)
  2. Hall of the Dead  (interior, Markarth)
  3. Hall of the Dead  (interior, Whiterun)
  4. Hall of the Dead  (interior, Solitude)
  5. Hall of the Dead  (interior, House of Arkay)
  6. Hall of the Dead  (interior, Windhelm Hall of the Dead)
```

(Illustration of the format: the places in the brackets are what the base game's data gives, but this has not been seen in the game.) The bracket says what kind of thing it is, and for an interior where it is: the cell's location, or the location it belongs to, never repeating the cell's own name. That answers "I can't remember where": `The Retching Netch (interior, Raven Rock)`. With many matches the header also says which page you are on. The kinds are `place`, `your jump`, `map marker` (with its worldspace), `interior`, `person` and `worldspace`. People that are disabled are marked `(disabled)`, dead ones `(dead)`; picking a disabled person gives the usual message, and `force` goes anyway ([[People]]).

- **Pick** with `jumpto --3--`. It works on the last list, whatever kind it was (a search, `npc`, `npcs`). `jumpto <the same text> --3--` works too, as `jumpto npc <name> --3--` always did.
- **Pages**: 20 per page. `jumpto next` and `jumpto prev` turn the pages (`jumpto npcs next` still works). While a list is open, a name that is exactly "next" or "prev" is the page command. Numbers count through the whole list, not the page.
- **Order**: the best match first (the whole name, then starts with, then a whole word, then contains), then places, your jumps, map markers, interiors, people (nearest first), worldspaces, then by name.
- **Merging**: a built-in place and its own map marker are one entry; so are your own spot for a place and the place. A map marker and an interior with the same name stay separate, because they are different spots.

## Test cells

The game's data has interiors nobody can walk into: "Quick Test Cell", "Creation Club Cell", holding cells, "Magic Visuals Test Hall". The mod recognizes them by their displayed name and editor ID (a cell without any displayed name counts too) and leaves them out of every search and list. A search that matched some says so on a last line: `  3 test cells not shown`. They still work by editor ID (`jumpto DLC1DBTest`).

Real places without a door, such as Apocrypha, Azura's Star or Shalidor's Maze, are listed. A mod's interior is hidden if its displayed name says it is a test or holding cell, or if its editor ID has the word "test" in it; use the editor ID to go there.

## Things to know

- Searching an index of interiors, people and markers takes a few milliseconds. The first search of a game builds the interior list (once per loaded game); the console log says how long every search took.
- A person you have to reach by their name still needs the unique flag ([[People]]).
- Wildcards are about characters you can see; letters outside plain English are one character each.
