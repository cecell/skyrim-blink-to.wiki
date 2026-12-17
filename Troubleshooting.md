# Troubleshooting

This page lists every message the mod can print, in plain terms, and what to do. In the messages, `<...>` stands for text that changes (a name, a number, a form).

First, the basics.

## The log file

Everything the mod prints in the console is also written to its log file:

```
Documents\My Games\Skyrim Special Edition\SKSE\SKQEBetterCOC.log
```

It also has extra lines that the console does not show, such as a status line every 2 seconds while a jump waits. When you report a problem, please attach it (see [Feedback](Home#feedback)).

The first line looks like `SKQEBetterCOC v<version> loaded, game version <version>`. If that line is missing, the plugin did not load at all. SKSE's own log (`skse64.log`, in the same folder) says why. Check that SKSE and Address Library are installed for your game version.

## The console says the command is unknown, or nothing happens

The mod listens for `jumpto` by hooking the console. Look in the log for one of these:

- `Console hook installed for 'jumpto' (verified Script::CompileAndRun)`: all fine.
- `Console hook installed for 'jumpto' (chained after another mod's hook)`: also fine. Another mod hooks the console too, and works alongside this one.
- `Console hook not installed: expected a call at <address>, found byte <value>`: the game's code isn't what the mod expects. This usually means a game version the mod doesn't know. The hook was built for 1.6.1170 and has loaded on 1.7.104. Please report it with your game version.
- `Console hook not installed: the call at <address> goes to <address>, not Script::CompileAndRun (<address>)`: same kind of problem, or a mod that changes the console in a way the mod doesn't recognise. Report it.
- `Failed to register the SKSE message listener`: the hook was never attempted. Report it.

If there is no `Console hook` line at all, the hook never ran. Check the first-line advice above.

Also: `jumpto` only works as a console command typed on its own line, starting with the word `jumpto`.

## Messages from the command

**`jumpto: load a game first`**
You are on the main menu or in a loading state. Load a save and try again.

**The syntax list (from `jumpto`, `jumpto help` or `jumpto ?`)**
Not an error. It is the help.

**`jumpto: no worldspace has the form ID or editor ID '<text>'`**
The part after the `:` isn't a worldspace in your game. Check the spelling. Try `Tamriel` or `DLC2SolstheimWorld`, or a form ID like `0x3C`. Form IDs of modded worldspaces depend on your load order. The editor ID doesn't.

**`jumpto: nothing after ':' (a worldspace form ID or editor ID)`**
You typed a colon and nothing after it. Remove the colon or add a worldspace.

**`jumpto: '<text>' isn't X,Y, a place or map marker name, and no cell has that form ID or editor ID`**
The message of versions before 0.5. Since 0.5 a name nothing matches gives the `jumpto: nothing matches` message above, after a search by words and by close spelling.

**`jumpto: nothing matches '<text>' (not X,Y, a place, a map marker, a cell, a person or a worldspace). To search for part of a name put stars around it: jumpto *<text>*`**
Since 0.5 this replaces the "isn't X,Y" message above. Nothing has that name, no name has all your words, and no name is a letter or two off. Put stars around the part you remember: `jumpto *retching*` ([[Searching]]). If test cells matched it says how many were left out; they work by editor ID.

**`jumpto: jumpto doesn't read regular expressions: * stands for any text and ? for exactly one character, so try jumpto *<text>*`**
You typed something like `.*beebarb.*` or `^whiterun$`. Use `*` and `?` instead.

**`jumpto: '<text>' is too short to search; give at least 2 letters of the name, like jumpto *netch*`**
A pattern needs at least 2 letters besides the `*` and `?`.

**`jumpto: nothing matches '<text>'`** (after a pattern)
No name matches the whole pattern. Remember that the whole name must match: `dinya` finds nothing, `dinya*` finds Dinya Balu.

**`jumpto: nothing is called '<text>'. Did you mean one of these; pick one with 'jumpto --N--'`**
Not an error: no name matches, but these are a letter or two off. The mod never jumps on a guess; pick one with `jumpto --N--`.

**`jumpto: <N> matches for '<text>'; pick one with 'jumpto --N--'`**, **`jumpto: <N> interiors are called '<text>'; ...`**
Not errors: several things match. `jumpto --3--` goes to number 3; `jumpto next` and `jumpto prev` turn the pages. A last line `  3 test cells not shown` counts the test cells that were left out.

**`jumpto: there is no number <N>; the list has <M>`** and **`jumpto: there is no list to pick from; search first, like jumpto *netch*`**
The number is not on the last list, or no list has been shown in this game yet.

**`jumpto: nobody is called '<text>' (jumpto npcs <text> lists matching people)`**
No person's name matches the text in any of the three ways (whole name, whole words, beginning of words). People are the actors in memory plus the placed actors of your load order. If the plugin reading has not finished you get `jumpto: the plugins are still being read for people who aren't in memory; using the actors in memory for now`: wait a few seconds and try again. Leveled placements have no name until they are loaded.

**`jumpto: '<text>' only matches NPCs that aren't flagged unique (like guards and bandits); jumpto goes to unique NPCs`**
NPCs with that name exist, but none has the game's unique flag. See [[People]].

**`jumpto: <N> people match '<text>'; pick one with 'jumpto --N--'`**
Not an error: several people match and none of them is the one enabled, living, unique actor. Pick from the list with `--N--` (`jumpto --2--`, or `jumpto npc <text> --2--`). See [[People]].

**`jumpto: <name> isn't in the world right now (disabled); 'jumpto npc <name> force' goes to their spot anyway`**
The person starts disabled (a quest has not enabled them) or is in a holding cell. Add `force` to go to their spot anyway.

**`jumpto: <name> isn't here now; this is where they're placed`**
You went to the cell where the plugin places them, but they are not there now (moved, killed and cleaned up, or replaced by a mod). You are put at their placed spot.

**`jumpto: the plugins are still being read for people who aren't in memory; using the actors in memory for now`**
The mod reads the placed actors of your load order in the background after the game starts; it was not finished yet. The log has the time it took (`placed actors read in ... ms`) and the counts.

**`jumpto: <place> is in <plugin>, which isn't loaded`**
The place belongs to a plugin that isn't in your load order (Raven Rock, Skaal Village and Tel Mithryn need Dragonborn.esm).

**`jumpto: there is also a marker called '<name>' in <worldspace> (<form ID>)`**
Not an error. Several map markers have that name; the one in your worldspace (else Tamriel, else the lowest form ID) was used.

**`jumpto: using your own '<name>'`**
Not an error. You have a saved jump with a place's name, so it is used. `jumpto reset <name>` removes it.

**`jumpto: <worldspace> has no cell <x>,<y>`**
The worldspace has no cell at those coordinates (the game's own cell loader found no cell record there), so the jump was not started and you stay where you are. Pick other coordinates. Worldspace grids reach far beyond their land, but not everywhere (Solstheim has cells from -64 to 127 on both axes).

**`jumpto: which cell of <worldspace>? Add X,Y, like jumpto 5,-11:<worldspace>`**
You named a worldspace without a cell and the mod knows no place for it (it is not Solstheim, Tamriel or one of the five cities, and no load door was found that leads into it). Add the cell: `jumpto 5,-11:<worldspace>`.

**`jumpto: no cell given; going to ...`**
Not an error. You named a worldspace alone and the mod says where it takes you (Raven Rock, in front of Whiterun's gate, inside a city's gate, an entrance).

**`jumpto: <city> is an open city in this game; going to its place in Tamriel`**
Not an error. Your game has an open cities mod and that city's Tamriel gate no longer works, so the jump goes to the same position in Tamriel. See [[Where you land]] ("Open cities mods"). If the city is not actually open in your game, send the log: it lists what it found for each gate (`jumpto: gate ...`).

**`jumpto: that spot is buried or blocked here; looking for the nearest open spot to it`**
Not an error. The marker or saved spot is inside the ground or a wall now (a mod changed it), so you are put on the nearest open spot to it.

**`jumpto: '<text>' isn't X,Y, and no cell has that form ID or editor ID`**
What you typed isn't two coordinates, and no cell matches it. Check the spelling, or type X,Y. If the text looks like a form ID, the message adds `(an exterior cell's form only exists while it's loaded: use its X,Y)`. Exterior cells can only be found by form ID while they are loaded, so use `X,Y` (see `jumpto whereami` for the numbers). Coordinates must be whole numbers from -1000 to 1000.

**`jumpto: <cell> is an interior; the worldspace is ignored`**
Not an error. You gave a worldspace with an interior cell. The jump continues.

**`jumpto: <cell> is in <worldspace>, not <worldspace>`**
The exterior cell you named lies in another worldspace than the one after your colon. Remove the colon part, or use the right worldspace.

**`jumpto: <cell> is an exterior cell without coordinates or worldspace`**
The game has no grid position for that cell. Use `X,Y:worldspace` instead.

**`jumpto: worldspace <id> has no editor ID, which the game needs to move you there`**
Only on the older way in (game versions before 1.6.1130): it uses the game's `cow` command, and that command needs a worldspace editor ID. This worldspace has none in memory, so the mod can't go there. The direct move does not need an editor ID.

**`jumpto: the worldspace isn't loaded`**
The worldspace for the jump could not be found (for example Tamriel when starting from an interior). Report it with the log.

**`jumpto: couldn't run '<command>'`**
The mod could not make the game run its own `cow` command. Report it.

**`jumpto: the game couldn't move you into that cell`**
The game refused the move into an interior. Try another cell, and report it if it is a normal one.

## Messages while a jump runs

**`jumpto: the cell didn't load within 30 seconds; taking you back to where you started`**
The cell never became ready (loaded with collision). You are returned to where you started with the same kind of move, once. Try again. If it keeps happening, send the log: its status lines show what the game was doing.

**`... (and couldn't take you back either); staying where the game put you`**
The way back did not arrive either. You stay where the game put you. God mode ends within 3 seconds.

**`jumpto: couldn't enter <worldspace> within 60 seconds; staying where the game put you`** and **`jumpto: the cell didn't load within 60 seconds; staying where the game put you`**
The same problem on the older way in (game versions before 1.6.1130, or if the game's code was not what the mod expects; the log says `direct moves are off`). There is no way back there.

**`jumpto: no ground in this cell; placed on the water at ...`**
Not an error. The cell has water but nothing to stand on (open sea with no land record): you are put on the water.

**`jumpto: this looks like open sea`**
Not an error. You were placed on water in a cell that holds no objects.

**`jumpto: the cell has no collision loaded; staying where the game put you`**
The cell was there, but the game had no collision for it. Try again.

**`jumpto: no ground found in the cell; staying where the game put you`**
The search found nothing to stand on anywhere in the cell. Often this is open sea. See [[Where you land]].

**`(no open spot found; this is the highest point nearest the center)`**
Added to the `placed` message. Not an error. The cell had no open, flat spot, so you were put on the highest surface near the center. Check where you are. You may be on a roof or a tree.

**Black screen, then back where you started**
Seen with version 0.1, which entered other worldspaces through a marker and `cow`: a cell in the open sea far from land. From 0.2 the mod hands the game a complete destination instead, and a cell that does not exist is refused beforehand. If you still get a black screen, send the log (it says which way the jump used). A worldspace's grid is far bigger than its land (Solstheim's is 192 by 192 cells of sea around a small island); sea squares should load and put you on the water.

**A short freeze after typing the command**
The search for an open spot fires many rays. In a cell crowded with rocks or buildings this can cause a short hitch. It is expected.

## Messages about saved jumps

**`jumpto save <name>: needs a name`**
Type a name after `save`.

**`jumpto save <name>: the name is longer than 64 characters`**
Use a shorter name.

**`jumpto save <name>: a name can't contain ':' or control characters`**
Remove the colon.

**`jumpto save <name>: saved jumps aren't available`**
Together with `jumpto: couldn't find the My Games folder for saved jumps`. The mod couldn't find where to keep its file. Check that SKSE writes its log in your `Documents\My Games\...\SKSE` folder (see the log section above).

**`jumpto: <path> couldn't be read (<reason>). It is left as it is. Jumps you save now last until you quit the game; fix or remove the file and restart to keep them`**
`jumps.json` is not JSON, or has no `jumps` object. This often happens after a hand edit (a missing comma or bracket). The mod will not overwrite it. Fix the file, or move it away, and restart the game. See [[Saved jumps]]. Until you restart, jumps you save (and delete) are kept in memory only, and lost when you quit.

**`jumpto: skipped saved jump '<name>': <reason> (it stays in jumps.json as it is)`**
One entry of `jumps.json` is damaged. The other jumps work. The mod keeps the damaged entry and writes it back unchanged whenever it saves; saving or deleting a jump with that name replaces or removes it. See [[Saved jumps]] ("Damaged entries").

**`jumpto: saved for this session only: <reason>`** and **`jumpto: deleted for this session only: <reason>`**
The change was made in memory, but writing the file failed. The reason is either `<path> couldn't be read, so it isn't overwritten` (the file that is not JSON, above) or `couldn't write <path>` (the folder or file is read-only, or the disk is full, or a program is blocking it).

**`note: this cell or worldspace was created at runtime, so after a restart it may not be found again`**
A warning after saving. Jumps in places that no plugin defines may not work after a restart or load order change.

**`jumpto: saved '<name>'`**, **`jumpto: replaced '<name>'`** and **`jumpto: deleted '<name>'`**
Not errors. Confirmations.

**`jumpto deletejump <name>: needs a name (jumpto listjumps)`**
Type the name of the jump to delete.

**`jumpto: no saved jump is called '<name>' (jumpto listjumps)`**
There is no such jump. Names ignore case but not spelling. Use `jumpto listjumps` to see what you have.

**`jumpto: no saved jumps yet (jumpto save <name>)`** and **`jumpto: no saved jump has '<text>' in its name`**
Your list is empty, or nothing matches the search.

**`jumpto: the cell of '<name>' isn't in this game (...)`** and **`jumpto: the worldspace of '<name>' isn't in this game (...)`**
The mod that held the saved cell or worldspace is not in your game anymore (or its form changed), and no other form with the same editor ID was found. The bracket shows what was saved. Re-enable the mod, or save a new jump. See [[Saved jumps]].

## Messages that are not errors

- `jumpto: going to <place>`: the jump has started.
- `jumpto: in <cell>`: you have arrived in an interior.
- `jumpto: placed ...`: you were put in an exterior spot.
- `jumpto: at x, y, z`: you were put at a saved spot or marker (`back where you started:` after a failed jump).
- `jumpto: landed; god mode off` and `jumpto: landed (god mode stays on, as it was before)`: finished.

## Known limits

- **Plugin reading.** Since 0.4 the DLL reads the plugin files in your Data folder itself, with skqe linked in, to find placed actors (it only reads). If a plugin cannot be read the log says so (`jumpto: <plugin>: ...`) and its people are missing.
- **Search is new in 0.5 and has not been tried in game.** The matching is tested; reading the game's interiors and their locations is not. If a place you know is missing from the lists, it may have been taken for a test cell by its name or editor ID: use its editor ID. The log (`jumpto: N interior cells indexed ...`, `jumpto: pattern '...' ...`) says what the search saw and how long it took.
- **Alpha.** Expect bugs. Please report them at https://github.com/cecell/skyrim-blink-to/issues.
- **Game versions.** Version 0.4 has been tried in game on 1.7.104 (0.5, search, not yet). On 1.6.1170 only version 0.1 has been played; the game code that newer versions use was checked there. Not tried in game yet: the open cities handling (neither open cities mod has been tested), the return after a failed jump and the open sea landing. Before 1.6.1130 and on Special Edition, the older way into other worldspaces is used, untested. VR is not supported.
- **Distant exterior cells can't be found by form ID.** The game only has an exterior cell's form while it is loaded. Use `X,Y`.
- **Editor IDs need to be known to the game.** If a cell or worldspace's editor ID isn't found, use X,Y with a form ID for the worldspace.
- **A short hitch** can happen when the mod searches a crowded cell for an open spot.
- **Open sea** far from land should load (every Solstheim grid square has a cell) and puts you on the water. A grid square with no cell is refused.
- **Walled cities are their own worldspaces.** Jumping to Whiterun's cell in Tamriel (such as `5,-3`) puts you in the empty version that is only meant to be seen from a distance. The real city is in `WhiterunWorld` (`jumpto WhiterunWorld`).
- **Open cities mods, then removed.** A jump saved in Tamriel with an open cities mod, used after you removed the mod, lands in the hollow distant city. The mod does not fix that.
- **Editing `jumps.json` while the game runs** has no effect, and the next save overwrites your edit.
- **Reserved words.** A cell whose editor ID is exactly `whereami`, `save`, `back`, `listjumps`, `showjump`, `deletejump` or `removejump` can only be reached by form ID.
- **Console only.** The command isn't available to scripts or other mods.
