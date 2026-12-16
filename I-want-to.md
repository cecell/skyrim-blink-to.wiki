# I want to...

Find the task, copy the command, follow the link for details. The values in the commands are examples. Replace them with your own. Open the console with `~`.

## Go to an exterior cell by coordinates

```
jumpto 5,-3
```

Details: [[Command reference]] (section "Go by coordinates"), and [[Where you land]].

## Go to a cell in another worldspace, such as Solstheim

```
jumpto 12,5:DLC2SolstheimWorld
```

The part after the colon can be an editor ID or a form ID. Details: [[Command reference]]. Note that a worldspace's grid is much larger than its land, so aim for land ([[Troubleshooting]], "Black screen").

## Go inside an interior by editor ID

```
jumpto WhiterunBanneredMare
```

Details: [[Command reference]] (section "Go by form ID or editor ID").

## Go to a cell by form ID

```
jumpto 0x000133C6
```

Works for interiors, and for exteriors that are currently loaded. For a distant exterior use coordinates. Details: [[Command reference]].

## Find out where I am

```
jumpto whereami
```

Prints your position, cell and worldspace, and a `jumpto` line that brings you back. Details: [[Command reference]] (section "whereami").

## Bookmark a spot and come back to it

```
jumpto save my house
jumpto back my house
```

`back` puts you at the exact spot, facing the same way. Details: [[Saved jumps]].

## List or search my saved jumps

```
jumpto listjumps
jumpto listjumps house
```

The second form lists only names that contain the text. Details: [[Command reference]] (section "listjumps").

## See where a saved jump is

```
jumpto showjump my house
```

Details: [[Command reference]] (section "showjump").

## Replace a saved jump

Stand where you want it and save with the same name:

```
jumpto save my house
```

The console says `replaced`. Details: [[Saved jumps]].

## Delete a saved jump

There is no command for it. You remove the entry from `jumps.json` with the game closed. Step by step: [[Saved jumps]] (section "Deleting a saved jump").

## Share saved jumps, or use them with another character

All your characters already share them. To share with someone else, copy `Documents\My Games\Skyrim Special Edition\SKQEBetterCOC\jumps.json`. Details: [[Saved jumps]].

## Work out why a jump failed

Read the console message and look it up in [[Troubleshooting]]. Then check the log file in `Documents\My Games\Skyrim Special Edition\SKSE\SKQEBetterCOC.log`.

## Get the syntax in the game

```
jumpto help
```
