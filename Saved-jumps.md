# Saved jumps

A saved jump is a bookmark. It remembers your exact position, which way you were facing, and which cell and worldspace you were in. You make one with `jumpto save <name>` and use it with `jumpto back <name>`. The other commands for them are `jumpto listjumps`, `jumpto showjump` and `jumpto deletejump`. All of them are in the [[Command reference]].

Saved jumps are not part of your save games. They are shared by all your characters and all your saves.

## Overriding a place

A saved jump whose name matches a place (see [[Places]]: `whiterun`, `Raven Rock`, any map marker's name; case, spaces, hyphens and apostrophes ignored) is your own spot for that place: `jumpto whiterun` and `jumpto back whiterun` go to it instead of the default place. `jumpto save whiterun` says so (`used instead of the default; 'jumpto reset whiterun' brings the default back`), `jumpto reset whiterun` or `jumpto deletejump whiterun` removes it, and `jumpto listjumps` marks it. The defaults themselves are never written to your file. A jump you saved earlier under such a name counts as an override too.

## Going to a saved jump by its name

Since 0.5 the exact name of any saved jump also works as a destination, without `back`: `jumpto my house` goes where `jumpto back my house` does (case, spaces, hyphens and apostrophes ignored). It is tried right after your own spots for places, before the built-in places. Saved jumps are also found by the search ([[Searching]]): `jumpto *house*` lists them with `(your jump)`, and `jumpto listjumps ho*` filters the list of your jumps with `*` and `?`.

## Names

- 1 to 64 characters. (The mod counts bytes, so letters like "é" or non-English letters may count as more than one.)
- Spaces are fine inside a name: `jumpto save my house`. Spaces at the start and end are removed.
- No `:` and no control characters.
- Upper and lower case are the same when you look a jump up. `My House` and `my house` are one jump. The name keeps the spelling of the last time it was saved.
- Saving a name that exists replaces that jump (the console says `replaced`). There is no "are you sure" question.

## Where the file is

```
Documents\My Games\Skyrim Special Edition\SKQEBetterCOC\jumps.json
```

The folder is created the first time you save. It sits next to the `SKSE` folder (the one that holds the log) inside your My Games folder. If SKSE puts your logs under a different My Games folder name, that is where it goes.

It is a plain text file. You can open it in Notepad.

## When the file is read and written

- The file is read the first time you use any saved-jump command in a game session (`save`, `back`, `listjumps`, `showjump` or `deletejump`). It is then kept in memory.
- Every `jumpto save` and `jumpto deletejump` writes the whole file again from memory.
- So if you edit the file while the game is running, the game does not notice, and your next `jumpto save` overwrites your edit. **Close the game before editing the file.**
- If the file is missing, that is fine: you simply have no saved jumps.
- If the file is not JSON at all (for example a typo broke it badly), the console says so and the mod never overwrites it:

```
jumpto: <path> couldn't be read (<reason>). It is left as it is. Jumps you save now last until you quit the game; fix or remove the file and restart to keep them
```

  Saved jumps still work in that game session, but they are not written to disk (you see `jumpto: saved for this session only: ...`). Fix or remove the file and restart the game.
- If only some entries are damaged, see "Damaged entries" below: the rest of the file is used.

## What is in the file

It is JSON, a text format. Here is a made-up example with one exterior jump and one interior jump (all the values are examples):

```json
{
  "jumps": {
    "my house": {
      "cell": { "editorId": "", "localId": "00ABCD", "plugin": "Skyrim.esm" },
      "cellXY": [5, -3],
      "heading": 1.57,
      "interior": false,
      "position": [22592.0, -10176.0, -3601.0],
      "saved": "2026-12-01 18:30",
      "world": { "editorId": "Tamriel", "localId": "00003C", "plugin": "Skyrim.esm" }
    },
    "Riverwood inn": {
      "cell": { "editorId": "RiverwoodSleepingGiantInn", "localId": "0133C6", "plugin": "Skyrim.esm" },
      "heading": 0.25,
      "interior": true,
      "position": [1500.0, -320.0, 64.0],
      "saved": "2026-12-01 18:35"
    }
  },
  "version": 1
}
```

The mod writes it with the entries in alphabetical key order and one number per line in the lists. Layout does not matter when you read it back.

What each field means:

- `jumps`: one entry per jump. The entry's key is the jump's name.
- `position`: X, Y and Z, in game units.
- `heading`: which way you faced, in radians.
- `interior`: `true` for an interior, `false` for an exterior.
- `cell`: the cell, as a plugin name plus the form's ID inside that plugin (`localId`, a hex number) and its editor ID if it had one.
- `world` and `cellXY`: for exteriors only. The worldspace (same three fields as a cell) and the cell's grid X,Y.
- `saved`: when it was saved, in local time. This is only shown to you.
- `version`: always 1.

For a jump to load, an entry needs `position` and `cell`; an exterior also needs `world` and `cellXY`. `heading`, `interior`, `saved` and the parts of `cell`/`world` are optional (they default to 0, false, empty). The file itself must be JSON with a `jumps` object; if it isn't, it counts as unreadable (above).

## Damaged entries

One broken entry does not make the file unreadable. When the file is first read, every good entry is loaded. Each entry the mod can't use is skipped, and the console and log say which and why:

```
jumpto: skipped saved jump 'old camp': [json.exception.out_of_range.403] key 'position' not found (it stays in jumps.json as it is)
```

The skipped entry is not lost. The mod keeps its raw JSON and writes it back into the file every time it saves, so you can fix it by hand later (with the game closed). The values are kept; only the layout of the file may change. `jumpto listjumps` adds a line saying how many entries are being kept as they are.

A damaged entry does not show up in `listjumps` or work with `back`. If you `save` a jump under its name, the new jump replaces the damaged entry. `jumpto deletejump <name>` removes it.

## Independent of load order

Forms are saved as a plugin name plus the ID inside that plugin, not as the full form ID. The full ID contains the plugin's load order slot, which changes whenever you add or remove mods. The plugin name and local ID do not. So a saved jump still works after you change your load order.

(For a plugin flagged light, the local ID is shorter: only the last 3 hex digits are kept. The mod handles that itself.)

When you use `jumpto back`, the mod looks the cell or worldspace up by plugin name and local ID first. If that fails and the jump was saved with an editor ID, it then tries that editor ID.

Exterior jumps go to the worldspace and the cell's X,Y. The saved exterior cell's own form is only used for display.

## What happens when a plugin is gone

If the plugin of a saved interior or worldspace is no longer in your game:

- The mod tries the editor ID, if the jump has one. If some other plugin in your game has a cell or worldspace with that same editor ID, you will be taken there. That is the intended fallback, but note it can be a different place if two mods reuse an ID.
- If the editor ID isn't found either (or was empty), `jumpto back` stops and says so, and you stay where you are:

```
jumpto: the cell of 'name' isn't in this game (not in this game: 0133C6 in SomeMod.esp SomeEditorID)
jumpto: the worldspace of 'name' isn't in this game (not in this game: 000800 in SomeMod.esm SomeWorld)
```

`listjumps` and `showjump` still show the jump. `showjump` marks missing forms with `not in this game`.

Forms created while the game was running (not by a plugin) are saved without a plugin name. For those the plain ID is used, which can change with your load order. The console warns you when you save one (`note: this cell or worldspace was created at runtime...`).

## Deleting a saved jump

```
jumpto deletejump <name>
```

(also `removejump`) removes the jump and writes the file. The name is matched ignoring case. Console: `jumpto: deleted '<name>'`; an unknown name gives `jumpto: no saved jump is called '<name>' (jumpto listjumps)`.

Deleting by hand is only for when the mod can't do it, for example because the file is not readable as JSON. Edit the file:

1. Quit the game.
2. Make a copy of `jumps.json` first, just in case.
3. Open `jumps.json` in a text editor.
4. Delete the whole entry: from the line with its name in quotes (for example `"my house": {`) down to its closing `}`. Include the comma that separates it from its neighbour, so there is no comma left dangling after the last entry.
5. Save the file, and start the game.

If you break the JSON so badly that it is no longer JSON, the mod prints the "couldn't be read" message the next time you use a saved-jump command and leaves your file alone. Fix it, or put your copy back.

## Replacing a jump

Run `jumpto save <name>` again with the same name (case doesn't matter). It prints `replaced`.

## Sharing, and using another character

- **Another character on the same PC:** nothing to do. The file is shared by all characters and saves.
- **Another PC or another person:** copy `jumps.json` into the same folder there. Or paste just the entries you want into their file (mind the commas). It works as long as they have the same plugins, because jumps are stored by plugin name. Jumps in vanilla places always work. Jumps in modded places need that mod.
- If you have jumps already, merge by hand, with the game closed. Do not copy a new file over one you want to keep.
