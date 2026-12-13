**English** | [Русский](Мод-компаньон)

The companion mod measures how long RimWorld takes to load and sends game data to the manager. It supports RimWorld 1.6 and 1.7, updates with the manager and requires no other mods. You can remove it at any time.

## What it gives

- **Exact loading time.** Once the game has loaded, the companion writes the loading time to Player.log. Without it the program only estimates the time.
- **"From the game: video memory and conflicts"** — in the Log Analyzer, the "In-game load" section: what really was in the game during the last loading:
  - "Textures in video memory" — how much video memory each mod's textures took (1.6 only: on 1.7 the game uploads and evicts textures itself). The video memory check before "Play" uses these numbers too;
  - "Replaced defs" — which mod replaced another mod's defs although neither names the other. Sometimes it's on purpose (compatibility, retextures), sometimes that is the conflict;
  - Under **Game methods several mods patch**, red means at least two mods rewrite the same method. Yellow means one mod rewrites it or a patch can stop it from running. Start with the red entries when investigating a conflict.
- **"Mods' load in the game"** — measures how much of each game tick the mods' code takes (see [Log Analyzer](Log-Analyzer-and-Broken-Mod-Search#loading-time)).

## Install and remove

Settings → "Companion mod":
- "Install and turn on" — the mod appears in the game's Mods folder and at the end of the active list. If the list has unsaved changes, press "Save Order";
- "Update" — when the program says "On, but outdated";
- "Turn on" — when it's installed but turned off;
- "Remove" — the mod goes to the Recycle Bin.

Close RimWorld before installing or removing it: the game keeps mod files open.
