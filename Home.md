# Skyrim Blink To

A small SKSE plugin for Skyrim that adds one console command, `jumpto`. It takes you to any cell you name, from anywhere, and puts you down on open ground instead of inside a rock.

> **Alpha.** This is a work in progress, shared so people can look at it, try it and tell me what breaks. There is **no release to download yet**. To try it you build it from source (see below). Expect rough edges.

A note on names: the repository was just renamed to skyrim-blink-to, but the mod itself still goes by its older name, "SKQE Better COC". Its DLL is `SKQEBetterCOC.dll`, and its log file and saved-jumps folder use that name too. They are the same thing.

## What it does

You type `jumpto` in the console (the `~` key), followed by where you want to go:

```
jumpto 5,-3
jumpto whiterun
jumpto lydia
jumpto raven rock
jumpto bleak falls barrow
jumpto *retching*
jumpto 12,5:DLC2SolstheimWorld
jumpto DLC2SolstheimWorld
jumpto WhiterunBanneredMare
jumpto 0x000133C6
```

A worldspace without a cell takes you to its natural place: Raven Rock for Solstheim, Whiterun's gate for Tamriel, just inside the gate for the five cities, an entrance for any other.

You can also remember a spot and come back to it later, facing the same way:

```
jumpto save my house
jumpto back my house
```

## How it differs from vanilla coc and cow

The game's own commands are useful but blunt.

- `coc <cell>` takes you to a cell by editor ID. For an exterior cell it puts you at a fixed spot that can be inside a rock, a tree or a building.
- `cow <worldspace> <x> <y>` takes you to exterior coordinates in a worldspace. It has the same landing problem. It also can't enter a worldspace you haven't visited yet this session without a black screen. `jumpto` hands the game a complete destination instead, so it does one normal loading screen into such a worldspace (new in 0.2, not yet tried in game).

`jumpto` adds this:

- **One command for everything.** Coordinates, form IDs, editor IDs and other worldspaces all go through `jumpto`.
- **A better landing spot.** In an exterior it looks for open, walkable ground near the middle of the cell and puts you a few units above it. See [[Where you land]].
- **God mode while you fall.** You are protected from the jump until your feet touch the ground. Then your god mode setting goes back to what it was.
- **It works from anywhere.** Including from inside an interior.
- **Places by name.** `jumpto whiterun`, `jumpto winterhold`, `jumpto shors stone`: the five cities, the towns and villages and three places on Solstheim are built in, and any map marker's name works. Save your own spot under a place's name to override it, and `jumpto reset` brings the default back. See [[Places]].
- **Search by part of a name (new in 0.5, not tried in game yet).** `jumpto *retching*` takes you to The Retching Netch; `jumpto dinya*` to Dinya Balu; `jumpto ivarstead inn` to the Vilemyr Inn. One match: you go; several: a numbered list with the place of each, `jumpto --3--` picks, `jumpto next` turns the page. Interiors can now be reached by their displayed name (`jumpto bee and barb`). See [[Searching]].
- **People by name.** `jumpto lydia`, `jumpto teldryn sero`: you arrive beside them, facing them. The mod reads the placed actors of your load order for people whose cells are not loaded. See [[People]].
- **Saved jumps.** Bookmark your exact position and heading, and use it from any character; delete them with `jumpto deletejump`. A damaged entry in the file does not spoil the others. See [[Saved jumps]].
- **Open cities.** With Open Cities Skyrim or SR Exterior Cities the city is in Tamriel; jumps to the city worldspace go to the same place in Tamriel. See [[Where you land]].
- **Helpful messages.** The console tells you where you landed and why a jump failed. See [[Troubleshooting]].

## Requirements

- Skyrim Special Edition or Anniversary Edition (Windows, not VR)
- [SKSE64](https://skse.silverlock.org/)
- [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)

Tested versions:

- **Skyrim 1.7.104:** version 0.4 has been tried in game: other worldspaces, cities and towns, map markers and people by name. Version 0.5 (search) has not been tried in game yet.
- **Skyrim 1.6.1170:** version 0.1 was developed and tested there. The game code that newer versions use was checked on it, but they have not been played there.
- Not tried in game yet: the open cities handling (neither open cities mod has been tested), the way back after a failed jump, and landing on open sea.
- Other SE and AE versions: untested; before 1.6.1130 the older way in (a marker, then `cow`) is used.
- **VR is not supported.**

## Building and installing

There is no release. You build the DLL yourself. The full steps are in the [README](https://github.com/cecell/skyrim-blink-to/blob/main/README.md). In short, you need:

- Visual Studio's C++ tools with the MSVC 14.44 toolset
- CMake
- Ninja
- vcpkg

Run these from a Visual Studio x64 developer prompt set to the 14.44 toolset (`vcvars64.bat -vcvars_ver=14.44`), inside the project folder:

```
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo ^
  -DCMAKE_TOOLCHAIN_FILE=%VCPKG_ROOT%\scripts\buildsystems\vcpkg.cmake ^
  -DVCPKG_TARGET_TRIPLET=x64-windows-static-md -DVCPKG_HOST_TRIPLET=x64-windows-static-md ^
  -DVCPKG_OVERLAY_TRIPLETS=triplets
cmake --build build
ctest --test-dir build
```

The build downloads CommonLibSSE-NG at the commit named in `CMakeLists.txt`. Set `COMMONLIB_DIR` if you would rather use your own checkout.

To install, put `SKQEBetterCOC.dll` in the game's `Data\SKSE\Plugins` folder (or install it with a mod manager). There is no plugin file (no .esp or .esm), so it does not use a load order slot.

The project is licensed under GPL-3.0.

## Quick start

1. Install the requirements, build the DLL and install it as above.
2. Start the game and load a save. The command does not work on the main menu.
3. Open the console with `~` and type:

```
jumpto help
```

4. Try a jump to an exterior cell. This one is in Riverwood:

```
jumpto 5,-11:Tamriel
```

5. Find out where you are:

```
jumpto whereami
```

6. Bookmark a spot and come back to it:

```
jumpto save test spot
jumpto back test spot
```

If nothing happens, or the console says the command is unknown, see [[Troubleshooting]].

## Pages

- [[I want to]]: a task index. Find the command for what you want to do.
- [[Command reference]]: every form of `jumpto`, with arguments and sample output.
- [[People]]: going to a person by name, choosing between people with the same name, listing people.
- [[Searching]]: wildcards, searching by words, close spellings, the numbered list and its pages.
- [[Places]]: places by name, map markers, your own spot for a place, going back to the default.
- [[Saved jumps]]: names, the file, its format, damaged entries, sharing and deleting.
- [[Where you land]]: how you get there, how the landing spot is chosen, water, open cities, interiors, god mode and timeouts.
- [[Troubleshooting]]: every message the mod prints, what to do, the log file and the known limits.

## Feedback

This is an alpha, so reports are very welcome. Please open an issue at https://github.com/cecell/skyrim-blink-to/issues. Tell us your Skyrim version, what you typed, what the console said, and attach the log file if you can (see [[Troubleshooting]]).
