# Command reference

Everything starts with `jumpto`, typed in the console. The word `jumpto` and all the sub-commands (`whereami`, `save`, `back`, `listjumps`, `showjump`, `deletejump`, `removejump`, `places`, `reset`, `npc`, `npcs`, `next`, `prev`, `help`) can be written in any case.

Every message the mod prints appears in the console and is also written to the log file (see [[Troubleshooting]]). Messages start with `jumpto:`. Most sample output below uses invented values. Those are marked as examples.

You need a loaded game. On the main menu you get `jumpto: load a game first`.

Quick list:

| Command | What it does |
| --- | --- |
| `jumpto X,Y[:worldspace]` | go to an exterior cell by grid coordinates |
| `jumpto <cell>[:worldspace]` | go to a cell by form ID or editor ID |
| `jumpto <place>` | go to a place by its name: `whiterun`, `winterhold`, `raven rock`, or any map marker's name (see [[Places]]) |
| `jumpto <interior>` | go inside an interior by its displayed name (`the retching netch`, `bee and barb`) or editor ID |
| `jumpto <person>` | go to a person by name (see [[People]]) |
| `jumpto *text*` | search (new in 0.5): `*` any text, `?` one character; one match goes, several give a numbered list (see [[Searching]]) |
| `jumpto --3--` | pick number 3 of the last list; `jumpto <same text> --3--` works too |
| `jumpto next` / `jumpto prev` | turn the pages of the last list |
| `jumpto npc <name> [--N--] [force]` | go to a unique NPC; `--N--` picks from the list, `force` goes even if they are disabled |
| `jumpto npcs [text]` | list people, 20 per page; `next` and `prev` (the text may have `*` and `?`) |
| `jumpto places [text]` | list the built-in places, and map markers matching text (the text may have `*` and `?`) |
| `jumpto reset <place>` | give a place back its default spot |
| `jumpto reset all` | give every overridden place back its default |
| `jumpto <worldspace>` | go to a worldspace without naming a cell: Raven Rock, Whiterun's gate, a city gate, an entrance |
| `jumpto whereami` | show where you are |
| `jumpto save <name>` | remember where you are |
| `jumpto back <name>` | go back to a saved spot |
| `jumpto listjumps [text]` | list saved jumps (the text may have `*` and `?`) |
| `jumpto showjump <name>` | show where a saved jump is |
| `jumpto deletejump <name>` | forget a saved jump (also `removejump`) |
| `jumpto help` | show the syntax |

`jumpto deletejump <name>` removes a saved jump. See [[Saved jumps]].

## Writing form IDs, coordinates and worldspaces

**Form IDs** are 1 to 8 hex digits, in any case, with or without `0x`. All of these mean the same form: `3C`, `3c`, `0000003C`, `0x3c`, `0x0000003C`. Nothing else is accepted (no `-`, no `+`, no spaces inside).

A form ID includes the load order slot of its plugin, so the same mod's form can have a different ID on another setup. Vanilla forms (for example `000133C6`) are the same everywhere. Editor IDs don't have this problem.

**Coordinates** are two whole numbers separated by a comma, the same grid numbers `cow` and the map use. Each must be from -1000 to 1000. Spaces around the numbers are fine: `5,-3` and ` 5 , -3 ` are the same. Decimals are not accepted.

**Worldspace**: a form ID or an editor ID, after a colon. Example: `5,-3:Tamriel` or `5,-3:0x3C`. Worldspace editor IDs and interior cell editor IDs are matched ignoring case. Spaces around the colon are fine.

## Go by coordinates

```
jumpto X,Y
jumpto X,Y:worldspace
```

Goes to the exterior cell at grid position X,Y.

- **Without a worldspace**, X,Y is taken in the worldspace you are standing in. If you are in an interior, it is taken in Tamriel (form ID `0000003C`).
- **With a worldspace**, X,Y is taken in that worldspace, even if it is a different one from where you are (for example Solstheim).

Examples:

```
jumpto 5,-3
jumpto 5,-3:Tamriel
jumpto 5,-3:0x3C
jumpto 12,5:DLC2SolstheimWorld
```

Sample output (position numbers are an example):

```
jumpto: going to Tamriel cell 5,-3
jumpto: placed 91 units from the cell's center, on the ground at 22464, -10304, 1203
jumpto: landed; god mode off
```

A name followed by a quoted name, such as `WhiterunBanneredMare "The Bannered Mare"`, means the form has an editor ID and a display name. If it has no editor ID, its 8-digit form ID is shown instead.

The second line says how far you ended up from the cell's center, what you are standing on (`the ground`, `a structure`, `a tree`, `an object` or `the water`), and your coordinates. If no open spot was found it adds `(no open spot found; this is the highest point nearest the center)`. See [[Where you land]].

**How you get there.** From an interior or from another worldspace, the mod hands the game one complete destination (the cell's center in that worldspace) through the same function the game uses for load doors and fast travel. The game then does one normal loading screen, including into a worldspace you have not been in yet this session. Within the worldspace you are already in, it uses the game's `cow` command. Before the jump starts the mod checks:

- If the worldspace has no cell at those coordinates the jump does not start: `jumpto: <worldspace> has no cell <x>,<y>`. (Solstheim's grid, for example, runs from -64 to 127, with open sea at the edges; beyond that there are no cells.)
- On game versions where this method has not been checked (anything before 1.6.1130, or if the game's code is not what the mod expects), the older way is used: the mod first moves you to a reference inside the target worldspace, waits, then runs `cow`. The log says which way was used. See [[Where you land]].

The log file records the waiting progress every 2 seconds; the console does not.

If the cell does not load within 30 seconds, you are taken back to where you started (once). See [[Where you land]].

Problems with this form:

- `jumpto: <worldspace> has no cell <x>,<y>` (the worldspace has no such cell: pick coordinates inside its grid)
- `jumpto: no worldspace has the form ID or editor ID 'xyz'` (the part after the colon wasn't found)
- `jumpto: nothing after ':' (a worldspace form ID or editor ID)` (you typed a colon and nothing after it)
- `jumpto: worldspace 00012345 has no editor ID, which the game needs to move you there`

## Go to a place by name

```
jumpto whiterun
jumpto raven-rock
jumpto bleak falls barrow
```

Places have their own page: [[Places]]. In short: the five cities take you just inside the gate, the towns and villages to their map marker's fast travel target, any other map marker by its displayed name to its fast travel target. Names ignore case, spaces, hyphens and apostrophes. `jumpto save <place name>` makes your own spot for the place, `jumpto reset <place name>` brings the default back.

Order in which `jumpto <text>` is tried: X,Y; your own spot for a place; one of your saved jumps by its exact name; a built-in place; a cell by form ID or editor ID; a map marker by name; an interior by its displayed name; a person by name; a worldspace alone. If nothing matches, the text is searched by its words, then by close spellings (see [[Searching]]). Text with `*` or `?` goes straight to the search.

Messages: `jumpto: going to <place>`, `jumpto: using your own '<name>'`, `jumpto: <place> is in <plugin>, which isn't loaded`, `jumpto: there is also a marker called '<name>' in <worldspace> (<form ID>)`.

## Search

```
jumpto *retching*
jumpto dinya*
jumpto ivarstead inn
jumpto --3--
jumpto next
jumpto prev
```

New in 0.5, not tried in game yet. `*` is any text (also none), `?` exactly one character; the whole name must match; case, spaces, hyphens and apostrophes are ignored, `&` is "and", a leading "The" is optional. Places, your saved jumps, map markers, interiors (displayed name and editor ID), unique people and worldspaces are searched. One match: you go there. Several: a numbered list, 20 per page, each line with its kind and where it is, like `  1. The Retching Netch  (interior, Raven Rock)`. `jumpto --3--` picks number 3 of the last list (also after `npc` or `npcs`), `jumpto next` and `jumpto prev` turn the pages. Test cells (judged by their names) are left out and counted on a last line. Everything is on [[Searching]].

Messages: `jumpto: <N> matches for '<text>'; pick one with 'jumpto --N--'`, `jumpto: <N> interiors are called '<text>'; ...`, `jumpto: nothing is called '<text>'. Did you mean one of these; ...`, `jumpto: '<text>' is too short to search; give at least 2 letters of the name, like jumpto *netch*`, `jumpto: nothing matches '<text>'`, `jumpto: there is no number <N>; the list has <M>`, `jumpto: there is no list to pick from; search first, like jumpto *netch*`, `  <N> test cells not shown`.

## npc and npcs

```
jumpto npc <name>
jumpto npc <name> --N--
jumpto npc <name> force
jumpto npc <8-digit form ID>
jumpto npcs [text]
jumpto npcs next
jumpto npcs prev
```

`jumpto <name>` does the same as `jumpto npc <name>` when nothing earlier in the order matches; `npc` searches only people. Several people matching give a numbered list (the shared list of [[Searching]]); `--N--` picks one, also as `jumpto --N--`; `force` goes to a disabled person's spot. With `*` or `?` (`jumpto npc dinya*`, `jumpto npcs *balu`) the name is a pattern. `npcs` lists them, 20 per page. Only NPCs with the unique flag are found. Everything about matching, arriving and the messages is on [[People]].

Messages: `jumpto: <name> is in <place>`, `jumpto: <N> people match '<text>'; pick one with 'jumpto --N--'`, `jumpto: there is no number <N>; the list has <M>`, `jumpto: nobody is called '<text>' (jumpto npcs <text> lists matching people)`, `jumpto: <name> isn't in the world right now (disabled); ...`, `jumpto: <name> isn't here now; this is where they're placed`, `jumpto: beside <name> (...)`.

## places

```
jumpto places
jumpto places <text>
```

Lists the built-in places in groups, with `(yours)` after those you have overridden, and says that any map marker name works. With text, only the places whose name contains it, and also the map markers whose name contains it (at most 40, then `... and N more`). With `*` or `?` in the text, a numbered list of the matching places and map markers instead (see [[Searching]]).

## reset

```
jumpto reset <place>
jumpto reset all
```

`reset <place>` removes your own spot for the place: `jumpto: '<name>' is back to the default`; with none: `jumpto: '<name>' already uses the default`; for a name that is not a place: `jumpto: '<name>' isn't a place name (jumpto places); jumpto deletejump is for other saved jumps`.

`reset all` reverts every overridden place and nothing else. The first run only lists the spots it would delete; run it again as the very next jumpto command to do it. See [[Places]].

## Go to a worldspace without naming a cell

```
jumpto <worldspace>
jumpto :<worldspace>
```

If what you type is not X,Y and no cell has that name, but a worldspace does (editor ID or form ID), you are taken to the place that stands for that worldspace. `jumpto :DLC2SolstheimWorld` and `jumpto DLC2SolstheimWorld` do the same. A cell that has the same editor ID as your text still wins over a worldspace.

| Worldspace | Where you go |
| --- | --- |
| Solstheim (`DLC2SolstheimWorld`) | Raven Rock: the position and heading of the Raven Rock fast travel marker, read from the game as it is now (the vanilla spot if it is missing). You go there even if you are already on Solstheim. Message: `jumpto: no cell given; going to Raven Rock` |
| Tamriel | in front of Whiterun's gate, facing the gate. The spot is the outside arrival marker of Whiterun's city-side door (the vanilla spot if the door or its link is missing, or the marker is more than 1000 units from it) |
| `WhiterunWorld`, `SolitudeWorld`, `WindhelmWorld`, `RiftenWorld`, `MarkarthWorld` | just inside the city's gate: the arrival marker of the Tamriel-side gate door (for Solitude, the one of its two gates that is enabled). If the city is open, see [[Where you land]] ("Open cities mods") |
| any other worldspace (also from mods) | its entrance: the arrival marker of a load door in another worldspace (or, failing that, in an interior) whose linked door stands in this worldspace's persistent cell. Enabled doors first, then the lowest form ID |

You land at that exact spot, facing the saved heading; there is no search for an open spot (except for open cities). The console says `jumpto: no cell given; going to ...` and then goes on like `jumpto back`.

If no entrance is found: `jumpto: which cell of <worldspace>? Add X,Y, like jumpto 5,-11:<worldspace>`.

## Go by form ID or editor ID

```
jumpto <cell form ID or editor ID>
jumpto <cell form ID or editor ID>:worldspace
```

Goes to a cell that you name. It can be an interior or an exterior.

Examples:

```
jumpto WhiterunBanneredMare
jumpto 0x000133C6
jumpto 000133C6
```

(If your text is the name of a place, it goes to the place instead: see [[Places]]. The form ID still reaches the cell.)

The mod first tries your text as a form ID. If no cell has that ID, it tries it as an editor ID. If neither works:

```
jumpto: 'Nowhere' isn't X,Y, and no cell has that form ID or editor ID
```

If what you typed looks like a form ID, it adds `(an exterior cell's form only exists while it's loaded: use its X,Y)`. The game only keeps an exterior cell's form in memory while that cell is loaded. So a distant exterior cell can't be found by form ID. Use its X,Y instead.

**Interiors.** You are taken to where the game's own `coc` would put you. Output (example):

```
jumpto: going to WhiterunBanneredMare "The Bannered Mare"
jumpto: in WhiterunBanneredMare "The Bannered Mare"
jumpto: landed; god mode off
```

If you add a worldspace to an interior, it is ignored, with a message:

```
jumpto: WhiterunBanneredMare "The Bannered Mare" is an interior; the worldspace is ignored
```

**Exteriors.** A cell found by name is always taken in its own worldspace, and then handled like the coordinates form. If you give a worldspace that does not match, you get:

```
jumpto: <cell> is in <its worldspace>, not <the one you gave>
```

If the cell has no coordinates or no worldspace: `jumpto: <cell> is an exterior cell without coordinates or worldspace`.

**Words you can't use as an editor ID.** The first word of the line is checked for the sub-commands `whereami`, `save`, `back`, `listjumps`, `showjump`, `deletejump`, `removejump`, `places`, `reset`, `npc` and `npcs` before anything else. A cell whose editor ID is exactly one of those words can only be reached by its form ID.

## whereami

```
jumpto whereami
```

Prints your position, your cell, your worldspace (exteriors) and a `jumpto` line that brings you back to this cell. It does not save anything.

In an exterior (the form IDs and numbers are examples):

```
whereami:
  22592, -10176, -3601
  cell 5,-3
  cell 0000ABCD
  world 0000003C Tamriel
  jumpto 5,-3:0000003C
```

The `cell` line with the form ID also shows the cell's editor ID after it, if it has one. The numbers on the first line are your X, Y and Z, rounded.

In an interior (example):

```
whereami:
  1500, -320, 64
  cell 000133C6 RiverwoodSleepingGiantInn
  jumpto 000133C6
```

Note that the `jumpto` line uses a form ID that depends on your load order. For a bookmark that survives load order changes, use `jumpto save` (see [[Saved jumps]]).

`whereami` takes no extra words. If you add some, the line is read as a cell name and you get the "isn't X,Y" message.

## save

```
jumpto save <name>
```

Remembers your position, heading, cell and worldspace under a name. Everything after `save` is the name, so `jumpto save my house` saves the name `my house`.

Name rules:

- 1 to 64 characters (the code counts bytes, so accented or non-English letters may count as more than one)
- no `:`
- no control characters
- spaces at the start and end are removed
- capital letters are kept as you typed them, but matching ignores case: `My House` and `my house` are the same jump

Saving a name that already exists replaces it.

Output:

```
jumpto: saved 'my house'
jumpto: replaced 'my house'
```

If the cell or worldspace was created while the game was running (not by a plugin), you also get:

```
  note: this cell or worldspace was created at runtime, so after a restart it may not be found again
```

Errors:

- `jumpto save <name>: needs a name`
- `jumpto save <name>: the name is longer than 64 characters`
- `jumpto save <name>: a name can't contain ':' or control characters`
- `jumpto save <name>: saved jumps aren't available` (the My Games folder couldn't be found)
- `jumpto: saved for this session only: <reason>` (the jump is remembered until you quit the game, but the file couldn't be written)

## back

```
jumpto back <name>
```

Takes you to the exact spot you saved, facing the way you were facing. It does not search for an open spot. The name is matched ignoring case.

What happens:

1. The mod goes to the saved cell, in one move, the same way as for coordinates (see above and [[Where you land]]).
2. When the cell has loaded, you are placed at the saved spot, 8 units higher so you don't end up under the floor, and turned to the saved heading.
3. A spot saved in an open city's worldspace is taken to the same position in Tamriel (see [[Where you land]]).


Output (example):

```
jumpto: going to Tamriel cell 5,-3
jumpto: at 22592, -10176, -3601
jumpto: landed; god mode off
```

For an interior the first line is `jumpto: going to <cell>`.

Errors:

- `jumpto: no saved jump is called 'name' (jumpto listjumps)`
- `jumpto: the cell of 'name' isn't in this game (...)` (an interior whose plugin or cell can't be found)
- `jumpto: the worldspace of 'name' isn't in this game (...)`
- `jumpto: <worldspace> has no cell <x>,<y>` (the saved cell no longer exists in that worldspace)

The part in brackets says what was saved, for example `not in this game: 0133C6 in SomeMod.esp SomeEditorID`.

## listjumps

```
jumpto listjumps
jumpto listjumps <text>
```

Lists your saved jumps, sorted ignoring case. With text, it lists only those whose name contains the text (ignoring case); with `*` or `?` in the text, those whose whole name matches the pattern.

Output (names and values are examples):

```
jumpto: 3 saved jumps
  my house         5,-3 Tamriel
  Riverwood inn    RiverwoodSleepingGiantInn
  solstheim camp   12,5 DLC2SolstheimWorld
```

Each line shows the name, then where it is. For an interior that is the cell's editor ID (or `cell 0133C6 in SomeMod.esp` when it has none). For an exterior it is the cell's X,Y and the worldspace's editor ID (or its plugin name when it has none).

Other outputs:

- `jumpto: 1 saved jump` (singular)
- `jumpto: no saved jumps yet (jumpto save <name>)`
- `jumpto: no saved jump has 'text' in its name`
- A saved jump that is your own spot for a place is marked `(your own spot for this place; jumpto reset <name>)`.
- `  (2 entries in jumps.json couldn't be read and are kept as it is; see the log)`: the file has entries the mod can't use. See [[Saved jumps]].

## showjump

```
jumpto showjump <name>
```

Shows the details of one saved jump: its name as saved, position, cell, worldspace and when it was saved. Output (example):

```
my house
  22592, -10176, -3601
  cell 5,-3
  cell 0000ABCD
  world 0000003C Tamriel
  saved 2026-12-01 18:30
```

If a form isn't in your game, the line says so instead, for example `world not in this game: 000800 in SomeMod.esm SomeWorld`. The saved time is your local time, to the minute.

Unlike `whereami`, this does not print a `jumpto` line.

If the name is unknown: `jumpto: no saved jump is called 'name' (jumpto listjumps)`.

## deletejump

```
jumpto deletejump <name>
jumpto removejump <name>
```

Removes a saved jump and writes the file. If the jump is your own spot for a place, the default place is used again and the console says so. The name is matched ignoring case, like the other commands. Output:

```
jumpto: deleted 'my house'
```

For a place override: `jumpto: deleted 'whiterun'` and `jumpto: the default 'whiterun' is used again`.

If there is no such jump: `jumpto: no saved jump is called 'name' (jumpto listjumps)`. If the file can't be written, you also get `jumpto: deleted for this session only: <reason>`. It also removes an entry of that name that the mod could not read (see [[Saved jumps]]).

## help

```
jumpto help
jumpto ?
jumpto
```

All three print the syntax summary in the console. Typing `jumpto` with nothing after it does the same.

## Other things all jumps do

- **God mode** is turned on when the jump starts and turned off when you land. If you already had it on (`tgm`), it stays on. After a jump that failed it is turned off within 3 seconds, and if you load a save or start a new game during a jump it is put back at once. See [[Where you land]].
- **One at a time.** If you type a second `jumpto` while one is still running, the new one takes over, and your original god mode setting is kept.
- **Only the console.** `jumpto` is a console command. It is not a script function and isn't available from other mods.
