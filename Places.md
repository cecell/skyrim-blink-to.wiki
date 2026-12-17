# Places

`jumpto` knows places by their names, so you don't need coordinates for the ones you visit most:

```
jumpto whiterun
jumpto winterhold
jumpto raven rock
jumpto shors stone
```

Names are matched ignoring case, spaces, hyphens and apostrophes: `Shor's Stone`, `shors stone` and `SHORS-STONE` are the same, and so are `Raven Rock` and `raven-rock`.

`jumpto places` lists them. Any map marker's name works too, see "Any map marker" below.

> Places are new in 0.3. Cities, towns and map markers have been tried in game on 1.7.104; using your own spot for a place has not been yet.

## The built-in places

Cities (the five walled cities): **Whiterun, Solitude, Windhelm, Riften, Markarth.** You arrive just inside the city's gate, the same spot as `jumpto WhiterunWorld` (see [[Where you land]], "Open cities mods": with an open cities mod you arrive at the same place in Tamriel).

Towns and villages, in Tamriel: **Winterhold, Dawnstar, Falkreath, Morthal, Riverwood, Rorikstead, Ivarstead, Dragon Bridge, Karthwasten, Shor's Stone, Kynesgrove, Helgen, College of Winterhold.**

On Solstheim (Dragonborn.esm): **Raven Rock, Skaal Village, Tel Mithryn.**

For the towns and villages, you go where the game's own fast travel to that map marker would put you: the position and heading of the marker's fast travel target, read from the game as it is now (so a mod that moves it is respected). If that reference is not in memory, the vanilla numbers built into the mod are used. You land at that exact spot, with no search for an open spot.

If the plugin of a place isn't loaded (Dragonborn for Raven Rock, say) the console says so: `jumpto: Raven Rock is in Dragonborn.esm, which isn't loaded`.

## Any map marker

Every map marker with a name works as a place, by the name the map shows: `jumpto bleak falls barrow`. The mod reads the names from the game's persistent cells the first time you need them, so markers added by mods and the names of a translated game work too. A marker's destination is its fast travel target (the reference the marker is linked to). A marker without one takes you to the marker itself, with the check for an open spot.

If several markers have the same name, the one in your worldspace is used, else the one in Tamriel, else the one with the lowest form ID. The others are listed in the console: `jumpto: there is also a marker called 'X' in <worldspace> (<form ID>)`.

`jumpto places <text>` lists the built-in places and up to 40 map markers whose name contains the text, and says how many more there are. With `*` or `?` in the text (`jumpto places *stead*`) it gives the numbered list of [[Searching]] instead, of the places and map markers that match; `jumpto --2--` goes to number 2.

## What `jumpto <text>` tries, in order

1. `X,Y` (two numbers)
2. your own spot for a built-in place (see below)
3. any of your saved jumps, by its exact name (new in 0.5)
4. a built-in place
5. a cell by form ID or editor ID
6. a map marker by its name
7. an interior by its displayed name, with or without a leading "The" (new in 0.5; see [[Searching]])
8. a person by name (see [[People]])
9. a worldspace alone (Solstheim: Raven Rock, and so on; see [[Command reference]])

If none matches, the text is searched by its words, then by close spellings (new in 0.5, see [[Searching]]). A text with `*` or `?` is a search from the start: `jumpto *rock*` lists the places, markers, interiors and people with rock in their name.

A marker wins over an interior of the same name, so `jumpto bleak falls barrow` still goes to the barrow's map marker, as before; the interiors of that name are in `jumpto *bleak falls*`.

So a built-in place wins over a cell with the same editor ID. In the base game and its DLC three cells are named like a place: `Riverwood` (009732), `Whiterun` (009655) and `Kynesgrove` (00B580). `jumpto riverwood` now goes to the town; `jumpto 00009732` (the form ID) still reaches the cell. Mods can add more such names.

## Your own spot for a place

Stand where you want it and save a jump under the place's name:

```
jumpto save whiterun
jumpto: saved 'whiterun' (used instead of the default; 'jumpto reset whiterun' brings the default back)
```

From then on `jumpto whiterun` and `jumpto back whiterun` both go to your spot, and the console says `jumpto: using your own 'whiterun'`. The default is never changed or written to your file; your spot is an ordinary saved jump (see [[Saved jumps]]). It works the same for a map marker's name.

**An older saved jump that already has a place's name counts as your override.** If you once saved a jump called `Riverwood`, `jumpto riverwood` now goes there, not to the default.

`jumpto back <place>` with no saved jump of that name goes to the default place.

## Going back to the default

```
jumpto reset whiterun
jumpto: 'whiterun' is back to the default
```

removes your own spot for that place (it deletes the saved jump). If there is none: `jumpto: 'whiterun' already uses the default`. If the name is not a place: `jumpto: 'x' isn't a place name (jumpto places); jumpto deletejump is for other saved jumps`.

`jumpto deletejump whiterun` does the same, and says `jumpto: the default 'whiterun' is used again`.

```
jumpto reset all
```

reverts every place you have overridden and touches none of your other saved jumps. Because this deletes your saved spots, the first `jumpto reset all` only lists the places it would revert. Run `jumpto reset all` again as the very next jumpto command to do it; any other command in between cancels it.

## Listing

- `jumpto places` lists the built-in places in groups (cities, towns and villages) and marks the ones you have overridden with `(yours)`.
- `jumpto places <text>` also lists map markers with the text in their name.
- `jumpto listjumps` marks saved jumps that are overrides of a place.
