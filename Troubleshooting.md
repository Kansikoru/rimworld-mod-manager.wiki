**English** | [Русский](Частые-проблемы)

### The game doesn't see the new load order

Press **"Save Order"** on the Mods tab. While "● unsaved" is shown, the game reads the old `ModsConfig.xml`. If the game is running at that moment, the order applies after it restarts, and changing mods inside the game overwrites the file — close the game before saving.

### The mod list was reset after moving from 1.6 to 1.7

RimWorld 1.7 resets the mod list if `ModsConfig.xml` was written by 1.6. Enable the [modpack](Modpacks) you need, or the mods of a save on the [Saves](Saves) tab — and press "Save Order".

### The program didn't find the game or the mods

Settings → "Folders and files" → "Detect paths automatically". If that doesn't help, set the game folder, the Workshop mods folder and `ModsConfig.xml` with "Browse...".

### Subscribing doesn't work: "steam_api64.dll not found"

Check the game folder in Settings → "Folders and files" and press "Check Steam API". The Steam client must be running. If your game isn't from Steam, turn on downloads through [SteamCMD](Workshop-and-SteamCMD#steamcmd--mods-without-the-steam-client).

### The Workshop tab shows "HTTP 500" or a server error

It usually passes in a few minutes — press "Try again" or "Open in the browser". If the error stays (it happens in countries where Steam shows RimWorld's pages only to age-verified accounts), turn on "Workshop: search through the Steam client when the site refuses" in Settings → "Steam and SteamCMD".

### A downloaded mod isn't in the list

Steam downloads mods by itself. When the download is done, press "Rescan Mods" on the Mods tab.

### A mod is listed twice

One mod is installed in two places (say, from the Workshop and in the Mods folder). Keep one copy as the hint above the list says, or hide it with "Ignore" if you keep the copy on purpose.

### A mod doesn't declare support for 1.7

The "up to 1.6" badge and the "No 1.7" chip mark mods that don't list support for the installed version. According to the game's developers, 1.6 mods work fully or partially on 1.7 — usually not a problem. If a mod causes errors, the [Log Analyzer](Log-Analyzer-and-Broken-Mod-Search) shows them.

### Prepatcher or Harmony on 1.7

1.7 requires Harmony 3 — update Harmony on the Steam Workshop. Prepatcher doesn't work on 1.7 yet (reports: empty menu): turn it off along with the mods that need it. The program warns about this by itself.

### The game crashes with error 887a0005

The graphics card was reset — most often from running out of video memory. On 1.6, downscale textures in the [optimizer](Texture-Optimizer) ("Max size" 2048 or 1024). On 1.7 the game compresses textures itself — turn off some of the heaviest mods (the warning before "Play" names them). Update your graphics card driver.

### Textures are upside down in the game

The textures were converted for another game version. On the Optimizer tab press "Flip textures", then "Reset game texture cache".

### The game crashes, and the log names no culprit

Use the [broken mod search](Log-Analyzer-and-Broken-Mod-Search#find-the-broken-mod): "Find the culprit" in the Log Analyzer. If everything worked before, look at "Changes since last working run".

### A mod update broke the game

If "Save a mod's version before it updates" is on and "Updates" found the new version before Steam downloaded it, the mod's menu has "Restore previous version (from date)". To stop the mod from updating — "Freeze this version".

### I turned mods off by accident or messed up the order

Before saving — **Ctrl+Z**. After saving — the history icon above the active list, the "Load order history" window (the last 30 saves).

### Moving the program to another computer

Settings → "App" → "Settings in a file" → "Save to file…", then "Load from file…" on the new computer. See [Settings](Settings#settings-in-a-file).

### The program closed by itself

[Open an issue](https://github.com/Kansikoru/rimworld-mod-manager/issues/new?template=bug_report.yml) and attach `crash_log.txt` from `%LOCALAPPDATA%\RimWorldModManager`. Give the program's version, RimWorld's version and where the game is from (Steam, GOG or another copy).
