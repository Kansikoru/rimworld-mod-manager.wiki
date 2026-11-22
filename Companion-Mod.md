# Companion Mod

**English** | [Русский](Мод-компаньон)

A tiny mod from this program for RimWorld 1.6 and 1.7. It changes nothing in the game, needs no other mods and can be removed at any time. It is updated with the program.

## What it gives

- **Exact loading time.** Once the game has loaded, the companion writes the loading time to Player.log. Without it the program only estimates the time.
- **"From the game: video memory and conflicts"** — a card in the Log Analyzer with what really was in the game during the last loading:
  - "Textures in video memory" — how much video memory each mod's textures took (1.6 only: on 1.7 the game uploads and evicts textures itself). The video memory check before "Play" uses these numbers too;
  - "Replaced defs" — which mod replaced another mod's defs although neither names the other. Sometimes it's on purpose (compatibility, retextures), sometimes that is the conflict;
  - "Game methods several mods patch". Red: two or more mods rewrite the method's code — the most common place for mods to break each other. Yellow: one mod rewrites it, or its patch can cancel the method for the others.
- **"Mods' load in the game"** — measures how much of each game tick the mods' code takes (see [Log Analyzer](Log-Analyzer-and-Broken-Mod-Search#loading-time)).

## Install and remove

Settings → the "Companion mod: exact loading time" card:
- "Install and turn on" — the mod appears in the game's Mods folder and at the end of the active list. If the list has unsaved changes, press "Save Order";
- "Update" — when the program says "On, but outdated";
- "Turn on" — when it's installed but turned off;
- "Remove" — the mod goes to the Recycle Bin.

Close RimWorld before installing or removing it: the game keeps mod files open.
