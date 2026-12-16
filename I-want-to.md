# I want to...

Find the task, copy the command, follow the link for details. The values in the commands are examples. Replace them with your own. Open the console with `~`.

## Go to an exterior cell by coordinates

```
jumpto 5,-3
```

Details: [[Command reference]] (section "Go by coordinates"), and [[Where you land]].

## Go to a person by name

```
jumpto lydia
jumpto teldryn sero
jumpto npc ulfric
```

You arrive about 120 units in front of them, facing them. Details: [[People]].

## Find out where someone is

```
jumpto npcs ulfric
jumpto npcs
```

Lists matching people with their place and your distance to them (`jumpto npcs` alone lists the unique people, 20 per page; `jumpto npcs next` for the next page). Details: [[People]] ("Listing people").

## Choose between people with the same name

```
jumpto npc guard
jumpto npc guard --2--
jumpto npc bandit nearest
```

The first prints a numbered list, nearest first; `--2--` picks number 2 from it; `nearest` takes the nearest. Details: [[People]].

## Go to a city or town by name

```
jumpto whiterun
jumpto winterhold
jumpto shors stone
jumpto raven rock
```

Details and the full list: [[Places]]. Any map marker name works, for example `jumpto bleak falls barrow`. `jumpto places` lists the built-in places.

## Use my own spot for a city

Stand where you want to arrive and save a jump under the place's name:

```
jumpto save whiterun
```

From then on `jumpto whiterun` goes to your spot. Details: [[Places]] ("Your own spot for a place").

## Go back to the default spot

```
jumpto reset whiterun
jumpto reset all
```

The second one reverts all your overridden places; run it twice in a row to confirm. Details: [[Places]].

## Go to a cell in another worldspace, such as Solstheim

```
jumpto 12,5:DLC2SolstheimWorld
```

The part after the colon can be an editor ID or a form ID. Details: [[Command reference]]. A worldspace's grid is much larger than its land, so aim for land, or expect open sea ([[Where you land]], "Water"). A grid square that has no cell at all gives `jumpto: <worldspace> has no cell <x>,<y>` and you stay where you are.

## Go to Solstheim

```
jumpto DLC2SolstheimWorld
```

Takes you to Raven Rock, facing the way the fast travel marker faces, from anywhere, also when you are already on Solstheim. Details: [[Command reference]] (section "Go to a worldspace without naming a cell").

## Go to Tamriel

```
jumpto Tamriel
```

Takes you to the road in front of Whiterun's gate, facing the gate.

## Go to Whiterun, or another city

```
jumpto WhiterunWorld
jumpto SolitudeWorld
jumpto WindhelmWorld
jumpto RiftenWorld
jumpto MarkarthWorld
```

Takes you just inside the city's gate. With an open cities mod, the city is in Tamriel and the mod takes you to the same place there ([[Where you land]], "Open cities mods").

## Go to the entrance of any other worldspace

```
jumpto <worldspace editor ID>
```

The mod looks for a load door that leads into that worldspace and puts you where it would. If it finds none it asks for a cell: `jumpto: which cell of <worldspace>? Add X,Y`.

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

```
jumpto deletejump my house
```

`removejump` does the same. Details: [[Saved jumps]] and [[Command reference]] (section "deletejump").

## Share saved jumps, or use them with another character

All your characters already share them. To share with someone else, copy `Documents\My Games\Skyrim Special Edition\SKQEBetterCOC\jumps.json`. Details: [[Saved jumps]].

## Work out why a jump failed

Read the console message and look it up in [[Troubleshooting]]. Then check the log file in `Documents\My Games\Skyrim Special Edition\SKSE\SKQEBetterCOC.log`.

## Get the syntax in the game

```
jumpto help
```
